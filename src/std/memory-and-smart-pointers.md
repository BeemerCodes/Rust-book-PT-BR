# Memória, Smart Pointers e Mutabilidade Interior

Por padrão, o Rust adota dois princípios rígidos e muito eficientes: todo valor tem um único dono (*single ownership*) e a mutabilidade é **herdada** (*inherited mutability*), isto é, para alterar um valor você precisa de acesso exclusivo (`mut` ou `&mut`). Essas duas regras permitem que o compilador evite vazamentos acidentais, referências inválidas e condições de corrida sem nenhum coletor de lixo.

Na prática, porém, surgem estruturas e APIs que não cabem exatamente nesse molde: árvores com múltiplos ponteiros, tipos recursivos, caches preenchidos dentro de métodos `&self`, ou funções que só alocam uma `String` quando realmente precisam modificar o texto. Para atender a esses cenários com segurança, a biblioteca padrão oferece os *smart pointers* e as células de mutabilidade interior em `std::boxed`, `std::rc`, `std::cell`, `std::borrow` e `std::mem`.

## Qual ponteiro ou célula escolher? {#qual-ponteiro-escolher}

Antes de entrar nos detalhes de cada tipo, vale ter um mapa comparativo claro lado a lado. Escolher a abstração mais simples que resolve o problema evita complexidade desnecessária e mantém os custos sob controle.

| Tipo | Propriedade | Mutabilidade | Verificação | *Threads* (`Send`/`Sync`) | Custo principal | Quando usar |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Box<T>` | Única (no *heap*) | Herdada (`&mut Box<T>`) | Compilação | Igual a `T` | 1 alocação no *heap* | Tipos recursivos, `Box<dyn Trait>`, `Box<[T]>`/`Box<str>`, mover valores grandes |
| `Rc<T>` | Compartilhada | Imutável por padrão | Compilação | Nenhum (`!Send`, `!Sync`) | Contagem não atômica no *heap* | Grafos, árvores e estado compartilhado em uma única *thread* |
| `Arc<T>` | Compartilhada | Imutável por padrão | Compilação | `Send + Sync` se `T: Send + Sync` | Contagem atômica no *heap* | Estado compartilhado entre múltiplas *threads* |
| `Cell<T>` | Única (inline) | Interior (cópia/movimentação) | Compilação (sem referências internas) | `Send` se `T: Send`; `!Sync` | Zero *overhead* extra | Valores simples (`Copy` ou substituídos inteiros) em *thread* única |
| `RefCell<T>` | Única (inline) | Interior (referências `&`/`&mut`) | **Execução** (`panic!` em conflito) | `Send` se `T: Send`; `!Sync` | Flag de contagem de empréstimos | Tipos grandes ou não `Copy` com mutabilidade interior (ex.: `Rc<RefCell<T>>`) |
| `Mutex<T>` | Única (inline) | Interior (bloqueio exclusivo) | **Execução** (bloqueia a *thread*) | `Send + Sync` se `T: Send` | Cadeado do SO / atomics | Estado mutável compartilhado entre *threads* (ex.: `Arc<Mutex<T>>`) |
| `Cow<'a, B>` | Emprestada **ou** possuída | Clona só ao mutar (`to_mut`) | Compilação | Igual a `&'a B` e `B::Owned` | Tag de `enum` (e alocação preguiçosa) | Ler na maioria dos casos e alocar somente se precisar modificar |

Além dessa tabela principal, existem pares especializados que você verá ao longo do capítulo: `RwLock<T>` (versão *thread-safe* de `RefCell<T>` que permite múltiplos leitores simultâneos), `OnceCell<T>` / `OnceLock<T>` (inicialização única) e `LazyCell<T>` / `LazyLock<T>` (inicialização preguiçosa na primeira leitura).

Um guia rápido de decisão ajuda no dia a dia:

```text
Precisa compartilhar entre threads?
├── Sim: precisa mutar?
│   ├── Não  -> Arc<T>
│   └── Sim  -> Arc<Mutex<T>> ou Arc<RwLock<T>> (ou OnceLock/LazyLock se só inicia 1 vez)
└── Não (thread única):
    ├── Um único dono no heap (ou DST/recursivo)? -> Box<T>, Box<[T]>, Box<str>
    ├── Emprestado na maioria das vezes, aloca só ao mudar? -> Cow<'a, B>
    ├── Vários donos? -> Rc<T> (e Weak<T> para quebrar ciclos)
    └── Precisa mutar através de &self?
        ├── Só escreve uma vez? -> OnceCell<T> ou LazyCell<T>
        ├── Tipo simples/pequeno? -> Cell<T>
        └── Tipo grande ou precisa emprestar &T/&mut T? -> RefCell<T>
```

## Alocação exclusiva no *heap* com `Box<T>` {#box}

`Box<T>` é o *smart pointer* mais simples da linguagem: guarda um ponteiro na *stack* que possui exclusivamente um valor alocado no *heap*. Quando o `Box` sai de escopo, ele executa o destrutor de `T` e devolve a memória ao alocador. Além do custo da própria alocação no *heap*, `Box<T>` não adiciona nenhuma contagem nem flag de controle.

Dois detalhes de layout garantidos pela documentação de `std::boxed` merecem destaque:
- Para tipos de tamanho zero (ZSTs, como `()`), `Box` **não** faz alocação real no *heap* (ele usa um ponteiro não nulo suficientemente alinhado).
- `Box` garante que nunca aloca mais do que `isize::MAX` bytes.
- Como o ponteiro interno nunca é nulo, o compilador aplica a **otimização de nicho** (*niche optimization*): `Option<Box<T>>` ocupa exatamente o mesmo tamanho que `Box<T>` (8 bytes em arquiteturas de 64 bits), representando `None` com o valor nulo.

### Quatro usos essenciais de `Box`

1. **Tipos recursivos:** uma variante como `enum Lista<T> { Cons(T, Lista<T>), Nil }` tem tamanho infinito em tempo de compilação. Envolver a recursão em `Box<Lista<T>>` substitui o aninhamento por um ponteiro de tamanho fixo conhecido.
2. **Objetos *trait* (`Box<dyn Trait>`):** quando você precisa de uma coleção heterogênea (como `Vec<Box<dyn Regra>>`) ou quer devolver um tipo concreto decidido apenas em tempo de execução. O ponteiro é um *fat pointer* (2 palavras de máquina: endereço do dado + endereço da *vtable*).
3. **Mover dados grandes sem copiar:** se uma `struct` ocupa vários kilobytes na *stack*, mantê-la dentro de um `Box` faz com que transferências de *ownership* copiem apenas 8 bytes (o ponteiro).
4. **Fatias e strings possuídas enxutas (`Box<[T]>` e `Box<str>`):** muita gente só descobre isso depois de medir o uso de memória de um servidor! Compare as estruturas em uma plataforma de 64 bits:
   - `Vec<T>` e `String` guardam **3 palavras** (24 bytes): `ptr`, `len` e `capacity`. Essa capacidade extra evita realocações enquanto você chama `.push()`.
   - `Box<[T]>` e `Box<str>` guardam apenas **2 palavras** (16 bytes): `ptr` e `len`, sem capacidade sobrando no *heap*! Se você monta uma lista ou tabela de strings uma única vez e depois apenas lê (como um dicionário, AST ou índice estático), chamar `.into_boxed_slice()` ou `.into_boxed_str()` libera memória tanto na estrutura quanto no *heap*.

```rust
use std::mem::size_of;

#[derive(Debug)]
enum Expr {
    Num(i64),
    Soma(Box<Expr>, Box<Expr>),
    Neg(Box<Expr>),
}

impl Expr {
    fn avaliar(&self) -> i64 {
        match self {
            Expr::Num(n) => *n,
            Expr::Soma(esq, dir) => esq.avaliar() + dir.avaliar(),
            Expr::Neg(e) => -e.avaliar(),
        }
    }
}

trait Filtro {
    fn aplicar(&self, x: i32) -> i32;
}

struct Somar(i32);
impl Filtro for Somar {
    fn aplicar(&self, x: i32) -> i32 {
        x + self.0
    }
}

struct Dobrar;
impl Filtro for Dobrar {
    fn aplicar(&self, x: i32) -> i32 {
        x * 2
    }
}

fn main() {
    // 1. Tipo recursivo.
    let expr = Expr::Soma(
        Box::new(Expr::Num(10)),
        Box::new(Expr::Neg(Box::new(Expr::Num(3)))),
    );
    assert_eq!(expr.avaliar(), 7);

    // 2. Coleção heterogênea via `Box<dyn Filtro>`.
    let pipeline: Vec<Box<dyn Filtro>> = vec![Box::new(Somar(5)), Box::new(Dobrar)];
    let resultado = pipeline.iter().fold(3, |acc, f| f.aplicar(acc));
    assert_eq!(resultado, 16);

    // 3. Otimização de nicho: `Option<Box<T>>` tem o mesmo tamanho de `Box<T>`.
    assert_eq!(size_of::<Option<Box<i64>>>(), size_of::<Box<i64>>());

    // 4. `Box<str>` e `Box<[T]>` economizam 1 palavra em 64 bits (sem `capacity`).
    assert!(size_of::<Box<str>>() < size_of::<String>());
    assert!(size_of::<Box<[i32]>>() < size_of::<Vec<i32>>());

    let mut texto = String::with_capacity(128);
    texto.push_str("imutável");
    let compacto: Box<str> = texto.into_boxed_str();
    assert_eq!(&*compacto, "imutável");

    // Desreferenciar um `Box` move o valor de volta para a stack.
    let caixa = Box::new(42_i32);
    let na_stack: i32 = *caixa;
    assert_eq!(na_stack, 42);
}
```

## Posse compartilhada em *thread* única: `Rc<T>` e `Weak<T>` {#rc-e-weak}

Quando o mesmo valor no *heap* precisa ter **múltiplos donos** (por exemplo, nós compartilhados de um grafo ou um tema visual lido por vários componentes de interface) dentro de uma única *thread*, entra `std::rc::Rc<T>` (*Reference Counted*).

Ao criar `Rc::new(valor)`, a `std` aloca no *heap* um bloco contendo o próprio `valor` e dois contadores internos armazenados em `Cell<usize>`:
- a contagem **forte** (`strong`), que diz quantos `Rc<T>` mantêm o valor vivo;
- a contagem **fraca** (`weak`), que diz quantos `Weak<T>` apenas observam a alocação.

Como esses contadores não usam operações atômicas de CPU, `Rc<T>` é mais rápido que `Arc<T>`, mas não implementa `Send` nem `Sync`. O compilador impede categoricamente que você envie um `Rc<T>` para outra *thread*.

### `Rc::clone(&x)` versus `x.clone()`

Ambas as chamadas fazem exatamente a mesma coisa: incrementam o contador `strong` e devolvem um novo ponteiro para a mesma alocação, sem duplicar `T`. A convenção idiomática em Rust prefere a sintaxe de função associada **`Rc::clone(&x)`** (assim como `Rc::downgrade(&x)`, `Rc::strong_count(&x)` e `Rc::weak_count(&x)`). Isso traz duas vantagens:
1. Deixa visualmente óbvio para quem lê o código que ali não existe uma cópia cara de dados.
2. Evita conflitos de nome com métodos próprios de `T` (já que `Rc<T>` implementa `Deref<Target = T>`).

Lembre-se também de que `Rc<T>` só entrega referências compartilhadas `&T`. Se você precisar alterar o conteúdo compartilhado, combine-o com mutabilidade interior: `Rc<RefCell<T>>` ou `Rc<Cell<T>>`. E se um dia quiser comportamento *clone-on-write* em `Rc`, existe `Rc::make_mut(&mut rc)`, que só clona o valor interno quando `strong_count > 1` (ou `weak_count > 0`).

### Evitando ciclos de referência com `Weak<T>`

Se um nó `A` guarda um `Rc` para `B` e `B` guarda um `Rc` para `A`, a contagem forte de ambos nunca chega a zero quando as variáveis externas saem de escopo. Isso causa um **vazamento de memória** (*memory leak*). Em Rust, vazar memória é considerado *seguro* (não causa *Undefined Behavior*), mas continua sendo um bug grave em programas de longa duração.

A solução é `std::rc::Weak<T>`, criado por `Rc::downgrade(&rc)`:

- `Weak<T>` **não** impede o destrutor de `T` de rodar quando `strong` cai para zero.
- Por isso, `Weak<T>` **não implementa `Deref`**: o valor pode já não existir! Para acessá-lo, você chama `weak.upgrade()`, que retorna `Option<Rc<T>>`.
- Um detalhe sutil da documentação oficial: enquanto houver pelo menos um `Weak<T>` vivo (`weak > 0`), o valor `T` já foi destruído (`drop`), **mas o bloco bruto de alocação** que guardava os contadores só é devolvido ao sistema operacional quando o último `Weak` também sair de escopo.

O exemplo clássico é uma árvore onde pais **possuem** filhos (`Rc`) e filhos apenas **apontam de volta** para o pai (`Weak`):

```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};

struct No {
    nome: &'static str,
    pai: RefCell<Weak<No>>,
    filhos: RefCell<Vec<Rc<No>>>,
}

impl No {
    fn novo(nome: &'static str) -> Rc<Self> {
        Rc::new(Self {
            nome,
            pai: RefCell::new(Weak::new()),
            filhos: RefCell::new(Vec::new()),
        })
    }

    fn adicionar_filho(pai: &Rc<Self>, filho: &Rc<Self>) {
        // O pai possui o filho (Rc); o filho apenas referencia o pai (Weak).
        *filho.pai.borrow_mut() = Rc::downgrade(pai);
        pai.filhos.borrow_mut().push(Rc::clone(filho));
    }
}

fn main() {
    let folha = No::novo("folha");
    assert_eq!(Rc::strong_count(&folha), 1);
    assert!(folha.pai.borrow().upgrade().is_none());

    {
        let raiz = No::novo("raiz");
        No::adicionar_filho(&raiz, &folha);

        assert_eq!(Rc::strong_count(&raiz), 1);
        assert_eq!(Rc::weak_count(&raiz), 1);
        assert_eq!(Rc::strong_count(&folha), 2);

        let pai_encontrado = folha.pai.borrow().upgrade().unwrap();
        assert_eq!(pai_encontrado.nome, "raiz");
        // Enquanto `pai_encontrado` vive, `strong_count` subiu temporariamente para 2.
        assert_eq!(Rc::strong_count(&raiz), 2);
    }

    // `raiz` saiu de escopo e foi desalocada; nenhum ciclo!
    assert_eq!(Rc::strong_count(&folha), 1);
    assert!(folha.pai.borrow().upgrade().is_none());
}
```

## Mutabilidade interior com `std::cell` {#mutabilidade-interior-cell}

Mutabilidade interior é a capacidade de modificar um dado mesmo quando você possui apenas uma referência compartilhada `&T`. Todo o módulo `std::cell` se apoia no tipo primitivo `UnsafeCell<T>`, mas expõe abstrações **100% seguras** para código em uma única *thread* (nenhuma delas é `Sync`).

### `Cell<T>`: zero *overhead* para tipos simples

`Cell<T>` é `#[repr(transparent)]` em volta de `UnsafeCell<T>`: não guarda contador nenhum e não faz checagens em tempo de execução. Como isso pode ser seguro sem checagens? Simples: **`Cell<T>` nunca entrega referências (`&T` ou `&mut T`) para o valor guardado lá dentro**! Ele só permite ler copiando o valor para fora (`get`, para `T: Copy`), substituir (`set`, `replace`), extrair deixando `Default::default()` (`take`), consumir (`into_inner`) ou aplicar uma função de transformação (`update`, estabilizado no Rust 1.88).

Como ninguém consegue segurar uma referência apontando para o interior de `Cell<T>`, sobrescrevê-lo jamais invalida ponteiros em uso. Prefira `Cell<T>` sempre que o tipo for pequeno (inteiros, booleanos, enums simples, `Option<usize>`).

### `RefCell<T>`: empréstimo dinâmico em tempo de execução

Quando `T` é grande demais para copiar ou não implementa `Copy` (como `Vec<T>` ou `HashMap<K, V>`), `RefCell<T>` entra em ação. Em vez de checar as regras de empréstimo em tempo de compilação, ele mantém um contador em tempo de execução:

- `borrow(&self)` retorna um guarda RAII `Ref<'_, T>` (comportamento de `&T`). Múltiplos `borrow()` simultâneos são permitidos.
- `borrow_mut(&self)` retorna um guarda RAII `RefMut<'_, T>` (comportamento de `&mut T`). Exige exclusividade total.
- Se você tentar violar a regra (por exemplo, chamar `borrow_mut()` enquanto ainda existe um `Ref` ou outro `RefMut` ativo), a *thread* entra em **`panic!`**.

Para cenários em que você prefere tratar o conflito sem pânico (por exemplo, uma lógica reentrante ou *callbacks*), use `try_borrow()` e `try_borrow_mut()`, que retornam `Result<Ref<'_, T>, BorrowError>` e `Result<RefMut<'_, T>, BorrowMutError>`.

> **Atenção:** A armadilha número um com `RefCell<T>` é deixar um guarda `RefMut` vivo além do necessário, especialmente dentro de uma mesma função ou ao chamar outra função que também tenta acessar o mesmo `RefCell`. Restrinja o tempo de vida do guarda criando um bloco `{ ... }` ou liberando-o explicitamente com `drop(guard)`.

### `OnceCell<T>` e `LazyCell<T, F>`

Muitas vezes você só precisa preencher um valor **uma única vez** e depois lê-lo por referência `&T` para sempre (pense em caches e inicializações sob demanda):

- **`OnceCell<T>`** (estabilizado no Rust 1.70) é um híbrido elegante entre `Cell` e `RefCell`: entrega `&T` diretamente sem precisar copiar o valor (como `Cell`) e **sem** checagens dinâmicas nem guardas `Ref` (como `RefCell`). Depois de preenchido com `set` (que devolve `Result<(), T>`) ou `get_or_init`, seu valor não muda mais, a menos que você tenha um `&mut OnceCell<T>` exclusivo (`get_mut`). Sua contraparte *thread-safe* é `std::sync::OnceLock<T>`.
- **`LazyCell<T, F>`** (estabilizado no Rust 1.80) simplifica o padrão em que toda chamada a `OnceCell::get_or_init` usaria sempre a mesma closure. Ele guarda o valor e a função inicializadora juntos e implementa `Deref<Target = T>`, inicializando o dado automaticamente na primeira desreferência. Sua contraparte *thread-safe* é `std::sync::LazyLock<T, F>`.

> **Importante:** Conforme alerta a documentação oficial de `LazyCell`, se a closure de inicialização entrar em pânico, a célula fica **envenenada de forma irrecuperável**: qualquer acesso futuro também causará `panic!` (ao contrário de `Mutex`, onde `PoisonError::into_inner` permite recuperação).

### Quando escolher mutabilidade interior

A documentação oficial de `std::cell` enfatiza que a mutabilidade herdada é sempre preferível, pois permite ao compilador raciocinar estaticamente sobre *aliasing*. A mutabilidade interior deve ser usada quando o design realmente exige uma destas três situações:

1. **Introduzir mutabilidade dentro de algo compartilhado/imutável:** como `Rc<RefCell<HashMap<K, V>>>` (em *thread* única) ou `Arc<Mutex<T>>` (entre *threads*).
2. **Detalhes de implementação de métodos logicamente imutáveis:** por exemplo, memoização/cache interno em um método que conceitualmente apenas consulta um objeto e recebe `&self` (caso clássico de `OnceCell` em um grafo).
3. **Implementações mutáveis de *traits* fixadas com `&self`:** o exemplo mais famoso está dentro da própria biblioteca padrão. `Clone::clone` recebe `&self`, e não `&mut self`; mesmo assim, `Rc<T>::clone` precisa incrementar o contador de referências `strong`, e consegue fazer isso justamente guardando `strong: Cell<usize>`.

```rust
use std::cell::{Cell, LazyCell, OnceCell, RefCell};
use std::collections::HashMap;
use std::rc::Rc;

struct Grafo {
    arestas: Vec<(usize, usize)>,
    // Cache transparente dentro de método `&self` (item 2 da doc oficial!).
    resumo_cache: OnceCell<usize>,
}

impl Grafo {
    fn novo(arestas: Vec<(usize, usize)>) -> Self {
        Self {
            arestas,
            resumo_cache: OnceCell::new(),
        }
    }

    fn total_vertices_estimado(&self) -> usize {
        *self.resumo_cache.get_or_init(|| {
            self.arestas
                .iter()
                .flat_map(|&(a, b)| [a, b])
                .max()
                .map_or(0, |m| m + 1)
        })
    }
}

fn main() {
    // 1. `Cell<T>` com `get`, `set`, `update` (1.88+) e `take`.
    let contador = Cell::new(1_u32);
    contador.set(5);
    contador.update(|v| v * 2);
    assert_eq!(contador.get(), 10);
    assert_eq!(contador.take(), 10);
    assert_eq!(contador.get(), 0);

    // 2. `Rc<RefCell<T>>` com escopo limitado e `try_borrow_mut`.
    let mapa = Rc::new(RefCell::new(HashMap::new()));
    let mapa_ref = Rc::clone(&mapa);

    {
        let mut escrita = mapa.borrow_mut();
        escrita.insert("rust", 2024);
        // Outro empréstimo mutável simultâneo falharia com `panic!` em `borrow_mut()`,
        // mas `try_borrow_mut()` devolve `Err` sem derrubar a thread.
        assert!(mapa_ref.try_borrow_mut().is_err());
        assert!(mapa_ref.try_borrow().is_err());
    } // `escrita` é liberado aqui.

    assert_eq!(mapa_ref.borrow().get("rust"), Some(&2024));

    // 3. `OnceCell<T>` para cache em `&self`.
    let grafo = Grafo::novo(vec![(0, 1), (1, 4)]);
    assert!(grafo.resumo_cache.get().is_none());
    assert_eq!(grafo.total_vertices_estimado(), 5);
    assert_eq!(grafo.resumo_cache.get(), Some(&5));

    // 4. `LazyCell<T>` inicializa automaticamente na primeira leitura via `Deref`.
    let configuracao = LazyCell::new(|| String::from("carregada-sob-demanda"));
    assert_eq!(&*configuracao, "carregada-sob-demanda");
}
```

## Clone-on-write com `Cow<'a, B>` {#cow}

Imagine uma função que recebe uma `&str` para normalizar espaços ou escapar caracteres especiais de HTML. Na imensa maioria das entradas, o texto já está limpo e não precisa de alteração nenhuma. Se a função sempre devolver `String`, pagará uma alocação no *heap* e uma cópia mesmo quando não mudou um único caractere! Por outro lado, se devolver apenas `&str`, não tem como retornar um texto modificado.

`std::borrow::Cow<'a, B>` (*Clone on Write*) resolve esse dilema com um `enum` direto e elegante:

```text
pub enum Cow<'a, B>
where
    B: 'a + ToOwned + ?Sized,
{
    Borrowed(&'a B),
    Owned(<B as ToOwned>::Owned),
}
```

O modelo mental é simples: **leia sempre de graça; clone/aloque somente no exato instante em que precisar modificar ou possuir o dado**.

- Como `Cow` implementa `Deref<Target = B>`, qualquer método de leitura (`len`, `starts_with`, `contains`, iteração) funciona de forma transparente nas duas variantes.
- Ao chamar `cow.to_mut()`, se o valor for `Borrowed(&'a B)`, o `Cow` chama `ToOwned::to_owned()` **uma única vez**, transforma-se em `Owned(B::Owned)` e devolve `&mut B::Owned`. Chamadas subsequentes a `to_mut()` não clonam de novo!
- Se você realmente precisar de um valor possuído no final, `cow.into_owned()` move o dado em `Owned` (custo zero) ou clona caso ainda esteja em `Borrowed`.

> **Nota:** Os métodos associados `Cow::is_borrowed` e `Cow::is_owned` ainda são experimentais (apenas *nightly*). Em Rust estável, inspecione a variante usando a macro `matches!(texto, Cow::Borrowed(_))` ou `match`.

### Quando *não* usar `Cow`

`Cow` não é bala de prata. Se quase 100% das chamadas precisarem modificar a entrada (ou se o tipo de destino for sempre mantido por muito tempo em uma `struct` independente de qualquer tempo de vida `'a`), usar `String` diretamente simplifica as assinaturas e evita o custo do discriminante do `enum` e da checagem de variante. Já quando você precisa de clone-on-write **compartilhado** entre vários donos com contagem de referências, `Rc::make_mut` e `Arc::make_mut` costumam se encaixar melhor.

A seguir, um exemplo prático de normalização de quebras de linha (`\r\n` -> `\n`) que realiza **zero alocações** para entradas que já usam `\n`:

```rust
use std::borrow::Cow;

fn normalizar_quebras(entrada: &str) -> Cow<'_, str> {
    if !entrada.contains("\r\n") {
        // Caminho rápido: nenhuma alocação nem cópia!
        Cow::Borrowed(entrada)
    } else {
        Cow::Owned(entrada.replace("\r\n", "\n"))
    }
}

fn tornar_nao_negativos(valores: &mut Cow<'_, [i32]>) {
    for i in 0..valores.len() {
        if valores[i] < 0 {
            // Só clona para um `Vec<i32>` na primeira modificação encontrada.
            valores.to_mut()[i] = -valores[i];
        }
    }
}

fn main() {
    let limpo = "linha 1\nlinha 2";
    let res_limpo = normalizar_quebras(limpo);
    assert!(matches!(res_limpo, Cow::Borrowed(_)));
    assert_eq!(res_limpo, limpo);

    let crlf = "linha 1\r\nlinha 2";
    let res_sujo = normalizar_quebras(crlf);
    assert!(matches!(res_sujo, Cow::Owned(_)));
    assert_eq!(res_sujo, "linha 1\nlinha 2");

    // Também funciona com slices `[T]` -> `Vec<T>`.
    let dados_ok = [1, 2, 3];
    let mut cow_ok = Cow::from(&dados_ok[..]);
    tornar_nao_negativos(&mut cow_ok);
    assert!(matches!(cow_ok, Cow::Borrowed(_)));

    let dados_neg = [1, -2, -5];
    let mut cow_neg = Cow::from(&dados_neg[..]);
    tornar_nao_negativos(&mut cow_neg);
    assert!(matches!(cow_neg, Cow::Owned(_)));
    assert_eq!(&*cow_neg, &[1, 2, 5]);
}
```

## Manipulação direta de memória e *ownership*: `std::mem` {#std-mem}

Apesar do nome lembrar programação de baixo nível, o módulo `std::mem` é um dos aliados mais usados no Rust **100% seguro** do dia a dia, especialmente quando você precisa reorganizar campos ou inspecionar o layout de seus tipos.

### O dilema de mover um campo a partir de `&mut self`

Todo programador Rust esbarra neste erro cedo ou tarde:

```rust,compile_fail
struct Buffer<T> {
    dados: Vec<T>,
}

impl<T> Buffer<T> {
    fn extrair(&mut self) -> Vec<T> {
        // Erro E0507: não é possível mover `self.dados` através de `&mut self`!
        let antigo = self.dados;
        self.dados = Vec::new();
        antigo
    }
}
```

Por que o compilador recusa isso se logo na linha seguinte você preenche `self.dados` novamente? Porque o Rust precisa garantir que, **em nenhum instante** (nem mesmo se ocorrer um pânico no meio do caminho), um campo acessível por `&mut self` fique em estado não inicializado. Caso contrário, o destrutor de `Buffer` tentaria liberar lixo de memória ao desenrolar a pilha!

As três funções clássicas de `std::mem` resolvem esse problema de maneira atômica para o compilador, sempre deixando um valor válido no lugar:

- **`std::mem::swap(&mut a, &mut b)`** (`const fn` desde 1.85): troca os valores de dois locais mutáveis sem destruir nem desinicializar nenhum deles.
- **`std::mem::replace(&mut dest, novo)`** (`const fn` desde 1.83): coloca `novo` em `dest` e devolve o valor anterior por posse. É a ferramenta ideal para máquinas de estado (`enum`) onde você precisa consumir os dados da variante antiga para construir a próxima variante!
- **`std::mem::take(&mut dest)`** (estável desde 1.40): atalho equivalente a `mem::replace(dest, T::default())`. Extrai o campo deixando um valor vazio/padrão no lugar, sem exigir `Clone`. (Para `Option<T>`, existe ainda o método dedicado `opt.take()`, que é muito legível.)

### `std::mem::drop`: sem mágica nenhuma

A definição inteira de `std::mem::drop` na biblioteca padrão cabe em uma linha:

```text
pub fn drop<T>(_x: T) {}
```

Ela simplesmente recebe o valor por posse e não faz nada: ao chegar à chave de fechamento, o destrutor normal de `T` roda imediatamente. É muito útil para soltar um `MutexGuard`, um `RefMut` de `RefCell` ou fechar um arquivo antes de seguir para a próxima etapa da mesma função.

> **Atenção:** Chamar `drop(x)` em um valor `Copy` ou em uma referência (`&mut guard`) **não** destrói o dado original! `drop(x)` apenas consome a cópia ou a própria referência, deixando o recurso original intacto até o fim do escopo.

### Inspecionando tamanho e alinhamento: `size_of` e `align_of`

As funções `std::mem::size_of::<T>()` e `std::mem::align_of::<T>()` (ambas `const fn` desde o Rust 1.24) retornam, em bytes, o tamanho ocupado por um valor de `T` e o alinhamento mínimo exigido pela ABI. Elas ajudam a entender três fatos essenciais da memória em Rust:

1. **Reordenação de campos (`repr(Rust)`):** por padrão, o Rust é livre para reorganizar os campos de uma `struct` na memória a fim de reduzir o preenchimento (*padding*) entre tipos de alinhamentos diferentes.
2. **Ponteiros finos versus *fat pointers*:** `&i32` e `Box<i32>` ocupam 1 palavra (8 bytes em 64 bits), enquanto `&str`, `&[T]` e `Box<dyn Trait>` ocupam 2 palavras (16 bytes em 64 bits), pois carregam também o comprimento ou o ponteiro para a *vtable*.
3. **Otimização de nicho em `Option`:** referências (`&T`), `Box<T>` e `std::num::NonZeroU32` não admitem o valor `0`, permitindo que `Option<...>` ocupe exatamente o mesmo tamanho do tipo interno.

```rust
use std::cell::RefCell;
use std::fmt::Debug;
use std::mem::{self, align_of, size_of};
use std::num::NonZeroU32;

struct Buffer<T> {
    dados: Vec<T>,
}

impl<T> Buffer<T> {
    // Funciona mesmo quando `T` não implementa `Clone` nem `Default`!
    fn drenar(&mut self) -> Vec<T> {
        mem::take(&mut self.dados)
    }
}

enum Conexao {
    Desconectada,
    Ativa { sessao: String },
}

impl Conexao {
    // `mem::replace` move `sessao` de dentro da variante antiga sem clonar.
    fn encerrar(&mut self) -> Option<String> {
        match mem::replace(self, Conexao::Desconectada) {
            Conexao::Desconectada => None,
            Conexao::Ativa { sessao } => Some(sessao),
        }
    }
}

#[allow(dead_code)]
struct Misturado {
    a: u8,
    b: u64,
    c: u8,
}

#[allow(dead_code)]
#[repr(C)]
struct MisturadoC {
    a: u8,
    b: u64,
    c: u8,
}

fn main() {
    // `mem::swap` sem precisar de variável temporária.
    let (mut x, mut y) = (String::from("primeiro"), String::from("segundo"));
    mem::swap(&mut x, &mut y);
    assert_eq!(x, "segundo");
    assert_eq!(y, "primeiro");

    // `mem::take` movendo campo de `&mut self`.
    let mut buf = Buffer { dados: vec![1, 2, 3] };
    assert_eq!(buf.drenar(), vec![1, 2, 3]);
    assert!(buf.dados.is_empty());

    // `mem::replace` em máquina de estados.
    let mut conn = Conexao::Ativa { sessao: String::from("abc-123") };
    assert_eq!(conn.encerrar(), Some(String::from("abc-123")));
    assert_eq!(conn.encerrar(), None);

    // `mem::drop` liberando um `RefMut` antecipadamente.
    let celula = RefCell::new(10);
    let mut mut_ref = celula.borrow_mut();
    *mut_ref += 5;
    mem::drop(mut_ref);
    assert_eq!(*celula.borrow(), 15);

    // Layout, padding, nicho e fat pointers (em 64 bits: 16 vs 24, 8 vs 16).
    assert_eq!(align_of::<Misturado>(), align_of::<u64>());
    assert!(size_of::<Misturado>() <= size_of::<MisturadoC>());
    assert_eq!(size_of::<Option<NonZeroU32>>(), size_of::<u32>());
    assert_eq!(size_of::<&str>(), 2 * size_of::<&i32>());
    assert_eq!(size_of::<Box<dyn Debug>>(), 2 * size_of::<Box<i32>>());
}
```

## Para saber mais na documentação oficial

- [`std::boxed`](https://doc.rust-lang.org/std/boxed/index.html) e [`Box`](https://doc.rust-lang.org/std/boxed/struct.Box.html)
- [`std::rc`](https://doc.rust-lang.org/std/rc/index.html), [`Rc`](https://doc.rust-lang.org/std/rc/struct.Rc.html) e [`Weak`](https://doc.rust-lang.org/std/rc/struct.Weak.html)
- [`std::cell`](https://doc.rust-lang.org/std/cell/index.html), [`Cell`](https://doc.rust-lang.org/std/cell/struct.Cell.html), [`RefCell`](https://doc.rust-lang.org/std/cell/struct.RefCell.html), [`OnceCell`](https://doc.rust-lang.org/std/cell/struct.OnceCell.html) e [`LazyCell`](https://doc.rust-lang.org/std/cell/struct.LazyCell.html)
- [`std::borrow::Cow`](https://doc.rust-lang.org/std/borrow/enum.Cow.html)
- [`std::mem`](https://doc.rust-lang.org/std/mem/index.html), [`swap`](https://doc.rust-lang.org/std/mem/fn.swap.html), [`replace`](https://doc.rust-lang.org/std/mem/fn.replace.html), [`take`](https://doc.rust-lang.org/std/mem/fn.take.html), [`drop`](https://doc.rust-lang.org/std/mem/fn.drop.html), [`size_of`](https://doc.rust-lang.org/std/mem/fn.size_of.html) e [`align_of`](https://doc.rust-lang.org/std/mem/fn.align_of.html)
