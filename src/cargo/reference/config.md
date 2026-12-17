<a id="configuration"></a>
# Configuração

Este documento explica como funciona o sistema de configuração do Cargo, bem como
as chaves ou configurações disponíveis. Para a configuração de um *package* por meio de seu
manifesto (`Cargo.toml`), consulte o [formato de manifesto](manifest.md).

<a id="hierarchical-structure"></a>
## Estrutura hierárquica

O Cargo permite configuração local para um *package* específico, bem como configuração
global. Ele procura arquivos de configuração no diretório atual e em
todos os diretórios pais. Se, por exemplo, o Cargo fosse invocado em
`/projects/foo/bar/baz`, os seguintes arquivos de configuração seriam
verificados e unificados nesta ordem:

* `/projects/foo/bar/baz/.cargo/config.toml`
* `/projects/foo/bar/.cargo/config.toml`
* `/projects/foo/.cargo/config.toml`
* `/projects/.cargo/config.toml`
* `/.cargo/config.toml`
* `$CARGO_HOME/config.toml` que por padrão é:
    * Windows: `%USERPROFILE%\.cargo\config.toml`
    * Unix: `$HOME/.cargo/config.toml`

Com essa estrutura, você pode especificar a configuração por *package* e até
mesmo enviá-la para o controle de versão. Você também pode especificar padrões pessoais
com um arquivo de configuração no seu diretório pessoal (*home*).

Se uma chave for especificada em vários arquivos de configuração, os valores serão mesclados.
Números, strings e booleanos usarão o valor no diretório de
configuração mais profundo, tendo precedência sobre os diretórios ancestrais, onde o
diretório pessoal (*home*) tem a menor prioridade. Arrays serão unidos,
com itens de maior precedência colocados depois no array mesclado.

Atualmente, ao ser invocado a partir de um *workspace*, o Cargo não lê arquivos
de configuração de *crates* dentro do *workspace*. Ou seja, se um *workspace* tiver dois *crates*
nele, chamados `/projects/foo/bar/baz/mylib` e `/projects/foo/bar/baz/mybin`, e
houver configurações do Cargo em `/projects/foo/bar/baz/mylib/.cargo/config.toml`
e `/projects/foo/bar/baz/mybin/.cargo/config.toml`, o Cargo não lê
esses arquivos de configuração se for invocado a partir da raiz do *workspace*
(`/projects/foo/bar/baz/`).

> **Nota:** O Cargo também lê arquivos de configuração sem a extensão `.toml`, como
> `.cargo/config`. O suporte para a extensão `.toml` foi adicionado na versão 1.39
> e é a forma preferida. Se ambos os arquivos existirem, o Cargo usará o arquivo
> sem a extensão.

<a id="configuration-format"></a>
## Formato da configuração

Os arquivos de configuração são escritos no [formato TOML][toml] (como o
manifesto `Cargo.toml`), com pares chave-valor simples dentro de seções (tabelas). A
seguir está uma visão geral rápida de todas as configurações, com descrições detalhadas
encontradas abaixo.

```toml
paths = ["/path/to/override"] # sobrescritas de dependência de caminho

[alias]     # aliases de comandos
b = "build"
c = "check"
t = "test"
r = "run"
rr = "run --release"
recursive_example = "rr --example recursions"
space_example = ["run", "--release", "--", "\"command list\""]

[build]
warnings = "warn"             # ajusta o nível efetivo de lint para avisos
jobs = 1                      # número de trabalhos em paralelo, padrão é o nº de CPUs
rustc = "rustc"               # a ferramenta compilador rust
rustc-wrapper = "…"           # executa este wrapper em vez de `rustc`
rustc-workspace-wrapper = "…" # executa este wrapper em vez de `rustc` para membros do workspace
rustdoc = "rustdoc"           # a ferramenta geradora de documentação
target = "tuple"              # compila para a tupla de target (ignorado por `cargo install`)
profile = "dev"               # compila usando o perfil especificado (ignorado por `cargo install`)
target-dir = "target"         # caminho de onde colocar os artefatos gerados
build-dir = "target"          # caminho de onde colocar artefatos intermediários de build
rustflags = ["…", "…"]        # flags personalizadas para passar a todas as invocações do compilador
rustdocflags = ["…", "…"]     # flags personalizadas para passar ao rustdoc
incremental = true            # se deve ou não habilitar a compilação incremental
dep-info-basedir = "…"        # caminho do diretório base para alvos em depfiles

[credential-alias]
# Fornece uma maneira de definir aliases para provedores de credenciais.
my-alias = ["/usr/bin/cargo-credential-example", "--argument", "value", "--flag"]

[doc]
browser = "chromium"          # navegador a ser usado com `cargo doc --open`,
                              # sobrescreve a variável de ambiente `BROWSER`

[env]
# Define ENV_VAR_NAME=value para qualquer processo executado pelo Cargo
ENV_VAR_NAME = "value"
# Define mesmo se já estiver presente no ambiente
ENV_VAR_NAME_2 = { value = "value", force = true }
# `value` é relativo ao diretório pai de `.cargo/config.toml`, a variável de ambiente será o caminho absoluto completo
ENV_VAR_NAME_3 = { value = "relative/path", relative = true }

[future-incompat-report]
frequency = 'always' # quando exibir uma notificação sobre um relatório de incompatibilidade futura

[cache]
auto-clean-frequency = "1 day"   # Com que frequência realizar a limpeza automática do cache

[cargo-new]
vcs = "none"              # VCS a ser usado ('git', 'hg', 'pijul', 'fossil', 'none')

[http]
debug = false               # depuração HTTP
proxy = "host:port"         # proxy HTTP no formato libcurl
ssl-version = "tlsv1.3"     # versão TLS a ser usada
ssl-version.max = "tlsv1.3" # versão TLS máxima
ssl-version.min = "tlsv1.1" # versão TLS mínima
timeout = 30                # tempo limite para cada requisição HTTP, em segundos
low-speed-limit = 10        # limite de tempo limite de rede (bytes/seg)
cainfo = "cert.pem"         # caminho para o pacote de Autoridade Certificadora (CA)
proxy-cainfo = "cert.pem"   # caminho para o pacote de Autoridade Certificadora (CA) do proxy
check-revoke = true         # verifica revogação de certificado SSL
multiplexing = true         # multiplexação HTTP/2
user-agent = "…"            # o cabeçalho user-agent

[install]
root = "/some/path"         # diretório de destino do `cargo install`
profile = "release"         # compila usando o perfil especificado

[net]
retry = 3                   # novas tentativas de rede
git-fetch-with-cli = true   # usa o executável `git` para operações git
offline = true              # não acessa a rede

[net.ssh]
known-hosts = ["..."]       # chaves de host SSH conhecidas

[patch.<registry>]
# Mesmas chaves que para [patch] no Cargo.toml

[profile.<name>]         # Modifica configurações de perfil via configuração.
inherits = "dev"         # Herda configurações de [profile.dev].
opt-level = 0            # Nível de otimização.
debug = true             # Inclui informações de depuração.
split-debuginfo = '...'  # Comportamento de divisão das informações de depuração.
strip = "none"           # Remove símbolos ou debuginfo.
debug-assertions = true  # Habilita asserções de depuração.
overflow-checks = true   # Habilita verificações de estouro de inteiro em tempo de execução.
lto = false              # Define otimização em tempo de linkagem.
panic = 'unwind'         # A estratégia de panic.
incremental = true       # Compilação incremental.
codegen-units = 16       # Número de unidades de geração de código.
rpath = false            # Define a opção de linkagem rpath.
trim-paths = "none"      # Sanitiza caminhos nas saídas de build.
[profile.<name>.build-override]  # Sobrescreve configurações de script de build.
# Mesmas chaves de um perfil normal.
[profile.<name>.package.<name>]  # Sobrescreve perfil para um package.
# Mesmas chaves de um perfil normal (exceto `panic`, `lto` e `rpath`).

[resolver]
lockfile-path = "…"  # Sobrescreve o caminho usado para o lockfile
incompatible-rust-versions = "allow"  # Especifica como o resolvedor reage a estas
incompatible-publish-age = "deny"  # Especifica como o resolvedor trata versões publicadas recentemente

[registries.<name>]  # registries além do crates.io
index = "…"          # URL do índice do registry
token = "…"          # token de autenticação para o registry
credential-provider = "cargo:token" # O provedor de credenciais para este registry.
min-publish-age = "7 days" # Sobrescreve `registry.global-min-publish-age` para este registry

[registries.crates-io]
protocol = "sparse"  # O protocolo a ser usado para acessar o crates.io.

[registry]
default = "…"        # nome do registry padrão
token = "…"          # token de autenticação para o crates.io
credential-provider = "cargo:token"           # O provedor de credenciais para o crates.io.
global-credential-providers = ["cargo:token"] # Os provedores de credenciais a serem usados por padrão.
global-min-publish-age = "7 days" # O intervalo de tempo permitido por padrão para uso de packages do registry.

[source.<name>]      # definição e substituição de fonte
replace-with = "…"   # substitui esta fonte pela fonte nomeada informada
directory = "…"      # caminho para uma fonte de diretório
registry = "…"       # URL para uma fonte de registry
local-registry = "…" # caminho para uma fonte de registry local
git = "…"            # URL de uma fonte de repositório git
branch = "…"         # nome da branch para o repositório git
tag = "…"            # nome da tag para o repositório git
rev = "…"            # revisão para o repositório git

[target.<tuple>]
linker = "…"              # linker a ser usado
runner = "…"              # wrapper para executar executáveis
rustflags = ["…", "…"]    # flags personalizadas para `rustc`
rustdocflags = ["…", "…"] # flags personalizadas para `rustdoc`

[target.<cfg>]
linker = "…"            # linker a ser usado
runner = "…"            # wrapper para executar executáveis
rustflags = ["…", "…"]  # flags personalizadas para `rustc`

[target.<tuple>.<links>] # sobrescrita de script de build `links`
rustc-link-lib = ["foo"]
rustc-link-search = ["/path/to/foo"]
rustc-flags = "-L /some/path"
rustc-cfg = ['key="value"']
rustc-env = {key = "value"}
rustc-cdylib-link-arg = ["…"]
metadata_key1 = "value"
metadata_key2 = "value"

[term]
quiet = false                    # se a saída do cargo é silenciosa
verbose = false                  # se o cargo fornece saída detalhada
color = 'auto'                   # se o cargo colore a saída
hyperlinks = true                # se o cargo insere links na saída
unicode = true                   # se o cargo pode renderizar saída usando caracteres unicode não-ASCII
progress.when = 'auto'           # se o cargo mostra barra de progresso
progress.width = 80              # largura da barra de progresso
progress.term-integration = true # se o cargo reporta progresso ao emulador de terminal
```

<a id="environment-variables"></a>
## Variáveis de ambiente

O Cargo também pode ser configurado por meio de variáveis de ambiente além dos
arquivos de configuração TOML. Para cada chave de configuração na forma `foo.bar`, a
variável de ambiente `CARGO_FOO_BAR` também pode ser usada para definir o valor.
As chaves são convertidas para maiúsculas, e pontos e traços são convertidos em underscores.
Por exemplo, a chave `target.x86_64-unknown-linux-gnu.runner` também pode ser
definida pela variável de ambiente `CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_RUNNER`.

As variáveis de ambiente terão precedência sobre os arquivos de configuração TOML.
Atualmente, apenas valores inteiros, booleanos, string e alguns valores de array são suportados para
serem definidos por variáveis de ambiente. As [descrições abaixo](#configuration-keys)
indicam quais chaves oferecem suporte a variáveis de ambiente e, caso contrário, elas não são
suportadas devido a [questões técnicas](https://github.com/rust-lang/cargo/issues/5416).

Além do sistema acima, o Cargo reconhece algumas outras
[variáveis de ambiente][env] específicas.

<a id="command-line-overrides"></a>
## Sobrescritas na linha de comando

O Cargo também aceita sobrescritas de configuração arbitrárias por meio da opção de linha de comando
`--config`. O argumento deve estar na sintaxe TOML de
`KEY=VALUE` ou ser fornecido como um caminho para um arquivo de configuração extra:

```console
# Com `KEY=VALUE` na sintaxe TOML
cargo --config net.git-fetch-with-cli=true fetch

# Com um caminho para um arquivo de configuração
cargo --config ./path/to/my/extra-config.toml fetch
```

A opção `--config` pode ser especificada várias vezes; nesse caso, os
valores são mesclados da esquerda para a direita, usando a mesma lógica de mesclagem
que é usada quando vários arquivos de configuração se aplicam. Valores de configuração
especificados dessa forma têm precedência sobre variáveis de ambiente,
que têm precedência sobre arquivos de configuração.

Quando a opção `--config` é fornecida como um arquivo de configuração extra,
o arquivo de configuração carregado dessa forma segue as mesmas regras de precedência
que outras opções especificadas diretamente com `--config`.

Alguns exemplos de como isso fica usando a sintaxe do Bourne shell:

```console
# A maioria dos shells exigirá escape.
cargo --config http.proxy=\"http://example.com\" …

# Espaços podem ser usados.
cargo --config "net.git-fetch-with-cli = true" …

# Exemplo de array TOML. Aspas simples facilitam a leitura e escrita.
cargo --config 'build.rustdocflags = ["--html-in-header", "header.html"]' …

# Exemplo de uma chave TOML complexa.
cargo --config "target.'cfg(all(target_arch = \"arm\", target_os = \"none\"))'.runner = 'my-runner'" …

# Exemplo de sobrescrita de uma configuração de perfil.
cargo --config profile.dev.package.image.opt-level=3 …
```

<a id="including-extra-configuration-files"></a>
## Incluindo arquivos de configuração extras

A configuração pode incluir outros arquivos de configuração usando a chave de nível superior `include`.
Isso permite compartilhar configurações entre vários projetos
ou dividir configurações complexas em vários arquivos.

### `include`

* Tipo: array de strings ou tabelas
* Padrão: nenhum
* Ambiente: não suportado

Carrega arquivos de configuração adicionais.
Os caminhos são relativos ao arquivo de configuração que os inclui.
Apenas caminhos terminados em `.toml` são aceitos.

Suporta os seguintes formatos:

```toml
# array de caminhos
include = [
    "frodo.toml",
    "samwise.toml",
]

# tabelas inline para maior controle
include = [
    { path = "required.toml" },
    { path = "optional.toml", optional = true },
]
```

> **Nota:** Para melhor legibilidade e para evitar confusão, recomenda-se:
> - Colocar `include` no topo do arquivo de configuração
> - Colocar um `include` por linha para diffs mais claros no controle de versão
> - Usar a sintaxe de tabela inline quando inclusões opcionais forem necessárias

Ao usar a sintaxe de tabela, os seguintes campos são suportados:

* `path` (string, obrigatório): Caminho para o arquivo de configuração a ser incluído.
* `optional` (booleano, padrão: false): Se `true`, arquivos ausentes são silenciosamente
  ignorados em vez de causar um erro.

O comportamento de mesclagem de `include` é diferente de outros valores de configuração:

1. Os valores de configuração são carregados primeiro a partir dos caminhos de `include`.
    * Arquivos incluídos são carregados da esquerda para a direita,
      com valores de arquivos posteriores tendo precedência sobre os anteriores.
    * Essa etapa se repete recursivamente se os arquivos de configuração incluídos também contiverem chaves `include`.
2. Em seguida, os valores próprios do arquivo de configuração são mesclados sobre a configuração incluída,
   assumindo a maior precedência.

<a id="config-relative-paths"></a>
## Caminhos relativos à configuração

Os caminhos nos arquivos de configuração podem ser absolutos, relativos ou um nome simples sem separadores de caminho.
Caminhos para executáveis sem um separador de caminho usarão a variável de ambiente `PATH` para procurar o executável.
Caminhos para não-executáveis serão relativos ao local onde o valor de configuração é definido.

Em particular, as regras são:

* Para variáveis de ambiente, os caminhos são relativos ao diretório de trabalho atual.
* Para valores de configuração carregados diretamente da opção [`--config KEY=VALUE`](#command-line-overrides),
  os caminhos são relativos ao diretório de trabalho atual.
* Para arquivos de configuração, os caminhos são relativos ao diretório pai do diretório onde os arquivos de configuração foram definidos,
  não importando se esses arquivos vêm da [verificação hierárquica](#hierarchical-structure)
  ou da opção [`--config <path>`](#command-line-overrides).

> **Importante:** Para manter a consistência com o comportamento existente de busca de `.cargo/config.toml`,
> é proposital que um caminho em um arquivo de configuração passado via `--config <path>`
> também seja relativo a dois níveis acima do próprio arquivo de configuração.
>
> Para evitar resultados inesperados, a regra geral é colocar seus arquivos de configuração extras
> no mesmo nível do `.cargo/config.toml` descoberto no seu projeto.
> Por exemplo, dado um projeto `/my/project`,
> recomenda-se colocar os arquivos de configuração em `/my/project/.cargo`
> ou em um novo diretório no mesmo nível, como `/my/project/.config`.

```toml
# Exemplos de caminhos relativos.

[target.x86_64-unknown-linux-gnu]
runner = "foo"  # Procura por `foo` no `PATH`.

[source.vendored-sources]
# O diretório é relativo ao pai de onde `.cargo/config.toml` está localizado.
# Por exemplo, `/my/project/.cargo/config.toml` resultaria em `/my/project/vendor`.
directory = "vendor"
```

<a id="executable-paths-with-arguments"></a>
## Caminhos de executáveis com argumentos

Alguns comandos do Cargo invocam programas externos, que podem ser configurados como um caminho
e uma quantidade de argumentos.

O valor pode ser um array de strings como `['/path/to/program', 'somearg']` ou
uma string separada por espaços como `'/path/to/program somearg'`. Se o caminho para o
executável contiver um espaço, a forma de lista deve ser usada.

Se o Cargo estiver passando outros argumentos para o programa, como um caminho para abrir ou
executar, eles serão passados após o último argumento especificado no valor de uma
opção desse formato. Se o programa especificado não tiver separadores de caminho,
o Cargo procurará seu executável no `PATH`.

<a id="credentials"></a>
## Credenciais

Valores de configuração com informações sensíveis são armazenados no arquivo
`$CARGO_HOME/credentials.toml`. Esse arquivo é criado e atualizado automaticamente
por [`cargo login`] e [`cargo logout`] ao usar o provedor de credenciais [`cargo:token`].

Tokens são usados por alguns comandos do Cargo, como [`cargo publish`], para
autenticação com *registries* remotos. Deve-se tomar cuidado para proteger os
tokens e mantê-los em segredo.

Ele segue o mesmo formato dos arquivos de configuração do Cargo.

```toml
[registry]
token = "…"   # Token de acesso para o crates.io

[registries.<name>]
token = "…"   # Token de acesso para o registry nomeado
```

Assim como a maioria dos outros valores de configuração, tokens podem ser especificados com variáveis
de ambiente. O token para o [crates.io] pode ser especificado com a
variável de ambiente `CARGO_REGISTRY_TOKEN`. Tokens para outros *registries* podem
ser especificados com variáveis de ambiente na forma
`CARGO_REGISTRIES_<name>_TOKEN`, onde `<name>` é o nome do *registry* em
letras todas maiúsculas.

> **Nota:** O Cargo também lê e escreve arquivos de credenciais sem a extensão `.toml`,
> como `.cargo/credentials`. O suporte para a extensão `.toml`
> foi adicionado na versão 1.39. Na versão 1.68, o Cargo passa a escrever no arquivo com a
> extensão por padrão. No entanto, por motivo de compatibilidade retroativa, quando ambos os
> arquivos existem, o Cargo lerá e escreverá o arquivo sem a extensão.

<a id="configuration-keys"></a>
## Chaves de configuração

Esta seção documenta todas as chaves de configuração. A descrição de chaves com
partes variáveis é anotada com colchetes angulares como `target.<tuple>`, onde
a parte `<tuple>` pode ser qualquer [tupla de target][target tuple], como
`target.x86_64-pc-windows-msvc`.

### `paths`
* Tipo: array de strings (caminhos)
* Padrão: nenhum
* Ambiente: não suportado

Um array de caminhos para *packages* locais que devem ser usados como sobrescritas para
dependências. Para mais informações, consulte o [guia de Sobrescrita de
Dependências](overriding-dependencies.md#paths-overrides).

### `[alias]`
* Tipo: string ou array de strings
* Padrão: veja abaixo
* Ambiente: `CARGO_ALIAS_<name>`

A tabela `[alias]` define *aliases* de comandos da CLI. Por exemplo, executar `cargo
b` é um *alias* para executar `cargo build`. Cada chave na tabela é o
subcomando, e o valor é o comando real a ser executado. O valor pode ser um
array de strings, onde o primeiro elemento é o comando e os seguintes são
argumentos. Também pode ser uma string, que será dividida nos espaços em
subcomando e argumentos. Os seguintes *aliases* são embutidos no Cargo:

```toml
[alias]
b = "build"
c = "check"
d = "doc"
t = "test"
r = "run"
rm = "remove"
```

Não é permitido que *aliases* redefinam comandos embutidos existentes.

*Aliases* são recursivos:

```toml
[alias]
rr = "run --release"
recursive_example = "rr --example recursions"
```

### `[build]`

A tabela `[build]` controla operações em tempo de build e configurações do compilador.

#### `build.warnings`
* Tipo: string
* Padrão: `"warn"`
* Ambiente: `CARGO_BUILD_WARNINGS`

Ajusta o nível efetivo de avisos de lint para *packages* locais.
Os níveis permitidos são:
* `"warn"`: continua emitindo os lints como avisos (padrão).
* `"allow"`: oculta os lints.
* `"deny"`: emite um erro para um *crate* que tenha avisos de lint.
  Use `--keep-going` para ver os avisos de lint de todos os *crates* dependentes.

Apenas avisos que são lints (ou seja, cujo nível é ajustável) são afetados,
por exemplo, mantendo como estão os avisos que não são lints ou avisos de dependências visíveis por meio de `--verbose --verbose`.

> **MSRV:** Respeitado a partir da versão 1.97.

#### `build.jobs`
* Tipo: inteiro ou string
* Padrão: número de CPUs lógicas
* Ambiente: `CARGO_BUILD_JOBS`

Define o número máximo de processos do compilador a serem executados em paralelo. Se negativo,
define o número máximo de processos do compilador como o número de CPUs lógicas
mais o valor fornecido. Não deve ser 0. Se uma string `default` for fornecida, redefine
o valor de volta aos padrões.

Pode ser sobrescrito com a opção de CLI `--jobs`.

#### `build.rustc`
* Tipo: string (caminho do programa)
* Padrão: `"rustc"`
* Ambiente: `CARGO_BUILD_RUSTC` ou `RUSTC`

Define o executável a ser usado para `rustc`.

#### `build.rustc-wrapper`
* Tipo: string (caminho do programa)
* Padrão: nenhum
* Ambiente: `CARGO_BUILD_RUSTC_WRAPPER` ou `RUSTC_WRAPPER`

Define um wrapper para executar em vez do `rustc`. O primeiro argumento passado para o
wrapper é o caminho para o executável real a ser usado
(ou seja, `build.rustc`, se estiver definido, ou `"rustc"` caso contrário).

#### `build.rustc-workspace-wrapper`
* Tipo: string (caminho do programa)
* Padrão: nenhum
* Ambiente: `CARGO_BUILD_RUSTC_WORKSPACE_WRAPPER` ou `RUSTC_WORKSPACE_WRAPPER`

Define um wrapper para executar em vez do `rustc`, apenas para membros do *workspace*. Ao compilar um
projeto de único *package* sem *workspaces*, esse *package* é considerado o *workspace*. O primeiro
argumento passado para o wrapper é o caminho para o executável real a ser usado (ou seja, `build.rustc`, se
estiver definido, ou `"rustc"` caso contrário). Isso afeta o hash do nome do arquivo para que os artefatos produzidos pelo
wrapper sejam armazenados em cache separadamente.

Se tanto `rustc-wrapper` quanto `rustc-workspace-wrapper` estiverem definidos, eles serão aninhados:
a invocação final é `$RUSTC_WRAPPER $RUSTC_WORKSPACE_WRAPPER $RUSTC`.

#### `build.rustdoc`
* Tipo: string (caminho do programa)
* Padrão: `"rustdoc"`
* Ambiente: `CARGO_BUILD_RUSTDOC` ou `RUSTDOC`

Define o executável a ser usado para `rustdoc`.

#### `build.target`
* Tipo: string ou array de strings
* Padrão: plataforma host
* Ambiente: `CARGO_BUILD_TARGET`

As [tuplas de plataforma de destino][target tuple] padrão para as quais compilar.

Valores possíveis:
- Qualquer *target* suportado em `rustc --print target-list`.
- `"host-tuple"`, que será substituído internamente pelo *target* do *host*. Isso pode ser particularmente útil se você estiver fazendo compilação cruzada (*cross-compilation*) de alguns *crates* e não quiser especificar a máquina do seu *host* como um *target* (por exemplo, uma `xtask` em um projeto compartilhado no qual muitos *hosts* podem trabalhar).
- Um caminho para uma especificação de *target* personalizada. Veja [Caminho de Busca de Target Personalizado](https://doc.rust-lang.org/rustc/targets/custom.html#custom-target-lookup-path) para mais informações.

Pode ser sobrescrito com a opção de CLI `--target`.

```toml
[build]
target = ["x86_64-unknown-linux-gnu", "i686-unknown-linux-gnu"]
```

#### `build.profile`
* Tipo: string
* Padrão: `"test"` se `cargo test`, senão `"dev"`
* Ambiente: `CARGO_BUILD_PROFILE`

O [perfil][profile] padrão com o qual compilar.

Pode ser sobrescrito com as opções de CLI `--release` ou `--profile`.

```toml
[build]
profile = "debug"
```

> **MSRV:** Respeitado a partir da versão 1.100.

#### `build.target-dir`
* Tipo: string (caminho)
* Padrão: `"target"`
* Ambiente: `CARGO_BUILD_TARGET_DIR` ou `CARGO_TARGET_DIR`

O caminho onde toda a saída do compilador é colocada. O padrão, se não especificado,
é um diretório chamado `target` localizado na raiz do *workspace*.

Pode ser sobrescrito com a opção de CLI `--target-dir`.

Para mais informações, consulte a [documentação do cache de build](../reference/build-cache.md).

#### `build.build-dir`

* Tipo: string (caminho)
* Padrão: Assume o valor de `build.target-dir` por padrão
* Ambiente: `CARGO_BUILD_BUILD_DIR`

O diretório onde artefatos intermediários de build serão armazenados.
Artefatos intermediários são produzidos pelo Rustc/Cargo durante o processo de compilação.

Esta opção oferece suporte a templates de caminho.

Variáveis de template disponíveis:
* `{workspace-root}` resolve para a raiz do *workspace* atual.
* `{cargo-cache-home}` resolve para `CARGO_HOME`
* `{workspace-path-hash}` resolve para um hash do caminho do manifesto (`Cargo.toml`)

Para mais informações, consulte a [documentação do cache de build](../reference/build-cache.md).

#### `build.rustflags`
* Tipo: string ou array de strings
* Padrão: nenhum
* Ambiente: `CARGO_BUILD_RUSTFLAGS` ou `CARGO_ENCODED_RUSTFLAGS` ou `RUSTFLAGS`

Flags extras de linha de comando para passar ao `rustc`. O valor pode ser um array de
strings ou uma string separada por espaços.

Existem quatro fontes mutuamente exclusivas de flags extras. Elas são verificadas em
ordem, sendo usada a primeira encontrada:

1. Variável de ambiente `CARGO_ENCODED_RUSTFLAGS`.
2. Variável de ambiente `RUSTFLAGS`.
3. Todas as entradas de configuração `target.<tuple>.rustflags` e `target.<cfg>.rustflags`
   correspondentes unidas.
4. Valor de configuração `build.rustflags`.

Flags adicionais também podem ser passadas com o comando [`cargo rustc`].

Se a flag `--target` (ou [`build.target`](#buildtarget)) for usada, então as
flags serão passadas ao compilador apenas para o *target*. Itens sendo compilados
para o *host*, como scripts de build (`build.rs`) ou *proc macros*, não receberão os argumentos.
Sem `--target`, as flags serão passadas a todas as invocações do compilador
(incluindo scripts de build (`build.rs`) e *proc macros*) porque as dependências são compartilhadas. Se
você tiver argumentos que não deseja passar a scripts de build (`build.rs`) ou *proc macros* e
estiver compilando para o *host*, passe `--target` com a [tupla do host][target tuple].

Não é recomendado passar flags que o próprio Cargo geralmente gerencia. Por
exemplo, as flags controladas por [perfis](profiles.md) são mais bem tratadas definindo a
configuração de perfil apropriada.

> **Cuidado:** Devido à natureza de baixo nível de passar flags diretamente ao
> compilador, isso pode causar conflito com versões futuras do Cargo que possam
> emitir as mesmas flags ou flags semelhantes por conta própria, podendo interferir nas
> flags que você especificar. Esta é uma área em que o Cargo nem sempre garante
> compatibilidade retroativa.

#### `build.rustdocflags`
* Tipo: string ou array de strings
* Padrão: nenhum
* Ambiente: `CARGO_BUILD_RUSTDOCFLAGS` ou `CARGO_ENCODED_RUSTDOCFLAGS` ou `RUSTDOCFLAGS`

Flags extras de linha de comando para passar ao `rustdoc`. O valor pode ser um array de
strings ou uma string separada por espaços.

Existem quatro fontes mutuamente exclusivas de flags extras. Elas são verificadas em
ordem, sendo usada a primeira encontrada:

1. Variável de ambiente `CARGO_ENCODED_RUSTDOCFLAGS`.
2. Variável de ambiente `RUSTDOCFLAGS`.
3. Todas as entradas de configuração `target.<tuple>.rustdocflags` e `target.<cfg>.rustdocflags`
   correspondentes unidas.
4. Valor de configuração `build.rustdocflags`.

Flags adicionais também podem ser passadas com o comando [`cargo rustdoc`].

> **Cuidado:** Devido à natureza de baixo nível de passar flags diretamente ao
> compilador, isso pode causar conflito com versões futuras do Cargo que possam
> emitir as mesmas flags ou flags semelhantes por conta própria, podendo interferir nas
> flags que você especificar. Esta é uma área em que o Cargo nem sempre garante
> compatibilidade retroativa.

#### `build.incremental`
* Tipo: bool
* Padrão: do perfil
* Ambiente: `CARGO_BUILD_INCREMENTAL` ou `CARGO_INCREMENTAL`

Se deve ou não executar a [compilação incremental][incremental compilation].

Em ambientes com `CI` definida, o padrão se não estiver definido é `CARGO_BUILD_INCREMENTAL=false`.
Caso contrário, o padrão é usar o valor do [perfil](profiles.md#incremental).

A variável de ambiente `CARGO_INCREMENTAL` pode ser definida como `1` para forçar a habilitação da
compilação incremental para todos os perfis, ou `0` para desabilitá-la. Essa variável de ambiente
sobrescreve a configuração.

#### `build.dep-info-basedir`
* Tipo: string (caminho)
* Padrão: nenhum
* Ambiente: `CARGO_BUILD_DEP_INFO_BASEDIR`

Remove o prefixo de caminho especificado dos caminhos de arquivos [dep
info](../reference/build-cache.md#dep-info-files). Essa configuração
destina-se a converter caminhos absolutos em caminhos relativos para ferramentas que exigem
caminhos relativos.

A própria configuração é um caminho relativo à configuração. Assim, por exemplo, um valor de
`"."` removeria todos os caminhos começando com o diretório pai do diretório `.cargo`.

#### `build.pipelining`

Esta opção está obsoleta (*deprecated*) e sem uso. O Cargo sempre tem o *pipelining* habilitado.

### `[credential-alias]`
* Tipo: string ou array de strings
* Padrão: vazio
* Ambiente: `CARGO_CREDENTIAL_ALIAS_<name>`

A tabela `[credential-alias]` define *aliases* de provedores de credenciais.
Esses *aliases* podem ser referenciados como um elemento do array `registry.global-credential-providers`,
ou como um provedor de credenciais para um *registry* específico
em `registries.<NAME>.credential-provider`.

Se especificado como uma string, o valor será dividido nos espaços em caminho e argumentos.

Por exemplo, para definir um *alias* chamado `my-alias`:

```toml
[credential-alias]
my-alias = ["/usr/bin/cargo-credential-example", "--argument", "value", "--flag"]
```
Veja [Autenticação de Registry](registry-authentication.md) para mais informações.

### `[doc]`

A tabela `[doc]` define opções para o comando [`cargo doc`].

#### `doc.browser`

* Tipo: string ou array de strings ([caminho do programa com argumentos][program path with args])
* Padrão: variável de ambiente `BROWSER`, ou, se ela estiver ausente,
  abertura do link de forma específica do sistema

Esta opção define o navegador a ser usado pelo [`cargo doc`], sobrescrevendo a
variável de ambiente `BROWSER` ao abrir a documentação com a opção `--open`.

### `[cargo-new]`

A tabela `[cargo-new]` define padrões para o comando [`cargo new`].

#### `cargo-new.name`

Esta opção está obsoleta (*deprecated*) e sem uso.

#### `cargo-new.email`

Esta opção está obsoleta (*deprecated*) e sem uso.

#### `cargo-new.vcs`
* Tipo: string
* Padrão: `"git"` ou `"none"`
* Ambiente: `CARGO_CARGO_NEW_VCS`

Especifica o sistema de controle de versão a ser usado para inicializar um novo repositório.
Os valores válidos são `git`, `hg` (para Mercurial), `pijul`, `fossil` ou `none` para
desabilitar esse comportamento. O padrão é `git`, ou `none` se já estiver dentro de um
repositório VCS. Pode ser sobrescrito com a opção de CLI `--vcs`.

### `[env]`

A seção `[env]` permite definir variáveis de ambiente adicionais para
scripts de build (`build.rs`), invocações do `rustc`, `cargo run` e `cargo build`.

```toml
[env]
OPENSSL_DIR = "/opt/openssl"
```

Por padrão, as variáveis especificadas não sobrescreverão valores que já existam
no ambiente. Esse comportamento pode ser alterado definindo a flag `force`.

Definir a flag `relative` avalia o valor como um caminho relativo à configuração, que
é relativo ao diretório pai do diretório `.cargo` que contém o
arquivo `config.toml`. O valor da variável de ambiente será o caminho
absoluto completo.

```toml
[env]
TMPDIR = { value = "/home/tmp", force = true }
OPENSSL_DIR = { value = "vendor/openssl", relative = true }
```

### `[future-incompat-report]`

A tabela `[future-incompat-report]` controla as configurações para [relatórios de incompatibilidade futura](future-incompat-report.md).

#### `future-incompat-report.frequency`
* Tipo: string
* Padrão: `"always"`
* Ambiente: `CARGO_FUTURE_INCOMPAT_REPORT_FREQUENCY`

Controla com que frequência exibimos uma notificação no terminal quando um relatório de incompatibilidade futura está disponível. Valores possíveis:

* `always` (padrão): Sempre exibe uma notificação quando um comando (por exemplo, `cargo build`) produz um relatório de incompatibilidade futura
* `never`: Nunca exibe uma notificação

### `[cache]`

A tabela `[cache]` define configurações para os caches do Cargo.

<a id="global-caches"></a>
#### Caches globais

Ao executar comandos `cargo`, o Cargo rastreará automaticamente quais arquivos você está usando dentro do cache global.
Periodicamente, o Cargo excluirá arquivos que não foram usados por algum período de tempo.
Ele excluirá arquivos que precisaram ser baixados da rede se não tiverem sido usados em 3 meses. Arquivos que podem ser gerados sem acesso à rede serão excluídos se não tiverem sido usados em 1 mês.

A exclusão automática de arquivos ocorre apenas ao executar comandos que já estão realizando uma quantidade significativa de trabalho, como todos os comandos de build (`cargo build`, `cargo test`, `cargo check`, etc.) e `cargo fetch`.

A exclusão automática é desabilitada se o Cargo estiver offline, como com `--offline` ou `--frozen`, para evitar a exclusão de artefatos que possam precisar ser usados caso você fique offline por um longo período de tempo.

> **Nota:** Atualmente, esse rastreamento está implementado apenas para o cache global no diretório pessoal (*home*) do Cargo.
> Isso inclui índices de *registries* e arquivos-fonte baixados de *registries* e dependências git.
> O suporte para rastrear artefatos de build ainda não foi implementado e está sendo acompanhado em [cargo#13136](https://github.com/rust-lang/cargo/issues/13136).
>
> Além disso, há uma *feature* instável para oferecer suporte à ativação *manual* da limpeza de cache e para personalizar ainda mais as opções de configuração.
> Veja o [capítulo Unstable](unstable.md#gc) para mais informações.

#### `cache.auto-clean-frequency`
* Tipo: string
* Padrão: `"1 day"`
* Ambiente: `CARGO_CACHE_AUTO_CLEAN_FREQUENCY`

Esta opção define com que frequência o Cargo excluirá automaticamente arquivos não utilizados no cache global.
Isso *não* define há quanto tempo os arquivos devem estar sem uso; esses limites estão descritos [acima](#global-caches).

Ela suporta as seguintes configurações:

* `"never"` --- Nunca exclui arquivos antigos.
* `"always"` --- Verifica para excluir arquivos antigos toda vez que o Cargo é executado.
* Um inteiro seguido de "seconds", "minutes", "hours", "days", "weeks" ou "months" --- Verifica para excluir arquivos antigos no máximo dentro do intervalo de tempo informado.

### `[http]`

A tabela `[http]` define configurações para o comportamento HTTP. Isso inclui buscar
dependências de *crates* e acessar repositórios git remotos.

#### `http.debug`
* Tipo: booleano
* Padrão: false
* Ambiente: `CARGO_HTTP_DEBUG`

Se `true`, habilita a depuração de requisições HTTP. As informações de depuração podem ser
vistas definindo a variável de ambiente `CARGO_LOG=network=debug`
(ou use `network=trace` para ainda mais informações).

Tenha cautela ao publicar logs dessa saída em um local público. A saída
pode incluir cabeçalhos com tokens de autenticação que você não quer vazar!
Certifique-se de revisar os logs antes de publicá-los.

#### `http.proxy`
* Tipo: string
* Padrão: nenhum
* Ambiente: `CARGO_HTTP_PROXY` ou `HTTPS_PROXY` ou `https_proxy` ou `http_proxy`

Define um proxy HTTP e HTTPS a ser usado. O formato segue o [formato libcurl][libcurl format], como em
`[protocol://]host[:port]`. Se não estiver definido, o Cargo também verificará a configuração `http.proxy`
na sua configuração global do git. Se nenhuma delas estiver definida, as
variáveis de ambiente `HTTPS_PROXY` ou `https_proxy` definem o proxy para requisições HTTPS,
e `http_proxy` o define para requisições HTTP.

#### `http.timeout`
* Tipo: inteiro
* Padrão: 30
* Ambiente: `CARGO_HTTP_TIMEOUT` ou `HTTP_TIMEOUT`

Define o tempo limite (*timeout*) para cada requisição HTTP, em segundos.

#### `http.cainfo`
* Tipo: string (caminho)
* Padrão: nenhum
* Ambiente: `CARGO_HTTP_CAINFO`

Caminho para um arquivo de pacote de Autoridade Certificadora (CA), usado para verificar certificados
TLS. Se não for especificado, o Cargo tenta usar os certificados do sistema.

#### `http.proxy-cainfo`
* Tipo: string (caminho)
* Padrão: recorre a `http.cainfo` se não estiver definido
* Ambiente: `CARGO_HTTP_PROXY_CAINFO`

Caminho para um arquivo de pacote de Autoridade Certificadora (CA), usado para verificar certificados
TLS do proxy.

#### `http.check-revoke`
* Tipo: booleano
* Padrão: true (Windows) false (todos os outros)
* Ambiente: `CARGO_HTTP_CHECK_REVOKE`

Determina se verificações de revogação de certificado TLS devem ou não ser
realizadas. Isso funciona apenas no Windows.

#### `http.ssl-version`
* Tipo: string ou tabela min/max
* Padrão: nenhum
* Ambiente: `CARGO_HTTP_SSL_VERSION`

Define a versão mínima do TLS a ser usada. Recebe uma string, com um dos
valores possíveis: `"default"`, `"tlsv1"`, `"tlsv1.0"`, `"tlsv1.1"`, `"tlsv1.2"` ou
`"tlsv1.3"`.

Alternativamente, pode receber uma tabela com duas chaves, `min` e `max`, em que cada uma
recebe um valor de string do mesmo tipo que especifica o intervalo mínimo e máximo
de versões TLS a serem usadas.

O padrão é uma versão mínima de `"tlsv1.0"` e máxima da versão mais recente
suportada na sua plataforma, normalmente `"tlsv1.3"`.

#### `http.low-speed-limit`
* Tipo: inteiro
* Padrão: 10
* Ambiente: `CARGO_HTTP_LOW_SPEED_LIMIT`

Esta configuração controla o comportamento de tempo limite (*timeout*) para conexões lentas. Se a velocidade
média de transferência em bytes por segundo ficar abaixo do valor informado por
[`http.timeout`](#httptimeout) segundos (padrão 30 segundos), então a
conexão é considerada lenta demais e o Cargo irá abortar e tentar novamente.

#### `http.multiplexing`
* Tipo: booleano
* Padrão: true
* Ambiente: `CARGO_HTTP_MULTIPLEXING`

Quando `true`, o Cargo tentará usar o protocolo HTTP2 com multiplexação.
Isso permite que várias requisições usem a mesma conexão, geralmente melhorando
o desempenho ao baixar vários arquivos. Se `false`, o Cargo usará HTTP 1.1
sem *pipelining*.

#### `http.user-agent`
* Tipo: string
* Padrão: versão do Cargo
* Ambiente: `CARGO_HTTP_USER_AGENT`

Especifica um cabeçalho user-agent personalizado a ser usado. O padrão, se não especificado, é uma
string que inclui a versão do Cargo.

### `[install]`

A tabela `[install]` define padrões para o comando [`cargo install`].

#### `install.root`
* Tipo: string (caminho)
* Padrão: diretório pessoal (*home*) do Cargo
* Ambiente: `CARGO_INSTALL_ROOT`

Define o caminho para o diretório raiz de instalação de executáveis para [`cargo
install`]. Os executáveis vão para um diretório `bin` abaixo da raiz.

Para rastrear informações de executáveis instalados, alguns arquivos extras, como
`.crates.toml` e `.crates2.json`, também são criados sob essa raiz.

O padrão, se não especificado, é o diretório pessoal (*home*) do Cargo (por padrão, `.cargo` no
seu diretório pessoal).

Pode ser sobrescrito com a opção de linha de comando `--root`.

#### `install.profile`
* Tipo: string
* Padrão: `"release"`
* Ambiente: `CARGO_INSTALL_PROFILE`

O [perfil][profile] padrão para o `cargo install` compilar.

Pode ser sobrescrito com as opções de CLI `--debug` ou `--profile`.

```toml
[install]
profile = "tool"

[profile.tool]
inherits = "release"
lto = true
```

> **MSRV:** Respeitado a partir da versão 1.100.

### `[net]`

A tabela `[net]` controla a configuração de rede.

#### `net.retry`
* Tipo: inteiro
* Padrão: 3
* Ambiente: `CARGO_NET_RETRY`

Número de vezes para repetir erros de rede possivelmente espúrios.

#### `net.git-fetch-with-cli`
* Tipo: booleano
* Padrão: autodetectado
* Ambiente: `CARGO_NET_GIT_FETCH_WITH_CLI`

Se for `true`, o Cargo usará o executável `git` para buscar índices de *registries*
e dependências git. Se for `false`, ele usa uma biblioteca `git`
embutida.

Definir isso como `true` pode ser útil se você tiver requisitos especiais de autenticação
que o Cargo não suporta. Veja [Autenticação
Git](../appendix/git-authentication.md) para mais informações sobre como
configurar a autenticação git.

#### `net.offline`
* Tipo: booleano
* Padrão: false
* Ambiente: `CARGO_NET_OFFLINE`

Se for `true`, o Cargo evitará acessar a rede e tentará
prosseguir com os dados armazenados em cache localmente. Se for `false`, o Cargo acessará a rede conforme
necessário e gerará um erro se encontrar um erro de rede.

Pode ser sobrescrito com a opção de linha de comando `--offline`.

#### `net.ssh`

A tabela `[net.ssh]` contém configurações para conexões SSH.

#### `net.ssh.known-hosts`
* Tipo: array de strings
* Padrão: veja a descrição
* Ambiente: não suportado

O array `known-hosts` contém uma lista de chaves de host SSH que devem ser
aceitas como válidas ao conectar-se a um servidor SSH (como para dependências git via
SSH). Cada entrada deve ser uma string em um formato semelhante aos arquivos `known_hosts` do
OpenSSH. Cada string deve começar com um ou mais nomes de host
separados por vírgulas, um espaço, o nome do tipo de chave, um espaço e a
chave codificada em base64. Por exemplo:

```toml
[net.ssh]
known-hosts = [
    "example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFO4Q5T0UV0SQevair9PFwoxY9dl4pQl3u5phoqJH3cF"
]
```

O Cargo tentará carregar chaves de hosts conhecidos de locais comuns suportados no
OpenSSH e as juntará com quaisquer listadas em um arquivo de configuração do Cargo.
Se qualquer entrada correspondente tiver a chave correta, a conexão será permitida.

O Cargo vem com as chaves de host para o [github.com][github-keys] embutidas. Se
elas mudarem no futuro, você pode adicionar as novas chaves ao arquivo de configuração ou `known_hosts`.

Veja [Autenticação Git](../appendix/git-authentication.md#ssh-known-hosts)
para mais detalhes.

[github-keys]: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

### `[patch]`

Assim como você pode sobrescrever dependências usando [`[patch]` no
`Cargo.toml`](overriding-dependencies.md#the-patch-section), você pode
sobrescrevê-las no arquivo de configuração do Cargo para aplicar esses *patches* a
qualquer build afetado. O formato é idêntico ao usado no
`Cargo.toml`.

Como os arquivos `.cargo/config.toml` geralmente não são enviados para o controle
de versão, você deve preferir aplicar *patches* usando `Cargo.toml` sempre que possível para
garantir que outros desenvolvedores possam compilar seu *crate* em seus próprios
ambientes. Aplicar *patches* por meio de arquivos de configuração do Cargo geralmente
só é apropriado quando a seção `patch` é gerada automaticamente por uma
ferramenta de build externa.

Se uma determinada dependência receber *patch* tanto em um arquivo de configuração do Cargo quanto
em um arquivo `Cargo.toml`, o *patch* no arquivo de configuração será usado. Se
múltiplos arquivos de configuração aplicarem *patch* à mesma dependência, a mesclagem padrão de
configuração do Cargo é usada, que prefere o valor definido mais próximo
do diretório atual, com `$HOME/.cargo/config.toml` tendo a
menor precedência.

Dependências `path` relativas nessa seção `[patch]` são resolvidas
relativamente ao arquivo de configuração em que aparecem.

### `[profile]`

A tabela `[profile]` pode ser usada para alterar globalmente as configurações de perfil e
sobrescrever configurações especificadas no `Cargo.toml`. Ela tem a mesma sintaxe e
opções que perfis especificados no `Cargo.toml`. Veja o [capítulo de Perfis][Profiles chapter] para
detalhes sobre as opções.

[Profiles chapter]: profiles.md

#### `[profile.<name>.build-override]`
* Ambiente: `CARGO_PROFILE_<name>_BUILD_OVERRIDE_<key>`

A tabela `build-override` sobrescreve configurações para scripts de build (`build.rs`), *proc macros*
e suas dependências. Ela tem as mesmas chaves que um perfil normal. Veja a
[seção de sobrescritas](profiles.md#overrides) para mais detalhes.

#### `[profile.<name>.package.<name>]`
* Ambiente: não suportado

A tabela `package` sobrescreve configurações para *packages* específicos. Ela tem as mesmas
chaves que um perfil normal, exceto as configurações `panic`, `lto` e `rpath`. Veja
a [seção de sobrescritas](profiles.md#overrides) para mais detalhes.

#### `profile.<name>.codegen-units`
* Tipo: inteiro
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_CODEGEN_UNITS`

Veja [codegen-units](profiles.md#codegen-units).

#### `profile.<name>.debug`
* Tipo: inteiro ou booleano
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_DEBUG`

Veja [debug](profiles.md#debug).

#### `profile.<name>.split-debuginfo`
* Tipo: string
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_SPLIT_DEBUGINFO`

Veja [split-debuginfo](profiles.md#split-debuginfo).

#### `profile.<name>.debug-assertions`
* Tipo: booleano
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_DEBUG_ASSERTIONS`

Veja [debug-assertions](profiles.md#debug-assertions).

#### `profile.<name>.incremental`
* Tipo: booleano
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_INCREMENTAL`

Veja [incremental](profiles.md#incremental).

#### `profile.<name>.lto`
* Tipo: string ou booleano
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_LTO`

Veja [lto](profiles.md#lto).

#### `profile.<name>.overflow-checks`
* Tipo: booleano
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_OVERFLOW_CHECKS`

Veja [overflow-checks](profiles.md#overflow-checks).

#### `profile.<name>.opt-level`
* Tipo: inteiro ou string
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_OPT_LEVEL`

Veja [opt-level](profiles.md#opt-level).

#### `profile.<name>.panic`
* Tipo: string
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_PANIC`

Veja [panic](profiles.md#panic).

#### `profile.<name>.rpath`
* Tipo: booleano
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_RPATH`

Veja [rpath](profiles.md#rpath).

#### `profile.<name>.strip`
* Tipo: string ou booleano
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_STRIP`

Veja [strip](profiles.md#strip).

#### `profile.<name>.trim-paths`
* Tipo: string
* Padrão: Veja a documentação de perfil.
* Ambiente: `CARGO_PROFILE_<name>_TRIM_PATHS`

Veja [trim-paths](profiles.md#trim-paths).

### `[resolver]`

A tabela `[resolver]` sobrescreve o [comportamento de resolução de dependências](resolver.md) para desenvolvimento local (por exemplo, exclui `cargo install`).

#### `resolver.lockfile-path`
* Tipo: string (caminho)
* Padrão: `<workspace_root>/Cargo.lock`
* Ambiente: `CARGO_RESOLVER_LOCKFILE_PATH`

Especifica o caminho para o arquivo de trava (*lockfile*) a ser usado ao resolver dependências.
Esta opção é útil ao trabalhar com diretórios de código-fonte somente leitura.

O caminho deve terminar com `Cargo.lock`.

> **MSRV:** Requer 1.97+

#### `resolver.incompatible-rust-versions`
* Tipo: string
* Padrão: Veja a documentação do [`resolver`](resolver.md#resolver-versions)
* Ambiente: `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS`

Ao resolver qual versão de uma dependência usar, seleciona como versões com `package.rust-version` incompatíveis são tratadas.
Os valores incluem:
- `allow`: trata versões incompatíveis com `rust-version` como qualquer outra versão
- `fallback`: considera versões incompatíveis com `rust-version` apenas se nenhuma outra versão corresponder

Pode ser sobrescrito com:
- opção de CLI `--ignore-rust-version`
- definindo o requisito de versão da dependência maior que qualquer versão com uma `rust-version` compatível
- especificando a versão para `cargo update` com `--precise`

Veja o capítulo sobre o [resolvedor](resolver.md#rust-version) para mais detalhes.

> **MSRV:**
> - `allow` é suportado em qualquer versão
> - `fallback` é respeitado a partir da versão 1.84

#### `resolver.incompatible-publish-age`
* Tipo: string
* Padrão: `"deny"`
* Ambiente: `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE`

Ao resolver a versão de uma dependência,
especifica o comportamento para versões com um `pubtime` (se presente)
que seja incompatível com o `min-publish-age` configurado.
Os valores incluem:

- `allow`: trata versões incompatíveis com `pubtime` como qualquer outra versão
- `deny`: ignora versões incompatíveis com `pubtime`, a menos que já existam no arquivo de trava (*lockfile*)

Veja o capítulo sobre o [resolvedor](resolver.md#publish-age) para mais detalhes.

> **MSRV:** Respeitado a partir da versão 1.100

### `[registries]`

A tabela `[registries]` é usada para especificar [registries] adicionais. Ela
consiste em uma subtabela para cada *registry* nomeado.

#### `registries.<name>.index`
* Tipo: string (url)
* Padrão: nenhum
* Ambiente: `CARGO_REGISTRIES_<name>_INDEX`

Especifica a URL do índice para o *registry*.

#### `registries.<name>.token`
* Tipo: string
* Padrão: nenhum
* Ambiente: `CARGO_REGISTRIES_<name>_TOKEN`

Especifica o token de autenticação para o *registry* informado. Este valor deve
aparecer apenas no arquivo de [credenciais](#credentials). Isso é usado para comandos de *registry*
como [`cargo publish`] que exigem autenticação.

Pode ser sobrescrito com a opção de linha de comando `--token`.

#### `registries.<name>.credential-provider`
* Tipo: string ou array de caminho e argumentos
* Padrão: nenhum
* Ambiente: `CARGO_REGISTRIES_<name>_CREDENTIAL_PROVIDER`

Especifica o provedor de credenciais para o *registry* informado. Se não estiver definido, os
provedores em [`registry.global-credential-providers`](#registryglobal-credential-providers)
serão usados.

Se especificado como uma string, o caminho e os argumentos serão divididos nos espaços. Para
caminhos ou argumentos que contenham espaços, use um array.

Se o valor existir na tabela [`[credential-alias]`](#credential-alias), o *alias* será usado.

Veja [Autenticação de Registry](registry-authentication.md) para mais informações.

#### `registries.<name>.min-publish-age`
* Tipo: string
* Padrão: [`registry.global-min-publish-age`](#registryglobal-min-publish-age)
* Ambiente: `CARGO_REGISTRIES_<name>_MIN_PUBLISH_AGE`

Especifica o intervalo de tempo mínimo desde o `pubtime` de uma versão que pode ser
considerado para [`resolver.incompatible-publish-age`] para *packages* deste
*registry*. Se não estiver definido, [`registry.global-min-publish-age`](#registryglobal-min-publish-age) será usado.

Será ignorado se o *registry* não suportar isso.

Suporta os seguintes valores:

- Um inteiro seguido de "seconds", "minutes", "hours", "days", "weeks" ou "months"
- `"0"` para permitir todos os *packages*

Geralmente, `"0"`, `"N days"` e `"N weeks"` serão usados.

> **MSRV:** Respeitado a partir da versão 1.100

#### `registries.crates-io.protocol`
* Tipo: string
* Padrão: `"sparse"`
* Ambiente: `CARGO_REGISTRIES_CRATES_IO_PROTOCOL`

Especifica o protocolo usado para acessar o crates.io. Os valores permitidos são `git` ou `sparse`.

`git` faz o Cargo clonar todo o índice de todos os *packages* já publicados no [crates.io] a partir de <https://github.com/rust-lang/crates.io-index/>.
Isso pode ter implicações de desempenho devido ao tamanho do índice.
`sparse` é um protocolo mais recente que usa HTTPS para baixar apenas o que é necessário de <https://index.crates.io/>.
Isso pode resultar em uma melhoria significativa de desempenho ao resolver novas dependências na maioria das situações.

Mais informações sobre protocolos de *registry* podem ser encontradas no [capítulo de Registries](registries.md).

### `[registry]`

A tabela `[registry]` controla o *registry* padrão usado quando nenhum é
especificado.

#### `registry.index`

Este valor não é mais aceito e não deve ser usado.

#### `registry.default`
* Tipo: string
* Padrão: `"crates-io"`
* Ambiente: `CARGO_REGISTRY_DEFAULT`

O nome do *registry* (da [tabela `registries`](#registries)) a ser usado
por padrão para comandos de *registry* como [`cargo publish`].

Pode ser sobrescrito com a opção de linha de comando `--registry`.

#### `registry.credential-provider`
* Tipo: string ou array de caminho e argumentos
* Padrão: nenhum
* Ambiente: `CARGO_REGISTRY_CREDENTIAL_PROVIDER`

Especifica o provedor de credenciais para o [crates.io]. Se não estiver definido, os
provedores em [`registry.global-credential-providers`](#registryglobal-credential-providers)
serão usados.

Se especificado como uma string, o caminho e os argumentos serão divididos nos espaços. Para
caminhos ou argumentos que contenham espaços, use um array.

Se o valor existir na tabela `[credential-alias]`, o *alias* será usado.

Veja [Autenticação de Registry](registry-authentication.md) para mais informações.

#### `registry.token`
* Tipo: string
* Padrão: nenhum
* Ambiente: `CARGO_REGISTRY_TOKEN`

Especifica o token de autenticação para o [crates.io]. Este valor deve
aparecer apenas no arquivo de [credenciais](#credentials). Isso é usado para comandos de *registry*
como [`cargo publish`] que exigem autenticação.

Pode ser sobrescrito com a opção de linha de comando `--token`.

#### `registry.global-credential-providers`
* Tipo: array
* Padrão: `["cargo:token"]`
* Ambiente: `CARGO_REGISTRY_GLOBAL_CREDENTIAL_PROVIDERS`

Especifica a lista de provedores de credenciais globais. Se um provedor de credenciais não estiver definido
para um *registry* específico usando `registries.<name>.credential-provider`, o Cargo usará
os provedores de credenciais desta lista. Provedores mais ao final da lista têm precedência.

O caminho e os argumentos são divididos nos espaços. Se o caminho ou os argumentos contiverem espaços, o provedor
de credenciais deve ser definido na tabela [`[credential-alias]`](#credential-alias) e
referenciado aqui pelo seu *alias*.

Veja [Autenticação de Registry](registry-authentication.md) para mais informações.

#### `registry.global-min-publish-age`
* Tipo: string
* Padrão: `"0"`
* Ambiente: `CARGO_REGISTRY_GLOBAL_MIN_PUBLISH_AGE`

Especifica o intervalo de tempo mínimo global desde o `pubtime` de uma versão que ela pode
ser considerada para [`resolver.incompatible-publish-age`] para *packages*.
Se `min-publish-age` não estiver definido para um *registry* específico usando
`registries.<name>.min-publish-age`, o Cargo usará essa idade mínima de publicação.

Suporta os seguintes valores:

- Um inteiro seguido de "seconds", "minutes", "hours", "days", "weeks" ou "months"
- `"0"` para permitir todos os *packages*

Geralmente, `"0"`, `"N days"` e `"N weeks"` serão usados.

> **MSRV:** Respeitado a partir da versão 1.100

### `[source]`

A tabela `[source]` define as fontes de *registry* disponíveis. Veja [Substituição
de Fonte][Source Replacement] para mais informações. Ela consiste em uma subtabela para cada fonte
nomeada. Uma fonte deve definir apenas um tipo (directory, registry,
local-registry ou git).

#### `source.<name>.replace-with`
* Tipo: string
* Padrão: nenhum
* Ambiente: não suportado

Se definido, substitui esta fonte pela fonte nomeada ou *registry* nomeado informado.

#### `source.<name>.directory`
* Tipo: string (caminho)
* Padrão: nenhum
* Ambiente: não suportado

Define o caminho para um diretório a ser usado como fonte de diretório.

#### `source.<name>.registry`
* Tipo: string (url)
* Padrão: nenhum
* Ambiente: não suportado

Define a URL a ser usada para uma fonte de *registry*.

#### `source.<name>.local-registry`
* Tipo: string (caminho)
* Padrão: nenhum
* Ambiente: não suportado

Define o caminho para um diretório a ser usado como fonte de *registry* local.

#### `source.<name>.git`
* Tipo: string (url)
* Padrão: nenhum
* Ambiente: não suportado

Define a URL a ser usada para uma fonte de repositório git.

#### `source.<name>.branch`
* Tipo: string
* Padrão: nenhum
* Ambiente: não suportado

Define o nome da *branch* a ser usada para um repositório git.

Se nenhum de `branch`, `tag` ou `rev` estiver definido, o padrão é a *branch* `master`.

#### `source.<name>.tag`
* Tipo: string
* Padrão: nenhum
* Ambiente: não suportado

Define o nome da *tag* a ser usada para um repositório git.

Se nenhum de `branch`, `tag` ou `rev` estiver definido, o padrão é a *branch* `master`.

#### `source.<name>.rev`
* Tipo: string
* Padrão: nenhum
* Ambiente: não suportado

Define a [revisão][revision] a ser usada para um repositório git.

Se nenhum de `branch`, `tag` ou `rev` estiver definido, o padrão é a *branch* `master`.


### `[target]`

A tabela `[target]` é usada para especificar configurações para *targets* de plataforma
específicos. Ela consiste em uma subtabela que é ou uma [tupla de plataforma][target tuple]
ou uma [expressão `cfg()`][`cfg()` expression]. Os valores informados serão usados se a plataforma de destino
corresponder ao valor `<tuple>` ou à expressão `<cfg>`.

```toml
[target.thumbv7m-none-eabi]
linker = "arm-none-eabi-gcc"
runner = "my-emulator"
rustflags = ["…", "…"]

[target.'cfg(all(target_arch = "arm", target_os = "none"))']
runner = "my-arm-wrapper"
rustflags = ["…", "…"]
```

Os valores `cfg` vêm daqueles embutidos no compilador (execute `rustc --print=cfg`
para visualizar) e de flags `--cfg` extras passadas ao `rustc` (como aquelas definidas em
`RUSTFLAGS`). Não tente fazer correspondência com `debug_assertions`, `test`, *features* do Cargo
como `feature="foo"`, ou valores definidos por [scripts de build][build scripts].

Se estiver usando um arquivo JSON de especificação de *target*, o valor [`<tuple>`] é o nome-base do arquivo (sem extensão).
Por exemplo, `--target foo/bar.json` corresponderia a `[target.bar]`.

#### `target.<tuple>.ar`

Esta opção está obsoleta (*deprecated*) e sem uso.

#### `target.<tuple>.linker`
* Tipo: string (caminho do programa)
* Padrão: nenhum
* Ambiente: `CARGO_TARGET_<tuple>_LINKER`

Especifica o *linker* que é passado ao `rustc` (via [`-C linker`]) quando o
[`<tuple>`] está sendo compilado. Por padrão, o *linker* não é sobrescrito.

#### `target.<cfg>.linker`
Isto é semelhante ao [linker de target](#targettuplelinker), mas usando
uma [expressão `cfg()`][`cfg()` expression]. Se tanto um *linker* [`<tuple>`] quanto `<cfg>` corresponderem,
o `<tuple>` terá precedência. É um erro se mais de um
*linker* `<cfg>` corresponder ao *target* atual.

#### `target.<tuple>.runner`
* Tipo: string ou array de strings ([caminho do programa com argumentos][program path with args])
* Padrão: nenhum
* Ambiente: `CARGO_TARGET_<tuple>_RUNNER`

Se um *runner* for fornecido, executáveis para o *target* [`<tuple>`] serão
executados invocando o *runner* especificado com o executável real passado como
argumento. Isso se aplica aos comandos [`cargo run`], [`cargo test`] e [`cargo bench`].
Por padrão, executáveis compilados são executados diretamente.

#### `target.<cfg>.runner`

Isto é semelhante ao [runner de target](#targettuplerunner), mas usando
uma [expressão `cfg()`][`cfg()` expression]. Se tanto um *runner* [`<tuple>`] quanto `<cfg>` corresponderem,
o `<tuple>` terá precedência. É um erro se mais de um
*runner* `<cfg>` corresponder ao *target* atual.

#### `target.<tuple>.rustflags`
* Tipo: string ou array de strings
* Padrão: nenhum
* Ambiente: `CARGO_TARGET_<tuple>_RUSTFLAGS`

Passa um conjunto de flags personalizadas ao compilador para este [`<tuple>`].
O valor pode ser um array de strings ou uma string separada por espaços.

Veja [`build.rustflags`](#buildrustflags) para mais detalhes sobre as diferentes
maneiras de especificar flags extras.

#### `target.<cfg>.rustflags`

Isto é semelhante a [rustflags de target](#targettuplerustflags), mas
usando uma [expressão `cfg()`][`cfg()` expression]. Se várias entradas `<cfg>` e [`<tuple>`]
corresponderem ao *target* atual, as flags são unidas.

#### `target.<tuple>.rustdocflags`
* Tipo: string ou array de strings
* Padrão: nenhum
* Ambiente: `CARGO_TARGET_<tuple>_RUSTDOCFLAGS`

Passa um conjunto de flags personalizadas ao compilador para este [`<tuple>`].
O valor pode ser um array de strings ou uma string separada por espaços.

Veja [`build.rustdocflags`](#buildrustdocflags) para mais detalhes sobre as diferentes
maneiras de especificar flags extras.

#### `target.<cfg>.rustdocflags`

Isto é semelhante a [rustdocflags de target](#targettuplerustdocflags), mas
usando uma [expressão `cfg()`][`cfg()` expression]. Se várias entradas `<cfg>` e [`<tuple>`]
corresponderem ao *target* atual, as flags são unidas.

#### `target.<tuple>.<links>`

A subtabela `links` fornece uma maneira de [sobrescrever um script de build][override a build script]. Quando
especificada, o script de build (`build.rs`) para a biblioteca `links` informada não será
executado, e os valores fornecidos serão usados em seu lugar.

```toml
[target.x86_64-unknown-linux-gnu.foo]
rustc-link-lib = ["foo"]
rustc-link-search = ["/path/to/foo"]
rustc-flags = "-L /some/path"
rustc-cfg = ['key="value"']
rustc-env = {key = "value"}
rustc-cdylib-link-arg = ["…"]
metadata_key1 = "value"
metadata_key2 = "value"
```

### `[term]`

A tabela `[term]` controla a saída e a interação no terminal.

#### `term.quiet`
* Tipo: booleano
* Padrão: false
* Ambiente: `CARGO_TERM_QUIET`

Controla se mensagens de log são ou não exibidas pelo Cargo.

Especificar a flag `--quiet` sobrescreverá e forçará uma saída silenciosa.
Especificar a flag `--verbose` sobrescreverá e desabilitará a saída silenciosa.

#### `term.verbose`
* Tipo: booleano
* Padrão: false
* Ambiente: `CARGO_TERM_VERBOSE`

Controla se mensagens detalhadas extras são ou não exibidas pelo Cargo.

Especificar a flag `--quiet` sobrescreverá e desabilitará a saída detalhada.
Especificar a flag `--verbose` sobrescreverá e forçará uma saída detalhada.

#### `term.color`
* Tipo: string
* Padrão: `"auto"`
* Ambiente: `CARGO_TERM_COLOR`

Controla se a saída colorida é usada ou não no terminal. Valores possíveis:

* `auto` (padrão): Detecta automaticamente se há suporte a cores disponível no
  terminal.
* `always`: Sempre exibe cores.
* `never`: Nunca exibe cores.

Pode ser sobrescrito com a opção de linha de comando `--color`.

#### `term.hyperlinks`
* Tipo: bool
* Padrão: autodetectado
* Ambiente: `CARGO_TERM_HYPERLINKS`

Controla se hiperlinks são ou não usados no terminal.

#### `term.unicode`
* Tipo: bool
* Padrão: autodetectado
* Ambiente: `CARGO_TERM_UNICODE`

Controla se a saída pode ser renderizada usando caracteres unicode não-ASCII.

#### `term.progress.when`
* Tipo: string
* Padrão: `"auto"`
* Ambiente: `CARGO_TERM_PROGRESS_WHEN`

Controla se a barra de progresso é ou não exibida no terminal. Valores possíveis:

* `auto` (padrão): Decide de forma inteligente se deve mostrar a barra de progresso.
* `always`: Sempre mostra a barra de progresso.
* `never`: Nunca mostra a barra de progresso.

#### `term.progress.width`
* Tipo: inteiro
* Padrão: nenhum
* Ambiente: `CARGO_TERM_PROGRESS_WIDTH`

Define a largura da barra de progresso.

#### `term.progress.term-integration`
* Tipo: bool
* Padrão: autodetectado
* Ambiente: `CARGO_TERM_PROGRESS_TERM_INTEGRATION`

Reporta o progresso para o emulador de terminal para exibição em locais como a barra de tarefas.

[`cargo bench`]: ../commands/cargo-bench.md
[`cargo login`]: ../commands/cargo-login.md
[`cargo logout`]: ../commands/cargo-logout.md
[`cargo doc`]: ../commands/cargo-doc.md
[`cargo new`]: ../commands/cargo-new.md
[`cargo publish`]: ../commands/cargo-publish.md
[`cargo run`]: ../commands/cargo-run.md
[`cargo rustc`]: ../commands/cargo-rustc.md
[`cargo test`]: ../commands/cargo-test.md
[`cargo rustdoc`]: ../commands/cargo-rustdoc.md
[`cargo install`]: ../commands/cargo-install.md
[env]: environment-variables.md
[`cfg()` expression]: https://doc.rust-lang.org/reference/conditional-compilation.html
[build scripts]: build-scripts.md
[`-C linker`]: https://doc.rust-lang.org/rustc/codegen-options/index.html#linker
[override a build script]: build-scripts.md#overriding-build-scripts
[toml]: https://toml.io/
[incremental compilation]: profiles.md#incremental
[program path with args]: #executable-paths-with-arguments
[libcurl format]: https://everything.curl.dev/transfers/conn/proxies#proxy-types
[source replacement]: source-replacement.md
[revision]: https://git-scm.com/docs/gitrevisions
[registries]: registries.md
[profile]: profiles.md
[`cargo:token`]: registry-authentication.md#cargotoken
[crates.io]: https://crates.io/
[target tuple]: ../appendix/glossary.md#target '"target" (glossary)'
[`<tuple>`]: ../appendix/glossary.md#target '"target" (glossary)'
[`resolver.incompatible-publish-age`]: config.md#resolverincompatible-publish-age
