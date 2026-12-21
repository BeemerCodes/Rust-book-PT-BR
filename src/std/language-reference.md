# Referência Complementar da Linguagem

Ao longo do livro, você aprendeu os pilares do Rust: *ownership*, *traits*, *lifetimes*, objetos *trait* e código `unsafe`. Na prática, porém, algumas regras da linguagem costumam aparecer exatamente quando você lê documentação da `std`, escreve APIs genéricas ou integra bibliotecas em C.

Este capítulo reúne quatro tópicos essenciais da referência oficial do Rust que preenchem essas lacunas: avaliação em tempo de compilação (`const`), *trait bounds* e *lifetimes* avançados (incluindo o mito de `T: 'static`), compatibilidade com `dyn Trait` e fundamentos de `union` e ABI para FFI na Edição 2024.

## Avaliação em Tempo de Compilação (`const` e `const fn`) {#avaliacao-em-tempo-de-compilacao-const}

Em Rust, nem todo cálculo precisa esperar o programa rodar. O compilador possui um interpretador embutido (chamado de CTFE, *compile-time function evaluation*) que avalia **expressões constantes** em **contextos constantes** antes mesmo de gerar o binário final.

São exemplos de contextos constantes:
- o inicializador de um `const` ou `static`;
- o tamanho de um *array* (`[u8; expr]`) ou a contagem de repetição (`[0; expr]`);
- o valor discriminante de variantes de um `enum`;
- argumentos de *const generics* (`ArrayVec<T, { 16 * 2 }>`);
- blocos `const { ... }` inline (estabilizados no Rust 1.79), que forçam uma subexpressão dentro de uma função comum a ser avaliada em tempo de compilação.

A avaliação acontece sempre no **ambiente do alvo de compilação (*target*)**, e não no da máquina onde você compila. Se você compilar para um sistema de 32 bits em um computador de 64 bits, `usize` terá 32 bits durante a avaliação constante.

### O que `const fn` pode fazer

Uma função marcada com `const fn` pode ser chamada tanto em contextos constantes (quando é executada pelo compilador) quanto em código comum (quando se comporta como uma função normal em tempo de execução).

Por ter de ser determinística e independente do sistema operacional, uma `const fn` só aceita operações suportadas pelo interpretador constante. Em Rust moderno (Edição 2024), isso inclui bem mais do que aritmética simples:

- `let`, `if`, `match`, `loop`, `while` e referências (incluindo referências mutáveis locais dentro de `const fn` estáveis desde o Rust 1.83);
- criação de *structs*, *enums*, *tuples*, *arrays* e fatiamento;
- chamadas a outras `const fn` e métodos `const` da `std` (como `str::len`, `AtomicUsize::new`, `Mutex::new`, `OnceLock::new`);
- `panic!` em tempo de compilação (que vira um **erro de compilação** quando o caminho é atingido em um contexto `const`!).

Por outro lado, em `const fn` estável você **não** pode:
- alocar memória dinâmica na *heap* (`Vec::new()` funciona porque não aloca até inserir itens, mas `vec![1, 2, 3]` ou `String::from("oi")` falham);
- realizar E/S, acessar rede, ler o relógio ou usar variáveis `static`;
- marcar a função como `async` (`const async fn` não é permitido);
- chamar métodos genéricos arbitrários de *traits* não-const.

### Diferença prática entre `const` e `static`

Iniciantes frequentemente confundem `const` e `static` porque ambos podem ser declarados no nível do módulo e aceitam apenas expressões constantes. A diferença estrutural é profunda:

| Característica | `const` | `static` |
| --- | --- | --- |
| Endereço na memória | **Não possui endereço fixo**: o compilador copia/substitui (*inline*) o valor em cada local de uso. | **Possui um único endereço fixo** na memória estática do programa. |
| Referências | Tirar `&MEU_CONST` aponta para um valor temporário (possivelmente diferente em cada ponto). | Tirar `&MEU_STATIC` sempre aponta para a mesma posição (`&'static T`). |
| Mutabilidade | Sempre imutável. | Pode ter mutabilidade interior segura (`AtomicUsize`, `Mutex`, `OnceLock`, `LazyLock`) ou `static mut` (exige `unsafe`). |
| Uso de `Drop` | Valores temporários criados a partir de `const` seguem o escopo normal de descarte. | **Nunca executa `Drop`** ao encerrar o programa. |

Use `const` para números mágicos, tamanhos de *buffer*, flags e tabelas pequenas que você quer deixar o compilador dobrar em constantes. Use `static` quando precisar de identidade única em memória, de estado global sincronizado ou de um grande bloco de dados que não deve ser duplicado em cada ponto de uso.

```rust
const fn calcular_capacidade(base: usize, fator: usize) -> usize {
    if fator == 0 {
        panic!("o fator não pode ser zero");
    }
    let mut total = base;
    let mut i = 1;
    while i < fator {
        total += base;
        i += 1;
    }
    total
}

// Avaliado em tempo de compilação e embutido onde for usado.
const CAPACIDADE_PADRAO: usize = calcular_capacidade(16, 4);

// Um único objeto com endereço fixo durante toda a vida do programa.
static VERSAO: &str = "2.4.0";

fn main() {
    // Bloco `const { ... }` força avaliação em tempo de compilação dentro de uma função.
    let tamanho_fixo = const { calcular_capacidade(8, 3) };
    let buffer = [0u8; CAPACIDADE_PADRAO];

    assert_eq!(buffer.len(), 64);
    assert_eq!(tamanho_fixo, 24);
    assert_eq!(VERSAO, "2.4.0");
}
```

## *Trait Bounds* e *Lifetimes* {#trait-bounds-e-lifetimes}

Em Rust, *bounds* (restrições) dizem ao compilador quais garantias um parâmetro genérico precisa oferecer para que o código dentro da função ou tipo seja válido. Você pode combiná-los com `+` (por exemplo, `T: Clone + Debug + Send`), agrupá-los em uma cláusula `where` para melhorar a legibilidade ou declará-los diretamente na assinatura.

A cláusula `where` também permite algo que a sintaxe curta `<T: Trait>` não consegue: expressar restrições sobre **tipos arbitrários**, e não apenas sobre parâmetros genéricos puros. Por exemplo, `where Option<T>: Default` ou `where for<'a> &'a T: IntoIterator` (conhecido como *higher-ranked trait bound*, HRTB).

### O que significa um bound de lifetime `T: 'a`?

Quando você vê `T: 'a`, a leitura intuitiva é: **"todo e qualquer empréstimo (referência) contido dentro de `T` é válido por pelo menos tanto tempo quanto `'a`"**.

Repare na nuance crucial:
- `T: 'a` **não** significa que o valor `T` vai viver para sempre ou que precisa ficar preso na memória por `'a`.
- Se `T` é um tipo com posse própria (*owned*), sem nenhuma referência interna (como `i32`, `String`, `Vec<u8>`), então ele satisfaz `T: 'a` para **qualquer** lifetime `'a` (porque não contém referências que possam expirar!).
- Se `T` for `&'b str`, então `T: 'a` exige que `'b` viva pelo menos tanto quanto `'a` (`'b: 'a`).

### Desmistificando `T: 'static`

`T: 'static` é provavelmente a restrição mais mal compreendida por quem aprende Rust, pois o mesmo símbolo `'static` tem dois usos distintos:

1. **Em uma referência (`&'static str`, `&'static T`)**: significa que o dado apontado permanece válido por **toda a execução do programa** (como literais de string embutidos no binário ou memória vazada intencionalmente com `Box::leak`).
2. **Em um *trait bound* (`T: 'static`, como em `thread::spawn`)**: significa que o tipo `T` **não contém nenhuma referência não-`'static`**. Ou seja, o dono do valor pode segurá-lo por quanto tempo quiser (ou destruí-lo em 1 milissegundo!) sem risco de alguma referência emprestada virar ponteiro pendente.

Consequência direta: **`String` satisfaz `T: 'static`!** `Vec<i32>`, `Box<u8>` e structs compostas apenas por tipos *owned* também satisfazem `T: 'static`. Eles não são literais, não ficam vivos para sempre e são liberados normalmente quando saem de escopo. O único motivo pelo qual `thread::spawn` pede `'static` é proibir que você passe uma referência temporária como `&variavel_local`, que poderia morrer enquanto a *thread* ainda estivesse rodando.

> **Importante:** se uma função pede `x: &'static str`, você não consegue passar uma `String` emprestada (`&minha_string`). Mas se ela pede `fn registrar<T: 'static>(item: T)`, passar uma `String` por valor (`registrar(minha_string)`) compila perfeitamente!

```rust
use std::fmt::Display;

// Cláusula `where` com múltiplos bounds (+) e T: 'static.
fn guardar_mensagem<T>(valor: T) -> Box<dyn Display>
where
    T: Display + 'static,
{
    Box::new(valor)
}

// `T: 'a` garante que nenhuma referência dentro de `T` morra antes de `'a`.
struct Etiqueta<'a, T: 'a> {
    rotulo: &'a str,
    dado: T,
}

fn main() {
    // String NÃO é literal, mas satisfaz `T: 'static` porque não guarda empréstimos!
    let dinamica = String::from("criada em tempo de execução");
    let guardada = guardar_mensagem(dinamica);
    assert_eq!(guardada.to_string(), "criada em tempo de execução");

    // Também funciona com um literal (&'static str).
    let literal = guardar_mensagem("fixa no binário");
    assert_eq!(literal.to_string(), "fixa no binário");

    let texto = String::from("nota");
    let etq = Etiqueta {
        rotulo: &texto,
        dado: 42,
    };
    assert_eq!(etq.rotulo, "nota");
    assert_eq!(etq.dado, 42);
}
```

### *Bounds* implícitos e `?Sized`

Dois detalhes sutis ajudam ao ler assinaturas da `std`:
- **Bounds implícitos**: em `fn foo<'a, T>(x: &'a T)`, o compilador infere automaticamente `T: 'a`, porque o próprio tipo `&'a T` só faz sentido se `T` viver ao menos `'a`.
- **`?Sized`**: todo parâmetro genérico `T` em Rust recebe implicitamente a restrição `T: Sized` (tamanho conhecido em tempo de compilação). Se uma função ou struct aceita *slices* (`str`, `[u8]`) ou objetos *trait* (`dyn Debug`), ela precisa relaxar essa regra escrevendo `T: ?Sized`.

## Compatibilidade com `dyn` (*Dyn Compatibility*) {#compatibilidade-com-dyn}

No Capítulo 18 (`../ch18-02-trait-objects.md`), você viu que `&dyn Trait` e `Box<dyn Trait>` permitem polimorfismo em tempo de execução por meio de despacho dinâmico (uma *vtable*, tabela de ponteiros de função). Mas nem todo *trait* pode virar um `dyn Trait`.

A capacidade de um *trait* ser usado atrás de `dyn` é chamada oficialmente de ***dyn compatibility*** (compatibilidade com `dyn`; em materiais mais antigos, você ainda encontrará o termo ***object safety***).

### Por que certas regras existem?

Pense no que uma *vtable* precisa conter: uma lista fixa de ponteiros para funções concretas que recebem um ponteiro apagado (*type-erased*) para o objeto (`self`) e devolvem tipos de tamanho conhecido no ponto de chamada. Qualquer assinatura que impeça o compilador de montar essa tabela fixa bloqueia `dyn Trait`:

1. **Sem `Self: Sized` como supertrait** (e todas as *supertraits* também precisam ser *dyn-compatible*): um `dyn Trait` não tem tamanho conhecido em tempo de compilação.
2. **Sem constantes associadas** (`const N: usize;`) e **sem tipos associados genéricos**.
3. **Todos os métodos precisam ser despacháveis (*dispatchable*)**, o que exige:
   - **Sem parâmetros de tipo genéricos** (`fn processar<T>(&self, x: T)`): existiriam infinitas monomorfizações possíveis, e a *vtable* é finita! (Parâmetros de *lifetime* são permitidos.)
   - **Receptor compatível**: `&Self`, `&mut Self`, `Box<Self>`, `Rc<Self>`, `Arc<Self>` ou `Pin<P>` onde `P` é um desses. Funções associadas sem `self` (como `fn new() -> Self`) não têm objeto de onde ler a *vtable*.
   - **Não usar `Self` fora do receptor**: por exemplo, `fn clonar(&self) -> Self` (como no *trait* `Clone`) ou `fn comparar(&self, outro: Self)` não funcionam porque o chamador não sabe o tipo concreto nem o tamanho de `Self` em tempo de compilação.
   - **Sem retorno opaco `impl Trait` e sem `async fn`**: o tipo concreto retornado mudaria por implementação (é por isso que `AsyncFn*` também não é *dyn-compatible*).
   - **Sem parâmetros C-variádicos** (`...`).

### Como contornar quando o *trait* não é compatível

Você tem duas estratégias principais e idiomáticas:

1. **Marcar métodos específicos com `where Self: Sized`**: isso informa ao compilador que aquele método continua existindo para tipos concretos (`S`), mas fica **excluído da *vtable*** de `dyn Trait`. Assim, o restante do *trait* continua sendo *dyn-compatible*! (É exatamente o truque usado pela `std` em `Iterator` para manter métodos genéricos como `map`, `collect` e `fold` funcionando em `dyn Iterator`.)
2. **Substituir `dyn Trait` por um `enum`**: se o conjunto de tipos possíveis for fechado e conhecido por você, um `enum` costuma ser mais rápido (sem alocação em `Box` nem ponteiro duplo), suporta `Clone`, métodos genéricos e `async fn`, e ainda permite *pattern matching* exaustivo.

> **Dica:** para um método como `Clone::clone(&self) -> Self`, um padrão clássico é adicionar um método auxiliar como `fn clone_box(&self) -> Box<dyn MeuTrait>` no *trait* quando você realmente precisa clonar objetos *trait*.

```rust
trait Desenhavel {
    // Método despachável: funciona tanto em tipos concretos quanto em `dyn Desenhavel`.
    fn area(&self) -> f64;

    // Método genérico NÃO pode entrar na vtable.
    // Com `where Self: Sized`, o trait continua sendo dyn-compatible!
    fn escalar_com<F>(&self, f: F) -> f64
    where
        Self: Sized,
        F: Fn(f64) -> f64,
    {
        f(self.area())
    }
}

struct Quadrado {
    lado: f64,
}

impl Desenhavel for Quadrado {
    fn area(&self) -> f64 {
        self.lado * self.lado
    }
}

struct Retangulo {
    largura: f64,
    altura: f64,
}

impl Desenhavel for Retangulo {
    fn area(&self) -> f64 {
        self.largura * self.altura
    }
}

fn soma_das_areas(formas: &[Box<dyn Desenhavel>]) -> f64 {
    formas.iter().map(|f| f.area()).sum()
}

fn main() {
    let q = Quadrado { lado: 3.0 };
    // Em tipo concreto, o método `where Self: Sized` continua disponível.
    assert_eq!(q.escalar_com(|a| a * 2.0), 18.0);

    // Em `dyn Desenhavel`, apenas métodos compatíveis com vtable são acessíveis.
    let formas: Vec<Box<dyn Desenhavel>> = vec![
        Box::new(q),
        Box::new(Retangulo { largura: 4.0, altura: 5.0 }),
    ];
    assert_eq!(soma_das_areas(&formas), 29.0);
}
```

Se tentássemos chamar `formas[0].escalar_com(|a| a)` no exemplo acima, o compilador rejeitaria com erro porque `dyn Desenhavel` não implementa `Sized`.

## `union` e Noções de ABI / FFI (`unsafe extern "C"`) {#unions-e-abi}

Quando você precisa conversar com código escrito em C, bibliotecas do sistema operacional ou formatos de baixo nível com layout de memória compartilhado, dois recursos da linguagem entram em cena: `union` e blocos externos (`extern`).

### `union`: memória compartilhada sem discriminante

Diferentemente de um `enum` em Rust (que armazena uma *tag* secreta indicando qual variante está ativa), uma **`union`** é como uma `struct` em que **todos os campos começam no mesmo endereço de memória**. O tamanho total é determinado pelo maior campo (mais alinhamento), e gravar em um campo sobrescreve os bytes de todos os outros.

Como o compilador não tem como saber qual campo foi escrito por último:
- **criar ou escrever** em uma `union` é seguro;
- **ler** um campo de uma `union` exige **`unsafe`**, pois ler o campo errado pode interpretar bytes inválidos ou lixo de memória (por exemplo, um `bool` que não seja `0` nem `1` é comportamento indefinido).

Para evitar vazamentos ou drops incorretos, campos de uma `union` são restritos a tipos `Copy`, referências (`&T`, `&mut T`), `ManuallyDrop<T>` ou tuplas/arrays compostos apenas por esses tipos. Em interoperabilidade com C, é quase sempre obrigatório adicionar `#[repr(C)]` para garantir que o layout em memória corresponda ao compilador C da plataforma.

> **Atenção:** nunca use `union` quando um `enum` resolve o problema. Em código Rust puro, `enum` oferece segurança total com o mesmo (ou menor) custo na maioria dos casos; `union` existe principalmente para FFI com APIs C e estruturas de baixíssimo nível.

### ABI e `unsafe extern "C"` na Edição 2024

Uma **ABI** (*Application Binary Interface*) define como funções são chamadas no nível de código de máquina: quais registradores carregam os argumentos, onde vai o valor de retorno, quem limpa a *stack* e qual é o alinhamento dos tipos. A ABI nativa do Rust não é estável entre versões do compilador; para conversar com C ou outras linguagens, usamos `extern "C"`.

**Mudança crucial da Edição 2024:** declarações de blocos externos passaram a exigir a palavra-chave `unsafe` antes de `extern`:

```rust,no_run
// Edição 2024: `unsafe extern "C"` é obrigatório!
unsafe extern "C" {
    // Por padrão, toda função declarada aqui é implícita `unsafe` ao chamar.
    fn funcao_c_perigosa(ptr: *const u8, len: usize) -> i32;

    // Na Edição 2024, se o contrato for realmente seguro para qualquer entrada,
    // é possível qualificá-la explicitamente como `safe`.
    safe fn abs(x: i32) -> i32;
}
```

Por que essa mudança? Porque declarar uma assinatura errada dentro de `extern "C"` (por exemplo, prometer que a função C recebe `i32` quando ela espera um ponteiro) é equivalente a uma promessa não verificada pelo compilador, assim como ocorre com `#[unsafe(no_mangle)]` (que também exige `unsafe(...)` na Edição 2024). Tornar o bloco `unsafe` deixa explícito que a corretude das assinaturas é responsabilidade do programador.

O exemplo abaixo demonstra uma `union` com `#[repr(C)]`, uma função exportada com a ABI `"C"` e sua declaração com `unsafe extern "C"`:

```rust
#[repr(C)]
union BytesOuU32 {
    numero: u32,
    bytes: [u8; 4],
}

// `#[unsafe(no_mangle)]` é a sintaxe exigida pela Edição 2024.
#[unsafe(no_mangle)]
pub extern "C" fn somar_abi_c(a: i32, b: i32) -> i32 {
    a.wrapping_add(b)
}

// Declaração externa em submódulo separado para evitar colisão de nome no mesmo escopo.
mod ffi {
    unsafe extern "C" {
        pub safe fn somar_abi_c(a: i32, b: i32) -> i32;
    }
}

fn main() {
    let valor = BytesOuU32 { numero: 0x0102_0304 };
    // Ler qualquer campo de uma union exige `unsafe`.
    let bytes = unsafe { valor.bytes };
    assert_eq!(bytes, 0x0102_0304u32.to_ne_bytes());

    // Por estar marcada como `safe` dentro de `unsafe extern "C"`,
    // a chamada aqui não precisa de bloco unsafe.
    assert_eq!(ffi::somar_abi_c(19, 23), 42);
}
```

Para aprofundar em invariantes de `unsafe`, *aliasing*, *layout* de memória, `MaybeUninit`, ponteiros crus e FFI avançado, o próximo passo oficial é o [Rustonomicon](https://doc.rust-lang.org/nomicon/index.html) (consulte também o Capítulo 20, `../ch20-01-unsafe-rust.md`).

## Para saber mais na documentação oficial

- [The Rust Reference: Constant Evaluation](https://doc.rust-lang.org/reference/const_eval.html)
- [The Rust Reference: Trait and Lifetime Bounds](https://doc.rust-lang.org/reference/trait-bounds.html)
- [The Rust Reference: Traits (Dyn Compatibility)](https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility)
- [The Rust Reference: Unions](https://doc.rust-lang.org/reference/items/unions.html)
- [The Rust Reference: External Blocks](https://doc.rust-lang.org/reference/items/external-blocks.html)
- [The Rustonomicon](https://doc.rust-lang.org/nomicon/index.html)
