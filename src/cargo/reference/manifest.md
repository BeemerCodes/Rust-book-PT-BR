<a id="the-manifest-format"></a>
# O Formato do Manifesto

O arquivo `Cargo.toml` de cada *package* é chamado de seu *manifesto*. Ele é escrito
no formato [TOML]. Ele contém os metadados necessários para compilar o *package*. Confira
a seção `cargo locate-project` para mais detalhes sobre como o Cargo encontra o arquivo de manifesto.

Todo arquivo de manifesto consiste nas seguintes seções:

* [`cargo-features`](unstable.md) --- *Features* instáveis, disponíveis apenas no *nightly*.
* [`[package]`](#the-package-section) --- Define um *package*.
  * [`name`](#the-name-field) --- O nome do *package*.
  * [`version`](#the-version-field) --- A versão do *package*.
  * [`authors`](#the-authors-field) --- Os autores do *package* (obsoleto).
  * [`edition`](#the-edition-field) --- A edição do Rust.
  * [`rust-version`](rust-version.md) --- A versão mínima suportada do Rust.
  * [`description`](#the-description-field) --- Uma descrição do *package*.
  * [`documentation`](#the-documentation-field) --- URL da documentação do *package*.
  * [`readme`](#the-readme-field) --- Caminho para o arquivo README do *package*.
  * [`homepage`](#the-homepage-field) --- URL da página inicial do *package*.
  * [`repository`](#the-repository-field) --- URL do repositório de código-fonte do *package*.
  * [`license`](#the-license-and-license-file-fields) --- A licença do *package*.
  * [`license-file`](#the-license-and-license-file-fields) --- Caminho para o texto da licença.
  * [`keywords`](#the-keywords-field) --- Palavras-chave para o *package*.
  * [`categories`](#the-categories-field) --- Categorias do *package*.
  * [`workspace`](#the-workspace-field) --- Caminho para o *workspace* do *package*.
  * [`build`](#the-build-field) --- Caminho para o script de build (`build.rs`) do *package*.
  * [`links`](#the-links-field) --- Nome da biblioteca nativa à qual o *package* se vincula.
  * [`exclude`](#the-exclude-and-include-fields) --- Arquivos a serem excluídos ao publicar.
  * [`include`](#the-exclude-and-include-fields) --- Arquivos a serem incluídos ao publicar.
  * [`publish`](#the-publish-field) --- Pode ser usado para impedir a publicação do *package*.
  * [`metadata`](#the-metadata-table) --- Configurações extras para ferramentas externas.
  * [`default-run`](#the-default-run-field) --- O binário padrão executado por [`cargo run`].
  * [`autolib`](cargo-targets.md#target-auto-discovery) --- Desabilita a descoberta automática de biblioteca.
  * [`autobins`](cargo-targets.md#target-auto-discovery) --- Desabilita a descoberta automática de binários.
  * [`autoexamples`](cargo-targets.md#target-auto-discovery) --- Desabilita a descoberta automática de exemplos.
  * [`autotests`](cargo-targets.md#target-auto-discovery) --- Desabilita a descoberta automática de testes.
  * [`autobenches`](cargo-targets.md#target-auto-discovery) --- Desabilita a descoberta automática de benchmarks.
  * [`resolver`](resolver.md#resolver-versions) --- Define o resolvedor (*resolver*) de dependências a ser usado.
* Tabelas de alvos (*targets*): (veja [configuração](cargo-targets.md#configuring-a-target) para as definições)
  * [`[lib]`](cargo-targets.md#library) --- Configurações do alvo de biblioteca.
  * [`[[bin]]`](cargo-targets.md#binaries) --- Configurações de alvos binários.
  * [`[[example]]`](cargo-targets.md#examples) --- Configurações de alvos de exemplo.
  * [`[[test]]`](cargo-targets.md#tests) --- Configurações de alvos de teste.
  * [`[[bench]]`](cargo-targets.md#benchmarks) --- Configurações de alvos de benchmark.
* Tabelas de dependências:
  * [`[dependencies]`](specifying-dependencies.md) --- Dependências de biblioteca do *package*.
  * [`[dev-dependencies]`](specifying-dependencies.md#development-dependencies) --- Dependências para exemplos, testes e benchmarks.
  * [`[build-dependencies]`](specifying-dependencies.md#build-dependencies) --- Dependências para scripts de build.
  * [`[target]`](specifying-dependencies.md#platform-specific-dependencies) --- Dependências específicas de plataforma.
* [`[badges]`](#the-badges-section) --- Emblemas (*badges*) para exibir em um *registry*.
* [`[features]`](features.md) --- *Features* de compilação condicional.
* [`[lints]`](#the-lints-section) --- Configura *linters* para este *package*.
* [`[hints]`](#the-hints-section) --- Fornece dicas (*hints*) para compilar este *package*.
* [`[patch]`](overriding-dependencies.md#the-patch-section) --- Sobrescreve dependências.
* [`[replace]`](overriding-dependencies.md#the-replace-section) --- Sobrescreve dependências (obsoleto).
* [`[profile]`](profiles.md) --- Configurações e otimizações do compilador.
* [`[workspace]`](workspaces.md) --- A definição do *workspace*.

<a id="the-package-section"></a>
## A seção `[package]`

A primeira seção em um `Cargo.toml` é `[package]`.

```toml
[package]
name = "hello_world" # o nome do package
version = "0.1.0"    # a versão atual, obedecendo ao semver
```

O único campo exigido pelo Cargo é [`name`](#the-name-field). Ao publicar em
um *registry*, o *registry* pode exigir campos adicionais. Veja as notas abaixo e
[o capítulo sobre publicação][publishing] para os requisitos de publicação no
[crates.io].

<a id="the-name-field"></a>
### O campo `name`

O nome do *package* é um identificador usado para se referir ao *package*. Ele é usado
quando listado como dependência em outro *package* e como o nome padrão de
alvos `lib` e `bin` inferidos.

O nome deve usar apenas caracteres [alfanuméricos][alphanumeric], `-` ou `_`, e não pode estar vazio.

Note que [`cargo new`] e [`cargo init`] impõem algumas restrições adicionais ao
nome do *package*, como exigir que ele seja um identificador válido do Rust e não
uma palavra-chave. O [crates.io] impõe ainda mais restrições, tais como:

- Apenas caracteres ASCII são permitidos.
- Não usar nomes reservados.
- Não usar nomes especiais do Windows, como "nul".
- Usar no máximo 64 caracteres de comprimento.

[alphanumeric]: https://doc.rust-lang.org/std/primitive.char.html#method.is_alphanumeric

<a id="the-version-field"></a>
### O campo `version`

O campo `version` é formatado de acordo com a especificação [SemVer]:

As versões devem ter três partes numéricas:
a versão major, a versão minor e a versão patch.

Uma parte de pré-lançamento (*pre-release*) pode ser adicionada após um hífen, como `1.0.0-alpha`.
A parte de pré-lançamento pode ser separada por pontos para distinguir componentes
separados. Componentes numéricos usarão comparação numérica, enquanto
todo o restante será comparado lexicograficamente.
Por exemplo, `1.0.0-alpha.11` é maior que `1.0.0-alpha.4`.

Uma parte de metadados pode ser adicionada após um sinal de mais, como `1.0.0+21AF26D3`.
Isso serve apenas para fins informativos e geralmente é ignorado pelo Cargo.

O Cargo incorpora o conceito de [Versionamento Semântico](https://semver.org/),
portanto as versões são consideradas [compatíveis](semver.md) se o componente major/minor/patch não nulo mais à esquerda for o mesmo.
Veja o capítulo do [Resolvedor][Resolver] para mais informações sobre como o Cargo usa versões para
resolver dependências.

Este campo é opcional e assume o padrão `0.0.0`. O campo é obrigatório para publicar *packages*.

> **MSRV:** Antes da versão 1.75, este campo era obrigatório

[SemVer]: https://semver.org
[Resolver]: resolver.md
[SemVer compatibility]: semver.md

<a id="the-authors-field"></a>
### O campo `authors`

> **Importante:** Este campo está obsoleto.

O campo opcional `authors` lista em um array as pessoas ou organizações que são consideradas
os "autores" do *package*. Um endereço de e-mail opcional pode ser incluído entre colchetes angulares (`< >`) ao
final de cada entrada de autor.

```toml
[package]
# ...
authors = ["Graydon Hoare", "Fnu Lnu <no-reply@rust-lang.org>"]
```

Este campo é exposto nos metadados do *package* e na variável de ambiente `CARGO_PKG_AUTHORS`
dentro do `build.rs` por questões de compatibilidade retroativa.

<a id="the-edition-field"></a>
### O campo `edition`

A chave `edition` é uma chave opcional que afeta com qual [Edição do Rust][Rust Edition] o seu *package*
é compilado. Definir a chave `edition` em `[package]` afetará todos os
alvos/*crates* no *package*, incluindo suítes de testes, benchmarks, binários,
exemplos, etc.

```toml
[package]
# ...
edition = "2024"
```

A maioria dos manifestos tem o campo `edition` preenchido automaticamente pelo [`cargo new`]
com a edição estável mais recente. Por padrão, o `cargo new` cria um manifesto com
a edição 2024 atualmente.

Se o campo `edition` não estiver presente no `Cargo.toml`, então a edição 2015 é
assumida por compatibilidade retroativa. Note que todos os manifestos
criados com [`cargo new`] não usarão esse fallback histórico porque eles
terão `edition` explicitamente definido para um valor mais novo.

<a id="the-rust-version-field"></a>
### O campo `rust-version`

O campo `rust-version` informa ao Cargo qual versão do
*toolchain* Rust você suporta para o seu *package*.
Veja [o capítulo sobre a versão do Rust](rust-version.md) para mais detalhes.

<a id="the-description-field"></a>
### O campo `description`

A descrição é um breve resumo sobre o *package*. O [crates.io] exibirá
isso junto com o seu *package*. Ela deve ser texto simples (não Markdown).

```toml
[package]
# ...
description = "A short description of my package"
```

> **Nota:** O [crates.io] exige que `description` esteja definido.

<a id="the-documentation-field"></a>
### O campo `documentation`

O campo `documentation` especifica uma URL para um site que hospeda a documentação do
*crate*. Se nenhuma URL for especificada no arquivo de manifesto, o [crates.io]
vinculará automaticamente o seu *crate* à página correspondente no [docs.rs] quando a
documentação tiver sido compilada e estiver disponível (veja a [fila do docs.rs][docs.rs queue]).

```toml
[package]
# ...
documentation = "https://docs.rs/bitflags"
```

[docs.rs queue]: https://docs.rs/releases/queue

<a id="the-readme-field"></a>
### O campo `readme`

O campo `readme` deve ser o caminho para um arquivo na raiz do *package* (relativo
a este `Cargo.toml`) que contém informações gerais sobre o *package*.
Esse arquivo será transferido para o *registry* quando você publicar. O [crates.io]
o interpretará como Markdown e o renderizará na página do *crate*.

```toml
[package]
# ...
readme = "README.md"
```

Se nenhum valor for especificado para este campo e um arquivo chamado `README.md`,
`README.txt` ou `README` existir na raiz do *package*, o nome desse
arquivo será usado. Você pode suprimir esse comportamento definindo este campo como
`false`. Se o campo for definido como `true`, um valor padrão de `README.md` será
assumido.

<a id="the-homepage-field"></a>
### O campo `homepage`

O campo `homepage` deve ser uma URL para um site que seja a página inicial do seu
*package*.

```toml
[package]
# ...
homepage = "https://serde.rs"
```

Um valor só deve ser definido para `homepage` se houver um site dedicado para
o *crate* além do repositório de código-fonte ou da documentação da API. Não torne
`homepage` redundante com os valores de `documentation` ou `repository`.

<a id="the-repository-field"></a>
### O campo `repository`

O campo `repository` deve ser uma URL para o repositório de código-fonte do seu
*package*.

```toml
[package]
# ...
repository = "https://github.com/rust-lang/cargo"
```

<a id="the-license-and-license-file-fields"></a>
### Os campos `license` e `license-file`

O campo `license` contém o nome da licença de software sob a qual o *package*
é lançado. O campo `license-file` contém o caminho para um arquivo
que contém o texto da licença (relativo a este `Cargo.toml`).

O [crates.io] interpreta o campo `license` como uma [expressão de licença SPDX
2.3][spdx-2.3-license-expressions]. O nome deve ser uma licença conhecida
da [lista de licenças SPDX 3.20][spdx-license-list-3.20]. Veja o [site do SPDX][SPDX site]
para mais informações.

As expressões de licença SPDX suportam os operadores `AND` e `OR` para combinar múltiplas
licenças.[^slash]

```toml
[package]
# ...
license = "MIT OR Apache-2.0"
```

Usar `OR` indica que o usuário pode escolher qualquer uma das licenças. Usar `AND` indica
que o usuário deve cumprir ambas as licenças simultaneamente. O operador `WITH`
indica uma licença com uma exceção especial. Alguns exemplos:

* `MIT OR Apache-2.0`
* `LGPL-2.1-only AND MIT AND BSD-2-Clause`
* `GPL-2.0-or-later WITH Bison-exception-2.2`

Se um *package* estiver usando uma licença não padrão, então o campo `license-file` pode
ser especificado no lugar do campo `license`.

```toml
[package]
# ...
license-file = "LICENSE.txt"
```

> **Nota:** O [crates.io] exige que `license` ou `license-file` esteja definido.

[^slash]: Anteriormente, múltiplas licenças podiam ser separadas por uma `/`, mas esse
uso está obsoleto.

<a id="the-keywords-field"></a>
### O campo `keywords`

O campo `keywords` é um array de strings que descrevem este *package*. Isso
pode ajudar ao pesquisar o *package* em um *registry*, e você pode escolher quaisquer
palavras que ajudem alguém a encontrar este *crate*.

```toml
[package]
# ...
keywords = ["gamedev", "graphics"]
```

> **Nota:** O [crates.io] permite um máximo de 5 palavras-chave. Cada palavra-chave deve ser
> texto ASCII, ter no máximo 20 caracteres, começar com um caractere alfanumérico
> e conter apenas letras, números, `_`, `-` ou `+`.

<a id="the-categories-field"></a>
### O campo `categories`

O campo `categories` é um array de strings com as categorias às quais este *package*
pertence.

```toml
categories = ["command-line-utilities", "development-tools::cargo-plugins"]
```

> **Nota:** O [crates.io] tem um limite máximo de 5 categorias. Cada categoria deve
> corresponder a uma das strings disponíveis em <https://crates.io/category_slugs>, e
> deve corresponder exatamente.

<a id="the-workspace-field"></a>
### O campo `workspace`

O campo `workspace` pode ser usado para configurar o *workspace* do qual este *package*
será membro. Se não for especificado, ele será inferido como o primeiro
`Cargo.toml` com `[workspace]` encontrado subindo no sistema de arquivos. Definir isso é
útil se o membro não estiver dentro de um subdiretório da raiz do *workspace*.

```toml
[package]
# ...
workspace = "path/to/workspace/root"
```

Este campo não pode ser especificado se o manifesto já tiver uma tabela `[workspace]`
definida. Ou seja, um *crate* não pode ser simultaneamente um *crate* raiz em um *workspace*
(conter `[workspace]`) e também ser um *crate* membro de outro *workspace*
(conter `package.workspace`).

Para mais informações, veja o [capítulo de workspaces](workspaces.md).

<a id="the-build-field"></a>
### O campo `build`

O campo `build` especifica um arquivo na raiz do *package* que é um [script de
build][build script] para compilar código nativo. Mais informações podem ser encontradas no [guia
de scripts de build][build script].

[build script]: build-scripts.md

```toml
[package]
# ...
build = "build.rs"
```

O padrão é `"build.rs"`, que carrega o script a partir de um arquivo chamado
`build.rs` na raiz do *package*. Use `build = "custom_build_name.rs"` para
especificar um caminho para um arquivo diferente ou `build = false` para desabilitar a
detecção automática do script de build.

<a id="the-links-field"></a>
### O campo `links`

O campo `links` especifica o nome de uma biblioteca nativa à qual está sendo feita a
vinculação (*linking*). Mais informações podem ser encontradas na seção [`links`][links] do guia
de scripts de build.

[links]: build-scripts.md#the-links-manifest-key

Por exemplo, um *crate* que se vincula a uma biblioteca nativa chamada "git2" (por exemplo, `libgit2.a`
no Linux) pode especificar:

```toml
[package]
# ...
links = "git2"
```

<a id="the-exclude-and-include-fields"></a>
### Os campos `exclude` e `include`

Os campos `exclude` e `include` podem ser usados para especificar explicitamente quais
arquivos são incluídos ao empacotar um projeto para ser [publicado][publishing],
além de certos tipos de rastreamento de alterações (descritos abaixo).
Os padrões especificados no campo `exclude` identificam um conjunto de arquivos que não são
incluídos, e os padrões em `include` especificam arquivos que são explicitamente
incluídos.

```toml
[package]
# ...
exclude = ["/ci", "images/", ".*"]
```

```toml
[package]
# ...
include = ["/src", "COPYRIGHT", "/examples", "!/examples/big_example"]
```

> **Nota:** Execute [`cargo package --list`][`cargo package`]
> para verificar quais arquivos serão incluídos no *package*.

O padrão, caso nenhum dos dois campos seja especificado, é incluir todos os arquivos a partir da
raiz do *package*, exceto pelas exclusões listadas abaixo.

Se `include` não for especificado, os seguintes arquivos serão excluídos:

* Se o *package* não estiver em um repositório Git, todos os arquivos "ocultos" iniciados com
  um ponto serão ignorados.
* Se o *package* estiver em um repositório Git, quaisquer arquivos ignorados pelas
  regras do [gitignore] do repositório e da configuração global do Git serão
  ignorados.

Se `include` for especificado,
as regras do gitignore do repositório e da configuração global do Git não serão aplicadas.

Independentemente de `exclude` ou `include` serem especificados, os seguintes arquivos
são sempre excluídos:

* Quaisquer sub-*packages* serão ignorados (qualquer subdiretório que contenha um
  arquivo `Cargo.toml`).
* Um diretório chamado `target` na raiz do *package* será ignorado.

Os seguintes arquivos são sempre incluídos:

* O próprio arquivo `Cargo.toml` do *package* é sempre incluído; ele não
  precisa ser listado em `include`.
* Um `Cargo.lock` minimizado é incluído automaticamente.
  Veja [`cargo package`] para mais informações.
* Se um [`license-file`](#the-license-and-license-file-fields) for especificado, ele
  é sempre incluído.

As opções são mutuamente exclusivas; definir `include` sobrescreverá um
`exclude`. Se você precisar ter exclusões em um conjunto de arquivos `include`, use o
operador `!` descrito abaixo.

Os padrões devem seguir o estilo do [gitignore]. Resumidamente:

- `foo` corresponde a qualquer arquivo ou diretório com o nome `foo` em qualquer lugar do
  *package*. Isso é equivalente ao padrão `**/foo`.
- `/foo` corresponde a qualquer arquivo ou diretório com o nome `foo` apenas na raiz do
  *package*.
- `foo/` corresponde a qualquer *diretório* com o nome `foo` em qualquer lugar do *package*.
- Padrões *glob* comuns como `*`, `?` e `[]` são suportados:
  - `*` corresponde a zero ou mais caracteres exceto `/`. Por exemplo, `*.html`
    corresponde a qualquer arquivo ou diretório com a extensão `.html` em qualquer lugar do
    *package*.
  - `?` corresponde a qualquer caractere exceto `/`. Por exemplo, `foo?` corresponde a `food`,
    mas não a `foo`.
  - `[]` permite corresponder a um intervalo de caracteres. Por exemplo, `[ab]`
    corresponde a `a` ou `b`. `[a-z]` corresponde às letras de `a` até `z`.
- O prefixo `**/` corresponde em qualquer diretório. Por exemplo, `**/foo/bar` corresponde ao
  arquivo ou diretório `bar` em qualquer lugar que esteja diretamente sob o diretório `foo`.
- O sufixo `/**` corresponde a tudo lá dentro. Por exemplo, `foo/**` corresponde a todos os
  arquivos dentro do diretório `foo`, incluindo todos os arquivos nos subdiretórios abaixo de
  `foo`.
- `/**/` corresponde a zero ou mais diretórios. Por exemplo, `a/**/b` corresponde a
  `a/b`, `a/x/b`, `a/x/y/b` e assim por diante.
- O prefixo `!` nega um padrão. Por exemplo, um padrão `src/*.rs` e
  `!foo.rs` corresponderia a todos os arquivos com a extensão `.rs` dentro do diretório `src`,
  exceto qualquer arquivo chamado `foo.rs`.

A lista de inclusão/exclusão também é usada para rastreamento de alterações em algumas situações.
Para alvos compilados com `rustdoc`, ela é usada para determinar a lista de arquivos a
rastrear para saber se o alvo deve ser recompilado. Se o *package* tiver um
[script de build][build script] que não emite nenhuma diretiva `rerun-if-*`, então a
lista de inclusão/exclusão é usada para rastrear se o script de build deve ser executado novamente
caso algum desses arquivos mude.

[gitignore]: https://git-scm.com/docs/gitignore

<a id="the-publish-field"></a>
### O campo `publish`

O campo `publish` pode ser usado para controlar para quais nomes de *registries* o *package*
pode ser publicado:
```toml
[package]
# ...
publish = ["some-registry-name"]
```

Para evitar que um *package* seja publicado por engano em um *registry* (como o crates.io),
por exemplo, para manter um *package* privado em uma empresa,
você pode omitir o campo [`version`](#the-version-field).
Se você preferir ser mais explícito, pode desabilitar a publicação:
```toml
[package]
# ...
publish = false
```

Se o array `publish` contiver um único *registry*, o comando `cargo publish` o utilizará
quando a flag `--registry` não for especificada.

<a id="the-metadata-table"></a>
### A tabela `metadata`

Por padrão, o Cargo emitirá avisos sobre chaves não utilizadas no `Cargo.toml` para ajudar a
detectar erros de digitação e afins. A tabela `package.metadata`, no entanto, é completamente
ignorada pelo Cargo e não gerará avisos. Esta seção pode ser usada por
ferramentas que desejam armazenar configurações do *package* no `Cargo.toml`. Por
exemplo:

```toml
[package]
name = "..."
# ...

# Metadados usados ao gerar um APK do Android, por exemplo.
[package.metadata.android]
package-name = "my-awesome-android-app"
assets = "path/to/static"
```

Você precisará consultar a documentação da sua ferramenta para ver como usar este campo.
Para projetos Rust que usam tabelas `package.metadata`, veja:
- [docs.rs](https://docs.rs/about/metadata)

Existe uma tabela semelhante no nível do *workspace* em
[`workspace.metadata`][workspace-metadata]. Embora o Cargo não especifique um
formato para o conteúdo de nenhuma dessas tabelas, sugere-se que
ferramentas externas possam desejar usá-las de maneira consistente, como consultar
os dados em `workspace.metadata` caso faltem dados em `package.metadata`,
se isso fizer sentido para a ferramenta em questão.

[workspace-metadata]: workspaces.md#the-metadata-table

<a id="the-default-run-field"></a>
### O campo `default-run`

O campo `default-run` na seção `[package]` do manifesto pode ser usado
para especificar um binário padrão escolhido por [`cargo run`]. Por exemplo, quando existem
tanto `src/bin/a.rs` quanto `src/bin/b.rs`:

```toml
[package]
default-run = "a"
```

<a id="the-lints-section"></a>
## A seção `[lints]`

Sobrescreva o nível padrão de lints de diferentes ferramentas atribuindo-os a um novo nível em uma
tabela, por exemplo:
```toml
[lints.rust]
unsafe_code = "forbid"
```

Isso é uma forma abreviada para:
```toml
[lints.rust]
unsafe_code = { level = "forbid", priority = 0 }
```

`level` corresponde aos [níveis de lint](https://doc.rust-lang.org/rustc/lints/levels.html) no `rustc`:
- `forbid`
- `deny`
- `warn`
- `allow`

`priority` é um inteiro com sinal que controla quais lints ou grupos de lints sobrescrevem outros grupos de lints:
- números menores (particularmente negativos) têm prioridade menor, sendo sobrescritos
  por números maiores, e aparecem primeiro na linha de comando passada a ferramentas como
  o `rustc`

Para saber a qual tabela sob `[lints]` um lint específico pertence, observe a parte antes de `::` no nome do
lint. Se não houver `::`, então a ferramenta é `rust`. Por exemplo, um aviso
sobre `unsafe_code` seria `lints.rust.unsafe_code`, mas um lint sobre
`clippy::enum_glob_use` seria `lints.clippy.enum_glob_use`.

Por exemplo:
```toml
[lints.rust]
unsafe_code = "forbid"

[lints.clippy]
enum_glob_use = "deny"

[lints.cargo]
unused_dependencies = "deny"
```

Geralmente, isso afetará apenas o desenvolvimento local do *package* atual.
O Cargo aplica essas configurações apenas ao *package* atual e não às dependências.
Quanto aos dependentes, o Cargo suprime os lints de dependências que não são de caminho (`path`) com recursos como
[`--cap-lints`](https://doc.rust-lang.org/rustc/lints/levels.html#capping-lints).

Veja também o [capítulo de lints](lints.md) para os lints disponíveis emitidos pelo próprio Cargo.

> **MSRV:** Respeitado a partir da versão 1.74

<a id="the-hints-section"></a>
## A seção `[hints]`

A seção `[hints]` permite especificar dicas (*hints*) para compilar este *package*. O Cargo
respeitará essas dicas por padrão ao compilar este *package*, embora o
*package* de nível superior sendo compilado possa sobrescrever esses valores por meio do mecanismo de `[profile]`.
Dicas são, por design, sempre seguras para o Cargo ignorar; se o Cargo
encontrar uma dica que não entende, ou uma dica que entende mas com um
valor que não entende, ele emitirá um aviso, mas não um erro. Como resultado,
especificar dicas em um *crate* não impacta a MSRV do *crate*.

Dicas individuais podem ter uma *feature gate* instável associada que você precisa
passar para aplicar a configuração que elas especificam, mas, se você não especificar
essa *feature gate* instável, receberá novamente apenas um aviso, não um erro.

Não há dicas estáveis neste momento. Veja a documentação para as dicas instáveis
[`mostly-unused`](unstable.md#profile-hint-mostly-unused-option) e
[`min-opt-level`](unstable.md#package-min-opt-level-hint).

> **MSRV:** Respeitado a partir da versão 1.90.

<a id="the-badges-section"></a>
## A seção `[badges]`

A seção `[badges]` serve para especificar emblemas (*badges*) de status que podem ser exibidos
no site de um *registry* quando o *package* for publicado.

> **Nota:** O [crates.io] anteriormente exibia emblemas ao lado de um *crate* em seu
> site, mas essa funcionalidade foi removida. Os *packages* devem colocar
> emblemas em seu arquivo README, o qual será exibido no [crates.io] (veja [o
> campo `readme`](#the-readme-field)).

```toml
[badges]
# A tabela `maintenance` indica o status de manutenção do
# crate. Isso pode ser usado por um registry, mas atualmente não é
# usado pelo crates.io. Veja https://github.com/rust-lang/crates.io/issues/2437
# e https://github.com/rust-lang/crates.io/issues/2438 para mais detalhes.
#
# O campo `status` é obrigatório. As opções disponíveis são:
# - `actively-developed`: Novas features estão sendo adicionadas e bugs estão sendo corrigidos.
# - `passively-maintained`: Não há planos para novas features, mas o mantenedor pretende
#   responder às issues que forem abertas.
# - `as-is`: O crate está completo em features, o mantenedor não pretende continuar trabalhando
#   nele ou fornecendo suporte, mas ele funciona para os propósitos para os quais foi projetado.
# - `experimental`: O autor quer compartilhá-lo com a comunidade, mas não pretende atender
#   a nenhum caso de uso específico.
# - `looking-for-maintainer`: O mantenedor atual gostaria de transferir o crate para outra
#   pessoa.
# - `deprecated`: O mantenedor não recomenda usar este crate (a descrição do crate
#   pode descrever o porquê, pode haver uma solução melhor disponível ou pode haver problemas com
#   o crate que o autor não quer corrigir).
# - `none`: Não exibe nenhum emblema no crates.io, pois o mantenedor optou por não especificar
#   suas intenções; potenciais usuários do crate precisarão investigar por conta própria.
maintenance = { status = "..." }
```

<a id="dependency-sections"></a>
## Seções de dependências

Veja a [página de especificação de dependências](specifying-dependencies.md) para
informações sobre as seções `[dependencies]`, `[dev-dependencies]`,
`[build-dependencies]` e `[target.*.dependencies]` específicas de plataforma.

<a id="the-profile-sections"></a>
## As seções `[profile.*]`

As tabelas `[profile]` oferecem uma maneira de personalizar configurações do compilador, como
otimizações e configurações de depuração. Veja [o capítulo de Perfis (*Profiles*)](profiles.md) para
mais detalhes.



[`cargo init`]: ../commands/cargo-init.md
[`cargo new`]: ../commands/cargo-new.md
[`cargo package`]: ../commands/cargo-package.md
[`cargo run`]: ../commands/cargo-run.md
[crates.io]: https://crates.io/
[docs.rs]: https://docs.rs/
[publishing]: publishing.md
[Rust Edition]: https://doc.rust-lang.org/edition-guide/index.html
[spdx-2.3-license-expressions]: https://spdx.github.io/spdx-spec/v2.3/SPDX-license-expressions/
[spdx-license-list-3.20]: https://github.com/spdx/license-list-data/tree/v3.20
[SPDX site]: https://spdx.org
[TOML]: https://toml.io/
