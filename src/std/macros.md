# Macros Padrão

Logo no seu primeiro `"Olá, Mundo!"` em Rust, você encontrou uma exclamação: `println!("Olá, Mundo!");`. A exclamação indica que `println!` não é uma função comum, e sim uma **macro**.

Por que essas ferramentas são macros e não funções? Em Rust, funções comuns têm número fixo de argumentos e tipos rígidos conhecidos na assinatura. Macros, por outro lado, são expandidas pelo compilador *antes* da geração de código final. Isso permite que elas:

- aceitem um número variável de argumentos (como `println!("{a} {b} {c}")` ou `vec![1, 2, 3, 4]`);
- verifiquem strings de formatação e tipos em **tempo de compilação** (se você escrever `println!("{} {}", 1)`, o código nem compila);
- inspecionem o texto do código-fonte (como `dbg!(a * 2)` imprimindo literalmente `"a * 2"`);
- acessem informações da compilação (como `file!()`, `line!()`, `env!("CARGO_PKG_VERSION")`).

A maioria das macros abaixo está no [prelude](prelude.md) e funciona em qualquer arquivo sem nenhum `use`. Tecnicamente, algumas são escritas em Rust dentro de `core`/`std` (como `vec!` e `dbg!`) e outras são embutidas diretamente no compilador (como `cfg!`, `include_str!` e `file!`).

## Impressão e saída {#impressao-e-saida}

O Rust separa com clareza **para onde** o texto vai e **se** ele aloca uma `String` ou escreve direto em um fluxo.

| Macro | Destino | Quebra de linha ao final? | Aloca `String`? | Retorna `Result`? |
| --- | --- | --- | --- | --- |
| `print!` | `stdout` (saída padrão) | Não | Não | Não (entra em pânico em falha) |
| `println!` | `stdout` (saída padrão) | Sim | Não | Não (entra em pânico em falha) |
| `eprint!` | `stderr` (saída de erro) | Não | Não | Não (entra em pânico em falha) |
| `eprintln!` | `stderr` (saída de erro) | Sim | Não | Não (entra em pânico em falha) |
| `format!` | Nova `String` na heap | Não | Sim | Não (infalível) |
| `write!` | Qualquer destino `fmt::Write` ou `io::Write` | Não | Não | Sim |
| `writeln!` | Qualquer destino `fmt::Write` ou `io::Write` | Sim | Não | Sim |

### `stdout` vs `stderr`

Em programas de linha de comando, separar `stdout` e `stderr` é uma prática essencial:

- **`stdout` (`print!` / `println!`)** é para o **resultado principal** do seu programa, aquele que o usuário pode redirecionar para outro comando ou arquivo (`meu_prog > saida.txt`). Em terminais, `stdout` normalmente é bufferizado por linha: ele só aparece na tela quando recebe `\n` ou quando você chama `io::stdout().flush()`.
- **`stderr` (`eprint!` / `eprintln!`)** é para **mensagens de erro, avisos, logs e progresso**. Mesmo que o usuário redirecione `stdout` para um arquivo, o que vai para `stderr` continua visível no terminal e não corrompe a saída de dados.

> **Dica:** Se você imprimir um prompt como `print!("Digite seu nome: ");` e logo depois ler do `stdin`, o texto pode não aparecer antes da digitação porque não houve `\n`. Chame `use std::io::Write; std::io::stdout().flush()?;` para forçar a escrita imediata.

### `format!`, `write!` e `writeln!`

Desde a Edição 2021, todas as macros de formatação aceitam captura implícita de variáveis dentro das chaves (`"{nome}"`), além de especificadores como `{:?}` para depuração. Para conhecer todas as opções de alinhamento, preenchimento e casas decimais, consulte o capítulo [Formatação de Texto (`std::fmt`)](fmt.md).

Quando você precisa montar um texto grande em um laço, `format!` cria uma `String` nova a cada iteração. Nesses casos, `write!` e `writeln!` são mais rápidos porque escrevem diretamente em um buffer já existente (como uma `String`, usando `std::fmt::Write`, ou um `File`/`Vec<u8>`, usando `std::io::Write`):

```rust
use std::fmt::Write as _; // traz apenas os métodos, sem ocupar o nome `Write`

fn main() {
    let nome = "Ana";
    let pontuacao = 98.5;

    // `format!` cria uma nova `String` na heap.
    let resumo = format!("{nome} fez {pontuacao:.1} pontos");
    assert_eq!(resumo, "Ana fez 98.5 pontos");

    // `write!` e `writeln!` reaproveitam o mesmo buffer, evitando alocações extras.
    let mut relatorio = String::new();
    for item in ["maçã", "banana", "caju"] {
        writeln!(&mut relatorio, "- {item}").expect("escrever em String não falha");
    }
    assert_eq!(relatorio, "- maçã\n- banana\n- caju\n");
}
```

## Depuração rápida com `dbg!` {#depuracao-rapida-com-dbg}

Quando você quer inspecionar um valor rapidamente durante o desenvolvimento, sua primeira reação pode ser espalhar `println!("x = {x:?}");` pelo código. A macro `dbg!` existe para tornar esse processo muito mais agradável e informativo:

1. Ela imprime no **`stderr`** o arquivo, a linha, a coluna, o texto literal da expressão e o valor formatado com `Debug` (no formato `[src/main.rs:5:13] x * 2 = 4`).
2. Ela **devolve o valor** avaliado, permitindo embrulhar subexpressões no meio de uma linha sem precisar criar variáveis temporárias.
3. Diferente de `debug_assert!`, `dbg!` **continua funcionando exatamente igual em compilações `--release`**, o que ajuda a investigar bugs que só aparecem com otimizações ligadas (mas lembre de removê-lo antes de finalizar o código!).

### A armadilha da posse (e como evitar com `&`)

Por devolver o valor da expressão, `dbg!` primeiro **move** (*takes ownership*) o argumento para dentro da macro. Com tipos `Copy` como `i32`, isso passa despercebido. Mas com uma `String` ou `Vec<T>`, chamar `dbg!(minha_string);` sem usar o retorno **consome e descarta** a variável!

A solução é simples: passe uma referência (`dbg!(&valor)`) quando só quiser espiar, ou reatribua o retorno (`let valor = dbg!(valor);`).

```rust
fn main() {
    let base = 2;
    // Podemos envolver apenas um pedaço da expressão: `dbg!` imprime `base * 2 = 4`
    // no stderr e devolve `4` para a soma continuar normalmente.
    let resultado = dbg!(base * 2) + 1;
    assert_eq!(resultado, 5);

    let texto = String::from("Rust");
    // Passando `&texto`, `dbg!` não move a `String`; ela continua válida depois!
    let _emprestado: &String = dbg!(&texto);
    assert_eq!(texto, "Rust");

    // Com múltiplos argumentos, `dbg!` imprime cada um e devolve uma tupla.
    let (x, y) = dbg!(10, 20);
    assert_eq!((x, y), (10, 20));

    // Uma vírgula final é ignorada (não cria tupla de 1 elemento).
    assert_eq!(1, dbg!(1u32,));
    assert_eq!((1,), dbg!((1u32,)));
}
```

## Construção e padrões {#construcao-e-padroes}

Duas macros muito presentes no código do dia a dia tornam a criação de vetores e a verificação de padrões bem mais concisas.

### `vec!`

A macro `vec!` cria um `Vec<T>` com a mesma sintaxe visual dos arrays:

- `vec![]` cria um vetor vazio (equivalente a `Vec::new()`).
- `vec![a, b, c]` cria um vetor com os elementos listados.
- `vec![valor; n]` cria um vetor repetindo `valor` `n` vezes, exigindo que o tipo implemente `Clone` (ao contrário de arrays, `n` pode ser dinâmico em tempo de execução).

> **Atenção:** A forma `vec![valor; n]` avalia `valor` **uma única vez** e chama `.clone()` `n - 1` vezes (ou constrói a partir dele). Isso gera uma surpresa clássica com tipos como `Rc<T>` ou `RefCell<T>`: `vec![Rc::new(1); 5]` cria cinco ponteiros apontando para **a mesma alocação**! Se você quer cinco instâncias independentes, use um iterador: `(0..5).map(|_| Rc::new(1)).collect::<Vec<_>>()`.

```rust
use std::rc::Rc;

fn main() {
    let numeros = vec![1, 2, 3];
    assert_eq!(numeros.len(), 3);

    let zeros = vec![0; 4];
    assert_eq!(zeros, [0, 0, 0, 0]);

    // Cuidado: `vec![Rc::new(1); 3]` compartilha a mesma instância!
    let compartilhados = vec![Rc::new(1); 3];
    assert!(Rc::ptr_eq(&compartilhados[0], &compartilhados[1]));

    // Para criar 3 instâncias distintas, use `map` + `collect` (ou `resize_with`).
    let distintos: Vec<Rc<i32>> = (0..3).map(|_| Rc::new(1)).collect();
    assert!(!Rc::ptr_eq(&distintos[0], &distintos[1]));
}
```

### `matches!`

Sempre que você precisa apenas saber se um valor casa com um padrão (um *enum*, um intervalo ou uma guarda `if`) e quer um `bool`, `matches!` substitui um bloco `match` verboso por uma única linha cristalina.

```rust
enum Estado {
    Aberto(u32),
    Fechado,
}

fn main() {
    let letra = 'r';
    assert!(matches!(letra, 'a'..='z' | 'A'..='Z'));

    let estado = Estado::Aberto(42);
    let fechado = Estado::Fechado;
    assert!(matches!(estado, Estado::Aberto(n) if n > 10));
    assert!(!matches!(fechado, Estado::Aberto(_)));

    // Também brilha dentro de filtros de iteradores.
    let opcoes = [Some(1), None, Some(5), Some(2)];
    let grandes = opcoes.iter().filter(|o| matches!(o, Some(x) if *x >= 2)).count();
    assert_eq!(grandes, 2);
}
```

*(Observação: variáveis capturadas no padrão, como `n` e `x` acima, existem apenas dentro da guarda `if` da própria macro; elas não vazam para o escopo externo.)*

## Asserções e testes {#assercoes-e-testes}

As macros de asserção garantem invariantes em tempo de execução, disparando um pânico se a condição for violada. Todas aceitam uma mensagem formatada opcional ao final: `assert_eq!(a, b, "falhou para id {id}")`.

### `assert!`, `assert_eq!` e `assert_ne!`

Essas três macros permanecem ativas tanto em compilações **debug** quanto em **release**. Prefira sempre `assert_eq!(esquerda, direita)` e `assert_ne!(esquerda, direita)` em vez de `assert!(esquerda == direita)`: quando falham, elas imprimem os **dois valores** lado a lado usando `Debug`, economizando muito tempo na investigação (por isso exigem `PartialEq` e `Debug` nos operandos).

### `debug_assert!`, `debug_assert_eq!` e `debug_assert_ne!`

Essas variantes se comportam de maneira idêntica em debug e em testes, mas **desaparecem completamente em compilações `--release`** (quando `cfg(debug_assertions)` é falso). Nem mesmo as expressões passadas como argumento são avaliadas em release!

> **Atenção:** Duas regras de ouro para `debug_assert!*`:
> 1. **Nunca** coloque lógica com efeitos colaterais dentro dela (como `debug_assert!(remover_item())`), pois em release a função sequer será chamada!
> 2. **Nunca** use `debug_assert!` para validar entrada externa, autenticação ou condições de segurança de memória (`unsafe`). Em release a proteção some. Use-a apenas para invariantes internas caras de checar que já deveriam ser garantidas pela sua lógica.

```rust
fn calcular_media(valores: &[f64]) -> f64 {
    // Pré-condição sempre verificada (debug e release).
    assert!(!valores.is_empty(), "a lista não pode estar vazia");
    valores.iter().sum::<f64>() / valores.len() as f64
}

fn main() {
    let media = calcular_media(&[10.0, 20.0, 30.0]);
    assert_eq!(media, 20.0);
    assert_ne!(media, 0.0);

    // Só roda em debug; em `--release` este trecho é removido pelo compilador.
    debug_assert!(media.is_finite(), "média deveria ser finita");
    debug_assert_eq!(2 + 2, 4);
    debug_assert_ne!(2 + 2, 5);
}
```

## Controle de fluxo e prototipação {#controle-de-fluxo-e-prototipacao}

As quatro macros deste grupo têm o mesmo efeito prático quando executadas: todas têm tipo *never* (`!`) e **encerram a thread atual com um pânico**. O que muda entre elas é a **intenção** comunicada a quem lê o código (e às IDEs e revisores):

| Macro | Mensagem padrão | O que ela comunica | Quando usar |
| --- | --- | --- | --- |
| `panic!(...)` | mensagem informada | Erro irrecuperável ou violação de contrato | Bug real, estado inválido que não deveria ser recuperado |
| `todo!(...)` | `"not yet implemented"` | "Ainda estou escrevendo isso" | Prototipação: preencher métodos ou braços de `match` que você vai implementar depois (IDEs costumam destacar `todo!`) |
| `unimplemented!(...)` | `"not implemented"` | "Isto não foi implementado (e talvez nem deva ser)" | Métodos obrigatórios de um trait que não fazem sentido para este tipo específico |
| `unreachable!(...)` | `"internal error: entered unreachable code"` | "Eu provei que este caminho é impossível" | Quando a lógica garante que um ramo nunca roda, mas o compilador não consegue provar isso sozinho (ex.: guardas em `match`) |

```rust
#[allow(dead_code)]
trait FormatoExportacao {
    fn nome(&self) -> &str;
    fn exportar_csv(&self) -> String;
    fn exportar_xml(&self) -> String;
}

struct RelatorioSimples;

impl FormatoExportacao for RelatorioSimples {
    fn nome(&self) -> &str {
        "simples"
    }

    fn exportar_csv(&self) -> String {
        // Planejamos implementar este método na próxima etapa.
        todo!("adicionar serialização CSV")
    }

    fn exportar_xml(&self) -> String {
        // XML não é suportado por design neste relatório.
        unimplemented!("este formato não suporta XML")
    }
}

fn classificar(opcao: Option<i32>) -> &'static str {
    match opcao {
        Some(n) if n >= 0 => "não negativo",
        Some(n) if n < 0 => "negativo",
        // O compilador não prova matematicamente que os guardas acima cobrem todo `i32`.
        Some(_) => unreachable!("todo i32 é >= 0 ou < 0"),
        None => "ausente",
    }
}

fn main() {
    let relatorio = RelatorioSimples;
    assert_eq!(relatorio.nome(), "simples");
    assert_eq!(classificar(Some(10)), "não negativo");
    assert_eq!(classificar(Some(-2)), "negativo");
    assert_eq!(classificar(None), "ausente");
}
```

> **Nota:** Não confunda a macro segura `unreachable!()` com a função `unsafe fn std::hint::unreachable_unchecked()`. A macro entra em pânico de forma segura se você tiver cometido um erro lógico; já `unreachable_unchecked()` causa **comportamento indefinido** (*undefined behavior*) se for alcançada.

## Macros de tempo de compilação {#tempo-de-compilacao}

O último grupo de macros padrão trabalha inteiramente enquanto o compilador está gerando seu binário, sem custo algum em tempo de execução.

### `cfg!`: checando plataforma e features como booleano

A macro `cfg!(...)` avalia uma condição de compilação (sistema operacional, arquitetura, feature do Cargo, `debug_assertions`) e expande para o literal `true` ou `false`.

A diferença crítica entre a **macro** `cfg!(...)` e o **atributo** `#[cfg(...)]` (que veremos em [Atributos Essenciais](attributes.md)) é que **`cfg!` não remove o código do ramo não escolhido**. Ambos os ramos de um `if cfg!(windows) { ... } else { ... }` precisam compilar em todas as plataformas! Use `cfg!` quando quiser apenas variar um valor ou condição simples sem duplicar funções inteiras.

### `env!` e `option_env!`: variáveis de ambiente na compilação

- `env!("NOME")`: lê a variável de ambiente **no momento da compilação** e devolve `&'static str`. Se ela não existir (ou não for UTF-8 válido), a compilação falha com erro. O Cargo define automaticamente variáveis úteis como `CARGO_PKG_VERSION` e `CARGO_PKG_NAME`.
- `option_env!("NOME")`: igual, mas devolve `Option<&'static str>` (`None` se a variável não existir na compilação).

Se você quiser ler uma variável de ambiente **enquanto o programa já está rodando**, use `std::env::var`, não `env!`.

### `include_str!` e `include_bytes!`: embutindo arquivos no binário

Essas macros leem um arquivo localizado relativamente ao arquivo `.rs` atual e embutem seu conteúdo diretamente dentro do executável final:

- `include_str!("template.html")` devolve `&'static str` (o arquivo precisa ser UTF-8 válido).
- `include_bytes!("icone.png")` devolve `&'static [u8; N]`.

É excelente para incluir arquivos de configuração padrão, scripts SQL ou pequenos ativos estáticos em um único binário portátil (apenas evite embutir arquivos gigantes, pois eles aumentam o tamanho do executável e da memória usada).

```rust,ignore
// Os caminhos são relativos a este arquivo .rs e verificados na compilação.
const TEXTO_PADRAO: &str = include_str!("mensagem.txt");
const CABECALHO_MAGICO: &[u8] = include_bytes!("assinatura.bin");

fn main() {
    println!("Mensagem embutida: {TEXTO_PADRAO}");
    println!("Tamanho do cabeçalho: {} bytes", CABECALHO_MAGICO.len());
}
```

### `concat!`, `stringify!` e `compile_error!`

- `concat!(...)`: junta literais (strings, números, caracteres, booleanos) em uma única `&'static str` estática durante a compilação.
- `stringify!(...)`: transforma literalmente os *tokens* passados em uma `&'static str` sem avaliá-los. Muito útil ao escrever suas próprias macros.
- `compile_error!("mensagem")`: aborta a compilação com uma mensagem clara e amigável. Quase sempre aparece junto de `#[cfg(...)]` ou dentro de ramos inválidos de macros.

### Localização no código-fonte

Quatro macros especiais expandem diretamente para a posição exata onde foram invocadas: `file!()`, `line!()`, `column!()` e `module_path!()`. Elas são a base de sistemas de log, frameworks de teste e ferramentas de diagnóstico (e são exatamente o que `dbg!` e `panic!` usam internamente).

Veja todas essas macros de compilação em ação:

```rust
fn main() {
    // `cfg!` retorna `bool` em tempo de compilação; ambos os ramos precisam ser válidos.
    let familia_os = if cfg!(windows) { "Windows" } else { "Unix ou outro" };
    assert!(!familia_os.is_empty());

    // `env!` exige a variável na compilação; `option_env!` devolve `Option`.
    let path_compilacao: Option<&'static str> = option_env!("PATH");
    assert!(path_compilacao.is_some() || path_compilacao.is_none());

    // `concat!` e `stringify!` produzem `&'static str` estática.
    let junta = concat!("Rust ", 2024, " ok=", true);
    assert_eq!(junta, "Rust 2024 ok=true");
    assert_eq!(stringify!(1 + 2 * 3), "1 + 2 * 3");

    // Informações da posição atual no código-fonte.
    let arquivo: &str = file!();
    let linha: u32 = line!();
    let coluna: u32 = column!();
    let modulo: &str = module_path!();
    assert!(!arquivo.is_empty());
    assert!(linha > 0 && coluna > 0);
    assert!(!modulo.is_empty());
}
```

E um exemplo típico de `compile_error!` para proteger combinações inválidas de configuração (aqui ilustrado como código que não compilaria se ambas as condições fossem verdadeiras):

```rust,no_run
// Se o usuário ativar simultaneamente duas features incompatíveis no Cargo.toml,
// a compilação falha cedo com uma mensagem clara em vez de um erro confuso.
#[cfg(all(feature = "modo_rapido", feature = "modo_seguro"))]
compile_error!("Escolha apenas uma das features: `modo_rapido` ou `modo_seguro`.");

fn main() {}
```

*(Menção rápida: na lista de macros da `std` você também encontrará `format_args!`, usada internamente pelas macros de formatação para evitar alocações, e `thread_local!`, explicada em [Threads e Sincronização](thread-and-sync.md).)*

## Para saber mais na documentação oficial

- [Macros padrão na documentação da `std`](https://doc.rust-lang.org/std/index.html#macros)
- [`println!`](https://doc.rust-lang.org/std/macro.println.html), [`eprintln!`](https://doc.rust-lang.org/std/macro.eprintln.html), [`format!`](https://doc.rust-lang.org/std/macro.format.html) e [`write!`](https://doc.rust-lang.org/std/macro.write.html)
- [`dbg!`](https://doc.rust-lang.org/std/macro.dbg.html)
- [`vec!`](https://doc.rust-lang.org/std/macro.vec.html) e [`matches!`](https://doc.rust-lang.org/std/macro.matches.html)
- [`assert!`](https://doc.rust-lang.org/std/macro.assert.html), [`assert_eq!`](https://doc.rust-lang.org/std/macro.assert_eq.html) e [`debug_assert!`](https://doc.rust-lang.org/std/macro.debug_assert.html)
- [`panic!`](https://doc.rust-lang.org/std/macro.panic.html), [`todo!`](https://doc.rust-lang.org/std/macro.todo.html), [`unimplemented!`](https://doc.rust-lang.org/std/macro.unimplemented.html) e [`unreachable!`](https://doc.rust-lang.org/std/macro.unreachable.html)
- [`cfg!`](https://doc.rust-lang.org/std/macro.cfg.html), [`env!`](https://doc.rust-lang.org/std/macro.env.html), [`option_env!`](https://doc.rust-lang.org/std/macro.option_env.html), [`include_str!`](https://doc.rust-lang.org/std/macro.include_str.html) e [`compile_error!`](https://doc.rust-lang.org/std/macro.compile_error.html)
