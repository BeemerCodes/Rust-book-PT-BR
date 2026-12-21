<a id="appendix-i-std-guide"></a>
## Apêndice I - Guia Rápido da Biblioteca Padrão (`std`)

> **Sobre este guia:** este apêndice reúne o básico da biblioteca padrão do Rust
> (`std`) — os tipos, estruturas de dados, macros e métodos mais utilizados no
> dia a dia — para servir como consulta rápida em português durante seus
> estudos. Ele **não substitui** a referência completa: cada seção traz o link
> direto para a [documentação oficial da `std`][std-index]<!-- ignore -->, onde
> ficam todas as assinaturas, *traits* e detalhes completos.
>
> Veja também o [Apêndice H][appendix-h]<!-- ignore --> para conversões de tipos
> (`as`, `From`/`Into`, `TryFrom`/`TryInto`, `FromStr`, `AsRef`, `Cow`) e
> utilitários extras.

<a id="prelude"></a>
### `std::prelude` — O Que Já Vem Importado

Todo programa Rust importa automaticamente o *prelude* da biblioteca padrão,
por isso você consegue usar `Vec`, `String`, `Option`, `Result`, `Box` e
diversos *traits* sem escrever `use std::...`.

Na Edição 2024 do Rust, os itens principais disponíveis por padrão incluem:

- **Tipos:** `Option` (`Some`, `None`), `Result` (`Ok`, `Err`), `String`, `Vec`,
  `Box`, `ToOwned`
- **Conversão e cópia:** `Clone`, `Copy`, `From`, `Into`, `TryFrom`, `TryInto`,
  `ToString`, `AsRef`, `AsMut`
- **Comparação e memória:** `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Drop`,
  `Default`, `Sized`, `Send`, `Sync`, `Unpin`
- **Iteradores e funções:** `Iterator`, `IntoIterator`, `ExactSizeIterator`,
  `DoubleEndedIterator`, `Extend`, `Fn`, `FnMut`, `FnOnce`
- **Assíncrono:** `Future`, `IntoFuture`, `AsyncFn`, `AsyncFnMut`, `AsyncFnOnce`

Alguns módulos também oferecem *preludes* próprios para importar vários *traits*
de uma vez (por exemplo, `use std::io::prelude::*;` para `Read`, `Write`,
`Seek` e `BufRead`).

- Referência completa: [`std::prelude`][std-prelude]<!-- ignore --> (incluindo
  [outros *preludes*][std-other-preludes]<!-- ignore -->).

<a id="option-e-result"></a>
### `Option<T>` e `Result<T, E>`

Em Rust, ausência de valor e erros recuperáveis são representados pelos enums
`Option<T>` e `Result<T, E>`. Além de `match`, `if let` e do operador `?`, alguns
métodos tornam o código muito mais conciso:

<a id="option"></a>
#### Métodos Mais Usados de `Option<T>`

| Método | O que faz |
| --- | --- |
| `is_some()` / `is_none()` | Verifica se há valor (`Some`) ou não (`None`). |
| `unwrap_or(padrao)` | Retorna o valor ou um padrão fixo. |
| `unwrap_or_else(\|\| ...)` | Retorna o valor ou calcula o padrão só quando necessário. |
| `map(\|v\| ...)` | Transforma o valor interno se for `Some`. |
| `and_then(\|v\| ...)` | Encadeia outra operação que também retorna `Option`. |
| `ok_or(erro)` | Converte `Option<T>` em `Result<T, E>`. |
| `expect("msg")` | Extrai o valor ou entra em pânico com a mensagem informada. |

<a id="result"></a>
#### Métodos Mais Usados de `Result<T, E>`

| Método | O que faz |
| --- | --- |
| `is_ok()` / `is_err()` | Verifica se a operação teve sucesso (`Ok`) ou erro (`Err`). |
| `expect("msg")` | Retorna o valor de `Ok` ou entra em pânico com contexto. |
| `unwrap_or(padrao)` | Retorna o valor de `Ok` ou um valor padrão em caso de erro. |
| `unwrap_or_else(\|e\| ...)` | Calcula um valor alternativo a partir do erro. |
| `map(\|v\| ...)` | Transforma o valor de sucesso mantendo o erro intacto. |
| `map_err(\|e\| ...)` | Converte o tipo de erro (útil antes do operador `?`). |
| `ok()` | Converte `Result<T, E>` em `Option<T>`, descartando o erro. |

```rust
fn parse_porta(texto: &str) -> Result<u16, String> {
    let porta: u16 = texto
        .trim()
        .parse()
        .map_err(|e| format!("porta inválida '{texto}': {e}"))?;
    Ok(porta)
}

fn main() {
    let porta = parse_porta(" 8080 ").unwrap_or(3000);
    assert_eq!(porta, 8080);

    let opcional: Option<&str> = Some("rust");
    let tamanho = opcional.map(|s| s.len()).unwrap_or_else(|| 0);
    assert_eq!(tamanho, 4);
}
```

- Referência completa: [`std::option::Option`][std-option]<!-- ignore --> e
  [`std::result::Result`][std-result]<!-- ignore -->.

<a id="string-e-str"></a>
### `String`, `&str` e `parse`

Em Rust existem dois tipos principais de texto: `&str` (fatia imutável de
texto UTF-8, geralmente emprestada) e `String` (texto UTF-8 mutável e com
posse dos dados na *heap*).

<a id="string"></a>
<a id="parse"></a>
#### Operações Essenciais

- **Criar e converter:** `String::new()`, `String::from("texto")`,
  `"texto".to_string()`, `format!("Olá, {nome}!")`
- **Modificar `String`:** `push('!')`, `push_str(" mundo")`, `clear()`
- **Inspecionar e fatiar `&str`:** `len()` (em bytes), `is_empty()`,
  `contains("abc")`, `starts_with("pre")`, `ends_with("suf")`, `trim()`,
  `replace("a", "b")`, `split(',')`, `lines()`, `chars()`
- **Converter para outro tipo:** `texto.parse::<i32>()` (usa o *trait*
  `FromStr` e retorna `Result`)

```rust
fn main() {
    let mut saudacao = String::from("  Olá");
    saudacao.push_str(", Rust!  ");

    let limpa = saudacao.trim();
    assert!(limpa.starts_with("Olá"));

    let numero: i32 = "42".trim().parse().expect("número válido");
    assert_eq!(numero, 42);
}
```

- Referência completa: [`std::string::String`][std-string]<!-- ignore --> e
  [tipo primitivo `str`][std-str]<!-- ignore -->.

<a id="collections"></a>
### Coleções e Estruturas de Dados (`std::collections`)

A biblioteca padrão oferece estruturas de dados eficientes para os cenários
mais comuns:

| Estrutura | Quando usar |
| --- | --- |
| `Vec<T>` | Lista dinâmica sequencial (uso geral). |
| `VecDeque<T>` | Fila com inserção/remoção rápida nas duas pontas (`push_front` / `pop_front`). |
| `HashMap<K, V>` | Dicionário chave-valor com busca rápida em média $O(1)$. |
| `BTreeMap<K, V>` | Dicionário chave-valor sempre **ordenado** pelas chaves. |
| `HashSet<T>` / `BTreeSet<T>` | Conjunto de elementos únicos (sem repetição). |
| `BinaryHeap<T>` | Fila de prioridade (sempre acessa o maior elemento primeiro). |

<a id="vec"></a>
#### `Vec<T>` — Vetor Dinâmico

- **Criar:** `vec![1, 2, 3]`, `Vec::new()`, `Vec::with_capacity(n)`
- **Alterar:** `push(x)`, `pop()`, `insert(i, x)`, `remove(i)`, `sort()`,
  `dedup()`, `retain(\|x\| ...)`
- **Consultar:** `len()`, `is_empty()`, `get(i)` (retorna `Option<&T>`, sem
  pânico fora dos limites), `contains(&x)`

<a id="hashmap"></a>
#### `HashMap<K, V>` — Mapa Chave-Valor

- **Criar e inserir:** `HashMap::new()`, `insert(k, v)`
- **Consultar:** `get(&k)` (`Option<&V>`), `contains_key(&k)`, `remove(&k)`
- **Atualizar com `entry`:** `map.entry(k).or_insert(valor_padrao)` insere
  apenas se a chave ainda não existir e retorna `&mut V`.

```rust
use std::collections::{HashMap, HashSet};

fn main() {
    let mut frutas = vec!["maçã", "banana", "maçã", "uva"];
    frutas.sort();
    assert_eq!(frutas[0], "banana");
    assert_eq!(frutas.get(10), None);

    let mut contagem: HashMap<&str, usize> = HashMap::new();
    for fruta in &frutas {
        *contagem.entry(fruta).or_insert(0) += 1;
    }
    assert_eq!(contagem.get("maçã"), Some(&2));

    let unicas: HashSet<_> = frutas.into_iter().collect();
    assert_eq!(unicas.len(), 3);
}
```

- Referência completa: [`std::collections`][std-collections]<!-- ignore --> e
  [`std::vec::Vec`][std-vec]<!-- ignore -->.

<a id="iterators"></a>
### Iteradores (`std::iter::Iterator`)

Iteradores permitem processar sequências de forma declarativa, preguiçosa
(*lazy*) e sem alocações intermediárias desnecessárias:

- **Criar iterador:** `iter()` (por `&T`), `iter_mut()` (por `&mut T`),
  `into_iter()` (consome e move `T`)
- **Adaptadores:** `map`, `filter`, `filter_map`, `enumerate`, `take`, `skip`,
  `zip`, `chain`, `flat_map`
- **Consumidores:** `collect`, `sum`, `count`, `fold`, `find`, `any`, `all`,
  `for_each`, `min`, `max`

```rust
fn main() {
    let numeros = [1, 2, 3, 4, 5, 6];
    let soma_pares: i32 = numeros
        .iter()
        .copied()
        .filter(|n| n % 2 == 0)
        .map(|n| n * 10)
        .sum();

    assert_eq!(soma_pares, 120);
}
```

- Referência completa: [`std::iter::Iterator`][std-iter]<!-- ignore -->.

<a id="io-fs-e-path"></a>
### Entrada/Saída, Arquivos e Caminhos (`std::io`, `std::fs`, `std::path`)

<a id="io-stdin"></a>
- **`std::io`:** `io::stdin().read_line(&mut buf)` lê uma linha da entrada
  padrão; `BufReader` e `BufWriter` adicionam *buffer* para leitura/escrita
  eficiente linha a linha; `io::stdout().flush()` força o envio imediato.
- **`std::fs`:** `fs::read_to_string(caminho)` lê um arquivo inteiro para
  `String`; `fs::read(caminho)` lê para `Vec<u8>`; `fs::write(caminho, dados)`
  cria ou sobrescreve um arquivo.
- **`std::path`:** `Path` (emprestado, equivalente a `&str`) e `PathBuf` (com
  posse, equivalente a `String`) manipulam caminhos de forma portável entre
  Linux, macOS e Windows (`join`, `extension`, `file_name`, `exists`).

```rust
use std::path::Path;

fn main() {
    let caminho = Path::new("src").join("main.rs");
    assert_eq!(caminho.file_name().and_then(|n| n.to_str()), Some("main.rs"));
    assert_eq!(caminho.extension().and_then(|e| e.to_str()), Some("rs"));
}
```

- Referência completa: [`std::io`][std-io]<!-- ignore -->,
  [`std::io::Stdin`][std-stdin]<!-- ignore -->,
  [`std::fs`][std-fs]<!-- ignore --> e [`std::path`][std-path]<!-- ignore -->.

<a id="thread-e-sync"></a>
### Concorrência e Sincronização (`std::thread` e `std::sync`)

<a id="thread-builder"></a>
<a id="atomic"></a>
- **`std::thread`:** `thread::spawn(\|\| ...)` cria uma nova *thread* e retorna
  um `JoinHandle` (use `.join()` para aguardar o término). Quando precisar
  configurar nome ou tamanho da pilha (*stack*) antes de iniciar, use
  `thread::Builder::new().name(...).spawn(...)`.
- **`std::sync`:**
  - `Arc<T>`: ponteiro com contagem atômica de referências para compartilhar
    dados entre *threads*.
  - `Mutex<T>` / `RwLock<T>`: exclusão mútua para mutação segura entre
    *threads*.
  - `std::sync::mpsc`: canais (*channels*) de múltiplos produtores e único
    consumidor (`mpsc::channel()`).
  - `std::sync::atomic`: tipos atômicos sem bloqueio (*lock-free*), como
    `AtomicBool` e `AtomicUsize`, controlados com `Ordering`.

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
use std::thread;

fn main() {
    let contador = Arc::new(AtomicUsize::new(0));
    let c = Arc::clone(&contador);

    let handle = thread::Builder::new()
        .name("trabalhadora".into())
        .spawn(move || {
            c.fetch_add(1, Ordering::SeqCst);
        })
        .expect("falha ao criar thread");

    handle.join().expect("thread entrou em pânico");
    assert_eq!(contador.load(Ordering::SeqCst), 1);
}
```

- Referência completa: [`std::thread`][std-thread]<!-- ignore -->,
  [`std::thread::Builder`][std-builder]<!-- ignore -->,
  [`std::sync`][std-sync]<!-- ignore --> e
  [`std::sync::atomic`][std-atomic]<!-- ignore -->.

<a id="env-e-process"></a>
### Ambiente e Processos (`std::env` e `std::process`)

<a id="termination"></a>
- **`std::env`:** `env::args()` itera pelos argumentos de linha de comando;
  `env::var("CHAVE")` lê uma variável de ambiente (`Result`).
- **`std::process`:** `Command::new("programa").arg("--flag").output()` executa
  processos externos; `process::exit(codigo)` encerra o processo imediatamente.
- **`Termination`:** *trait* que define o que a função `main` pode retornar
  (como `()`, `Result<(), E>` ou `ExitCode`).

```rust
use std::process::ExitCode;

fn main() -> ExitCode {
    let args: Vec<String> = std::env::args().collect();
    if args.is_empty() {
        return ExitCode::FAILURE;
    }
    ExitCode::SUCCESS
}
```

- Referência completa: [`std::env`][std-env]<!-- ignore -->,
  [`std::process`][std-process]<!-- ignore --> e
  [`std::process::Termination`][std-termination]<!-- ignore -->.

<a id="macros-e-utilitarios"></a>
### Macros e Formatação Mais Usadas

<a id="println-e-dbg"></a>
- **Impressão e depuração:**
  - `println!("valor: {x}")` imprime na saída padrão (`stdout`) com quebra de
    linha; `eprintln!(...)` imprime na saída de erro padrão (`stderr`).
  - `format!("a={a}, b={b:?}")` cria uma `String` formatada sem imprimir.
  - `dbg!(&valor)` imprime arquivo, linha, expressão e valor em `stderr` e
    devolve a posse do valor — ótimo para depuração rápida.
- **Macros utilitárias:** `vec![...]`, `assert!(...)`, `assert_eq!(a, b)`,
  `todo!()`, `unreachable!()`, `matches!(val, padrao)`.

```rust
fn main() {
    let ponto = (3, 4);
    let texto = format!("ponto = {ponto:?}");
    assert_eq!(texto, "ponto = (3, 4)");
    assert!(matches!(ponto, (3, _)));
}
```

- Referência completa: [`println!`][std-println]<!-- ignore -->,
  [`dbg!`][std-dbg]<!-- ignore --> e [`std::fmt`][std-fmt]<!-- ignore -->.

[appendix-h]: appendix-08-rustlings-guide.html
[std-index]: https://doc.rust-lang.org/std/index.html
[std-prelude]: https://doc.rust-lang.org/std/prelude/index.html
[std-other-preludes]: https://doc.rust-lang.org/std/prelude/index.html#other-preludes
[std-option]: https://doc.rust-lang.org/std/option/enum.Option.html
[std-result]: https://doc.rust-lang.org/std/result/enum.Result.html
[std-string]: https://doc.rust-lang.org/std/string/struct.String.html
[std-str]: https://doc.rust-lang.org/std/primitive.str.html
[std-collections]: https://doc.rust-lang.org/std/collections/index.html
[std-vec]: https://doc.rust-lang.org/std/vec/struct.Vec.html
[std-iter]: https://doc.rust-lang.org/std/iter/trait.Iterator.html
[std-io]: https://doc.rust-lang.org/std/io/index.html
[std-stdin]: https://doc.rust-lang.org/std/io/struct.Stdin.html
[std-fs]: https://doc.rust-lang.org/std/fs/index.html
[std-path]: https://doc.rust-lang.org/std/path/index.html
[std-thread]: https://doc.rust-lang.org/std/thread/index.html
[std-builder]: https://doc.rust-lang.org/std/thread/struct.Builder.html
[std-sync]: https://doc.rust-lang.org/std/sync/index.html
[std-atomic]: https://doc.rust-lang.org/std/sync/atomic/index.html
[std-env]: https://doc.rust-lang.org/std/env/index.html
[std-process]: https://doc.rust-lang.org/std/process/index.html
[std-termination]: https://doc.rust-lang.org/std/process/trait.Termination.html
[std-println]: https://doc.rust-lang.org/std/macro.println.html
[std-dbg]: https://doc.rust-lang.org/std/macro.dbg.html
[std-fmt]: https://doc.rust-lang.org/std/fmt/index.html
