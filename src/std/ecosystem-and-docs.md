# `std` vs. `crates.io` e Como Ler a Documentação Oficial

Quem chega ao Rust vindo de Python, Go ou Java costuma levar um susto positivo e um susto negativo ao mesmo tempo: a linguagem tem um gerenciador de pacotes excelente (`cargo`), mas a biblioteca padrão (`std`) não inclui cliente HTTP, *parser* de JSON, expressões regulares, gerador de números aleatórios nem biblioteca completa de datas e fusos horários.

Isso não é esquecimento nem imaturidade. É uma decisão consciente de engenharia. Entender **por que a `std` é enxuta**, **quais crates formam o consenso prático do `crates.io`** e **como ler a documentação oficial em inglês sem travar** vai acelerar muito sua autonomia como desenvolvedor Rust.

## Por Que a `std` é Enxuta {#por-que-a-std-e-enxuta}

A biblioteca padrão do Rust segue uma promessa rigorosa de **compatibilidade retroativa**. Em termos práticos, uma API estabilizada na `std` precisa permanecer funcionando praticamente para sempre, através de todas as futuras versões e edições do compilador. Quando comparamos isso com uma biblioteca no `crates.io`, o custo de incluir algo grande na `std` fica evidente:

1. **Velocidade de evolução:** protocolos, formatos e algoritmos mudam continuamente (TLS, HTTP/3, regras de fuso horário, melhores estratégias de números aleatórios e expressões regulares). Se `serde`, `reqwest` ou `tokio` vivessem dentro da `std`, corrigir uma escolha ruim de design exigiria anos ou nunca poderia quebrar código legado. No `crates.io`, cada crate evolui com versionamento semântico independente (*SemVer*): um projeto antigo pode continuar na versão `0.x` ou `1.x` enquanto novos projetos adotam a `2.x`.
2. **Arquitetura em camadas (`core`, `alloc` e `std`):** o Rust é usado tanto em servidores web quanto em microcontroladores sem sistema operacional, *kernels* e módulos WebAssembly. Por isso, a biblioteca padrão é dividida em três camadas:
   - **`core`**: não depende de sistema operacional nem de alocação dinâmica na *heap* (fornece `Option`, `Result`, `Iterator`, `Future`, `Pin`, *slices* e primitivas numéricas);
   - **`alloc`**: adiciona coleções e ponteiros que precisam de *heap* (`Vec`, `String`, `Box`, `Arc`, `BTreeMap`), ainda sem exigir sistema operacional;
   - **`std`**: reexporta `core` e `alloc` e acrescenta tudo que conversa com o sistema operacional (`fs`, `net`, `thread`, `process`, `env`, `time`).
   Manter a `std` enxuta evita arrastar dependências de SO ou decisões pesadas para ambientes restritos.
3. **Contratos em vez de "baterias erradas":** nem todo projeto quer o mesmo *runtime* assíncrono, o mesmo modelo de logs ou a mesma biblioteca de datas. Em vez de impor um único vencedor eterno, a `std` padroniza os **contratos de interoperabilidade** (`Future`, `Read`, `Write`, `Error`, `Debug`, `Display`, `From`, `Into`) para que crates independentes se conectem de forma natural.

> **Nota:** eventualmente, padrões que se provam universais e completamente maduros migram do ecossistema para a `std`. Foi exatamente o que aconteceu com `OnceLock` e `LazyLock` (inspirados em `once_cell` e `lazy_static`), com `std::future` (vindo do crate `futures`) e com `std::error::Error` em `core::error::Error` (estabilizado no Rust 1.81).

### Quando a `std` já basta (e quando não basta)

Um erro comum de iniciantes vai nos dois extremos: ou instalar um crate para qualquer coisa trivial, ou perder dias reimplementando um *parser* JSON ou validação de fuso horário na mão. Veja um exemplo prático: a `std::time` oferece `Instant` (relógio monotônico para medir intervalos) e `SystemTime` (relógio de parede / *timestamp* Unix), mas **não** tem calendário, meses, anos bissextos nem fusos horários.

```rust
use std::time::{Duration, Instant, SystemTime, UNIX_EPOCH};

fn main() {
    // Instant é excelente para medir tempo decorrido (nunca anda para trás).
    let inicio = Instant::now();
    let soma: u64 = (1..=1_000).sum();
    let decorrido: Duration = inicio.elapsed();

    assert_eq!(soma, 500_500);
    assert!(decorrido >= Duration::ZERO);

    // SystemTime serve para carimbos Unix simples, não para "3ª sexta-feira em São Paulo".
    let agora = SystemTime::now();
    let desde_epoch = agora
        .duration_since(UNIX_EPOCH)
        .expect("o relógio do sistema não deveria estar antes de 1970");
    assert!(desde_epoch.as_secs() > 0);
}
```

Se a sua tarefa envolve somar durações ou medir latência, `std::time` é impecável. Se envolve interpretar `"2026-12-21T10:30:00-03:00"` ou somar "1 mês" respeitando horário de verão, é hora de ir ao `crates.io`.

## Mapa do Ecossistema {#mapa-do-ecossistema}

Sempre que você pensar "qual crate eu uso para fazer X já que não existe na `std`?", a tabela abaixo apresenta as escolhas mais consolidadas do ecossistema Rust atual. Não se trata de uma lista imutável nem obrigatória, mas de um guia honesto para você escolher com confiança sem ficar paralisado diante de dezenas de alternativas.

| Necessidade | Crate(s) recomendados | Por que se destacam e nuances de escolha |
| --- | --- | --- |
| Serialização (JSON, TOML, YAML, CSV) | `serde` + `serde_json` | Padrão quase universal. Com `#[derive(Serialize, Deserialize)]`, gera serializadores rápidos em tempo de compilação, sem reflexão em *runtime*. O `serde` define apenas os *traits*; você escolhe o formato (`serde_json`, `toml`, `csv`, etc.). |
| Números aleatórios | `rand` | Geradores de aleatoriedade exigem decisões entre velocidade, reprodutibilidade e segurança criptográfica. O `rand` cobre ambos os mundos, oferece distribuições estatísticas e embaralhamento de *slices*. |
| Expressões regulares | `regex` | Garante tempo de execução linear em relação ao tamanho da entrada (protegendo contra ataques de *catastrophic backtracking*/ReDoS). Para buscas literais simples (`contains`, `split`, `starts_with`), fique com `str` na `std`. |
| *Runtime* assíncrono | `tokio` (ou `smol`) | `tokio` é o padrão de fato para servidores web, bancos de dados e rede. `smol` é uma alternativa mais leve e modular quando você prefere compilar mais rápido ou precisa de um executor menor. |
| CLI (linha de comando) | `clap` | Substitui o *parsing* manual de `std::env::args()` por geração automática de subcomandos, *flags*, validação de tipos e mensagens `--help`/`--version`. Com a *feature* `derive`, você descreve a CLI como uma `struct` ou `enum`. |
| Cliente HTTP | `reqwest` | Construído sobre `tokio` e `hyper`, entrega requisições HTTP/HTTPS, *timeouts*, *connection pooling* e integração direta com `serde_json`. Também possui API síncrona (`blocking`) para scripts simples. |
| Tratamento de erros | `thiserror` e `anyhow` | Trabalham juntos com papéis distintos (veja a comparação logo abaixo). |
| Datas, horas e fusos | `jiff` ou `chrono` | `chrono` é o crate histórico amplamente usado em bibliotecas existentes. `jiff` é uma escolha moderna com foco rigoroso em correção de fusos horários, DST e API muito clara. |
| Logs e observabilidade | `tracing` | Vai muito além de `println!` e da fachada simples `log`: emite eventos estruturados (chave-valor) e *spans* que acompanham requisições assíncronas mesmo quando alternam entre *threads*. |

### Dupla clássica: `thiserror` vs. `anyhow`

Iniciantes costumam perguntar qual dos dois escolher para erros. A resposta depende de **quem consome** o seu código:

- **Escrevendo uma biblioteca (crate que outros vão importar):** use **`thiserror`**. Quem chama sua função precisa conseguir diferenciar casos de erro (por exemplo, `ArquivoNaoEncontrado` vs. `FormatoInvalido`) via `match`. O `thiserror` usa uma *derive macro* para implementar `std::error::Error`, `Display` e `From` sobre um `enum` tipado, com quase nenhum *boilerplate* e sem exigir dependências pesadas na sua API pública.
- **Escrevendo uma aplicação final (CLI, servidor web, script):** use **`anyhow`**. Em grande parte do código de aplicação, você só quer propagar qualquer erro com `?`, anexar uma mensagem humana de contexto (`.context("falha ao ler config.toml")`) e exibir a cadeia completa de causas no log ou terminal.

Em um projeto real completo, é muito comum usar `thiserror` nos módulos internos de domínio e `anyhow` na borda (por exemplo, na função `main` ou nos *handlers* da CLI).

Para enxergar por que esses crates são tão populares, veja o *boilerplate* necessário para implementar um erro tipado usando **apenas a `std`** (implementando `Display`, `std::error::Error` e `From` manualmente):

```rust
use std::error::Error;
use std::fmt;
use std::num::ParseIntError;

#[derive(Debug)]
enum ErroConfig {
    PortaInvalida(ParseIntError),
    Vazio,
}

impl fmt::Display for ErroConfig {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ErroConfig::PortaInvalida(e) => write!(f, "porta inválida: {e}"),
            ErroConfig::Vazio => write!(f, "configuração vazia"),
        }
    }
}

impl Error for ErroConfig {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            ErroConfig::PortaInvalida(e) => Some(e),
            ErroConfig::Vazio => None,
        }
    }
}

impl From<ParseIntError> for ErroConfig {
    fn from(erro: ParseIntError) -> Self {
        ErroConfig::PortaInvalida(erro)
    }
}

fn ler_porta(texto: &str) -> Result<u16, ErroConfig> {
    let limpo = texto.trim();
    if limpo.is_empty() {
        return Err(ErroConfig::Vazio);
    }
    Ok(limpo.parse::<u16>()?)
}

fn main() {
    assert_eq!(ler_porta(" 8080 ").unwrap(), 8080);
    let err = ler_porta("abc").unwrap_err();
    assert!(err.source().is_some());
    assert!(err.to_string().starts_with("porta inválida:"));
}
```

O `thiserror` gera exatamente essas implementações de `Display`, `Error::source` e `From` automaticamente com anotações `#[error(...)]` e `#[from]`. Já o `anyhow` evita que você precise criar um `enum` desses quando está escrevendo apenas a camada final de uma aplicação.

### Adicionando dependências com o Cargo e avaliando qualidade

Com o Cargo moderno, você adiciona crates e ativa *features* diretamente pelo terminal:

```console
$ cargo add serde --features derive
$ cargo add serde_json
$ cargo add clap --features derive
$ cargo add anyhow
```

Isso grava automaticamente entradas equivalentes no seu `Cargo.toml`:

```toml
[dependencies]
anyhow = "1"
clap = { version = "4", features = ["derive"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

Antes de adicionar um crate menos conhecido a um projeto de produção, vale fazer uma checagem rápida de 30 segundos na página dele no [crates.io](https://crates.io/):

- **Versão e manutenção:** há lançamentos ou respostas a *issues* recentes? (Um crate pequeno e estável sem commits há 2 anos pode estar apenas "pronto", mas crates de rede/segurança exigem manutenção ativa.)
- **Downloads recentes e *dependents*:** outros projetos confiáveis dependem dele?
- **Licença:** compatível com o seu projeto (a maioria no ecossistema usa `MIT OR Apache-2.0`)?
- **Tamanho da árvore de dependências:** você pode conferir com `cargo tree` se um utilitário simples puxa dezenas de dependências inesperadas.

> **Dica:** nem todo problema exige `serde` ou `regex`. Sempre faça a pergunta de bolso: "dá para resolver com 10 linhas claras usando `std`?" Se sim, você ganha tempo de compilação menor e menos superfície de manutenção.

## Como Ler a Documentação Oficial {#como-ler-a-documentacao-oficial}

A documentação oficial da biblioteca padrão em [`doc.rust-lang.org/std/`](https://doc.rust-lang.org/std/) e a documentação de qualquer crate no [`docs.rs`](https://docs.rs/) são geradas pela mesma ferramenta: o **`rustdoc`**. Todas seguem exatamente o mesmo layout visual e a mesma organização lógica. Aprender a ler **uma** página significa conseguir navegar por **todo** o ecossistema Rust, mesmo se o seu inglês ainda estiver em construção.

> **Dica:** você tem uma cópia **offline** completa da documentação da `std` instalada junto com o `rustup`! Execute `rustup doc --std` no terminal para abri-la localmente no navegador. E dentro de qualquer projeto Cargo, `cargo doc --open` gera e abre a documentação exata das versões que você está usando (incluindo suas dependências).

### Passo 1: Anatomia de uma página de tipo no `rustdoc`

Abra (ou imagine) a página de [`std::vec::Vec`](https://doc.rust-lang.org/std/vec/struct.Vec.html). De cima para baixo, você sempre encontrará os mesmos blocos:

1. **Barra lateral esquerda:** mostra o nome do crate/versão (no `docs.rs`, inclui um seletor de versões antigas), o índice rápido dos blocos da página atual (métodos, *traits*) e, quando aplicável, links para outros itens do mesmo módulo.
2. **Cabeçalho e metadados do item:** exibe a categoria e o caminho completo (`Struct std::vec::Vec`), um ícone para copiar o caminho (*Copy item path*), a versão em que o item ficou estável (ex.: `1.0.0`, ou um rótulo *Experimental* se for instável/nightly) e o link **`Source`** no canto superior direito.
3. **Definição e texto introdutório:** mostra a assinatura do tipo (`pub struct Vec<T, A = Global>`), um resumo, exemplos executáveis (testados automaticamente pelo `rustdoc`!) e seções de comportamento garantido, como *Panics* ou *Capacity and reallocation*.

### Passo 2: Entendendo as 5 seções de métodos e *traits*

É aqui que a maioria dos iniciantes se perde ao procurar um método. O `rustdoc` separa tudo que um tipo consegue fazer em cinco blocos distintos:

| Rótulo em inglês no `rustdoc` | O que significa na prática | Exemplo em `Vec<T>` ou `String` |
| --- | --- | --- |
| **`Implementations`** | Métodos e funções associadas definidos **diretamente** no tipo. É o primeiro lugar onde você olha. | `Vec::new`, `push`, `pop`, `with_capacity`, `len`. |
| **`Methods from Deref<Target = ...>`** | Métodos **acessíveis por coerção `Deref`**. Quando `Vec<T>` é usado como `&[T]` ou `String` como `&str`, todos os métodos do alvo ficam disponíveis aqui! | Em `Vec<T>`: `sort`, `first`, `last`, `contains`, `chunks`, `windows`. Em `String`: `trim`, `split`, `lines`, `replace`. |
| **`Trait Implementations`** | *Traits* implementados explicitamente para o tipo (incluindo operadores e conversões). | `Clone`, `Debug`, `Index<usize>` (o operador `[]`), `IntoIterator` (laço `for`), `From<&str>`. |
| **`Auto Trait Implementations`** | *Traits* deduzidos automaticamente pelo compilador a partir dos campos internos do tipo. Ótimo para checar concorrência! | `Send`, `Sync`, `Unpin`, `RefUnwindSafe` (ou `!Send` quando o tipo **não** pode cruzar *threads*, como `Rc<T>`). |
| **`Blanket Implementations`** | *Traits* ganhos "de brinde" graças a implementações genéricas globais (`impl<T> Trait for T where ...`). | `Into<U>` (sempre que existe `From<T> for U`), `Any`, `Borrow<T>`, `ToOwned`. |

> **Importante:** se você procura `meu_vec.sort()` na documentação de `Vec<T>` ou `texto.trim()` na documentação de `String` e não encontra em **`Implementations`**, desça até **`Methods from Deref`**. Esquecer esse bloco é o motivo número um da impressão de que "a `std` não tem esse método"!

O código abaixo destaca na prática de qual seção da documentação vem cada chamada:

```rust
fn main() {
    let mut nums = vec![30, 10, 20];
    // `push` está em Implementations de Vec<T>.
    nums.push(5);
    // `sort` e `windows` estão em Methods from Deref<Target = [T]>!
    nums.sort();
    let pares: Vec<&[i32]> = nums.windows(2).collect();
    assert_eq!(pares, vec![&[5, 10][..], &[10, 20][..], &[20, 30][..]]);

    let mut texto = String::from("  olá");
    // `push_str` está em Implementations de String.
    texto.push_str(" rust  ");
    // `trim` está em Methods from Deref<Target = str>!
    assert_eq!(texto.trim(), "olá rust");
}
```

E, se preferir consultar tudo diretamente pelo terminal (inclusive sem internet):

```console
$ rustup doc --std
$ cargo doc --open
$ cargo tree --depth 1
```

### Passo 3: Busca rápida e busca por assinatura de tipo

Você não precisa saber o nome exato em inglês de um método para encontrá-lo. Em qualquer página do `rustdoc`, pressione a tecla **`S`** para focar a barra de busca (pressione **`?`** para listar todos os atalhos; **`+`** e **`-`** expandem ou recolhem todas as seções da página).

A busca do `rustdoc` aceita três recursos muito práticos:

1. **Espaço substitui `::`:** digitar `vec new` encontra `std::vec::Vec::new`, igual a `Vec::new`. Além disso, o seletor abaixo da barra permite filtrar por crate (`Results in [std]`), e as abas **`In Names`**, **`In Parameters`** e **`In Return Types`** ajudam a descobrir funções que recebem ou devolvem determinado tipo.
2. **Tolerância a erros de digitação:** se você digitar `HahsMap`, a busca corrige automaticamente (use aspas, `"HahsMap"`, se quiser correspondência literal).
3. **Busca por assinatura de tipo (`->`):** se você sabe **o que tem** (parâmetros separados por vírgula) e **o que quer obter** (após `->`), pesquise diretamente pelo formato dos tipos! Veja exemplos reais na `std`:

| Consulta na barra de busca | Exemplos de resultados retornados |
| --- | --- |
| `usize -> vec` | `Vec::with_capacity`, `slice::repeat` |
| `vec, vec -> bool` | `Vec::eq` |
| `option<T>, fnonce -> option<U>` | `Option::map`, `Option::and_then` |
| `option<T>, (T -> bool) -> option<T>` | `Option::filter` |
| `iterator<T>, fnmut -> T` | `Iterator::find`, `Iterator::reduce` |
| `Vec<T> -> usize` | Funções que aceitam `Vec<T>` e devolvem `usize` (e vale testar `[T] -> usize` para métodos vindos de `Deref`, como `slice::len`!) |

Repare que, em consultas de tipo, nomes como `fnonce` ou `vec` funcionam mesmo em letras minúsculas! Esse recurso economiza minutos inteiros de tradução ou busca em fóruns.

### Passo 4: O botão **`Source`** e os *feature flags* no `docs.rs`

Em quase toda página de struct, método ou trait, existe o link **`Source`** no canto direito. Clicar nele abre o código-fonte real daquela implementação com destaque de sintaxe. Não tenha receio de clicar:

- Muitas vezes uma descrição abstrata em inglês fica óbvia em dois segundos quando você lê o `match` de 5 linhas no *Source*.
- Você descobre detalhes concretos de desempenho: se o método aloca memória, se apenas chama outra função mais simples ou se contém um `assert!` que pode entrar em pânico.
- É uma forma gratuita de absorver Rust idiomático escrito por mantenedores experientes.

No [`docs.rs`](https://docs.rs/), preste atenção a mais dois sinais visuais:

- **Bandeiras de *feature* e plataforma:** etiquetas coloridas como *Available on crate feature `derive` only* ou *Available on Unix only* explicam por que um método aparece na documentação, mas dá erro "not found" no seu código (você precisa ativar a *feature* no `Cargo.toml` ou compilar para o sistema operacional indicado).
- **Seletor de versão no topo:** links vindos de buscas antigas no Google frequentemente abrem versões desatualizadas de um crate (ex.: `clap 2.x` em vez de `4.x`). Confira sempre a versão no topo da barra lateral!

### Vocabulário essencial para ler `rustdoc` mesmo com pouco inglês

Dez palavras e expressões aparecem repetidamente em quase todas as páginas:

| Termo | Significado prático |
| --- | --- |
| **Panics** | Situações em que a função encerra a *thread* em vez de retornar `Option`/`Result`. |
| **Errors** | Condições em que a função retorna `Err(...)` e o significado de cada variante. |
| **Safety** | Regras que **você** precisa garantir manualmente antes de chamar uma função `unsafe`. |
| **Allocates / Allocation** | Indica se o método reserva memória nova na *heap* (ou se trabalha *in-place*). |
| **Consumes** | O método recebe `self` por valor e assume/descarta a posse do objeto original. |
| **Borrowed / Owned** | Indica se trabalha com referência emprestada (`&T`) ou com posse própria (`T`). |
| **In-place** | Modifica os dados diretamente na memória existente, sem criar uma nova coleção. |
| **Yields / Produces** | Muito usado em `Iterator` e `Future` para descrever o valor gerado a cada passo. |
| **Deprecated** | Item obsoleto; normalmente o próprio aviso aponta o substituto recomendado. |
| **Experimental / Unstable** | Disponível apenas no compilador *nightly* com *feature gate*; não use em projetos estáveis. |

## Para saber mais na documentação oficial

- [Documentação Oficial da `std`](https://doc.rust-lang.org/std/index.html)
- [Guia do `rustdoc`: How to read rustdoc output](https://doc.rust-lang.org/rustdoc/how-to-read-rustdoc.html)
- [Guia do `rustdoc`: Rustdoc search](https://doc.rust-lang.org/rustdoc/read-documentation/search.html)
- [`std::vec::Vec`](https://doc.rust-lang.org/std/vec/struct.Vec.html) e [`std::string::String`](https://doc.rust-lang.org/std/string/struct.String.html) (bons exemplos para praticar *Methods from Deref*)
- [`std::time`](https://doc.rust-lang.org/std/time/index.html)
- [crates.io](https://crates.io/) e [docs.rs](https://docs.rs/)
- [Referência do Cargo: `cargo doc`](https://doc.rust-lang.org/cargo/commands/cargo-doc.html)
