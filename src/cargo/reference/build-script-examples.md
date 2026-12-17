<a id="build-script-examples"></a>
# Exemplos de Scripts de Build

As seções a seguir ilustram alguns exemplos de como escrever scripts de build.

Algumas funcionalidades comuns de scripts de build podem ser encontradas por meio de *crates* no [crates.io].
Confira a [palavra-chave
`build-dependencies`](https://crates.io/keywords/build-dependencies) para ver o que está
disponível. A seguir está uma amostra de alguns *crates* populares[^†]:

* [`bindgen`](https://crates.io/crates/bindgen) --- Gera automaticamente *bindings*
  FFI em Rust para bibliotecas C.
* [`cc`](https://crates.io/crates/cc) --- Compila C/C++/assembly.
* [`pkg-config`](https://crates.io/crates/pkg-config) --- Detecta bibliotecas do
  sistema usando o utilitário `pkg-config`.
* [`cmake`](https://crates.io/crates/cmake) --- Executa a ferramenta de build `cmake` para compilar uma biblioteca nativa.
* [`autocfg`](https://crates.io/crates/autocfg),
  [`rustc_version`](https://crates.io/crates/rustc_version),
  [`version_check`](https://crates.io/crates/version_check) --- Esses *crates*
  fornecem maneiras de implementar compilação condicional com base no
  `rustc` atual, como a versão do compilador.

[^†]: Esta lista não é uma recomendação oficial. Avalie suas dependências para ver qual
é a mais adequada para o seu projeto.

<a id="code-generation"></a>
## Geração de código

Alguns *packages* do Cargo precisam ter código gerado logo antes de serem compilados
por vários motivos. Aqui veremos um exemplo simples que gera uma
chamada de biblioteca como parte do script de build.

Primeiro, vamos dar uma olhada na estrutura de diretórios deste *package*:

```text
.
├── Cargo.toml
├── build.rs
└── src
    └── main.rs

1 directory, 3 files
```

Aqui podemos ver que temos um script de build `build.rs` e nosso binário em
`main.rs`. Este *package* tem um manifesto básico:

```toml
# Cargo.toml

[package]
name = "hello-from-generated-code"
version = "0.1.0"
edition = "2024"
```

Vamos ver o que há dentro do script de build:

```rust,no_run
// build.rs

use std::env;
use std::fs;
use std::path::Path;

fn main() {
    let out_dir = env::var_os("OUT_DIR").unwrap();
    let dest_path = Path::new(&out_dir).join("hello.rs");
    fs::write(
        &dest_path,
        "pub fn message() -> &'static str {
            \"Hello, World!\"
        }
        "
    ).unwrap();
    println!("cargo::rerun-if-changed=build.rs");
}
```

Há alguns pontos a observar aqui:

* O script usa a variável de ambiente `OUT_DIR` para descobrir onde os
  arquivos de saída devem ser localizados. Ele pode usar o diretório de trabalho atual do
  processo para encontrar onde os arquivos de entrada devem estar localizados, mas neste caso não
  temos nenhum arquivo de entrada.
* Em geral, scripts de build não devem modificar nenhum arquivo fora de `OUT_DIR`.
  Isso pode parecer aceitável à primeira vista, mas causa problemas quando você usa
  esse *crate* como uma dependência, pois há uma invariante *implícita* de que
  os códigos-fonte em `.cargo/registry` devem ser imutáveis. O `cargo` não permitirá tais
  scripts ao empacotar (*packaging*).
  * Às vezes, projetos querem versionar um arquivo gerado e tratá-lo como
    código-fonte. No entanto, nesse caso, o arquivo não deve ser gerado a partir do
    `build.rs`. Em vez disso, tenha um teste ou algo semelhante que verifique se o arquivo
    corresponde exatamente à versão gerada *e falhe se o resultado não
    corresponder*, e execute esse teste como parte do seu CI. (O teste pode gerar um
    arquivo temporário para comparar e, se você quiser atualizar o arquivo versionado,
    pode substituir o arquivo versionado por esse arquivo temporário.)
* Este script é relativamente simples, pois apenas escreve um pequeno arquivo gerado.
  Pode-se imaginar que outras operações mais complexas poderiam ocorrer, como
  gerar um módulo Rust a partir de um arquivo de cabeçalho C ou de outra definição de linguagem,
  por exemplo.
* A [instrução `rerun-if-changed`](build-scripts.md#rerun-if-changed)
  informa ao Cargo que o script de build só precisa ser executado novamente se o próprio script
  de build mudar. Sem essa linha, o Cargo executará automaticamente o script de build
  se qualquer arquivo no *package* mudar. Se sua geração de código usar alguns
  arquivos de entrada, é aqui que você imprimiria uma lista de cada um desses arquivos.

Em seguida, vamos dar uma olhada na biblioteca em si:

```rust,ignore
// src/main.rs

include!(concat!(env!("OUT_DIR"), "/hello.rs"));

fn main() {
    println!("{}", message());
}
```

É aqui que a verdadeira mágica acontece. A biblioteca está usando a
[*macro* `include!`][include-macro] definida pelo `rustc` em combinação com as *macros*
[`concat!`][concat-macro] e [`env!`][env-macro] para incluir o
arquivo gerado (`hello.rs`) na compilação do *crate*.

Usando a estrutura mostrada aqui, os *crates* podem incluir qualquer número de arquivos gerados
pelo próprio script de build.

[include-macro]: https://doc.rust-lang.org/std/macro.include.html
[concat-macro]: https://doc.rust-lang.org/std/macro.concat.html
[env-macro]: https://doc.rust-lang.org/std/macro.env.html

<a id="building-a-native-library"></a>
## Compilando uma biblioteca nativa

Às vezes é necessário compilar algum código nativo em C ou C++ como parte de um
*package*. Esse é outro excelente caso de uso de aproveitamento do script de build para
compilar uma biblioteca nativa antes do próprio *crate* Rust. Como exemplo, criaremos
uma biblioteca Rust que chama código em C para imprimir “Hello, World!”.

Assim como antes, vamos primeiro dar uma olhada no layout do *package*:

```text
.
├── Cargo.toml
├── build.rs
└── src
    ├── hello.c
    └── main.rs

1 directory, 4 files
```

Bem parecido com antes! Em seguida, o manifesto:

```toml
# Cargo.toml

[package]
name = "hello-world-from-c"
version = "0.1.0"
edition = "2024"
```

Por enquanto não vamos usar nenhuma dependência de build, então vamos dar uma olhada no
script de build agora:

```rust,no_run
// build.rs

use std::process::Command;
use std::env;
use std::path::Path;

fn main() {
    let out_dir = env::var("OUT_DIR").unwrap();

    // Observe que há várias desvantagens nessa abordagem; os comentários
    // abaixo detalham como melhorar a portabilidade desses comandos.
    Command::new("gcc").args(&["src/hello.c", "-c", "-fPIC", "-o"])
                       .arg(&format!("{}/hello.o", out_dir))
                       .status().unwrap();
    Command::new("ar").args(&["crus", "libhello.a", "hello.o"])
                      .current_dir(&Path::new(&out_dir))
                      .status().unwrap();

    println!("cargo::rustc-link-search=native={}", out_dir);
    println!("cargo::rustc-link-lib=static=hello");
    println!("cargo::rerun-if-changed=src/hello.c");
}
```

Este script de build começa compilando nosso arquivo C em um arquivo objeto (invocando
`gcc`) e então convertendo esse arquivo objeto em uma biblioteca estática (invocando
`ar`). A etapa final é informar ao próprio Cargo que nossa
saída estava em `out_dir` e que o compilador deve vincular o *crate* a `libhello.a`
estaticamente por meio da *flag* `-l static=hello`.

Observe que há várias desvantagens nessa abordagem fixa (*hard-coded*):

* O comando `gcc` em si não é portável entre plataformas. Por exemplo, é
  improvável que plataformas Windows tenham `gcc`, e nem todas as plataformas Unix
  podem ter `gcc`. O comando `ar` também está em uma situação semelhante.
* Esses comandos não levam a compilação cruzada (*cross-compilation*) em consideração. Se estivermos
  fazendo compilação cruzada para uma plataforma como Android, é improvável que `gcc` produza
  um executável ARM.

Não se preocupe, porém — é aqui que uma entrada em `build-dependencies` ajuda!
O ecossistema do Cargo tem vários *packages* para tornar esse tipo de tarefa muito
mais fácil, portável e padronizada. Vamos experimentar o [*crate*
`cc`](https://crates.io/crates/cc) do [crates.io]. Primeiro, adicione-o às
`build-dependencies` em `Cargo.toml`:

```toml
[build-dependencies]
cc = "1.0"
```

E reescreva o script de build para usar esse *crate*:

```rust,ignore
// build.rs

fn main() {
    cc::Build::new()
        .file("src/hello.c")
        .compile("hello");
    println!("cargo::rerun-if-changed=src/hello.c");
}
```

O [*crate* `cc`][`cc` crate] abstrai uma variedade de requisitos de scripts de build para código C:

* Ele invoca o compilador apropriado (MSVC para Windows, `gcc` para MinGW, `cc`
  para plataformas Unix, etc.).
* Ele leva a variável `TARGET` em consideração, passando as *flags* apropriadas para
  o compilador que está sendo usado.
* Outras variáveis de ambiente, como `OPT_LEVEL`, `DEBUG`, etc., são todas
  tratadas automaticamente.
* A saída em stdout e os locais de `OUT_DIR` também são tratados pela biblioteca
  `cc`.

Aqui já podemos começar a ver alguns dos principais benefícios de delegar o máximo
possível de funcionalidades para dependências de build comuns, em vez de
duplicar lógica em todos os scripts de build!

Voltando ao estudo de caso, porém, vamos dar uma rápida olhada no conteúdo do
diretório `src`:

```c
// src/hello.c

#include <stdio.h>

void hello() {
    printf("Hello, World!\n");
}
```

```rust,ignore
// src/main.rs

// Observe a ausência do atributo `#[link]`. Estamos delegando a responsabilidade
// de selecionar o que vincular ao script de build, em vez de codificá-la
// diretamente no arquivo-fonte.
unsafe extern { fn hello(); }

fn main() {
    unsafe { hello(); }
}
```

E aí está! Isso conclui nosso exemplo de compilação de código C a partir de um
*package* do Cargo usando o próprio script de build. Isso também mostra por que usar uma
dependência de build pode ser crucial em muitas situações e até muito mais conciso!

Também vimos um breve exemplo de como um script de build pode usar um *crate* como
dependência puramente para o processo de build, e não para o *crate* em si em tempo de execução.

[`cc` crate]: https://crates.io/crates/cc

<a id="linking-to-system-libraries"></a>
## Vinculando a bibliotecas do sistema

Este exemplo demonstra como vincular uma biblioteca do sistema e como o script de
build é usado para dar suporte a esse caso de uso.

Com bastante frequência, um *crate* Rust deseja se vincular a uma biblioteca nativa fornecida no
sistema para criar *bindings* de sua funcionalidade ou apenas usá-la como parte de um
detalhe de implementação. Esse é um problema bastante sutil quando se trata de
realizá-lo de maneira independente de plataforma. O melhor, se possível, é
delegar o máximo possível disso para tornar o uso o mais fácil possível para os
consumidores.

Para este exemplo, criaremos um *binding* para a biblioteca zlib do sistema.
Essa é uma biblioteca comumente encontrada na maioria dos sistemas semelhantes ao Unix que
fornece compressão de dados. Isso já está empacotado no [*crate*
`libz-sys`][`libz-sys` crate], mas, para este exemplo, faremos uma versão extremamente simplificada. Confira
[o código-fonte][libz-source] para ver o exemplo completo.

Para facilitar a localização da biblioteca, usaremos o
[*crate* `pkg-config`][`pkg-config` crate]. Esse *crate* usa o utilitário `pkg-config` do sistema para
descobrir informações sobre uma biblioteca. Ele informará automaticamente ao Cargo o que é
necessário para vincular a biblioteca. Isso provavelmente funcionará apenas em sistemas semelhantes ao Unix
com `pkg-config` instalado. Vamos começar configurando o manifesto:

```toml
# Cargo.toml

[package]
name = "libz-sys"
version = "0.1.0"
edition = "2024"
links = "z"

[build-dependencies]
pkg-config = "0.3.16"
```

Observe que incluímos a chave `links` na tabela `package`. Isso informa ao
Cargo que estamos vinculando à biblioteca `libz`. Consulte ["Usando outro *crate*
`sys`"](#using-another-sys-crate) para ver um exemplo que aproveitará isso.

O script de build é bastante simples:

```rust,ignore
// build.rs

fn main() {
    pkg_config::Config::new().probe("zlib").unwrap();
    println!("cargo::rerun-if-changed=build.rs");
}
```

Vamos completar o exemplo com um *binding* FFI básico:

```rust,ignore
// src/lib.rs

use std::os::raw::{c_uint, c_ulong};

unsafe extern "C" {
    pub fn crc32(crc: c_ulong, buf: *const u8, len: c_uint) -> c_ulong;
}

#[test]
fn test_crc32() {
    let s = "hello";
    unsafe {
        assert_eq!(crc32(0, s.as_ptr(), s.len() as c_uint), 0x3610a686);
    }
}
```

Execute `cargo build -vv` para ver a saída do script de build. Em um sistema
com a `libz` já instalada, ela pode se parecer com isto:

```text
[libz-sys 0.1.0] cargo::rustc-link-search=native=/usr/lib
[libz-sys 0.1.0] cargo::rustc-link-lib=z
[libz-sys 0.1.0] cargo::rerun-if-changed=build.rs
```

Ótimo! O `pkg-config` fez todo o trabalho de encontrar a biblioteca e informar ao Cargo
onde ela está.

Não é incomum que *packages* incluam o código-fonte da biblioteca e a
compilem estaticamente caso ela não seja encontrada no sistema, ou caso uma *feature* ou
variável de ambiente esteja definida. Por exemplo, o [*crate* `libz-sys`][`libz-sys` crate] real verifica a
variável de ambiente `LIBZ_SYS_STATIC` ou a *feature* `static` para compilá-la
a partir do código-fonte em vez de usar a biblioteca do sistema. Confira [o
código-fonte][libz-source] para ver um exemplo mais completo.

[`libz-sys` crate]: https://crates.io/crates/libz-sys
[`pkg-config` crate]: https://crates.io/crates/pkg-config
[libz-source]: https://github.com/rust-lang/libz-sys

<a id="using-another-sys-crate"></a>
## Usando outro *crate* `sys`

Ao usar a chave `links`, *crates* podem definir metadados que podem ser lidos por outros
*crates* que dependem deles. Isso fornece um mecanismo para comunicar informações
entre *crates*. Neste exemplo, criaremos uma biblioteca C que faz uso
da zlib a partir do [*crate* `libz-sys`][`libz-sys` crate] real.

Se você tiver uma biblioteca C que depende da zlib, pode aproveitar o [*crate*
`libz-sys`][`libz-sys` crate] para encontrá-la ou compilá-la automaticamente. Isso é ótimo para suporte
multiplataforma, como no Windows, onde a zlib geralmente não vem instalada. O `libz-sys` [define
os metadados
`include`](https://github.com/rust-lang/libz-sys/blob/3c594e677c79584500da673f918c4d2101ac97a1/build.rs#L156)
para informar a outros *packages* onde encontrar os arquivos de cabeçalho da zlib. Nosso script de
build pode ler esses metadados com a variável de ambiente `DEP_Z_INCLUDE`.
Aqui está um exemplo:

```toml
# Cargo.toml

[package]
name = "z_user"
version = "0.1.0"
edition = "2024"

[dependencies]
libz-sys = "1.0.25"

[build-dependencies]
cc = "1.0.46"
```

Aqui incluímos `libz-sys`, o que garantirá que haja apenas uma única
`libz` usada na biblioteca final e nos dará acesso a ela a partir do nosso script de
build:

```rust,ignore
// build.rs

fn main() {
    let mut cfg = cc::Build::new();
    cfg.file("src/z_user.c");
    if let Some(include) = std::env::var_os("DEP_Z_INCLUDE") {
        cfg.include(include);
    }
    cfg.compile("z_user");
    println!("cargo::rerun-if-changed=src/z_user.c");
}
```

Com o `libz-sys` fazendo todo o trabalho pesado, o código-fonte C agora pode incluir
o cabeçalho da zlib e deve encontrá-lo, mesmo em sistemas onde ela ainda não esteja
instalada.

```c
// src/z_user.c

#include "zlib.h"

// … restante do código que faz uso da zlib.
```

<a id="reading-target-configuration"></a>
## Lendo a configuração do *target*

Quando um script de build precisa tomar decisões com base na plataforma de destino (*target*), ele deve ler as variáveis de ambiente `CARGO_CFG_*`
em vez de usar `cfg!` ou atributos `#[cfg]`. Isso ocorre porque
o script de build é compilado e executado na máquina *hospedeira* (*host*), enquanto
as variáveis `CARGO_CFG_*` refletem a plataforma *alvo* (*target*), uma distinção importante
ao fazer compilação cruzada.
```rust,ignore
// build.rs

fn main() {
    // lê a configuração de TARGET
    let target_os = std::env::var("CARGO_CFG_TARGET_OS").unwrap();

    if target_os == "windows" {
        println!("cargo::rustc-link-lib=userenv");
    } else if target_os == "linux" {
        println!("cargo::rustc-link-lib=pthread");
    }
}
```

Observe que alguns valores de configuração podem conter vários valores separados por
vírgulas (por exemplo, `CARGO_CFG_TARGET_FAMILY` pode ser `unix,wasm`). Ao
verificar esses valores, certifique-se de lidar com isso adequadamente.

Para uma API tipada mais conveniente, considere usar o [*crate* `build-rs`][`build-rs`]
que cuida desses detalhes para você.

[`build-rs`]: https://crates.io/crates/build-rs

<a id="conditional-compilation"></a>
## Compilação condicional

Um script de build pode emitir [instruções `rustc-cfg`][`rustc-cfg` instructions] que habilitam condições
que podem ser verificadas em tempo de compilação. Neste exemplo, veremos como
o [*crate* `openssl`][`openssl` crate] usa isso para dar suporte a várias versões da biblioteca
OpenSSL.

O [*crate* `openssl-sys`][`openssl-sys` crate] implementa a compilação e a vinculação da biblioteca OpenSSL.
Ele dá suporte a várias implementações diferentes (como LibreSSL) e a várias
versões. Ele faz uso da chave `links` para poder passar informações para
outros scripts de build. Uma das coisas que ele passa é a chave `version_number`,
que é a versão do OpenSSL detectada. O código no script de
build se parece com [algo
assim](https://github.com/sfackler/rust-openssl/blob/dc72a8e2c429e46c275e528b61a733a66e7877fc/openssl-sys/build/main.rs#L216):

```rust,ignore
println!("cargo::metadata=version_number={openssl_version:x}");
```

Essa instrução faz com que a variável de ambiente `DEP_OPENSSL_VERSION_NUMBER`
seja definida em quaisquer *crates* que dependam diretamente de `openssl-sys`.

O *crate* `openssl`, que fornece a interface de mais alto nível, especifica
`openssl-sys` como uma dependência. O script de build de `openssl` pode ler as
informações de versão geradas pelo script de build de `openssl-sys` com a
variável de ambiente `DEP_OPENSSL_VERSION_NUMBER`. Ele usa isso para gerar
alguns [valores
`cfg`](https://github.com/sfackler/rust-openssl/blob/dc72a8e2c429e46c275e528b61a733a66e7877fc/openssl/build.rs#L18-L36):

```rust,ignore
// (parte do build.rs)

println!("cargo::rustc-check-cfg=cfg(ossl101,ossl102)");
println!("cargo::rustc-check-cfg=cfg(ossl110,ossl110g,ossl111)");

if let Ok(version) = env::var("DEP_OPENSSL_VERSION_NUMBER") {
    let version = u64::from_str_radix(&version, 16).unwrap();

    if version >= 0x1_00_01_00_0 {
        println!("cargo::rustc-cfg=ossl101");
    }
    if version >= 0x1_00_02_00_0 {
        println!("cargo::rustc-cfg=ossl102");
    }
    if version >= 0x1_01_00_00_0 {
        println!("cargo::rustc-cfg=ossl110");
    }
    if version >= 0x1_01_00_07_0 {
        println!("cargo::rustc-cfg=ossl110g");
    }
    if version >= 0x1_01_01_00_0 {
        println!("cargo::rustc-cfg=ossl111");
    }
}
```

Esses valores `cfg` podem então ser usados com o [atributo `cfg`][`cfg` attribute] ou a [*macro*
`cfg`][`cfg` macro] para incluir código condicionalmente. Por exemplo, o suporte a SHA3 foi adicionado no
OpenSSL 1.1.1, portanto ele é [excluído
condicionalmente](https://github.com/sfackler/rust-openssl/blob/dc72a8e2c429e46c275e528b61a733a66e7877fc/openssl/src/hash.rs#L67-L85)
para versões mais antigas:

```rust,ignore
// (parte do crate openssl)

#[cfg(ossl111)]
pub fn sha3_224() -> MessageDigest {
    unsafe { MessageDigest(ffi::EVP_sha3_224()) }
}
```

É claro que você deve ter cuidado ao usar isso, pois torna o binário
resultante ainda mais dependente do ambiente de build. Neste exemplo, se o
binário for distribuído para outro sistema, ele pode não ter exatamente as mesmas bibliotecas
compartilhadas, o que pode causar problemas.

[`cfg` attribute]: https://doc.rust-lang.org/reference/conditional-compilation.html#the-cfg-attribute
[`cfg` macro]: https://doc.rust-lang.org/std/macro.cfg.html
[`rustc-cfg` instructions]: build-scripts.md#rustc-cfg
[`openssl` crate]: https://crates.io/crates/openssl
[`openssl-sys` crate]: https://crates.io/crates/openssl-sys

[crates.io]: https://crates.io/
