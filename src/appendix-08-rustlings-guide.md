<a id="appendix-h-rustlings-complement"></a>
## Apêndice H - Guia Complementar: Conversões e Utilitários da `std`

Este apêndice reúne recursos da linguagem e da biblioteca padrão (`std`) que
aparecem com frequência nos exercícios do **Rustlings** e no código Rust do dia
a dia, mas que não possuem um capítulo próprio no livro. A ideia é servir como
uma referência rápida, direta e prática.

<a id="type-conversions"></a>
### Conversões de Tipos

Em Rust, conversões entre tipos são explícitas. A biblioteca padrão oferece
desde o operador primitivo `as` até [*traits*][traits]<!-- ignore -->
idiomáticas nos módulos [`std::convert`][std-convert]<!-- ignore --> e
[`std::str`][std-str]<!-- ignore -->.

<a id="casting-with-as"></a>
#### Conversão Primitiva com `as`

O operador `as` faz *type casting* entre [tipos primitivos][data-types]<!--
ignore --> (por exemplo, de `usize` para `f64` ou de `i32` para `u8`). Ele é
útil quando você precisa alinhar tipos numéricos em uma expressão aritmética:

```rust
fn average(values: &[f64]) -> f64 {
    let total: f64 = values.iter().sum();
    total / values.len() as f64
}
```

Use `as` com atenção em conversões para um tipo menor (como `i32` para `u8`):
se o valor não couber no tipo de destino, o Rust corta os bits extras sem
avisar (por exemplo, `300_i32 as u8` vira `44`). Quando a conversão puder
falhar, prefira `TryFrom` e `TryInto`. Veja também
[*Casting* no *Rust by Example*][rbe-cast]<!-- ignore -->.

<a id="from-and-into"></a>
#### `From` e `Into`

As [*traits*][traits]<!-- ignore --> [`From<T>`][std-from]<!-- ignore --> e
`Into<T>` representam conversões de valor para valor que **não falham**.

- Implemente `From<Origem> for Destino` quando você controla o tipo de destino.
- Ao implementar `From`, o Rust fornece automaticamente a implementação
  correspondente de `Into`.

```rust
#[derive(Debug, PartialEq)]
struct Numero(i32);

impl From<&str> for Numero {
    fn from(s: &str) -> Self {
        let valor = s.trim().parse::<i32>().unwrap_or(0);
        Self(valor)
    }
}

fn main() {
    let a = Numero::from("42");
    let b: Numero = "42".into();
    assert_eq!(a, b);
}
```

No exemplo acima, `unwrap_or(0)` devolve `0` caso a string não possa ser
convertida para inteiro.

<a id="try-from-and-try-into"></a>
#### `TryFrom` e `TryInto`

Quando a conversão **pode falhar** (por exemplo, um número fora do intervalo
permitido ou uma entrada malformada), use
[`TryFrom<T>`][std-try-from]<!-- ignore --> e `TryInto<T>`. Elas retornam um
[`Result<Self, Self::Error>`][result]<!-- ignore -->:

```rust
use std::convert::TryFrom;

#[derive(Debug, PartialEq)]
struct Porcentagem(u8);

#[derive(Debug, PartialEq)]
struct ForaDoIntervalo;

impl TryFrom<i16> for Porcentagem {
    type Error = ForaDoIntervalo;

    fn try_from(valor: i16) -> Result<Self, Self::Error> {
        if (0..=100).contains(&valor) {
            Ok(Self(valor as u8))
        } else {
            Err(ForaDoIntervalo)
        }
    }
}

fn main() {
    assert_eq!(Porcentagem::try_from(50), Ok(Porcentagem(50)));
    assert_eq!(Porcentagem::try_from(150), Err(ForaDoIntervalo));
}
```

Aqui, `type Error = ForaDoIntervalo;` é um
[*tipo associado*][associated-types]<!-- ignore --> que define qual tipo de
erro a conversão devolve quando falha, e `(0..=100).contains(&valor)` verifica
se o número está entre 0 e 100 (inclusive). Assim como acontece com `From`,
implementar `TryFrom` gera `TryInto` automaticamente.

<a id="from-str-and-parse"></a>
#### `FromStr` e o Método `parse`

A *trait* [`std::str::FromStr`][std-from-str]<!-- ignore --> permite converter
uma `&str` para o seu tipo por meio do método `parse`:

```rust
use std::num::ParseIntError;
use std::str::FromStr;

#[derive(Debug, PartialEq)]
struct Ponto {
    x: i32,
    y: i32,
}

impl FromStr for Ponto {
    type Err = ParseIntError;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let (x_str, y_str) = s.split_once(',').unwrap_or(("", ""));
        let x = x_str.trim().parse::<i32>()?;
        let y = y_str.trim().parse::<i32>()?;
        Ok(Self { x, y })
    }
}

fn main() {
    let p: Ponto = "10, 20".parse().unwrap();
    assert_eq!(p, Ponto { x: 10, y: 20 });
}
```

Nesse exemplo, `type Err = ParseIntError;` define o erro retornado caso o texto
seja inválido; `split_once(',')` divide a string na primeira vírgula (e, se não
houver vírgula, o fallback `""` faz o `parse` falhar); e `?` propaga o erro
para quem chamou a função.

<a id="as-ref-and-as-mut"></a>
#### `AsRef` e `AsMut`

[`AsRef<T>`][std-as-ref]<!-- ignore --> e [`AsMut<T>`][std-as-mut]<!-- ignore -->
servem para conversões baratas de referência para referência. Elas são muito
usadas em [*trait bounds*][traits]<!-- ignore --> para que uma função aceite
tanto `&str` quanto `String` (ou `&[T]` e `Vec<T>`), ou para acessar de forma
mutável o conteúdo dentro de um [`Box<T>`][box]<!-- ignore -->:

```rust
fn contar_bytes<T: AsRef<str>>(texto: T) -> usize {
    texto.as_ref().len()
}

fn elevar_ao_quadrado<T: AsMut<u32>>(valor: &mut T) {
    let numero = valor.as_mut();
    *numero *= *numero;
}

fn main() {
    assert_eq!(contar_bytes("Rust"), 4);
    assert_eq!(contar_bytes(String::from("Rust")), 4);

    let mut caixa = Box::new(3u32);
    elevar_ao_quadrado(&mut caixa);
    assert_eq!(*caixa, 9);
}
```

<a id="cow-smart-pointer"></a>
### O *Smart Pointer* `Cow<T>` (*Clone-on-Write*)

[`std::borrow::Cow`][std-cow]<!-- ignore --> é um
[*smart pointer*][smart-pointers]<!-- ignore --> em forma de
[*enum*][enums]<!-- ignore --> com duas variantes: `Cow::Borrowed(&T)` e
`Cow::Owned(T)`. Ele permite trabalhar com dados emprestados sem alocar memória
enquanto você só precisa lê-los, e só clona para uma versão própria (*owned*)
ao chamar `to_mut()` se houver necessidade de modificar o dado:

```rust
use std::borrow::Cow;

fn garantir_positivo(input: &mut Cow<[i32]>) {
    for i in 0..input.len() {
        if input[i] < 0 {
            // Só clona o slice se ainda for Cow::Borrowed.
            input.to_mut()[i] = -input[i];
        }
    }
}

fn main() {
    let somente_positivos = vec![1, 2, 3];
    let mut cow1 = Cow::from(&somente_positivos);
    garantir_positivo(&mut cow1);
    assert!(matches!(cow1, Cow::Borrowed(_)));

    let com_negativos = vec![-1, 2, 3];
    let mut cow2 = Cow::from(&com_negativos);
    garantir_positivo(&mut cow2);
    assert!(matches!(cow2, Cow::Owned(_)));
}
```

Se `Cow` já tiver sido criado como `Cow::Owned` (por exemplo, `Cow::from(vec)`),
ele permanece `Cow::Owned` mesmo que nenhuma mutação aconteça. Nos `assert!`
acima, a *macro* `matches!(valor, padrao)` funciona como um
[`match`][match]<!-- ignore --> resumido que apenas retorna `true` ou `false`
quando o valor combina com o padrão.

<a id="ref-keyword-in-patterns"></a>
### A Palavra-chave `ref` em Padrões

Ao fazer [*pattern matching*][match]<!-- ignore --> com `match` ou
[`if let`][if-let]<!-- ignore -->, vincular um campo ou valor diretamente pode
**mover** o [*ownership*][ownership]<!-- ignore --> para dentro do braço do
`match`. Se você ainda precisar usar a variável original depois, use
[`ref`][std-ref]<!-- ignore --> (veja também o
[Apêndice A][appendix-a]<!-- ignore -->) no padrão para pegar apenas uma
referência:

```rust
#[derive(Debug)]
struct Ponto {
    x: i32,
    y: i32,
}

fn main() {
    let opcional = Some(Ponto { x: 10, y: 20 });

    match opcional {
        Some(ref p) => println!("Coordenadas: {}, {}", p.x, p.y),
        None => println!("Sem ponto"),
    }

    // `opcional` continua válido aqui porque não foi movido.
    println!("{opcional:?}");
}
```

<a id="practical-std-methods"></a>
### Métodos Práticos de `str`, `Result`, `Iterator` e `std::mem`

Alguns métodos da biblioteca padrão aparecem repetidamente em exercícios e
projetos reais:

- **[Strings][strings]<!-- ignore --> ([`str`][std-str-prim]<!-- ignore -->):**
  - `trim`: remove espaços em branco das extremidades e retorna `&str`.
  - `replace`: substitui ocorrências e retorna uma nova `String`.
  - `split` / `lines`: criam iteradores sobre partes ou linhas de uma `&str`.
  - `to_lowercase` / `to_uppercase`: retornam uma nova `String` convertida.
- **Erros ([`Result::map_err`][std-result]<!-- ignore -->):** transforma o tipo
  de erro de um [`Result`][result]<!-- ignore --> sem alterar o valor de sucesso
  (`Ok`), ideal antes de usar o operador `?`:

```rust
#[derive(Debug, PartialEq)]
enum MeuErro {
    NumeroInvalido,
}

fn dobrar_texto(s: &str) -> Result<i32, MeuErro> {
    let n: i32 = s.parse().map_err(|_| MeuErro::NumeroInvalido)?;
    Ok(n * 2)
}
```

- **[Iteradores][iterators]<!-- ignore --> ([`Iterator`][std-iter]<!-- ignore -->):**
  - `fold(inicial, |acumulador, item| ...)`: reduz um iterador a um único valor
    a partir de um estado inicial (útil para cálculos como fatorial sem laços
    imperativos).
  - `product`: multiplica todos os itens do iterador (prático com intervalos
    como `1..=num`).
  - `collect` com `Result`: se um iterador produz `Result<T, E>`, coletar em
    `Result<Vec<T>, E>` para no primeiro `Err` ou retorna `Ok(vec)` se todos
    tiverem sucesso!

```rust
fn main() {
    let fatorial_fold = (1..=4).fold(1, |acc, n| acc * n);
    let fatorial_prod: u64 = (1..=4).product();
    assert_eq!(fatorial_fold, 24);
    assert_eq!(fatorial_prod, 24);

    let entradas = ["10", "20", "30"];
    let numeros: Result<Vec<i32>, _> = entradas.into_iter().map(|s| s.parse()).collect();
    assert_eq!(numeros, Ok(vec![10, 20, 30]));
}
```

- **Troca de valores ([`std::mem::swap`][std-swap]<!-- ignore -->):** troca o
  conteúdo de duas variáveis mutáveis sem precisar de variável temporária
  manual:

```rust
fn main() {
    let mut a = 10;
    let mut b = 20;
    std::mem::swap(&mut a, &mut b);
    assert_eq!((a, b), (20, 10));
}
```

<a id="macros-and-clippy-tips"></a>
### Dicas Rápidas de `macro_rules!` e Clippy

- **Escopo e sintaxe de [`macro_rules!`][macros]<!-- ignore -->:**
  - *Macros* declarativas precisam ser definidas **antes** do ponto em que são
    chamadas no arquivo.
  - Se uma *macro* estiver dentro de um submódulo (`mod macros { ... }`),
    adicione o atributo `#[macro_use]` acima do módulo para torná-la visível no
    restante do arquivo.
  - Quando uma *macro* possui múltiplos braços, separe cada braço com `;`.
  - Referências extras: [The Little Book of Rust Macros][tlborm]<!-- ignore -->
    e [*Macros* no *Rust by Example*][rbe-macros]<!-- ignore -->.
- **[Clippy][appendix-d]<!-- ignore --> no dia a dia:**
  - O Clippy avisa sobre constantes matemáticas aproximadas (prefira
    `std::f32::consts::PI` ou `f64::consts::PI` em vez de `3.14`), iterações
    desnecessárias em `Option` (prefira `if let Some(x) = opt` em vez de
    `for x in opt`), trocas manuais de variáveis (prefira `std::mem::swap`) e
    métodos que retornam `()` como `Vec::resize`.
  - Veja todos os lints na
    [documentação oficial do Clippy][clippy-lints]<!-- ignore -->.

> **Pratique no Rustlings PT-BR:** com este guia, você já resolve todo o módulo final [`23_conversions`](https://github.com/BeemerCodes/Rustling-PT-BR/tree/main/exercises/23_conversions) e conta com apoio em português para `strings3.rs`, `options3.rs`, `errors6.rs`, `18_iterators`, `cow1.rs`, `21_macros` e `22_clippy`.

[data-types]: ch03-02-data-types.html
[ownership]: ch04-01-what-is-ownership.html
[enums]: ch06-01-defining-an-enum.html
[match]: ch06-02-match.html
[if-let]: ch06-03-if-let.html
[strings]: ch08-02-strings.html
[result]: ch09-02-recoverable-errors-with-result.html
[traits]: ch10-02-traits.html
[iterators]: ch13-02-iterators.html
[smart-pointers]: ch15-00-smart-pointers.html
[box]: ch15-01-box.html
[associated-types]: ch20-02-advanced-traits.html
[macros]: ch20-05-macros.html
[appendix-a]: appendix-01-keywords.html
[appendix-d]: appendix-04-useful-development-tools.html
[std-convert]: https://doc.rust-lang.org/std/convert/index.html
[std-str]: https://doc.rust-lang.org/std/str/index.html
[std-str-prim]: https://doc.rust-lang.org/std/primitive.str.html
[std-from]: https://doc.rust-lang.org/std/convert/trait.From.html
[std-try-from]: https://doc.rust-lang.org/std/convert/trait.TryFrom.html
[std-from-str]: https://doc.rust-lang.org/std/str/trait.FromStr.html
[std-as-ref]: https://doc.rust-lang.org/std/convert/trait.AsRef.html
[std-as-mut]: https://doc.rust-lang.org/std/convert/trait.AsMut.html
[std-cow]: https://doc.rust-lang.org/std/borrow/enum.Cow.html
[std-ref]: https://doc.rust-lang.org/std/keyword.ref.html
[std-result]: https://doc.rust-lang.org/std/result/enum.Result.html#method.map_err
[std-iter]: https://doc.rust-lang.org/std/iter/trait.Iterator.html
[std-swap]: https://doc.rust-lang.org/std/mem/fn.swap.html
[rbe-cast]: https://doc.rust-lang.org/rust-by-example/types/cast.html
[rbe-macros]: https://doc.rust-lang.org/rust-by-example/macros.html
[tlborm]: https://veykril.github.io/tlborm/
[clippy-lints]: https://rust-lang.github.io/rust-clippy/master/index.html
