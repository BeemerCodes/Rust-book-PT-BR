# O Prelude do Rust (std::prelude)

Se você já escreveu qualquer programa em Rust, provavelmente usou `Vec`, `String`, `Option`, `Result`, `Some`, `None`, `Ok`, `Err`, `Clone`, `Iterator` ou `println!` sem colocar nenhuma declaração `use` no topo do arquivo. Você não importou `std::vec::Vec`, mas o compilador soube exatamente do que você estava falando.

Quem torna isso possível é o **prelude** (*prelúdio*) da biblioteca padrão, definido em `std::prelude`.

A biblioteca padrão do Rust traz centenas de módulos, tipos e traits. Se você precisasse importar manualmente cada tipo básico em todo arquivo, o topo de cada módulo teria vinte ou trinta linhas repetitivas de `use`, o que deixaria o código cansativo de ler e escrever. Por outro lado, importar *tudo* da biblioteca padrão automaticamente seria igualmente ruim: poluíria o escopo com nomes que você quase nunca usa e causaria conflitos frequentes com os nomes das suas próprias structs e funções.

O prelude existe para encontrar o ponto de equilíbrio ideal. Ele é uma lista intencionalmente pequena de itens, principalmente traits, que aparecem em praticamente todo programa Rust e, por isso, são importados automaticamente pelo compilador em todos os módulos de todos os crates.

## Como o prelude funciona nos bastidores {#como-funciona}

Conceitualmente, quando você compila um crate usando a **Edição 2024** do Rust, é como se o compilador injetasse esta linha invisível em cada módulo:

```rust,ignore
use std::prelude::rust_2024::*;
```

Essa importação automática traz os itens do prelude com a menor prioridade possível de resolução de nomes: você pode **sombrear** (*shadow*) qualquer nome do prelude simplesmente definindo ou importando um item próprio com o mesmo nome no módulo. É por isso que bibliotecas costumam definir um atalho próprio de `Result` sem quebrar nada:

```rust
use std::num::ParseIntError;

// Criamos um alias local chamado `Result`, sombreando o `Result` do prelude.
type Result<T> = std::result::Result<T, ParseIntError>;

fn dobrar_texto(s: &str) -> Result<i32> {
    let n: i32 = s.parse()?;
    Ok(n * 2)
}

fn main() {
    assert_eq!(dobrar_texto("21"), Ok(42));
    assert!(dobrar_texto("abc").is_err());
    // Mesmo com o alias local, o caminho completo continua acessível.
    let outro: std::result::Result<&str, &str> = Ok("tudo certo");
    assert_eq!(outro, Ok("tudo certo"));
}
```

Se você não definir nada com o mesmo nome, os itens do prelude estão prontos para uso imediato:

```rust
fn main() {
    // Nenhum `use` foi necessário neste arquivo inteiro!
    let mut valores: Vec<String> = Vec::new();
    valores.push(String::from("primeiro"));
    valores.push("segundo".to_string());

    let encontrado: Option<&String> = valores.iter().find(|s| s.starts_with('s'));
    assert_eq!(encontrado.map(String::as_str), Some("segundo"));

    let copia = valores.clone();
    assert_eq!(valores, copia);
}
```

> **Nota:** Em um crate com `#![no_std]`, o compilador troca automaticamente `std::prelude` por `core::prelude`. Os tipos que não precisam de alocação nem de sistema operacional (`Option`, `Result`, `Clone`, `Iterator`, `From`, `Into`, `Future`, etc.) continuam disponíveis sem `use`, mas `Vec`, `String`, `Box`, `ToOwned` e `ToString` deixam de existir automaticamente.

Existe também o atributo avançado `#[no_implicit_prelude]`, que desliga essa injeção automática em um módulo ou crate inteiro. Ele é raramente usado em aplicações comuns, aparecendo sobretudo em código gerado ou em testes de higiene de macros que precisam garantir independência total de nomes implícitos.

## Itens incluídos por edição {#itens-por-edicao}

Por que o prelude depende da *edição* do Rust definida no `Cargo.toml` (`edition = "2024"`)? Porque adicionar um novo trait ao prelude pode quebrar código antigo! Imagine que, em 2016, uma biblioteca criou seu próprio trait `Future` ou um método chamado `try_into`. Se o Rust adicionasse `std::convert::TryInto` ou `std::future::Future` automaticamente ao prelude de projetos antigos, esses projetos passariam a sofrer ambiguidade de nomes ao atualizar o compilador.

Com edições, o Rust mantém a promessa de compatibilidade retroativa: projetos em edições antigas mantêm o prelude antigo, enquanto projetos novos já nascem com os novos traits à mão.

### Base original: `std::prelude::v1` (Edições 2015 e 2018)

A primeira versão do prelude vive em `std::prelude::v1`. Os módulos `std::prelude::rust_2015` e `std::prelude::rust_2018` apenas reexportam `v1` (e as edições mais recentes incluem tudo de `v1` mais suas adições). Em vez de decorar nomes soltos, vale entender cada grupo pelo papel que ele cumpre no dia a dia:

- **Traits marcadoras (`std::marker`):** `Copy`, `Send`, `Sized`, `Sync` e `Unpin`. Elas não têm métodos próprios; em vez disso, informam ao compilador propriedades fundamentais de tipos, como se um valor pode ser copiado bit a bit (`Copy`), transferido entre threads (`Send`), compartilhado por referência entre threads (`Sync`), se seu tamanho é conhecido na compilação (`Sized`) ou se pode ser movido com segurança após um `Pin` (`Unpin`).
- **Closures e funções chamáveis (`std::ops`):** `Fn`, `FnMut` e `FnOnce` descrevem como uma closure captura e usa seu ambiente (por referência imutável, mutável ou movendo posse). Nas versões mais recentes do Rust (a partir do Rust 1.85, que trouxe a Edição 2024), também estão em `v1` suas contrapartes assíncronas `AsyncFn`, `AsyncFnMut` e `AsyncFnOnce`.
- **Destruição e inspeção de layout (`std::ops` e `std::mem`):** o trait `Drop` permite definir destrutores personalizados; a função livre `drop` descarta um valor explicitamente antes do fim do escopo. A partir do Rust 1.80, também passaram a integrar `v1` as funções `size_of`, `size_of_val`, `align_of` e `align_of_val`, evitando importar `std::mem` toda vez que você quer medir quantos bytes um tipo ocupa.
- **Alocação na heap (`std::boxed`):** `Box`, o ponteiro inteligente mais simples do Rust para guardar um valor na *heap* (essencial para tipos recursivos e *trait objects* como `Box<dyn Error>`).
- **Clonagem e conversão de posse (`std::clone` e `std::borrow`):** `Clone` permite criar uma cópia explícita (`.clone()`) quando um tipo não é `Copy`; `ToOwned` generaliza a criação de uma versão com posse a partir de uma referência (por exemplo, `&str` para `String`, `&[T]` para `Vec<T>`).
- **Comparação e ordenação (`std::cmp`):** `PartialEq`, `Eq`, `PartialOrd` e `Ord`. Eles sustentam os operadores `==`, `!=`, `<`, `<=`, `>`, `>=` e aparecem em quase todo limite genérico que compara ou ordena valores.
- **Conversões genéricas (`std::convert`):** `From`, `Into`, `AsRef` e `AsMut`. São a base da ergonomia de APIs idiomáticas em Rust, permitindo que funções aceitem tanto `String` quanto `&str` via `impl AsRef<str>` ou façam conversões infalíveis com `.into()`.
- **Valor padrão (`std::default`):** `Default`, usado para construir valores iniciais razoáveis (`Default::default()`) e completar structs com `..Default::default()`.
- **Iteração (`std::iter`):** `Iterator`, `IntoIterator`, `Extend`, `DoubleEndedIterator` e `ExactSizeIterator`. É o que permite que métodos como `.map()`, `.filter()`, `.rev()`, `.len()` e os laços `for` funcionem diretamente em qualquer coleção.
- **Tipos de ausência e erro (`std::option` e `std::result`):** `Option` junto com suas variantes `Some` e `None`, e `Result` junto com `Ok` e `Err`. Por serem onipresentes, tanto o tipo quanto as variantes entram diretamente no escopo.
- **Strings e vetores (`std::string` e `std::vec`):** `String`, o trait `ToString` (que fornece `.to_string()` para qualquer tipo que implementa `Display`) e `Vec`.
- **Macros padrão e atributos de derivação:** quase todas as macros que você usa sem pensar (`println!`, `format!`, `vec!`, `dbg!`, `assert_eq!`, `panic!`, `matches!`, `todo!`, `cfg!`, `include_str!`, entre outras), além de `#[derive(...)]` e `#[test]`.

> **Atenção:** Uma armadilha muito comum para iniciantes envolve `Debug`, `Clone`, `Default`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Copy` e `Hash`. As **macros derive** usadas em `#[derive(Debug, Hash)]` estão no prelude (na verdade, reexportadas de `core::prelude::v1`), mas o **trait** `std::fmt::Debug` e o trait `std::hash::Hash` **não** estão no prelude da mesma forma que `Clone`! Na prática, o `#[derive(Debug)]` funciona direto sem `use`, mas se você escrever `impl Debug for MeuTipo` ou `fn mostrar<T: Debug>(x: T)`, precisará importar `use std::fmt::Debug;`.

*(Nota técnica: `core::prelude::v1` reexporta macros derive com nomes como `Debug` e `Hash` no namespace de macros, não no namespace de tipos/traits. É por isso que `#[derive(Debug)]` funciona sem importação enquanto `fn f<T: Debug>()` pede `use std::fmt::Debug;`.)*

### Adições da Edição 2021 (`std::prelude::rust_2021`)

A Edição 2021 trouxe tudo de `v1` e adicionou três traits fundamentais que estavam em quase todo arquivo Rust moderno:

- `std::convert::TryFrom` e `std::convert::TryInto`: conversões **falíveis** que retornam `Result`, usadas quando converter um valor pode falhar (por exemplo, transformar um `i64` negativo em `u32`).
- `std::iter::FromIterator`: o trait por trás de `.collect()`, permitindo construir coleções ou tipos próprios a partir de um iterador (inclusive chamando `Vec::from_iter(...)` diretamente).

Esses três traits exigiram uma nova edição para entrar no prelude justamente porque métodos como `try_into()` já existiam em crates antigos da comunidade e poderiam gerar ambiguidade na resolução de métodos.

Veja os três funcionando em conjunto sem nenhum `use`:

```rust
fn main() {
    let entradas = [10_i64, 20, 30];

    // `TryInto` (`.try_into()`) e `TryFrom` (`u8::try_from`) estão no prelude desde 2021.
    let como_u8: Result<Vec<u8>, _> = entradas
        .into_iter()
        .map(u8::try_from)
        .collect();
    assert_eq!(como_u8, Ok(vec![10, 20, 30]));

    let estoura: Result<u8, _> = 300_i32.try_into();
    assert!(estoura.is_err());

    // `FromIterator` também está disponível diretamente sem `use std::iter::FromIterator`.
    let pares = Vec::from_iter((0..6).filter(|n| n % 2 == 0));
    assert_eq!(pares, vec![0, 2, 4]);
}
```

### Adições da Edição 2024 (`std::prelude::rust_2024`)

A Edição 2024 (`std::prelude::rust_2024`) mantém tudo das edições anteriores e adiciona dois traits centrais da programação assíncrona:

- `std::future::Future`: o trait fundamental que representa uma computação assíncrona que pode ainda não ter terminado.
- `std::future::IntoFuture`: o trait que permite que um tipo seja passado diretamente para `.await`, mesmo sem implementar `Future` diretamente (muito usado em *builders* de requisições ou consultas).

Além disso, como vimos em `v1`, a partir do Rust 1.85 os traits de closures assíncronas (`AsyncFn`, `AsyncFnMut` e `AsyncFnOnce`) também ficam disponíveis automaticamente sem `use`.

Veja como `Future` e `IntoFuture` já podem aparecer em assinaturas e implementações na Edição 2024 sem importar `std::future`:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

// Um tipo simples que se converte em um `Future` quando usado com `.await`.
struct SomaPendente {
    a: i32,
    b: i32,
}

impl IntoFuture for SomaPendente {
    type Output = i32;
    type IntoFuture = Pin<Box<dyn Future<Output = i32>>>;

    fn into_future(self) -> Self::IntoFuture {
        Box::pin(Pronto(self.a + self.b))
    }
}

struct Pronto(i32);

// `Future` também não precisa mais de `use std::future::Future;` na Edição 2024.
impl Future for Pronto {
    type Output = i32;

    fn poll(self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<Self::Output> {
        Poll::Ready(self.0)
    }
}

fn main() {
    let pendente = SomaPendente { a: 19, b: 23 };
    let mut fut = pendente.into_future();
    let waker = std::task::Waker::noop();
    let mut cx = Context::from_waker(waker);

    assert_eq!(fut.as_mut().poll(&mut cx), Poll::Ready(42));
}
```

> **Nota:** Por que `Future` e `IntoFuture` ficaram fora do prelude por tanto tempo? Porque antes do Rust 1.36/1.39 várias bibliotecas já tinham seus próprios traits ou tipos com esses nomes (e o mesmo aconteceu com `IntoFuture`, que introduz um método `.into_future()`). A Edição 2024 foi o momento seguro para trazê-los ao escopo global.

### Tabela comparativa das edições

| Módulo do prelude | Edição | Novidades em relação à anterior |
| --- | --- | --- |
| `std::prelude::v1` | Base comum | Tipos essenciais (`Option`, `Result`, `Vec`, `String`, `Box`), traits marcadores, `Clone`, `Default`, `Iterator`, `From`/`Into`, `AsRef`/`AsMut`, `PartialEq`/`Ord`, `Fn*`, `AsyncFn*` (1.85+), `size_of*`/`align_of*` (1.80+), macros |
| `std::prelude::rust_2015` | 2015 | Reexporta `v1` |
| `std::prelude::rust_2018` | 2018 | Reexporta `v1` |
| `std::prelude::rust_2021` | 2021 | Adiciona `TryFrom`, `TryInto` e `FromIterator` |
| `std::prelude::rust_2024` | 2024 | Adiciona `Future` e `IntoFuture` |

### O que **não** está no prelude (e que vale memorizar)

Alguns tipos muito usados ficam de fora de propósito para manter o prelude compacto ou evitar conflitos:

- Coleções como `HashMap`, `HashSet`, `BTreeMap`, `VecDeque` (`std::collections`).
- Traits de formatação como `Display` e `Debug` (`std::fmt`).
- Traits de E/S como `Read`, `Write`, `BufRead`, `Seek` (`std::io`).
- `FromStr` (`std::str`): note que `.parse()` ainda funciona em `&str` porque é método inerente do tipo primitivo `str`, mas implementar `FromStr` exige `use std::str::FromStr;`.
- Ponteiros compartilhados e sincronização: `Rc`, `Arc`, `Cell`, `RefCell`, `Mutex`, `RwLock`.
- Caminhos e arquivos: `Path`, `PathBuf`, `File`.

## Outros preludes na std e no ecossistema {#outros-preludes}

No Rust, o termo *prelude* também é usado como um padrão de projeto para agrupar importações convenientes em um único módulo. A diferença fundamental em relação ao prelude da linguagem é simples:

- **O prelude automático (`std::prelude`)** é injetado pelo compilador em todo módulo, sem você escrever nada.
- **Outros preludes** **não** são importados automaticamente. Você precisa trazer explicitamente com um *glob import* (`use ...::prelude::*;`), o que ainda é muito mais enxuto do que listar dez ou quinze imports repetidos em todo arquivo.

### `std::io::prelude::*`

O exemplo mais famoso dentro da própria biblioteca padrão é `std::io::prelude`. Quando você trabalha intensamente com leitura e escrita de bytes, arquivos, buffers ou sockets, precisa dos traits de E/S em escopo para poder chamar métodos como `.read()`, `.write()`, `.read_line()` ou `.seek()`. Em vez de importar cada um separadamente, você pode escrever:

```rust,no_run
use std::io::prelude::*;
use std::io::{self, BufReader, Cursor};

fn ler_primeira_linha(dados: &[u8]) -> io::Result<String> {
    // `BufReader` ganha `.read_line()` graças ao trait `BufRead`,
    // trazido por `use std::io::prelude::*;`.
    let mut leitor = BufReader::new(Cursor::new(dados));
    let mut linha = String::new();
    leitor.read_line(&mut linha)?;
    Ok(linha)
}
```

Os quatro traits exportados por `std::io::prelude` são:

- `Read`: leitura de bytes de uma fonte.
- `Write`: escrita de bytes em um destino (arquivo, socket, `Vec<u8>`, etc.).
- `BufRead`: leitura com buffer interno (habilita `.lines()` e `.read_line()`).
- `Seek`: movimentação de um cursor dentro de um fluxo de bytes.

> **Atenção:** Um erro clássico ao usar `use std::io::prelude::*;` é tentar chamar `write!(&mut minha_string, "...")` em uma `String` achando que `std::io::Write` resolve. Não resolve! `String` implementa **`std::fmt::Write`**, não `std::io::Write` (pois `String` garante UTF-8 válido e não falha com erro de sistema operacional). Por isso, quando um arquivo usa ambos, prefira importar de forma clara (`use std::fmt::Write as _;` ou caminhos explícitos).

Note o truque idiomático `use std::io::Write as _;`: ele importa apenas os **métodos** do trait sem introduzir o nome `Write` no escopo, evitando colisões quando você não precisa mencionar o tipo do trait em nenhuma assinatura.

### Preludes de crates do ecossistema

Várias bibliotecas populares da comunidade seguem o mesmo padrão e publicam um módulo `prelude` próprio com os tipos e traits mais comuns daquele domínio:

```rust,ignore
// Exemplos conceituais de crates externos (não estão na std):
use rayon::prelude::*;      // habilita `.par_iter()` em coleções
use serde::{Deserialize, Serialize}; // alguns crates preferem import explícito
use futures::prelude::*;    // traits extras de streams e futures
```

Você também pode criar um `pub mod prelude` dentro da sua própria aplicação ou biblioteca grande para facilitar a vida dos usuários (ou dos módulos internos). Apenas tome cuidado para manter esse módulo enxuto e estável: se você enfiar tudo dentro de um `prelude`, perde clareza sobre de onde cada tipo veio e aumenta o risco de conflitos de nome.

### Quando usar `prelude::*` vs imports explícitos

- **Use `std::io::prelude::*`** em arquivos dedicados a manipulação intensa de E/S, onde `Read`, `Write`, `BufRead` e `Seek` são usados o tempo todo.
- **Em crates externos**, siga a recomendação da documentação do crate: bibliotecas baseadas em traits de extensão (como `rayon` ou `itertools`) funcionam muito melhor com `prelude::*` ou `use crate::Itertools;`.
- **No restante do código**, prefira imports explícitos (`use std::collections::HashMap;`): eles deixam claro para quem lê o arquivo (e para revisões de código) exatamente de onde veio cada símbolo.

## Para saber mais na documentação oficial

- [Módulo `std::prelude`](https://doc.rust-lang.org/std/prelude/index.html)
- [`std::prelude::v1`](https://doc.rust-lang.org/std/prelude/v1/index.html)
- [`std::prelude::rust_2021`](https://doc.rust-lang.org/std/prelude/rust_2021/index.html)
- [`std::prelude::rust_2024`](https://doc.rust-lang.org/std/prelude/rust_2024/index.html)
- [Módulo `std::io::prelude`](https://doc.rust-lang.org/std/io/prelude/index.html)
- [Edições do Rust: mudanças de prelude em 2024](https://doc.rust-lang.org/edition-guide/rust-2024/prelude.html)
