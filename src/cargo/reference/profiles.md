<a id="profiles"></a>
# Perfis

Os perfis fornecem uma maneira de alterar as configurações do compilador, influenciando aspectos como
otimizações e símbolos de depuração.

O Cargo tem 4 perfis embutidos: `dev`, `release`, `test` e `bench`. O
perfil é escolhido automaticamente com base no comando que está sendo executado se nenhum
perfil for especificado na linha de comando. Além dos perfis embutidos,
perfis personalizados definidos pelo usuário também podem ser especificados.

As configurações de perfil podem ser alteradas em [`Cargo.toml`](manifest.md) com a
tabela `[profile]`. Dentro de cada perfil nomeado, configurações individuais podem ser alteradas
com pares chave/valor como este:

```toml
[profile.dev]
opt-level = 1               # Usa otimizações um pouco melhores.
overflow-checks = false     # Desabilita verificações de estouro de inteiro.
```

O Cargo só observa as configurações de perfil no manifesto (`Cargo.toml`) na
raiz do *workspace*. Configurações de perfil definidas em dependências serão
ignoradas.

Além disso, perfis podem ser sobrescritos a partir de uma definição de [configuração][config].
Especificar um perfil em um arquivo de configuração ou variável de ambiente sobrescreverá
as configurações do `Cargo.toml`.

[config]: config.md

<a id="profile-settings"></a>
## Configurações de perfil

A seguir está uma lista de configurações que podem ser controladas em um perfil.

### opt-level

A configuração `opt-level` controla a [flag `-C opt-level`][`-C opt-level` flag], que define o nível
de otimização. Níveis de otimização mais altos podem produzir código mais rápido em tempo de execução às
custas de tempos de compilação mais longos. Níveis mais altos também podem alterar e
reorganizar o código compilado, o que pode dificultar o uso com um depurador.

As opções válidas são:

* `0`: sem otimizações
* `1`: otimizações básicas
* `2`: algumas otimizações
* `3`: todas as otimizações
* `"s"`: otimizar para tamanho do binário
* `"z"`: otimizar para tamanho do binário, mas também desabilitar a vetorização de loops.

Recomenda-se experimentar diferentes níveis para encontrar o equilíbrio
certo para o seu projeto. Pode haver resultados surpreendentes, como o nível `3`
ser mais lento que o `2`, ou os níveis `"s"` e `"z"` não serem necessariamente
menores. Você também pode querer reavaliar suas configurações ao longo do tempo, à medida que versões
mais novas do `rustc` mudam o comportamento de otimização.

Consulte também [Otimização Guiada por Perfil][Profile Guided Optimization] para técnicas de otimização
mais avançadas.

[`-C opt-level` flag]: https://doc.rust-lang.org/rustc/codegen-options/index.html#opt-level
[Profile Guided Optimization]: https://doc.rust-lang.org/rustc/profile-guided-optimization.html

### debug

A configuração `debug` controla a [flag `-C debuginfo`][`-C debuginfo` flag], que define a
quantidade de informações de depuração incluídas no binário compilado.

As opções válidas são:

* `0`, `false` ou `"none"`: nenhuma informação de depuração, padrão para [`release`](#release)
* `"line-directives-only"`: apenas diretivas de informação de linha. Para os alvos (*targets*) nvptx*, isso habilita [perfilamento (*profiling*)][profiling]. Para outros casos de uso, `line-tables-only` é a escolha melhor e mais compatível.
* `"line-tables-only"`: apenas tabelas de linha. Gera a quantidade mínima de informações de depuração para *backtraces* com informações de nome de arquivo/número de linha, mas nada além disso, ou seja, sem informações de variáveis ou parâmetros de função.
* `1` ou `"limited"`: informações de depuração sem informações em nível de tipo ou variável. Gera informações em nível de módulo mais detalhadas do que `line-tables-only`.
* `2`, `true` ou `"full"`: informações de depuração completas, padrão para [`dev`](#dev)

Para mais informações sobre o que cada opção faz, consulte a documentação do `rustc` sobre [debuginfo].

Você também pode querer configurar a opção [`split-debuginfo`](#split-debuginfo)
dependendo das suas necessidades.

> **MSRV:** 1.71 é necessária para `none`, `limited`, `full`, `line-directives-only` e `line-tables-only`

[`-C debuginfo` flag]: https://doc.rust-lang.org/rustc/codegen-options/index.html#debuginfo
[debuginfo]: https://doc.rust-lang.org/rustc/codegen-options/index.html#debuginfo
[profiling]: https://reviews.llvm.org/D46061

### split-debuginfo

A configuração `split-debuginfo` controla a [flag `-C split-debuginfo`][`-C split-debuginfo` flag], que
define se as informações de depuração, quando geradas, são colocadas no
próprio executável ou adjacentes a ele.

Esta opção é uma string e os valores aceitos são os mesmos que [o
compilador aceita][`-C split-debuginfo` flag]. O valor padrão para esta opção
é `unpacked` no macOS para perfis que, de outra forma, têm informações de depuração
habilitadas. Caso contrário, o padrão para esta opção é
[documentado no rustc][`-C split-debuginfo` flag] e é específico da plataforma. Algumas opções estão
disponíveis apenas no [canal *nightly*][nightly channel]. O padrão do Cargo pode mudar no futuro
assim que mais testes forem realizados e o suporte para DWARF for estabilizado.

Esteja ciente de que o Cargo e o rustc têm padrões diferentes para esta opção. Esta
opção existe para permitir que o Cargo experimente diferentes combinações de flags,
oferecendo assim uma melhor experiência de depuração e desenvolvimento.

[nightly channel]: ../../appendix-07-nightly-rust.html
[`-C split-debuginfo` flag]: https://doc.rust-lang.org/rustc/codegen-options/index.html#split-debuginfo

### strip

A opção `strip` controla a [flag `-C strip`][`-C strip` flag], que instrui o rustc a
remover símbolos ou debuginfo de um binário. Isso pode ser habilitado da seguinte forma:

```toml
[package]
# ...

[profile.release]
strip = "debuginfo"
```

Os valores de string possíveis de `strip` são `"none"`, `"debuginfo"` e `"symbols"`.
O padrão é `"none"`.

Você também pode configurar esta opção com os valores booleanos `true` ou `false`.
`strip = true` é equivalente a `strip = "symbols"`. `strip = false` é
equivalente a `strip = "none"` e desabilita `strip` completamente.

[`-C strip` flag]: https://doc.rust-lang.org/rustc/codegen-options/index.html#strip

### debug-assertions

A configuração `debug-assertions` controla a [flag `-C debug-assertions`][`-C debug-assertions` flag], que
ativa ou desativa a [compilação condicional][conditional compilation] `cfg(debug_assertions)`. As asserções de
depuração têm como objetivo incluir validação em tempo de execução que fica disponível apenas
em compilações de depuração/desenvolvimento. Essas validações podem ser coisas caras demais ou
indesejáveis em uma compilação de lançamento (*release build*). As asserções de depuração habilitam a
[macro `debug_assert!`][`debug_assert!` macro] na biblioteca padrão.

As opções válidas são:

* `true`: habilitado
* `false`: desabilitado

[`-C debug-assertions` flag]: https://doc.rust-lang.org/rustc/codegen-options/index.html#debug-assertions
[conditional compilation]: https://doc.rust-lang.org/reference/conditional-compilation.html#debug_assertions
[`debug_assert!` macro]: https://doc.rust-lang.org/std/macro.debug_assert.html

### overflow-checks

A configuração `overflow-checks` controla a [flag `-C overflow-checks`][`-C overflow-checks` flag], que
define o comportamento do [estouro de inteiro em tempo de execução][runtime integer overflow]. Quando `overflow-checks`
estão habilitadas, ocorrerá um panic em caso de estouro.

As opções válidas são:

* `true`: habilitado
* `false`: desabilitado

[`-C overflow-checks` flag]: https://doc.rust-lang.org/rustc/codegen-options/index.html#overflow-checks
[runtime integer overflow]: https://doc.rust-lang.org/reference/expressions/operator-expr.html#overflow

### lto

A configuração `lto` controla as opções [`-C lto`], [`-C linker-plugin-lto`] e
[`-C embed-bitcode`] do `rustc`, que gerenciam as [otimizações em tempo de linkagem][link time optimizations] do LLVM.
LTO pode produzir código melhor otimizado, usando análise do programa inteiro, ao custo
de um tempo de linkagem mais longo.

As opções válidas são:

* `true` ou `"fat"`: Realiza LTO "fat", que tenta realizar
  otimizações em todos os *crates* dentro do grafo de dependências.
* `"thin"`: Realiza [LTO "thin"]["thin" LTO]. Isso é semelhante ao "fat", mas leva
  substancialmente menos tempo para executar enquanto ainda alcança ganhos de desempenho
  semelhantes ao "fat".
* `false`: Realiza "thin local LTO", que realiza LTO "thin" apenas no *crate*
  local entre suas [unidades de geração de código](#codegen-units). Nenhum LTO é realizado
  se `codegen-units` for 1 ou [opt-level](#opt-level) for 0.
* `"off"`: Desabilita LTO.

Consulte o [capítulo sobre linker-plugin-lto][linker-plugin-lto chapter] se tiver interesse em LTO entre linguagens diferentes.
Isso ainda não é suportado nativamente no Cargo, mas pode ser feito via
`RUSTFLAGS`.

[`-C lto`]: https://doc.rust-lang.org/rustc/codegen-options/index.html#lto
[link time optimizations]: https://llvm.org/docs/LinkTimeOptimization.html
[`-C linker-plugin-lto`]: https://doc.rust-lang.org/rustc/codegen-options/index.html#linker-plugin-lto
[`-C embed-bitcode`]: https://doc.rust-lang.org/rustc/codegen-options/index.html#embed-bitcode
[linker-plugin-lto chapter]: https://doc.rust-lang.org/rustc/linker-plugin-lto.html
["thin" LTO]: http://blog.llvm.org/2016/06/thinlto-scalable-and-incremental-lto.html

### panic

A configuração `panic` controla a [flag `-C panic`][`-C panic` flag], que define qual estratégia
de panic usar.

As opções válidas são:

* `"unwind"`: Desenrola (*unwind*) a pilha ao ocorrer um panic.
* `"abort"`: Encerra o processo ao ocorrer um panic.

Quando definida como `"unwind"`, o valor real depende do padrão da plataforma
de destino (*target*). Por exemplo, a plataforma NVPTX não suporta *unwinding*, portanto sempre
usa `"abort"`.

Testes, *benchmarks*, scripts de build (`build.rs`) e *proc macros* ignoram a configuração `panic`.
O executor de testes do `rustc` atualmente exige o comportamento `unwind`. Veja a
flag instável [`panic-abort-tests`], que habilita o comportamento `abort`.

Além disso, ao usar a estratégia `abort` e compilar um teste, todas as
dependências também serão forçadas a compilar com a estratégia `unwind`.

[`-C panic` flag]: https://doc.rust-lang.org/rustc/codegen-options/index.html#panic
[`panic-abort-tests`]: unstable.md#panic-abort-tests

### incremental

A configuração `incremental` controla a [flag `-C incremental`][`-C incremental` flag], que define
se a compilação incremental está habilitada ou não. A compilação incremental
faz com que o `rustc` salve informações adicionais em disco que serão reutilizadas
ao recompilar o *crate*, melhorando os tempos de recompilação. As informações
adicionais são armazenadas no diretório `target`.

As opções válidas são:

* `true`: habilitado
* `false`: desabilitado

A compilação incremental é usada apenas para membros do *workspace* e dependências
de caminho ("path").

O valor incremental pode ser sobrescrito globalmente com a [variável de ambiente][environment variable] `CARGO_INCREMENTAL`
ou com a variável de configuração [`build.incremental`].

[`-C incremental` flag]: https://doc.rust-lang.org/rustc/codegen-options/index.html#incremental
[environment variable]: environment-variables.md
[`build.incremental`]: config.md#buildincremental

### codegen-units

A configuração `codegen-units` controla a [flag `-C codegen-units`][`-C codegen-units` flag], que
define em quantas "unidades de geração de código" um *crate* será dividido. Mais
unidades de geração de código permitem que mais partes de um *crate* sejam processadas em paralelo,
possivelmente reduzindo o tempo de compilação, mas podem produzir código mais lento.

Esta opção recebe um inteiro maior que 0.

O padrão é 256 para compilações [incrementais](#incremental) e 16 para
compilações não incrementais.

[`-C codegen-units` flag]: https://doc.rust-lang.org/rustc/codegen-options/index.html#codegen-units

### rpath

A configuração `rpath` controla a [flag `-C rpath`][`-C rpath` flag], que define
se o [`rpath`] está habilitado ou não.

[`-C rpath` flag]: https://doc.rust-lang.org/rustc/codegen-options/index.html#rpath
[`rpath`]: https://en.wikipedia.org/wiki/Rpath

### trim-paths

A opção `trim-paths` controla o escopo da sanitização de caminhos nas saídas de compilação.
Os caminhos são sanitizados de acordo com estas [regras de remapeamento][remapping rules].

As opções válidas são:

- `"none"` --- desabilita a sanitização de caminhos.
- `"object"` --- sanitiza caminhos embutidos em executáveis e bibliotecas compiladas.
  Útil para melhorar a reprodutibilidade de artefatos
  com menor impacto no desenvolvimento local.
- `"all"` --- sanitiza caminhos em todos os locais suportados.
  Útil para compilações herméticas ou remotas que precisam que artefatos e diagnósticos
  sejam independentes do ambiente de compilação.

> **Aviso:** A opção `"all"` remapeia os diagnósticos do compilador,
> incluindo [mensagens JSON do compilador](external-tools.md#json-messages).
> Alguns caminhos remapeados podem não corresponder a arquivos no sistema de arquivos local,
> o que pode afetar editores e outras ferramentas que consomem a saída de diagnóstico.

Para detalhes sobre cada escopo,
consulte a documentação de [`--remap-path-scope`] do rustc.

Por padrão, `trim-paths` é `"none"` e a sanitização de caminhos fica desabilitada para todos os perfis.
Você pode habilitá-la especificando esta opção no `Cargo.toml`:

```toml
[profile.dev]
trim-paths = "all"

[profile.release]
trim-paths = "object"
```

[`--remap-path-scope`]: https://doc.rust-lang.org/rustc/remap-source-paths.html#--remap-path-scope
[remapping rules]: #remapping-rules

<a id="remapping-rules"></a>
#### Regras de remapeamento

Os prefixos exatos de caminho remapeados não são especificados e podem mudar entre versões do Cargo.
Ferramentas que mapeiam caminhos embutidos em artefatos de volta para os códigos-fonte locais
devem consumir [arquivos de desremapeamento][unremap files] em vez de interpretar esses prefixos.

[unremap files]: #unremap-files

Se `trim-paths` não for `"none"`,
os seguintes caminhos serão sanitizados caso apareçam em um escopo selecionado:

1. O caminho para os arquivos-fonte da biblioteca padrão e da *core* (sysroot) começará com `/rustc/<rustc commit hash>`,
   por exemplo `/home/username/.rustup/toolchains/nightly-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/result.rs` ->
   `/rustc/fe72845f7bb6a77b9e671e6a4f32fe714962cec4/library/core/src/result.rs`
2. O caminho para um *package* local dentro do *workspace* começará com `.`,
   que substitui a raiz do *workspace*,
   por exemplo `/home/username/crate/src/lib.rs` -> `./src/lib.rs`.
   Isso também abrange dependências de caminho localizadas dentro do diretório do *workspace*.
3. O caminho para uma dependência de *registry* começará com `/cargo/registry/<registry id>`,
   que substitui o diretório de extração do *registry*,
   por exemplo `/home/username/.cargo/registry/src/index.crates.io-6f17d22d3f0a95d1/foo-0.1.0/src/lib.rs` ->
   `/cargo/registry/6f17d22d3f0a95d1/foo-0.1.0/src/lib.rs`.
4. O caminho para uma dependência git começará com `/cargo/git/<git source id>/<revision>`,
   que substitui o diretório de checkout.
   `<revision>` é um prefixo do ID de commit resolvido registrado no arquivo de trava (*lockfile*).
5. O caminho para uma dependência de caminho fora do *workspace* será substituído por
   `/cargo/deps/<package name>-<package version>`.
6. O caminho para dentro do diretório de build, por exemplo arquivos-fonte gerados em `OUT_DIR`,
   começará com `/cargo/build-dir`.

`<registry id>` e `<git source id>` são hashes opacos e estáveis da origem da dependência.

Cópias em *vendor* de dependências de *registry* ou git
(via [substituição de fonte](source-replacement.md))
são sanitizadas pela localização de seus arquivos,
como caminhos de *workspace* quando estão dentro do diretório do *workspace*,
ou como dependências de caminho caso contrário.

<a id="unremap-files"></a>
#### Arquivos de desremapeamento

Quando o escopo `object` está ativo e `debuginfo` está habilitado,
o Cargo grava um arquivo de desremapeamento ao lado de cada artefato final.
O arquivo tem como objetivo ajudar depuradores a substituir caminhos sanitizados de volta para caminhos locais,
por exemplo, via `set substitute-path` do GDB ou `target.source-map` do LLDB.

A *toolchain* Rust fornece os wrappers `rust-gdb` e `rust-lldb`,
que carregam arquivos de desremapeamento por padrão.
Para desabilitar esse comportamento,
defina `RUST_GDB_TRIM_PATHS=0` ou `RUST_LLDB_TRIM_PATHS=0`, respectivamente.

O nome do arquivo de desremapeamento termina com `.trim-paths.json`.
Por exemplo,
seu executável `my-app` viria acompanhado de um arquivo de desremapeamento chamado
`my-app.trim-paths.json` ao lado dele.

O arquivo de desremapeamento está no formato JSON:

* `v` carrega a versão do formato.
* `rust_version` e `workspace_root` são metadados em nível de arquivo,
  a saber, a versão da *toolchain* e a raiz do *workspace*.
* `remaps` é um array de registros.
  Cada registro mapeia um prefixo de caminho sanitizado no artefato
  (`from`) de volta para o caminho local que ele substituiu (`to`),
  ordenado pelo prefixo `from`.
  Note que isso segue a direção de substituição do depurador,
  que é o inverso de `--remap-path-prefix`.

Um exemplo do arquivo de desremapeamento:

```json
{
  "v": 1,
  "rust_version": "1.96.0-nightly",
  "workspace_root": "/home/me/app",
  "remaps": [
    { "from": ".", "to": "/home/me/app" },
    { "from": "/cargo/build-dir", "to": "/home/me/app/target" },
    { "from": "/cargo/registry/6f17d22d3f0a95d1", "to": "/home/me/.cargo/registry/src/index.crates.io-6f17d22d3f0a95d1" },
    { "from": "/rustc/abc123", "to": "/home/me/.rustup/toolchains/nightly/lib/rustlib/src/rust" }
  ]
}
```

Como ele se destina a ser um auxílio de depuração,
inclui caminhos absolutos do seu sistema,
portanto não há garantia de privacidade do artefato.
Você pode querer excluir arquivos `*.trim-paths.json` ao distribuir artefatos.

<a id="limitations"></a>
#### Limitações

`trim-paths` oferece suporte ao remapeamento de prefixos de caminhos-fonte com base em melhor esforço.
Os *linkers* podem adicionar caminhos que o rustc não consegue remapear.
Consulte [a seção de limitações][remap-limitation] na documentação do rustc para saber mais.

Por exemplo, no macOS,
os *linkers* geram entradas OSO contendo caminhos absolutos para arquivos-objeto
quando `debuginfo` está habilitado.
As seguintes configurações de perfil mantêm esses caminhos fora do executável
enquanto preservam o `debuginfo` em um pacote dSYM separado:

```toml
[profile.release]
debug = true
trim-paths = "object"
split-debuginfo = "packed"
strip = "debuginfo"
```

O pacote dSYM pode ser usado para depuração,
mas ele ainda contém caminhos absolutos.

[remap-limitation]: https://doc.rust-lang.org/rustc/remap-source-paths.html#caveats-and-limitations

<a id="default-profiles"></a>
## Perfis padrão

### dev

O perfil `dev` é usado para o desenvolvimento normal. Ele é o
padrão para comandos de compilação como [`cargo build`], e é usado para `cargo install --profile dev`.

As configurações padrão para o perfil `dev` são:

```toml
[profile.dev]
opt-level = 0
debug = true
split-debuginfo = '...'  # Específico da plataforma.
strip = "none"
debug-assertions = true
overflow-checks = true
lto = false
panic = 'unwind'
incremental = true
codegen-units = 256
rpath = false
trim-paths = "none"
```

### debug {#debug-profile}

O perfil `debug` é usado para criar binários para executar com um depurador. Ele é usado com `cargo build --profile debug` e `cargo install --debug`.

As configurações padrão para o perfil `debug` são:

```toml
[profile.debug]
inherits = "dev"
debug = true
```

### release

O perfil `release` destina-se a artefatos otimizados usados para lançamentos
e em produção. Esse perfil é usado quando a flag `--release` é utilizada, e
é o padrão para [`cargo install`].

As configurações padrão para o perfil `release` são:

```toml
[profile.release]
opt-level = 3
debug = false
split-debuginfo = '...'  # Específico da plataforma.
strip = "none"
debug-assertions = false
overflow-checks = false
lto = false
panic = 'unwind'
incremental = false
codegen-units = 16
rpath = false
trim-paths = "none"
```

### test

O perfil `test` é o perfil padrão usado pelo [`cargo test`].

As configurações padrão para o perfil `test` são:

```toml
[profile.test]
inherits = "dev"
```

### bench

O perfil `bench` é o perfil padrão usado pelo [`cargo bench`].

As configurações padrão para o perfil `bench` são:

```toml
[profile.bench]
inherits = "release"
```

<a id="build-dependencies"></a>
### Dependências de Build

Para compilar rapidamente, todos os perfis, por padrão, não otimizam
dependências de build (scripts de build (`build.rs`), *proc macros* e suas dependências) e evitam
computar informações de depuração quando uma dependência de build não é usada como dependência de
tempo de execução. As configurações padrão para sobrescritas de build são:

```toml
[profile.dev.build-override]
opt-level = 0
codegen-units = 256
debug = false # quando possível

[profile.release.build-override]
opt-level = 0
codegen-units = 256
```

No entanto, se ocorrerem erros durante a execução de dependências de build, ativar as informações
de depuração completas melhorará os *backtraces* e a depurabilidade quando necessário:

```toml
debug = true
```

Caso contrário, as dependências de build herdam as configurações do perfil ativo em uso, conforme
descrito em [Seleção de perfil](#profile-selection).

<a id="custom-profiles"></a>
## Perfis personalizados

Além dos perfis embutidos, perfis personalizados adicionais podem ser
definidos. Eles podem ser úteis para configurar múltiplos fluxos de trabalho e modos
de compilação. Ao definir um perfil personalizado, você deve especificar a chave `inherits` para
indicar de qual perfil o perfil personalizado herda as configurações quando a
configuração não for especificada.

Por exemplo, digamos que você queira comparar uma compilação de lançamento (*release*) normal com uma
compilação de lançamento com otimizações [LTO](#lto); você pode especificar algo como
o seguinte no `Cargo.toml`:

```toml
[profile.release-lto]
inherits = "release"
lto = true
```

A flag `--profile` pode então ser usada para escolher esse perfil personalizado:

```console
cargo build --profile release-lto
```

A saída de cada perfil será colocada em um diretório com o mesmo nome
do perfil no [diretório `target`][`target` directory]. Como no exemplo acima, a
saída iria para o diretório `target/release-lto`.

[`target` directory]: build-cache.md

<a id="profile-selection"></a>
## Seleção de perfil

O perfil usado depende do comando, das flags de linha de comando como
`--release` ou `--profile` e do *package* (no caso de
[sobrescritas](#overrides)). O perfil padrão se nenhum for especificado é:

| Comando | Perfil Padrão |
|---------|---------------|
| [`cargo run`], [`cargo build`],<br>[`cargo check`], [`cargo rustc`] | [perfil `dev`](#dev) |
| [`cargo test`] | [perfil `test`](#test) |
| [`cargo bench`] | [perfil `bench`](#bench) |
| [`cargo install`] | [perfil `release`](#release) |

Você pode mudar para um perfil diferente usando a opção `--profile=NAME`, que usará o perfil informado.
A flag `--release` é equivalente a `--profile=release`.

O perfil selecionado aplica-se a todos os alvos (*targets*) do Cargo,
incluindo [biblioteca](./cargo-targets.md#library),
[binário](./cargo-targets.md#binaries),
[exemplo](./cargo-targets.md#examples),
[teste](./cargo-targets.md#tests)
e [benchmark](./cargo-targets.md#benchmarks).

O perfil para *packages* específicos pode ser especificado com
[sobrescritas](#overrides), descritas abaixo.

[`cargo bench`]: ../commands/cargo-bench.md
[`cargo build`]: ../commands/cargo-build.md
[`cargo check`]: ../commands/cargo-check.md
[`cargo install`]: ../commands/cargo-install.md
[`cargo run`]: ../commands/cargo-run.md
[`cargo rustc`]: ../commands/cargo-rustc.md
[`cargo test`]: ../commands/cargo-test.md

<a id="overrides"></a>
## Sobrescritas

As configurações de perfil podem ser sobrescritas para *packages* específicos e *crates* de tempo
de build. Para sobrescrever as configurações de um *package* específico, use a tabela `package`
para alterar as configurações do *package* nomeado:

```toml
# O package `foo` usará a flag -Copt-level=3.
[profile.dev.package.foo]
opt-level = 3
```

O nome do *package* é na verdade uma [Especificação de ID de Package](pkgid-spec.md) (*Package ID Spec*), então você pode
direcionar versões individuais de um *package* com uma sintaxe como
`[profile.dev.package."foo:2.1.0"]`.

Para sobrescrever as configurações para todas as dependências (mas não para membros do *workspace*),
use o nome de *package* `"*"`:

```toml
# Define o padrão para as dependências.
[profile.dev.package."*"]
opt-level = 2
```

Para sobrescrever as configurações para scripts de build (`build.rs`), *proc macros* e suas
dependências, use a tabela `build-override`:

```toml
# Define as configurações para scripts de build e proc-macros.
[profile.dev.build-override]
opt-level = 3
```

> **Nota:** Quando uma dependência é tanto uma dependência normal quanto uma dependência de build,
> o Cargo tentará compilá-la apenas uma vez quando `--target` não for especificado. Ao
> usar `build-override`, a dependência pode precisar ser compilada duas vezes, uma como
> dependência normal e outra com as configurações de build sobrescritas. Isso pode
> aumentar os tempos de compilação iniciais.

A precedência para qual valor é usado segue a ordem abaixo (a primeira
correspondência vence):

1. `[profile.dev.package.name]` --- Um *package* nomeado.
2. `[profile.dev.package."*"]` --- Para qualquer membro que não seja do *workspace*.
3. `[profile.dev.build-override]` --- Apenas para scripts de build (`build.rs`), *proc macros* e
   suas dependências.
4. `[profile.dev]` --- Configurações no `Cargo.toml`.
5. Valores padrão embutidos no Cargo.

Sobrescritas não podem especificar as configurações `panic`, `lto` ou `rpath`.

<a id="overrides-and-generics"></a>
### Sobrescritas e genéricos

O local onde código genérico é instanciado influencia as
configurações de otimização usadas para esse código genérico. Isso pode causar interações
sutis ao usar sobrescritas de perfil para alterar o nível de otimização de
um *crate* específico. Se você tentar aumentar o nível de otimização de uma
dependência que define funções genéricas, essas funções genéricas podem não ser
otimizadas quando usadas no seu *crate* local. Isso ocorre porque o código pode ser
gerado no *crate* onde é instanciado e, portanto, pode usar as
configurações de otimização daquele *crate*.

Por exemplo, [nalgebra] é uma biblioteca que define vetores e matrizes fazendo
uso intenso de parâmetros genéricos. Se o seu código local define tipos concretos de nalgebra
como `Vector4<f64>` e usa seus métodos, o código correspondente de nalgebra
será instanciado e compilado dentro do seu *crate*. Assim, se você tentar
aumentar o nível de otimização de `nalgebra` usando uma sobrescrita de perfil, isso pode
não resultar em desempenho mais rápido.

Complicando ainda mais a questão, o `rustc` possui algumas otimizações em que
tenta compartilhar genéricos monomorfizados entre *crates*. Se o `opt-level` for 2
ou 3, então um *crate* não usará genéricos monomorfizados de outros *crates*, nem
exportará itens monomorfizados definidos localmente para serem compartilhados com outros
*crates*. Ao experimentar otimizar dependências para desenvolvimento,
considere testar o `opt-level` 1, que aplicará algumas otimizações enquanto ainda
permite o compartilhamento de itens monomorfizados.

[nalgebra]: https://crates.io/crates/nalgebra
