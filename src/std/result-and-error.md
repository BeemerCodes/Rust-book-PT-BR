# Erros Recuperáveis (Result, Error e panic)

Em Rust, o tratamento de erros parte de uma distinção clara entre duas categorias de problemas que pedem respostas diferentes:

- **Falhas esperadas e recuperáveis** (arquivo inexistente, porta ocupada, texto inválido digitado pela pessoa usuária, queda de rede): modeladas pelo enum `Result<T, E>` e pelas traits do módulo `std::error`.
- **Bugs e violações de invariantes** (índice fora do limite de um slice, `unwrap()` em um valor que deveria existir, falha em uma asserção interna): sinalizados com `panic!`, normalmente encerrando a *thread* ou o processo.

Diferentemente de linguagens baseadas em exceções invisíveis, uma função que pode falhar em Rust declara isso explicitamente na sua assinatura com `Result<T, E>`:

```rust
# #[allow(dead_code)]
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Assim como `Option<T>`, `Result<T, E>` e suas variantes `Ok` e `Err` já fazem parte do *prelude*. Muitos módulos da biblioteca padrão definem apelidos (*type aliases*) convenientes para evitar repetir o tipo de erro o tempo todo, como `std::io::Result<T>` (sinônimo de `Result<T, std::io::Error>`) e `std::fmt::Result` (sinônimo de `Result<(), std::fmt::Error>`).

> **Nota:** Assim como ocorre em `Option<T>`, `Result<T, E>` pode aproveitar a otimização de ponteiro nulo quando um dos lados (`T` ou `E`) possui um *niche* garantido (como `NonZeroI32`, `&U` ou `Box<U>`) e o outro lado é um tipo de tamanho zero e alinhamento 1 (como `()`). Por exemplo, `Result<NonZeroI32, ()>` e `Result<(), NonZeroI32>` têm o mesmo tamanho de `NonZeroI32`.

## Por que ignorar um `Result` gera aviso: `#[must_use]`

Um dos problemas clássicos de linguagens que retornam códigos de erro é que nada impede alguém de chamar a função e simplesmente esquecer de conferir o retorno. Em Rust, `Result` é anotado com o atributo `#[must_use]`. Se você descartar um `Result` sem tratá-lo, o compilador emite um aviso por meio do *lint* `unused_must_use`.

```rust,no_run
use std::fs::File;
use std::io::Write;

fn main() {
    let mut arquivo = File::create("dados.txt").expect("deveria criar o arquivo");
    // Aviso do compilador (unused_must_use): o Result retornado foi ignorado!
    arquivo.write_all(b"mensagem importante");
}
```

Essa proteção é especialmente valiosa em métodos que não devolvem nenhum dado útil em caso de sucesso, como `write_all` (retorno `io::Result<()>`). A única informação relevante do retorno é justamente se a gravação deu certo ou falhou. Quando você realmente precisa ignorar um erro de forma consciente (por exemplo, ao tentar escrever um aviso no `stderr` dentro de um código de limpeza), deixe a intenção explícita com `let _ = ...` e, de preferência, um comentário explicando o motivo.

## expect e unwrap {#expect-e-unwrap}

Embora `Result` exista para incentivar o tratamento de falhas, às vezes um erro retornado por uma API representa um bug para quem a chamou. Os métodos `unwrap()` e `expect("msg")` fazem a ponte entre os dois mundos: devolvem o valor dentro de `Ok(v)` ou entram em pânico caso encontrem `Err(e)`, imprimindo a representação `Debug` do erro (`E: Debug`).

Existem também `unwrap_err()` e `expect_err("msg")`, úteis principalmente em testes para afirmar que uma operação falhou; eles exigem `T: Debug`.

### Dois estilos de mensagem para `expect`

Entre `unwrap` e `expect`, prefira `expect` quase sempre. A documentação oficial de `std::error` destaca duas formas comuns de redigir a mensagem de `expect`:

- **Estilo de mensagem de erro** (menos informativo): `"variável PORTA não definida"`. Como o pânico já imprime o erro original (`NotPresent`) logo depois, a frase acaba apenas repetindo a causa.
- **Estilo de pré-condição** (recomendado): `"variável PORTA deveria ser definida pelo script de inicialização"`. O foco é no *porquê* de você acreditar que o `Result` seria `Ok`, acrescentando contexto valioso para quem vai depurar o pânico.

### Quando `expect` e `unwrap` são aceitáveis

- Em **testes** e protótipos rápidos, onde falhar imediatamente com pânico é exatamente o desejado.
- Quando uma **pré-condição invariável** foi garantida pelo próprio código, como converter um literal estático válido (`"127.0.0.1".parse::<std::net::IpAddr>().expect("IP literal válido")`).

Em contrapartida, nunca use `unwrap()` ou `expect()` para validar entrada do usuário, argumentos de linha de comando, arquivos externos ou respostas de rede em produção.

### Alternativas sem pânico com valor padrão

Quando você prefere substituir um erro por um valor padrão, `Result` oferece a mesma família de métodos vista em `Option`:

- `unwrap_or(padrao)`: avaliação imediata; use apenas para valores baratos.
- `unwrap_or_else(|err| ...)`: avaliação preguiçosa; recebe o erro `E`, permitindo inspecioná-lo ou registrar um aviso antes de calcular o valor substituto.
- `unwrap_or_default()`: retorna `T::default()` quando for `Err` (exige `T: Default`).

```rust
fn main() {
    let porta_ok: Result<u16, _> = "8080".parse();
    let porta_erro: Result<u16, _> = "invalida".parse();

    assert_eq!(porta_ok.unwrap_or(3000), 8080);
    assert_eq!(porta_erro.unwrap_or(3000), 3000);

    // unwrap_or_else só executa a closure se houver erro e dá acesso a `err`
    let mut ultimo_erro = String::new();
    let valor = "abc".parse::<i32>().unwrap_or_else(|err| {
        ultimo_erro = err.to_string();
        -1
    });
    assert_eq!(valor, -1);
    assert!(!ultimo_erro.is_empty());

    // unwrap_or_default usa 0 para i32
    assert_eq!("abc".parse::<i32>().unwrap_or_default(), 0);
}
```

## Combinadores: map, map_err e fluxo funcional {#map-e-map_err}

Assim como `Option`, `Result<T, E>` possui um conjunto rico de combinadores que permitem transformar tanto o canal de sucesso (`Ok`) quanto o canal de erro (`Err`) sem encadear vários blocos `match`.

- `map`: transforma `Ok(v)` em `Ok(f(v))`, mantendo `Err(e)` intacto.
- `map_err`: transforma `Err(e)` em `Err(f(e))`, mantendo `Ok(v)` intacto. Muito usado para converter erros de bibliotecas de baixo nível em erros de domínio ou adicionar contexto.
- `and_then`: encadeia outra operação que também retorna `Result<U, E>` (evitando `Result<Result<U, E>, E>`).
- `or_else`: chamado apenas em `Err(e)`, permite tentar uma alternativa de recuperação ou converter o erro para outro tipo `Result<T, F>`.
- `inspect` e `inspect_err`: recebem `&T` ou `&E` sem alterar o `Result`, ótimos para adicionar logs de diagnóstico no meio de um encadeamento.
- `ok()` e `err()`: convertem `Result<T, E>` em `Option<T>` ou `Option<E>`, descartando o outro lado.
- `transpose()`: converte `Result<Option<T>, E>` em `Option<Result<T, E>>`.

```rust
fn endereco_porta_par(texto: &str) -> Result<String, String> {
    texto
        .trim()
        .parse::<u16>()
        .map_err(|e| format!("falha ao ler porta '{texto}': {e}"))
        .and_then(|porta| {
            if porta % 2 == 0 {
                Ok(porta)
            } else {
                Err(format!("a porta {porta} precisa ser par"))
            }
        })
        .map(|porta| format!("127.0.0.1:{porta}"))
}

fn main() {
    let mut eventos = Vec::new();

    let ok_val = endereco_porta_par(" 8080 ")
        .inspect(|addr| eventos.push(format!("ok:{addr}")))
        .inspect_err(|e| eventos.push(format!("err:{e}")));
    assert_eq!(ok_val.as_deref(), Ok("127.0.0.1:8080"));

    let err_val = endereco_porta_par("8081")
        .or_else(|_| Ok::<String, String>(String::from("127.0.0.1:8000")));
    assert_eq!(err_val.as_deref(), Ok("127.0.0.1:8000"));

    // ok() e err() descartam o lado oposto
    assert_eq!(endereco_porta_par("8080").ok().as_deref(), Some("127.0.0.1:8080"));
    assert_eq!(endereco_porta_par("8080").err(), None);
    assert!(endereco_porta_par("xyz").err().is_some());

    assert_eq!(eventos, vec!["ok:127.0.0.1:8080"]);

    // transpose transforma Result<Option<T>, E> em Option<Result<T, E>>
    let r: Result<Option<i32>, &str> = Ok(Some(5));
    assert_eq!(r.transpose(), Some(Ok(5)));
    let vazio: Result<Option<i32>, &str> = Ok(None);
    assert_eq!(vazio.transpose(), None);
}
```

### Coletando iteradores em `Result<Vec<T>, E>`

`Result` implementa `FromIterator`: ao coletar um iterador de `Result<T, E>` para `Result<Vec<T>, E>`, você obtém `Ok(vec)` apenas se *todos* os itens forem `Ok`. No primeiro `Err(e)`, a coleta para imediatamente e devolve aquele `Err(e)`. O mesmo vale para `sum()` e `product()`.

Já se a sua intenção for processar todos os itens válidos e apenas ignorar (ou separar) os erros, você pode aproveitar o fato de `Result` também implementar `IntoIterator` (produzindo 1 item se `Ok`, 0 se `Err`) e usar `.flatten()`:

```rust
fn main() {
    let entradas_ok = ["10", "20", "30"];
    let todos: Result<Vec<i32>, _> = entradas_ok.into_iter().map(str::parse).collect();
    assert_eq!(todos, Ok(vec![10, 20, 30]));

    let entradas_mistas = ["10", "ops", "30"];
    let tudo_ou_nada: Result<Vec<i32>, _> =
        entradas_mistas.into_iter().map(str::parse).collect();
    assert!(tudo_ou_nada.is_err());

    // Separando erros e mantendo apenas os números válidos com inspect_err + flatten
    let mut erros = Vec::new();
    let validos: Vec<u8> = ["17", "nao", "99", "999"]
        .into_iter()
        .map(str::parse::<u8>)
        .inspect(|res| {
            if let Err(e) = res {
                erros.push(e.to_string());
            }
        })
        .flatten()
        .collect();

    assert_eq!(validos, vec![17, 99]);
    assert_eq!(erros.len(), 2);
}
```

## O operador `?` {#operador-interrogacao}

Encadear funções falíveis usando `match` manualmente gera muito código repetitivo. O operador `?` resolve isso de forma limpa e explícita: se a expressão resultar em `Ok(v)`, ele entrega `v`; se resultar em `Err(e)`, ele **retorna antecipadamente** da função atual com `Err(From::from(e))`.

Repare nesse detalhe fundamental: o `?` não apenas propaga o erro, ele **converte automaticamente** o erro interno `e` para o tipo de erro declarado na assinatura da função, desde que exista uma implementação de `From<ErroInterno> for ErroDaFuncao`.

```rust
use std::num::ParseIntError;

#[derive(Debug, PartialEq)]
enum ConfigError {
    FormatoInvalido,
    NumeroInvalido(ParseIntError),
}

// Permite que o operador `?` converta ParseIntError em ConfigError automaticamente.
impl From<ParseIntError> for ConfigError {
    fn from(erro: ParseIntError) -> Self {
        ConfigError::NumeroInvalido(erro)
    }
}

fn ler_par(linha: &str) -> Result<(u32, u32), ConfigError> {
    let (esq, dir) = linha.split_once(':').ok_or(ConfigError::FormatoInvalido)?;
    let largura = esq.trim().parse::<u32>()?; // converte ParseIntError via From
    let altura = dir.trim().parse::<u32>()?;
    Ok((largura, altura))
}

fn main() {
    assert_eq!(ler_par("1920 : 1080"), Ok((1920, 1080)));
    assert_eq!(ler_par("sem-dois-pontos"), Err(ConfigError::FormatoInvalido));
    assert!(matches!(
        ler_par("abc:10"),
        Err(ConfigError::NumeroInvalido(_))
    ));
}
```

> **Atenção:** Uma armadilha frequente é tentar usar `?` em um `Option` dentro de uma função que retorna `Result` (ou vice-versa). Como `Option` não se converte automaticamente em `Result`, você precisa dar um erro ao caso `None` com `.ok_or(...)` ou `.ok_or_else(...)`, exatamente como fizemos na primeira linha de `ler_par`.

Você também pode retornar `Result<(), Box<dyn std::error::Error>>` diretamente de `fn main()` em exemplos, scripts e programas de linha de comando; se um `?` falhar, Rust imprime o erro no `stderr` e encerra o processo com código de saída diferente de zero.

## A trait `std::error::Error` {#trait-error}

Para que seu tipo de erro integre bem com toda a biblioteca padrão e com crates do ecossistema, ele deve implementar a trait `std::error::Error`. Os únicos pré-requisitos obrigatórios são implementar `Debug` e `Display`:

- `Debug` descreve o erro para programadores (geralmente via `#[derive(Debug)]`).
- `Display` descreve o erro para humanos. Por convenção da biblioteca padrão, mensagens de erro são **curtas, em letras minúsculas e sem ponto final** (por exemplo, `"invalid digit found in string"` em `ParseIntError`).

O método mais importante fornecido pela trait `Error` é `fn source(&self) -> Option<&(dyn Error + 'static)>`.

Ele permite expor a **causa raiz** (*error source*) quando um erro de alto nível encapsula um erro de uma camada inferior. Isso possibilita montar relatórios completos percorrendo toda a cadeia de falhas.

> **Importante:** A documentação oficial recomenda uma regra clara para evitar mensagens duplicadas: em um erro que embrulha outro, **ou** você exibe o erro interno no `Display` do erro externo, **ou** o retorna em `Error::source()`, mas **não os dois ao mesmo tempo**.

Veja um exemplo completo que implementa `Display`, `Error` com `source()`, e também percorre a cadeia de causas:

```rust
use std::error::Error;
use std::fmt;
use std::num::ParseIntError;

#[derive(Debug)]
struct ErroConfiguracao {
    campo: &'static str,
    origem: ParseIntError,
}

impl fmt::Display for ErroConfiguracao {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        // Não incluímos `self.origem` aqui porque ele é exposto via source().
        write!(f, "valor inválido para o campo '{}'", self.campo)
    }
}

impl Error for ErroConfiguracao {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        Some(&self.origem)
    }
}

fn formatar_cadeia(erro: &(dyn Error + 'static)) -> Vec<String> {
    let mut mensagens = vec![erro.to_string()];
    let mut atual = erro.source();
    while let Some(causa) = atual {
        mensagens.push(causa.to_string());
        atual = causa.source();
    }
    mensagens
}

fn main() {
    let erro_parse = "xyz".parse::<u16>().unwrap_err();
    let erro = ErroConfiguracao {
        campo: "porta",
        origem: erro_parse,
    };

    let cadeia = formatar_cadeia(&erro);
    assert_eq!(cadeia.len(), 2);
    assert_eq!(cadeia[0], "valor inválido para o campo 'porta'");
    assert!(!cadeia[1].is_empty());
}
```

> **Nota:** Ao consultar código antigo, você pode ver os métodos `Error::description` e `Error::cause`. Ambos estão obsoletos (*deprecated*): use `Display`/`to_string()` no lugar de `description` e `Error::source()` no lugar de `cause`.

### Usando `Box<dyn Error>` e o ecossistema

Quando você escreve código de aplicação ou protótipos e não precisa que o chamador faça `match` em cada variante de erro, é muito prático usar um *trait object* como `Result<T, Box<dyn std::error::Error>>`. Praticamente todo tipo que implementa `Error + 'static` possui uma implementação de `From` para `Box<dyn Error>`, permitindo misturar `std::io::Error`, `ParseIntError` e seus próprios erros com `?` sem escrever um `enum` unificado.

Se precisar saber qual erro concreto está dentro do `Box<dyn Error>` depois, `dyn Error` fornece `is::<T>()` e `downcast_ref::<T>()` (e `downcast_mut::<T>()`):

```rust
use std::error::Error;
use std::num::ParseIntError;

fn executar(texto: &str) -> Result<u32, Box<dyn Error>> {
    let numero: u32 = texto.trim().parse()?;
    Ok(numero * 2)
}

fn main() {
    assert_eq!(executar("21").unwrap(), 42);

    let erro = executar("abc").unwrap_err();
    assert!(erro.is::<ParseIntError>());
    assert!(erro.downcast_ref::<ParseIntError>().is_some());
}
```

Em projetos maiores que atravessam *threads* (incluindo código assíncrono), costuma-se usar `Box<dyn Error + Send + Sync>`. E na prática, dois crates muito populares reduzem o trabalho repetitivo em torno da trait `Error`:

- **`thiserror`**: ótimo para **bibliotecas**, pois gera `Display`, `Error`, `source()` e `From` automaticamente via macros `#[derive(Error)]` em seus `enum`s e `struct`s tipados.
- **`anyhow`**: ótimo para **aplicações**, oferecendo um tipo de erro ergonômico com suporte fácil a contexto (`.context("...")`) e backtraces.

## panic!, catch_unwind e Backtrace {#panic-e-backtrace}

Quando ocorre um `panic!`, Rust tem duas estratégias configuráveis (via `panic = "unwind"` ou `panic = "abort"` no `Cargo.toml`):

1. **Unwinding (padrão):** percorre a pilha de chamadas de volta executando os destrutores (`Drop`) de cada variável no caminho, liberando memória e arquivos antes de encerrar a *thread*.
2. **Abort:** encerra o processo imediatamente, sem rodar destrutores, delegando a limpeza ao sistema operacional (gera binários menores).

### `std::panic::catch_unwind` NÃO é `try/catch`

A função `std::panic::catch_unwind` executa uma closure e captura um pânico de *unwinding*, retornando `Ok(valor)` ou `Err(causa)`:

```rust
use std::panic;

fn main() {
    let ok = panic::catch_unwind(|| 21 * 2);
    assert_eq!(ok.unwrap(), 42);

    let falhou = panic::catch_unwind(|| {
        panic!("algo deu muito errado");
    });
    assert!(falhou.is_err());
}
```

Apesar da aparência, **não use `catch_unwind` como mecanismo genérico de `try/catch`**:

1. **Ele não captura todos os pânicos:** se o binário for compilado com `panic = "abort"`, o processo morre imediatamente sem chance de captura.
2. **Segurança de estado:** pânicos acontecem quando invariantes foram quebradas. Por isso a closure exige o *bound* `UnwindSafe`, impedindo capturar diretamente referências mutáveis que poderiam ficar em estado corrompido (existe o *wrapper* `AssertUnwindSafe` para casos em que você comprova manualmente a segurança).
3. **Design idiomático:** APIs em Rust esperam que falhas normais usem `Result<T, E>`, que é mais rápido, previsível e visível nos tipos.

Onde `catch_unwind` realmente faz sentido? Em fronteiras bem delimitadas: evitar que um pânico atravesse código C via FFI (onde *unwinding* causaria comportamento indefinido) ou isolar um erro fatal dentro de uma tarefa específica em um servidor ou *runner* de testes para que o restante do sistema continue no ar.

### Inspecionando falhas com `RUST_BACKTRACE` e `std::backtrace::Backtrace`

Ao depurar um pânico durante o desenvolvimento, você pode pedir ao runtime para imprimir a pilha de chamadas (backtrace) definindo uma variável de ambiente:

```console
$ RUST_BACKTRACE=1 cargo run
$ RUST_BACKTRACE=full cargo run
```

`RUST_BACKTRACE=1` exibe um backtrace resumido; `RUST_BACKTRACE=full` inclui quadros internos extras (como funções do runtime e do próprio `std`). Para que nomes de arquivos e números de linha apareçam com precisão, o programa precisa ser compilado com informações de depuração (o perfil `dev` já ativa isso por padrão).

Você também pode capturar backtraces diretamente em código para anexá-los aos seus próprios tipos de erro usando `std::backtrace::Backtrace`:

```rust
use std::backtrace::{Backtrace, BacktraceStatus};

fn main() {
    // Respeita RUST_LIB_BACKTRACE / RUST_BACKTRACE; desabilitado por padrão.
    let bt = Backtrace::capture();
    match bt.status() {
        BacktraceStatus::Captured => {
            assert!(!bt.to_string().is_empty());
        }
        BacktraceStatus::Disabled | BacktraceStatus::Unsupported => {
            // Sem custo de captura quando desabilitado no ambiente.
        }
        _ => {}
    }

    // force_capture() ignora as variáveis de ambiente (operação custosa!).
    let _forcado = Backtrace::force_capture();
}
```

> **Dica:** Capturar um backtrace é relativamente caro em tempo de execução. Por isso `Backtrace::capture()` fica desativado a menos que `RUST_LIB_BACKTRACE` (prioritária) ou `RUST_BACKTRACE` esteja definida com um valor diferente de `0`. O estado dessas variáveis fica em cache na primeira captura feita pelo processo.

## Para saber mais na documentação oficial

- [Módulo `std::result`](https://doc.rust-lang.org/std/result/index.html): visão geral de `Result<T, E>`, `#[must_use]`, `?`, representação e combinadores.
- [Enum `std::result::Result`](https://doc.rust-lang.org/std/result/enum.Result.html): referência completa dos métodos de `Result`.
- [Módulo `std::error`](https://doc.rust-lang.org/std/error/index.html): os dois sistemas de erros do Rust e os estilos de mensagem para `expect`.
- [Trait `std::error::Error`](https://doc.rust-lang.org/std/error/trait.Error.html): contrato de `Display`, `Debug`, `source()` e métodos de downcast.
- [Módulo `std::panic`](https://doc.rust-lang.org/std/panic/index.html) e [função `catch_unwind`](https://doc.rust-lang.org/std/panic/fn.catch_unwind.html): detalhes sobre unwinding, `UnwindSafe` e limitações.
- [Módulo `std::backtrace`](https://doc.rust-lang.org/std/backtrace/index.html): variáveis de ambiente, `Backtrace::capture` e `BacktraceStatus`.
