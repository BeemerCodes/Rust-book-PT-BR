# Arquivos, Diretórios e Caminhos (`std::fs` e `std::path`)

Trabalhar com o sistema de arquivos envolve dois problemas distintos: primeiro, **manipular o endereço** de arquivos e pastas de maneira portável entre Linux, macOS e Windows; segundo, **executar operações reais** no disco lidando com permissões, erros e concorrência entre processos. A biblioteca padrão separa essas responsabilidades em dois módulos complementares: `std::path` e `std::fs`.

## Caminhos portáveis com `Path` e `PathBuf` {#path-e-pathbuf}

Uma dúvida frequente de quem chega ao Rust é: por que não usar simplesmente `String` e `&str` para representar caminhos? O motivo é que os sistemas operacionais não garantem que nomes de arquivos sejam UTF-8 válido. No Unix, um caminho é uma sequência arbitrária de bytes (exceto `0`); no Windows, é uma sequência de unidades UTF-16 que pode conter pares substitutos isolados. Se `std::fs` exigisse `String`, um programa Rust nem sequer conseguiria abrir ou apagar determinados arquivos existentes no disco do usuário.

Para resolver isso, `std::path` oferece um par de tipos espelhado em `str`/`String` (construídos internamente sobre `OsStr`/`OsString`):

- **`Path`** é uma fatia emprestada e imutável (usada quase sempre como `&Path`), análoga a `&str`.
- **`PathBuf`** é um caminho com posse (*owned*) e mutável, análogo a `String`, capaz de crescer com `push` e ser alterado no lugar.

Nas suas próprias funções, evite exigir `&String` ou `&PathBuf`. A assinatura idiomática é genérica com `AsRef<Path>`, pois ela aceita `&str`, `String`, `&Path` e `PathBuf` sem alocações extras:

```rust
use std::path::{Path, PathBuf};

fn tem_extensao_rs<P: AsRef<Path>>(caminho: P) -> bool {
    let p = caminho.as_ref();
    p.extension().and_then(|ext| ext.to_str()) == Some("rs")
}

fn main() {
    assert!(tem_extensao_rs("src/main.rs"));
    assert!(tem_extensao_rs(String::from("lib.rs")));
    assert!(tem_extensao_rs(Path::new("mod.rs")));
    assert!(!tem_extensao_rs(PathBuf::from("Cargo.toml")));
}
```

### Construindo e decompondo caminhos

Nunca concatene caminhos com `format!("{pasta}/{arquivo}")` ou barras fixas. Use `Path::join` (que retorna um novo `PathBuf`) ou `PathBuf::push` (que modifica o caminho existente), porque ambos usam o separador nativo da plataforma (`std::path::MAIN_SEPARATOR`, isto é, `'/'` no Unix e `'\\'` no Windows) e evitam barras duplicadas.

Há, porém, uma **armadilha clássica** em `join` e `push`: se o argumento adicionado for um caminho **absoluto**, ele substitui o caminho inteiro em vez de ser concatenado. Isso segue a convenção padrão dos sistemas operacionais: se você juntar uma base com `"/etc/hosts"`, o resultado é `"/etc/hosts"`.

```rust
use std::ffi::OsStr;
use std::path::{Path, PathBuf};

fn main() {
    let base = Path::new("/projetos/app");
    let arquivo = base.join("src").join("main.rs");

    assert_eq!(arquivo.parent(), Some(Path::new("/projetos/app/src")));
    assert_eq!(arquivo.file_name(), Some(OsStr::new("main.rs")));
    assert_eq!(arquivo.file_stem(), Some(OsStr::new("main")));
    assert_eq!(arquivo.extension(), Some(OsStr::new("rs")));

    // with_extension cria um novo PathBuf trocando apenas a última extensão.
    let teste = arquivo.with_extension("bak");
    assert_eq!(teste, PathBuf::from("/projetos/app/src/main.bak"));

    // Remover a extensão passando string vazia.
    assert_eq!(arquivo.with_extension(""), PathBuf::from("/projetos/app/src/main"));

    // Armadilha: juntar um caminho absoluto descarta a base!
    let substituido = base.join("/etc/hosts");
    assert_eq!(substituido, PathBuf::from("/etc/hosts"));
}
```

Observe também dois detalhes sutis ao inspecionar extensões:

- Um arquivo oculto como `.gitignore` tem `file_stem() == Some(".gitignore")` e `extension() == None`, pois o ponto inicial faz parte do nome e não separa extensão.
- Um arquivo com extensão composta como `pacote.tar.gz` tem `file_stem() == Some("pacote.tar")` e `extension() == Some("gz")`: o `Path` considera apenas o último segmento após o ponto.

Quando já conhece todos os componentes de antemão, você pode usar `.iter().collect()` para construir um `PathBuf` de forma concisa:

```rust
use std::path::PathBuf;

fn main() {
    let mut caminho = PathBuf::from("dados");
    caminho.push("2026");
    caminho.push("relatorio");
    caminho.set_extension("csv");

    let equivalente: PathBuf = ["dados", "2026", "relatorio.csv"].iter().collect();
    assert_eq!(caminho, equivalente);
}
```

### Exibindo caminhos com `display()` e normalização

`Path` não implementa o *trait* `Display` diretamente, justamente porque pode conter bytes que não formam UTF-8 válido. Para imprimir um caminho com `println!` ou `format!`, chame `.display()`, que devolve um helper seguro (`std::path::Display`) e substitui eventuais sequências inválidas pelo caractere de substituição Unicode (`U+FFFD`) sem entrar em pânico. Se você precisar realmente de uma `&str`, use `.to_str()` (retorna `Option<&str>`, dando `None` se não for UTF-8) ou `.to_string_lossy()` (retorna `Cow<str>`, alocando apenas se precisar substituir bytes inválidos).

> **Nota:** Métodos puros de `Path` como comparações (`==`), `components()` e `iter()` realizam apenas uma **normalização sintática básica**: ignoram barras duplicadas, `.` intermediários e barras finais. Eles **não** acessam o disco, não resolvem `..` nem seguem links simbólicos. Quando precisar do caminho absoluto real com tudo resolvido, use `fs::canonicalize` (que consulta o sistema de arquivos e falha se o caminho não existir).

## Leitura e escrita simples de arquivos {#leitura-e-escrita-simples}

Para arquivos pequenos que cabem confortavelmente na memória, `std::fs` oferece funções diretas que abrem, realizam a operação inteira e fecham o arquivo em uma única chamada:

- **`fs::read_to_string(caminho)`:** lê todo o arquivo para uma `String`. Retorna erro se o arquivo não existir, se faltar permissão ou se os bytes não forem UTF-8 válido.
- **`fs::read(caminho)`:** lê todo o arquivo para um `Vec<u8>`. Essencial para arquivos binários (imagens, executáveis, arquivos compactados) ou textos em codificação diferente de UTF-8.
- **`fs::write(caminho, conteudo)`:** cria o arquivo se não existir ou **trunca** (apaga todo o conteúdo anterior) se já existir, gravando a fatia de bytes completa. Aceita qualquer `AsRef<[u8]>`, incluindo `&str`, `String`, `&[u8]` e `Vec<u8>`.

Quando o arquivo é grande demais para caber inteiro na memória (como um log de vários gigabytes) ou você precisa processar em *streaming*, não use esses atalhos: prefira `File` combinado com `BufReader` ou `BufWriter`, como veremos na próxima seção.

Para gerenciar arquivos existentes, `std::fs` também fornece três utilitários muito usados:

- **`fs::copy(origem, destino)`:** copia conteúdo e bits de permissão para o destino e retorna `io::Result<u64>` com o total de bytes copiados. Se o destino já existir, será sobrescrito.
- **`fs::rename(origem, destino)`:** move ou renomeia um arquivo ou diretório. Se o destino for um arquivo existente, ele é substituído em sistemas Unix. Pode falhar caso origem e destino estejam em sistemas de arquivos (partições ou discos) diferentes; nesses casos, é preciso copiar e depois remover.
- **`fs::remove_file(caminho)`:** remove um arquivo (ou link simbólico). Não serve para remover diretórios.

```rust,no_run
use std::fs;
use std::io;

fn main() -> io::Result<()> {
    // Cria ou sobrescreve o arquivo com texto UTF-8.
    fs::write("notas.txt", "Primeira linha\nSegunda linha\n")?;

    // Lê como texto e também como bytes brutos.
    let texto = fs::read_to_string("notas.txt")?;
    let bytes = fs::read("notas.txt")?;
    assert_eq!(texto.len(), bytes.len());

    // Copia, renomeia e apaga o arquivo temporário.
    let copiados = fs::copy("notas.txt", "notas_backup.txt")?;
    println!("{copiados} bytes copiados");

    fs::rename("notas_backup.txt", "notas_antigas.txt")?;
    fs::remove_file("notas_antigas.txt")?;
    Ok(())
}
```

## Controle fino com `File` e `OpenOptions` {#file-e-openoptions}

Quando você precisa de controle sobre o modo de abertura, leitura incremental, acréscimo ao final (*append*) ou escrita em posições específicas com `Seek`, trabalhe diretamente com `std::fs::File`.

Os três construtores de atalho cobrem os casos mais comuns:

- **`File::open(caminho)`:** abre em modo somente leitura; retorna erro (`ErrorKind::NotFound`) se o arquivo não existir.
- **`File::create(caminho)`:** abre em modo somente escrita; cria o arquivo se ele não existir, ou **zera todo o conteúdo** se ele já existir.
- **`File::create_new(caminho)`:** (disponível desde o Rust 1.77) cria um arquivo novo em modo leitura e escrita, mas **falha com `ErrorKind::AlreadyExists`** se o caminho já existir. É muito útil para garantir que você nunca vai sobrescrever dados por acidente.

Dois erros recorrentes de iniciantes merecem destaque: tentar ler de um handle obtido via `File::create` (que é apenas de escrita) e achar que `File::create` acrescenta ao final de um arquivo existente (na verdade, ele apaga tudo antes!). Além disso, lembre-se de que `File` **não** é bufferizado: se fizer muitas leituras ou escritas pequenas, envolva-o em `BufReader` ou `BufWriter`.

Quando o arquivo sai de escopo, o `Drop` de `File` o fecha automaticamente. Porém, assim como no `BufWriter`, erros ao fechar são ignorados no `Drop`. Se você precisa ter certeza de que os dados foram gravados fisicamente no dispositivo de armazenamento (por exemplo, em um banco de dados ou arquivo crítico), chame `arquivo.sync_all()?` (sincroniza dados e metadados) ou `arquivo.sync_data()?`.

Para qualquer combinação além desses três atalhos (como abrir para leitura e escrita ao mesmo tempo, ou acrescentar linhas sem apagar o conteúdo anterior), use o *builder* `OpenOptions`. Todas as flags começam como `false`:

```rust,no_run
use std::fs::OpenOptions;
use std::io::{self, BufReader, BufWriter, Read, Write};

fn registrar_evento(caminho: &str, mensagem: &str) -> io::Result<()> {
    let arquivo = OpenOptions::new()
        .create(true)
        .append(true)
        .open(caminho)?;

    let mut escritor = BufWriter::new(arquivo);
    writeln!(escritor, "{mensagem}")?;
    escritor.flush()?;
    Ok(())
}

fn criar_relatorio_exclusivo(caminho: &str, conteudo: &str) -> io::Result<()> {
    let mut arquivo = OpenOptions::new()
        .read(true)
        .write(true)
        .create_new(true)
        .open(caminho)?;

    arquivo.write_all(conteudo.as_bytes())?;
    arquivo.sync_all()?;

    // Também podemos ler o mesmo arquivo se voltarmos ao início com Seek.
    let mut leitor = BufReader::new(arquivo);
    let mut buffer = String::new();
    let _ = leitor.read_to_string(&mut buffer)?;
    Ok(())
}

fn main() -> io::Result<()> {
    registrar_evento("app.log", "Servidor iniciado")?;
    criar_relatorio_exclusivo("relatorio_2026.txt", "Resumo inicial\n")?;
    Ok(())
}
```

Alguns detalhes importantes sobre `OpenOptions`:

- **`create(true)` exige `write(true)` ou `append(true)`.** Tentar criar um arquivo apenas com `read(true)` e `create(true)` falha por combinação inválida de opções.
- **`create_new(true)` faz a verificação e a criação de forma atômica no SO.** Se ela for `true`, as flags `create` e `truncate` são ignoradas.
- **`append(true)`** garante que cada escrita vá para o final atual do arquivo, mesmo que outra *thread* ou processo também esteja anexando nele. Evite combinar `append(true)` com `truncate(true)`, pois o comportamento não faz sentido prático para logs e pode surpreender.
- Para o exemplo acima de `criar_relatorio_exclusivo`, se você realmente quisesse reler o texto que acabou de escrever em `arquivo`, seria necessário chamar `arquivo.seek(SeekFrom::Start(0))?` antes de `read_to_string`, porque o cursor fica posicionado no final após `write_all`.

## Diretórios e metadados {#diretorios-e-metadados}

Criar e remover diretórios em `std::fs` também oferece versões simples e recursivas:

- **`fs::create_dir(caminho)`** cria um único diretório; falha se o diretório pai não existir ou se o destino já existir.
- **`fs::create_dir_all(caminho)`** equivale a `mkdir -p`: cria todos os diretórios pais que estiverem faltando e não retorna erro se o diretório final já existir.
- **`fs::remove_dir(caminho)`** remove apenas um diretório vazio.
- **`fs::remove_dir_all(caminho)`** apaga o diretório e **todo** o seu conteúdo recursivamente (equivalente a `rm -rf`). Use com extremo cuidado, especialmente ao montar o caminho dinamicamente.

Para listar os itens de uma pasta, `fs::read_dir(caminho)` retorna `io::Result<ReadDir>`, um iterador que produz `io::Result<DirEntry>`. Repare que há **dois** níveis de `Result`: o primeiro verifica se o diretório pôde ser aberto; o segundo (a cada iteração do loop) verifica se a próxima entrada pôde ser lida. Outra característica importante é que **a ordem das entradas não é garantida**: ela depende do sistema de arquivos. Se precisar de ordem alfabética, colete os caminhos em um `Vec` e ordene com `.sort()`.

Já para consultar informações sobre um arquivo ou pasta (tipo, tamanho em bytes, permissões, data de modificação), existem duas funções principais:

- **`fs::metadata(caminho)`:** segue links simbólicos e retorna os metadados do alvo final.
- **`fs::symlink_metadata(caminho)`:** inspeciona o próprio link simbólico sem segui-lo.

Ao percorrer um `read_dir`, prefira `entrada.file_type()` ou `entrada.metadata()` em vez de chamar `fs::metadata(entrada.path())`: em muitos sistemas, `DirEntry` aproveita dados já obtidos durante a listagem, evitando chamadas extras ao disco. Note também que `DirEntry::metadata` não segue links simbólicos.

```rust,no_run
use std::fs;
use std::io;
use std::path::Path;

fn listar_arquivos_rs(pasta: &Path) -> io::Result<Vec<(String, u64)>> {
    let mut encontrados = Vec::new();

    for entrada in fs::read_dir(pasta)? {
        let entrada = entrada?;
        let caminho = entrada.path();
        let meta = entrada.metadata()?;

        if meta.is_file() && caminho.extension().and_then(|e| e.to_str()) == Some("rs") {
            let nome = entrada.file_name().to_string_lossy().into_owned();
            encontrados.push((nome, meta.len()));
        }
    }

    // Como read_dir não garante ordem, ordenamos antes de retornar.
    encontrados.sort_by(|a, b| a.0.cmp(&b.0));
    Ok(encontrados)
}

fn main() -> io::Result<()> {
    let destino = Path::new("saida/rascunhos");
    fs::create_dir_all(destino)?;

    for (nome, tamanho) in listar_arquivos_rs(Path::new("src"))? {
        println!("{nome}: {tamanho} bytes");
    }

    // Cuidado: remove a pasta e tudo dentro dela.
    fs::remove_dir_all("saida")?;
    Ok(())
}
```

## Armadilha de segurança e concorrência: TOCTOU {#toctou}

Um dos erros mais comuns ao lidar com arquivos em qualquer linguagem é checar uma condição antes de executar a operação:

```rust,no_run
use std::fs::File;
use std::io::{self, Write};
use std::path::Path;

fn main() -> io::Result<()> {
    let caminho = Path::new("dados.txt");

    // Frágil! Evite este padrão.
    if !caminho.exists() {
        // Janela de corrida: outro processo pode criar "dados.txt" aqui!
        let mut arquivo = File::create(caminho)?;
        arquivo.write_all(b"inicial\n")?;
    }

    Ok(())
}
```

Esse bug tem nome: **TOCTOU** (*Time of Check to Time of Use*, literalmente "tempo entre a verificação e o uso"). Entre o instante em que `caminho.exists()` consulta o sistema de arquivos e o instante em que `File::create(caminho)` roda, outro processo ou *thread* pode ter criado o arquivo, alterado permissões ou até substituído o caminho por um link simbólico apontando para um arquivo crítico do sistema.

Além da condição de corrida, `Path::exists()` carrega outra armadilha silenciosa: se faltar permissão para inspecionar um diretório pai, ele retorna **`false`**, escondendo o erro real de permissão como se o arquivo não existisse. A função mais recente `fs::exists(caminho)` melhora esse ponto ao retornar `io::Result<bool>` (permitindo detectar erros de permissão), mas a própria documentação oficial alerta que ela **não elimina** o problema de TOCTOU.

A forma idiomática e segura em Rust é **tentar realizar a operação diretamente** e tratar o `io::ErrorKind` devolvido pelo sistema operacional:

- **Quer criar apenas se não existir?** Use `File::create_new` (ou `OpenOptions::new().write(true).create_new(true)`) e trate `ErrorKind::AlreadyExists`. O kernel faz a checagem e a criação em uma única operação atômica.
- **Quer abrir se existir?** Chame `File::open` diretamente e trate `ErrorKind::NotFound`.
- **Vai fazer várias operações no mesmo arquivo?** Mantenha o `File` aberto durante todo o processo em vez de fechá-lo e reabri-lo pelo nome.

```rust,no_run
use std::fs::File;
use std::io::{self, ErrorKind, Write};
use std::path::Path;

fn criar_se_ausente(caminho: &Path, conteudo: &[u8]) -> io::Result<bool> {
    match File::create_new(caminho) {
        Ok(mut arquivo) => {
            arquivo.write_all(conteudo)?;
            Ok(true)
        }
        Err(e) if e.kind() == ErrorKind::AlreadyExists => Ok(false),
        Err(e) => Err(e),
    }
}

fn main() -> io::Result<()> {
    let criou = criar_se_ausente(Path::new("dados.txt"), b"inicial\n")?;
    println!("Arquivo criado agora? {criou}");
    Ok(())
}
```

Esse código é ao mesmo tempo mais curto, mais rápido (uma única chamada ao sistema em vez de duas) e imune à janela de corrida entre verificar e criar.

## Para saber mais na documentação oficial

- [Módulo `std::fs`](https://doc.rust-lang.org/std/fs/index.html)
- [Módulo `std::path`](https://doc.rust-lang.org/std/path/index.html)
- [Struct `std::path::Path`](https://doc.rust-lang.org/std/path/struct.Path.html) e [Struct `std::path::PathBuf`](https://doc.rust-lang.org/std/path/struct.PathBuf.html)
- [Struct `std::fs::File`](https://doc.rust-lang.org/std/fs/struct.File.html) e [Struct `std::fs::OpenOptions`](https://doc.rust-lang.org/std/fs/struct.OpenOptions.html)
- [Struct `std::fs::DirEntry`](https://doc.rust-lang.org/std/fs/struct.DirEntry.html) e [Struct `std::fs::Metadata`](https://doc.rust-lang.org/std/fs/struct.Metadata.html)
- [Funções `fs::read_to_string`](https://doc.rust-lang.org/std/fs/fn.read_to_string.html), [`fs::read`](https://doc.rust-lang.org/std/fs/fn.read.html) e [`fs::write`](https://doc.rust-lang.org/std/fs/fn.write.html)
- [Funções `fs::create_dir_all`](https://doc.rust-lang.org/std/fs/fn.create_dir_all.html), [`fs::remove_dir_all`](https://doc.rust-lang.org/std/fs/fn.remove_dir_all.html) e [`fs::read_dir`](https://doc.rust-lang.org/std/fs/fn.read_dir.html)
- [Funções `fs::exists`](https://doc.rust-lang.org/std/fs/fn.exists.html) e [`fs::canonicalize`](https://doc.rust-lang.org/std/fs/fn.canonicalize.html)
