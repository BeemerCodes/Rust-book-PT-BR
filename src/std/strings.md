# Texto e Strings (String e &str)

Quem chega em Rust vindo de outras linguagens costuma se surpreender ao descobrir que não existe apenas um tipo "string". Na prática diária você lida principalmente com `String` e `&str`, além de alguns tipos especializados para interoperar com o sistema operacional e com código C.

O motivo dessa separação é a soma de duas decisões de projeto centrais do Rust:

1. **Posse explícita de memória:** quem é dono do buffer no *heap* (`String`) tem um tipo diferente de quem apenas observa uma fatia de texto já existente (`&str`).
2. **Garantia estrita de UTF-8:** tanto `String` quanto `&str` garantem, por construção, que seus bytes internos sempre formam UTF-8 válido. Não existe o risco de uma string conter metade de um caractere multibyte ou bytes aleatórios corrompidos.

## O tipo String {#o-tipo-string}

`String` (definida em `std::string::String` e presente no *prelude*) é uma string crescível, mutável, com posse (*owned*) e codificada em UTF-8. Internamente, ela é literalmente um invólucro (*wrapper*) em torno de um `Vec<u8>`: no *stack* ficam apenas três palavras de máquina (ponteiro para o *heap*, comprimento atual `len` em bytes e capacidade alocada `capacity` em bytes).

### Criando e alocando com eficiência

Você pode construir uma `String` de várias maneiras:

- `String::new()`: cria uma string vazia sem alocar nada no *heap* até que o primeiro texto seja inserido.
- `String::with_capacity(n)`: pré-aloca `n` **bytes** no *heap*. Ideal quando você vai montar texto em um laço e já sabe o tamanho aproximado, evitando várias realocações e cópias.
- `String::from("...")`, `"...".to_string()` e `"...".into()`: convertem um `&str` em `String`.
- `String::from_utf8(vec)`: converte um `Vec<u8>` em `String` **sem copiar** os bytes, validando UTF-8 e retornando `Result<String, FromUtf8Error>`.

```rust
fn main() {
    let vazia = String::new();
    assert!(vazia.is_empty());
    assert_eq!(vazia.capacity(), 0);

    let mut buffer = String::with_capacity(64);
    assert_eq!(buffer.len(), 0);
    assert!(buffer.capacity() >= 64);

    let s1 = String::from("Olá");
    let s2 = "mundo".to_string();
    buffer.push_str(&s1);
    buffer.push(' ');
    buffer.push_str(&s2);
    assert_eq!(buffer, "Olá mundo");

    // Reaproveita o Vec<u8> sem alocar de novo (e vice-versa com into_bytes).
    let bytes = vec![240, 159, 166, 128]; // 🦀 em UTF-8
    let caranguejo = String::from_utf8(bytes).expect("UTF-8 válido");
    assert_eq!(caranguejo, "🦀");
    assert_eq!(caranguejo.into_bytes(), vec![240, 159, 166, 128]);
}
```

### Modificando e concatenando

Os principais métodos de modificação de uma `String` são:

- `push(char)` e `push_str(&str)`: anexam um único caractere ou um slice ao final.
- `format!`: cria uma nova `String` combinando vários valores **sem mover** nenhuma das variáveis originais (ótima alternativa ao operador `+` quando você junta três ou mais pedaços).
- Operador `+`: exige posse do operando à esquerda (`s1 + &s2`), move `s1`, anexa `s2` reaproveitando o buffer e devolve a `String`. É menos intuitivo que `format!` ou `push_str` em expressões maiores.
- `clear()`: esvazia o texto (`len == 0`), mas **mantém a capacidade alocada** para reutilização rápida.
- `truncate(novo_len)`: corta a `String` no índice em bytes informado. **Atenção:** entra em pânico se `novo_len` cair no meio de um caractere UTF-8 multibyte.
- `retain(|c| ...)`: remove no próprio lugar todos os caracteres que não satisfazem o predicado.

```rust
fn main() {
    let mut texto = String::from("Rust 2024!");
    texto.retain(|c| !c.is_whitespace());
    assert_eq!(texto, "Rust2024!");

    // truncate corta em bytes; 4 está exatamente após "Rust" (4 bytes ASCII).
    texto.truncate(4);
    assert_eq!(texto, "Rust");

    let cap_antes = texto.capacity();
    texto.clear();
    assert!(texto.is_empty());
    assert_eq!(texto.capacity(), cap_antes);

    // format! não consome os argumentos.
    let saudacao = String::from("Oi");
    let alvo = "Brasil";
    let frase = format!("{saudacao}, {alvo}!");
    assert_eq!(frase, "Oi, Brasil!");
    assert_eq!(saudacao, "Oi");
}
```

## O tipo primitivo str {#o-tipo-primitivo-str}

O tipo primitivo `str` (slice de string) representa uma sequência contígua de bytes UTF-8 cujo tamanho não é conhecido em tempo de compilação (*dynamically sized type*, DST). Por isso você quase sempre interage com ele por meio de uma referência emprestada `&str`, que guarda dois valores: o endereço inicial dos bytes e o comprimento em bytes.

Literais como `"olá"` têm o tipo `&'static str`: os bytes já ficam embutidos diretamente no binário executável, sem nenhuma alocação no *heap*.

### Por que funções devem aceitar `&str` em vez de `&String`

Um erro muito comum de iniciantes é escrever `fn saudar(nome: &String)`. Isso restringe desnecessariamente quem chama a função: quem tiver um literal `&str`, uma fatia `&s[0..3]` ou o retorno de `trim()` precisará alocar uma `String` nova só para passar como argumento.

Quando a função recebe `&str`, o Rust aplica **coerção `Deref`** automaticamente sempre que alguém passa `&String`. Ou seja, `&str` aceita *tanto* `&str` *quanto* `&String`, sem nenhum custo extra:

```rust
fn contar_palavras(texto: &str) -> usize {
    texto.split_whitespace().count()
}

fn main() {
    let literal = "uma frase curta";
    let dona = String::from("outra frase um pouco maior");

    assert_eq!(contar_palavras(literal), 3);
    assert_eq!(contar_palavras(&dona), 5);
    assert_eq!(contar_palavras(&dona[0..11]), 2);
}
```

### Métodos essenciais de `&str`

Como `String` implementa `Deref<Target = str>`, todos os métodos abaixo funcionam tanto em `&str` quanto em `String`:

- **Inspeção e busca:** `is_empty`, `contains`, `starts_with`, `ends_with` e `find` (atenção: `find` retorna `Option<usize>` com a posição em **bytes**, não em caracteres!).
- **Limpeza e remoção de afixos:** `trim` (remove espaços no início e no fim), `trim_start`, `trim_end`, `strip_prefix` e `strip_suffix`. Prefira `strip_prefix`/`strip_suffix` em vez de checar `starts_with` e fatiar manualmente com índices: eles retornam `Option<&str>` e jamais entram em pânico.
- **Divisão:** `split` (por delimitador ou predicado), `split_once` (divide apenas na primeira ocorrência, retornando `Option<(&str, &str)>`), `split_whitespace` (ignora múltiplos espaços/tabs/quebras) e `lines` (itera linhas aceitando tanto `\n` quanto `\r\n`).
- **Transformação:** `replace` (retorna uma nova `String`), `to_lowercase` e `to_uppercase`. Note que esses métodos alocam uma `String` nova porque mudar a caixa em Unicode pode alterar o número de bytes e até de caracteres (por exemplo, `'ß'` vira `"SS"` em maiúsculas!).

```rust
fn main() {
    let linha = "  chave = valor=extra  ";
    let limpa = linha.trim();
    assert_eq!(limpa, "chave = valor=extra");

    // split_once divide só no primeiro '=', preservando o restante intacto.
    let (chave, valor) = limpa.split_once('=').expect("deveria conter '='");
    assert_eq!(chave.trim(), "chave");
    assert_eq!(valor.trim(), "valor=extra");

    // strip_prefix / strip_suffix retornam Option<&str> com segurança.
    let arquivo = "relatorio.tar.gz";
    assert_eq!(arquivo.strip_suffix(".gz"), Some("relatorio.tar"));
    assert_eq!(arquivo.strip_prefix("foto_"), None);

    // Busca em bytes e contenção
    assert!(arquivo.contains(".tar"));
    assert!(arquivo.starts_with("relatorio"));
    assert!(arquivo.ends_with(".gz"));
    assert_eq!("café".find('é'), Some(3)); // 'c'=1, 'a'=1, 'f'=1 -> 'é' começa no byte 3!

    // Divisão por espaços, vírgulas e linhas (inclui \r\n)
    let palavras: Vec<&str> = "  um   dois\ttrês ".split_whitespace().collect();
    assert_eq!(palavras, vec!["um", "dois", "três"]);

    let partes: Vec<&str> = "a,b,c".split(',').collect();
    assert_eq!(partes, vec!["a", "b", "c"]);

    let linhas: Vec<&str> = "l1\nl2\r\nl3".lines().collect();
    assert_eq!(linhas, vec!["l1", "l2", "l3"]);

    // replace e mudança de caixa retornam uma nova String
    assert_eq!("ola mundo".replace("mundo", "Rust"), "ola Rust");
    assert_eq!("Straße".to_uppercase(), "STRASSE");
    assert_eq!("CAFÉ".to_lowercase(), "café");
}
```

## UTF-8 na prática e fatiamento seguro {#utf8-e-fatiamento}

No Português Brasileiro e em qualquer texto internacional, caracteres ocupam quantidades **variáveis** de bytes em UTF-8 (entre 1 e 4 bytes por valor escalar Unicode, o tipo `char` do Rust):

- Caracteres ASCII (como `'a'`, `'9'`, `' '`): **1 byte**.
- Letras acentuadas comuns (`'é'`, `'ã'`, `'ç'`): **2 bytes**.
- Símbolos como `'€'` ou caracteres asiáticos: **3 bytes**.
- Emojis como `'🦀'`: **4 bytes**.

Veja como a palavra `"ação"` fica na memória:

| Caractere (`char`) | Bytes em UTF-8 (hex) | Quantidade de bytes | Intervalo de índices |
| --- | --- | --- | --- |
| `'a'` | `0x61` | 1 | `0..1` |
| `'ç'` | `0xC3 0xA7` | 2 | `1..3` |
| `'ã'` | `0xC3 0xA3` | 2 | `3..5` |
| `'o'` | `0x6F` | 1 | `5..6` |

Por isso, `"ação".len()` retorna **6** (bytes), e não **4** (caracteres)!

### Por que `s[0]` não compila

Se você tentar indexar uma string por inteiro em Rust, o compilador rejeita o código:

```rust,compile_fail
fn main() {
    let s = String::from("ação");
    let primeiro = s[0]; // ERRO: String não pode ser indexada por inteiro
}
```

Existem dois motivos sólidos para isso:

1. **Ambiguidade:** não fica óbvio se `s[1]` deveria devolver o byte bruto `0xC3` (que não é um caractere válido), o segundo `char` (`'ç'`, exigindo percorrer a string) ou o segundo grafema visual.
2. **Complexidade:** em Rust, o operador `[]` promete acesso em tempo constante `O(1)`. Como UTF-8 tem largura variável, descobrir onde começa o *n*-ésimo caractere exigiria varrer a string desde o início em `O(n)`.

### Fatiando com segurança: `get`, `chars`, `bytes` e `char_indices`

Quando você fatia com `&s[1..2]`, está pedindo os bytes entre 1 e 2. Como `'ç'` ocupa os bytes `1..3`, esse corte cai no meio do caractere e causa `panic!` em tempo de execução. Para fatiar sem risco de pânico, use `.get(inicio..fim)`, que retorna `Option<&str>`, ou obtenha fronteiras válidas com `char_indices()`:

```rust
# #[allow(invalid_from_utf8)]
fn main() {
    let s = "ação";

    assert_eq!(s.len(), 6);             // 6 bytes em UTF-8
    assert_eq!(s.chars().count(), 4);   // 4 valores escalares Unicode (char)
    assert_eq!(s.bytes().count(), 6);

    // Fatias em fronteiras válidas funcionam; fora delas, get() retorna None.
    assert_eq!(s.get(0..1), Some("a"));
    assert_eq!(s.get(1..3), Some("ç"));
    assert_eq!(s.get(1..2), None); // cairia no meio de 'ç', mas não entra em pânico!

    // char_indices() entrega cada char junto ao índice inicial em bytes.
    let indices: Vec<(usize, char)> = s.char_indices().collect();
    assert_eq!(indices, vec![(0, 'a'), (1, 'ç'), (3, 'ã'), (5, 'o')]);

    // Exemplo prático: recortar os dois primeiros `char`s com segurança.
    let corte = s.char_indices().nth(2).map_or(s.len(), |(idx, _)| idx);
    assert_eq!(&s[..corte], "aç");

    // Validando bytes externos como &str sem copiar:
    let raw = [b'o', b'l', 0xC3, 0xA1];
    assert_eq!(std::str::from_utf8(&raw), Ok("olá"));
    let invalidos = [0xFF_u8, 0xFE];
    assert!(std::str::from_utf8(&invalidos).is_err());
}
```

> **Nota:** Um `char` em Rust representa um *valor escalar Unicode*, que nem sempre equivale ao que uma pessoa vê como "uma única letra" (um *grafema*). Por exemplo, `"e\u{0301}"` exibe `é`, mas tem `chars().count() == 2` (`'e'` + acento agudo combinante). Quando precisar contar ou inverter grafemas visuais de forma precisa (inclusive emojis compostos), recorra ao crate `unicode-segmentation`.

## Convertendo texto com `parse` e `FromStr` {#convertendo-texto-com-parse-e-fromstr}

O método `str::parse::<T>(&self)` converte uma fatia de texto em qualquer tipo `T` que implemente a trait `std::str::FromStr`, retornando `Result<T, T::Err>`.

Se o compilador não conseguir inferir `T` pelo contexto, use a sintaxe *turbofish* (`::<>`):

```rust
fn main() {
    // Inferido pela anotação de tipo à esquerda:
    let idade: u32 = "30".parse().expect("número válido");
    assert_eq!(idade, 30);

    // Explícito com turbofish:
    let temperatura = "23.5".parse::<f64>().expect("float válido");
    assert!((temperatura - 23.5).abs() < f64::EPSILON);

    // Armadilha comum: espaços em volta falham sem trim()!
    assert!(" 42 ".parse::<i32>().is_err());
    assert_eq!(" 42 ".trim().parse::<i32>(), Ok(42));
}
```

Você também pode habilitar `.parse()` para os seus próprios tipos implementando `std::str::FromStr`. A única restrição estrutural é que `FromStr` não possui parâmetro de tempo de vida: só é possível fazer *parse* para tipos com posse (como `Ponto` com `i32` ou `String`), nunca para structs que guardam `&'a str`.

```rust
use std::error::Error;
use std::fmt;
use std::str::FromStr;

#[derive(Debug, PartialEq)]
struct CorRgb {
    r: u8,
    g: u8,
    b: u8,
}

#[derive(Debug, PartialEq)]
struct ErroCorHex;

impl fmt::Display for ErroCorHex {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "cor hexadecimal esperada no formato #RRGGBB")
    }
}

impl Error for ErroCorHex {}

impl FromStr for CorRgb {
    type Err = ErroCorHex;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let hex = s.strip_prefix('#').ok_or(ErroCorHex)?;
        if hex.len() != 6 || !hex.is_ascii() {
            return Err(ErroCorHex);
        }

        let r = u8::from_str_radix(&hex[0..2], 16).map_err(|_| ErroCorHex)?;
        let g = u8::from_str_radix(&hex[2..4], 16).map_err(|_| ErroCorHex)?;
        let b = u8::from_str_radix(&hex[4..6], 16).map_err(|_| ErroCorHex)?;
        Ok(CorRgb { r, g, b })
    }
}

fn main() {
    let cor: CorRgb = "#FF8000".parse().expect("cor válida");
    assert_eq!(cor, CorRgb { r: 255, g: 128, b: 0 });
    assert_eq!("FF8000".parse::<CorRgb>(), Err(ErroCorHex));
    assert_eq!("#123".parse::<CorRgb>(), Err(ErroCorHex));
}
```

## Outros tipos de texto na biblioteca padrão {#outros-tipos-de-texto}

Embora `String` e `&str` cubram a maior parte do código Rust, há cenários em que você precisa evitar alocações desnecessárias ou conversar com fronteiras que não garantem UTF-8.

### `Cow<'a, str>` (*Clone on Write*)

`std::borrow::Cow` é um ponteiro inteligente com duas variantes: `Cow::Borrowed(&'a str)` e `Cow::Owned(String)`. Ele brilha em funções que **na maioria das vezes** devolvem a própria string de entrada intacta (sem alocar), mas **ocasionalmente** precisam modificá-la e criar uma `String`:

```rust
use std::borrow::Cow;

fn remover_espacos_duplos(texto: &str) -> Cow<'_, str> {
    if !texto.contains("  ") {
        // Nenhuma alocação no heap!
        Cow::Borrowed(texto)
    } else {
        let normalizado = texto.split_whitespace().collect::<Vec<_>>().join(" ");
        Cow::Owned(normalizado)
    }
}

fn main() {
    let limpa = remover_espacos_duplos("rust moderno");
    assert!(matches!(limpa, Cow::Borrowed(_)));
    assert_eq!(limpa, "rust moderno");

    let suja = remover_espacos_duplos("rust   moderno");
    assert!(matches!(suja, Cow::Owned(_)));
    assert_eq!(suja, "rust moderno");
}
```

### `OsString` e `&OsStr`

Sistemas operacionais nem sempre impõem UTF-8 estrito em nomes de arquivos e variáveis de ambiente: no Unix, eles podem conter bytes arbitrários; no Windows, sequências UTF-16 potencialmente malformadas. Os tipos `std::ffi::OsString` (com posse) e `&OsStr` (emprestado) representam essas strings nativas sem perder informação. Eles aparecem diretamente em `std::env::args_os`, `std::env::var_os` e por baixo de `PathBuf`/`Path`.

Para voltar para texto Rust:
- `.to_str()` retorna `Option<&str>` (`None` se houver bytes inválidos em UTF-8).
- `.to_string_lossy()` retorna `Cow<'_, str>`, substituindo sequências inválidas pelo caractere `U+FFFD` (*caractere de substituição Unicode*) apenas quando necessário.

### `CString` e `&CStr`

Para interoperar com bibliotecas em C (FFI), strings costumam terminar em um byte nulo (`\0`) e não podem conter nulos no meio. `std::ffi::CString` (com posse) e `&CStr` (emprestado) garantem exatamente essas duas invariantes. Rust ainda oferece literais C-string com prefixo `c"..."`, do tipo `&'static CStr`, verificados em tempo de compilação:

```rust
use std::ffi::{CStr, CString, OsStr};

fn main() {
    // OsStr aceita conversão direta a partir de &str e permite voltar com segurança.
    let caminho_os = OsStr::new("arquivo.txt");
    assert_eq!(caminho_os.to_str(), Some("arquivo.txt"));

    // Literal C-string (&'static CStr) verificado pelo compilador.
    let literal_c: &CStr = c"ola";
    assert_eq!(literal_c.to_bytes(), b"ola");
    assert_eq!(literal_c.to_bytes_with_nul(), b"ola\0");

    // CString valida em runtime que não existe byte nulo no meio.
    let valida = CString::new("Rust").expect("sem byte nulo interno");
    assert_eq!(valida.to_str(), Ok("Rust"));
    assert!(CString::new("texto\0quebrado").is_err());
}
```

### Resumo comparativo

| Tipo (com posse / emprestado) | Garantia de codificação | Terminada em `\0`? | Quando aparece |
| --- | --- | --- | --- |
| `String` / `&str` | UTF-8 estrito | Não | Texto geral em Rust |
| `Cow<'a, str>` | UTF-8 estrito | Não | Evitar alocação quando modificação é rara |
| `OsString` / `&OsStr` | Nativa do SO | Não | Argumentos, variáveis de ambiente e caminhos |
| `CString` / `&CStr` | Sem `\0` interno | Sim | FFI com bibliotecas C |

## Para saber mais na documentação oficial

- [Módulo `std::string`](https://doc.rust-lang.org/std/string/index.html) e [struct `String`](https://doc.rust-lang.org/std/string/struct.String.html): criação, capacidade, mutação e conversão UTF-8.
- [Módulo `std::str`](https://doc.rust-lang.org/std/str/index.html) e [tipo primitivo `str`](https://doc.rust-lang.org/std/primitive.str.html): catálogo completo de métodos de busca, fatiamento e divisão.
- [Trait `std::str::FromStr`](https://doc.rust-lang.org/std/str/trait.FromStr.html): detalhes de `parse()` e recomendações sobre ida e volta com `Display`.
- [Enum `std::borrow::Cow`](https://doc.rust-lang.org/std/borrow/enum.Cow.html): semântica *clone-on-write*.
- [Struct `std::ffi::OsString`](https://doc.rust-lang.org/std/ffi/struct.OsString.html) e [struct `std::ffi::CString`](https://doc.rust-lang.org/std/ffi/struct.CString.html): interoperabilidade com o sistema operacional e com C.
