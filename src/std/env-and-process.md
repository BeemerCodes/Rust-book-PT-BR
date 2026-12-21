# Ambiente e Processos (`std::env` e `std::process`)

Programas reais interagem o tempo inteiro com o sistema operacional ao seu redor: recebem argumentos pela linha de comando, leem configurações de variáveis de ambiente, executam ferramentas externas e devolvem um código de saída indicando se tudo deu certo. A biblioteca padrão divide essas tarefas entre `std::env` (inspeção do ambiente do processo atual) e `std::process` (execução de processos filhos e término do processo atual).

## Argumentos e variáveis de ambiente (`std::env`) {#argumentos-e-variaveis-de-ambiente}

Um padrão presente em todo o módulo `std::env` é a existência de funções em pares: uma versão sem sufixo (que devolve `String`) e uma versão terminada em `_os` (que devolve `OsString`). Assim como ocorre com caminhos em `std::path`, os sistemas operacionais não garantem que argumentos de linha de comando e variáveis de ambiente sejam UTF-8 válido.

- **`env::args()`** retorna um iterador sobre os argumentos como `String` e **entra em pânico** se algum argumento contiver bytes inválidos em UTF-8. **`env::args_os()`** devolve `OsString` e nunca entra em pânico por codificação.
- **`env::var(chave)`** retorna `Result<String, VarError>`, distinguindo uma variável ausente (`VarError::NotPresent`) de uma variável com conteúdo não UTF-8 (`VarError::NotUnicode(OsString)`). **`env::var_os(chave)`** retorna `Option<OsString>` (dá `None` se não estiver definida ou se houver erro), o que é prático quando você vai apenas repassar o valor para um `PathBuf` ou um `Command`.
- **`env::vars()`** e **`env::vars_os()`** retornam iteradores sobre uma captura (*snapshot*) de todas as variáveis do processo.

No iterador `env::args()`, o primeiro elemento (índice 0) costuma ser o caminho ou nome pelo qual o programa foi invocado. Use `.skip(1)` ou consuma o primeiro item com `.next()` para acessar apenas os argumentos passados pelo usuário. Não confie no argumento 0 como mecanismo de segurança, pois quem executa o processo pode preenchê-lo com qualquer texto; para descobrir o caminho real do executável em execução, prefira `env::current_exe()`.

> **Dica:** Para ferramentas de linha de comando pequenas, `env::args()` resolve bem. Quando precisar de flags (`--verbose`, `-o arquivo`), subcomandos, validação de tipos e ajuda gerada automaticamente (`--help`), o ecossistema Rust costuma adotar crates como `clap`.

```rust,no_run
use std::env::{self, VarError};
use std::path::PathBuf;

fn main() {
    let argumentos: Vec<String> = env::args().skip(1).collect();
    println!("Argumentos recebidos: {argumentos:?}");

    // Tratando explicitamente ausência vs UTF-8 inválido.
    match env::var("APP_MODO") {
        Ok(modo) => println!("Modo configurado: {modo}"),
        Err(VarError::NotPresent) => println!("APP_MODO ausente; usando 'producao'."),
        Err(VarError::NotUnicode(_)) => {
            eprintln!("APP_MODO contém bytes que não são UTF-8 válido.");
        }
    }

    // Quando o destino aceita OsString/PathBuf, var_os evita exigir UTF-8.
    if let Some(dir_cache) = env::var_os("APP_CACHE_DIR").map(PathBuf::from) {
        println!("Cache em: {}", dir_cache.display());
    }
}
```

### Diretórios importantes e constantes da plataforma

Além de argumentos e variáveis, `std::env` expõe informações úteis sobre o ambiente e o alvo de compilação (no submódulo `env::consts`):

- **`env::current_dir()`:** retorna o diretório de trabalho atual (`io::Result<PathBuf>`). Evite chamar `env::set_current_dir` em programas com múltiplas *threads*, pois o diretório atual é estado global compartilhado pelo processo inteiro.
- **`env::current_exe()`:** retorna o caminho completo do binário que está rodando (`io::Result<PathBuf>`).
- **`env::temp_dir()`:** retorna o diretório de arquivos temporários do sistema (`PathBuf`). Atenção: essa função apenas devolve o caminho (geralmente compartilhado por vários processos), sem criar um arquivo exclusivo para você. Para criar arquivos temporários sem riscos de colisão ou TOCTOU, prefira uma crate dedicada como `tempfile`.
- **`env::home_dir()`:** retorna `Option<PathBuf>` com a pasta pessoal do usuário quando conhecida. Para gravar configuração ou cache de aplicações, considere diretórios específicos da plataforma (como as variáveis XDG no Linux ou `APPDATA`/`LOCALAPPDATA` no Windows).
- **`env::split_paths` e `env::join_paths`:** separam e montam variáveis no formato de `PATH` respeitando o separador do sistema (`:` no Unix e `;` no Windows).
- **`env::consts`:** constantes definidas em tempo de compilação para o alvo atual, como `OS` (`"linux"`, `"windows"`, `"macos"`), `ARCH` (`"x86_64"`, `"aarch64"`), `FAMILY` (`"unix"`, `"windows"`), `EXE_EXTENSION`, `DLL_PREFIX` e `DLL_EXTENSION`.

```rust
use std::env;

fn main() {
    let atual = env::current_dir().expect("diretório atual acessível");
    let executavel = env::current_exe().expect("caminho do executável acessível");
    let temp = env::temp_dir();

    assert!(atual.is_absolute());
    assert!(executavel.is_file());
    assert!(temp.is_dir());

    assert!(!env::consts::OS.is_empty());
    assert!(!env::consts::ARCH.is_empty());
    assert!(!env::consts::FAMILY.is_empty());
}
```

### Por que `set_var` e `remove_var` são `unsafe` na Edição 2024?

Se você ler tutoriais antigos de Rust, verá chamadas diretas a `std::env::set_var("CHAVE", "VALOR")` e `std::env::remove_var("CHAVE")`. A partir do **Rust Edição 2024**, ambas as funções são **`unsafe`**.

O motivo é uma limitação real de sistemas operacionais tipo Unix (POSIX). Nessas plataformas, ler variáveis de ambiente **não é seguro entre *threads*** (*thread-safe*): não há trava global padronizada entre libc e aplicações. Se uma *thread* altera o ambiente com `set_var` ou `remove_var` enquanto outra *thread* apenas **lê** o ambiente, ocorre uma condição de corrida (*data race*) que pode gerar Comportamento Indefinido (*Undefined Behavior*), como leitura de memória já liberada.

O agravante é que você nem sempre sabe quando outra *thread* lê o ambiente: bibliotecas em C e até funções da própria biblioteca padrão (como resolução DNS em `std::net::ToSocketAddrs`) podem consultar variáveis de ambiente internamente. Conforme a documentação oficial, em programas *multi-thread* fora do Windows, a única opção realmente sólida é **não chamar** `set_var` nem `remove_var`. (Vale lembrar que testes unitários com `cargo test` também rodam em paralelo em múltiplas *threads* por padrão!)

> **Importante:** Quando quiser definir ou remover uma variável de ambiente para um processo filho, **não** altere o ambiente do processo atual. Use `Command::env("CHAVE", "VALOR")` ou `Command::env_remove("CHAVE")` diretamente no comando que você vai executar. Para configurações internas do seu próprio programa, prefira passar uma struct ou um `HashMap`.

## Executando comandos externos (`std::process::Command`) {#executando-comandos-externos}

Para lançar outros programas, `std::process::Command` adota o padrão *builder*. Você informa o nome ou caminho do executável em `Command::new`, configura argumentos, diretório e ambiente, e por fim escolhe como executá-lo.

Um detalhe essencial de segurança: **`Command` não invoca um shell** (`sh -c` ou `cmd.exe`) por padrão. Cada string passada em `.arg()` ou `.args()` vai diretamente para o programa filho como um elemento separado do array de argumentos (no Unix). Isso evita automaticamente falhas de *shell injection* e bugs com espaços, aspas ou cifrões em nomes de arquivos. Por outro lado, recursos exclusivos do shell como pipes (`|`), redirecionamentos (`>`) e globs (`*.rs`) não são interpretados por `Command`: em Rust, você faz isso explicitamente com `Stdio`, `std::fs` ou globbing no próprio código.

> **Nota:** No Windows, o sistema recebe uma única string de linha de comando e o próprio programa filho a divide em argumentos. O Rust escapa os argumentos automaticamente segundo as regras da biblioteca padrão C, mas arquivos `.bat` e `cmd.exe` possuem parsing não padrão e exigem cautela extra com entradas não confiáveis.

### `status()` vs `output()` vs `spawn()`

Depois de configurar o `Command`, escolha o método de execução de acordo com o que você precisa fazer com a saída e com o ciclo de vida do processo filho:

| Método | Retorno | Fluxos padrão iniciais | Quando usar |
| :--- | :--- | :--- | :--- |
| `status()` | `io::Result<ExitStatus>` | `stdin`, `stdout` e `stderr` herdados do pai | Quando quer mostrar a saída direto no terminal do usuário e só precisa saber se terminou bem |
| `output()` | `io::Result<Output>` | `stdin` nulo; `stdout` e `stderr` capturados (*piped*) | Quando quer ler a saída completa em `Vec<u8>` na memória (bom para saídas pequenas ou médias) |
| `spawn()` | `io::Result<Child>` | `stdin`, `stdout` e `stderr` herdados (configuráveis via `Stdio`) | Quando precisa continuar trabalhando em paralelo, enviar dados para `stdin`, encadear pipes ou matar o processo com `kill()` |

Uma **armadilha clássica** envolve o significado de `Ok` vs `Err` nessas chamadas. `output()`, `status()` e `spawn()` retornam **`Err`** somente se o processo **não pôde ser iniciado** (comando ausente no `PATH`, falta de permissão de execução, limite de processos ou biblioteca dinâmica faltando). Se o programa iniciou normalmente, mas falhou internamente e retornou código `1` ou `2`, a chamada ainda retorna **`Ok`**. Por isso, sempre verifique `status.success()` (ou `output.status.success()`). O método `status.code()` retorna `Option<i32>`: ele é `None` em sistemas Unix quando o processo foi encerrado por um sinal (como `SIGKILL`).

```rust,no_run
use std::io;
use std::process::Command;

fn main() -> io::Result<()> {
    let output = Command::new("echo")
        .arg("Olá do processo filho!")
        .env("SAUDACAO", "pt-BR")
        .current_dir(".")
        .output()?;

    if output.status.success() {
        let texto = String::from_utf8_lossy(&output.stdout);
        print!("Saída: {texto}");
    } else {
        let erro = String::from_utf8_lossy(&output.stderr);
        eprintln!(
            "Comando falhou (código {:?}): {erro}",
            output.status.code()
        );
    }

    Ok(())
}
```

### Redirecionamento com `Stdio`, pipes e prevenção de deadlock

A struct `Stdio` controla cada um dos três fluxos do filho: `Stdio::inherit()` (compartilha com o processo pai), `Stdio::null()` (descarta saída ou fornece EOF imediato na entrada) e `Stdio::piped()` (conecta um pipe entre pai e filho). Também é possível passar `Stdio::from(outro_handle)` para ligar a saída de um processo diretamente na entrada de outro, como um pipe de shell:

```rust,no_run
use std::io;
use std::process::{Command, Stdio};

fn main() -> io::Result<()> {
    let echo = Command::new("echo")
        .arg("Rust e rapido")
        .stdout(Stdio::piped())
        .spawn()?;

    let echo_out = echo.stdout.expect("stdout foi configurado como piped");

    let tr = Command::new("tr")
        .args(["a-z", "A-Z"])
        .stdin(Stdio::from(echo_out))
        .stdout(Stdio::piped())
        .spawn()?;

    let output = tr.wait_with_output()?;
    assert_eq!(output.stdout, b"RUST E RAPIDO\n");
    Ok(())
}
```

Quando o próprio processo pai escreve no `stdin` do filho (`ChildStdin`, que implementa `Write`) **e** também lê o `stdout` (`ChildStdout`, que implementa `Read`), existe um risco real de **deadlock**: se o filho produzir muita saída antes de terminar de ler o `stdin`, o buffer do pipe de saída do SO enche e o filho trava esperando o pai ler; enquanto isso, o pai continua travado tentando escrever mais no `stdin`.

A solução é escrever no `stdin` em uma *thread* separada (pegando a posse dele com `child.stdin.take()` para que seja fechado automaticamente ao final da *thread*, enviando EOF ao filho) enquanto a *thread* principal chama `wait_with_output()` para drenar `stdout` e `stderr` em paralelo:

```rust,no_run
use std::io::{self, Write};
use std::process::{Command, Stdio};
use std::thread;

fn main() -> io::Result<()> {
    let mut filho = Command::new("cat")
        .stdin(Stdio::piped())
        .stdout(Stdio::piped())
        .spawn()?;

    let mut stdin = filho.stdin.take().expect("stdin foi configurado como piped");
    let escritor = thread::spawn(move || {
        stdin.write_all(b"dados enviados pela thread\n")
        // stdin fecha aqui ao sair de escopo, enviando EOF para `cat`.
    });

    let output = filho.wait_with_output()?;
    escritor.join().expect("thread de escrita não entrou em pânico")?;

    assert_eq!(output.stdout, b"dados enviados pela thread\n");
    Ok(())
}
```

Se precisar de um processo completamente isolado das variáveis herdadas do pai, você também pode combinar `.env_clear()` seguido apenas das chamadas `.env(...)` estritamente necessárias.

## Retornando códigos de saída: `ExitCode` e o trait `Termination` {#exitcode-e-o-trait-termination}

Ao encerrar, todo processo informa ao processo pai (normalmente o shell) um código de saída indicando sucesso ou erro. Por convenção Unix e Windows, zero significa sucesso e qualquer valor diferente de zero representa uma falha.

Em Rust, existem dois tipos parecidos com propósitos diferentes:

- **`ExitStatus`** representa o resultado de um processo **filho** que terminou (retornado por `Command::status` ou `Child::wait`).
- **`ExitCode`** representa o código que o processo **atual** devolve ao seu pai ao encerrar normalmente.

Como códigos numéricos não têm significado idêntico em todas as plataformas, `ExitCode` oferece duas constantes portáveis: `ExitCode::SUCCESS` e `ExitCode::FAILURE`. Quando você precisa devolver um código específico (por exemplo, `2` para erro de uso da CLI), pode usar `ExitCode::from(2)` (implementa `From<u8>`).

O que permite escrever tanto `fn main() -> ExitCode` quanto `fn main() -> Result<(), Box<dyn Error>>` é o *trait* **`std::process::Termination`**, estabilizado no Rust 1.61:

```rust,no_run
use std::process::ExitCode;

pub trait Termination {
    fn report(self) -> ExitCode;
}
```

A biblioteca padrão já implementa `Termination` para:

- `()` (sempre retorna `ExitCode::SUCCESS`);
- `!` (o tipo *never*, para funções que nunca retornam);
- `ExitCode` (retorna a si mesmo);
- `Result<T, E>` onde `T: Termination` e `E: Debug` (quando é `Err(e)`, imprime `Error: {e:?}` em `stderr` e devolve `ExitCode::FAILURE`).

Você também pode implementar `Termination` para um enum próprio da sua aplicação, traduzindo cada classe de erro em um código de saída consistente e deixando o compilador garantir a limpeza normal de recursos:

```rust
use std::process::{ExitCode, Termination};

enum ResultadoCli {
    Ok,
    ArgumentoInvalido,
    FalhaInterna,
}

impl Termination for ResultadoCli {
    fn report(self) -> ExitCode {
        match self {
            ResultadoCli::Ok => ExitCode::SUCCESS,
            ResultadoCli::ArgumentoInvalido => ExitCode::from(2),
            ResultadoCli::FalhaInterna => ExitCode::FAILURE,
        }
    }
}

fn main() {
    assert_eq!(ResultadoCli::Ok.report(), ExitCode::SUCCESS);
    assert_eq!(ResultadoCli::ArgumentoInvalido.report(), ExitCode::from(2));
    assert_eq!(ResultadoCli::FalhaInterna.report(), ExitCode::FAILURE);
}
```

Em uma aplicação real, basta escrever `fn main() -> ExitCode` ou `fn main() -> ResultadoCli`:

```rust,no_run
use std::process::ExitCode;

fn executar(args: &[String]) -> Result<(), String> {
    if args.is_empty() {
        return Err("informe pelo menos um argumento".to_string());
    }
    Ok(())
}

fn main() -> ExitCode {
    let args: Vec<String> = std::env::args().skip(1).collect();
    match executar(&args) {
        Ok(()) => ExitCode::SUCCESS,
        Err(msg) => {
            eprintln!("erro: {msg}");
            ExitCode::from(2)
        }
    }
}
```

> **Atenção:** Evite chamar `std::process::exit(codigo)`. Essa função encerra o processo **imediatamente** sem desenrolar a pilha: **nenhum destrutor (`Drop`) é executado**, nem na *thread* atual nem nas demais. Buffers pendentes de `BufWriter` podem ser perdidos, arquivos temporários ficam para trás e travas ou conexões não são encerradas com cuidado. Prefira sempre deixar `main` retornar um `ExitCode` ou um `Result` para que todos os valores locais sejam descartados normalmente antes de o processo sair. (Já `std::process::abort()` é ainda mais drástico: termina o processo de maneira anormal sem sequer rodar handlers de saída da plataforma, sendo reservado para falhas irrecuperáveis.)

## Para saber mais na documentação oficial

- [Módulo `std::env`](https://doc.rust-lang.org/std/env/index.html)
- [Funções `env::args`](https://doc.rust-lang.org/std/env/fn.args.html) e [`env::args_os`](https://doc.rust-lang.org/std/env/fn.args_os.html)
- [Funções `env::var`](https://doc.rust-lang.org/std/env/fn.var.html), [`env::var_os`](https://doc.rust-lang.org/std/env/fn.var_os.html) e [Enum `env::VarError`](https://doc.rust-lang.org/std/env/enum.VarError.html)
- [Funções `env::set_var`](https://doc.rust-lang.org/std/env/fn.set_var.html) e [`env::remove_var`](https://doc.rust-lang.org/std/env/fn.remove_var.html) (detalhes de segurança na Edição 2024)
- [Funções `env::current_dir`](https://doc.rust-lang.org/std/env/fn.current_dir.html), [`env::current_exe`](https://doc.rust-lang.org/std/env/fn.current_exe.html), [`env::temp_dir`](https://doc.rust-lang.org/std/env/fn.temp_dir.html) e [`env::home_dir`](https://doc.rust-lang.org/std/env/fn.home_dir.html)
- [Funções `env::split_paths`](https://doc.rust-lang.org/std/env/fn.split_paths.html) e [`env::join_paths`](https://doc.rust-lang.org/std/env/fn.join_paths.html)
- [Módulo `std::env::consts`](https://doc.rust-lang.org/std/env/consts/index.html)
- [Módulo `std::process`](https://doc.rust-lang.org/std/process/index.html)
- [Struct `std::process::Command`](https://doc.rust-lang.org/std/process/struct.Command.html), [`Child`](https://doc.rust-lang.org/std/process/struct.Child.html), [`Output`](https://doc.rust-lang.org/std/process/struct.Output.html), [`ExitStatus`](https://doc.rust-lang.org/std/process/struct.ExitStatus.html) e [`Stdio`](https://doc.rust-lang.org/std/process/struct.Stdio.html)
- [Struct `std::process::ExitCode`](https://doc.rust-lang.org/std/process/struct.ExitCode.html) e [Trait `std::process::Termination`](https://doc.rust-lang.org/std/process/trait.Termination.html)
- [Funções `process::exit`](https://doc.rust-lang.org/std/process/fn.exit.html) e [`process::abort`](https://doc.rust-lang.org/std/process/fn.abort.html)
