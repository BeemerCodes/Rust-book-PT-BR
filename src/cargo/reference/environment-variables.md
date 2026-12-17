<a id="environment-variables"></a>
# Variáveis de Ambiente

O Cargo define e lê várias variáveis de ambiente que o seu código pode detectar
ou sobrescrever. Aqui está uma lista das variáveis que o Cargo define, organizadas por quando ele
interage com elas:

<a id="environment-variables-cargo-reads"></a>
## Variáveis de ambiente que o Cargo lê

Você pode sobrescrever essas variáveis de ambiente para alterar o comportamento do Cargo no seu
sistema:

* `CARGO_LOG` --- O Cargo usa o *crate* [`tracing`] para exibir mensagens de log de depuração.
  A variável de ambiente `CARGO_LOG` pode ser definida para habilitar logs de depuração,
  com um valor como `trace`, `debug` ou `warn`.
  Geralmente é usada apenas durante a depuração. Para mais detalhes, consulte
  [Depuração de logs][Debug logging].
* `CARGO_HOME` --- O Cargo mantém um cache local do índice do *registry* e dos
  checkouts git de *crates*. Por padrão, eles são armazenados em `$HOME/.cargo`
  (`%USERPROFILE%\.cargo` no Windows), mas esta variável sobrescreve a
  localização desse diretório. Depois que um *crate* é armazenado em cache, ele não é removido pelo
  comando `clean`.
  Para mais detalhes, consulte o [guia](../guide/cargo-home.md).
* `CARGO_TARGET_DIR` --- Local onde colocar todos os artefatos gerados,
  relativo ao diretório de trabalho atual. Veja [`build.target-dir`] para definir
  via configuração.
* `CARGO` --- Se definida, o Cargo encaminhará esse valor em vez de defini-lo
  para o seu próprio caminho autodetectado quando compila *crates* e quando
  executa scripts de build (`build.rs`) e subcomandos externos. Esse valor não é
  executado diretamente pelo Cargo e deve sempre apontar para um comando que se
  comporte exatamente como `cargo`, pois é isso que os usuários da variável
  estarão esperando.
* `RUSTC` --- Em vez de executar `rustc`, o Cargo executará este
  compilador especificado. Veja [`build.rustc`] para definir via configuração.
* `RUSTC_WRAPPER` --- Em vez de simplesmente executar `rustc`, o Cargo executará este
  wrapper especificado, passando como seus argumentos de linha de comando a invocação
  do rustc, sendo o primeiro argumento o caminho para o rustc real.
  Útil para configurar uma ferramenta de cache de build como `sccache`. Veja
  [`build.rustc-wrapper`] para definir via configuração. Definir isso como uma string vazia
  sobrescreve a configuração e redefine o Cargo para não usar um wrapper.
* `RUSTC_WORKSPACE_WRAPPER` --- Em vez de simplesmente executar `rustc`, para membros do *workspace* o Cargo
  executará este wrapper especificado, passando como seus argumentos de linha de comando a invocação do rustc, tendo
  o primeiro argumento como o caminho para o rustc real. Ao compilar um projeto de único *package*
  sem *workspaces*, esse *package* é considerado o *workspace*. Isso afeta o hash do nome do arquivo
  para que os artefatos produzidos pelo wrapper sejam armazenados em cache separadamente. Veja
  [`build.rustc-workspace-wrapper`] para definir via configuração. Definir isso como uma string vazia sobrescreve
  a configuração e redefine o Cargo para não usar um wrapper para membros do *workspace*. Se tanto `RUSTC_WRAPPER`
  quanto `RUSTC_WORKSPACE_WRAPPER` estiverem definidos, eles serão aninhados: a invocação final é
  `$RUSTC_WRAPPER $RUSTC_WORKSPACE_WRAPPER $RUSTC`.
* `RUSTDOC` --- Em vez de executar `rustdoc`, o Cargo executará esta instância
  especificada do `rustdoc`. Veja [`build.rustdoc`] para definir via configuração.
* `RUSTDOCFLAGS` --- Uma lista separada por espaços de flags personalizadas para passar a todas as invocações
  do `rustdoc` que o Cargo realiza. Em contraste com [`cargo rustdoc`], isso é
  útil para passar uma flag para *todas* as instâncias do `rustdoc`. Veja
  [`build.rustdocflags`] para mais maneiras de definir flags. Essa string é
  dividida por espaços em branco; para uma codificação mais robusta de múltiplos argumentos,
  veja `CARGO_ENCODED_RUSTDOCFLAGS`.
* `CARGO_ENCODED_RUSTDOCFLAGS` --- Uma lista de flags personalizadas separadas por `0x1f`
  (ASCII Unit Separator) para passar a todas as invocações do `rustdoc` que o Cargo realiza.
* `RUSTFLAGS` --- Uma lista separada por espaços de flags personalizadas para passar a todas as invocações
  do compilador que o Cargo realiza. Em contraste com [`cargo rustc`], isso é
  útil para passar uma flag para *todas* as instâncias do compilador. Veja
  [`build.rustflags`] para mais maneiras de definir flags. Essa string é
  dividida por espaços em branco; para uma codificação mais robusta de múltiplos argumentos,
  veja `CARGO_ENCODED_RUSTFLAGS`.
* `CARGO_ENCODED_RUSTFLAGS` --- Uma lista de flags personalizadas separadas por `0x1f`
  (ASCII Unit Separator) para passar a todas as invocações do compilador que o Cargo realiza.
* `CARGO_INCREMENTAL` --- Se definida como 1, o Cargo forçará a habilitação da [compilação
  incremental][incremental compilation] para a compilação atual e, quando definida como 0,
  forçará sua desabilitação. Se essa variável de ambiente não estiver presente, os padrões do Cargo
  serão usados. Veja também o valor de configuração [`build.incremental`].
* `CARGO_CACHE_RUSTC_INFO` --- Se definida como 0, o Cargo não tentará armazenar em cache
  as informações de versão do compilador.
* `HTTPS_PROXY` ou `https_proxy` ou `http_proxy` --- O proxy HTTP a ser usado; veja
  [`http.proxy`] para mais detalhes.
* `HTTP_TIMEOUT` --- O tempo limite (*timeout*) HTTP em segundos; veja [`http.timeout`] para mais
  detalhes.
* `TERM` --- Se definida como `dumb`, desabilita a barra de progresso.
* `BROWSER` --- O navegador web a ser executado para abrir a documentação com a flag
  `--open` de [`cargo doc`]; veja [`doc.browser`] para mais detalhes.
* `RUSTFMT` --- Em vez de executar `rustfmt`,
  [`cargo fmt`](https://github.com/rust-lang/rustfmt) executará esta instância
  especificada do `rustfmt`.

<a id="configuration-environment-variables"></a>
### Variáveis de ambiente de configuração

O Cargo lê variáveis de ambiente para alguns valores de configuração.
Veja o [capítulo de configuração][config-env] para mais detalhes.
Em resumo, as variáveis de ambiente suportadas são:

* `CARGO_ALIAS_<name>` --- *Aliases* de comandos; veja [`alias`].
* `CARGO_BUILD_WARNINGS` --- O nível efetivo de avisos de lint para *packages* locais; veja [`build.warnings`].
* `CARGO_BUILD_JOBS` --- Número de trabalhos em paralelo; veja [`build.jobs`].
* `CARGO_BUILD_RUSTC` --- O executável `rustc`; veja [`build.rustc`].
* `CARGO_BUILD_RUSTC_WRAPPER` --- O wrapper do `rustc`; veja [`build.rustc-wrapper`].
* `CARGO_BUILD_RUSTC_WORKSPACE_WRAPPER` --- O wrapper do `rustc` apenas para membros do *workspace*; veja [`build.rustc-workspace-wrapper`].
* `CARGO_BUILD_RUSTDOC` --- O executável `rustdoc`; veja [`build.rustdoc`].
* `CARGO_BUILD_TARGET` --- A plataforma alvo (*target*) padrão; veja [`build.target`].
* `CARGO_BUILD_TARGET_DIR` --- O diretório de saída padrão; veja [`build.target-dir`].
* `CARGO_BUILD_BUILD_DIR` --- O diretório de build padrão; veja [`build.build-dir`].
* `CARGO_BUILD_PROFILE` --- O perfil padrão; veja [`build.profile`].
* `CARGO_BUILD_RUSTFLAGS` --- Flags extras do `rustc`; veja [`build.rustflags`].
* `CARGO_BUILD_RUSTDOCFLAGS` --- Flags extras do `rustdoc`; veja [`build.rustdocflags`].
* `CARGO_BUILD_INCREMENTAL` --- Compilação incremental; veja [`build.incremental`].
* `CARGO_BUILD_DEP_INFO_BASEDIR` --- Diretório relativo de dep-info; veja [`build.dep-info-basedir`].
* `CARGO_CACHE_AUTO_CLEAN_FREQUENCY` --- Configura com que frequência a limpeza automática do cache é executada; veja [`cache.auto-clean-frequency`].
* `CARGO_CARGO_NEW_VCS` --- O sistema de controle de versão padrão com [`cargo new`]; veja [`cargo-new.vcs`].
* `CARGO_CREDENTIAL_ALIAS_<name>` --- *Aliases* de provedores de credenciais; veja [`credential-alias`].
* `CARGO_FUTURE_INCOMPAT_REPORT_FREQUENCY` --- Com que frequência devemos gerar uma notificação de relatório de incompatibilidade futura; veja [`future-incompat-report.frequency`].
* `CARGO_HTTP_DEBUG` --- Habilita depuração HTTP; veja [`http.debug`].
* `CARGO_HTTP_PROXY` --- Habilita proxy HTTP; veja [`http.proxy`].
* `CARGO_HTTP_TIMEOUT` --- O tempo limite (*timeout*) HTTP; veja [`http.timeout`].
* `CARGO_HTTP_CAINFO` --- O arquivo de Autoridade Certificadora (CA) TLS; veja [`http.cainfo`].
* `CARGO_HTTP_PROXY_CAINFO` --- O arquivo de Autoridade Certificadora (CA) TLS do proxy; veja [`http.proxy-cainfo`].
* `CARGO_HTTP_CHECK_REVOKE` --- Desabilita verificações de revogação de certificado TLS; veja [`http.check-revoke`].
* `CARGO_HTTP_SSL_VERSION` --- A versão TLS a ser usada; veja [`http.ssl-version`].
* `CARGO_HTTP_LOW_SPEED_LIMIT` --- O limite de baixa velocidade HTTP; veja [`http.low-speed-limit`].
* `CARGO_HTTP_MULTIPLEXING` --- Se a multiplexação HTTP/2 é usada; veja [`http.multiplexing`].
* `CARGO_HTTP_USER_AGENT` --- O cabeçalho user-agent HTTP; veja [`http.user-agent`].
* `CARGO_INSTALL_ROOT` --- O diretório padrão para [`cargo install`]; veja [`install.root`].
* `CARGO_INSTALL_PROFILE` --- O perfil padrão; veja [`install.profile`].
* `CARGO_NET_RETRY` --- Número de tentativas para repetir erros de rede; veja [`net.retry`].
* `CARGO_NET_GIT_FETCH_WITH_CLI` --- Habilita o uso do executável `git` para buscar repositórios; veja [`net.git-fetch-with-cli`].
* `CARGO_NET_OFFLINE` --- Modo offline; veja [`net.offline`].
* `CARGO_PROFILE_<name>_BUILD_OVERRIDE_<key>` --- Sobrescreve o perfil de scripts de build (`build.rs`); veja [`profile.<name>.build-override`].
* `CARGO_PROFILE_<name>_CODEGEN_UNITS` --- Define as unidades de geração de código; veja [`profile.<name>.codegen-units`].
* `CARGO_PROFILE_<name>_DEBUG` --- Que tipo de informação de depuração incluir; veja [`profile.<name>.debug`].
* `CARGO_PROFILE_<name>_DEBUG_ASSERTIONS` --- Habilita/desabilita asserções de depuração; veja [`profile.<name>.debug-assertions`].
* `CARGO_PROFILE_<name>_INCREMENTAL` --- Habilita/desabilita compilação incremental; veja [`profile.<name>.incremental`].
* `CARGO_PROFILE_<name>_LTO` --- Otimização em tempo de linkagem (*link-time optimization*); veja [`profile.<name>.lto`].
* `CARGO_PROFILE_<name>_OVERFLOW_CHECKS` --- Habilita/desabilita verificações de estouro; veja [`profile.<name>.overflow-checks`].
* `CARGO_PROFILE_<name>_OPT_LEVEL` --- Define o nível de otimização; veja [`profile.<name>.opt-level`].
* `CARGO_PROFILE_<name>_PANIC` --- A estratégia de panic a ser usada; veja [`profile.<name>.panic`].
* `CARGO_PROFILE_<name>_RPATH` --- A opção de linkagem rpath; veja [`profile.<name>.rpath`].
* `CARGO_PROFILE_<name>_SPLIT_DEBUGINFO` --- Controla o comportamento da saída de arquivos de depuração; veja [`profile.<name>.split-debuginfo`].
* `CARGO_PROFILE_<name>_STRIP` --- Controla a remoção (*stripping*) de símbolos e/ou debuginfos; veja [`profile.<name>.strip`].
* `CARGO_REGISTRIES_<name>_CREDENTIAL_PROVIDER` --- Provedor de credenciais para um *registry*; veja [`registries.<name>.credential-provider`].
* `CARGO_REGISTRIES_<name>_INDEX` --- URL do índice de um *registry*; veja [`registries.<name>.index`].
* `CARGO_REGISTRIES_<name>_MIN_PUBLISH_AGE` --- Idade mínima de publicação para *packages* de um *registry*; veja [`registries.<name>.min-publish-age`].
* `CARGO_REGISTRIES_<name>_TOKEN` --- Token de autenticação de um *registry*; veja [`registries.<name>.token`].
* `CARGO_REGISTRIES_CRATES_IO_PROTOCOL` --- O protocolo usado para acessar o [crates.io]; veja [`registries.crates-io.protocol`].
* `CARGO_REGISTRY_CREDENTIAL_PROVIDER` --- Provedor de credenciais para o [crates.io]; veja [`registry.credential-provider`].
* `CARGO_REGISTRY_DEFAULT` --- *Registry* padrão para a flag `--registry`; veja [`registry.default`].
* `CARGO_REGISTRY_GLOBAL_CREDENTIAL_PROVIDERS` --- Provedores de credenciais para *registries* que não possuem um provedor específico definido. Veja [`registry.global-credential-providers`].
* `CARGO_REGISTRY_GLOBAL_MIN_PUBLISH_AGE` --- Idade mínima de publicação padrão para *packages* de *registries*; veja [`registry.global-min-publish-age`].
* `CARGO_REGISTRY_TOKEN` --- Token de autenticação para o [crates.io]; veja [`registry.token`].
* `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE` --- Como versões publicadas recentemente são tratadas durante a resolução de dependências; veja [`resolver.incompatible-publish-age`].
* `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS` --- Como versões incompatíveis do Rust são tratadas durante a resolução de dependências; veja [`resolver.incompatible-rust-versions`].
* `CARGO_RESOLVER_LOCKFILE_PATH` --- O caminho para o arquivo de trava (*lockfile*); veja [`resolver.lockfile-path`].
* `CARGO_TARGET_<tuple>_LINKER` --- O *linker* a ser usado; veja [`target.<tuple>.linker`]. A tupla deve ser [convertida para maiúsculas e underscores](config.md#environment-variables).
* `CARGO_TARGET_<tuple>_RUNNER` --- O executor (*runner*) de executáveis; veja [`target.<tuple>.runner`].
* `CARGO_TARGET_<tuple>_RUSTFLAGS` --- Flags extras do `rustc` para um *target*; veja [`target.<tuple>.rustflags`].
* `CARGO_TARGET_<tuple>_RUSTDOCFLAGS` --- Flags extras do `rustdoc` para um *target*; veja [`target.<tuple>.rustdocflags`].
* `CARGO_TERM_QUIET` --- Modo silencioso; veja [`term.quiet`].
* `CARGO_TERM_VERBOSE` --- A verbosidade padrão do terminal; veja [`term.verbose`].
* `CARGO_TERM_COLOR` --- O modo de cor padrão; veja [`term.color`].
* `CARGO_TERM_HYPERLINKS` --- Se hiperlinks são usados no terminal; veja [`term.hyperlinks`].
* `CARGO_TERM_UNICODE` --- Se a saída do terminal pode usar caracteres Unicode não-ASCII; veja [`term.unicode`].
* `CARGO_TERM_PROGRESS_WHEN` --- O modo padrão de exibição da barra de progresso; veja [`term.progress.when`].
* `CARGO_TERM_PROGRESS_WIDTH` --- A largura padrão da barra de progresso; veja [`term.progress.width`].
* `CARGO_TERM_PROGRESS_TERM_INTEGRATION` --- Se o progresso é reportado ao emulador de terminal; veja [`term.progress.term-integration`].

[`cargo doc`]: ../commands/cargo-doc.md
[`cargo install`]: ../commands/cargo-install.md
[`cargo new`]: ../commands/cargo-new.md
[`cargo rustc`]: ../commands/cargo-rustc.md
[`cargo rustdoc`]: ../commands/cargo-rustdoc.md
[config-env]: config.md#environment-variables
[crates.io]: https://crates.io/
[incremental compilation]: profiles.md#incremental
[`alias`]: config.md#alias
[`build.warnings`]: config.md#buildwarnings
[`build.jobs`]: config.md#buildjobs
[`build.rustc`]: config.md#buildrustc
[`build.rustc-wrapper`]: config.md#buildrustc-wrapper
[`build.rustc-workspace-wrapper`]: config.md#buildrustc-workspace-wrapper
[`build.rustdoc`]: config.md#buildrustdoc
[`build.target`]: config.md#buildtarget
[`build.target-dir`]: config.md#buildtarget-dir
[`build.build-dir`]: config.md#buildbuild-dir
[`build.profile`]: config.md#buildprofile
[`build.rustflags`]: config.md#buildrustflags
[`build.rustdocflags`]: config.md#buildrustdocflags
[`build.incremental`]: config.md#buildincremental
[`build.dep-info-basedir`]: config.md#builddep-info-basedir
[`credential-alias`]: config.md#credential-alias
[`doc.browser`]: config.md#docbrowser
[`cache.auto-clean-frequency`]: config.md#cacheauto-clean-frequency
[`cargo-new.name`]: config.md#cargo-newname
[`cargo-new.email`]: config.md#cargo-newemail
[`cargo-new.vcs`]: config.md#cargo-newvcs
[`future-incompat-report.frequency`]: config.md#future-incompat-reportfrequency
[`http.debug`]: config.md#httpdebug
[`http.proxy`]: config.md#httpproxy
[`http.timeout`]: config.md#httptimeout
[`http.cainfo`]: config.md#httpcainfo
[`http.proxy-cainfo`]: config.md#httpproxy-cainfo
[`http.check-revoke`]: config.md#httpcheck-revoke
[`http.ssl-version`]: config.md#httpssl-version
[`http.low-speed-limit`]: config.md#httplow-speed-limit
[`http.multiplexing`]: config.md#httpmultiplexing
[`http.user-agent`]: config.md#httpuser-agent
[`install.root`]: config.md#installroot
[`install.profile`]: config.md#installprofile
[`net.retry`]: config.md#netretry
[`net.git-fetch-with-cli`]: config.md#netgit-fetch-with-cli
[`net.offline`]: config.md#netoffline
[`profile.<name>.build-override`]: config.md#profilenamebuild-override
[`profile.<name>.codegen-units`]: config.md#profilenamecodegen-units
[`profile.<name>.debug`]: config.md#profilenamedebug
[`profile.<name>.debug-assertions`]: config.md#profilenamedebug-assertions
[`profile.<name>.incremental`]: config.md#profilenameincremental
[`profile.<name>.lto`]: config.md#profilenamelto
[`profile.<name>.overflow-checks`]: config.md#profilenameoverflow-checks
[`profile.<name>.opt-level`]: config.md#profilenameopt-level
[`profile.<name>.panic`]: config.md#profilenamepanic
[`profile.<name>.rpath`]: config.md#profilenamerpath
[`profile.<name>.split-debuginfo`]: config.md#profilenamesplit-debuginfo
[`profile.<name>.strip`]: config.md#profilenamestrip
[`resolver.lockfile-path`]: config.md#resolverlockfile-path
[`resolver.incompatible-rust-versions`]: config.md#resolverincompatible-rust-versions
[`resolver.incompatible-publish-age`]: config.md#resolverincompatible-publish-age
[`registries.<name>.credential-provider`]: config.md#registriesnamecredential-provider
[`registries.<name>.index`]: config.md#registriesnameindex
[`registries.<name>.min-publish-age`]: config.md#registriesnamemin-publish-age
[`registries.<name>.token`]: config.md#registriesnametoken
[`registries.crates-io.protocol`]: config.md#registriescrates-ioprotocol
[`registry.credential-provider`]: config.md#registrycredential-provider
[`registry.default`]: config.md#registrydefault
[`registry.global-credential-providers`]: config.md#registryglobal-credential-providers
[`registry.global-min-publish-age`]: config.md#registryglobal-min-publish-age
[`registry.min-publish-age`]: config.md#registrymin-publish-age
[`registry.token`]: config.md#registrytoken
[`target.<tuple>.linker`]: config.md#targettuplelinker
[`target.<tuple>.runner`]: config.md#targettuplerunner
[`target.<tuple>.rustflags`]: config.md#targettuplerustflags
[`target.<tuple>.rustdocflags`]: config.md#targettuplerustdocflags
[`term.quiet`]: config.md#termquiet
[`term.verbose`]: config.md#termverbose
[`term.color`]: config.md#termcolor
[`term.hyperlinks`]: config.md#termhyperlinks
[`term.unicode`]: config.md#termunicode
[`term.progress.when`]: config.md#termprogresswhen
[`term.progress.width`]: config.md#termprogresswidth
[`term.progress.term-integration`]: config.md#termprogressterm-integration

<a id="environment-variables-cargo-sets-for-crates"></a>
## Variáveis de ambiente que o Cargo define para *crates*

O Cargo expõe essas variáveis de ambiente para o seu *crate* quando ele é compilado.
Note que isso também se aplica ao executar binários com `cargo run` e `cargo test`.
Para obter o valor de qualquer uma dessas variáveis em um programa Rust, faça
isto:

```rust,ignore
let version = env!("CARGO_PKG_VERSION");
```

`version` agora conterá o valor de `CARGO_PKG_VERSION`.

Note que, se um desses valores não for fornecido no manifesto (`Cargo.toml`), a
variável de ambiente correspondente será definida como a string vazia, `""`.

* `CARGO` --- Caminho para o binário `cargo` que está realizando a compilação.
* `CARGO_MANIFEST_DIR` --- O diretório que contém o manifesto (`Cargo.toml`) do seu *package*.
* `CARGO_MANIFEST_PATH` --- O caminho para o manifesto (`Cargo.toml`) do seu *package*.
* `CARGO_PKG_VERSION` --- A versão completa do seu *package*.
* `CARGO_PKG_VERSION_MAJOR` --- A versão *major* do seu *package*.
* `CARGO_PKG_VERSION_MINOR` --- A versão *minor* do seu *package*.
* `CARGO_PKG_VERSION_PATCH` --- A versão *patch* do seu *package*.
* `CARGO_PKG_VERSION_PRE` --- A versão *pre-release* do seu *package*.
* `CARGO_PKG_AUTHORS` --- Lista de autores do manifesto (`Cargo.toml`) do seu *package* separada por dois-pontos.
* `CARGO_PKG_NAME` --- O nome do seu *package*.
* `CARGO_PKG_DESCRIPTION` --- A descrição do manifesto (`Cargo.toml`) do seu *package*.
* `CARGO_PKG_HOMEPAGE` --- A página inicial do manifesto (`Cargo.toml`) do seu *package*.
* `CARGO_PKG_REPOSITORY` --- O repositório do manifesto (`Cargo.toml`) do seu *package*.
* `CARGO_PKG_LICENSE` --- A licença do manifesto (`Cargo.toml`) do seu *package*.
* `CARGO_PKG_LICENSE_FILE` --- O arquivo de licença do manifesto (`Cargo.toml`) do seu *package*.
* `CARGO_PKG_RUST_VERSION` --- A versão do Rust do manifesto (`Cargo.toml`) do seu *package*.
  Note que esta é a versão mínima do Rust suportada pelo *package*, não a
  versão atual do Rust.
* `CARGO_PKG_README` --- Caminho para o arquivo README do seu *package*.
* `CARGO_CRATE_NAME` --- O nome do *crate* que está sendo compilado no momento. É o nome do [alvo do Cargo][Cargo target] com `-` convertido para `_`, como o nome da biblioteca, binário, exemplo, teste de integração ou *benchmark*.
* `CARGO_BIN_NAME` --- O nome do binário que está sendo compilado no momento.
  Definido apenas para [binários][binaries] ou [exemplos][examples] binários. Esse nome não inclui nenhuma
  extensão de arquivo, como `.exe`.
* `OUT_DIR` --- Se o *package* tiver um script de build (`build.rs`), esta variável aponta para a pasta
  onde o script de build deve colocar sua saída. Veja abaixo para mais informações.
  O Cargo não garante que esse diretório esteja vazio, e ele não é limpo
  entre compilações.
* `CARGO_BIN_EXE_<name>` --- O caminho absoluto para o executável de um alvo binário.
  Definido apenas ao compilar um [teste de integração][integration test] ou *benchmark*. Isso pode
  ser usado com a [macro `env`][`env` macro] para encontrar o executável a ser executado para fins de
  teste. `<name>` é o nome do alvo binário, exatamente como está. Por
  exemplo, `CARGO_BIN_EXE_my-program` para um binário chamado `my-program`.
  Os binários são compilados automaticamente quando o teste é compilado, a menos que o binário
  tenha *features* obrigatórias que não estejam habilitadas.
* `CARGO_PRIMARY_PACKAGE` --- Esta variável de ambiente será definida se o
  *package* que está sendo compilado for primário. *Packages* primários são aqueles que o usuário
  selecionou na linha de comando, seja com flags `-p` ou pelos padrões baseados
  no diretório atual e nos membros padrão do *workspace*.
  Essa variável não será definida ao compilar dependências,
  a menos que uma dependência também seja um membro do *workspace* que também foi selecionado na linha de comando.
  Ela só é definida ao compilar o *package* (não ao executar binários ou testes).
* `CARGO_TARGET_TMPDIR` --- Definida apenas ao compilar código de [teste de integração][integration test] ou *benchmark*.
  Este é um caminho para um diretório dentro do diretório `target`
  onde testes de integração ou *benchmarks* são livres para colocar quaisquer dados necessários aos
  testes/*benchmarks*. O Cargo cria inicialmente esse diretório, mas não
  gerencia seu conteúdo de forma alguma; essa é a responsabilidade do código de teste.

[Cargo target]: cargo-targets.md
[binaries]: cargo-targets.md#binaries
[examples]: cargo-targets.md#examples
[integration test]: cargo-targets.md#integration-tests
[`env` macro]: https://doc.rust-lang.org/std/macro.env.html

<a id="dynamic-library-paths"></a>
### Caminhos de bibliotecas dinâmicas

O Cargo também define o caminho de bibliotecas dinâmicas ao compilar e executar binários
com comandos como `cargo run` e `cargo test`. Isso ajuda a localizar
bibliotecas compartilhadas que fazem parte do processo de compilação. O nome da variável depende
da plataforma:

* Windows: `PATH`
* macOS: `DYLD_FALLBACK_LIBRARY_PATH`
* Unix: `LD_LIBRARY_PATH`
* AIX: `LIBPATH`

O valor é estendido a partir do valor existente quando o Cargo inicia. O macOS tem uma
consideração especial: se `DYLD_FALLBACK_LIBRARY_PATH` ainda não estiver
definida, ele adicionará o padrão `$HOME/lib:/usr/local/lib:/usr/lib`.

O Cargo inclui os seguintes caminhos:

* Caminhos de busca incluídos a partir de qualquer script de build (`build.rs`) com a [instrução
  `rustc-link-search`](build-scripts.md#rustc-link-search). Caminhos fora do
  diretório `target` são removidos. É responsabilidade do usuário que executa o
  Cargo configurar adequadamente o ambiente caso bibliotecas adicionais no sistema
  sejam necessárias no caminho de busca.
* O diretório de saída base, como `target/debug`, e o diretório "deps".
  Isso serve principalmente para o suporte a *proc-macros*.
* O caminho da biblioteca sysroot do `rustc`. Isso geralmente não é importante para a maioria
  dos usuários.

<a id="environment-variables-cargo-sets-for-build-scripts"></a>
## Variáveis de ambiente que o Cargo define para scripts de build

O Cargo define várias variáveis de ambiente quando scripts de build (`build.rs`) são executados. Como essas variáveis
ainda não estão definidas quando o script de build é compilado, o exemplo acima usando `env!` não funcionará
e, em vez disso, você precisará recuperar os valores quando o script de build for executado:

```rust,ignore
use std::env;
let out_dir = env::var("OUT_DIR").unwrap();
```

`out_dir` agora conterá o valor de `OUT_DIR`.

* `CARGO` --- Caminho para o binário `cargo` que está realizando a compilação.
* `CARGO_MANIFEST_DIR` --- O diretório que contém o manifesto (`Cargo.toml`) do *package*
  que está sendo compilado (o *package* que contém o script de build). Note também que esse é
  o valor do diretório de trabalho atual do script de build quando ele inicia.
* `CARGO_MANIFEST_PATH` --- O caminho para o manifesto (`Cargo.toml`) do seu *package*.
* `CARGO_MANIFEST_LINKS` --- o valor de `links` do manifesto (`Cargo.toml`).
* `CARGO_MAKEFLAGS` --- Contém parâmetros necessários para a implementação de [jobserver] do Cargo
  para paralelizar subprocessos. Invocações do rustc ou cargo a partir de
  `build.rs` já conseguem ler `CARGO_MAKEFLAGS`, mas o GNU Make exige que as flags
  sejam especificadas diretamente como argumentos ou por meio da variável de ambiente `MAKEFLAGS`.
  Atualmente o Cargo não define a variável `MAKEFLAGS`,
  mas fica a critério dos scripts de build que invocam o GNU Make defini-la com o conteúdo
  de `CARGO_MAKEFLAGS`.
* `CARGO_FEATURE_<name>` --- Para cada *feature* ativada do *package* que está sendo compilado,
  esta variável de ambiente estará presente, onde `<name>` é o nome da
  *feature* em maiúsculas e com `-` traduzido para `_`.
* `CARGO_CFG_<cfg>` --- Para cada [opção de configuração][configuration] do
  *package* que está sendo compilado, esta variável de ambiente conterá o valor da
  configuração, onde `<cfg>` é o nome da configuração em maiúsculas e
  com `-` traduzido para `_`. Configurações booleanas estão presentes se estiverem
  definidas, e ausentes caso contrário. Configurações com múltiplos valores são
  unidas em uma única variável com os valores delimitados por `,`. Isso inclui
  valores embutidos no compilador (que podem ser vistos com `rustc --print=cfg`)
  e valores definidos por scripts de build e flags extras passadas para `rustc` (como
  aquelas definidas em `RUSTFLAGS`). Alguns exemplos do que são essas variáveis:
    * `CARGO_CFG_FEATURE` --- Cada *feature* ativada do *package* que está sendo compilado.
    * `CARGO_CFG_UNIX` --- Definida em [plataformas tipo Unix][unix-like platforms].
    * `CARGO_CFG_WINDOWS` --- Definida em [plataformas tipo Windows][windows-like platforms].
    * `CARGO_CFG_TARGET_FAMILY=unix,wasm` --- A [família do target][target family].
    * `CARGO_CFG_TARGET_OS=macos` --- O [sistema operacional do target][target operating system].
    * `CARGO_CFG_TARGET_ARCH=x86_64` --- A [arquitetura de CPU do target][target architecture].
    * `CARGO_CFG_TARGET_VENDOR=apple` --- O [fornecedor (*vendor*) do target][target vendor].
    * `CARGO_CFG_TARGET_ENV=gnu` --- A ABI do [ambiente do target][target environment].
    * `CARGO_CFG_TARGET_ABI=eabihf` --- A [ABI do target][target ABI].
    * `CARGO_CFG_TARGET_POINTER_WIDTH=64` --- A [largura de ponteiro][pointer width] da CPU.
    * `CARGO_CFG_TARGET_ENDIAN=little` --- A [endianidade do target][target endianness].
    * `CARGO_CFG_TARGET_FEATURE=mmx,sse` --- Lista de [*features* do target][target features] de CPU habilitadas.
  > **Nota:** Diferentes [tuplas de *target*][Target Tuple] possuem conjuntos diferentes de valores `cfg`,
  > portanto variáveis presentes em uma tupla de *target* podem não estar disponíveis na outra.
  >
  > Alguns valores `cfg` como `test` não estão disponíveis.
  <!-- Keep alerts separate -->
  > **Dica:** Para uma API tipada para ler esses valores, considere usar o *crate* [`build-rs`]
  > em vez de analisar variáveis de ambiente manualmente. Note também que
  > as variáveis `CARGO_CFG_*` devem ser usadas em vez da macro `cfg!` ou do atributo `#[cfg]`
  > em scripts de build (`build.rs`), pois eles verificam a plataforma *host*, não o *target*.
* `OUT_DIR` --- a pasta na qual todas as saídas e artefatos intermediários devem
  ser colocados. Essa pasta fica dentro do diretório de build do *package* que está sendo compilado
  e é única para o *package* em questão. O Cargo não limpa nem redefine esse
  diretório entre compilações, e seu conteúdo pode persistir entre recompilações. Scripts de
  build não devem assumir que `OUT_DIR` esteja vazio e são responsáveis por
  gerenciar ou limpar quaisquer arquivos que criarem. Ela é definida durante a execução
  do script de build e a compilação do *crate*, mas **não** está disponível
  em tempo de execução.
* `TARGET` --- a tupla de *target* para a qual está sendo compilado. Código nativo deve ser
  compilado para essa tupla. Veja a descrição de [Tupla de Target][Target Tuple] para mais informações.
* `HOST` --- a tupla de *host* do compilador Rust.
* `NUM_JOBS` --- o paralelismo especificado como paralelismo de nível superior. Isso pode
  ser útil para passar um parâmetro `-j` para um sistema como `make`. Note que deve-se
  ter cuidado ao interpretar esta variável de ambiente. Por motivos históricos,
  ela ainda é fornecida, mas versões recentes do Cargo, por exemplo, não
  precisam executar `make -j` e, em vez disso, podem definir a variável de ambiente `MAKEFLAGS` para o
  conteúdo de `CARGO_MAKEFLAGS` para ativar o uso do [jobserver] do Cargo compatível com GNU Make
  para invocações de sub-make.
* `DEBUG` --- `true` se alguma informação de [`debug`] for gerada e `false` caso contrário.
* `OPT_LEVEL` --- valores da variável [`opt-level`] correspondente para o perfil que está sendo compilado no momento.
* `PROFILE` --- `release` para compilações de lançamento (*release builds*), `debug` para outras compilações. Isso é
  determinado com base em se o [perfil][profile] herda do perfil [`dev`] ou do
  [`release`]. Usar esta variável de ambiente não é recomendado.
  Usar outras variáveis de ambiente como `OPT_LEVEL` fornece uma visão mais correta
  das configurações reais que estão sendo usadas.
* `DEP_<links>_<key>` --- Para mais informações sobre esse conjunto de variáveis de ambiente,
  veja a documentação de scripts de build sobre [`links`][links].
* `RUSTC`, `RUSTDOC` --- o compilador e o gerador de documentação que o Cargo
  resolveu usar, passados para o script de build para que ele também possa usá-los.
* `RUSTC_WRAPPER` --- o wrapper do `rustc`, se houver, que o Cargo está usando. Veja [`build.rustc-wrapper`].
* `RUSTC_WORKSPACE_WRAPPER` --- o wrapper do `rustc`, se houver, que o Cargo está usando
  para membros do *workspace*. Veja [`build.rustc-workspace-wrapper`].
* `RUSTC_LINKER` --- O caminho para o binário do *linker* que o Cargo resolveu usar
  para o *target* atual, se especificado. O *linker* pode ser alterado editando
  `.cargo/config.toml`; veja a documentação sobre [configuração do Cargo][cargo-config]
  para mais informações.
* `CARGO_ENCODED_RUSTFLAGS` --- flags extras com as quais o Cargo invoca `rustc`,
  separadas por um caractere `0x1f` (ASCII Unit Separator). Veja
  [`build.rustflags`]. Note que, desde o Rust 1.55, `RUSTFLAGS` é removida do
  ambiente; scripts devem usar `CARGO_ENCODED_RUSTFLAGS` em vez disso.
* `CARGO_PKG_<var>` --- As variáveis de informação do *package*, com os mesmos nomes e valores que são [fornecidos durante a compilação do *crate*][variables set for crates].
* `CARGO_TRIM_PATHS_SCOPE` --- O valor da opção de perfil [`trim-paths`].
  Se o script de build introduzir caminhos absolutos em artefatos compilados (como ao invocar um compilador),
  o usuário pode solicitar que eles sejam sanitizados em diferentes tipos de artefatos.
  Caminhos comuns que exigem sanitização incluem `OUT_DIR`, `CARGO_MANIFEST_DIR` e `CARGO_MANIFEST_PATH`,
  além de qualquer outro introduzido pelo script de build, como diretórios de *include*.
  > **Nota:** Para compatibilidade futura,
  > scripts de build devem aceitar uma lista de escopos separada por vírgulas.
* `CARGO_TRIM_PATHS_REMAP` --- Os pares de remapeamento de caminho `<from>=<to>` que o Cargo passa para o compilador,
  unidos pelo separador de caminho da plataforma.
  Vazia quando `trim-paths` é `"none"`.
  Scripts de build podem encaminhar esses mapeamentos para compiladores C/C++ e outras ferramentas,
  por exemplo via `-ffile-prefix-map` do `cc`,
  para sanitizar caminhos de forma consistente com o restante da compilação.

[`tracing`]: https://docs.rs/tracing
[debug logging]: https://doc.crates.io/contrib/implementation/debugging.html#logging
[unix-like platforms]: https://doc.rust-lang.org/reference/conditional-compilation.html#unix-and-windows
[windows-like platforms]: https://doc.rust-lang.org/reference/conditional-compilation.html#unix-and-windows
[target family]: https://doc.rust-lang.org/reference/conditional-compilation.html#target_family
[target operating system]: https://doc.rust-lang.org/reference/conditional-compilation.html#target_os
[target architecture]: https://doc.rust-lang.org/reference/conditional-compilation.html#target_arch
[target vendor]: https://doc.rust-lang.org/reference/conditional-compilation.html#target_vendor
[target environment]: https://doc.rust-lang.org/reference/conditional-compilation.html#target_env
[target ABI]: https://doc.rust-lang.org/reference/conditional-compilation.html#target_abi
[pointer width]: https://doc.rust-lang.org/reference/conditional-compilation.html#target_pointer_width
[target endianness]: https://doc.rust-lang.org/reference/conditional-compilation.html#target_endian
[target features]: https://doc.rust-lang.org/reference/conditional-compilation.html#target_feature
[links]: build-scripts.md#the-links-manifest-key
[configuration]: https://doc.rust-lang.org/reference/conditional-compilation.html
[jobserver]: https://www.gnu.org/software/make/manual/html_node/Job-Slots.html
[cargo-config]: config.md
[Target Tuple]: ../appendix/glossary.md#target
[variables set for crates]: #environment-variables-cargo-sets-for-crates
[profile]: profiles.md
[`dev`]: profiles.md#dev
[`release`]: profiles.md#release
[`debug`]: profiles.md#debug
[`opt-level`]: profiles.md#opt-level
[`trim-paths`]: profiles.md#trim-paths
[`build-rs`]: https://crates.io/crates/build-rs

<a id="environment-variables-cargo-sets-for-cargo-test"></a>
## Variáveis de ambiente que o Cargo define para `cargo test`

O Cargo define várias variáveis de ambiente quando os testes são executados.
Você pode recuperar os valores quando os testes forem executados:

```rust,ignore
use std::env;
let out_dir = env::var("CARGO_BIN_EXE_foo").unwrap();
```

* `CARGO_BIN_EXE_<name>` --- O caminho absoluto para o executável de um alvo binário.
  Isso só é definido ao executar um [teste de integração][integration test] ou *benchmark*.
  `<name>` é o nome do alvo binário, exatamente como está. Por
  exemplo, `CARGO_BIN_EXE_my-program` para um binário chamado `my-program`.
  Os binários são compilados automaticamente quando o teste é compilado, a menos que o binário
  tenha *features* obrigatórias que não estejam habilitadas.

<a id="environment-variables-cargo-sets-for-3rd-party-subcommands"></a>
## Variáveis de ambiente que o Cargo define para subcomandos de terceiros

O Cargo expõe estas variáveis de ambiente para subcomandos de terceiros
(ou seja, programas chamados `cargo-foobar` colocados em `$PATH`):

* `CARGO` --- Caminho para o binário `cargo` que está realizando a compilação.
* `CARGO_MAKEFLAGS` --- Contém parâmetros necessários para a implementação de [jobserver] do Cargo
  para paralelizar subprocessos.
  Isso é definido apenas quando o Cargo detecta a existência de um jobserver.

Para obter informações estendidas sobre o seu ambiente, você pode executar `cargo metadata`.
