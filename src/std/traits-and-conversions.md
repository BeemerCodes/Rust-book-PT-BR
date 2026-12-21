# Traits Fundamentais e Conversões

Quando você escreve um novo `struct` ou `enum` em Rust, ele começa isolado do restante da linguagem: não pode ser copiado automaticamente, não sabe se comparar com outro valor do mesmo tipo, não tem um valor padrão e não se converte facilmente para tipos vizinhos. Quem constrói essa ponte entre os seus tipos e o ecossistema inteiro do Rust são as *traits* fundamentais da biblioteca padrão, reunidas nos módulos `std::clone`, `std::default`, `std::cmp`, `std::convert`, `std::borrow`, `std::ops` e `std::marker`.

Neste capítulo, você vai entender o modelo mental por trás de cada uma dessas *traits*, como elas interagem com *ownership* e alocação de memória, quando escolher uma alternativa em vez de outra e quais armadilhas costumam confundir até quem já escreve Rust há algum tempo.

> **Nota:** Se você está praticando com os exercícios do **Rustlings**, o [Apêndice H](../appendix-08-rustlings-guide.html)<!-- ignore --> reúne uma consulta rápida e direta sobre conversões (`as`, `From`, `Into`, `TryFrom`, `TryInto` e `FromStr`) complementar ao aprofundamento deste capítulo.

## Duplicação de valores: `Copy` e `Clone` {#copy-e-clone}

Em Rust, atribuir um valor a outra variável (`let y = x;`) ou passá-lo por valor para uma função segue, por padrão, a **semântica de movimentação** (*move semantics*). A propriedade (*ownership*) é transferida de `x` para `y`, e o compilador impede qualquer uso posterior de `x`.

Para alguns tipos simples, porém, mover a posse e invalidar a variável original seria incômodo e desnecessário. Pense em um número `i32` ou em uma coordenada `(f64, f64)`. É aí que entram duas *traits* complementares: `Copy` e `Clone`.

### O que realmente diferencia `Copy` de `Clone`

Por baixo dos panos, tanto um *move* quanto um *copy* podem copiar os bytes do valor na *stack* (ou serem totalmente eliminados pelo otimizador). A diferença prática está na **semântica garantida pelo compilador** e na **explicitude**:

- **`std::marker::Copy`** é uma *trait* marcadora, sem métodos próprios, que sinaliza: "duplicar os bits deste valor na memória é sempre seguro e barato". A cópia acontece de forma **implícita** em atribuições, passagens de argumento e retornos, e o seu comportamento não pode ser sobrescrito.
- **`std::clone::Clone`** define um método explícito `fn clone(&self) -> Self`. Chamar `.clone()` pode executar lógica arbitrária, como alocar um novo buffer no *heap* (caso de `String` e `Vec<T>`) ou apenas incrementar um contador interno (caso de `Rc<T>` e `Arc<T>`).

Como `Copy` exige `Clone` como *supertrait* (`pub trait Copy: Clone`), todo tipo `Copy` também é `Clone`. Nesse caso, a implementação de `clone` apenas retorna `*self`.

> **Atenção:** Chamar `.clone()` nem sempre faz uma cópia profunda (*deep copy*) dos dados. Quando um `struct` guarda um *smart pointer* compartilhado, como `Arc<Mutex<Estado>>` ou `Rc<RefCell<Dados>>`, um `#[derive(Clone)]` apenas cria um novo ponteiro para o **mesmo** estado compartilhado na memória. Ao modificar o dado pelo clone, o original também enxerga a alteração.

A *trait* `Clone` também oferece um método frequentemente esquecido: `clone_from(&mut self, source: &Self)`. Sua implementação padrão equivale a `*self = source.clone()`, mas tipos como `String` e `Vec<T>` o sobrescrevem para **reaproveitar o buffer já alocado** em `self`, evitando uma nova alocação no *heap* dentro de laços repetitivos.

### Quais tipos podem ser `Copy` (e quais não podem)

Um tipo pode implementar `Copy` se, e somente se, **todos** os seus campos também implementarem `Copy` e ele não implementar `Drop`:

- **Podem ser `Copy`:** inteiros, ponto flutuante, `bool`, `char`, tuplas e arrays de tipos `Copy`, referências compartilhadas `&T` (mesmo quando `T` não é `Copy`!) e structs/enums compostos apenas por esses tipos.
- **Não podem ser `Copy`:** `String`, `Vec<T>`, `Box<T>` (implementam `Drop` e gerenciam um buffer no *heap*; copiar apenas o ponteiro causaria liberação dupla, o temido *double free*), e referências mutáveis `&mut T` (duplicá-las violaria a exclusividade de escrita).

Tentar derivar `Copy` em um tipo que possui um campo não `Copy` ou um destrutor customizado resulta no erro de compilação `E0204`:

```rust,compile_fail
#[derive(Copy, Clone)]
struct ListaDePontos {
    pontos: Vec<(i32, i32)>,
}
```

### `#[derive(Copy, Clone)]` versus implementação manual em genéricos

Em tipos concretos, `#[derive(Copy, Clone)]` resolve quase tudo. Em tipos **genéricos**, porém, existe uma sutileza importante: a macro `#[derive(Copy, Clone)]` adiciona automaticamente a restrição `T: Copy` e `T: Clone` ao parâmetro de tipo `T`, mesmo que o tipo não armazene um `T` diretamente. Se você tiver um envoltório sobre uma referência compartilhada `&'a T` (ou sobre `PhantomData<T>`), implementar `Copy` e `Clone` manualmente permite copiar o envoltório independentemente de `T` ser `Copy`.

```rust
#[derive(Debug, Copy, Clone, PartialEq)]
struct Ponto {
    x: i32,
    y: i32,
}

// Envoltório sobre `&'a T`: sempre copiável, mesmo que `T` seja `String`.
#[derive(Debug)]
struct ReferenciaEtiquetada<'a, T> {
    etiqueta: &'static str,
    valor: &'a T,
}

impl<T> Copy for ReferenciaEtiquetada<'_, T> {}

impl<T> Clone for ReferenciaEtiquetada<'_, T> {
    fn clone(&self) -> Self {
        *self
    }
}

fn main() {
    let p1 = Ponto { x: 3, y: 4 };
    let p2 = p1; // Cópia implícita: `p1` continua válido.
    assert_eq!(p1, p2);

    let texto = String::from("Rust");
    let ref1 = ReferenciaEtiquetada {
        etiqueta: "linguagem",
        valor: &texto,
    };
    let ref2 = ref1; // Funciona mesmo com `String` não sendo `Copy`!
    assert_eq!(ref1.valor, "Rust");
    assert_eq!(ref2.etiqueta, "linguagem");

    // Reaproveitando alocação existente com `clone_from`.
    let mut destino = String::with_capacity(64);
    let capacidade_inicial = destino.capacity();
    destino.clone_from(&texto);
    assert_eq!(destino, "Rust");
    assert_eq!(destino.capacity(), capacidade_inicial);
}
```

> **Dica:** Para tipos muito grandes (por exemplo, um array `[u8; 4096]`), pense duas vezes antes de derivar `Copy`. Como cópias são invisíveis no código, fica fácil copiar kilobytes sem perceber dentro de uma passagem de função.

## Valores padrão com `Default` {#default}

A *trait* `std::default::Default` define um único método: `fn default() -> Self`. Ela responde à pergunta: "se ninguém especificar um valor, qual é o estado inicial sensato deste tipo?".

Na biblioteca padrão, `Default` aparece em toda parte: `0` para números, `false` para `bool`, `""` para `String`, coleções vazias para `Vec<T>` e `HashMap<K, V>`, e `None` para `Option<T>`. Além de servir como fábrica de valores iniciais, `Default` habilita métodos ergonômicos como `Option::unwrap_or_default`, `Vec::resize_with`, `mem::take` e `Cell::take`.

### Derivando e usando atualização de struct

Para `struct` cujos campos já implementam `Default`, basta usar `#[derive(Default)]`. Desde o Rust 1.62, você também pode derivar `Default` em `enum` marcando uma variante com `#[default]`. Quando um ou mais campos precisam de um valor inicial diferente do zero (como uma porta HTTP `8080` ou um tempo limite de 30 segundos), você implementa `Default` manualmente.

O uso mais idiomático no dia a dia combina `Default` com a **sintaxe de atualização de struct** (`..Default::default()`):

```rust
#[derive(Debug, Default, PartialEq, Eq)]
enum ModoLog {
    #[default]
    Compacto,
    Detalhado,
}

#[derive(Debug, PartialEq, Eq)]
struct ConfigServidor {
    host: String,
    porta: u16,
    timeout_segundos: u64,
    modo_log: ModoLog,
}

impl Default for ConfigServidor {
    fn default() -> Self {
        Self {
            host: String::from("127.0.0.1"),
            porta: 8080,
            timeout_segundos: 30,
            modo_log: ModoLog::default(),
        }
    }
}

fn main() {
    let config = ConfigServidor {
        porta: 3000,
        modo_log: ModoLog::Detalhado,
        ..Default::default()
    };

    assert_eq!(config.host, "127.0.0.1");
    assert_eq!(config.porta, 3000);
    assert_eq!(config.timeout_segundos, 30);
    assert_eq!(config.modo_log, ModoLog::Detalhado);

    let porta_opcional: Option<u16> = None;
    assert_eq!(porta_opcional.unwrap_or_default(), 0);
}
```

Há uma armadilha comum ao implementar `Default`: não force a *trait* em tipos que não têm um valor neutro óbvio (como um `Usuario` que exige identificador e e-mail válidos). Se você inventar uma string vazia ou um ID `0` fictício só para ter `Default`, corre o risco de esconder erros de validação em tempo de execução.

> **Nota:** Assim como ocorre com `Copy`, `#[derive(Default)]` em um tipo genérico `Caixa<T>` exige `T: Default`, mesmo quando a variante padrão não guarda um `T`. Em `Option<T>`, por exemplo, a biblioteca padrão implementa `Default` manualmente (retornando `None`) para não impor essa restrição a `T`.

## Comparação e ordenação {#comparacao-e-ordenacao}

O módulo `std::cmp` separa igualdade e ordenação em quatro *traits* em pares: uma versão **parcial** (onde nem todos os valores são comparáveis ou reflexivos) e uma versão **total** (que garante uma relação matemática completa).

| *Trait* | Operadores / método | Relação garantida | Exemplo que implementa | Exemplo que não implementa |
| :--- | :--- | :--- | :--- | :--- |
| `PartialEq<Rhs = Self>` | `==`, `!=` (`eq`, `ne`) | Simetria e transitividade | `i32`, `String`, `f64` | Closures, tipos sem igualdade |
| `Eq` (subtrait de `PartialEq`) | (sem métodos extras) | Reflexividade (`a == a`) | `i32`, `String`, `bool` | `f32`, `f64` |
| `PartialOrd<Rhs = Self>` | `<`, `<=`, `>`, `>=` (`partial_cmp -> Option<Ordering>`) | Ordem parcial consistente com `PartialEq` | `i32`, `String`, `f64` | `HashMap<K, V>` |
| `Ord` (subtrait de `Eq + PartialOrd`) | `cmp -> Ordering`, `min`, `max`, `clamp` | Ordem total (tricotomia: `<`, `==` ou `>`) | `i32`, `String`, `usize` | `f32`, `f64` |

### `Ordering` e `Reverse<T>`

O método `Ord::cmp` devolve `std::cmp::Ordering`, um `enum` com representação `#[repr(i8)]` e três variantes: `Less = -1`, `Equal = 0` e `Greater = 1`. Um recurso muito útil ao ordenar por múltiplos critérios é encadear comparações com `.then(...)` ou `.then_with(...)`: se o primeiro critério resultar em `Ordering::Equal`, o próximo é avaliado; caso contrário, o resultado já é decidido imediatamente.

Já `std::cmp::Reverse<T>` é um envoltório `#[repr(transparent)]` que inverte a ordem de `T`. Ele brilha em `slice::sort_by_key`, especialmente quando você precisa misturar critérios crescentes e decrescentes em uma tupla, pois `sort_by_key` evita o trabalho de escrever um `sort_by` longo.

### Por que `f64` não implementa `Eq` nem `Ord`?

No padrão IEEE 754 de ponto flutuante existe o valor especial `NaN` (*Not a Number*, resultado de operações como `0.0 / 0.0`). Por definição do padrão, `NaN != NaN` e qualquer comparação com `NaN` (`NaN < 1.0`, `NaN > 1.0`, `NaN == 1.0`) é falsa.

- Isso viola a **reflexividade** exigida por `Eq` (`a == a` deve ser sempre verdadeiro).
- Isso viola a **tricotomia** exigida por `Ord` (para quaisquer `a` e `b`, exatamente um entre `a < b`, `a == b` ou `a > b` deve ser verdadeiro).

Por causa disso, `f64::partial_cmp(&f64::NAN)` devolve `None`. E como consequência direta:
1. Você **não** pode usar `f64` diretamente como chave de `HashMap` ou `BTreeMap` (essas coleções exigem `Eq` ou `Ord`).
2. Você **não** pode chamar `vec_de_floats.sort()`. Em vez disso, use `vec_de_floats.sort_by(f64::total_cmp)` (ou `.sort_by(|a, b| a.total_cmp(b))`), que define uma ordenação total determinística tratando inclusive `-0.0`, `+0.0` e `NaN`.

### Contrato de consistência (e o perigo de misturar `derive` e `impl` manual)

`Eq` não tem métodos: é uma promessa sua ao ecossistema. O compilador não consegue verificar se sua implementação manual de `PartialEq`, `Eq`, `PartialOrd`, `Ord` e `Hash` concorda entre si. Uma armadilha clássica é usar `#[derive(PartialEq, Eq)]` (que compara **todos** os campos) e implementar `Ord` manualmente comparando apenas um campo (como `prioridade`). Isso faz `a.cmp(&b) == Ordering::Equal` enquanto `a != b`, quebrando buscas binárias e árvores ordenadas. Violá-lo não gera *Undefined Behavior*, mas gera erros lógicos sutis e difíceis de rastrear.

```rust
use std::cmp::{Ordering, Reverse};

#[derive(Debug, Eq)]
struct Tarefa {
    id: u32,
    prioridade: u8, // Maior número = mais urgente
    nome: &'static str,
}

// `PartialEq`, `PartialOrd` e `Ord` concordam entre si: comparam primeiro
// prioridade (decrescente) e desempatam por nome e id.
impl PartialEq for Tarefa {
    fn eq(&self, other: &Self) -> bool {
        self.cmp(other) == Ordering::Equal
    }
}

impl PartialOrd for Tarefa {
    fn partial_cmp(&self, other: &Self) -> Option<Ordering> {
        Some(self.cmp(other))
    }
}

impl Ord for Tarefa {
    fn cmp(&self, other: &Self) -> Ordering {
        other
            .prioridade
            .cmp(&self.prioridade)
            .then_with(|| self.nome.cmp(other.nome))
            .then_with(|| self.id.cmp(&other.id))
    }
}

fn main() {
    let mut fila = vec![
        Tarefa { id: 1, prioridade: 2, nome: "Documentar" },
        Tarefa { id: 2, prioridade: 5, nome: "Corrigir bug" },
        Tarefa { id: 3, prioridade: 5, nome: "Atualizar CI" },
    ];

    fila.sort();
    assert_eq!(fila[0].id, 3);
    assert_eq!(fila[1].id, 2);
    assert_eq!(fila[2].id, 1);

    // Usando `Reverse` para inverter parte da chave sem reescrever `Ord`.
    let mut numeros = vec![1, 2, 3, 4, 5, 6];
    numeros.sort_by_key(|&n| (n > 3, Reverse(n)));
    assert_eq!(numeros, vec![3, 2, 1, 6, 5, 4]);

    // `f64` e `NaN`: `PartialEq` existe, mas `Eq`/`Ord` não.
    let nan = f64::NAN;
    assert!(nan != nan);
    assert_eq!(nan.partial_cmp(&1.0), None);

    let mut medidas = vec![3.5_f64, f64::NAN, -1.2, 2.0];
    medidas.sort_by(f64::total_cmp);
    assert_eq!(medidas[0], -1.2);
    assert!(medidas[3].is_nan());
}
```

## Conversões infalíveis: `From` e `Into` {#from-e-into}

No módulo `std::convert`, as *traits* `From<T>` e `Into<T>` representam conversões **de valor para valor** (consomem a entrada) que **não falham**:

```text
pub trait From<T>: Sized { fn from(value: T) -> Self; }
pub trait Into<T>: Sized { fn into(self) -> T; }
```

A regra de ouro da biblioteca padrão é direta:

1. **Ao definir tipos e bibliotecas, implemente `From<Origem> for Destino`.** Não implemente `Into` manualmente.
2. **A biblioteca padrão fornece uma implementação genérica (*blanket impl*):** se `Destino: From<Origem>`, então `Origem: Into<Destino>` passa a existir automaticamente. Além disso, `From` e `Into` são reflexivas: todo tipo `T` se converte em si mesmo.
3. **Ao escrever assinaturas de funções genéricas, prefira limitar por `Into<T>`** (como `impl Into<String>`), pois assim sua função aceita tanto tipos que implementam `From` quanto eventuais implementações diretas de `Into` (comuns em código antigo anterior ao Rust 1.41, quando a regra de coerência ainda impedia certas implementações de `From` para tipos externos).

### Cuidados com `as`, inferência e `impl Into<String>`

Duas dúvidas aparecem o tempo todo:

- **`From` versus `as`:** o operador `as` faz *cast* primitivo e pode **truncar bits ou perder precisão silenciosamente** (por exemplo, `300_i32 as u8` vira `44`). Use `From` apenas para conversões que preservam o significado sem falha (como `u32::from(42_u8)`). Quando houver risco de perda ou erro, use `TryFrom`.
- **Inferência de tipo em `.into()`:** como um mesmo tipo pode se converter em vários destinos, `let x = "ola".into();` é ambíguo sem anotação de tipo (`let x: String = "ola".into();`). Quando o destino não estiver claro pelo contexto, `String::from("ola")` costuma deixar a leitura mais imediata.
- **Custo de `impl Into<String>`:** uma função `fn registrar(msg: impl Into<String>)` só compensa quando você realmente precisa **reter a posse** de uma `String` (por exemplo, guardá-la em um `struct`). Se você só precisa ler o texto, prefira `msg: &str`: evita monomorfização extra e impede alocações desnecessárias caso quem chama passe um literal `&'static str`.

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
struct NomeUsuario(String);

impl From<String> for NomeUsuario {
    fn from(valor: String) -> Self {
        Self(valor)
    }
}

impl From<&str> for NomeUsuario {
    fn from(valor: &str) -> Self {
        Self(valor.to_owned())
    }
}

fn criar_perfil(nome: impl Into<NomeUsuario>) -> NomeUsuario {
    // `.into()` funciona graças à implementação genérica derivada de `From`.
    nome.into()
}

fn main() {
    let a = NomeUsuario::from("ana");
    let b: NomeUsuario = String::from("ana").into();
    let c = criar_perfil("ana");

    assert_eq!(a, b);
    assert_eq!(b, c);

    // Alargamento inteiro sem perda com `From`.
    let pequeno: u8 = 200;
    let grande = u32::from(pequeno);
    assert_eq!(grande, 200);
}
```

## Conversões falíveis: `TryFrom` e `TryInto` {#tryfrom-e-tryinto}

Quando uma conversão pode falhar por causa de dados inválidos ou fora do intervalo permitido, usar `From` forçaria você a entrar em pânico (`panic!`) ou a devolver um valor mágico incorreto. Para isso existem `TryFrom<T>` e `TryInto<T>`, estabilizadas no Rust 1.34 e incluídas automaticamente no *prelude* desde a Edição 2021 (portanto também disponíveis sem `use` na **Edição 2024**).

```text
pub trait TryFrom<T>: Sized {
    type Error;
    fn try_from(value: T) -> Result<Self, Self::Error>;
}
```

A simetria com `From`/`Into` é completa:

- Implemente sempre `TryFrom<Origem> for Destino`. A biblioteca padrão fornece `TryInto` automaticamente.
- Em assinaturas genéricas, prefira limitar por `TryInto`.
- Todo tipo que já implementa `From<T>` recebe automaticamente `TryFrom<T, Error = std::convert::Infallible>`, indicando que o erro é impossível em tempo de execução.

### `TryFrom` versus `FromStr` (`.parse()`)

Para converter uma string `&str` em um tipo (como `"42".parse::<i32>()`), a *trait* idiomática é `std::str::FromStr`. Já `TryFrom` serve para conversões entre **quaisquer tipos**, inclusive reduções numéricas seguras como `u8::try_from(valor_i32)` ou validações de invariantes de domínio (*newtypes*).

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
struct Porcentagem(u8);

#[derive(Debug, PartialEq, Eq)]
enum ErroPorcentagem {
    Negativa(i32),
    AcimaDeCem(i32),
}

impl TryFrom<i32> for Porcentagem {
    type Error = ErroPorcentagem;

    fn try_from(valor: i32) -> Result<Self, Self::Error> {
        if valor < 0 {
            Err(ErroPorcentagem::Negativa(valor))
        } else if valor > 100 {
            Err(ErroPorcentagem::AcimaDeCem(valor))
        } else {
            // Agora sabemos com certeza que 0 <= valor <= 100.
            Ok(Self(valor as u8))
        }
    }
}

fn aplicar_desconto(preco: f64, desconto: impl TryInto<Porcentagem, Error = ErroPorcentagem>) -> Result<f64, ErroPorcentagem> {
    let pct = desconto.try_into()?;
    Ok(preco * (1.0 - f64::from(pct.0) / 100.0))
}

fn main() {
    // Na Edição 2024, `TryFrom` e `TryInto` já vêm no prelude!
    assert_eq!(Porcentagem::try_from(25), Ok(Porcentagem(25)));
    assert_eq!(Porcentagem::try_from(-5), Err(ErroPorcentagem::Negativa(-5)));
    assert_eq!(Porcentagem::try_from(120), Err(ErroPorcentagem::AcimaDeCem(120)));

    let final_preco = aplicar_desconto(200.0, 15).unwrap();
    assert!((final_preco - 170.0).abs() < f64::EPSILON);

    // Conversão numérica segura no lugar do `as` que trunca silenciosamente.
    assert!(u8::try_from(300_i32).is_err());
    assert_eq!(u8::try_from(255_i32), Ok(255));
}
```

## Referências baratas sem alocação: `AsRef` e `AsMut` {#asref-e-asmut}

Enquanto `From` e `Into` consomem o valor de entrada para produzir outro valor, `AsRef<T: ?Sized>` e `AsMut<T: ?Sized>` fazem conversões **baratas e infalíveis de referência para referência**, sem mover *ownership* e sem alocar memória no *heap*.

O caso clássico é uma função que recebe um caminho de arquivo ou um trecho de texto: em vez de obrigar o chamador a passar exatamente `&Path` (ou `PathBuf`), você declara `caminho: impl AsRef<Path>`. Assim, a mesma função aceita `&str`, `String`, `&Path`, `PathBuf`, `&OsStr`, `OsString` e `Cow<'_, Path>` sem copiar um único byte!

### Detalhes sutis e armadilhas de `AsRef`

A documentação oficial de `std::convert::AsRef` destaca três comportamentos importantes:

1. **Auto-desreferência para referências:** se `T: AsRef<U>`, então `&T` e `&mut T` também implementam `AsRef<U>`. Isso permite passar `&&String` ou `&mut PathBuf` tranquilamente.
2. **Sem reflexividade universal:** ao contrário de `From` e `Borrow`, **não existe** uma implementação genérica `impl<T: ?Sized> AsRef<T> for T` na biblioteca padrão, pois ela conflitaria com a implementação de auto-desreferência para `&T` nas regras de coerência do compilador. Por isso, tipos da `std` adicionam `impl AsRef<Self>` caso a caso (por exemplo, `str: AsRef<str>` e `Path: AsRef<Path>`).
3. **Não use `.as_ref()` apenas para desreferenciar:** se você tem `let x = Box::new(5_i32);`, prefira a coerção de `Deref` (`let y: &i32 = &x;`) em vez de `x.as_ref()`.

Já `AsMut<T>` é o espelho mutável de `AsRef<T>`, excelente para funções que precisam alterar uma fatia `&mut [T]` vinda de `&mut [T]`, `&mut Vec<T>`, `&mut Box<[T]>` ou `&mut [T; N]`.

```rust
use std::path::Path;

fn tem_extensao_rs(caminho: impl AsRef<Path>) -> bool {
    caminho.as_ref().extension().and_then(|ext| ext.to_str()) == Some("rs")
}

fn contar_palavras(texto: impl AsRef<str>) -> usize {
    texto.as_ref().split_whitespace().count()
}

fn zerar_negativos(mut valores: impl AsMut<[i32]>) {
    for v in valores.as_mut() {
        if *v < 0 {
            *v = 0;
        }
    }
}

fn main() {
    let owned_path = std::path::PathBuf::from("src/main.rs");
    assert!(tem_extensao_rs("src/lib.rs"));
    assert!(tem_extensao_rs(String::from("teste.rs")));
    assert!(tem_extensao_rs(&owned_path));
    assert!(!tem_extensao_rs(Path::new("Cargo.toml")));

    let frase = String::from("Rust sem alocação extra");
    assert_eq!(contar_palavras(&frase), 4);
    assert_eq!(contar_palavras("apenas uma frase"), 3);

    let mut vetor = vec![-3, 4, -1, 7];
    let mut array = [-5, 2, 0];
    zerar_negativos(&mut vetor);
    zerar_negativos(&mut array);
    assert_eq!(vetor, vec![0, 4, 0, 7]);
    assert_eq!(array, [0, 2, 0]);
}
```

## Equivalência estrutural e clonagem de emprestados: `Borrow` e `ToOwned` {#borrow-e-toowned}

Quem chega ao Rust costuma se perguntar: "se o meu mapa é `HashMap<String, i32>`, por que eu consigo chamar `mapa.get("chave")` passando `&str` sem alocar uma `String`?". E a pergunta seguinte quase sempre é: "por que a biblioteca padrão usa `Borrow<Q>` aí em vez de `AsRef<Q>`?".

Veja a assinatura real de `HashMap::get`:

```text
pub fn get<Q>(&self, k: &Q) -> Option<&V>
where
    K: Borrow<Q>,
    Q: Hash + Eq + ?Sized,
```

A resposta está no **contrato semântico**. `Borrow<Borrowed>` tem exatamente a mesma forma de método que `AsRef<T>` (`fn borrow(&self) -> &Borrowed`), mas impõe uma garantia adicional rígida: **as implementações de `Eq`, `Ord` e `Hash` do valor possuído e do valor emprestado devem ser estritamente equivalentes**. Em outras palavras, se `x` e `y` são `String`, então `x.borrow() == y.borrow()` precisa coincidir com `x == y`, e o hash calculado sobre `&str` precisa ser idêntico ao hash calculado sobre `String`.

Se `HashMap::get` aceitasse `AsRef<Q>`, alguém poderia implementar `AsRef<str>` em um `struct Usuario { id: u64, nome: String }` devolvendo apenas `&self.nome`, enquanto `Eq` e `Hash` usam `id` e `nome`. A busca no mapa procuraria pelo hash do nome em um balde onde a chave foi inserida com o hash de `(id, nome)`, quebrando silenciosamente!

Por essa mesma razão, um tipo que compara strings ignorando maiúsculas e minúsculas (como um `struct CaseInsensitiveString(String)`) **não** deve implementar `Borrow<str>`: o `str` padrão diferencia `"Rust"` de `"rust"` em `Eq` e `Hash`, violando o contrato.

> **Dica:** Se você só precisa emprestar um campo ou uma visão de referência e **não** exige equivalência de `Eq`/`Ord`/`Hash`, implemente `AsRef<T>`, não `Borrow<T>`. Lembre-se também de que `Borrow` possui uma implementação reflexiva para todo `T: ?Sized` (`impl<T: ?Sized> Borrow<T> for T`), permitindo que uma função `fn f<T: Borrow<str>>(s: T)` aceite tanto `String`, `&String` quanto `&str`.

### Comparando as *traits* de conversão e referência

| *Trait* | Assinatura principal | Consome? | Pode falhar? | Custo típico | Contrato extra |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `From<T>` / `Into<T>` | `from(T) -> Self` / `into(self) -> T` | Sim | Não | Variável (pode alocar) | Conversão sem perda de valor |
| `TryFrom<T>` / `TryInto<T>` | `try_from(T) -> Result<Self, Error>` | Sim | Sim (`Result`) | Variável | Valida invariantes / limites |
| `AsRef<T>` / `AsMut<T>` | `as_ref(&self) -> &T` | Não | Não | Barato (zero alocação) | Nenhum; ideal para vários tipos de entrada |
| `Borrow<T>` / `BorrowMut<T>` | `borrow(&self) -> &T` | Não | Não | Barato (zero alocação) | `Eq`, `Ord` e `Hash` devem coincidir |
| `Deref` / `DerefMut` | `deref(&self) -> &Self::Target` | Não | Não | Barato (zero alocação) | Coerção implícita; reservado a *smart pointers* |

### `ToOwned`: generalizando `Clone` para dados emprestados

`Clone` vai sempre de `&T` para `T`, o que exige que `T` seja `Sized`. Você não consegue chamar `Clone::clone` em um `str` ou `[i32]` para obter uma `String` ou `Vec<i32>`.

`std::borrow::ToOwned` resolve exatamente essa lacuna:

```text
pub trait ToOwned {
    type Owned: Borrow<Self>;
    fn to_owned(&self) -> Self::Owned;
    fn clone_into(&self, target: &mut Self::Owned) { ... }
}
```

Por meio dela, `&str` produz `String`, `&[T]` produz `Vec<T>` e `&Path` produz `PathBuf`, e o tipo resultante sempre satisfaz `Owned: Borrow<Self>`, fechando o ciclo com `Borrow`. É exatamente esse par (`Borrow` + `ToOwned`) que sustenta o *smart pointer* `Cow<'a, B>` no próximo capítulo. E o método `clone_into` (estabilizado no Rust 1.63) é a versão generalizada de `Clone::clone_from`, permitindo copiar dados de `&str` para uma `String` já existente sem realocar.

```rust
use std::borrow::Borrow;
use std::collections::HashMap;

#[derive(Debug, PartialEq, Eq, Hash)]
struct ChaveConfig(String);

// Seguro: `Eq`, `Ord` e `Hash` de `ChaveConfig` delegam diretamente para `String`/`str`.
impl Borrow<str> for ChaveConfig {
    fn borrow(&self) -> &str {
        self.0.as_str()
    }
}

fn main() {
    let mut configs = HashMap::new();
    configs.insert(ChaveConfig(String::from("tema")), "escuro");
    configs.insert(ChaveConfig(String::from("idioma")), "pt-BR");

    // Busca sem alocar uma nova `String` nem criar um `ChaveConfig`!
    assert_eq!(configs.get("tema"), Some(&"escuro"));
    assert_eq!(configs.get("fonte"), None);

    // `ToOwned` e `clone_into` reaproveitando capacidade existente.
    let mut buffer = String::with_capacity(32);
    let cap_antes = buffer.capacity();
    "olá, Rust".clone_into(&mut buffer);
    assert_eq!(buffer, "olá, Rust");
    assert_eq!(buffer.capacity(), cap_antes);
}
```

## Operadores, *smart pointers* e closures: `std::ops` {#operadores-e-closures}

Em Rust, sobrecarga de operadores não é mágica da sintaxe: quase todo operador é açúcar sintático para uma *trait* em `std::ops`. Por outro lado, apenas operadores respaldados por *traits* podem ser sobrecarregados. O operador de atribuição `=` não pode (ele sempre move ou copia), e os operadores lógicos de curto-circuito `&&` e `||` também não.

A recomendação central da documentação oficial é manter o princípio da menor surpresa: implemente `Add` apenas quando a operação fizer sentido como adição, respeitando expectativas de precedência e associatividade.

### `Add`, `Index` e `IndexMut`

- **`Add<Rhs = Self>`** define o tipo associado `Output` e o método `add(self, rhs: Rhs) -> Self::Output`. Repare que ele consome os operandos por valor! Para tipos que não são `Copy` (como vetores matemáticos grandes ou matrizes), costuma ser uma excelente ideia implementar `Add` também para referências (`impl Add<&Vetor> for &Vetor`), evitando clones em expressões como `&a + &b`.
- **`Index<Idx>` e `IndexMut<Idx>`** respaldam a sintaxe `container[idx]`. Em contexto imutável, `container[idx]` equivale a `*container.index(idx)`. Como o método precisa retornar `&Self::Output` (uma referência para algo que já vive dentro do contêiner), não é possível usar `Index` para devolver valores recém-calculados. Para esses casos, crie um método comum `.get(...)` ou `.calcular(...)`.

### `Deref`, `DerefMut` e `Drop`

- **`Deref` e `DerefMut`** permitem usar `*valor` e acionam a **coerção de `Deref`**: um `&T` se converte silenciosamente em `&U` (quando `T: Deref<Target = U>`), e todos os métodos de `U` com receptor `&self` ficam acessíveis diretamente em `T`. Como o compilador insere chamadas a `deref` de forma invisível, **não** abuse de `Deref` para simular herança entre structs de negócio. Reserve `Deref` para *smart pointers* (`Box`, `Rc`, `Cow`, `Ref`) e envoltórios transparentes cujo papel principal é dar acesso ao tipo interno.
- **`Drop`** executa código customizado no destrutor do valor. O Rust garante que variáveis locais são destruídas na ordem inversa à de declaração (LIFO) e campos de uma `struct` na ordem em que foram declarados. Você nunca chama `.drop()` diretamente (isso deixaria o valor parcialmente destruído antes do fim do escopo); para antecipar a liberação, passe o valor por posse para `std::mem::drop(x)`.

### A hierarquia das closures: `Fn`, `FnMut` e `FnOnce`

Closures e ponteiros de função implementam automaticamente uma ou mais das três *traits* de chamada em `std::ops`, formando uma hierarquia onde toda `Fn` é também `FnMut`, e toda `FnMut` é também `FnOnce`:

- **`FnOnce`**: pode ser chamada ao menos uma vez, pois recebe `self` por valor e pode consumir variáveis capturadas. Use como restrição quando sua função executa o *callback* uma única vez (como `Option::unwrap_or_else`).
- **`FnMut`**: recebe `&mut self`, podendo mutar o estado capturado entre chamadas repetidas. Use em laços e iteradores (como `Iterator::for_each`).
- **`Fn`**: recebe `&self`, podendo ser chamada repetidamente e até de forma compartilhada sem mutar estado (como `Iterator::filter`).

A regra de ouro para APIs é aceitar o limite **menos restritivo** possível: se você só chama o *callback* uma vez, peça `FnOnce`, não `Fn`. Assim você aceita o maior leque de closures de quem chama.

### Intervalos: `Range`, `RangeInclusive` e `RangeBounds`

A sintaxe `inicio..fim` cria um `std::ops::Range<Idx>` (fechado no início, aberto no fim, vazio quando `start >= end`). Já `inicio..=fim` cria um `std::ops::RangeInclusive<Idx>` (fechado nos dois extremos, vazio quando `start > end`).

Note um detalhe prático importante: `Range<u8>` não consegue representar todos os 256 valores de `u8` (pois o fim exclusivo teria que ser `256`), enquanto `RangeInclusive<u8>` (`0..=255`) representa todos sem problema. Se você quiser que uma função sua aceite **qualquer** sintaxe de intervalo (`..`, `a..`, `..b`, `..=c`, `a..b`, `a..=b`), receba um genérico `R: RangeBounds<T>` e consulte `start_bound()` / `end_bound()` (com o enum `Bound`) ou `.contains(&x)`.

```rust
use std::cell::RefCell;
use std::ops::{Add, Deref, DerefMut, Index, RangeBounds};

#[derive(Debug, Clone, Copy, PartialEq)]
struct Vetor2D {
    x: f64,
    y: f64,
}

impl Add for Vetor2D {
    type Output = Self;
    fn add(self, rhs: Self) -> Self::Output {
        Self { x: self.x + rhs.x, y: self.y + rhs.y }
    }
}

// Sobrecarga também para referências, útil para tipos não `Copy`.
impl Add for &Vetor2D {
    type Output = Vetor2D;
    fn add(self, rhs: Self) -> Self::Output {
        Vetor2D { x: self.x + rhs.x, y: self.y + rhs.y }
    }
}

impl Index<usize> for Vetor2D {
    type Output = f64;
    fn index(&self, idx: usize) -> &Self::Output {
        match idx {
            0 => &self.x,
            1 => &self.y,
            _ => panic!("índice inválido para Vetor2D: {idx}"),
        }
    }
}

struct Etiqueta(String);

impl Deref for Etiqueta {
    type Target = str;
    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

impl DerefMut for Etiqueta {
    fn deref_mut(&mut self) -> &mut Self::Target {
        &mut self.0
    }
}

struct RastreadorDrop<'a> {
    nome: &'static str,
    // `RefCell` permite registro compartilhado no exemplo (detalhado no próximo capítulo).
    log: &'a RefCell<Vec<&'static str>>,
}

impl Drop for RastreadorDrop<'_> {
    fn drop(&mut self) {
        self.log.borrow_mut().push(self.nome);
    }
}

fn executar_uma_vez<R>(f: impl FnOnce() -> R) -> R {
    f()
}

fn repetir_tres_vezes(mut f: impl FnMut(usize)) {
    for i in 0..3 {
        f(i);
    }
}

fn filtrar_no_intervalo<T: PartialOrd>(valores: &[T], faixa: impl RangeBounds<T>) -> Vec<&T> {
    valores.iter().filter(|v| faixa.contains(v)).collect()
}

fn main() {
    let a = Vetor2D { x: 1.0, y: 2.0 };
    let b = Vetor2D { x: 3.0, y: 4.0 };
    assert_eq!(a + b, Vetor2D { x: 4.0, y: 6.0 });
    assert_eq!((&a + &b)[1], 6.0);

    let mut etq = Etiqueta(String::from("rust"));
    etq.make_ascii_uppercase(); // Usa `DerefMut` para `str::make_ascii_uppercase`.
    assert_eq!(&*etq, "RUST");

    let ordem_drop = RefCell::new(Vec::new());
    {
        let _primeiro = RastreadorDrop { nome: "primeiro", log: &ordem_drop };
        let _segundo = RastreadorDrop { nome: "segundo", log: &ordem_drop };
    }
    assert_eq!(*ordem_drop.borrow(), vec!["segundo", "primeiro"]);

    // Closure que move uma `String` só implementa `FnOnce`.
    let mensagem = String::from("consumida");
    let retorno = executar_uma_vez(move || mensagem);
    assert_eq!(retorno, "consumida");

    // Closure que muta contador implementa `FnMut`.
    let mut soma = 0;
    repetir_tres_vezes(|i| soma += i);
    assert_eq!(soma, 3);

    let nums = [1, 3, 5, 7, 9];
    assert_eq!(filtrar_no_intervalo(&nums, 3..7), vec![&3, &5]);
    assert_eq!(filtrar_no_intervalo(&nums, 3..=7), vec![&3, &5, &7]);
    assert_eq!(filtrar_no_intervalo(&nums, ..=3), vec![&1, &3]);
}
```

## Traits marcadores e propriedades de tipos: `std::marker` {#traits-marcadores}

As *traits* e tipos de `std::marker` não descrevem **o que um tipo faz**, mas **quais propriedades fundamentais ele satisfaz** perante o compilador.

### `Sized` e `?Sized`

Por padrão, todo parâmetro genérico `T` em Rust recebe a restrição implícita `T: Sized`, garantindo que seu tamanho em bytes é constante e conhecido em tempo de compilação. Tipos sem tamanho conhecido em compilação, chamados *dynamically sized types* (DSTs), incluem `str`, `[T]` e `dyn Trait`: eles só podem ser manipulados atrás de uma indireção (como `&str`, `&[T]` ou `Box<dyn Trait>`).

Quando uma função genérica sabe lidar com DSTs (por exemplo, recebe apenas `&T`), ela relaxa a restrição escrevendo `T: ?Sized`. A única exceção em que `Sized` **não** é implícito é o tipo `Self` de uma *trait*, justamente para permitir objetos *trait* (`dyn MinhaTrait`), propriedade hoje chamada de *dyn compatibility* (antigamente *object safety*).

### `Send` e `Sync`

`Send` e `Sync` são *auto traits* `unsafe` implementadas automaticamente pelo compilador sempre que todos os campos de um tipo também as satisfazem:

- **`T: Send`** significa que a **posse** de `T` pode ser transferida com segurança para outra *thread*.
- **`T: Sync`** significa que uma **referência compartilhada** `&T` pode ser compartilhada entre *threads* sem risco de *data race*. Pela definição formal da biblioteca padrão: **`T: Sync` se e somente se `&T: Send`**.

Alguns exemplos clássicos ajudam a fixar essa relação:

- `i32`, `String`, `Vec<T>` (quando `T: Send`/`Sync`) e `Box<T>` são `Send + Sync`.
- `Rc<T>` não é nem `Send` nem `Sync`, pois seu contador de referências não é atômico.
- `Cell<T>` e `RefCell<T>` são `Send` (quando `T: Send`), mas **não são `Sync`**: mover a célula inteira para outra *thread* é seguro, mas compartilhar `&RefCell<T>` entre duas *threads* causaria condição de corrida no contador de empréstimos.
- `Mutex<T>` é `Send` e `Sync` quando `T: Send`! Mesmo que `T` não seja `Sync` (como um `RefCell`), o cadeado garante acesso exclusivo a uma *thread* por vez.
- `Arc<T>` é `Send + Sync` somente quando `T: Send + Sync` (porque permite obter `&T` simultaneamente de várias *threads*).

### `Unpin` e `PhantomPinned`

Em código assíncrono (`Future::poll`) e em estruturas auto-referenciais, certos valores não podem mudar de endereço na memória depois de começarem a ser usados; para isso existe `std::pin::Pin<Ptr>`.

A *auto trait* **`Unpin`** informa ao compilador: "este tipo não depende de garantias de fixação na memória; mesmo dentro de um `Pin<Ptr>`, ele pode ser movido livremente". Quase todos os tipos da linguagem (`i32`, `String`, `Vec<T>`, `Box<T>`, `&mut T`) são automaticamente `Unpin`, mantendo a ergonomia das APIs que exigem `Pin`. Um tipo só deixa de ser `Unpin` (`!Unpin`) se contiver um campo `PhantomPinned` (ou for um `async fn` / bloco `async` gerado pelo compilador que guarda referências internas através de pontos `.await`).

> **Importante:** `Unpin` só tem efeito quando o valor está embrulhado em `Pin<Ptr>`. Para dados comuns que **não** estão fixados, `std::mem::replace` e movimentações normais continuam funcionando mesmo em tipos `!Unpin`.

### `PhantomData<T>`

`PhantomData<T>` é um tipo de tamanho zero (`size_of::<PhantomData<T>>() == 0`, `align_of::<PhantomData<T>>() == 1`) que informa ao compilador: "comporte-se como se este `struct` contivesse ou possuísse um `T`, mesmo sem guardar nenhum byte dele em tempo de execução".

Seus três usos mais valiosos são:

1. **Parâmetros de tipo de estado (*type-state pattern*):** garantir em tempo de compilação que um método só pode ser chamado em determinado estado (por exemplo, `Conexao<Conectada>` versus `Conexao<Desconectada>`), com custo zero em memória.
2. **Parâmetros de tempo de vida em wrappers sobre ponteiros brutos:** associar `'a` a um `struct` que armazena `*const T` para impedir que ele sobreviva aos dados apontados.
3. **Controle de `Send`/`Sync`, variância e *drop check*:** por exemplo, `PhantomData<*const T>` torna o tipo `!Send + !Sync` sem impedir `Unpin`, enquanto `PhantomData<T>` faz o tipo herdar as propriedades de posse de `T` (e para o caso especial de tornar o tipo `!Unpin`, usa-se `PhantomPinned`).

```rust
use std::cell::RefCell;
use std::marker::{PhantomData, PhantomPinned};
use std::mem::{align_of, size_of};
use std::pin::Pin;
use std::rc::Rc;

// Estados puramente em tempo de compilação (zero bytes!).
struct Rascunho;
struct Publicado;

struct Artigo<Estado> {
    titulo: String,
    _estado: PhantomData<Estado>,
}

impl Artigo<Rascunho> {
    fn novo(titulo: impl Into<String>) -> Self {
        Self {
            titulo: titulo.into(),
            _estado: PhantomData,
        }
    }

    fn publicar(self) -> Artigo<Publicado> {
        Artigo {
            titulo: self.titulo,
            _estado: PhantomData,
        }
    }
}

impl Artigo<Publicado> {
    fn resumo(&self) -> &str {
        &self.titulo
    }
}

fn exigir_send<T: Send>() {}
fn exigir_sync<T: Sync>() {}
fn exigir_unpin<T: Unpin>() {}

struct FixoNaMemoria {
    _marcador: PhantomPinned,
}

fn main() {
    // `PhantomData` não ocupa nenhum byte.
    assert_eq!(size_of::<PhantomData<String>>(), 0);
    assert_eq!(align_of::<PhantomData<String>>(), 1);
    assert_eq!(size_of::<Artigo<Rascunho>>(), size_of::<String>());

    let artigo = Artigo::novo("Guia da std").publicar();
    assert_eq!(artigo.resumo(), "Guia da std");
    // Chamar `artigo.publicar()` aqui nem compila!

    // Verificações estáticas de `Send`, `Sync` e `Unpin`.
    exigir_send::<String>();
    exigir_sync::<String>();
    exigir_send::<RefCell<i32>>();
    // `RefCell<i32>` não é `Sync`, e `Rc<i32>` não é `Send` nem `Sync`.
    let _rc = Rc::new(10);

    let mut texto = String::from("antes");
    let mut fixado = Pin::new(&mut texto);
    exigir_unpin::<String>();
    // Permitido porque `String: Unpin`:
    let antigo = std::mem::replace(&mut *fixado, String::from("depois"));
    assert_eq!(antigo, "antes");
    assert_eq!(texto, "depois");

    // `FixoNaMemoria` não implementa `Unpin`, mas fora de `Pin` ainda pode ser substituído:
    let mut a = FixoNaMemoria { _marcador: PhantomPinned };
    let _b = std::mem::replace(&mut a, FixoNaMemoria { _marcador: PhantomPinned });
}
```

## Para saber mais na documentação oficial

- [`std::clone`](https://doc.rust-lang.org/std/clone/index.html) e [`Clone`](https://doc.rust-lang.org/std/clone/trait.Clone.html)
- [`std::default`](https://doc.rust-lang.org/std/default/index.html) e [`Default`](https://doc.rust-lang.org/std/default/trait.Default.html)
- [`std::cmp`](https://doc.rust-lang.org/std/cmp/index.html), [`PartialEq`](https://doc.rust-lang.org/std/cmp/trait.PartialEq.html), [`Eq`](https://doc.rust-lang.org/std/cmp/trait.Eq.html), [`PartialOrd`](https://doc.rust-lang.org/std/cmp/trait.PartialOrd.html), [`Ord`](https://doc.rust-lang.org/std/cmp/trait.Ord.html), [`Ordering`](https://doc.rust-lang.org/std/cmp/enum.Ordering.html) e [`Reverse`](https://doc.rust-lang.org/std/cmp/struct.Reverse.html)
- [`std::convert`](https://doc.rust-lang.org/std/convert/index.html), [`From`](https://doc.rust-lang.org/std/convert/trait.From.html), [`Into`](https://doc.rust-lang.org/std/convert/trait.Into.html), [`TryFrom`](https://doc.rust-lang.org/std/convert/trait.TryFrom.html), [`TryInto`](https://doc.rust-lang.org/std/convert/trait.TryInto.html), [`AsRef`](https://doc.rust-lang.org/std/convert/trait.AsRef.html) e [`AsMut`](https://doc.rust-lang.org/std/convert/trait.AsMut.html)
- [`std::borrow`](https://doc.rust-lang.org/std/borrow/index.html), [`Borrow`](https://doc.rust-lang.org/std/borrow/trait.Borrow.html) e [`ToOwned`](https://doc.rust-lang.org/std/borrow/trait.ToOwned.html)
- [`std::ops`](https://doc.rust-lang.org/std/ops/index.html), [`Deref`](https://doc.rust-lang.org/std/ops/trait.Deref.html), [`Drop`](https://doc.rust-lang.org/std/ops/trait.Drop.html), [`FnOnce`](https://doc.rust-lang.org/std/ops/trait.FnOnce.html), [`Range`](https://doc.rust-lang.org/std/ops/struct.Range.html), [`RangeInclusive`](https://doc.rust-lang.org/std/ops/struct.RangeInclusive.html) e [`RangeBounds`](https://doc.rust-lang.org/std/ops/trait.RangeBounds.html)
- [`std::marker`](https://doc.rust-lang.org/std/marker/index.html), [`Copy`](https://doc.rust-lang.org/std/marker/trait.Copy.html), [`Sized`](https://doc.rust-lang.org/std/marker/trait.Sized.html), [`Send`](https://doc.rust-lang.org/std/marker/trait.Send.html), [`Sync`](https://doc.rust-lang.org/std/marker/trait.Sync.html), [`Unpin`](https://doc.rust-lang.org/std/marker/trait.Unpin.html) e [`PhantomData`](https://doc.rust-lang.org/std/marker/struct.PhantomData.html)
