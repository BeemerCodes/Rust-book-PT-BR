# Formatação de Texto (std::fmt)

O módulo `std::fmt` concentra o sistema de formatação e impressão de texto do Rust. Ele alimenta uma família inteira de macros que compartilham exatamente a mesma sintaxe:

- `format!`: devolve uma nova `String` alocada no *heap*.
- `print!` e `println!`: escrevem diretamente na saída padrão (`stdout`), evitando alocar uma `String` intermediária.
- `eprint!` e `eprintln!`: iguais às anteriores, mas escrevem na saída de erro (`stderr`).
- `write!` e `writeln!`: escrevem em qualquer destino que implemente `std::fmt::Write` ou `std::io::Write`.
- `format_args!`: constrói um `fmt::Arguments<'_>` sem nenhuma alocação no *heap*, útil para bibliotecas de log e funções auxiliares.

Uma característica marcante dessas macros é que a **string de formato precisa ser um literal** conhecido em tempo de compilação. Isso permite ao compilador validar se o número de argumentos bate com os marcadores `{}` e se cada tipo realmente implementa a trait de formatação exigida, eliminando uma classe inteira de bugs comuns em `printf`.

> **Nota:** A formatação de `std::fmt` é **independente de *locale***. Mesmo que o sistema operacional esteja configurado para português (onde o separador decimal costuma ser vírgula), `format!("{}", 1.5)` produz sempre `"1.5"`, garantindo comportamento determinístico em qualquer máquina.

## Parâmetros posicionais, nomeados e captura direta

Dentro das chaves `{}`, você pode escolher qual argumento será inserido de quatro maneiras:

1. **Posicional implícito (`{}`):** consome os argumentos na ordem em que aparecem.
2. **Posicional explícito (`{0}`, `{1}`):** aponta para um índice específico, permitindo reordenar ou repetir valores.
3. **Nomeado (`{chave}` com `chave = valor` no final):** deixa chamadas com vários argumentos mais legíveis.
4. **Captura direta de variável (`{nome}`):** lê diretamente a variável `nome` do escopo atual (recurso muito usado no Rust moderno).

Três regras importantes evitam surpresas:

- Todo argumento passado deve ser usado na string de formato, caso contrário ocorre erro de compilação.
- Argumentos posicionais (sem nome) não podem aparecer *depois* de argumentos nomeados (`chave = valor`).
- A captura direta aceita apenas **identificadores simples**: para expressões como `usuario.nome` ou `x + 1`, passe o valor como argumento extra ou nomeado (`format!("{n}", n = usuario.nome)`).

Cuidado também ao misturar marcadores `{}` implícitos com `{0}`/`{1}` explícitos: os marcadores explícitos **não avançam** o cursor interno dos implícitos!

Para incluir os caracteres `{` e `}` literalmente no texto final, basta duplicá-los: `{{` e `}}`.

```rust
fn main() {
    // Posicionais implícitos e explícitos
    assert_eq!(format!("{} {}", 1, 2), "1 2");
    assert_eq!(format!("{1} {0} {1}", "a", "b"), "b a b");

    // Mistura sutil: `{1}` e `{0}` não avançam o cursor dos `{}` vazios!
    assert_eq!(format!("{1} {} {0} {}", 1, 2), "2 1 1 2");

    // Nomeados e captura direta de variável no escopo
    assert_eq!(format!("{a} -> {b}", b = 20, a = 10), "10 -> 20");
    let linguagem = "Rust";
    let edicao = 2024;
    assert_eq!(format!("{linguagem} {edicao}"), "Rust 2024");

    // Escape de chaves literais
    assert_eq!(format!("JSON: {{\"chave\": {}}}", 42), "JSON: {\"chave\": 42}");
    assert_eq!(format!("{{}}"), "{}");
}
```

## Especificadores de formatação {#especificadores-de-formatacao}

Os dois-pontos `:` dentro das chaves separam a identificação do argumento das opções de formatação. A gramática completa aceita por `std::fmt` segue esta ordem fixa:

```text
{[argumento]:[[preenchimento]alinhamento][sinal]['#']['0'][largura]['.' precisao][tipo]}
```

Nas seções abaixo, cada opção é demonstrada com exemplos verificáveis por `assert_eq!`.

### Largura, alinhamento e preenchimento

A largura define o número **mínimo** de caracteres da saída. Se o valor for menor, o espaço restante é preenchido de acordo com o alinhamento:

- `<`: alinhado à esquerda (padrão para texto).
- `^`: centralizado.
- `>`: alinhado à direita (padrão para números).

Qualquer caractere imediatamente antes de `<`, `^` ou `>` vira o caractere de preenchimento (como `{:*^10}`). Você também pode informar a largura dinamicamente com o sufixo `$`, apontando para um argumento `usize` (por posição como `{:1$}` ou por nome como `{:largura$}`).

```rust
fn main() {
    // Alinhamento com espaço
    assert_eq!(format!("{:<10}", "Rust"), "Rust      ");
    assert_eq!(format!("{:>10}", "Rust"), "      Rust");
    assert_eq!(format!("{:^10}", "Rust"), "   Rust   ");

    // Preenchimento personalizado
    assert_eq!(format!("{:*^10}", "Rust"), "***Rust***");
    assert_eq!(format!("{:-<10}", "ok"), "ok--------");
    assert_eq!(format!("{:.>10}", 42), "........42");

    // Largura padrão: texto à esquerda, número à direita
    assert_eq!(format!("{:6}", "oi"), "oi    ");
    assert_eq!(format!("{:6}", 42), "    42");

    // Largura dinâmica (o argumento precisa ser usize)
    let largura = 8;
    assert_eq!(format!("{:>largura$}", "fim"), "     fim");
    assert_eq!(format!("{:^1$}", "x", 5), "  x  ");
}
```

> **Nota:** Alguns tipos não aplicam alinhamento diretamente em suas implementações de `Debug`. Se precisar alinhar uma saída `{:?}`, formate-a primeiro em uma `String` e depois alinhe o resultado: `format!("{:^12}", format!("{:?}", Some(1)))`.

### Precisão e truncamento

O efeito de `.N` muda conforme o tipo do valor:

- Em **ponto flutuante**, define quantas casas decimais aparecem após o ponto (usando arredondamento *round half-to-even*, o padrão da IEEE 754).
- Em **strings**, atua como largura **máxima**, truncando o texto se for maior.
- Em **inteiros**, a precisão é ignorada.

Também é possível passar a precisão dinamicamente com `{:.prec$}` ou `{:.*}` (em que o argumento anterior ao valor fornece o `usize`).

```rust
fn main() {
    assert_eq!(format!("{:.2}", 3.14159), "3.14");
    assert_eq!(format!("{:.3}", 12.5), "12.500");

    // Arredondamento half-to-even (empate vai para o dígito par mais próximo)
    assert_eq!(format!("{:.3e}", 12345.0_f64), "1.234e4");
    assert_eq!(format!("{:.3e}", 12355.0_f64), "1.236e4");

    // Em texto, trunca para no máximo N caracteres
    assert_eq!(format!("{:.4}", "programação"), "prog");
    assert_eq!(format!("{:>8.4}", "programação"), "    prog");

    // Precisão dinâmica com $ e com .*
    let casas = 2;
    assert_eq!(format!("{:.casas$}", 7.1), "7.10");
    assert_eq!(format!("{:.*}", 2, 7.1), "7.10");
}
```

### Zeros à esquerda e sinal

- `0` preenche inteiros com zeros à esquerda, mantendo o sinal ou o prefixo de base na frente dos dígitos. Atenção: o sinal e o prefixo contam na largura total!
- `+` força a exibição do sinal mesmo em números positivos.

```rust
fn main() {
    assert_eq!(format!("{:05}", 42), "00042");
    assert_eq!(format!("{:05}", -42), "-0042"); // sinal ocupa 1 das 5 colunas
    assert_eq!(format!("{:+}", 42), "+42");
    assert_eq!(format!("{:+}", -42), "-42");
    assert_eq!(format!("{:+06}", 42), "+00042");
    assert_eq!(format!("{:#010x}", 27), "0x0000001b"); // prefixo 0x conta na largura!
}
```

### Bases numéricas, notação científica e ponteiros

O último caractere do especificador seleciona qual **trait** de formatação será chamada:

| Especificador | Trait exigida | Uso típico |
| --- | --- | --- |
| (vazio) | `Display` | Representação amigável para humanos |
| `?` / `#?` | `Debug` | Inspeção/depuração (`#?` indenta em múltiplas linhas) |
| `x?` / `X?` | `Debug` | Depuração com inteiros em hexadecimal |
| `b` / `#b` | `Binary` | Binário (com prefixo `0b` quando `#`) |
| `o` / `#o` | `Octal` | Octal (com prefixo `0o` quando `#`) |
| `x` / `#x` | `LowerHex` | Hexadecimal minúsculo (prefixo `0x` com `#`) |
| `X` / `#X` | `UpperHex` | Hexadecimal maiúsculo (prefixo `0x` com `#`) |
| `e` / `E` | `LowerExp` / `UpperExp` | Notação científica (`e` ou `E`) |
| `p` | `Pointer` | Endereço de memória de uma referência ou ponteiro |

```rust
fn main() {
    assert_eq!(format!("{:b}", 10), "1010");
    assert_eq!(format!("{:#b}", 10), "0b1010");
    assert_eq!(format!("{:o}", 64), "100");
    assert_eq!(format!("{:#o}", 64), "0o100");
    assert_eq!(format!("{:x}", 255), "ff");
    assert_eq!(format!("{:X}", 255), "FF");
    assert_eq!(format!("{:#x}", 255), "0xff");
    assert_eq!(format!("{:#X}", 255), "0xFF");
    assert_eq!(format!("{:e}", 1234.5), "1.2345e3");
    assert_eq!(format!("{:E}", 1234.5), "1.2345E3");

    // Endereço real varia entre execuções, mas sempre começa com "0x".
    let valor = 99;
    let endereco = format!("{:p}", &valor);
    assert!(endereco.starts_with("0x"));
}
```

## Display vs Debug {#display-vs-debug}

As duas traits de formatação mais importantes têm propósitos bem distintos:

- **`fmt::Debug` (`{:?}` e `{:#?}`):** voltada para programadores e depuração. Busca mostrar fielmente a estrutura interna do tipo. Quase todos os tipos públicos devem implementar `Debug`, normalmente com `#[derive(Debug)]`. A forma alternativa `{:#?}` quebra linhas e indenta estruturas aninhadas, facilitando ler structs grandes.
- **`fmt::Display` (`{}`):** voltada para pessoas usuárias e representações textuais limpas (como mensagens de erro ou saída de CLI). Nem todo tipo precisa ou deve implementar `Display` (um `Vec<T>`, por exemplo, não implementa `Display` porque não há um único formato óbvio para exibi-lo ao usuário final).

Veja como a mesma entrada difere entre `{}` e `{:?}`:

```rust
#[derive(Debug)]
struct Usuario {
    nome: &'static str,
    ativo: bool,
}

fn main() {
    assert_eq!(format!("{} {:?}", 'a', 'a'), "a 'a'");
    assert_eq!(format!("{} {:?}", "oi\n", "oi\n"), "oi\n \"oi\\n\"");
    assert_eq!(format!("{:x?}", [10, 255]), "[a, ff]");
    assert_eq!(format!("{:X?}", [10, 255]), "[A, FF]");

    let u = Usuario { nome: "Clara", ativo: true };
    assert_eq!((u.nome, u.ativo), ("Clara", true));
    assert_eq!(format!("{u:?}"), "Usuario { nome: \"Clara\", ativo: true }");
    assert_eq!(
        format!("{u:#?}"),
        "Usuario {\n    nome: \"Clara\",\n    ativo: true,\n}"
    );
}
```

> **Dica de segurança:** Se uma `struct` guarda segredos (como senhas, tokens ou chaves de API), evite `#[derive(Debug)]` direto para não vazar esse conteúdo em logs acidentalmente. Implemente `fmt::Debug` à mão usando `f.debug_struct(...)` e substitua o campo sensível por `"[OCULTO]"`.

## Implementando Display e escolhendo o `Write` certo {#implementando-display}

Para personalizar como seus tipos aparecem em `{}`, implemente `std::fmt::Display` definindo o método `fmt`:

```rust
use std::fmt;

#[derive(Debug)]
enum NivelLog {
    Info,
    Aviso,
    Erro,
}

impl fmt::Display for NivelLog {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let rotulo = match self {
            NivelLog::Info => "INFO",
            NivelLog::Aviso => "AVISO",
            NivelLog::Erro => "ERRO",
        };
        // f.pad respeita alinhamento e largura se alguém usar {:>8} ou {:^8}!
        f.pad(rotulo)
    }
}

#[derive(Debug)]
struct Coordenada {
    x: i32,
    y: i32,
}

impl fmt::Display for Coordenada {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        // f.alternate() detecta o flag '#' em {:#}.
        if f.alternate() {
            write!(f, "x={}, y={}", self.x, self.y)
        } else {
            write!(f, "({}, {})", self.x, self.y)
        }
    }
}

fn main() {
    assert_eq!(NivelLog::Info.to_string(), "INFO");
    assert_eq!(NivelLog::Erro.to_string(), "ERRO");
    let nivel = NivelLog::Aviso;
    assert_eq!(nivel.to_string(), "AVISO"); // ganho automático via blanket impl!
    assert_eq!(format!("[{nivel:^7}]"), "[ AVISO ]");

    let ponto = Coordenada { x: 3, y: -4 };
    assert_eq!(format!("{ponto}"), "(3, -4)");
    assert_eq!(format!("{ponto:#}"), "x=3, y=-4");
}
```

Dois detalhes valem destaque nessa implementação:

1. **Propagar o `fmt::Result`:** `fmt::Result` é um apelido para `Result<(), std::fmt::Error>`. Sempre propague erros vindos de `write!` (retornando o resultado ou usando `?`), mas nunca invente um erro próprio: `fmt::Error` não carrega detalhes e existe apenas para avisar que o fluxo de destino falhou ao gravar.
2. **`ToString` de graça:** implementar `fmt::Display` fornece automaticamente o método `.to_string()` graças a uma implementação genérica (*blanket implementation*) na biblioteca padrão. Não implemente `ToString` diretamente.

### `std::fmt::Write` vs `std::io::Write`

A macro `write!` funciona com duas traits distintas que têm exatamente o mesmo nome `Write`! Importar a errada é uma fonte clássica de confusão:

| Característica | `std::fmt::Write` | `std::io::Write` |
| --- | --- | --- |
| Tipo de dado aceito | Apenas texto UTF-8 válido (`&str`, `char`) | Bytes arbitrários (`&[u8]`) |
| Destinos comuns | `String`, `fmt::Formatter` | `File`, `TcpStream`, `Stdout`, `Vec<u8>` |
| Tipo de retorno | `std::fmt::Result` (`Error` opaco) | `std::io::Result<usize>` (erro detalhado do SO) |
| Suporte a `flush()` | Não | Sim |

```rust
use std::fmt::Write as _; // para escrever em String
use std::io::Write as _;  // para escrever em Vec<u8> (bytes)

fn main() {
    let mut texto = String::new();
    writeln!(&mut texto, "total = {}", 42).expect("escrever em String não falha");
    assert_eq!(texto, "total = 42\n");

    let mut bytes = Vec::new();
    write!(&mut bytes, "ok:{}", 1).expect("escrever em Vec<u8> não falha");
    assert_eq!(bytes, b"ok:1");
}
```

> **Dica:** Usar `use std::fmt::Write as _;` e `use std::io::Write as _;` permite ter os métodos de ambas as traits disponíveis no mesmo arquivo sem conflito de nomes. Se precisar otimizar um código que repassa formatação entre funções sem alocar uma `String` intermediária, use `format_args!` para passar `fmt::Arguments<'_>` diretamente para `write!`.

## Para saber mais na documentação oficial

- [Módulo `std::fmt`](https://doc.rust-lang.org/std/fmt/index.html): gramática completa, exemplos de precisão dinâmica, escaping e `format_args!`.
- [Trait `std::fmt::Display`](https://doc.rust-lang.org/std/fmt/trait.Display.html) e [trait `std::fmt::Debug`](https://doc.rust-lang.org/std/fmt/trait.Debug.html): contratos e utilitários como `debug_struct`.
- [Struct `std::fmt::Formatter`](https://doc.rust-lang.org/std/fmt/struct.Formatter.html): métodos auxiliares como `pad`, `pad_integral`, `precision` e `alternate`.
- [Trait `std::fmt::Write`](https://doc.rust-lang.org/std/fmt/trait.Write.html) e [trait `std::io::Write`](https://doc.rust-lang.org/std/io/trait.Write.html): diferenças entre escrita de texto UTF-8 e escrita de bytes.
