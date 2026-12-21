# Entrada e Saída (`std::io`)

Todo programa útil precisa conversar com o mundo exterior: ler dados do teclado ou de um arquivo, imprimir respostas no terminal, enviar bytes pela rede ou gravar registros de log. Na biblioteca padrão do Rust, o módulo `std::io` fornece a base comum para quase todas essas operações.

A ideia central de `std::io` é separar **de onde vêm ou para onde vão os bytes** (um arquivo, uma conexão TCP, o terminal ou um buffer em memória) de **como você os lê ou escreve**. Essa separação acontece por meio de *traits*. Um arquivo aberto, um socket de rede e um `Vec<u8>` funcionam de maneiras muito diferentes no sistema operacional, mas todos implementam os mesmos contratos de leitura e escrita. Por convenção, a documentação do Rust chama tipos que implementam `Read` de *readers* (leitores) e tipos que implementam `Write` de *writers* (escritores).

> **Nota:** O Rust também adota um modelo de **segurança de I/O** (*I/O safety*) semelhante à segurança de memória. Tipos como `File` são donos exclusivos do seu descritor de arquivo (*file descriptor* ou *handle* no sistema operacional) e o fecham automaticamente no `Drop`. Isso evita que trechos diferentes do programa fechem ou reutilizem por engano o mesmo descritor inteiro cru, prevenindo bugs sutis de redirecionamento e segurança.

## Os traits centrais: `Read`, `Write`, `BufRead` e `Seek` {#traits-read-write-bufread-seek}

Quatro *traits* formam o núcleo de `std::io`. Em arquivos que fazem muita entrada e saída, é comum importá-los de uma só vez com o prelúdio de I/O usando `use std::io::prelude::*;`. Esse *glob import* traz para o escopo exatamente `Read`, `Write`, `BufRead` e `Seek`. Um erro muito comum de quem começa em Rust é abrir um `File` e tentar chamar `arquivo.read_to_string(...)` ou `arquivo.write_all(...)` sem importar esses *traits*. Como os métodos vivem em `Read` e `Write`, o compilador rejeita a chamada se o *trait* correspondente não estiver em escopo.

| Trait | Papel | Métodos mais usados | Implementadores comuns |
| :--- | :--- | :--- | :--- |
| `Read` | Lê bytes brutos de uma origem | `read`, `read_exact`, `read_to_end`, `read_to_string` | `File`, `TcpStream`, `Stdin`, `&[u8]`, `Cursor<T>` |
| `Write` | Escreve bytes brutos em um destino | `write`, `write_all`, `flush` | `File`, `TcpStream`, `Stdout`, `Stderr`, `Vec<u8>` |
| `BufRead` | Leitor com buffer interno para leituras estruturadas | `read_line`, `read_until`, `lines`, `split` | `BufReader<R>`, `StdinLock`, `&[u8]`, `Cursor<T>` |
| `Seek` | Move um cursor lógico dentro do fluxo de bytes | `seek`, `stream_position`, `rewind` | `File`, `Cursor<T>`, `BufReader<R>` (quando `R: Seek`) |

Uma diferença importante entre os métodos de `Read` e `Write` está nas **operações parciais**:

- `read(&mut buffer)` tenta ler *até* `buffer.len()` bytes e retorna `Ok(n)` com a quantidade realmente lida. Nada garante que `n` será igual ao tamanho do buffer, mesmo quando ainda existem dados. Quando não há mais nada para ler (fim de fluxo, ou *EOF*), ele retorna `Ok(0)`: isso **não** é um erro.
- `read_exact(&mut buffer)` continua lendo até preencher o buffer inteiro; se o fluxo terminar antes, retorna `Err` com `ErrorKind::UnexpectedEof`.
- `read_to_end(&mut vec)` e `read_to_string(&mut texto)` leem até o fim do fluxo (EOF). São práticos, mas perigosos em arquivos ou conexões sem limite de tamanho, porque carregam tudo para a memória.
- `write(&dados)` pode gravar *apenas parte* da fatia e retornar `Ok(n)`. Em quase todo código do dia a dia, prefira `write_all(&dados)`, que chama `write` em loop até gravar todos os bytes ou retornar um erro.

Já o *trait* `Seek` permite saltar para uma posição arbitrária sem ler os bytes do caminho. Ele recebe um valor de `SeekFrom`, com três variantes: `SeekFrom::Start(u64)` (contagem positiva a partir do início), `SeekFrom::End(i64)` (deslocamento a partir do fim, geralmente negativo) e `SeekFrom::Current(i64)` (deslocamento relativo à posição atual).

```rust,no_run
use std::fs::File;
use std::io::{self, SeekFrom};
use std::io::prelude::*;

fn main() -> io::Result<()> {
    let mut arquivo = File::open("registro.txt")?;
    let mut buffer = [0u8; 10];

    // Volta 10 bytes a partir do final do arquivo.
    arquivo.seek(SeekFrom::End(-10))?;

    // Lê até 10 bytes (pode ler menos em alguns cenários).
    let lidos = arquivo.read(&mut buffer)?;
    println!("Bytes finais: {:?}", &buffer[..lidos]);

    Ok(())
}
```

Como `&[u8]` implementa `Read` e `Vec<u8>` implementa `Write`, você consegue escrever funções genéricas sobre esses *traits* e usá-las tanto com arquivos reais quanto com fatias em memória. No exemplo a seguir, `contar_bytes` lê em pequenos blocos até receber `Ok(0)` (EOF):

```rust
use std::io::{self, Read};

fn contar_bytes<R: Read>(mut origem: R) -> io::Result<usize> {
    let mut bloco = [0u8; 4];
    let mut total = 0;

    loop {
        let lidos = origem.read(&mut bloco)?;
        if lidos == 0 {
            // Ok(0) indica fim do fluxo (EOF), não uma falha.
            break;
        }
        total += lidos;
    }

    Ok(total)
}

fn main() {
    let dados = b"Ola, Rust!";
    let total = contar_bytes(&dados[..]).expect("leitura em memória não falha");
    assert_eq!(total, 10);
}
```

Repare no detalhe `&dados[..]`: um array fixo `[u8; 10]` não implementa `Read`, mas uma fatia `&[u8]` implementa. Além disso, o `read` consome a fatia internamente avançando o ponteiro de início à medida que os bytes são lidos.

## Entrada e saída padrão: `stdin`, `stdout` e `stderr` {#entrada-e-saida-padrao}

Todo processo recebe três canais padrão do sistema operacional, expostos pelas funções `io::stdin()`, `io::stdout()` e `io::stderr()`:

- **`stdin` (entrada padrão):** lê dados enviados pelo teclado ou redirecionados de outro comando (por exemplo, `comando_a | seu_programa`).
- **`stdout` (saída padrão):** destino dos dados principais produzidos pelo programa, os mesmos escritos por `print!` e `println!`.
- **`stderr` (saída de erro padrão):** destino de mensagens de erro, avisos e logs de diagnóstico, os mesmos escritos por `eprint!` e `eprintln!`.

Separar `stdout` e `stderr` importa muito em ferramentas de linha de comando. Se alguém executar `seu_programa > saida.json`, os dados válidos vão para o arquivo e as mensagens de erro continuam visíveis no terminal sem corromper o JSON.

### Por que `print!` sem `\n` pode não aparecer imediatamente

Um dos sustos mais comuns para iniciantes ocorre ao escrever um prompt antes de ler do teclado:

```rust,no_run
use std::io::{self, Write};

fn main() -> io::Result<()> {
    print!("Digite seu nome: ");
    // Sem flush(), o texto pode continuar retido no buffer do stdout!
    io::stdout().flush()?;

    let mut nome = String::new();
    io::stdin().read_line(&mut nome)?;
    println!("Olá, {}!", nome.trim());

    Ok(())
}
```

Por que isso acontece? Conforme a documentação de `std::io::stdout`, quando `stdout` está conectado a um terminal, ele usa **bufferização por linha** (*line-buffered*): o buffer interno só é descarregado automaticamente quando encontra uma quebra de linha (`\n`), quando enche ou quando o handle é fechado ao final do programa. Se você usa `print!` sem `\n` e logo em seguida bloqueia esperando `stdin`, o usuário pode ver um terminal vazio enquanto o programa já está esperando uma resposta. Chamar `io::stdout().flush()?` força o envio imediato dos bytes acumulados. Já `io::stderr()` **não** é bufferizado por padrão, justamente para que mensagens de erro apareçam na hora, mesmo se o programa travar logo depois.

### Evitando overhead de sincronização com `lock()`

Os handles `Stdin`, `Stdout` e `Stderr` são compartilhados globalmente entre todas as *threads* do processo e protegidos por um *mutex* interno. Cada chamada avulsa a `writeln!` ou `read_line` adquire e libera esse *mutex*. Em um loop que imprime ou lê milhares de linhas, você pode adquirir a trava uma única vez usando `.lock()`.

Desde o Rust 1.61, `lock()` retorna guardas com tempo de vida `'static` (`StdinLock<'static>`, `StdoutLock<'static>`, `StderrLock<'static>`), então você pode encadear diretamente sem criar uma variável intermediária:

```rust,no_run
use std::io::{self, Write};

fn main() -> io::Result<()> {
    let mut out = io::stdout().lock();
    for numero in 1..=5 {
        writeln!(out, "Linha {numero}")?;
    }
    out.flush()?;
    Ok(())
}
```

Além de eliminar travas repetidas e impedir que saídas de outra *thread* se misturem no meio das suas linhas, `io::stdin().lock()` traz uma vantagem extra: `StdinLock` implementa `BufRead`, permitindo chamar `.lines()` ou `.read_line()` diretamente sobre ele sem precisar de um `BufReader`.

> **Atenção:** Enquanto um `StdoutLock` estiver vivo na *thread* atual, **não** chame `println!` nem tente adquirir outro `io::stdout().lock()` na mesma *thread*. Como o *mutex* global já está travado, o programa entrará em *deadlock* (ficará travado para sempre). Limite o escopo do `lock` ou solte-o com `drop(out)` antes de usar `println!`.

## Lendo linhas com `read_line` {#lendo-linhas-com-read_line}

O método `BufRead::read_line` (e o atalho homônimo em `Stdin`) é simples, mas concentra três armadilhas clássicas para quem está aprendendo Rust:

1. **`read_line` anexa ao final da `String`, não substitui.** Se você reaproveitar a mesma variável `buffer` dentro de um loop e esquecer de chamar `buffer.clear()`, cada iteração acumula todas as linhas anteriores.
2. **A quebra de linha é preservada.** No Linux e macOS o texto termina com `\n`; no Windows, com `\r\n`. Se você comparar `entrada == "sair"`, a comparação falhará porque a string na verdade é `"sair\n"`. Use `trim_end()` (para preservar espaços no início da linha) ou `trim()` (para remover espaços em branco de ambas as pontas).
3. **Fim de arquivo (EOF) retorna `Ok(0)`.** Pressionar `Ctrl+D` (Unix) ou `Ctrl+Z` (Windows) no terminal, ou chegar ao fim de um pipe, não produz `Err`: o `read_line` retorna `Ok(0)` sem anexar nada. Esquecer de checar esse retorno causa loops infinitos.

```rust,no_run
use std::io;

fn main() -> io::Result<()> {
    let mut entrada = String::new();
    let stdin = io::stdin();

    loop {
        // Limpa a String antes de ler para não concatenar linhas anteriores.
        entrada.clear();
        let bytes_lidos = stdin.read_line(&mut entrada)?;

        if bytes_lidos == 0 {
            // EOF alcançado.
            break;
        }

        // Remove \n ou \r\n do final mantendo eventuais espaços iniciais.
        let linha = entrada.trim_end();
        if linha == "sair" {
            break;
        }

        println!("Você digitou: {linha}");
    }

    Ok(())
}
```

Quando escolher `read_line` em vez de `lines()`? `read_line` reaproveita o mesmo buffer na *heap*, evitando uma nova alocação de `String` a cada linha lida, o que faz diferença ao processar arquivos gigantes em loops intensivos. Já `lines()` é mais legível para código cotidiano e já remove automaticamente `\n` e `\r\n`, mas aloca uma nova `String` por linha.

## Buffering com `BufReader`, `BufWriter` e `LineWriter` {#bufreader-e-bufwriter}

Ler ou gravar um byte por vez diretamente em um `File` ou `TcpStream` é muito lento. Cada chamada a `read` ou `write` nesses tipos dispara uma chamada de sistema (*syscall*) ao kernel do sistema operacional, envolvendo troca de contexto e sobrecarga fixa que rapidamente supera o tempo de copiar os bytes em si.

A solução são os adaptadores `BufReader<R>` e `BufWriter<W>`, que mantêm um buffer interno em memória (atualmente 8 KiB por padrão, um valor interno que pode mudar em versões futuras do Rust). Em vez de ir ao kernel a cada byte, o `BufReader` lê um bloco grande de uma vez e entrega os pedaços pela memória; de forma análoga, o `BufWriter` acumula várias escritas pequenas na memória e despacha tudo em uma única chamada ao sistema quando o buffer enche ou recebe `flush()`.

> **Dica:** Buffering **não** ajuda em todo cenário. Se você lê ou escreve um único bloco enorme de uma vez (por exemplo, 10 MiB com `write_all`), ou se o destino já está em memória (como `Vec<u8>`), adicionar `BufReader` ou `BufWriter` apenas acrescenta uma cópia extra desnecessária.

Além de reduzir *syscalls*, `BufReader` implementa `BufRead`, desbloqueando métodos ergonômicos como `lines()` (que retorna o iterador `io::Lines`), `read_line`, `read_until` e `split`:

```rust
use std::io::{self, BufRead, BufReader};

fn extrair_linhas_com_prefixo(dados: &[u8], prefixo: &str) -> io::Result<Vec<String>> {
    let leitor = BufReader::new(dados);
    let mut encontradas = Vec::new();

    for resultado in leitor.lines() {
        let linha = resultado?;
        if linha.starts_with(prefixo) {
            encontradas.push(linha);
        }
    }

    Ok(encontradas)
}

fn main() -> io::Result<()> {
    let entrada = b"INFO inicio\nERRO disco cheio\nINFO fim\nERRO timeout\n";
    let erros = extrair_linhas_com_prefixo(&entrada[..], "ERRO")?;
    assert_eq!(erros, vec!["ERRO disco cheio", "ERRO timeout"]);
    Ok(())
}
```

No lado da escrita, `BufWriter` exige atenção a uma armadilha crítica: **sempre chame `flush()?` antes de descartá-lo**. Embora a implementação de `Drop` para `BufWriter` tente descarregar o buffer automaticamente quando o valor sai de escopo, o método `drop` não pode retornar `Result`. Qualquer erro que acontecer nesse *flush* implícito (disco cheio, permissão revogada, conexão fechada) será **silenciosamente ignorado**. Chamar `flush()?` garante que o erro seja propagado e que o `Drop` encontre o buffer vazio.

```rust,no_run
use std::fs::File;
use std::io::{self, BufWriter, Write};

fn main() -> io::Result<()> {
    let arquivo = File::create("numeros.txt")?;
    let mut escritor = BufWriter::new(arquivo);

    for i in 0..1_000 {
        writeln!(escritor, "{i}")?;
    }

    // Essencial: captura falhas de escrita que seriam ignoradas no Drop.
    escritor.flush()?;
    Ok(())
}
```

Se você quer reduzir *syscalls* dentro de cada linha, mas precisa que cada linha completa vá imediatamente para o destino assim que termina com `\n` (caso típico de arquivos de log acompanhados em tempo real), use `LineWriter<W>`. Ele funciona como `BufWriter`, porém também descarrega automaticamente sempre que detecta o byte `0x0a` (`'\n'`). Assim como no `BufWriter`, chame `flush()?` ao final se houver chance de restar uma linha parcial sem quebra.

## Erros de I/O: `io::Error`, `ErrorKind` e `io::Result` {#io-error-e-result}

Quase todas as operações em `std::io` retornam `io::Result<T>`, um *type alias* definido como `std::result::Result<T, std::io::Error>`. Quando uma função não tem um valor útil para devolver em caso de sucesso, seu retorno idiomático é `io::Result<()>`, que também funciona perfeitamente com o operador `?` dentro de `fn main() -> io::Result<()>`.

A struct `io::Error` encapsula tanto erros vindos do sistema operacional (preservando o código nativo e a mensagem) quanto erros criados pelo próprio código via `io::Error::new(ErrorKind::..., "mensagem")`. Para decidir como reagir sem depender de mensagens de texto traduzidas ou códigos específicos de Linux/Windows, inspecione o método `.kind()`, que retorna uma variante do enum `io::ErrorKind`:

- **`ErrorKind::NotFound`:** o arquivo, diretório ou recurso não existe.
- **`ErrorKind::PermissionDenied`:** o processo não tem permissão para acessar ou modificar o recurso.
- **`ErrorKind::AlreadyExists`:** tentativa de criar exclusivamente algo que já existe.
- **`ErrorKind::UnexpectedEof`:** o fluxo terminou antes de completar uma leitura exigida, como em `read_exact`.
- **`ErrorKind::Interrupted`:** a operação foi interrompida por um sinal do sistema. Métodos como `read_to_end` e `write_all` tratam isso tentando novamente, mas `read` e `write` crus podem devolvê-la.

Veja como classificar diferentes falhas com `match erro.kind()`:

```rust
use std::io::{self, ErrorKind};

fn descrever_erro(erro: &io::Error) -> &'static str {
    match erro.kind() {
        ErrorKind::NotFound => "recurso não encontrado",
        ErrorKind::PermissionDenied => "permissão negada",
        ErrorKind::AlreadyExists => "recurso já existe",
        _ => "outro erro de entrada/saída",
    }
}

fn main() {
    let e1 = io::Error::new(ErrorKind::NotFound, "faltou config.toml");
    let e2 = io::Error::new(ErrorKind::PermissionDenied, "sem leitura");
    let e3 = io::Error::new(ErrorKind::AlreadyExists, "trava ocupada");

    assert_eq!(descrever_erro(&e1), "recurso não encontrado");
    assert_eq!(descrever_erro(&e2), "permissão negada");
    assert_eq!(descrever_erro(&e3), "recurso já existe");
}
```

> **Nota:** `ErrorKind` é marcado como `#[non_exhaustive]`, o que significa que novas variantes podem ser adicionadas em versões futuras do Rust. Por isso, o braço curinga `_` é obrigatório em expressões `match` sobre `erro.kind()`.

Em operações reais de arquivo, o mesmo padrão permite diferenciar falhas recuperáveis (como criar uma configuração padrão quando recebe `NotFound`) de falhas que devem ser devolvidas ao chamador com `?`:

```rust,no_run
use std::fs::File;
use std::io::{self, ErrorKind, Read};

fn ler_config_opcional(caminho: &str) -> io::Result<String> {
    let mut arquivo = match File::open(caminho) {
        Ok(f) => f,
        Err(e) if e.kind() == ErrorKind::NotFound => return Ok(String::new()),
        Err(e) if e.kind() == ErrorKind::PermissionDenied => {
            eprintln!("Aviso: sem permissão para ler {caminho}; usando padrão.");
            return Ok(String::new());
        }
        Err(e) => return Err(e),
    };

    let mut conteudo = String::new();
    arquivo.read_to_string(&mut conteudo)?;
    Ok(conteudo)
}

fn main() -> io::Result<()> {
    let cfg = ler_config_opcional("app.conf")?;
    println!("Configuração carregada ({} bytes)", cfg.len());
    Ok(())
}
```

## Testando em memória com `Cursor` e copiando fluxos com `io::copy` {#cursor-e-copy}

Quando uma função exige `Read`, `Write` e `Seek` (por exemplo, para atualizar um cabeçalho no início de um arquivo ou sobrescrever bytes no final), criar arquivos temporários reais em cada teste unitário deixa a suíte lenta e sujeita a resíduos no disco. É exatamente aí que entra `io::Cursor<T>`.

`Cursor` envolve um buffer em memória (qualquer coisa que exponha bytes via `AsRef<[u8]>`) e guarda internamente a posição atual (`position()`). Por causa disso:

- `Cursor<&[u8]>` implementa `Read`, `BufRead` e `Seek` (somente leitura).
- `Cursor<Vec<u8>>` e `Cursor<&mut [u8]>` implementam também `Write` (um `Vec<u8>` cresce automaticamente ao escrever no final; uma fatia mutável fixa falha se você tentar escrever além do fim dela).

O exemplo abaixo escreve uma função genérica `atualizar_cabecalho` que serve perfeitamente para um `File` em produção e é testada diretamente em memória com `Cursor<Vec<u8>>`:

```rust
use std::io::{self, Cursor, Read, Seek, SeekFrom, Write};

fn atualizar_cabecalho<S: Read + Write + Seek>(mut fluxo: S, versao: u8) -> io::Result<u8> {
    // Lê o identificador atual no início e avança para gravar a nova versão.
    let mut id = [0u8; 4];
    fluxo.seek(SeekFrom::Start(0))?;
    fluxo.read_exact(&mut id)?;

    // Volta para o byte 3 e sobrescreve apenas a versão.
    fluxo.seek(SeekFrom::Start(3))?;
    fluxo.write_all(&[versao])?;

    Ok(id[3])
}

fn main() -> io::Result<()> {
    let mut buffer = Cursor::new(vec![b'R', b'S', b'T', 1, 10, 20]);
    let versao_anterior = atualizar_cabecalho(&mut buffer, 2)?;

    assert_eq!(versao_anterior, 1);
    assert_eq!(buffer.position(), 4);
    assert_eq!(buffer.into_inner(), vec![b'R', b'S', b'T', 2, 10, 20]);
    Ok(())
}
```

Note que passamos `&mut buffer` para `atualizar_cabecalho`: como referências mutáveis `&mut T` também implementam `Read`, `Write` e `Seek` quando `T` os implementa, continuamos donos do `Cursor` após a chamada para inspecionar `.position()` e recuperar o `Vec<u8>` com `.into_inner()`.

Outra peça indispensável de `std::io` é a função `io::copy(&mut origem, &mut destino)`. Ela transfere todo o conteúdo de qualquer `Read` para qualquer `Write` usando um buffer interno, sem precisar carregar o fluxo inteiro na memória de uma vez, e retorna `io::Result<u64>` com o total de bytes copiados:

```rust
use std::io::{self, Cursor};

fn main() -> io::Result<()> {
    let mut origem = Cursor::new(b"Rust transfere bytes sem carregar tudo na RAM.");
    let mut destino = Cursor::new(Vec::new());

    let copiados = io::copy(&mut origem, &mut destino)?;
    let resultado = String::from_utf8(destino.into_inner()).expect("UTF-8 válido");

    assert_eq!(copiados, resultado.len() as u64);
    assert_eq!(resultado, "Rust transfere bytes sem carregar tudo na RAM.");
    Ok(())
}
```

Em ferramentas de linha de comando, a mesma função resolve um redirecionamento completo de `stdin` para `stdout` em uma única linha (adquirindo as travas para evitar sincronização repetida):

```rust,no_run
use std::io;

fn main() -> io::Result<()> {
    let mut entrada = io::stdin().lock();
    let mut saida = io::stdout().lock();
    io::copy(&mut entrada, &mut saida)?;
    Ok(())
}
```

Quando precisar limitar ou descartar parte do fluxo, `std::io` ainda traz adaptadores que combinam naturalmente com `io::copy`: `reader.take(n)` restringe a leitura aos próximos `n` bytes, `r1.chain(r2)` concatena dois leitores, `io::empty()` simula um leitor imediatamente em EOF e `io::sink()` descarta tudo o que for escrito.

## Para saber mais na documentação oficial

- [Módulo `std::io`](https://doc.rust-lang.org/std/io/index.html)
- [Prelúdio `std::io::prelude`](https://doc.rust-lang.org/std/io/prelude/index.html)
- [Trait `std::io::Read`](https://doc.rust-lang.org/std/io/trait.Read.html)
- [Trait `std::io::Write`](https://doc.rust-lang.org/std/io/trait.Write.html)
- [Trait `std::io::BufRead`](https://doc.rust-lang.org/std/io/trait.BufRead.html)
- [Trait `std::io::Seek`](https://doc.rust-lang.org/std/io/trait.Seek.html)
- [Struct `std::io::BufReader`](https://doc.rust-lang.org/std/io/struct.BufReader.html)
- [Struct `std::io::BufWriter`](https://doc.rust-lang.org/std/io/struct.BufWriter.html)
- [Struct `std::io::LineWriter`](https://doc.rust-lang.org/std/io/struct.LineWriter.html)
- [Struct `std::io::Cursor`](https://doc.rust-lang.org/std/io/struct.Cursor.html)
- [Struct `std::io::Error`](https://doc.rust-lang.org/std/io/struct.Error.html) e [Enum `std::io::ErrorKind`](https://doc.rust-lang.org/std/io/enum.ErrorKind.html)
- [Função `std::io::copy`](https://doc.rust-lang.org/std/io/fn.copy.html)
- [Funções `stdin`](https://doc.rust-lang.org/std/io/fn.stdin.html), [`stdout`](https://doc.rust-lang.org/std/io/fn.stdout.html) e [`stderr`](https://doc.rust-lang.org/std/io/fn.stderr.html)
