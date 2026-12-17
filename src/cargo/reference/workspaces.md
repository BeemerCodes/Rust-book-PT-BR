# Workspaces

Um *workspace* é uma coleção de um ou mais *packages*, chamados de *membros do workspace* (*workspace members*), que são gerenciados em conjunto.

Os pontos principais dos *workspaces* são:

* Comandos comuns podem ser executados em todos os membros do *workspace*, como `cargo check --workspace`.
* Todos os *packages* compartilham um arquivo [`Cargo.lock`] comum, que reside na *raiz do workspace* (*workspace root*).
* Todos os *packages* compartilham um [diretório de saída][output directory] comum, que por padrão é um diretório chamado `target` na *raiz do workspace*.
* Compartilhamento de metadados de *package*, como com [`workspace.package`](#the-package-table).
* As seções [`[patch]`][patch], [`[replace]`][replace] e [`[profile.*]`][profiles] no `Cargo.toml` são reconhecidas apenas no manifesto *raiz*, e ignoradas nos manifestos dos *crates* membros.

O `Cargo.toml` raiz de um *workspace* suporta as seguintes seções:

* [`[workspace]`](#the-workspace-section) --- Define um *workspace*.
  * [`resolver`](resolver.md#resolver-versions) --- Define o resolvedor (*resolver*) de dependências a ser usado.
  * [`members`](#the-members-and-exclude-fields) --- *Packages* a incluir no *workspace*.
  * [`exclude`](#the-members-and-exclude-fields) --- *Packages* a excluir do *workspace*.
  * [`default-members`](#the-default-members-field) --- *Packages* nos quais operar quando um *package* específico não foi selecionado.
  * [`package`](#the-package-table) --- Chaves para herança em *packages*.
  * [`dependencies`](#the-dependencies-table) --- Chaves para herança em dependências de *packages*.
  * [`lints`](#the-lints-table) --- Chaves para herança em lints de *packages*.
  * [`metadata`](#the-metadata-table) --- Configurações extras para ferramentas externas.
* [`[patch]`](overriding-dependencies.md#the-patch-section) --- Sobrescreve dependências.
* [`[replace]`](overriding-dependencies.md#the-replace-section) --- Sobrescreve dependências (obsoleto).
* [`[profile]`](profiles.md) --- Configurações e otimizações do compilador.

<a id="the-workspace-section"></a>
## A seção `[workspace]`

Para criar um *workspace*, você adiciona a tabela `[workspace]` a um `Cargo.toml`:
```toml
[workspace]
# ...
```

No mínimo, um *workspace* precisa ter um membro, seja com um *package* raiz ou como um manifesto virtual.

<a id="root-package"></a>
### Package raiz

Se a [seção `[workspace]`](#the-workspace-section) for adicionada a um `Cargo.toml` que já define um `[package]`, o *package* passa a ser o *package raiz* (*root package*) do *workspace*. A *raiz do workspace* (*workspace root*) é o diretório onde o `Cargo.toml` do *workspace* está localizado.

```toml
[workspace]

[package]
name = "hello_world" # o nome do package
version = "0.1.0"    # a versão atual, obedecendo ao semver
```

<a id="virtual-workspace"></a>
### Workspace virtual

Como alternativa, um arquivo `Cargo.toml` pode ser criado com uma seção `[workspace]`, mas sem uma [seção `[package]`][package]. Isso é chamado de *manifesto virtual* (*virtual manifest*). Isso costuma ser útil quando não há um *package* "principal", ou quando você deseja manter todos os *packages* organizados em diretórios separados.

```toml
# [PROJECT_DIR]/Cargo.toml
[workspace]
members = ["hello_world"]
resolver = "3"
```

```toml
# [PROJECT_DIR]/hello_world/Cargo.toml
[package]
name = "hello_world" # o nome do package
version = "0.1.0"    # a versão atual, obedecendo ao semver
edition = "2024"     # a edição, não terá efeito sobre o resolvedor usado no workspace
```

Ao ter um *workspace* sem um *package* raiz:

- [`resolver`](resolver.md#resolver-versions) deve ser definido explicitamente em *workspaces* virtuais, pois eles não possuem [`package.edition`][package-edition] a partir da qual inferir a [versão do resolvedor](resolver.md#resolver-versions).
- Comandos executados na raiz do *workspace* serão executados em todos os membros do *workspace* por padrão; veja [`default-members`](#the-default-members-field).

<a id="the-members-and-exclude-fields"></a>
## Os campos `members` e `exclude`

Os campos `members` e `exclude` definem quais *packages* são membros do *workspace*:

```toml
[workspace]
members = ["member1", "path/to/member2", "crates/*"]
exclude = ["crates/foo", "path/to/other"]
```

Todas as [dependências `path`][`path` dependencies] que residem no diretório do *workspace* tornam-se membros automaticamente. Membros adicionais podem ser listados com a chave `members`, que deve ser um array de strings contendo diretórios com arquivos `Cargo.toml`.

A lista `members` também suporta [globs] para corresponder a múltiplos caminhos, usando padrões típicos de *glob* de nome de arquivo como `*` e `?`.

> **Dica:** Mantenha todos os *packages* membros em um diretório plano (comumente `crates/`)
> e use um padrão *glob* para o campo `members`, por exemplo,
> `members = ["crates/*"]`. Isso minimiza o trabalho constante de manutenção na lista `members`.

A chave `exclude` pode ser usada para impedir que caminhos sejam incluídos em um *workspace*. Isso pode ser útil se não for desejado que algumas dependências de caminho (`path`) façam parte do *workspace*, ou quando você estiver usando um padrão *glob* e quiser remover um diretório.

Quando você estiver dentro de um subdiretório no *workspace*, o Cargo pesquisará automaticamente os diretórios pai por um arquivo `Cargo.toml` com uma definição `[workspace]` para determinar qual *workspace* usar. A chave de manifesto [`package.workspace`] pode ser usada em *crates* membros para apontar para a raiz de um *workspace* e sobrescrever essa busca automática. A configuração manual pode ser útil se o membro não estiver dentro de um subdiretório da raiz do *workspace*.

<a id="package-selection"></a>
### Seleção de package

Em um *workspace*, comandos do Cargo relacionados a *packages*, como [`cargo build`], podem usar as flags de linha de comando `-p` / `--package` ou `--workspace` para determinar em quais *packages* operar. Se nenhuma dessas flags for especificada, o Cargo usará o *package* no diretório de trabalho atual. No entanto, se o diretório atual for a raiz de um *workspace*, serão usados os [`default-members`](#the-default-members-field).

<a id="the-default-members-field"></a>
## O campo `default-members`

O campo `default-members` especifica os caminhos dos [membros](#the-members-and-exclude-fields) nos quais operar quando você estiver na raiz do *workspace* e as flags de seleção de *package* não forem usadas:

```toml
[workspace]
members = ["path/to/member1", "path/to/member2", "path/to/member3/*"]
default-members = ["path/to/member2", "path/to/member3/foo"]
```

> **Nota:** Quando um [package raiz](#root-package) está presente,
> você só pode operar nele usando as flags `--package` e `--workspace`.

Quando não especificado, o [package raiz](#root-package) será usado.
No caso de um [workspace virtual](#virtual-workspace), todos os membros serão usados
(como se `--workspace` tivesse sido especificado na linha de comando).

<a id="the-package-table"></a>
## A tabela `package`

A tabela `workspace.package` é onde você define chaves que podem ser
herdadas pelos membros de um *workspace*. Essas chaves podem ser herdadas
definindo-as no *package* membro com `{chave}.workspace = true`.

Chaves suportadas:

|                         |                 |
|-------------------------|-----------------|
| `authors` (obsoleto)    | `categories`    |
| `description`           | `documentation` |
| `edition`               | `exclude`       |
| `homepage`              | `include`       |
| `keywords`              | `license`       |
| `license-file`          | `publish`       |
| `readme`                | `repository`    |
| `rust-version`          | `version`       |

- `license-file` e `readme` são relativos à raiz do *workspace*
- `include` e `exclude` são relativos à raiz do seu *package*

Exemplo:
```toml
# [PROJECT_DIR]/Cargo.toml
[workspace]
members = ["bar"]

[workspace.package]
version = "1.2.3"
description = "A short description of my package"
documentation = "https://example.com/bar"
```

```toml
# [PROJECT_DIR]/bar/Cargo.toml
[package]
name = "bar"
version.workspace = true
description.workspace = true
documentation.workspace = true
```

> **MSRV:** Requer 1.64+

<a id="the-dependencies-table"></a>
## A tabela `dependencies`

A tabela `workspace.dependencies` é onde você define dependências para serem
herdadas pelos membros de um *workspace*.

Especificar uma dependência de *workspace* é semelhante a [dependências de package][specifying-dependencies], exceto:
- Dependências desta tabela não podem ser declaradas como `optional`
- [`features`][features] declaradas nesta tabela são aditivas em relação às `features` de `[dependencies]`
- `default-features` declarado em uma dependência de *package* sobrescreve o valor definido aqui em *packages* da Edição 2024 (requer Rust 1.99+). Antes do Rust 1.99, ou em edições anteriores, `default-features = false` no nível do *package* pode ser ignorado ou rejeitado, a menos que a dependência do *workspace* também desabilite as *features* padrão.

Você pode então [herdar a dependência do workspace como uma dependência do package][inheriting-a-dependency-from-a-workspace]

Exemplo:
```toml
# [PROJECT_DIR]/Cargo.toml
[workspace]
members = ["bar"]

[workspace.dependencies]
cc = "1.0.73"
rand = "0.8.5"
regex = { version = "1.6.0", default-features = false, features = ["std"] }
serde = { version = "1.0.190", default-features = true }
```

```toml
# [PROJECT_DIR]/bar/Cargo.toml
[package]
name = "bar"
version = "0.2.0"
edition = "2024"

[dependencies]
regex = { workspace = true, features = ["unicode"] }
serde = { workspace = true, default-features = false }

[build-dependencies]
cc.workspace = true

[dev-dependencies]
rand.workspace = true
```

> **MSRV:** Requer 1.64+

<a id="the-lints-table"></a>
## A tabela `lints`

A tabela `workspace.lints` é onde você define a configuração de lints a ser herdada pelos membros de um *workspace*.

Especificar uma configuração de lints de *workspace* é semelhante aos [lints de package](manifest.md#the-lints-section).

Exemplo:

```toml
# [PROJECT_DIR]/Cargo.toml
[workspace]
members = ["crates/*"]

[workspace.lints.rust]
unsafe_code = "forbid"
```

```toml
# [PROJECT_DIR]/crates/bar/Cargo.toml
[package]
name = "bar"
version = "0.1.0"

[lints]
workspace = true
```

> **MSRV:** Respeitado a partir da versão 1.74

<a id="the-metadata-table"></a>
## A tabela `metadata`

A tabela `workspace.metadata` é ignorada pelo Cargo e não gerará avisos. Esta seção pode ser usada por ferramentas que desejam armazenar configurações do *workspace* no `Cargo.toml`. Por exemplo:

```toml
[workspace]
members = ["member1", "member2"]

[workspace.metadata.webcontents]
root = "path/to/webproject"
tool = ["npm", "run", "build"]
# ...
```

Existe um conjunto semelhante de tabelas no nível do *package* em [`package.metadata`][package-metadata]. Embora o Cargo não especifique um formato para o conteúdo de nenhuma dessas tabelas, sugere-se que ferramentas externas possam desejar usá-las de maneira consistente, como consultar os dados em `workspace.metadata` caso falte algum dado em `package.metadata`, se isso fizer sentido para a ferramenta em questão.

[package]: manifest.md#the-package-section
[`Cargo.lock`]: ../guide/cargo-toml-vs-cargo-lock.md
[package-metadata]: manifest.md#the-metadata-table
[package-edition]: manifest.md#the-edition-field
[output directory]: build-cache.md
[patch]: overriding-dependencies.md#the-patch-section
[replace]: overriding-dependencies.md#the-replace-section
[profiles]: profiles.md
[`path` dependencies]: specifying-dependencies.md#specifying-path-dependencies
[`package.workspace`]: manifest.md#the-workspace-field
[globs]: https://docs.rs/glob/0.3.0/glob/struct.Pattern.html
[`cargo build`]: ../commands/cargo-build.md
[specifying-dependencies]: specifying-dependencies.md
[features]: features.md
[inheriting-a-dependency-from-a-workspace]: specifying-dependencies.md#inheriting-a-dependency-from-a-workspace
