# Atributos Essenciais (#[...])

Em Rust, **atributos** são metadados anexados a módulos, crates, structs, enums, funções, campos ou até blocos de código. Eles não são instruções executadas em tempo de execução: são lidos pelo compilador `rustc`, por ferramentas como Clippy e `rustdoc`, ou por macros procedurais para alterar como o código é verificado, compilado, otimizado ou disposto na memória.

Sintaticamente, os atributos mais comuns aparecem em três formatos:

- Apenas o nome: `#[test]`, `#[must_use]`, `#![no_std]`;
- Nome e valor: `#[crate_type = "lib"]`, `#[must_use = "mensagem"]`;
- Nome e argumentos entre parênteses: `#[derive(Debug, Clone)]`, `#[cfg(target_os = "linux")]`.

## Atributos externos `#[...]` vs internos `#![...]` {#externo-vs-interno}

Essa é a primeira distinção que vale dominar: a diferença de apenas um ponto de exclamação (`!`) muda completamente **a quê** o atributo se aplica.

- **Atributo externo (`#[...]`):** aplica-se ao item que vem **logo depois** dele (uma função, uma struct, um módulo, um campo, um braço de `match`).
- **Atributo interno (`#![...]`):** aplica-se ao item que o **contém**. No topo de `src/main.rs` ou `src/lib.rs`, ele afeta o crate inteiro; dentro de um `mod` ou de uma `fn`, afeta todo aquele módulo ou função.

```rust
mod calculos {
    // Atributo interno: vale para todo o módulo `calculos`.
    #![allow(dead_code)]

    // Atributo externo: vale apenas para esta struct.
    #[derive(Debug, PartialEq)]
    pub struct Ponto {
        pub x: i32,
        pub y: i32,
    }

    pub fn origem() -> Ponto {
        Ponto { x: 0, y: 0 }
    }

    fn auxiliar_interna() -> i32 {
        42 // não gera aviso de código morto por causa do `#![allow(dead_code)]`
    }
}

fn main() {
    assert_eq!(calculos::origem(), calculos::Ponto { x: 0, y: 0 });
}
```

> **Nota (Edição 2024):** Alguns atributos avançados ligados à geração de símbolos e layout de baixo nível podem causar comportamento indefinido se mal utilizados. A partir da Edição 2024 do Rust, eles precisam ser explicitamente marcados como `unsafe`, como em `#[unsafe(no_mangle)]`, `#[unsafe(export_name = "...")]`, `#[unsafe(link_section = "...")]` e `#[unsafe(naked)]`.

## Derivando traits com `#[derive(...)]` {#derive}

`#[derive(...)]` é na verdade uma macro de atributo que gera automaticamente implementações padrão de traits para sua `struct` ou `enum`. Os traits deriváveis mais comuns da biblioteca padrão são:

- **Formatação:** `Debug` (permite usar `{:?}` e `dbg!`).
- **Cópia e ciclo de vida:** `Clone` e `Copy` (lembre que `Copy` exige `Clone`).
- **Comparação e ordenação:** `PartialEq`, `Eq`, `PartialOrd` e `Ord`.
- **Hashing:** `Hash` (necessário para chaves de `HashMap` e `HashSet`; normalmente acompanha `Eq` e `PartialEq`).
- **Valor padrão:** `Default` (desde o Rust 1.62, também funciona em `enum` marcando uma variante com `#[default]`).

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Default)]
enum Prioridade {
    Baixa,
    #[default]
    Normal,
    Alta,
}

#[derive(Debug, Clone, PartialEq, Eq, Hash, Default)]
struct Tarefa {
    titulo: String,
    prioridade: Prioridade,
}

fn main() {
    let padrao = Tarefa::default();
    assert_eq!(padrao.prioridade, Prioridade::Normal);
    assert_eq!(padrao.titulo, "");

    let copia = padrao.clone();
    assert_eq!(padrao, copia);
}
```

> **Atenção:** Uma armadilha sutil de `#[derive(...)]` acontece em structs genéricas. Se você escrever `#[derive(Clone)] struct Embrulho<T>(std::rc::Rc<T>);`, o código gerado adiciona o limite `where T: Clone` automaticamente, mesmo que clonar um `Rc<T>` **não** exija clonar `T`! Quando isso limitar seus usuários sem necessidade, implemente `Clone` manualmente sem a restrição `T: Clone`.

Nem todo trait pode ser derivado pela `std` (por exemplo, `Display` e `FromStr` não têm derivação embutida porque exigem decisões de formato que só você conhece). Já crates externos como `serde` fornecem suas próprias macros derive (`#[derive(Serialize, Deserialize)]`).

## Controle de lints (`allow`, `expect`, `warn`, `deny`, `forbid`) {#controle-de-lints}

O compilador `rustc` possui dezenas de verificações (*lints*) para avisar sobre padrões suspeitos, variáveis não usadas, código inalcançável, documentação ausente e convenções de nomenclatura. Você pode ajustar o rigor de cada lint (ou de grupos inteiros como `unused`, `warnings` ou `clippy::pedantic`) diretamente no código:

| Atributo | Efeito | Pode ser sobrescrito internamente? |
| --- | --- | --- |
| `#[allow(lint)]` | Silencia completamente o lint | Sim |
| `#[expect(lint)]` | Suprime o lint, **mas avisa** se ele não disparar | Sim |
| `#[warn(lint)]` | Emite aviso, mas permite compilar | Sim |
| `#[deny(lint)]` | Transforma o lint em erro de compilação | Sim (com `allow`/`expect`/`warn` em escopo interno) |
| `#[forbid(lint)]` | Erro de compilação, igual a `deny` | **Não** (proíbe `allow`, `expect` e `warn` internos!) |

### Por que `#[expect]` é melhor que `#[allow]`

Estabilizado no Rust 1.81, `#[expect(...)]` resolve um problema clássico de manutenção: você silencia um aviso com `#[allow(dead_code)]` temporariamente, meses depois corrige o código, e o `#[allow]` fica esquecido ali para sempre (podendo esconder bugs futuros).

Com `#[expect(...)]`, no instante em que o lint deixar de disparar, o próprio compilador emite o aviso `unfulfilled_lint_expectations`, lembrando você de remover o atributo! Além disso, todos os atributos de lint aceitam o parâmetro `reason = "..."` para explicar *por quê* a regra foi ajustada:

```rust
fn main() {
    #[expect(unused_variables, reason = "variável reservada para depuração local")]
    let rascunho = 123;

    // A função compila sem avisos de `unused_variables`.
    // Se amanhã alguém passar a usar `rascunho`, o compilador avisará para remover `#[expect]`.
}
```

Você também pode combinar `#[forbid(unsafe_code)]` no topo de um crate (`#![forbid(unsafe_code)]`) para garantir que nenhum módulo ou desenvolvedor introduza um bloco `unsafe` nem tente contornar a regra com `#[allow(unsafe_code)]`.

*(Dica: rode `rustc -W help` no terminal para listar todos os lints suportados pelo compilador e seus níveis padrão.)*

## Compilação condicional (`cfg` e `cfg_attr`) {#compilacao-condicional}

Ao contrário da macro `cfg!`, que apenas devolve um booleano em tempo de compilação e exige que ambos os ramos compilem, o atributo **`#[cfg(...)]`** **remove completamente** o item da árvore sintática quando a condição é falsa. É assim que você escreve código exclusivo de Linux, Windows ou macOS sem quebrar a compilação nas outras plataformas.

Os predicados mais comuns são:

- `target_os = "linux"` / `"windows"` / `"macos"`, `unix`, `windows`;
- `target_arch = "x86_64"` / `"aarch64"`, `target_pointer_width = "64"`;
- `feature = "nome_da_feature"` (definida no `Cargo.toml`);
- `test` (verdadeiro em `cargo test`) e `debug_assertions` (verdadeiro em debug/testes);
- combinadores booleanos: `all(...)`, `any(...)` e `not(...)`.

Já **`#[cfg_attr(condicao, atributo)]`** aplica um atributo *apenas* quando a condição for verdadeira, evitando duplicar a definição inteira de uma struct ou módulo:

```rust
#[cfg(unix)]
fn separador_padrao() -> &'static str {
    "/"
}

#[cfg(windows)]
fn separador_padrao() -> &'static str {
    "\\"
}

// Aplica `#[derive(Debug)]` apenas quando `debug_assertions` estiver ativo.
#[cfg_attr(debug_assertions, derive(Debug))]
struct Sessao(u64);

fn main() {
    let sep = separador_padrao();
    assert!(sep == "/" || sep == "\\");
    let sessao = Sessao(1);
    assert_eq!(sessao.0, 1);
}
```

> **Dica:** Para checar condições booleanas que não dependem de API exclusiva de um SO (como apenas escolher uma string ou constante), `cfg!(windows)` costuma ser mais legível. Para funções, imports ou structs que só existem em uma plataforma, use `#[cfg(...)]`.

## Atributos de teste (`test`, `ignore`, `should_panic`) {#testes}

Quando você executa `cargo test`, o Cargo compila o código com a flag `--test`, ativando `cfg(test)` e montando o executor de testes (*test harness*) para todas as funções marcadas com `#[test]`.

- `#[test]`: marca uma função livre sem argumentos como teste automatizado. Ela pode retornar `()` (passa se não entrar em pânico) ou `Result<(), E>` onde `E: Debug` (permitindo usar o operador `?` dentro dos testes!).
- `#[ignore]` (ou `#[ignore = "motivo"]`): pula o teste na execução padrão (útil para testes lentos ou que dependem de rede externa). Para rodá-los, use `cargo test -- --ignored`.
- `#[should_panic]` (ou `#[should_panic(expected = "trecho")]`): o teste só passa se a função entrar em pânico. **Sempre prefira informar `expected`**, caso contrário um pânico acidental em outra linha faria o teste passar por engano!

```rust,no_run
fn dividir(a: i32, b: i32) -> i32 {
    if b == 0 {
        panic!("divisão por zero");
    }
    a / b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn divisao_basica() {
        assert_eq!(dividir(10, 2), 5);
    }

    #[test]
    fn teste_com_result() -> Result<(), std::num::ParseIntError> {
        let n: i32 = "42".parse()?;
        assert_eq!(n, 42);
        Ok(())
    }

    #[test]
    #[should_panic(expected = "divisão por zero")]
    fn falha_ao_dividir_por_zero() {
        dividir(1, 0);
    }

    #[test]
    #[ignore = "demora vários minutos para rodar"]
    fn simulacao_pesada() {
        assert!(true);
    }
}
```

## Atributos para projetar boas APIs {#apis}

Se você cria módulos ou crates usados por outras pessoas (ou até pela sua própria equipe), três atributos elevam muito a segurança e a evolução da sua API.

### `#[must_use]`

Marca um tipo (`struct`, `enum`, `union`), função ou trait indicando que **ignorar o valor retornado provavelmente é um bug**. É exatamente assim que a biblioteca padrão avisa quando você chama `fs::remove_file(...)` sem tratar o `Result`, cria um `Future` sem `.await`, ou chama `.iter().map(...)` sem consumir o iterador.

O compilador emite o aviso `unused_must_use` (que é apenas um aviso, não um erro de tipo: se ignorar for realmente intencional, escreva `let _ = ...;`). Você pode incluir uma mensagem explicativa com `#[must_use = "..."]`.

### `#[deprecated]`

Avisa os usuários (e exibe destaque no `rustdoc`) quando um item antigo não deve mais ser usado, permitindo migrar o código aos poucos sem quebrar versões existentes. Aceita `since` (versão) e `note` (alternativa recomendada).

### `#[non_exhaustive]`

Um dos segredos do versionamento semântico (*SemVer*) em Rust. Se você publica um `pub enum` ou uma `pub struct` com campos públicos em uma biblioteca, adicionar uma nova variante ou campo depois é uma **quebra de compatibilidade**, porque o código do usuário pode ter um `match` exaustivo ou construir a struct por literal.

Ao marcar o tipo com `#[non_exhaustive]`:

- Dentro do **próprio crate** onde foi definido, nada muda (você ainda faz `match` exaustivo e constrói com literal).
- Em **crates externos**, todo `match` no `enum` é obrigado a incluir um braço curinga `_ =>`, e a `struct` não pode ser construída via literal `Config { ... }` (exigindo um construtor como `Config::new()`). Assim você pode adicionar variantes ou campos no futuro sem quebrar quem depende da sua biblioteca.

```rust
#[must_use = "este erro precisa ser tratado ou propagado"]
#[derive(Debug, PartialEq)]
#[non_exhaustive]
pub enum ErroConexao {
    Recusada,
    TempoEsgotado,
}

#[deprecated(since = "1.2.0", note = "use `conectar_v2` no lugar")]
pub fn conectar() {}

pub fn conectar_v2() -> Result<(), ErroConexao> {
    Ok(())
}

fn main() {
    let status = conectar_v2();
    assert_eq!(status, Ok(()));
    // Se chamássemos `conectar_v2();` sem usar o retorno, o compilador avisaria.
}
```

## Desempenho e layout de memória (`inline` e `repr`) {#desempenho-e-layout}

### `#[inline]`

O *inlining* substitui uma chamada de função pelo próprio corpo da função no local da chamada, eliminando o custo de chamada e abrindo espaço para otimizações. O atributo tem três formas:

- `#[inline]`: sugere ao compilador considerar *inlining*.
- `#[inline(always)]`: sugere fortemente fazer *inlining* em toda chamada.
- `#[inline(never)]`: sugere **não** fazer *inlining* (excelente para caminhos frios, como funções grandes que só formatam erros, mantendo a função quente menor no cache de instruções).

> **Atenção:** Colocar `#[inline(always)]` em todo lugar **não** deixa seu programa automaticamente mais rápido; muitas vezes aumenta o tamanho do binário e piora o uso do cache da CPU! Além disso, o compilador já faz *inlining* livremente dentro do mesmo crate e em funções genéricas. O cenário onde `#[inline]` realmente faz diferença é em **funções pequenas não genéricas públicas** que precisam ser expandidas em *outros* crates. Meça antes e depois antes de forçar `#[inline(always)]`.

### `#[repr(...)]`

Por padrão, o Rust usa a representação `Rust`, na qual o compilador é livre para reordenar campos de uma `struct` para reduzir *padding* (bytes vazios de alinhamento) e deixar o tipo menor. Quando você precisa de um layout específico (por exemplo, conversar com código C via FFI ou mapear um cabeçalho binário), use `#[repr(...)]`:

- **`#[repr(C)]`:** segue exatamente as regras de ordem e alinhamento da linguagem C na plataforma alvo.
- **`#[repr(u8)]`, `#[repr(i32)]`, ...:** fixa o tipo inteiro usado para representar o discriminante de um `enum`.
- **`#[repr(transparent)]`:** garante que uma *struct* de um único campo não vazio (mais eventuais campos ZST como `PhantomData`) tenha exatamente o mesmo layout e ABI daquele campo. É perfeito para o padrão *newtype* sem nenhum custo em FFI.
- **Modificadores `align(N)` e `packed(N)`:** aumentam ou reduzem o alinhamento mínimo (em potência de 2). Cuidado com `packed(N)`: você não pode criar referências normais para campos potencialmente desalinhados!

```rust
// Com `#[repr(transparent)]`, `IdUsuario` tem layout e ABI idênticos a `u64`.
#[repr(transparent)]
struct IdUsuario(u64);

// Layout previsível compatível com C e alinhamento forçado a 16 bytes.
#[repr(C, align(16))]
struct Cabecalho {
    versao: u32,
    tamanho: u32,
    flags: u32,
}

#[repr(u8)]
enum Codigo {
    Ok = 0,
    Falha = 1,
}

fn main() {
    assert_eq!(size_of::<IdUsuario>(), size_of::<u64>());
    assert_eq!(align_of::<IdUsuario>(), align_of::<u64>());

    assert_eq!(align_of::<Cabecalho>(), 16);
    // 12 bytes de campos arredondados para múltiplo do alinhamento (16).
    assert_eq!(size_of::<Cabecalho>(), 16);

    assert_eq!(size_of::<Codigo>(), 1);
    assert_eq!(Codigo::Ok as u8, 0);
    assert_eq!(Codigo::Falha as u8, 1);
}
```

## `#![no_std]` (e `#![no_main]`) {#no-std}

Como vimos na [Visão Geral da Biblioteca Padrão](index.md), colocar o atributo interno `#![no_std]` no topo do arquivo raiz do crate impede a vinculação automática da `std`, deixando apenas o crate `core` (e trocando o prelude para `core::prelude`).

Isso é essencial em microcontroladores, *kernels*, drivers e bibliotecas que não podem depender de um sistema operacional. Se o ambiente oferecer um alocador de memória, você ainda pode importar `Box`, `Vec` e `String` com `extern crate alloc;`.

Em um **binário** `#![no_std]` completo, sem a `std` não existe mais a rotina padrão de inicialização nem o tratador padrão de pânicos. Por isso, normalmente você combina `#![no_std]` com `#![no_main]` e define sua própria função marcada com `#[panic_handler]`:

```rust,ignore
#![no_std]
#![no_main]

use core::panic::PanicInfo;

// Em um binário sem `std`, você precisa dizer o que fazer em caso de pânico.
#[panic_handler]
fn ao_entrar_em_panico(_info: &PanicInfo) -> ! {
    loop {}
}
```

*(Esse exemplo usa `ignore` porque os exemplos deste livro são compilados dentro de um binário com `std` e `fn main()`.)*

## Para saber mais na documentação oficial

- [Referência do Rust: Atributos](https://doc.rust-lang.org/reference/attributes.html)
- [Atributos de diagnóstico (`allow`, `expect`, `warn`, `deny`, `forbid`, `deprecated`, `must_use`)](https://doc.rust-lang.org/reference/attributes/diagnostics.html)
- [Atributos de teste (`test`, `ignore`, `should_panic`)](https://doc.rust-lang.org/reference/attributes/testing.html)
- [Compilação condicional (`cfg` e `cfg_attr`)](https://doc.rust-lang.org/reference/conditional-compilation.html)
- [`#[derive]`](https://doc.rust-lang.org/std/attr.derive.html), [`#[non_exhaustive]`](https://doc.rust-lang.org/std/attribute.non_exhaustive.html), [`#[inline]`](https://doc.rust-lang.org/std/attribute.inline.html), [`#[repr]`](https://doc.rust-lang.org/std/attribute.repr.html) e [`#![no_std]`](https://doc.rust-lang.org/std/attribute.no_std.html)
