<a id="unstable-features"></a>
# Recursos Instáveis

*Features* experimentais do Cargo estão disponíveis apenas no [canal *nightly*][nightly channel]. Você
é incentivado a experimentar essas *features* para ver se elas atendem às suas
necessidades e se há algum problema ou erro. Confira as issues de acompanhamento (*tracking
issues*) listadas abaixo para mais informações sobre a *feature* e clique no botão de inscrever-se
(*subscribe*) no GitHub se quiser receber atualizações futuras.

Após algum tempo, se a *feature* não apresentar grandes problemas, ela
pode ser [estabilizada][stabilized], o que a tornará disponível na versão estável assim que o lançamento
*nightly* atual chegar ao canal estável (entre 6 e 12 semanas).

Existem três maneiras diferentes de habilitar *features* instáveis com base em
como a *feature* funciona:

* Nova sintaxe no `Cargo.toml` exige uma chave `cargo-features` no topo do
  `Cargo.toml`, antes de quaisquer tabelas. Por exemplo:

  ```toml
  # Isso especifica quais novas features de Cargo.toml estão habilitadas.
  cargo-features = ["test-dummy-unstable"]

  [package]
  name = "my-package"
  version = "0.1.0"
  im-a-teapot = true  # Esta é uma nova opção habilitada por test-dummy-unstable.
  ```

* Novas flags, opções e subcomandos de linha de comando exigem que a opção de CLI `-Z
  unstable-options` também seja incluída. Por exemplo, a nova
  opção `--artifact-dir` está disponível apenas no *nightly*:

  ```cargo +nightly build --artifact-dir=out -Z unstable-options```

* Flags de linha de comando `-Z` são usadas para habilitar novas funcionalidades que podem ainda
  não ter uma interface, ou cuja interface ainda não foi projetada, ou para
  *features* mais complexas que afetam várias partes do Cargo. Por exemplo, a
  *feature* [mtime-on-use](#mtime-on-use) pode ser habilitada com:

  ```cargo +nightly build -Z mtime-on-use```

  Execute `cargo -Z help` para ver uma lista das flags disponíveis.

  Qualquer coisa que possa ser configurada com uma flag `-Z` também pode ser definida no
  [arquivo de configuração][config file] do Cargo (`.cargo/config.toml`) na tabela `unstable`. Por
  exemplo:

  ```toml
  [unstable]
  mtime-on-use = true
  build-std = ["core", "alloc"]
  ```

Cada nova *feature* descrita abaixo deve explicar como usá-la.

*Para a versão nightly mais recente, consulte a [versão *nightly*][nightly version] desta página.*

[config file]: config.md
[nightly channel]: ../../appendix-07-nightly-rust.html
[stabilized]: https://doc.crates.io/contrib/process/unstable.html#stabilization
[nightly version]: https://doc.rust-lang.org/nightly/cargo/reference/unstable.html

<a id="list-of-unstable-features"></a>
## Lista de recursos instáveis

* *Features* específicas de instabilidade
    * [-Z allow-features](#allow-features) --- Fornece uma maneira de restringir quais *features* instáveis são usadas.
* Scripts de build e vinculação (*linking*)
    * [Metabuild](#metabuild) --- Fornece scripts de build declarativos.
    * [Múltiplos Scripts de Build](#multiple-build-scripts) --- Permite o uso de múltiplos scripts de build.
    * [Metadados de Qualquer Script de Build](#any-build-script-metadata) --- Permite que qualquer script de build especifique variáveis de ambiente via `cargo::metadata=key=value`
* Resolvedor e *features*
    * [no-index-update](#no-index-update) --- Impede que o Cargo atualize o cache do índice.
    * [avoid-dev-deps](#avoid-dev-deps) --- Impede que o resolvedor inclua *dev-dependencies* durante a resolução.
    * [minimal-versions](#minimal-versions) --- Força o resolvedor a usar a menor versão compatível em vez da maior.
    * [direct-minimal-versions](#direct-minimal-versions) — Força o resolvedor a usar a menor versão compatível em vez da maior.
    * [public-dependency](#public-dependency) --- Permite que dependências sejam classificadas como públicas ou privadas.
    * [msrv-policy](#msrv-policy) --- Resolvedor e seleção de versão cientes de MSRV
    * [prerelease](#prerelease) --- Permite que versões de pré-lançamento sejam selecionadas com `update --precise`
    * [sbom](#sbom) --- Gera arquivos precursores de SBOM para artefatos compilados
    * [feature-unification](#feature-unification) --- Habilita novos modos de unificação de *features* em *workspaces*
    * [lockfile-publish-time](#lockfile-publish-time) --- Limita o resolvedor a *packages* mais antigos que o tempo especificado
    * [version-availability](#version-availability) --- Considera a disponibilidade durante a seleção de versões.
* Comportamento de saída
    * [artifact-dir](#artifact-dir) --- Adiciona um diretório para onde os artefatos são copiados.
    * [Nome de binário diferente](#different-binary-name) --- Atribui ao binário compilado um nome separado do nome do *crate*.
    * [root-dir](#root-dir) --- Controla o diretório raiz em relação ao qual os caminhos são impressos
* Comportamento de compilação
    * [mtime-on-use](#mtime-on-use) --- Atualiza o carimbo de data/hora de última modificação em cada dependência toda vez que ela é usada, para fornecer um mecanismo de exclusão de artefatos não utilizados.
    * [build-std](#build-std) --- Compila a biblioteca padrão em vez de usar binários pré-compilados.
    * [build-std-features](#build-std-features) --- Define *features* a serem usadas com a biblioteca padrão.
    * [binary-dep-depinfo](#binary-dep-depinfo) --- Faz com que o arquivo dep-info rastreie dependências binárias.
    * [checksum-freshness](#checksum-freshness) --- Quando passada, a decisão sobre a necessidade de recompilar um *crate* é feita usando somas de verificação (*checksums*) de arquivo em vez do mtime do arquivo.
    * [panic-abort-tests](#panic-abort-tests) --- Permite executar testes com a estratégia de pânico "abort".
    * [host-config](#host-config) --- Permite definir opções de configuração semelhantes a `[target]` para alvos (*targets*) de compilação do host.
    * [embed-metadata](#embed-metadata) --- Se definido como `no`, o Cargo passará `-Zembed-metadata=no` ao compilador, o que evita incorporar metadados em artefatos rlib e dylib para economizar espaço em disco.
    * [target-applies-to-host](#target-applies-to-host) --- Altera se certas flags serão passadas para alvos (*targets*) de compilação do host.
    * [gc](#gc) --- Coleta de lixo do cache global.
    * [open-namespaces](#open-namespaces) --- Permite que múltiplos *packages* participem do mesmo namespace de API
    * [panic-immediate-abort](#panic-immediate-abort) --- Passa `-Cpanic=immediate-abort` para o compilador.
    * [compile-time-deps](#compile-time-deps) --- *Feature* permanentemente instável para o rust-analyzer
    * [fine-grain-locking](#fine-grain-locking) --- Usa bloqueio refinado em vez de bloquear todo o cache de build
    * [json-target-spec](#json-target-spec) --- Permite o uso de especificações de *target* personalizadas em `.json`.
    * [hint-msrv](#hint-msrv) --- Permite que o Cargo defina `-Zhint-msrv`
    * [shared-object-storage](#shared-object-storage) --- Desduplica artefatos de build entre *workspaces*
* rustdoc
    * [rustdoc-map](#rustdoc-map) --- Fornece mapeamentos para a documentação criar links para sites externos como [docs.rs](https://docs.rs/).
    * [scrape-examples](#scrape-examples) --- Mostra exemplos dentro da documentação.
    * [output-format](#output-format-for-rustdoc) --- Permite que a documentação também seja emitida no [formato JSON](https://doc.rust-lang.org/nightly/nightly-rustc/rustdoc_json_types/) experimental.
    * [rustdoc-depinfo](#rustdoc-depinfo) --- Usa arquivos dep-info na detecção de recompilação do rustdoc.
    * [rustdoc-mergeable-info](#rustdoc-mergeable-info) --- Usa arquivos cross-crate-info mescláveis do rustdoc.
* Extensões de `Cargo.toml`
    * [Opção `rustflags` de perfil](#profile-rustflags-option) --- Passada diretamente ao rustc.
    * [Opção `hint-mostly-unused` de perfil](#profile-hint-mostly-unused-option) --- Sugere que uma dependência é majoritariamente não utilizada, para otimizar o tempo de compilação.
    * [Dica `min-opt-level` de *package*](#package-min-opt-level-hint) --- Solicita um piso numérico de otimização para um *package*.
    * [codegen-backend](#codegen-backend) --- Seleciona o backend de geração de código (*codegen*) usado pelo rustc.
    * [per-package-target](#per-package-target) --- Define o `--target` a ser usado para cada *package* individual.
    * [dependências de artefato](#artifact-dependencies) --- Permite que artefatos de build sejam incluídos em outros artefatos de build e compilados para diferentes alvos (*targets*).
    * [bases de caminho](#path-bases) --- Diretórios base nomeados para dependências de caminho (*path*).
    * [feature-metadata](#feature-metadata) --- Sintaxe de tabela para definições de *features*.
    * [`unstable-editions`](#unstable-editions) --- Permite o uso de edições que ainda não são estáveis.
    * [builtin-dependencies](#builtin-dependencies) --- Permite especificar dependências em *crates* da biblioteca padrão.
* Informações e metadados
    * [unit-graph](#unit-graph) --- Emite JSON para a estrutura de grafo interna do Cargo.
    * [`cargo rustc --print`](#rustc---print) --- Chama o rustc com `--print` para exibir informações do rustc.
    * [Análise de build](#build-analysis) --- Registra e persiste métricas detalhadas de build entre execuções, com novos comandos para consultar builds anteriores.
    * [`rustc-unicode`](#rustc-unicode) --- Habilita o formato de erro Unicode do `rustc` nas mensagens de erro do Cargo
    * [`term-graphics`](#term-graphics) --- Controla gráficos na saída de terminal
* Configuração
    * [`cargo config`](#cargo-config) --- Adiciona um novo subcomando para visualizar arquivos de configuração.
* Registries
    * [publish-timeout](#publish-timeout) --- Controla o tempo limite entre o envio do *crate* e sua disponibilização no índice
* Outros
    * [gitoxide](#gitoxide) --- Usa `gitoxide` em vez de `git2` para um conjunto de operações.
    * [script](#script) --- Habilita o suporte para *packages* `.rs` de arquivo único.
    * [native-completions](#native-completions) --- Move as conclusões de shell (*shell completions*) do Cargo para conclusões nativas.
    * [Formato de mensagem do *package*](#package-message-format) --- Formato de mensagem para `cargo package`.
    * [`fix-edition`](#fix-edition) --- Um auxiliar de migração de edição permanentemente instável.
    * [Subcomandos de infraestrutura (*plumbing*)](https://github.com/crate-ci/cargo-plumbing) --- Comandos de baixo nível que atuam como APIs para o Cargo, como `cargo metadata`

## allow-features

Esta flag permanentemente instável faz com que apenas um conjunto listado de
*features* instáveis possa ser usado. Especificamente, se você passar
`-Zallow-features=foo,bar`, você continuará podendo passar `-Zfoo`
e `-Zbar` para o `cargo`, mas não poderá passar `-Zbaz`. Você pode
passar uma string vazia (`-Zallow-features=`) para proibir todas as *features*
instáveis.

`-Zallow-features` também restringe quais *features* instáveis podem ser passadas
para a entrada `cargo-features` no `Cargo.toml`. Se, por exemplo, você quiser
permitir

```toml
cargo-features = ["test-dummy-unstable"]
```

onde `test-dummy-unstable` é instável, essa *feature* também seria
proibida por `-Zallow-features=`, e permitida com
`-Zallow-features=test-dummy-unstable`.

A lista de *features* passada para `-Zallow-features` do Cargo também é passada
para quaisquer ferramentas do Rust que o Cargo acabar chamando (como `rustc` ou
`rustdoc`). Assim, se você executar `cargo -Zallow-features=`, nenhuma *feature* instável
do Cargo _ou_ do Rust poderá ser usada.

## version-availability

* Tracking Issue: [#17821](https://github.com/rust-lang/cargo/issues/17821)
* RFC: [#4016](https://rust-lang.github.io/rfcs/4016-registry-crate-unavailability.html)

A flag `-Z version-availability` considera o campo `availability` para entradas do índice.
Qualquer valor para este campo além de `available` ou não definido será tratado como indisponível.
Versões indisponíveis são ignoradas durante a resolução. A resolução falha se nenhuma versão
disponível satisfizer o requisito, ou se uma versão indisponível estiver fixada em um `Cargo.lock`.

<a id="added-to-registry-index"></a>
### Adicionado ao Índice do *Registry*

<a id="unavailable-versions"></a>
#### Versões indisponíveis

Um *registry* pode reter uma versão de *package* definindo o campo `availability`
em sua entrada do índice como um valor diferente de `available` e também definindo `"yanked": true`,
para que ferramentas que não conhecem `availability` evitem a versão. Fazer *yank* de um *package* diretamente
não altera o valor de `availability`.

O arquivo `.crate` de uma versão de *package* indisponível não é servido. O endpoint deve
responder com 404 e servir um corpo explicando o status e vinculando a uma página web sobre
o status do *crate* e/ou as políticas do *registry*. O corpo não deve indicar um
local alternativo para download.

Quando um período de indisponibilidade termina, o *registry* restaura o estado de *yank*
solicitado pelo autor. Um *yank* ou *unyank* solicitado enquanto a versão do *package* está indisponível
é registrado e entra em vigor na liberação.

O valor de `pubtime` não é afetado por alterações no campo `availability`.

<a id="added-to-dependency-resolution"></a>
### Adicionado à Resolução de Dependências

<a id="unavailable-versions-1"></a>
#### Versões indisponíveis

Versões indisponíveis são aquelas que um *registry* marcou como
não acessíveis para uso. Quando o resolvedor está construindo o grafo, ele
ignorará todas as versões indisponíveis, incluindo aquelas que já existem
no arquivo `Cargo.lock`, e relatará um erro se nenhuma outra
versão satisfizer o requisito.

<a id="edit-to-index-format--json-schema"></a>
### Edição no Formato de Índice / Esquema JSON

Os objetos JSON não devem ser modificados após serem adicionados, exceto pelos
campos `yanked` e `availability`, cujo valor pode mudar a qualquer momento.

## no-index-update
* Issue Original: [#3479](https://github.com/rust-lang/cargo/issues/3479)
* Tracking Issue: [#7404](https://github.com/rust-lang/cargo/issues/7404)

A flag `-Z no-index-update` garante que o Cargo não tente atualizar
o índice do *registry*. Isso se destina a ferramentas como o Crater, que executam muitos
comandos do Cargo, quando você deseja evitar a latência de rede para atualizar o
índice a cada vez.

## mtime-on-use
* Issue Original: [#6477](https://github.com/rust-lang/cargo/pull/6477)
* Meta tracking issue de uso de cache: [#7150](https://github.com/rust-lang/cargo/issues/7150)

A flag `-Z mtime-on-use` é um experimento para fazer o Cargo atualizar o `mtime` dos
arquivos usados para facilitar que ferramentas como `cargo-sweep` detectem quais arquivos
estão obsoletos. Para muitos fluxos de trabalho, isso precisa ser definido em *todas* as invocações do Cargo.
Para tornar isso mais prático, definir a flag `unstable.mtime_on_use` em `.cargo/config.toml`
ou a variável de ambiente correspondente aplicará `-Z mtime-on-use` a todas as
invocações do Cargo *nightly* (a flag de configuração é ignorada pelo estável).

## avoid-dev-deps
* Issue Original: [#4988](https://github.com/rust-lang/cargo/issues/4988)
* Tracking Issue: [#5133](https://github.com/rust-lang/cargo/issues/5133)

Ao executar comandos como `cargo install` ou `cargo build`, o Cargo
atualmente exige que *dev-dependencies* sejam baixadas, mesmo que não sejam
usadas. A flag `-Z avoid-dev-deps` permite que o Cargo evite baixar
*dev-dependencies* caso não sejam necessárias. O arquivo de trava (*lockfile*) `Cargo.lock` não será
gerado se *dev-dependencies* forem ignoradas.

## minimal-versions
* Issue Original: [#4100](https://github.com/rust-lang/cargo/issues/4100)
* Tracking Issue: [#5657](https://github.com/rust-lang/cargo/issues/5657)

> **Aviso:**
> Não é recomendado usar esta *feature*. Como ela impõe versões mínimas
> para todas as dependências transitivas, sua utilidade é limitada, já que
> nem todas as dependências externas declaram limites inferiores de versão adequados. Pretende-se
> que ela seja alterada no futuro para impor versões mínimas apenas
> para dependências diretas.

Quando um arquivo `Cargo.lock` é gerado, a flag `-Z minimal-versions`
resolverá as dependências para a versão SemVer mínima que satisfará os
requisitos (em vez da maior versão).

O caso de uso pretendido para esta flag é verificar, durante a integração contínua,
se as versões especificadas no `Cargo.toml` refletem corretamente as
versões mínimas que você está realmente usando. Isto é, se o `Cargo.toml` diz
`foo = "1.0.0"`, garantir que você não dependa acidentalmente de *features* adicionadas apenas em
`foo 1.5.0`.

## direct-minimal-versions
* Issue Original: [#4100](https://github.com/rust-lang/cargo/issues/4100)
* Tracking Issue: [#5657](https://github.com/rust-lang/cargo/issues/5657)

Quando um arquivo `Cargo.lock` é gerado, a flag `-Z direct-minimal-versions`
resolverá as dependências para a versão SemVer mínima que satisfará os
requisitos (em vez da maior versão) apenas para dependências diretas.

O caso de uso pretendido para esta flag é verificar, durante a integração contínua,
se as versões especificadas no `Cargo.toml` refletem corretamente as
versões mínimas que você está realmente usando. Isto é, se o `Cargo.toml` diz
`foo = "1.0.0"`, garantir que você não dependa acidentalmente de *features* adicionadas apenas em
`foo 1.5.0`.

Dependências indiretas são resolvidas normalmente para não ficarem bloqueadas na
validação de versão mínima delas.

## artifact-dir
* Issue Original: [#4875](https://github.com/rust-lang/cargo/issues/4875)
* Tracking Issue: [#6790](https://github.com/rust-lang/cargo/issues/6790)

Esta *feature* permite especificar o diretório para onde os artefatos serão copiados
após serem compilados. Normalmente, os artefatos são gravados apenas nos diretórios
`target/release` ou `target/debug`. No entanto, determinar o nome exato do arquivo
pode ser complicado, pois exige analisar a saída JSON. A flag `--artifact-dir`
facilita o acesso previsível aos artefatos. Note que os
artefatos são copiados, portanto os originais ainda permanecem no diretório `target`.
Exemplo:

```sh
cargo +nightly build --artifact-dir=out -Z unstable-options
```

Isso também pode ser especificado em arquivos `.cargo/config.toml`.

```toml
[build]
artifact-dir = "out"
```

## root-dir
* Issue Original: [#9887](https://github.com/rust-lang/cargo/issues/9887)
* Tracking Issue: Nenhuma (atualmente não prevista para estabilização)

A flag `-Zroot-dir` define o diretório raiz em relação ao qual os caminhos são impressos.
Isso afeta tanto os diagnósticos quanto os caminhos emitidos pela macro `file!()`.

## Metabuild
* Tracking Issue: [rust-lang/rust#49803](https://github.com/rust-lang/rust/issues/49803)
* RFC: [#2196](https://github.com/rust-lang/rfcs/blob/master/text/2196-metabuild.md)

Metabuild é uma *feature* para ter scripts de build declarativos. Em vez de escrever
um script `build.rs`, você especifica uma lista de dependências de build na
chave `metabuild` no `Cargo.toml`. Um script de build é gerado automaticamente
para executar cada dependência de build em ordem. Os *packages* metabuild podem então ler
metadados do `Cargo.toml` para especificar seu comportamento.

Inclua `cargo-features` no topo do `Cargo.toml`, uma chave `metabuild` em
`package`, liste as dependências em `build-dependencies` e adicione quaisquer metadados
que os *packages* metabuild exijam em `package.metadata`. Exemplo:

```toml
cargo-features = ["metabuild"]

[package]
name = "mypackage"
version = "0.0.1"
metabuild = ["foo", "bar"]

[build-dependencies]
foo = "1.0"
bar = "1.0"

[package.metadata.foo]
extra-info = "qwerty"
```

Os *packages* metabuild devem ter uma função pública chamada `metabuild` que
executa as mesmas ações que um script `build.rs` comum executaria.

<a id="multiple-build-scripts"></a>
## Múltiplos Scripts de Build
* Tracking Issue: [#14903](https://github.com/rust-lang/cargo/issues/14903)
* Pull Request Original: [#15630](https://github.com/rust-lang/cargo/pull/15630)

A *feature* de Múltiplos Scripts de Build permite que você tenha vários scripts de build em seu *package*.

Inclua `cargo-features` no topo do `Cargo.toml` e adicione `multiple-build-scripts` para habilitar a *feature*.
Adicione os caminhos dos scripts de build como um array em `package.build`. Por exemplo:

```toml
cargo-features = ["multiple-build-scripts"]

[package]
name = "mypackage"
version = "0.0.1"
build = ["foo.rs", "bar.rs"]
```

**Acessando Diretórios de Saída**: O diretório de saída de cada script de build pode ser acessado usando `<script-name>_OUT_DIR`,
  onde `<script-name>` é o radical do nome do arquivo (*file-stem*) do script de build, exatamente como está.
  Por exemplo, `bar_OUT_DIR` para o script em `foo/bar.rs`. (Definido apenas durante a compilação; pode ser acessado via macro `env!`)

<a id="any-build-script-metadata"></a>
## Metadados de Qualquer Script de Build
* Tracking Issue: [#14903](https://github.com/rust-lang/cargo/issues/3544)

Permite que qualquer script de build especifique variáveis de ambiente via `cargo::metadata=key=value`

Scripts de build dependentes podem acessar esse par chave/valor lendo a variável de ambiente `CARGO_DEP_<dep>_<key>` em tempo de execução.
Para scripts de build de *crates* com `links`, tanto `DEP_<links>_<key>` quanto `CARGO_DEP_<dep>_<key>` serão definidos.

Observe que `dep` e `key` em `CARGO_DEP_<dep>_<key>` são convertidos para maiúsculas e hifens (`-`) são substituídos por sublinhados (`_`).

## public-dependency
* Tracking Issue: [#44663](https://github.com/rust-lang/rust/issues/44663)

A *feature* `'public-dependency'` permite marcar dependências como `'public'`
ou `'private'`. Quando esta *feature* está habilitada, informações adicionais são passadas para o `rustc` para permitir
que o lint [exported_private_dependencies](https://doc.rust-lang.org/rustc/lints/listing/warn-by-default.html#exported-private-dependencies) funcione corretamente.

Para habilitar esta *feature*, você pode usar `-Zpublic-dependency`

```sh
cargo +nightly run -Zpublic-dependency
```

ou a tabela `[unstable]`, por exemplo:

```toml
# .cargo/config.toml
[unstable]
public-dependency = true
```

`public-dependency` também podia ser habilitada em `cargo-features`, **embora isso esteja obsoleto e será removido em breve**.

```toml
cargo-features = ["public-dependency"]

[dependencies]
my_dep = { version = "1.2.3", public = true }
private_dep = "2.0.0" # Será 'private' por padrão
```

Atualizações na documentação:
- Para a seção "A tabela `dependencies`" de *workspace*, inclua `public` como um campo não suportado para `workspace.dependencies`
- A MSRV necessária para o uso de `public` é 1.83 (veja [#14507](https://github.com/rust-lang/cargo/pull/14507))

## msrv-policy
- [RFC: Resolvedor ciente de MSRV](https://rust-lang.github.io/rfcs/3537-msrv-resolver.html)
- [#9930](https://github.com/rust-lang/cargo/issues/9930) (Resolvedor ciente de MSRV)

*Feature* instável abrangente para *features* do Cargo cientes de MSRV sob a
[RFC 2495](https://github.com/rust-lang/rfcs/pull/2495).

<a id="msrv-aware-cargo-add"></a>
### `cargo add` ciente de MSRV

Isso foi estabilizado na versão 1.79 em [#13608](https://github.com/rust-lang/cargo/pull/13608).

<a id="msrv-aware-resolver"></a>
### Resolvedor ciente de MSRV

Isso foi estabilizado na versão 1.84 em [#14639](https://github.com/rust-lang/cargo/pull/14639).

<a id="convert-incompatible_toolchain-error-into-a-lint"></a>
### Converter o erro `incompatible_toolchain` em um lint

Não implementado

<a id="--update-rust-version-flag-for-cargo-add-cargo-update"></a>
### Flag `--update-rust-version` para `cargo add`, `cargo update`

Não implementado

### `package.rust-version = "toolchain"`

Não implementado

<a id="update-cargo-new-template-to-set-packagerust-version--toolchain"></a>
### Atualizar o modelo do `cargo new` para definir `package.rust-version = "toolchain"`

Não implementado

## prerelease

* Tracking Issue: [#13290](https://github.com/rust-lang/cargo/issues/13290)
* RFC: [#3493](https://github.com/rust-lang/rfcs/pull/3493)

A flag `-Zprerelease` permite que versões de pré-lançamento sejam selecionadas com `update --precise`
mesmo quando um pré-lançamento não é especificado pelo `Cargo.toml` de um projeto.

Considere, por exemplo, este `Cargo.toml`.

```toml
[dependencies]
my-dependency = "0.1.1"
```

É possível atualizar `my-dependency` para um pré-lançamento com `update -Zprerelease my-dependency --precise 0.1.2-pre.0`.
Isso ocorre porque `0.1.2-pre.0` é considerado compatível com `0.1.1`.
Não seria possível atualizar para `0.2.0-pre.0` a partir de `0.1.1` da mesma maneira.
Comandos `cargo` subsequentes também devem passar `-Zprerelease` para manter o pré-lançamento travado no arquivo de trava.
Sem a flag, o Cargo considera `0.1.2-pre.0` incompatível com `0.1.1` novamente
e pode fazer downgrade de `my-dependency` de volta para `0.1.1` ou falhar com um erro de resolução.

A mesma correspondência de pré-lançamento também se aplica ao corresponder entradas `[patch]` com requisitos de dependência.

## sbom
* Tracking Issue: [#13709](https://github.com/rust-lang/cargo/pull/13709)
* RFC: [#3553](https://github.com/rust-lang/rfcs/pull/3553)

A configuração de build `sbom` permite gerar os chamados arquivos precursores de SBOM
ao lado de cada artefato compilado. Uma ferramenta de Software Bill Of Materials (SBOM) pode
incorporar esses arquivos gerados para coletar informações importantes do processo de build do
Cargo que são difíceis ou impossíveis de obter de outra maneira.

Para habilitar esta *feature*, defina o campo `sbom` em `.cargo/config.toml`

```toml
[unstable]
sbom = true

[build]
sbom = true
```

ou defina a variável de ambiente `CARGO_BUILD_SBOM` como `true`. A funcionalidade
está disponível por meio da flag `-Z sbom`.

Os arquivos de saída gerados estão no formato JSON e seguem o esquema de nomenclatura
`<artifact>.cargo-sbom.json`. O arquivo JSON contém informações sobre dependências,
*target*, *features* e o compilador `rustc` usado.

Arquivos precursores de SBOM são gerados para todas as saídas executáveis e vinculáveis
que são promovidas (*uplifted*) para os diretórios de *target* ou de artefatos.

<a id="environment-variables-cargo-sets-for-crates"></a>
### Variáveis de ambiente que o Cargo define para *crates*

* `CARGO_SBOM_PATH` -- uma lista de arquivos precursores de SBOM gerados, separados pelo separador `PATH` da plataforma. A lista pode ser dividida com `std::env::split_paths`.

<a id="sbom-pre-cursor-schema"></a>
### Esquema do precursor de SBOM

```json5
{
  // Versão do esquema.
  "version": 1,
  // Índice no array de crates para o crate raiz.
  "root": 0,
  // Array de todos os crates. Pode haver duplicatas do mesmo crate se esse
  // crate for compilado de forma diferente (opt-level diferente, features, etc.).
  "crates": [
    {
      // Especificação de ID de package totalmente qualificada
      "id": "path+file:///sample-package#0.1.0",
      // Lista de tipos de target: bin, lib, rlib, dylib, cdylib, staticlib, proc-macro, example, test, bench, custom-build
      "kind": ["bin"],
      // Flags de feature habilitadas.
      "features": [],
      // Dependências deste crate.
      "dependencies": [
        {
          // Índice no array de crates.
          "index": 1,
          // Tipo de dependência:
          // Normal: Uma dependência vinculada ao artefato produzido por este crate.
          // Build: Uma dependência em tempo de compilação usada para compilar este crate (build-script ou proc-macro).
          "kind": "normal"
        },
        {
          // Um crate pode depender de outro crate com arestas tanto normal quanto build.
          "index": 1,
          "kind": "build"
        }
      ]
    },
    {
      "id": "registry+https://github.com/rust-lang/crates.io-index#zerocopy@0.8.16",
      "kind": ["bin"],
      "features": [],
      "dependencies": []
    }
  ],
  // Informações sobre o rustc usado para realizar a compilação.
  "rustc": {
    // Versão do compilador
    "version": "1.86.0-nightly",
    // Wrapper do compilador
    "wrapper": null,
    // Wrapper de workspace do compilador
    "workspace_wrapper": null,
    // Hash de commit do rustc
    "commit_hash": "bef3c3b01f690de16738b1c9f36470fbfc6ac623",
    // Tupla de target do host
    "host": "x86_64-pc-windows-msvc",
    // String de versão detalhada: `rustc -vV`
    "verbose_version": "rustc 1.86.0-nightly (bef3c3b01 2025-02-04)\nbinary: rustc\ncommit-hash: bef3c3b01f690de16738b1c9f36470fbfc6ac623\ncommit-date: 2025-02-04\nhost: x86_64-pc-windows-msvc\nrelease: 1.86.0-nightly\nLLVM version: 19.1.7\n"
  }
}
```

## build-std
* Repositório de Acompanhamento: <https://github.com/rust-lang/wg-cargo-std-aware>

A *feature* `build-std` permite que o Cargo compile a própria biblioteca padrão como
parte da compilação de um grafo de *crates*. Essa *feature* também era historicamente conhecida
como "Cargo ciente de `std`" (*std-aware Cargo*). Ela ainda está nos estágios bem iniciais de desenvolvimento,
e também é uma possível adição massiva de funcionalidades ao Cargo. É uma *feature* muito grande
para documentar, mesmo na forma mínima em que existe hoje; portanto, se você
tiver curiosidade de se manter atualizado, convém acompanhar o [repositório
de acompanhamento](https://github.com/rust-lang/wg-cargo-std-aware) e seu conjunto de
issues.

A funcionalidade implementada hoje está atrás de uma flag chamada `-Z build-std`. Essa
flag indica que o Cargo deve compilar a biblioteca padrão a partir do código-fonte
usando o mesmo perfil da compilação principal em si. Note que, para isso funcionar, você
precisa ter o código-fonte da biblioteca padrão disponível e, no momento,
o único método suportado para isso é adicionar o componente `rust-src` do rustup:

```console
$ rustup component add rust-src --toolchain nightly
```

O uso se parece com:

```console
$ cargo new foo
$ cd foo
$ cargo +nightly run -Z build-std --target x86_64-unknown-linux-gnu
   Compiling core v0.0.0 (...)
   ...
   Compiling foo v0.1.0 (...)
    Finished dev [unoptimized + debuginfo] target(s) in 21.00s
     Running `target/x86_64-unknown-linux-gnu/debug/foo`
Hello, world!
```

Aqui recompilamos a biblioteca padrão no modo debug com asserções de depuração
(assim como `src/main.rs` é compilado) e tudo foi vinculado (*linked*) junto ao final.

Usar `-Z build-std` compilará implicitamente os *crates* estáveis `core`, `std`,
`alloc` e `proc_macro`. Se você estiver usando `cargo test`, ele também compilará o
*crate* `test`. Se você estiver trabalhando com um ambiente que não suporta alguns
desses *crates*, também poderá passar um argumento para `-Zbuild-std`:

```console
$ cargo +nightly build -Z build-std=core,alloc
```

O valor aqui é uma lista separada por vírgulas dos *crates* da biblioteca padrão a compilar.

<a id="requirements"></a>
### Requisitos

Em resumo, a lista de requisitos atuais para usar `-Z build-std` inclui:

* Você deve instalar o código-fonte da `libstd` por meio de `rustup component add rust-src`
* Você deve usar tanto um Cargo *nightly* quanto um `rustc` *nightly*
* A flag `-Z build-std` deve ser passada para todas as invocações do `cargo`.

<a id="reporting-bugs-and-helping-out"></a>
### Reportando bugs e ajudando

A *feature* `-Z build-std` está nos estágios bem iniciais de desenvolvimento! Essa
*feature* do Cargo tem uma história extremamente longa e um escopo muito amplo, e
isto é apenas o começo. Se você quiser reportar bugs, envie-os para:

* Cargo --- <https://github.com/rust-lang/cargo/issues/new> --- para bugs de implementação
* O repositório de acompanhamento ---
  <https://github.com/rust-lang/wg-cargo-std-aware/issues/new> --- para questões maiores de
  design.

Além disso, se você quiser ver alguma funcionalidade que ainda não foi implementada e/ou se
algo não funcionar exatamente como você gostaria, sinta-se à vontade para conferir o
[rastreador de issues](https://github.com/rust-lang/wg-cargo-std-aware/issues) do
repositório de acompanhamento e, se ainda não estiver lá, abra uma nova issue!

### `build-std=always`

O `build-std` está atualmente em processo de migração de sua implementação. A interface
consistirá em chaves de configuração do Cargo que substituirão `-Zbuild-std`:

```toml
[build]
build-std = { when = "always", crates = "std" }
```

Consulte a [RFC de `build-std=always`](https://rust-lang.github.io/rfcs/3874-build-std-always.html#standard-library-crate-stability) para mais detalhes.

## build-std-features
* Repositório de Acompanhamento: <https://github.com/rust-lang/wg-cargo-std-aware>

Esta flag é irmã da flag da *feature* `-Zbuild-std`. Ela configurará
as *features* habilitadas para a própria biblioteca padrão ao compilá-la.
As *features* habilitadas por padrão, no momento, são `backtrace` e
`panic-unwind`. Esta flag espera uma lista separada por vírgulas e, se fornecida,
substituirá a lista padrão de *features* habilitadas.

## binary-dep-depinfo
* Issue de acompanhamento do rustc: [#63012](https://github.com/rust-lang/rust/issues/63012)

A flag `-Z binary-dep-depinfo` faz o Cargo encaminhar a mesma flag para o
`rustc`, o que fará com que o `rustc` inclua os caminhos de todas as dependências
binárias no arquivo "dep info" (com a extensão `.d`). O Cargo então usa
essa informação para detecção de alterações (se qualquer dependência binária mudar,
o *crate* será recompilado). O caso de uso principal é compilar o próprio compilador,
que possui dependências implícitas da biblioteca padrão que, de outra forma,
não seriam rastreadas na detecção de alterações.

## checksum-freshness
* Tracking Issue: [#14136](https://github.com/rust-lang/cargo/issues/14136)

A flag `-Z checksum-freshness` substituirá o uso de *mtimes* de arquivo nos *fingerprints*
do Cargo por um valor de soma de verificação (*checksum*) do arquivo. Isso é mais útil em sistemas com uma
implementação ruim de `mtime` ou em CI/CD. O algoritmo de soma de verificação pode mudar sem aviso prévio
entre versões do Cargo. *Fingerprints* são usados pelo Cargo para determinar quando um *crate* precisa ser recompilado.

Por enquanto, arquivos ingeridos pelo script de build continuarão usando *mtimes*, mesmo quando `checksum-freshness`
estiver habilitada. Isso não pretende ser uma solução de longo prazo.

```toml
# .cargo/config.toml
[unstable]
checksum-freshness = true

[build]
fingerprint = "content"
```

### `build.fingerprint`

* Tipo: string
* Padrão: `"mtime"`
* Ambiente: `CARGO_BUILD_FINGERPRINT`

Seleciona o método usado para detectar quando um build deve ocorrer com base em alterações das entradas de origem.

* `mtime`: Hora da última modificação da entrada
* `content`: Soma de verificação (*checksum*) da entrada

> **Nota:**
> Isso não afeta a diretiva `cargo::rerun-if-changed` do script de build.

## panic-abort-tests
* Tracking Issue: [#67650](https://github.com/rust-lang/rust/issues/67650)
* Pull Request Original: [#7460](https://github.com/rust-lang/cargo/pull/7460)

A flag `-Z panic-abort-tests` habilitará suporte no *nightly* para compilar *crates*
de estrutura de testes (*test harness*) com `-Cpanic=abort`. Sem essa flag, o Cargo compilará testes,
e tudo aquilo de que eles dependem, com `-Cpanic=unwind`, pois é a única forma que
o *crate* `test` sabe operar. A partir de [rust-lang/rust#64158], no entanto,
o *crate* `test` oferece suporte a `-C panic=abort` com um teste por processo, podendo ajudar
a evitar a compilação de grafos de *crates* várias vezes.

Atualmente não está claro como essa *feature* será estabilizada no Cargo, mas gostaríamos
de estabilizá-la de alguma forma!

[rust-lang/rust#64158]: https://github.com/rust-lang/rust/pull/64158

## target-applies-to-host
* Pull Request Original: [#9322](https://github.com/rust-lang/cargo/pull/9322)
* Tracking Issue: [#9453](https://github.com/rust-lang/cargo/issues/9453)

Historicamente, o comportamento do Cargo sobre se as opções de configuração
`linker` e `rustflags` vindas de variáveis de ambiente e de
[`[target]`](config.md#target) são respeitadas para scripts de build, plugins
e outros artefatos que são _sempre_ compilados para a plataforma do host tem
sido um tanto inconsistente.
Quando `--target` _não_ é passado, o Cargo respeita os mesmos `linker` e
`rustflags` para scripts de build que para todos os outros artefatos de compilação. Quando
`--target` _é_ passado, no entanto, o Cargo respeita o `linker` de
[`[target.<host tuple>]`](config.md#targettuplelinker), e não
captura nenhuma configuração de `rustflags`.
Esse comportamento duplo é confuso, mas também dificulta configurar corretamente
builds em que a tupla do host e a [tupla de *target*][target tuple] acabam
sendo as mesmas, mas artefatos destinados a executar no host de build ainda devem
ser configurados de maneira diferente.

`-Ztarget-applies-to-host` habilita a configuração de nível superior
`target-applies-to-host` nos arquivos de configuração do Cargo, o que
permite que usuários optem por um comportamento diferente (e mais consistente) para
essas propriedades. Quando `target-applies-to-host` não está definido, ou está definido como
`true`, no arquivo de configuração, o comportamento existente do Cargo é
preservado (embora veja `-Zhost-config`, que altera esse padrão). Quando
é definido como `false`, nenhuma opção de `[target.<host tuple>]`,
`RUSTFLAGS` ou `[build]` é respeitada para artefatos do host, independentemente de
`--target` ser passado ou não ao Cargo. Para personalizar artefatos destinados
a executar no host, use `[host]` ([`host-config`](#host-config)).

No futuro, `target-applies-to-host` pode acabar tendo `false` como padrão
para fornecer um comportamento padrão mais sensato e consistente.

```toml
# config.toml
target-applies-to-host = false
```

```console
cargo +nightly -Ztarget-applies-to-host build --target x86_64-unknown-linux-gnu
```

## host-config
* Pull Request Original: [#9322](https://github.com/rust-lang/cargo/pull/9322)
* Tracking Issue: [#9452](https://github.com/rust-lang/cargo/issues/9452)

A chave `host` em um arquivo de configuração pode ser usada para passar flags para alvos (*targets*) de compilação do host,
como scripts de build que devem ser executados no sistema host em vez do sistema de destino (*target*)
ao fazer compilação cruzada (*cross compiling*). Ela oferece suporte a tabelas genéricas e específicas da arquitetura do host.
Tabelas correspondentes à arquitetura do host têm precedência sobre tabelas genéricas de host.

Ela exige que as opções de linha de comando `-Zhost-config` e `-Ztarget-applies-to-host`
estejam definidas, e que `target-applies-to-host =
false` esteja definido no arquivo de configuração do Cargo.

```toml
# config.toml
[host]
linker = "/path/to/host/linker"
runner = "host-runner"
[host.x86_64-unknown-linux-gnu]
linker = "/path/to/host/arch/linker"
runner = "host-arch-runner"
rustflags = ["-Clink-arg=--verbose"]
[target.x86_64-unknown-linux-gnu]
linker = "/path/to/target/linker"
```

A configuração `host.runner` envolve a execução de alvos (*targets*) de compilação do host, como scripts de
build, de forma semelhante a como `target.<tuple>.runner` envolve `cargo run`/`test`/`bench`.

A tabela genérica `host` acima será totalmente ignorada ao compilar em um
host `x86_64-unknown-linux-gnu`, pois a tabela `host.x86_64-unknown-linux-gnu`
tem precedência.

Definir `-Zhost-config` altera o padrão de `target-applies-to-host` de
`true` para `false`.

```console
cargo +nightly -Ztarget-applies-to-host -Zhost-config build --target x86_64-unknown-linux-gnu
```

## unit-graph
* Tracking Issue: [#8002](https://github.com/rust-lang/cargo/issues/8002)

A flag `--unit-graph` pode ser passada para qualquer comando de compilação (`build`, `check`,
`run`, `test`, `bench`, `doc`, etc.) para emitir um objeto JSON na saída padrão (`stdout`) que
representa o grafo interno de unidades do Cargo. Nada é realmente compilado e o
comando retorna imediatamente após a impressão. Cada "unidade" (*unit*) corresponde a uma
execução do compilador. Esses objetos também incluem de qual unidade cada unidade
depende.

```console
cargo +nightly build --unit-graph -Z unstable-options
```

Essa estrutura fornece uma visão mais completa da relação de dependências como
o Cargo a enxerga. Em particular, o campo `"features"` oferece suporte ao novo resolvedor de
*features*, no qual uma dependência pode ser compilada várias vezes com *features*
diferentes. O `cargo metadata` fundamentalmente não consegue representar a relação de
*features* entre diferentes tipos de dependência, e as *features* agora dependem de qual
comando é executado e de quais *packages* e alvos (*targets*) são selecionados. Além disso, ela
pode fornecer detalhes sobre dependências dentro do próprio *package*, como scripts de build ou
testes.

A seguir está uma descrição da estrutura JSON:

```javascript
{
  /* Versão da estrutura de saída JSON. Se quaisquer alterações incompatíveis
     com versões anteriores forem feitas, este valor será incrementado.
  */
  "version": 1,
  /* Array de todas as unidades de build. */
  "units": [
    {
      /* Uma string opaca que indica o package.
         Informações sobre o package podem ser obtidas com `cargo metadata`.
      */
      "pkg_id": "my-package 0.1.0 (path+file:///path/to/my-package)",
      /* O alvo (target) do Cargo. Consulte a documentação do `cargo metadata` para mais
         informações sobre esses campos.
         https://doc.rust-lang.org/cargo/commands/cargo-metadata.html
      */
      "target": {
        "kind": ["lib"],
        "crate_types": ["lib"],
        "name": "my_package",
        "src_path": "/path/to/my-package/src/lib.rs",
        "edition": "2018",
        "test": true,
        "doctest": true
      },
      /* As configurações de perfil para esta unidade.
         Esses valores podem não corresponder ao perfil definido no manifesto.
         As unidades podem usar configurações de perfil modificadas. Por exemplo, a configuração
         "panic" pode ser sobrescrita para testes para forçá-la para "unwind".
      */
      "profile": {
        /* O nome do perfil do qual essas configurações derivam. */
        "name": "dev",
        /* O nível de otimização como uma string. */
        "opt_level": "0",
        /* A configuração de LTO como uma string. */
        "lto": "false",
        /* As unidades de geração de código (codegen units) como um inteiro.
           `null` se dever usar o padrão do compilador.
        */
        "codegen_units": null,
        /* O nível de informações de depuração como um inteiro.
           `null` se dever usar o padrão do compilador (0).
        */
        "debuginfo": 2,
        /* Se debug-assertions estão ou não habilitadas. */
        "debug_assertions": true,
        /* Se overflow-checks estão ou não habilitadas. */
        "overflow_checks": true,
        /* Se rpath está ou não habilitado. */
        "rpath": false,
        /* Se incremental está ou não habilitado. */
        "incremental": true,
        /* A estratégia de pânico, "unwind" ou "abort". */
        "panic": "unwind"
      },
      /* Para qual plataforma este target está sendo compilado.
         Um valor `null` indica que é para o host.
         Caso contrário, é uma string da tupla de target (como
         "x86_64-unknown-linux-gnu").
      */
      "platform": null,
      /* O "modo" desta unidade. Valores válidos:

         * "test" --- Compila usando `rustc` como um teste.
         * "build" --- Compila usando `rustc`.
         * "check" --- Compila usando `rustc` no modo "check".
         * "doc" --- Compila usando `rustdoc`.
         * "doctest" --- Testa usando `rustdoc`.
         * "run-custom-build" --- Representa a execução de um script de build.
      */
      "mode": "build",
      /* Array de features habilitadas nesta unidade como strings. */
      "features": ["somefeat"],
      /* Se esta é ou não uma unidade da biblioteca padrão,
         parte da feature instável build-std.
         Se não definido, trate como `false`.
      */
      "is_std": false,
      /* Array de dependências desta unidade. */
      "dependencies": [
        {
          /* Índice no array "units" para a dependência. */
          "index": 1,
          /* O nome pelo qual esta dependência será referenciada. */
          "extern_crate_name": "unicode_xid",
          /* Se esta dependência é ou não "public",
             parte da feature instável public-dependency.
             Se não definido, a feature public-dependency não está habilitada.
          */
          "public": false,
          /* Se esta dependência é ou não injetada no prelúdio,
             atualmente usada pela feature build-std.
             Se não definido, trate como `false`.
          */
          "noprelude": false
        }
      ]
    },
    // ...
  ],
  /* Array de índices no array "units" que são as "raízes" do
     grafo de dependências.
  */
  "roots": [0],
}
```

<a id="profile-rustflags-option"></a>
## Opção `rustflags` de perfil
* Issue Original: [rust-lang/cargo#7878](https://github.com/rust-lang/cargo/issues/7878)
* Tracking Issue: [rust-lang/cargo#10271](https://github.com/rust-lang/cargo/issues/10271)

Esta *feature* fornece uma nova opção na seção `[profile]` para especificar flags
que são passadas diretamente para o `rustc`.
Ela pode ser habilitada assim:

```toml
cargo-features = ["profile-rustflags"]

[package]
# ...

[profile.release]
rustflags = [ "-C", "..." ]
```

Para definir isso em um perfil na configuração do Cargo, você precisa usar
`-Z profile-rustflags` ou a tabela `[unstable]` para habilitá-la. Por exemplo:

```toml
# .cargo/config.toml
[unstable]
profile-rustflags = true

[profile.release]
rustflags = [ "-C", "..." ]
```

<a id="profile-hint-mostly-unused-option"></a>
## Opção `hint-mostly-unused` de perfil
* Tracking Issue: [#15644](https://github.com/rust-lang/cargo/issues/15644)

Esta *feature* fornece uma nova opção na seção `[profile]` para habilitar a
opção `hint-mostly-unused` do `rustc`. Isso é útil principalmente para habilitar em
dependências específicas:

```toml
[profile.dev.package.huge-mostly-unused-dependency]
hint-mostly-unused = true
```

Para habilitar esta *feature*, passe `-Zprofile-hint-mostly-unused`. No entanto, como
esta opção é uma dica (*hint*), usá-la sem passar `-Zprofile-hint-mostly-unused`
apenas emitirá um aviso e ignorará a opção de perfil. Versões do Cargo anteriores à
introdução desta *feature* emitirão um aviso de "unused manifest key" (chave de manifesto não utilizada), mas
funcionarão sem gerar erro. Isso permite usar a dica no
`Cargo.toml` de um *crate* sem exigir o uso de um Cargo mais recente para compilá-lo.

Um *crate* também pode fornecer essa dica automaticamente para os *crates* que dependem dele,
usando a tabela `[hints]` (que da mesma forma será ignorada por versões mais antigas do Cargo):

```toml
[hints]
mostly-unused = true
```

Isso fará com que o *crate* adote `hint-mostly-unused` por padrão, a menos que seja sobrescrito
via `profile`, que tem precedência e que só pode ser especificado no
*crate* de nível superior que está sendo compilado.

<a id="documentation-updates"></a>
### Atualizações na documentação

#### hint-mostly-unused

*como uma nova [entrada de "Configurações de perfil"](./profiles.html#profile-settings)*

A configuração `hint-mostly-unused` controla a [flag `-Zhint-mostly-unused`][`-Zhint-mostly-unused` flag],
que indica que a maior parte da superfície de API de um *crate* ficará sem uso por qualquer coisa
que dependa dele. Essa dica pode acelerar o build ao tentar minimizar
o tempo de compilação para itens que não são usados de forma alguma. A aplicação incorreta a *crates*
que não atendem a esse critério pode deixar o build mais lento em vez de
acelerá-lo.

As opções válidas são:

* `true`: habilitado
* `false`: desabilitado

O padrão é a [dica `mostly-unused`](#mostly-unused) do *crate*, ou `false`
se o *crate* não definir a dica.

Isso é útil principalmente para habilitar em dependências específicas:

```toml
[profile.dev.package.huge-mostly-unused-dependency]
hint-mostly-unused = true
```

O lint [`blanket_hint_mostly_unused`] emite um aviso quando essa configuração é aplicada a
todas as dependências.

[`-Zhint-mostly-unused` flag]: https://doc.rust-lang.org/unstable-book/compiler-flags/hint-mostly-unused.html
[`blanket_hint_mostly_unused`]: lints.md#blanket_hint_mostly_unused

#### `mostly-unused`

*como uma nova subseção de ["A seção `[hints]`"](./manifest.html#the-hints-section),
que ganharia uma subseção por dica*

A dica `mostly-unused` indica que a maior parte da superfície de API deste *crate*
ficará sem uso por qualquer coisa que dependa dele. Um *crate* pode fornecer essa dica
automaticamente para os *crates* que dependem dele:

```toml
# No Cargo.toml de example-dependency
[hints]
mostly-unused = true
```

Isso fará com que o *crate* adote por padrão
[`hint-mostly-unused`](#hint-mostly-unused). Uma configuração `hint-mostly-unused` em
um [perfil](profiles.md) tem precedência sobre a dica. Apenas o `Cargo.toml` da raiz
do *workspace* e a [configuração do Cargo](config.md#profile) podem definir
perfis:

```toml
# Este package usa a maior parte de `example-dependency`, portanto a dica não se aplica.
[profile.dev.package.example-dependency]
hint-mostly-unused = false
```

Os valores válidos são `true` e `false`. O Cargo emite um aviso e ignora qualquer
outro valor.

Uma dica aplica-se apenas ao *package* que a define, não às suas dependências.

Use essa dica apenas quando esperar que a maioria dos dependentes utilize uma pequena parte do
*crate*. Caso contrário, a dica pode tornar os builds deles mais lentos.

<a id="package-min-opt-level-hint"></a>
## Dica `min-opt-level` de *package*
* Tracking Issue: [#17334](https://github.com/rust-lang/cargo/issues/17334)
* RFC: [#3924](https://github.com/rust-lang/rfcs/pull/3924)

Esta *feature* adiciona a chave `min-opt-level` à tabela `[hints]`. Ela permite que um
*package* defina o nível mínimo de otimização que o Cargo usará para compilá-lo:

```toml
[hints]
min-opt-level = 2
```

Para habilitar esta *feature*, passe `-Zhint-min-opt-level`. Sem a flag, o Cargo
emite um aviso e ignora a dica. Versões do Cargo anteriores à introdução desta
*feature* emitirão um aviso de "unused manifest key" (chave de manifesto não utilizada), mas funcionarão
sem gerar erro. Isso significa que usar a dica não altera a MSRV do *package*.

<a id="documentation-updates-1"></a>
### Atualizações na documentação

#### `min-opt-level`

*como uma nova subseção de ["A seção `[hints]`"](./manifest.html#the-hints-section),
que ganharia uma subseção por dica*

A dica `min-opt-level` define o menor [`opt-level`](profiles.md#opt-level)
que o Cargo usará para compilar este *package*. Alguns *packages* são muito lentos sem
otimização, ou levam mais tempo para compilar sem ela. Esse tipo de *package* pode solicitar um
nível mínimo de otimização:

```toml
# No Cargo.toml de example-dependency
[hints]
min-opt-level = 2
```

Os valores válidos são `0`, `1`, `2` e `3`. O Cargo emite um aviso e ignora qualquer
outro valor. Os níveis `"s"` e `"z"` não são válidos, pois não podem ser
comparados com os níveis numéricos, e o *package* de nível superior está em melhor
posição para escolhê-los.

Quando o [perfil](profiles.md) selecionado tem um `opt-level` menor que a dica,
o Cargo compila o *package* no nível indicado pela dica. Quando o perfil tem um
`opt-level` maior, o Cargo mantém o nível mais alto. Isso vale tanto se o
`opt-level` do perfil for o padrão quanto se tiver sido definido pelo usuário. Também se aplica ao
padrão `opt-level = 0` para
[dependências de build](profiles.md#build-dependencies).

O *package* de nível superior pode sobrescrever uma dica com uma [sobrescrita](profiles.md#overrides) de
perfil. Qualquer `opt-level` definido em uma tabela `package`, no
*package* `"*"` ou na tabela `build-override` tem precedência sobre a
dica. Definir `opt-level = "s"` ou `"z"` no perfil também tem precedência,
porque um *package* que otimiza para tamanho geralmente deseja que suas dependências façam
o mesmo.

```toml
# Não reduz o `opt-level` abaixo da dica de uma dependência.
[profile.dev]
opt-level = 0

# Sobrescreve a dica para o package `example-dependency`.
[profile.dev.package.example-dependency]
opt-level = 0

# Sobrescreve a dica para todas as dependências.
[profile.dev.package."*"]
opt-level = 1
```

Uma dica aplica-se apenas ao *package* que a define, não às suas dependências. Se
o código lento estiver em uma dependência, essa dependência precisará definir sua própria dica.

Use esta dica apenas quando otimizar o *package* tornar um build completo mais rápido, ou
quando o *package* for muitas vezes mais lento sem otimização.

## rustdoc-map
* Tracking Issue: [#8296](https://github.com/rust-lang/cargo/issues/8296)

Esta *feature* adiciona configurações que são passadas para o `rustdoc` para que
ele possa gerar links para dependências cuja documentação está hospedada em outro lugar
quando a dependência não é documentada localmente. Primeiro, adicione isto a `.cargo/config`:

```toml
[doc.extern-map.registries]
crates-io = "https://docs.rs/"
```

Em seguida, ao gerar a documentação, use as seguintes flags para fazer com que os links
para dependências apontem para [docs.rs](https://docs.rs/):

```console
cargo +nightly doc --no-deps -Zrustdoc-map
```

A tabela `registries` contém um mapeamento do nome do *registry* para a URL de
destino do link. A URL pode ter os marcadores `{pkg_name}` e `{version}`, que serão
substituídos pelos valores correspondentes. Se nenhum deles for especificado, o Cargo
anexa `{pkg_name}/{version}/` ao final da URL por padrão.

Outra opção de configuração está disponível para redirecionar links da biblioteca padrão. Por
padrão, o `rustdoc` cria links para <https://doc.rust-lang.org/nightly/>. Para
alterar esse comportamento, use a configuração `doc.extern-map.std`:

```toml
[doc.extern-map]
std = "local"
```

Um valor de `"local"` significa criar links para a documentação encontrada no sysroot do
`rustc`. Se você estiver usando `rustup`, essa documentação pode ser instalada com
`rustup component add rust-docs`.

O valor padrão é `"remote"`.

O valor também pode receber uma URL para um local personalizado.

## per-package-target
* Tracking Issue: [#9406](https://github.com/rust-lang/cargo/pull/9406)
* Pull Request Original: [#9030](https://github.com/rust-lang/cargo/pull/9030)
* Issue Original: [#7004](https://github.com/rust-lang/cargo/pull/7004)

A *feature* `per-package-target` adiciona duas chaves ao manifesto (`Cargo.toml`):
`package.default-target` e `package.forced-target`. A primeira faz com que
o *package* seja compilado por padrão (ou seja, quando nenhum argumento `--target` é
passado) para algum *target*. A segunda faz com que o *package* seja sempre
compilado para o *target*.

Exemplo:

```toml
[package]
forced-target = "wasm32-unknown-unknown"
```

Neste exemplo, o *crate* é sempre compilado para
`wasm32-unknown-unknown`, por exemplo, porque será usado
como um plugin para um programa principal que executa no host (ou no *target*
fornecido na linha de comando).

## artifact-dependencies

* Tracking Issue: [#9096](https://github.com/rust-lang/cargo/pull/9096)
* Pull Request Original: [#9992](https://github.com/rust-lang/cargo/pull/9992)

Dependências de artefato (*artifact dependencies*) permitem que *packages* do Cargo dependam de *crates* `bin`, `cdylib` e `staticlib`,
e usem os artefatos compilados por esses *crates* em tempo de compilação.

Execute o `cargo` com `-Z bindeps` para habilitar esta funcionalidade.

<a id="artifact-dependencies-dependency-declarations"></a>
### artifact-dependencies: Declarações de dependência

As dependências de artefato adicionam as seguintes chaves a uma declaração de dependência no `Cargo.toml`:

- `artifact` --- Especifica o [Alvo (*Target*) do Cargo](cargo-targets.md) a ser compilado.
  Normalmente, sem este campo, o Cargo compilará apenas o alvo `[lib]` de uma dependência.
  Este campo permite especificar qual alvo (*target*) será compilado e disponibilizado como binário em tempo de build:

  * `"bin"` --- Binários executáveis compilados, correspondendo a todas as seções `[[bin]]` no manifesto da dependência.
  * `"bin:<bin-name>"` --- Binário executável compilado, correspondendo a um alvo binário específico indicado pelo `<bin-name>` informado.
  * `"cdylib"` --- Uma biblioteca dinâmica compatível com C, correspondendo a uma seção `[lib]` com `crate-type = ["cdylib"]` no manifesto da dependência.
  * `"staticlib"` --- Uma biblioteca estática compatível com C, correspondendo a uma seção `[lib]` com `crate-type = ["staticlib"]` no manifesto da dependência.

  O valor de `artifact` pode ser uma string, ou pode ser um array de strings para especificar múltiplos alvos (*targets*).

  Exemplo:

  ```toml
  [dependencies]
  bar = { version = "1.0", artifact = "staticlib" }
  zoo = { version = "1.0", artifact = ["bin:cat", "bin:dog"]}
  ```

- `lib` --- Este é um valor booleano que indica se a biblioteca da dependência também deve ou não ser compilada como uma dependência `lib` normal do Rust.
  Este campo só pode ser especificado quando `artifact` é especificado.

  O padrão para este campo é `false` quando `artifact` é especificado.
  Se for definido como `true`, o alvo `[lib]` da dependência também será compilado para a plataforma de *target* para a qual o *package* declarante está sendo compilado.
  Isso permite que o *package* use a dependência a partir do código Rust como uma dependência normal, além de uma dependência de artefato.

  Exemplo:

  ```toml
  [dependencies]
  bar = { version = "1.0", artifact = "bin", lib = true }
  ```

- `target` --- A plataforma de *target* para a qual compilar a dependência.
  Este campo só pode ser especificado quando `artifact` é especificado.

  O padrão quando não especificado depende do tipo da dependência.
  Para dependências de build, ela será compilada para o *target* do host.
  Para todas as outras dependências, ela será compilada para os mesmos *targets* para os quais o *package* declarante está sendo compilado.

  Para uma dependência de build, isso também pode receber o valor especial `"target"`, que significa compilar a dependência para os mesmos *targets* para os quais o *package* está sendo compilado.

  ```toml
  [build-dependencies]
  bar = { version = "1.0", artifact = "cdylib", target = "wasm32-unknown-unknown"}
  same-target = { version = "1.0", artifact = "bin", target = "target" }
  ```

<a id="artifact-dependencies-environment-variables"></a>
### artifact-dependencies: Variáveis de ambiente

Após compilar uma dependência de artefato, o Cargo fornece as seguintes variáveis de ambiente que você pode usar para acessar o artefato:

- `CARGO_<ARTIFACT-TYPE>_DIR_<DEP>` --- Este é o diretório que contém todos os artefatos da dependência.

  `<ARTIFACT-TYPE>` é o `artifact` especificado para a dependência (em maiúsculas, como `CDYLIB`, `STATICLIB` ou `BIN`) e `<DEP>` é o nome da dependência.
  Assim como em outras variáveis de ambiente do Cargo, nomes de dependências são convertidos para maiúsculas, com traços substituídos por sublinhados.

  Se o seu manifesto renomear a dependência, `<DEP>` corresponde ao nome que você especificar, não ao nome original do *package*.

- `CARGO_<ARTIFACT-TYPE>_FILE_<DEP>_<NAME>` --- Este é o caminho completo para o artefato.

  `<ARTIFACT-TYPE>` é o `artifact` especificado para a dependência (em maiúsculas como acima), `<DEP>` é o nome da dependência (transformado como acima) e `<NAME>` é o nome do artefato da dependência.

  Observe que `<NAME>` não é modificado de forma alguma em relação ao `name` especificado no *crate* que fornece o artefato, ou ao nome do *crate* se não especificado; por exemplo, pode estar em minúsculas ou conter traços.

  Por conveniência, se o nome do artefato corresponder ao nome original do *package*, o Cargo fornece adicionalmente uma cópia desta variável com o sufixo `_<NAME>` omitido.
  Por exemplo, se o *crate* `cmake` fornece um binário chamado `cmake`, o Cargo fornece tanto `CARGO_BIN_FILE_CMAKE` quanto `CARGO_BIN_FILE_CMAKE_cmake`.

Para cada tipo de dependência, essas variáveis são fornecidas à mesma parte do processo de build que tem acesso àquele tipo de dependência:

- Para *build-dependencies*, essas variáveis são fornecidas ao script `build.rs` e podem ser acessadas usando [`std::env::var_os`](https://doc.rust-lang.org/std/env/fn.var_os.html).
  (Como acontece com qualquer caminho de arquivo do sistema operacional, estes podem ou não ser UTF-8 válidos.)
- Para dependências normais, essas variáveis são fornecidas durante a compilação do *crate* e podem ser acessadas usando a macro [`env!`].
- Para *dev-dependencies*, essas variáveis são fornecidas durante a compilação de exemplos, testes e benchmarks e podem ser acessadas usando a macro [`env!`].

[`env!`]: https://doc.rust-lang.org/std/macro.env.html

<a id="artifact-dependencies-examples"></a>
### artifact-dependencies: Exemplos

<a id="example-use-a-binary-executable-from-a-build-script"></a>
#### Exemplo: usar um executável binário em um script de build

No arquivo `Cargo.toml`, você pode especificar uma dependência de um binário para disponibilizá-lo em um script de build:

```toml
[build-dependencies]
some-build-tool = { version = "1.0", artifact = "bin" }
```

Então, dentro do script de build, o binário pode ser executado em tempo de build:

```rust,ignore
fn main() {
    let build_tool = std::env::var_os("CARGO_BIN_FILE_SOME_BUILD_TOOL").unwrap();
    let status = std::process::Command::new(build_tool)
        .arg("do-stuff")
        .status()
        .unwrap();
    if !status.success() {
        eprintln!("failed!");
        std::process::exit(1);
    }
}
```

<a id="example-use-cdylib-artifact-in-build-script"></a>
#### Exemplo: usar artefato _cdylib_ em script de build

O `Cargo.toml` no *package* consumidor, compilando a biblioteca `bar` como `cdylib`
para um *target* de build específico…

```toml
[build-dependencies]
bar = { artifact = "cdylib", version = "1.0", target = "wasm32-unknown-unknown" }
```

…junto com o script de build em `build.rs`.

```rust,ignore
fn main() {
    wasm::run_file(std::env::var("CARGO_CDYLIB_FILE_BAR").unwrap());
}
```

<a id="example-use-binary-artifact-and-its-library-in-a-binary"></a>
#### Exemplo: usar artefato _binário_ e sua biblioteca em um binário

O `Cargo.toml` no *package* consumidor, compilando o binário `bar` para inclusão
como artefato enquanto também o disponibiliza como biblioteca…

```toml
[dependencies]
bar = { artifact = "bin", version = "1.0", lib = true }
```

…junto com o executável usando `main.rs`.

```rust,ignore
fn main() {
    bar::init();
    command::run(env!("CARGO_BIN_FILE_BAR"));
}
```

## publish-timeout
* Tracking Issue: [11222](https://github.com/rust-lang/cargo/issues/11222)

A chave `publish.timeout` em um arquivo de configuração pode ser usada para controlar quanto tempo
o `cargo publish` aguarda entre o envio de um *package* ao *registry* e sua disponibilização
no índice local.

Um tempo limite de `0` impede que qualquer verificação ocorra. O padrão atual é
de `60` segundos.

Ela exige que a opção de linha de comando `-Zpublish-timeout` seja definida.

```toml
# config.toml
[publish]
timeout = 300  # em segundos
```

## `cargo config`

* Issue Original: [#2362](https://github.com/rust-lang/cargo/issues/2362)
* Tracking Issue: [#9301](https://github.com/rust-lang/cargo/issues/9301)

O subcomando `cargo config` fornece uma maneira de exibir os arquivos de
configuração que o Cargo carrega. Atualmente ele inclui o subcomando `get`, que
pode receber um valor de configuração opcional para exibir.

```console
cargo +nightly -Zunstable-options config get build.rustflags
```

Se nenhum valor de configuração for incluído, ele exibirá todos os valores de configuração. Veja a
saída de `--help` para mais opções disponíveis.

## rustc `--print`

* Tracking Issue: [#9357](https://github.com/rust-lang/cargo/issues/9357)

`cargo rustc --print=VAL` encaminha a flag `--print` para o `rustc` para
extrair informações do `rustc`. Isso executa o `rustc` com a flag
[`--print`](https://doc.rust-lang.org/rustc/command-line-arguments.html#--print-print-compiler-information)
correspondente e, em seguida, sai imediatamente sem compilar. Expor isso como uma flag
do Cargo permite que o Cargo injete o *target* correto e as `RUSTFLAGS` com base na
configuração atual.

O caso de uso principal é executar `cargo rustc --print=cfg` para obter valores de configuração
para o *target* apropriado e influenciados por quaisquer outras `RUSTFLAGS`.


<a id="different-binary-name"></a>
## Nome de binário diferente

* Tracking Issue: [#9778](https://github.com/rust-lang/cargo/issues/9778)
* PR: [#9627](https://github.com/rust-lang/cargo/pull/9627)

A *feature* `different-binary-name` permite definir o nome do arquivo do binário sem ter que obedecer às
restrições impostas aos nomes de *crates*. Por exemplo, o nome do *crate* deve usar apenas caracteres `alfanuméricos`
ou `-` ou `_`, e não pode ficar vazio.

O parâmetro `filename` **não** deve incluir a extensão do binário; o `cargo` descobrirá a extensão
apropriada e a usará para o binário por conta própria.

O parâmetro `filename` está disponível apenas na seção `[[bin]]` do manifesto (`Cargo.toml`).

```toml
cargo-features = ["different-binary-name"]

[package]
name =  "foo"
version = "0.0.1"

[[bin]]
name = "foo"
filename = "007bar"
path = "src/main.rs"
```

## scrape-examples

* RFC: [#3123](https://github.com/rust-lang/rfcs/pull/3123)
* Tracking Issue: [#9910](https://github.com/rust-lang/cargo/issues/9910)

A flag `-Z rustdoc-scrape-examples` instrui o Rustdoc a procurar por chamadas a funções nos *crates* do *workspace* atual.
Esses locais de chamada (*call-sites*) são então incluídos como documentação. Você pode usar a flag
assim:

```console
cargo doc -Z unstable-options -Z rustdoc-scrape-examples
```

Por padrão, o Cargo coletará exemplos dos alvos de exemplo dos *packages* que estão sendo documentados.
Você pode habilitar ou desabilitar alvos individualmente com a flag `doc-scrape-examples`, por exemplo:

```toml
# Habilita a coleta de exemplos de uma biblioteca
[lib]
doc-scrape-examples = true

# Desabilita a coleta de exemplos de um alvo de exemplo
[[example]]
name = "my-example"
doc-scrape-examples = false
```

**Nota sobre testes:** habilitar `doc-scrape-examples` em alvos de teste atualmente não terá nenhum efeito. A coleta
de exemplos a partir de testes está em desenvolvimento.

**Nota sobre dev-dependencies:** documentar uma biblioteca normalmente não exige as *dev-dependencies* do *crate*. No entanto,
alvos de exemplo exigem *dev-deps*. Para compatibilidade com versões anteriores, `-Z rustdoc-scrape-examples` *não* introduzirá um
requisito de *dev-deps* para o `cargo doc`. Portanto, exemplos *não* serão coletados de alvos de exemplo nas
seguintes condições:

1. Nenhum alvo sendo documentado exige *dev-deps*, E
2. Pelo menos um *crate* com alvos sendo documentados possui *dev-deps*, E
3. O parâmetro `doc-scrape-examples` não está definido ou é `false` para todos os alvos `[[example]]`.

Se você quiser que exemplos sejam coletados dos alvos de exemplo, não deverá satisfazer uma das condições acima.
Por exemplo, você pode definir `doc-scrape-examples` como `true` para um alvo de exemplo, e isso sinaliza ao Cargo que
você concorda que *dev-deps* sejam compiladas para `cargo doc`.

<a id="output-format-for-rustdoc"></a>
## `output-format` para rustdoc

* Tracking Issue: [#13283](https://github.com/rust-lang/cargo/issues/13283)

Esta flag determina o formato de saída de `cargo rustdoc` e `cargo doc`, aceitando `html` ou `json`, fornecendo às ferramentas uma maneira de utilizar o [formato JSON experimental do rustdoc](https://doc.rust-lang.org/nightly/nightly-rustc/rustdoc_json_types/).

Você pode usar a flag assim:

```console
cargo rustdoc -Z unstable-options --output-format json
cargo doc -Z unstable-options --output-format json
```

## codegen-backend

A *feature* `codegen-backend` torna possível selecionar o backend de geração de código (*codegen*) usado pelo `rustc` usando um perfil.

Exemplo:

```toml
[package]
name = "foo"

[dependencies]
serde = "1.0.117"

[profile.dev.package.foo]
codegen-backend = "cranelift"
```

Para definir isso em um perfil na configuração do Cargo, você precisa usar
`-Z codegen-backend` ou a tabela `[unstable]` para habilitá-la. Por exemplo:

```toml
# .cargo/config.toml
[unstable]
codegen-backend = true

[profile.dev.package.foo]
codegen-backend = "cranelift"
```

## gitoxide

* Tracking Issue: [#11813](https://github.com/rust-lang/cargo/issues/11813)

Com a *feature* instável `'gitoxide'`, todas ou as operações git especificadas serão executadas pelo
*crate* `gitoxide` em vez do `git2`.

Enquanto `-Zgitoxide` habilita todas as *features* implementadas atualmente, você pode selecionar individualmente operações git
para executar com `gitoxide` usando a sintaxe `-Zgitoxide=operation[,operationN]`.

Operações válidas são as seguintes:

* `fetch` - Todas as buscas (*fetches*) são feitas com `gitoxide`, o que inclui dependências git bem como o índice de *crates*.
* `checkout` *(planejado)* - faz checkout da árvore de trabalho (*worktree*), com suporte a filtros e submódulos.

## git

* Tracking Issue: [#13285](https://github.com/rust-lang/cargo/issues/13285)

Com a *feature* instável `'git'`, tanto `gitoxide` quanto `git2` realizarão buscas rasas (*shallow fetches*) do índice de
*crates* e das dependências git.

Enquanto `-Zgit` habilita todas as *features* implementadas atualmente, você pode selecionar individualmente
operações com a sintaxe `-Zgit=operation[,operationN]`.

Operações válidas são as seguintes:

* `shallow-index` - realiza um clone raso (*shallow clone*) do índice.
* `shallow-deps` - realiza um clone raso de dependências git.
* `checkout` - faz checkout de dependências git com a CLI do `git`
* `resolve-ref` - resolve referências git (branches, tags, revs) com a CLI do `git`

**Detalhes sobre clones rasos**

* Para habilitar clones rasos, adicione `-Zgit=shallow-deps` para buscar dependências git ou `-Zgit=shallow-index` para buscar o índice do *registry*.
* Repositórios git clonados e com checkout raso residem em seus próprios diretórios com o sufixo `-shallow`, ou seja,
  - `~/.cargo/registry/index/*-shallow`
  - `~/.cargo/git/db/*-shallow`
  - `~/.cargo/git/checkouts/*-shallow`
* Quando a *feature* instável está ativada, buscar/clonar um repositório git é sempre uma busca rasa (*shallow fetch*). Isso equivale aproximadamente a `git fetch --depth 1` em todo lugar.
* Mesmo com a presença de `Cargo.lock` ou especificando um commit `{ rev = "…" }`, o `gitoxide` e a `libgit2` ainda são inteligentes o suficiente para fazer busca rasa sem remover o modo raso (*unshallowing*) do repositório existente.

## script

* Tracking Issue: [#12207](https://github.com/rust-lang/cargo/issues/12207)

O Cargo pode executar arquivos `.rs` diretamente assim:
```console
$ cargo +nightly -Zscript file.rs
```
onde `file.rs` pode ser tão simples quanto:
```rust
fn main() {}
```

Um usuário pode, opcionalmente, especificar um manifesto em uma cerca de código `cargo` em um comentário no nível do módulo, como:
````rust,ignore
#!/usr/bin/env -S cargo +nightly -Zscript
---cargo
[dependencies]
clap = { version = "4.2", features = ["derive"] }
---

use clap::Parser;

#[derive(Parser, Debug)]
#[clap(version)]
struct Args {
    #[clap(short, long, help = "Path to config")]
    config: Option<std::path::PathBuf>,
}

fn main() {
    let args = Args::parse();
    println!("{:?}", args);
}
````

<a id="single-file-packages"></a>
### *Packages* de arquivo único

Além dos atuais *packages* de múltiplos arquivos (arquivo `Cargo.toml` com outros arquivos `.rs`),
estamos adicionando o conceito de *packages* de arquivo único que podem conter um
manifesto incorporado. Não há nenhuma distinção obrigatória entre um *package* `.rs` de arquivo
único e qualquer outro arquivo `.rs`.

*Packages* de arquivo único podem ser selecionados via `--manifest-path`, como
`cargo test --manifest-path foo.rs`. Diferentemente do `Cargo.toml`, esses arquivos não podem ser descobertos automaticamente.

Um *package* de arquivo único pode conter um manifesto incorporado. Um manifesto incorporado
é armazenado usando `TOML` no "frontmatter" do Rust, uma cerca de código markdown com `cargo`
no início da *infostring* no topo do arquivo.

Campos de manifesto inferidos / padrão:
- `package.name = <slugified file stem>`
- `package.edition = <current>` para evitar ter que adicionar sempre um manifesto
  incorporado ao custo de potencialmente quebrar scripts em atualizações do Rust
  - Emite um aviso quando `edition` não é especificada para conscientizar sobre isso

Campos de manifesto não permitidos:
- `[workspace]`, `[lib]`, `[[bin]]`, `[[example]]`, `[[test]]`, `[[bench]]`
- `package.workspace`, `package.build`, `package.links`, `package.autolib`, `package.autobins`, `package.autoexamples`, `package.autotests`, `package.autobenches`

O `CARGO_TARGET_DIR` padrão para *packages* de arquivo único fica em `$CARGO_HOME/target/<hash>`:
- Evita conflitos quando múltiplos *packages* de arquivo único estão no mesmo diretório
- Evita problemas quando o diretório pai do *package* de arquivo único é somente leitura
- Evita poluir o diretório do usuário

O arquivo de trava (*lockfile*) para *packages* de arquivo único será colocado em `CARGO_TARGET_DIR`. No
futuro, quando *workspaces* forem suportados, isso permitirá que o usuário tenha um
arquivo de trava persistente.

<a id="manifest-commands"></a>
### Comandos de manifesto

Você pode passar um manifesto diretamente para o comando `cargo`, sem um subcomando,
como `foo/Cargo.toml` ou um *package* de arquivo único como `foo.rs`. Isso se destina principalmente
a ser colocado em linhas `#!`.

A precedência para interpretar `cargo <subcommand>` é
1. Comandos embutidos ou (*xor*) *packages* de arquivo único
2. Aliases
3. Subcomandos externos

Um parâmetro é identificado como um comando de manifesto se tiver um dos seguintes:
- Separadores de caminho
- Uma extensão `.rs`
- O nome do arquivo é `Cargo.toml`

Diferenças entre `cargo run --manifest-path <path>` e `cargo <path>`
- `cargo <path>` executa com a configuração para `<path>` e não para o diretório atual, mais parecido com `cargo install --path <path>`
- `cargo <path>` está em um nível de verbosidade abaixo do padrão normal. Passe `-v` para obter a saída normal.

Ao executar um *package* com um manifesto incorporado,
[`arg0`](https://doc.rust-lang.org/std/os/unix/process/trait.CommandExt.html#tymethod.arg0) será o caminho do script.
Para obter o caminho do executável, veja [`current_exe`](https://doc.rust-lang.org/std/env/fn.current_exe.html).

<a id="documentation-updates-2"></a>
### Atualizações na Documentação

## gc

* Tracking Issue: [#12633](https://github.com/rust-lang/cargo/issues/12633)

A flag `-Zgc` é usada para habilitar certas *features* relacionadas à coleta de lixo (*garbage collection*) do cache global do Cargo dentro do diretório home do Cargo.

<a id="automatic-gc-configuration"></a>
#### Configuração automática de gc

A flag `-Zgc` permitirá que o Cargo leia opções extras de configuração relacionadas à coleta de lixo.
As configurações disponíveis são:

```toml
# Exemplo de arquivo config.toml.

# Subtabela para definir configurações específicas de limpeza do cache global.
[cache.global-clean]
# Qualquer item mais antigo que esta duração será excluído no cache de código-fonte.
max-src-age = "1 month"
# Qualquer item mais antigo que esta duração será excluído no cache de crates compactados.
max-crate-age = "3 months"
# Qualquer índice mais antigo que esta duração será excluído do cache de índices.
max-index-age = "3 months"
# Qualquer checkout git mais antigo que esta duração será excluído do cache de checkouts.
max-git-co-age = "1 month"
# Qualquer clone git mais antigo que esta duração será excluído do cache do git.
max-git-db-age = "3 months"
```

Observe que a opção [`cache.auto-clean-frequency`] foi estabilizada no Rust 1.88.

[`cache.auto-clean-frequency`]: config.md#cacheauto-clean-frequency

<a id="manual-garbage-collection-with-cargo-clean"></a>
### Coleta de lixo manual com `cargo clean`

A exclusão manual pode ser feita com o comando `cargo clean gc -Zgc`.
A exclusão do conteúdo do cache pode ser realizada passando uma das opções de cache:

- `--max-src-age=DURATION` --- Exclui arquivos do cache de código-fonte que não foram usados desde a idade informada.
- `--max-crate-age=DURATION` --- Exclui arquivos do cache de *crates* que não foram usados desde a idade informada.
- `--max-index-age=DURATION` --- Exclui índices de *registry* que não foram usados desde a idade informada (incluindo seus arquivos `.crate` e `src`).
- `--max-git-co-age=DURATION` --- Exclui checkouts de dependências git que não foram usados desde a idade informada.
- `--max-git-db-age=DURATION` --- Exclui clones de dependências git que não foram usados desde a idade informada.
- `--max-download-age=DURATION` --- Exclui quaisquer dados de cache baixados que não foram usados desde a idade informada.
- `--max-src-size=SIZE` --- Exclui os arquivos mais antigos do cache de código-fonte até que o cache fique abaixo do tamanho informado.
- `--max-crate-size=SIZE` --- Exclui os arquivos mais antigos do cache de *crates* até que o cache fique abaixo do tamanho informado.
- `--max-git-size=SIZE` --- Exclui os caches de dependências git mais antigos até que o cache fique abaixo do tamanho informado.
- `--max-download-size=SIZE` --- Exclui os dados de cache baixados mais antigos até que o cache fique abaixo do tamanho informado.

Uma `DURATION` é especificada na forma "N seconds/minutes/days/weeks/months", onde N é um inteiro.

Um `SIZE` é especificado na forma "N *suffix*", onde *suffix* é B, kB, MB, GB, kiB, MiB ou GiB, e N é um número inteiro ou de ponto flutuante. Se nenhum sufixo for especificado, o número representa a quantidade de bytes.

```sh
cargo clean gc -Zgc
cargo clean gc -Zgc --max-download-age=1week
cargo clean gc -Zgc --max-git-size=0 --max-download-size=100MB
```

## open-namespaces

* Tracking Issue: [#13576](https://github.com/rust-lang/cargo/issues/13576)

Permite que múltiplos *packages* participem do mesmo namespace de API

Isso pode ser habilitado assim:
```toml
cargo-features = ["open-namespaces"]

[package]
# ...
```

## panic-immediate-abort

* Tracking Issue: [#16042](https://github.com/rust-lang/cargo/issues/16042)
* Tracking Issue Upstream: [rust-lang/rust#147286](https://github.com/rust-lang/rust/issues/147286)

Estende a configuração de perfil `panic` para oferecer suporte à estratégia de pânico
[`immediate-abort`](https://doc.rust-lang.org/rustc/codegen-options/index.html#panic).
Isso pode ser habilitado assim:

```toml
# Cargo.toml
cargo-features = ["panic-immediate-abort"]

[package]
# ...

[profile.release]
panic = "immediate-abort"
```

Para definir isso em um perfil na configuração do Cargo,
você precisa usar a flag de CLI `-Z panic-immediate-abort`
ou a tabela `[unstable]` para habilitá-la.
Por exemplo,

```toml
# .cargo/config.toml
[unstable]
panic-immediate-abort = true

[profile.release]
panic = "immediate-abort"
```

## fine-grain-locking

* Tracking Issue: [#4282](https://github.com/rust-lang/cargo/issues/4282)

Usa bloqueio refinado (*fine-grain locking*) em vez de bloquear todo o cache de build.

<a id="path-bases"></a>
## Bases de Caminho (*Path Bases*)

* Tracking Issue: [#14355](https://github.com/rust-lang/cargo/issues/14355)

Uma dependência `path` pode opcionalmente especificar uma base definindo a chave `base` como
o nome de uma base de caminho da tabela `[path-bases]` na
[configuração](config.md) ou de uma das [bases de caminho embutidas](#built-in-path-bases).
O valor dessa base de caminho é prefixado ao valor de `path` (junto com um separador de caminho,
se necessário) para produzir o local real onde o Cargo procurará pela
dependência.

Por exemplo, se o `Cargo.toml` contiver:

```toml
cargo-features = ["path-bases"]

[dependencies]
foo = { base = "dev", path = "foo" }
```

Dada uma tabela `[path-bases]` na configuração que contenha:

```toml
[path-bases]
dev = "/home/user/dev/rust/libraries/"
```

Isso produzirá uma dependência `path` `foo` localizada em
`/home/user/dev/rust/libraries/foo`.

Bases de caminho podem ser absolutas ou relativas. Bases de caminho relativas são relativas
ao diretório pai do arquivo de configuração que declarou aquela base de caminho.

O nome de uma base de caminho deve usar apenas caracteres [alfanuméricos](https://doc.rust-lang.org/std/primitive.char.html#method.is_alphanumeric)
ou `-` ou `_`, deve começar com um caractere [alfabético](https://doc.rust-lang.org/std/primitive.char.html#method.is_alphabetic)
e não pode ficar vazio.

Se o nome da base de caminho usado em uma dependência não estiver na configuração
nem for uma das bases de caminho embutidas, o Cargo gerará um erro.

<a id="built-in-path-bases"></a>
#### Bases de caminho embutidas

O Cargo fornece bases de caminho implícitas que podem ser usadas sem a necessidade de especificá-las
em uma tabela `[path-bases]`.

* `workspace` - Se um projeto for [um *workspace* ou membro de *workspace*](workspaces.md),
então esta base de caminho é definida como o diretório pai do `Cargo.toml` raiz
do *workspace*.

Se um nome de base de caminho embutida também for declarado na configuração, o Cargo
preferirá o valor da configuração. Isso permite que o Cargo adicione novas bases de caminho
embutidas sem problemas de compatibilidade (pois usos existentes sombrearão o
nome embutido).

## native-completions
* Issue Original: [#6645](https://github.com/rust-lang/cargo/issues/6645)
* Tracking Issue: [#14520](https://github.com/rust-lang/cargo/issues/14520)

Esta *feature* move os scripts de conclusão (*completion*) escritos à mão para Rust nativo, facilitando
adicionar, estender e testar novas conclusões. Esta *feature* é habilitada com o
canal *nightly*, sem exigir opções `-Z` adicionais.

Áreas de interesse especial para feedback
- Argumentos que precisam de escape ou aspas que não são tratados corretamente
- Imprecisões nas informações
- Bugs na análise da linha de comando
- Argumentos que não relatam suas conclusões
- Se um problema conhecido estiver causando dificuldades

O feedback pode ser dividido em
- Quais candidatos de conclusão são relatados
  - Problemas conhecidos: [#14520](https://github.com/rust-lang/cargo/issues/14520), [`A-completions`](https://github.com/rust-lang/cargo/labels/A-completions)
  - [Reportar um problema](https://github.com/rust-lang/cargo/issues/new) ou [discutir o comportamento](https://github.com/rust-lang/cargo/issues/14520)
- Integração com shell, análise da linha de comando e filtragem de conclusões
  - Problemas conhecidos: [clap#3166](https://github.com/clap-rs/clap/issues/3166), [`A-completions` do clap](https://github.com/clap-rs/clap/labels/A-completion)
  - [Reportar um problema](https://github.com/clap-rs/clap/issues/new/choose) ou [discutir o comportamento](https://github.com/clap-rs/clap/discussions/new/choose)

Em caso de dúvida, você pode discutir isso em [#14520](https://github.com/rust-lang/cargo/issues/14520) ou no [zulip](https://rust-lang.zulipchat.com/#narrow/stream/246057-t-cargo)

<a id="how-to-use-native-completions-feature"></a>
### Como usar a *feature* `native-completions`:
- bash:
  Adicione `source <(CARGO_COMPLETE=bash cargo +nightly)` a `~/.local/share/bash-completion/completions/cargo`.

- zsh:
  Adicione `source <(CARGO_COMPLETE=zsh cargo +nightly)` ao seu `.zshrc`.

- fish:
  Adicione `source (CARGO_COMPLETE=fish cargo +nightly | psub)` a `$XDG_CONFIG_HOME/fish/completions/cargo.fish`

- elvish:
  Adicione `eval (E:CARGO_COMPLETE=elvish cargo +nightly | slurp)` a `$XDG_CONFIG_HOME/elvish/rc.elv`

- powershell:
  Adicione `CARGO_COMPLETE=powershell cargo +nightly | Invoke-Expression` a `$PROFILE`.

<a id="feature-unification"></a>
## Unificação de *features*

* RFC: [#3692](https://github.com/rust-lang/rfcs/blob/master/text/3692-feature-unification.md)
* Tracking Issue: [#14774](https://github.com/rust-lang/cargo/issues/14774)

A flag `-Z feature-unification` habilita a opção de configuração `resolver.feature-unification`
para controlar como as *features* são unificadas em um *workspace*.
Se a flag instável `-Z feature-unification` não estiver habilitada,
a configuração `resolver.feature-unification` será ignorada.

### `resolver.feature-unification`

* Tipo: string
* Padrão: `"selected"`
* Ambiente: `CARGO_RESOLVER_FEATURE_UNIFICATION`

Especifica quais *packages* participam da [unificação de *features*](../reference/features.html#feature-unification).

* `selected`: Mescla *features* de dependência de todos os *packages* selecionados para o build atual.
* `workspace`: Mescla *features* de dependência entre todos os membros do *workspace*,
  independentemente de quais *packages* foram selecionados para o build atual.
* `package`: As *features* de dependência são consideradas *package* a *package*,
  preferindo compilações duplicadas de dependências quando conjuntos diferentes de *features* são ativados pelos *packages*.

## lockfile-publish-time

* Issue Original: [#5221](https://github.com/rust-lang/cargo/issues/5221)
* Tracking Issue: [#16271](https://github.com/rust-lang/cargo/issues/16271)

Com `cargo generate-lockfile -Zunstable-options --publish-time <time>`,
a resolução de *packages* não considerará nenhum *package* mais recente que o horário especificado.

<a id="package-message-format"></a>
## Formato de mensagem do *package*

* Issue Original: [#11666](https://github.com/rust-lang/cargo/issues/11666)
* Tracking Issue: [#15353](https://github.com/rust-lang/cargo/issues/15353)

A flag `--message-format` em `cargo package` controla o formato da mensagem de saída.
Atualmente, funciona apenas com a flag `--list` e afeta o formato de listagem de arquivos.
Exige `-Zunstable-options`.
Consulte [`cargo package --message-format`](../commands/cargo-package.md#option-cargo-package---message-format)
para mais informações.

<a id="rustdoc-depinfo"></a>
## depinfo do rustdoc

* Issue Original: [#12266](https://github.com/rust-lang/cargo/issues/12266)
* Tracking Issue: [#15370](https://github.com/rust-lang/cargo/issues/15370)

A flag `-Z rustdoc-depinfo` aproveita os arquivos dep-info do `rustdoc` para determinar
se a documentação precisa ser gerada novamente. Isso pode ser combinado com
`-Z checksum-freshness` para detectar alterações por soma de verificação (*checksum*) em vez do `mtime` do arquivo.

## embed-metadata
* Pull Request Original: [#15378](https://github.com/rust-lang/cargo/pull/15378)
* Tracking Issue: [#15495](https://github.com/rust-lang/cargo/issues/15495)

O comportamento padrão do Rust é incorporar metadados do *crate* nos artefatos `rlib` e `dylib`.
Como o Cargo também passa `--emit=metadata` para esses artefatos intermediários a fim de habilitar a compilação
em pipeline (*pipelined compilation*), muitos metadados acabam sendo duplicados em disco, o que desperdiça
espaço em disco no diretório `target`.

Se você passar `-Zembed-metadata=no` ao Cargo, ele passará a flag `-Zembed-metadata=no` para o compilador, instruindo-o a não incorporar metadados em artefatos `rlib` e `dylib`. Nesse caso, os metadados serão
armazenados apenas em arquivos `.rmeta`.

```console
cargo +nightly -Zembed-metadata=no build
```

> Observe que está previsto que esta flag seja removida no futuro, pois o comportamento `no` deverá se tornar o padrão.

## `unstable-editions`

O valor `unstable-editions` na lista `cargo-features` permite que um manifesto `Cargo.toml` especifique uma edição que ainda não é estável.

```toml
cargo-features = ["unstable-editions"]

[package]
name = "my-package"
edition = "future"
```

Quando novas edições são introduzidas, a *feature* `unstable-editions` é necessária até que a edição seja estabilizada.

A edição especial `"future"` é um espaço para novas *features* que estão em desenvolvimento e é permanentemente instável. A edição `"future"` também não tem nenhum novo comportamento por si só. Cada alteração na edição `future` exige uma adesão explícita (*opt-in*), como um atributo `#![feature(...)]`.

## `fix-edition`

`-Zfix-edition` é uma flag permanentemente instável para auxiliar nos testes de migrações de edição, especialmente com o uso do Crater. Ela funciona apenas com o subcomando `cargo fix` e aceita duas formas diferentes:

- `-Zfix-edition=start=$INITIAL` --- Esta forma verifica se a edição atual é igual ao número informado. Caso contrário, sai com sucesso (porque queremos ignorar edições mais antigas). Se for igual, executa o equivalente a `cargo check`. Isso se destina a ser usado com a toolchain `"start"` do Crater para definir uma linha de base para a toolchain `"before"`.
- `-Zfix-edition=end=$INITIAL,$NEXT` --- Esta forma verifica se a edição atual é igual ao valor `$INITIAL` informado. Caso contrário, sai com sucesso. Se for igual, realiza uma migração de edição para a edição especificada em `$NEXT`. Em seguida, modificará o `Cargo.toml` para adicionar o `cargo-features = ["unstable-edition"]` apropriado, atualizará o campo `edition` e executará o equivalente a `cargo check` para verificar se a migração funciona na nova edição.

Por exemplo:

```console
cargo +nightly fix -Zfix-edition=end=2024,future
```

## section-timings
* Pull Request Original: [#15780](https://github.com/rust-lang/cargo/pull/15780)
* Tracking Issue: [#15817](https://github.com/rust-lang/cargo/issues/15817)

Esta *feature* pode ser usada para estender a saída de `cargo build --timings`. Ela instruirá o `rustc`
a produzir medições de tempo de seções individuais de compilação, que serão então exibidas na saída
HTML/JSON de *timings*.

```console
cargo +nightly -Zsection-timings build --timings
```

<a id="build-analysis"></a>
## Análise de build

* Issue Original: [rust-lang/rust-project-goals#332](https://github.com/rust-lang/rust-project-goals/pull/332)
* Tracking Issue: [#15844](https://github.com/rust-lang/cargo/issues/15844)

A *feature* `-Zbuild-analysis` registra e persiste métricas detalhadas de build em disco,
com novos comandos para consultar builds anteriores.

Quando habilitada,
o Cargo grava logs de build no formato JSONL no diretório `$CARGO_HOME/log/`.
Cada invocação do Cargo produz um arquivo de log nomeado com um ID de sessão único.
Esses logs contêm informações de tempo, motivos de recompilação e outros metadados de build
que podem ser analisados com os subcomandos `cargo report`.

Para habilitar a análise de build, adicione o seguinte à [configuração do Cargo](config.md):

```toml
# Exemplo de arquivo config.toml.

[unstable]
build-analysis = true

# Habilita a coleta de métricas de build
[build.analysis]
enabled = true
```

Definir isso em uma toolchain estável emite apenas um aviso de configuração desconhecida,
então é seguro mantê-lo habilitado na sua configuração do Cargo.

<a id="cargo-report-commands"></a>
### Comandos `cargo report`

Os seguintes comandos estão disponíveis sob `-Zbuild-analysis`:

- `cargo report sessions` --- Lista sessões de build anteriores.
  Use isto para encontrar IDs de sessão para outros comandos de relatório.
- `cargo report timings` --- Gera um relatório HTML de tempos de execução a partir de uma sessão anterior,
  semelhante a `cargo build --timings`, mas sem recompilar.
- `cargo report rebuilds` --- Relata por que os *crates* foram recompilados,
  ajudando a diagnosticar recompilações inesperadas.

## compile-time-deps

Esta flag permanentemente instável compila apenas *proc-macros* e scripts de build (e suas dependências necessárias),
além de executar os scripts de build.

Ela se destina ao uso por ferramentas como o `rust-analyzer` e nunca será estabilizada.

Exemplo:

```console
cargo +nightly build --compile-time-deps -Z unstable-options
cargo +nightly check --compile-time-deps --all-targets -Z unstable-options
```

## `rustc-unicode`
* Tracking Issue: [rust#148607](https://github.com/rust-lang/rust/issues/148607)

Habilita o formato de erro Unicode do `rustc` nas mensagens de erro do Cargo

<a id="rustdoc-mergeable-info"></a>
## Informações mescláveis do rustdoc

* Pull Request Original: [#16309](https://github.com/rust-lang/cargo/pull/16309)
* Tracking Issue: [#16306](https://github.com/rust-lang/cargo/issues/16306)
* Tracking Issue do rustc: [rust-lang/rust#130676](https://github.com/rust-lang/rust/issues/130676)

A flag `-Z rustdoc-mergeable-info` aproveita as informações mescláveis de *crate* do `rustdoc`,
para que `cargo doc` possa mesclar informações entre *crates*
(como o índice de busca, índice de arquivos-fonte, etc.)
a partir de diretórios de saída separados
e executar o `rustdoc` em paralelo.

## json-target-spec
* Tracking Issue: [rust-lang/rust#151528](https://github.com/rust-lang/rust/issues/151528)

A flag de CLI `-Z json-target-spec` habilita a capacidade de usar [arquivos JSON de especificação de *target* personalizada](https://doc.rust-lang.org/nightly/rustc/targets/custom.html) como um *target*.

```console
cargo +nightly build --target my-target.json -Z json-target-spec
```

Isso normalmente deve ser combinado com [build-std](#build-std).

## hint-msrv
* Tracking Issue: [rust-lang/rust#157574](https://github.com/rust-lang/rust/issues/157574)

A flag de CLI `-Z hint-msrv` permite que o Cargo passe `package.rust-version` para o `rustc`, o que pode afetar quais lints são emitidos.

Você pode definir isso no seu `~/.cargo/config.toml` global, e o Cargo *nightly* o usará
automaticamente, enquanto o Cargo estável ignorará silenciosamente a opção
instável:

```toml
[unstable]
hint-msrv = true
```

## shared-object-storage
* Tracking Issue: [rust-lang/cargo#17453](https://github.com/rust-lang/cargo/issues/17453)

Permite que o Cargo desduplique arquivos automaticamente entre unidades de build e *workspaces* por meio de *hardlink*/[*reflinking*](https://btrfs.readthedocs.io/en/latest/Reflink.html)
em relação a um armazenamento de objetos endereçável por conteúdo compartilhado localizado em `~/.cargo/storage`.

Você pode definir isso no seu `~/.cargo/config.toml` global, e o Cargo *nightly* o usará
automaticamente, enquanto o Cargo estável ignorará silenciosamente a opção
instável:

```toml
[unstable]
shared-object-storage = true
```

Observe que algumas opções de configuração podem melhorar ou degradar a taxa de redução de armazenamento.
Um exemplo notável disso é [`profile.trim-paths`](profiles.md#trim-paths), que ajuda reduzindo o número de caminhos absolutos nas saídas do compilador, possibilitando maior desduplicação.

## builtin-dependencies
* Tracking Issue: [rust-lang/cargo#16960](https://github.com/rust-lang/cargo/issues/16960)
- RFC: [rust-lang/rfcs#3875](https://rust-lang.github.io/rfcs/3875-build-std-explicit-dependencies.html)

Permite especificar dependências em *crates* da biblioteca padrão, assim:

```toml
[dependencies]
std = { builtin = true, optional = true }
core = { builtin = true}
```

Especificar dependências *builtin* explicitamente combina bem com `-Zbuild-std` e também é
útil para *crates* `#[no_std]`. Consulte a RFC para mais detalhes.

A especificação de ID de *package* pode se referir a *packages* embutidos (*builtin*) usando a forma
`builtin://.#<name>`. Por exemplo, `builtin://.#core` identifica o *package* `core`
embutido, distinguindo-o de *packages* chamados "core" de outras fontes.

## term-graphics
* Tracking Issue: [rust-lang/rust#165164](https://github.com/rust-lang/rust/issues/165164)

A flag `-Z term-graphics` habilita a opção de configuração `term.graphics` para
controlar se o Cargo e o `rustc` usam decorações gráficas e trechos de código-fonte
em sua saída de diagnóstico.
Se a flag instável `-Z term-graphics` não estiver habilitada, a
configuração `term.term-graphics` será ignorada.


<a id="added-to-configuration"></a>
### Adicionado à Configuração

- Tipo: booleano
- Padrão: detecção automática
- Ambiente: `CARGO_TERM_GRAPHICS`

Controla o uso de decorações gráficas e trechos de código-fonte na saída de
diagnóstico. A saída, quando isso é `false`, foi projetada principalmente para ser utilizável por
usuários que dependem de síntese de voz (*Text-To-Speech*) e displays Braille.


<a id="stabilized-and-removed-features"></a>
# Recursos estabilizados e removidos

<a id="compile-progress"></a>
## Progresso de compilação

A *feature* `compile-progress` foi estabilizada no lançamento 1.30.
Barras de progresso agora estão habilitadas por padrão.
Consulte [`term.progress`](config.md#termprogresswhen) para mais informações sobre como
controlar essa *feature*.

<a id="edition"></a>
## Edição

A especificação da `edition` no `Cargo.toml` foi estabilizada no lançamento 1.31.
Consulte [o campo edition](manifest.md#the-edition-field) para mais informações
sobre como especificar este campo.

## rename-dependency

A especificação de dependências renomeadas no `Cargo.toml` foi estabilizada no lançamento 1.31.
Consulte [renomeando dependências](specifying-dependencies.md#renaming-dependencies-in-cargotoml)
para mais informações sobre como renomear dependências.

<a id="alternate-registries"></a>
## Registries Alternativos

O suporte para *registries* alternativos foi estabilizado no lançamento 1.34.
Consulte o [capítulo de Registries](registries.md) para mais informações sobre *registries* alternativos.

<a id="offline-mode"></a>
## Modo Offline

A *feature* offline foi estabilizada no lançamento 1.36.
Consulte a [flag `--offline`](../commands/cargo.md#option-cargo---offline) para
mais informações sobre como usar o modo offline.

## publish-lockfile

A *feature* `publish-lockfile` foi removida no lançamento 1.37.
O arquivo `Cargo.lock` é sempre incluído quando um *package* é publicado se o
*package* contiver um alvo binário. `cargo install` exige a flag `--locked`
para usar o arquivo `Cargo.lock`.
Consulte [`cargo package`](../commands/cargo-package.md) e
[`cargo install`](../commands/cargo-install.md) para mais informações.

## default-run

A *feature* `default-run` foi estabilizada no lançamento 1.37.
Consulte [o campo `default-run`](manifest.md#the-default-run-field) para mais
informações sobre como especificar o alvo padrão a ser executado.

## cache-messages

O armazenamento em cache de mensagens do compilador foi estabilizado no lançamento 1.40.
Avisos do compilador agora são armazenados em cache por padrão e serão reexibidos automaticamente
ao executar o Cargo novamente.

## install-upgrade

A *feature* `install-upgrade` foi estabilizada no lançamento 1.41.
[`cargo install`] agora atualizará automaticamente os *packages* se eles parecerem estar
desatualizados. Consulte a documentação do [`cargo install`] para mais informações.

[`cargo install`]: ../commands/cargo-install.md

<a id="profile-overrides"></a>
## Sobrescritas de Perfil

Sobrescritas de perfil foram estabilizadas no lançamento 1.41.
Consulte [Sobrescritas de Perfil](profiles.md#overrides) para mais informações sobre como usar
sobrescritas.

<a id="config-profiles"></a>
## Perfis na Configuração

A especificação de perfis em arquivos de configuração do Cargo e variáveis de ambiente foi
estabilizada no lançamento 1.43.
Consulte a [tabela `[profile]` de configuração](config.md#profile) para mais informações
sobre como especificar [perfis](profiles.md) em arquivos de configuração.

## crate-versions

A flag `-Z crate-versions` foi estabilizada no lançamento 1.47.
A versão do *crate* agora é incluída automaticamente na barra lateral da
documentação do [`cargo doc`](../commands/cargo-doc.md).

## Features

A flag `-Z features` foi estabilizada no lançamento 1.51.
Consulte [resolvedor de features versão 2](features.md#feature-resolver-version-2)
para mais informações sobre como usar o novo resolvedor de *features*.

## package-features

A flag `-Z package-features` foi estabilizada no lançamento 1.51.
Consulte as [flags de linha de comando do resolvedor versão 2](features.md#resolver-version-2-command-line-flags)
para mais informações sobre como usar as opções de CLI de *features*.

<a id="resolver"></a>
## Resolvedor

A *feature* `resolver` no `Cargo.toml` foi estabilizada no lançamento 1.51.
Consulte as [versões do resolvedor](resolver.md#resolver-versions) para mais
informações sobre como especificar resolvedores.

## extra-link-arg

A *feature* `extra-link-arg` para especificar argumentos adicionais de *linker* em scripts
de build foi estabilizada no lançamento 1.56. Consulte a [documentação de scripts de
build](build-scripts.md#outputs-of-the-build-script) para mais
informações sobre como especificar argumentos extras de *linker*.

## configurable-env

A *feature* `configurable-env` para especificar variáveis de ambiente na configuração do
Cargo foi estabilizada no lançamento 1.56. Consulte a [documentação de
configuração](config.html#env) para mais informações sobre como configurar
variáveis de ambiente.

## rust-version

O campo `rust-version` no `Cargo.toml` foi estabilizado no lançamento 1.56.
Consulte o [campo rust-version](manifest.html#the-rust-version-field) para mais
informações sobre como usar o campo `rust-version` e a opção `--ignore-rust-version`.

## patch-in-config

A flag `-Z patch-in-config` e o suporte correspondente para a seção
`[patch]` em arquivos de configuração do Cargo foram estabilizados no
lançamento 1.56. Consulte o [campo patch](config.html#patch) para mais
informações.

<a id="edition-2021"></a>
## Edição 2021

A edição 2021 foi estabilizada no lançamento 1.56.
Consulte o [campo `edition`](manifest.md#the-edition-field) para mais informações sobre como definir a edição.
Consulte [`cargo fix --edition`](../commands/cargo-fix.md) e [O Guia de Edições](https://doc.rust-lang.org/edition-guide/index.html) para mais informações sobre como migrar projetos existentes.


<a id="custom-named-profiles"></a>
## Perfis personalizados nomeados

Perfis personalizados nomeados foram estabilizados no lançamento 1.57. Consulte o
[capítulo de perfis](profiles.md#custom-profiles) para mais informações.

<a id="profile-strip-option"></a>
## Opção `strip` de perfil

A opção `strip` de perfil foi estabilizada no lançamento 1.59. Consulte o
[capítulo de perfis](profiles.md#strip) para mais informações.

<a id="future-incompat-report"></a>
## Relatório de incompatibilidade futura

O suporte para gerar um relatório de incompatibilidade futura foi estabilizado
no lançamento 1.59. Consulte o [capítulo sobre relatório de incompatibilidade futura](future-incompat-report.md)
para mais informações.

<a id="namespaced-features"></a>
## *Features* com namespace

*Features* com namespace foram estabilizadas no lançamento 1.60.
Consulte o [capítulo de Features](features.md#optional-dependencies) para mais informações.

<a id="weak-dependency-features"></a>
## *Features* de dependência fracas

*Features* de dependência fracas foram estabilizadas no lançamento 1.60.
Consulte o [capítulo de Features](features.md#dependency-features) para mais informações.

## timings

A opção `-Ztimings` foi estabilizada como `--timings` no lançamento 1.60.
A opção de formato de saída de *timings*
(por exemplo, a saída `--timings=html` e a saída legível por máquina `--timings=json`)
foi removida na versão 1.94.0-nightly.

## config-cli

A opção de CLI `--config` foi estabilizada no lançamento 1.63. Consulte
a [documentação de configuração](config.html#command-line-overrides) para mais
informações.

## multitarget

A opção `-Z multitarget` foi estabilizada no lançamento 1.64.
Consulte [`build.target`](config.md#buildtarget) para mais informações sobre como
definir as [tuplas de plataforma de *target*][target tuple] padrão.

## crate-type

A flag `--crate-type` para `cargo rustc` foi estabilizada no lançamento 1.64.
Consulte a [documentação do `cargo rustc`](../commands/cargo-rustc.md)
para mais informações.


<a id="workspace-inheritance"></a>
## Herança de *Workspace*

A herança de *workspace* foi estabilizada no lançamento 1.64.
Consulte [workspace.package](workspaces.md#the-package-table),
[workspace.dependencies](workspaces.md#the-dependencies-table)
e [herdando uma dependência de um workspace](specifying-dependencies.md#inheriting-a-dependency-from-a-workspace)
para mais informações.

## terminal-width

A opção `-Z terminal-width` foi estabilizada no lançamento 1.68.
A largura do terminal é sempre passada para o compilador quando executado a partir de um
terminal onde o Cargo consegue detectar automaticamente a largura.

## sparse-registry

O suporte ao *registry* esparso (*sparse registry*) foi estabilizado no lançamento 1.68.
Consulte [Protocolos de Registry](registries.md#registry-protocols) para mais informações.

### `cargo logout`

O comando [`cargo logout`] foi estabilizado no lançamento 1.70.

[target tuple]: ../appendix/glossary.md#target '"target" (glossary)'
[`cargo logout`]: ../commands/cargo-logout.md

## `doctest-in-workspace`

A opção `-Z doctest-in-workspace` para `cargo test` foi estabilizada e
habilitada por padrão no lançamento 1.72. Consulte a
[documentação do `cargo test`](../commands/cargo-test.md#working-directory-of-tests)
para mais informações sobre o diretório de trabalho para compilar e executar testes.

## keep-going

A opção `--keep-going` foi estabilizada no lançamento 1.74. Consulte a
[flag `--keep-going`](../commands/cargo-build.html#option-cargo-build---keep-going)
em `cargo build` como exemplo para mais detalhes.

## `[lints]`

[`[lints]`](manifest.html#the-lints-section) (habilitada via `-Zlints`) foi estabilizada no lançamento 1.74.

## credential-process

A *feature* `-Z credential-process` foi estabilizada no lançamento 1.74.

Consulte a documentação de [Autenticação em Registries](registry-authentication.md) para detalhes.

## registry-auth

A *feature* `-Z registry-auth` foi estabilizada no lançamento 1.74 com o requisito
adicional de que um provedor de credenciais (*credential-provider*) esteja configurado.

Consulte a documentação de [Autenticação em Registries](registry-authentication.md) para detalhes.

## check-cfg

A *feature* `-Z check-cfg` foi estabilizada no lançamento 1.80 tornando-se o
comportamento padrão.

Consulte a [documentação de scripts de build](build-scripts.md#rustc-check-cfg) para informações
sobre como especificar `cfg`s personalizados.

<a id="edition-2024"></a>
## Edição 2024

A edição 2024 foi estabilizada no lançamento 1.85.
Consulte o [campo `edition`](manifest.md#the-edition-field) para mais informações sobre como definir a edição.
Consulte [`cargo fix --edition`](../commands/cargo-fix.md) e [O Guia de Edições](https://doc.rust-lang.org/edition-guide/index.html) para mais informações sobre como migrar projetos existentes.

<a id="automatic-garbage-collection"></a>
## Coleta de lixo automática

O suporte para exclusão automática de arquivos antigos foi estabilizado no Rust 1.88.
Mais informações podem ser encontradas no [capítulo de configuração](config.md#cache).

## doctest-xcompile

A compilação cruzada de *doctests* agora está habilitada incondicionalmente a partir do Rust 1.89. Executar *doctests* com `cargo test` agora respeitará a flag `--target`.

## package-workspace

A publicação de múltiplos *packages* foi estabilizada no Rust 1.90.0.

## build-dir

O suporte para `build.build-dir` foi estabilizado no lançamento 1.91.
Consulte a [documentação de configuração](config.md#buildbuild-dir) para informações sobre como alterar o `build-dir`.

## Build-plan

O argumento `--build-plan` para o comando `build` foi removido na versão 1.93.0-nightly.
Consulte <https://github.com/rust-lang/cargo/issues/7614> para o motivo de sua remoção.

## config-include

O suporte para incluir arquivos de configuração extras por meio da chave de configuração `include`
foi estabilizado na versão 1.93.0.
Consulte a [documentação de configuração de `include`](config.md#include) para saber mais.

## pubtime

O campo de índice `pubtime` foi estabilizado no Rust 1.94.0.

## feature-metadata

* Tracking Issue: [#14157](https://github.com/rust-lang/cargo/issues/14157)
* RFC: [#3416](https://github.com/rust-lang/rfcs/blob/master/text/3416-feature-metadata.md)

Isso permite definir *features* com uma tabela de metadados.

```toml
cargo-features = ["feature-metadata"]

[package]
# ...

[features]
# o mesmo que `foo = []`
foo = { enables = [] }
```

O campo obrigatório `enables` é equivalente à sintaxe de array de strings.

Com `feature-metadata` habilitada, `cargo metadata --format-version 1` inclui um
campo `features_v2` ao lado do campo `features` existente. Ele espelha cada
*feature* como um objeto com um array `enables` e outros campos de metadados:

```json
"features_v2": {
  "foo": { "enables": [] },
  "serde": {
    "enables": ["dep:serde"],
    "doc": "Enables support for serialization via serde."
  }
}
```

Para outros campos de metadados, consulte as subseções abaixo.

### feature-documentation

* Tracking Issue: [#17445](https://github.com/rust-lang/cargo/issues/17445)
* RFC: [#3485](https://github.com/rust-lang/rfcs/blob/master/text/3485-feature-documentation.md)

Isso adiciona um campo `doc` à tabela da *feature*,
que fornece documentação para a *feature*.

```toml
cargo-features = ["feature-metadata"]

[package]
# ...

[features.serde]
enables = []
doc = "Enables support for serialization and deserialization via serde."
```

A documentação pode ser consumida e exibida por ferramentas.
Ela pode ser uma string TOML de várias linhas, conter múltiplos parágrafos e usar marcação Markdown,
de forma semelhante aos comentários de documentação do Rust.
Ferramentas podem exibir apenas o primeiro parágrafo em alguns contextos, o qual deve, portanto, ser
relativamente curto e fazer sentido sem o restante da descrição.

## lockfile-path

O suporte para o campo de configuração `resolver.lockfile-path` foi estabilizado no Rust 1.97.0.

## warnings

O campo de configuração `build.warnings` foi estabilizado no Rust 1.97.

## update-breaking

A flag `cargo update -Zunstable-options --breaking` foi removida na versão 1.99-nightly.
Consulte <https://github.com/rust-lang/cargo/pull/17333> para o motivo de sua remoção.

## build-dir-new-layout

O novo layout de sistema de arquivos do `build-dir` foi estabilizado no lançamento 1.100.0.

## `[lints.cargo]`

O sistema de lints do Cargo e a tabela `[lints.cargo]` foram estabilizados no Rust 1.100.
Consulte o [capítulo de lints](lints.md) e [a seção de lints](manifest.md#the-lints-section)
para informações sobre como configurar lints do Cargo.

## min-publish-age

A configuração de idade mínima de publicação (*minimum publish-age*) para resolução de dependências foi estabilizada no Rust 1.100.
Consulte a [configuração de idade mínima de publicação](config.md#registryglobal-min-publish-age)
e o [comportamento do resolvedor](resolver.md#publish-age) para mais informações.

## asymmetric-token

A flag `-Z asymmetric-token` e o provedor de credenciais `cargo:paseto` foram removidos na versão 1.100-nightly.
Consulte <https://github.com/rust-lang/cargo/pull/17333> para o motivo de sua remoção.

## trim-paths

A opção de perfil `trim-paths` foi estabilizada no Rust 1.101.
Consulte a [configuração de perfil `trim-paths`](profiles.md#trim-paths)
para mais informações.

## mem-stats

O relato do pico de uso de memória na saída HTML do `--timings` foi estabilizado no Rust 1.103.
Consulte [a documentação de timings](timings.md#reading-the-graphs) para mais informações.
