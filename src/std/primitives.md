# Tipos Primitivos e Seus Métodos

Em muitas linguagens, tipos primitivos como inteiros, booleanos e caracteres são "burros": se você quer saber se um caractere é letra ou calcular a diferença absoluta entre dois números, precisa chamar uma função utilitária em uma classe separada. No Rust, você chama métodos diretamente neles: `'a'.is_alphabetic()`, `10u32.div_ceil(3)`, `true.then_some("ok")`.

Como isso funciona por baixo dos panos? Os tipos primitivos em si (`i32`, `f64`, `bool`, `char`, `str`, `[T; N]`, `[T]`, `()`, `!`, entre outros) são implementados pelo próprio **compilador**. Porém, a biblioteca padrão (`core` e `std`) tem permissão especial para escrever blocos `impl` diretamente sobre esses tipos. Nenhum outro crate externo pode adicionar métodos inerentes a tipos primitivos.

Uma confusão frequente ao pesquisar na documentação é esbarrar em módulos com o mesmo nome dos tipos primitivos. A tabela abaixo resume onde procurar cada coisa:

| Tipo primitivo (métodos e constantes inerentes) | Módulo homônimo (tipos auxiliares e constantes) | Observação |
| --- | --- | --- |
| `i32`, `u64`, `usize`, etc. | `std::i32`, `std::u64`, etc. (**depreciados**) | Use `i32::MAX`, não `std::i32::MAX` |
| `f32`, `f64` | `std::f32::consts`, `std::f64::consts` | Constantes matemáticas como `PI`, `E`, `SQRT_2` continuam nos submódulos `consts` |
| `char` | `std::char` | Métodos ficam no primitivo `char`; erros e iteradores (`ParseCharError`, `ToLowercase`) ficam em `std::char` |
| `str` | `std::str` | Métodos ficam em `str`; `FromStr`, `Utf8Error` e iteradores ficam em `std::str` |
| `[T]` (*slice*) | `std::slice` | Métodos ficam em `[T]`; funções auxiliares como `from_ref` e `Iter` ficam em `std::slice` |
| `[T; N]` (*array*) | `std::array` | Funções construtoras como `from_fn` ficam em `std::array` |

Neste capítulo vamos percorrer os tipos primitivos mais usados no dia a dia, explicando o modelo mental de memória, os métodos mais valiosos e as armadilhas que costumam pegar até programadores experientes.

## Inteiros (`i8`..`i128`, `isize`, `u8`..`u128`, `usize`) {#inteiros}

Os inteiros em Rust têm tamanho explícito e podem ser com sinal (`i`, em complemento de dois) ou sem sinal (`u`). Os tipos `isize` e `usize` acompanham o tamanho do ponteiro da arquitetura (64 bits na maioria dos computadores modernos, 32 bits em sistemas de 32 bits).

### Constantes associadas (`MIN`, `MAX` e `BITS`)

Desde o Rust 1.43, cada tipo inteiro expõe suas próprias constantes associadas: `i32::MIN`, `i32::MAX`, `u8::MAX`, `usize::BITS` e assim por diante. Isso substitui completamente os antigos módulos depreciados `std::i32::MAX`.

```rust
fn main() {
    assert_eq!(u8::MIN, 0);
    assert_eq!(u8::MAX, 255);
    assert_eq!(u8::BITS, 8);
    assert_eq!(i8::MIN, -128);
    assert_eq!(i8::MAX, 127);
}
```

### Overflow em debug vs release e as quatro famílias aritméticas

O que acontece quando você faz `255_u8 + 1`? Em Rust, a resposta depende do perfil de compilação:

- Em modo **debug** (o padrão de `cargo run` e `cargo test`), o compilador insere checagens de *overflow*: `255_u8 + 1` entra em **pânico** imediatamente, revelando o bug cedo.
- Em modo **release** (`cargo run --release`), essas checagens são desligadas por padrão para máximo desempenho, e a aritmética dá a volta (*two's complement wrapping*): `255_u8 + 1` vira `0` silenciosamente!

Por isso, sempre que um cálculo inteiro pode estourar os limites do tipo (por exemplo, entrada vinda do usuário, contadores, índices ou código criptográfico), **não confie no operador `+` comum**. A biblioteca padrão oferece quatro famílias explícitas de métodos (com variantes `add`, `sub`, `mul`, `div`, `rem`, `pow`, `shl`, `shr` e outras):

| Família | Retorno (ex.: para `u8`) | Comportamento em overflow | Quando usar |
| --- | --- | --- | --- |
| `checked_*` | `Option<u8>` | Devolve `None` | Validação de entrada, finanças, índices: quando estourar é um erro que você precisa tratar |
| `saturating_*` | `u8` | Trava em `MIN` ou `MAX` | Barras de progresso, volume, temporizadores, contadores de interface |
| `wrapping_*` | `u8` | Dá a volta módulo 2<sup>N</sup> | Hashes, geradores pseudoaleatórios, aritmética modular intencional |
| `overflowing_*` | `(u8, bool)` | Devolve valor "dado a volta" + flag `true` | Quando você precisa do resultado modular *e* quer saber se houve *overflow* |

Veja as quatro famílias lado a lado:

```rust
fn main() {
    let a: u8 = 250;
    let b: u8 = 10;

    assert_eq!(a.checked_add(b), None);
    assert_eq!(a.saturating_add(b), 255);
    assert_eq!(a.wrapping_add(b), 4);
    assert_eq!(a.overflowing_add(b), (4, true));

    // Subtração também funciona da mesma forma.
    assert_eq!(5_u8.checked_sub(10), None);
    assert_eq!(5_u8.saturating_sub(10), 0);
}
```

### Outros métodos essenciais do dia a dia

Além das operações de *overflow*, os inteiros têm métodos muito práticos que evitam *casts* perigosos com `as` e contas manuais cheias de bugs:

- `abs_diff`: calcula a distância absoluta entre dois inteiros sem risco de *overflow*. Em `i8`, `(-128_i8).abs()` entra em pânico (porque `+128` não cabe em `i8`), mas `(-128_i8).abs_diff(127)` devolve `255_u8` com total segurança!
- `clamp(min, max)`: restringe o valor ao intervalo `[min, max]`.
- `div_ceil(rhs)`: divisão inteira arredondando para cima, excelente para calcular quantas páginas ou lotes de tamanho fixo você precisa (estável para inteiros sem sinal como `u32` e `usize`; para inteiros com sinal ainda é experimental).
- `from_str_radix(src, radix)`: converte texto em qualquer base de 2 a 36 (binário, octal, hexadecimal, etc.).
- Conversão de bytes explícita (`to_be_bytes`, `to_le_bytes`, `from_be_bytes`, `from_le_bytes`, `to_ne_bytes`): indispensável para protocolos de rede (*big-endian*) e formatos binários de arquivo (*little-endian*).
- Manipulação de bits: `count_ones`, `count_zeros`, `leading_zeros`, `trailing_zeros`, `is_power_of_two`.

```rust
fn main() {
    // Diferença absoluta segura, retornando o tipo sem sinal correspondente.
    assert_eq!((-128_i8).abs_diff(127), 255_u8);
    assert_eq!(10_u32.abs_diff(25), 15_u32);

    // Restringir a um intervalo inclusivo.
    assert_eq!(150_i32.clamp(0, 100), 100);
    assert_eq!((-5_i32).clamp(0, 100), 0);

    // Quantas páginas de 10 itens cabem 23 itens?
    assert_eq!(23_usize.div_ceil(10), 3);
    assert_eq!(20_usize.div_ceil(10), 2);

    // Parse em hexadecimal e binário.
    assert_eq!(u32::from_str_radix("ff", 16), Ok(255));
    assert_eq!(u8::from_str_radix("1010", 2), Ok(10));

    // Serialização independente da arquitetura (big-endian vs little-endian).
    let valor: u32 = 0x1234_5678;
    assert_eq!(valor.to_be_bytes(), [0x12, 0x34, 0x56, 0x78]);
    assert_eq!(valor.to_le_bytes(), [0x78, 0x56, 0x34, 0x12]);
    assert_eq!(u32::from_be_bytes([0x12, 0x34, 0x56, 0x78]), valor);

    // Inspeção de bits.
    assert_eq!(0b1011_0100_u8.count_ones(), 4);
    assert_eq!(0b0000_1111_u8.leading_zeros(), 4);
    assert!(64_u32.is_power_of_two());
    assert!(!65_u32.is_power_of_two());
}
```

## Números de ponto flutuante (`f32` e `f64`) {#floats}

Os tipos `f32` (precisão simples, 32 bits) e `f64` (precisão dupla, 64 bits) seguem o padrão **IEEE 754**. Na dúvida, prefira `f64`: em CPUs modernas ele tem velocidade praticamente igual ao `f32` e precisão muito superior. Use `f32` principalmente quando memória ou largura de banda importam (como gráficos, áudio ou grandes matrizes).

### Valores especiais e a armadilha do `==`

No padrão IEEE 754, um float não representa apenas números reais aproximados. Ele também pode armazenar:

- `f64::INFINITY` e `f64::NEG_INFINITY` (resultado de `1.0 / 0.0`, por exemplo);
- `f64::NAN` (*Not a Number*, resultado de operações indeterminadas como `0.0 / 0.0` ou `(-1.0_f64).sqrt()`);
- `-0.0` e `+0.0` (que são iguais com `==`, mas têm bits de sinal diferentes).

Além disso, frações simples na base 10 como `0.1` e `0.2` são dízimas periódicas em binário. Isso gera duas armadilhas clássicas:

1. `0.1_f64 + 0.2_f64 == 0.3_f64` avalia para **`false`**! Para comparar floats, compare se a diferença absoluta está abaixo de uma tolerância adequada ao seu domínio.
2. `f64::NAN == f64::NAN` avalia para **`false`**! Para checar se um float é `NaN`, use `.is_nan()`, nunca `x == f64::NAN`.

### Por que `f64` não implementa `Eq` nem `Ord` (e como `total_cmp` resolve)

Como `NaN != NaN` quebra a propriedade reflexiva (`x == x` precisa ser sempre verdadeiro para `Eq`) e `NaN` não é nem menor, nem igual, nem maior que nenhum número, `f32` e `f64` implementam apenas `PartialEq` e `PartialOrd`, **não** `Eq` nem `Ord`.

A consequência prática aparece na hora em que você tenta usar `f64` como chave de `HashMap`/`BTreeMap` ou chamar `.sort()` em um `Vec<f64>`: o compilador não deixa! Para ordenar floats de maneira determinística e total, a biblioteca padrão oferece `total_cmp`, que define uma ordem total IEEE 754 (incluindo `-NaN < -inf < ... < -0.0 < +0.0 < ... < +inf < +NaN`).

```rust
use std::f64::consts::PI;

fn aproximadamente_igual(a: f64, b: f64, tolerancia: f64) -> bool {
    (a - b).abs() < tolerancia
}

fn main() {
    // A armadilha clássica de ponto flutuante em binário.
    let soma = 0.1_f64 + 0.2_f64;
    assert_ne!(soma, 0.3_f64);
    assert!(aproximadamente_igual(soma, 0.3_f64, 1e-12));

    // Inspeção de valores especiais.
    let indefinido = 0.0_f64 / 0.0_f64;
    assert!(indefinido.is_nan());
    assert!(!indefinido.is_finite());
    assert!((1.0_f64 / 0.0_f64).is_infinite());
    assert!(42.5_f64.is_finite());

    // `NaN` nunca é igual a si mesmo com `==`.
    assert!(indefinido != indefinido);

    // Arredondamento, limitação e constantes matemáticas.
    assert_eq!(3.7_f64.round(), 4.0);
    assert_eq!(3.7_f64.floor(), 3.0);
    assert_eq!(3.2_f64.ceil(), 4.0);
    assert_eq!((-3.7_f64).trunc(), -3.0);
    assert_eq!(12.5_f64.clamp(0.0, 10.0), 10.0);
    assert!(PI > 3.14 && PI < 3.15);

    // Ordenação total segura com `total_cmp`.
    let mut dados = [3.5_f64, -1.0, f64::NAN, 2.0, -0.0, 0.0];
    dados.sort_by(f64::total_cmp);
    assert_eq!(dados[0], -1.0);
    assert!(dados[5].is_nan());
}
```

## Booleanos (`bool`) {#bool}

O tipo `bool` tem apenas dois valores possíveis: `true` e `false`. Embora logicamente carregue apenas 1 bit de informação, em memória ele ocupa **1 byte inteiro** (`size_of::<bool>() == 1`). O motivo é arquitetural: na maioria das CPUs, cada endereço de memória aponta para um byte completo, então `bool` precisa de pelo menos um byte para que você possa criar uma referência `&bool` ou uma fatia `&[bool]`.

Além de `if` e operadores lógicos (`&&`, `||`, `!`), o `bool` possui dois métodos muito elegantes para transformar uma condição em `Option<T>`: `then_some` e `then`. A diferença entre eles é crucial:

- `cond.then_some(valor)`: avaliação **ansiosa** (*eager*). O argumento `valor` é avaliado *antes* mesmo de saber se `cond` é verdadeiro ou falso. Bom para literais e variáveis que já existem.
- `cond.then(|| expressao)`: avaliação **preguiçosa** (*lazy*). A closure só executa se `cond` for `true`. Use sempre que calcular o valor tiver custo de desempenho ou efeitos colaterais.

```rust
fn main() {
    assert_eq!(size_of::<bool>(), 1);

    let ativo = true;
    assert_eq!(ativo.then_some("ligado"), Some("ligado"));
    assert_eq!((!ativo).then_some("ligado"), None);

    // Com `then`, a closure só roda quando a condição é verdadeira.
    let mut execucoes = 0;
    let resultado_falso = false.then(|| {
        execucoes += 1;
        "caro"
    });
    assert_eq!(resultado_falso, None);
    assert_eq!(execucoes, 0);

    let resultado_verdadeiro = true.then(|| {
        execucoes += 1;
        "caro"
    });
    assert_eq!(resultado_verdadeiro, Some("caro"));
    assert_eq!(execucoes, 1);
}
```

## Caracteres (`char`) {#char}

Em C, um `char` é apenas um byte. Em Rust, isso seria enganoso diante de texto internacional. Um `char` em Rust representa um **valor escalar Unicode** (qualquer código entre `U+0000` e `U+D7FF`, ou entre `U+E000` e `U+10FFFF`).

Entenda bem a diferença de tamanho:

- Na memória, todo `char` ocupa **sempre 4 bytes** (`size_of::<char>() == 4`), seja `'a'`, `'ç'` ou `'🦀'`.
- Quando armazenado dentro de uma `&str` ou `String` (codificação **UTF-8**), o mesmo caractere ocupa de **1 a 4 bytes**: `'a'` ocupa 1 byte, `'é'` ocupa 2 bytes, `'€'` ocupa 3 bytes e `'🦀'` ocupa 4 bytes!

> **Atenção:** Um `char` não é sempre o que humanos chamam de "caractere visual" (grafema). Por exemplo, `"e\u{0301}"` (a letra `e` seguida do acento agudo combinante) parece um único `é` na tela, mas contém **dois** `char`s. E alguns emojis combinados contêm ainda mais `char`s.

Veja os métodos mais úteis do tipo primitivo `char`:

```rust
fn main() {
    assert_eq!(size_of::<char>(), 4);

    // Quantos bytes cada `char` precisa quando codificado em UTF-8.
    assert_eq!('a'.len_utf8(), 1);
    assert_eq!('é'.len_utf8(), 2);
    assert_eq!('€'.len_utf8(), 3);
    assert_eq!('🦀'.len_utf8(), 4);

    // Classificação Unicode e ASCII.
    assert!('ç'.is_alphabetic());
    assert!(!'ç'.is_ascii());
    assert!('7'.is_numeric());
    assert!('7'.is_alphanumeric());
    assert!('\n'.is_whitespace());

    // Conversão de dígito em qualquer base até 36.
    assert_eq!('9'.to_digit(10), Some(9));
    assert_eq!('f'.to_digit(16), Some(15));
    assert_eq!('g'.to_digit(16), None);

    // Codificando um `char` diretamente em um buffer na stack, sem heap.
    let mut buf = [0u8; 4];
    let texto: &str = '🦀'.encode_utf8(&mut buf);
    assert_eq!(texto, "🦀");
    assert_eq!(texto.len(), 4);

    // Por que `to_uppercase` devolve um iterador, e não um único `char`?
    // Porque em alemão 'ß' em maiúsculas vira duas letras: "SS"!
    let maiuscula: String = 'ß'.to_uppercase().collect();
    assert_eq!(maiuscula, "SS");
}
```

## Tuplas `(T, U, ...)` {#tuplas}

Uma tupla agrupa uma quantidade fixa de valores que podem ter tipos diferentes. Elas são ótimas para retornos múltiplos leves sem precisar criar uma `struct` inteira, como `(min, max)` ou `(quociente, resto)`.

Você acessa campos por índice (`.0`, `.1`, ...) ou por desestruturação em `let` e `match`. Um detalhe sintático clássico: uma tupla com **apenas 1 elemento** precisa de vírgula final (`(42,)`) para diferenciar do uso de parênteses para agrupamento (`(42)` é apenas o número `42`).

```rust
fn min_max(valores: &[i32]) -> Option<(i32, i32)> {
    let primeiro = *valores.first()?;
    let mut min = primeiro;
    let mut max = primeiro;
    for &v in &valores[1..] {
        if v < min { min = v; }
        if v > max { max = v; }
    }
    Some((min, max))
}

fn main() {
    let um_so = (42,);
    assert_eq!(um_so.0, 42);

    let (menor, maior) = min_max(&[7, 2, 9, 4]).unwrap();
    assert_eq!(menor, 2);
    assert_eq!(maior, 9);
}
```

> **Nota:** Por limitações históricas de traits antes de *const generics*, a biblioteca padrão implementa traits como `Debug`, `PartialEq`, `Eq`, `Ord`, `Hash` e `Default` em tuplas de até **12 elementos**. Se seu tipo precisa de mais campos do que isso, uma `struct` com campos nomeados quase sempre é a melhor escolha de design de qualquer maneira.

## Arrays `[T; N]` vs Fatias `[T]` / `&[T]` {#arrays-e-fatias}

Estes dois tipos trabalham lado a lado, mas têm papéis e representações de memória bem distintos:

- **Array `[T; N]`:** guarda exatamente `N` elementos do tipo `T` lado a lado (em geral na *stack* ou embutidos em outra struct). O comprimento `N` faz parte do tipo (`[i32; 3]` e `[i32; 4]` são tipos **diferentes**) e precisa ser conhecido na compilação.
- **Fatia `[T]` (*slice*):** representa uma visão contígua de comprimento dinâmico para elementos em qualquer lugar (um array, um `Vec<T>`, memória estática). Como `[T]` não tem tamanho fixo conhecido em tempo de compilação (*unsized*), você quase sempre o usa através de uma referência: `&[T]` (compartilhada) ou `&mut [T]` (mutável). Na memória, `&[T]` é um **fat pointer** (dois campos: ponteiro para o primeiro elemento + comprimento `len`).

```text
Array [i32; 4] na stack:    [ 10 | 20 | 30 | 40 ]

Fatia &[i32] (fat pointer): ( ptr ──► 20, len = 2 )
                                      └── visão de [20, 30]
```

Como `&[T]` aceita tanto `&[i32; 4]` quanto `&Vec<i32>` graças às coerções automáticas, prefira receber **`&[T]`** (e não `&Vec<T>`) nos parâmetros das suas funções quando você só precisa ler os elementos.

### Construindo e transformando arrays `[T; N]`

A sintaxe `[valor; N]` repete `valor` `N` vezes, mas exige que o tipo implemente `Copy` (ou que seja uma expressão `const { ... }`). Quando você quer criar um array calculando cada elemento a partir do índice ou quando o tipo não é `Copy` (como `String`), use `std::array::from_fn`. Para transformar cada elemento mantendo o tamanho fixo, use `.map(...)`; para criar um array de referências sem mover os dados, use `.each_ref()`.

```rust
use std::array;

fn main() {
    // `from_fn` funciona mesmo para tipos que não implementam `Copy`.
    let rotulos: [String; 3] = array::from_fn(|i| format!("item-{i}"));
    assert_eq!(rotulos[1], "item-1");

    // Expressões `const` inline (estáveis desde o Rust 1.79) também resolvem o caso de valor repetido.
    let vazias: [String; 3] = [const { String::new() }; 3];
    assert_eq!(vazias.len(), 3);

    // `map` transforma um array em outro de mesmo tamanho.
    let quadrados = [1, 2, 3, 4].map(|n| n * n);
    assert_eq!(quadrados, [1, 4, 9, 16]);

    // `each_ref` empresta cada elemento sem mover `rotulos`.
    let refs: [&String; 3] = rotulos.each_ref();
    assert_eq!(refs[2].as_str(), "item-2");
}
```

### Métodos indispensáveis de fatias (`&[T]` e `&mut [T]`)

Quase toda operação sobre sequências contíguas (inclusive em `Vec<T>`, via `Deref`) vive no tipo primitivo `[T]`:

- **Acesso seguro:** `get(i)` retorna `Option<&T>` sem entrar em pânico fora dos limites (ao contrário de `slice[i]`); `first()` e `last()` devolvem o primeiro e o último elemento como `Option<&T>`.
- **Agrupamento e janelas deslizantes:** `chunks(n)` divide em blocos que não se sobrepõem (o último pode ser menor; existe `chunks_exact(n)` se quiser só blocos cheios). Já `windows(n)` desliza uma janela de tamanho `n` passo a passo, ideal para comparar elementos vizinhos.
- **Divisão e busca:** `split_at(meio)` divide em duas fatias sem copiar dados (prefira `split_at_checked` se o índice vier de fora); `contains(&x)` faz busca linear; `binary_search(&x)` faz busca binária `O(log n)`.
- **Mutação *in-place* (em `&mut [T]`):** `sort()`, `sort_by_key()`, `reverse()`, `fill(valor)`.

> **Atenção:** Uma armadilha clássica é chamar `binary_search` em uma fatia que **não está ordenada**. O método não entra em pânico nem avisa: ele apenas devolve resultados sem sentido! Ordene a fatia antes ou garanta essa invariante.

```rust
fn main() {
    let numeros = [10, 20, 30, 40, 50];

    // Acesso seguro vs limites.
    assert_eq!(numeros.get(2), Some(&30));
    assert_eq!(numeros.get(99), None);
    assert_eq!(numeros.first(), Some(&10));
    assert_eq!(numeros.last(), Some(&50));

    // `chunks` (blocos disjuntos) vs `windows` (janelas sobrepostas).
    let blocos: Vec<&[i32]> = numeros.chunks(2).collect();
    assert_eq!(blocos, vec![&[10, 20][..], &[30, 40][..], &[50][..]]);

    let janelas: Vec<&[i32]> = numeros.windows(2).collect();
    assert_eq!(
        janelas,
        vec![&[10, 20][..], &[20, 30][..], &[30, 40][..], &[40, 50][..]]
    );

    // Divisão sem cópia e busca.
    let (esquerda, direita) = numeros.split_at(2);
    assert_eq!(esquerda, &[10, 20]);
    assert_eq!(direita, &[30, 40, 50]);
    assert!(numeros.contains(&40));
    assert_eq!(numeros.binary_search(&30), Ok(2));
    assert_eq!(numeros.binary_search(&25), Err(2)); // posição onde deveria ser inserido

    // Mutação em fatia mutável.
    let mut palavras = ["rust", "oi", "biblioteca", "sol"];
    palavras.sort_by_key(|p| p.len());
    assert_eq!(palavras, ["oi", "sol", "rust", "biblioteca"]);

    palavras.reverse();
    assert_eq!(palavras[0], "biblioteca");

    let mut buffer = [0u8; 4];
    buffer.fill(0xAA);
    assert_eq!(buffer, [0xAA, 0xAA, 0xAA, 0xAA]);
}
```

## Unidade `()` e o tipo *never* `!` {#unidade-e-never}

No extremo oposto dos tipos cheios de dados, o Rust tem dois tipos minimalistas fundamentais para o sistema de tipos.

### Unidade `()` (*unit*)

O tipo `()` é a tupla vazia. Ele tem exatamente **um** valor possível (também escrito `()`) e ocupa **zero bytes** em memória (*zero-sized type*, ou ZST). É o tipo de retorno implícito de funções que não devolvem nenhum dado útil (como `fn main()`) e o tipo de expressões que terminam em ponto e vírgula.

Ele também é muito útil em `Result<(), E>` (quando a operação pode falhar, mas em caso de sucesso não precisa retornar nada) e em `HashSet<T>`, que internamente funciona de forma parecida com um `HashMap<T, ()>` sem gastar memória extra com valores.

### O tipo *never* `!` (divergência)

Enquanto `()` tem **um** valor, o tipo `!` (chamado de *never*) não tem **nenhum** valor. Ele é um tipo desabitado (*uninhabited*) que representa computações que **nunca retornam normalmente** ao ponto de chamada.

Expressões com tipo `!` incluem `panic!(...)`, `return ...`, `break`, `continue`, um `loop {}` infinito sem `break` e funções como `std::process::exit(1)`.

A mágica do `!` é a **coerção *never-to-any***: como um valor de tipo `!` jamais pode ser produzido em tempo de execução, o compilador permite converter `!` automaticamente para *qualquer* outro tipo `T`. É por isso que este `match` e este `let ... else` compilam sem reclamar que os tipos dos ramos são diferentes:

```rust
fn extrair_positivo(opcao: Option<i32>) -> i32 {
    let valor = match opcao {
        // Este braço produz `i32`.
        Some(n) if n > 0 => n,
        // `return` tem tipo `!`, que sofre coerção automática para `i32`.
        _ => return 0,
    };
    valor * 2
}

fn ler_ou_padrao(entrada: Option<&str>) -> &str {
    // `continue` e `break` também têm tipo `!`.
    let Some(texto) = entrada else {
        return "padrão";
    };
    texto
}

fn main() {
    assert_eq!(size_of::<()>(), 0);
    assert_eq!(extrair_positivo(Some(5)), 10);
    assert_eq!(extrair_positivo(Some(-3)), 0);
    assert_eq!(extrair_positivo(None), 0);
    assert_eq!(ler_ou_padrao(None), "padrão");
}
```

Em Rust estável, você já usa `!` o tempo todo em assinaturas de funções divergentes (como `fn abortar() -> ! { panic!("erro fatal") }`). Por outro lado, usar `!` em posições arbitrárias de tipo (como `Result<T, !>`) passou por um longo período de estabilização; quando precisar representar hoje um erro impossível em código estável que funcione em qualquer versão moderna do compilador, a biblioteca padrão oferece o tipo vazio `std::convert::Infallible` (um `enum` sem nenhuma variante).

## Para saber mais na documentação oficial

- [Primitivos inteiros (`i32` e `u32`)](https://doc.rust-lang.org/std/primitive.i32.html)
- [Primitivos de ponto flutuante (`f64`)](https://doc.rust-lang.org/std/primitive.f64.html) e [constantes `std::f64::consts`](https://doc.rust-lang.org/std/f64/consts/index.html)
- [Primitivo `bool`](https://doc.rust-lang.org/std/primitive.bool.html)
- [Primitivo `char`](https://doc.rust-lang.org/std/primitive.char.html) e [módulo `std::char`](https://doc.rust-lang.org/std/char/index.html)
- [Primitivo `tuple`](https://doc.rust-lang.org/std/primitive.tuple.html)
- [Primitivo `array` (`[T; N]`)](https://doc.rust-lang.org/std/primitive.array.html) e [módulo `std::array`](https://doc.rust-lang.org/std/array/index.html)
- [Primitivo `slice` (`[T]`)](https://doc.rust-lang.org/std/primitive.slice.html) e [módulo `std::slice`](https://doc.rust-lang.org/std/slice/index.html)
- [Primitivo `unit` (`()`)](https://doc.rust-lang.org/std/primitive.unit.html)
- [Primitivo `never` (`!`)](https://doc.rust-lang.org/std/primitive.never.html)
