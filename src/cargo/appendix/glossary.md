<a id="glossary"></a>
# Glossário

<a id="artifact"></a>
## Artefato

Um *artefato* é o arquivo ou conjunto de arquivos criado como resultado do
processo de compilação. Isso inclui bibliotecas vinculáveis, binários executáveis
e documentação gerada.

## Cargo

*Cargo* é o [*gerenciador de packages*](#package-manager) do Rust, e o tópico principal
deste livro.

## Cargo.lock

Veja [*arquivo de trava* (*lock file*)](#lock-file).

## Cargo.toml

Veja [*manifesto*](#manifest).

## Crate

Um *crate* Rust é uma biblioteca ou um programa executável, chamado de
*crate de biblioteca* (*library crate*) ou *crate binário* (*binary crate*), respectivamente.

Cada [alvo](#target) definido para um [package](#package) Cargo é um *crate*.

De forma mais ampla, o termo *crate* pode se referir tanto ao código-fonte do alvo quanto
ao artefato compilado que o alvo produz. Ele também pode se referir a um
*package* compactado obtido de um [*registry*](#registry).

O código-fonte de um determinado *crate* pode ser subdividido em [*módulos*](#module).

<a id="edition"></a>
## Edição

Uma *edição do Rust* (*Rust edition*) é um marco de desenvolvimento da linguagem Rust. A
[edição de um *package*][edition-field] é especificada no
[manifesto](#manifest) `Cargo.toml`, e alvos individuais podem especificar qual edição
usam. Consulte o [Guia de Edições][edition guide] para mais informações.

## Feature

O significado de *feature* depende do contexto:

- Uma [*feature*][feature] é uma flag nomeada que permite compilação
  condicional. Uma *feature* pode se referir a uma dependência opcional ou a um nome
  arbitrário definido em um [manifesto](#manifest) `Cargo.toml` que pode ser verificado
  dentro do código-fonte.

- O Cargo possui [*flags de recursos instáveis* (*unstable feature flags*)][cargo-unstable] que podem ser usadas para
  habilitar comportamentos experimentais do próprio Cargo.

- O compilador Rust e o Rustdoc possuem suas próprias flags de recursos instáveis (consulte
  [The Unstable Book][unstable-book] e [The Rustdoc
  Book][rustdoc-unstable]).

- Alvos de CPU possuem [*target features*][target-feature] que especificam
  capacidades de uma CPU.

<a id="index"></a>
## Índice

O *índice* (*index*) é a lista pesquisável de [*crates*](#crate) em um
[*registry*](#registry).

<a id="lock-file"></a>
## Arquivo de Trava (*Lock file*)

O *arquivo de trava* (*lock file*) `Cargo.lock` é um arquivo que captura a versão exata de
cada dependência usada em um [*workspace*](#workspace) ou
[*package*](#package). Ele é gerado automaticamente pelo Cargo. Consulte
[Cargo.toml vs Cargo.lock].

<a id="manifest"></a>
## Manifesto

Um [*manifesto*][manifest] é uma descrição de um [package](#package) ou de um
[workspace](#workspace) em um arquivo chamado `Cargo.toml`.

Um [*manifesto virtual* (*virtual manifest*)][virtual] é um arquivo `Cargo.toml` que descreve apenas um
*workspace* e não inclui um *package*.

<a id="member"></a>
## Membro

Um *membro* é um [*package*](#package) que pertence a um
[*workspace*](#workspace).

<a id="module"></a>
## Módulo

O sistema de módulos do Rust é usado para organizar código em unidades lógicas chamadas
*módulos*, que fornecem namespaces isolados dentro do código.

O código-fonte de um determinado [crate](#crate) pode ser subdividido em um ou mais
módulos separados. Isso geralmente é feito para organizar o código em áreas de
funcionalidade relacionada ou para controlar o escopo visível (público/privado) de
símbolos dentro do código-fonte (structs, funções e assim por diante).

Um arquivo [`Cargo.toml`](#manifest) trata principalmente do
[package](#package) que ele define, seus *crates* e os *packages* dos *crates* dos
quais eles dependem. Ainda assim, você verá o termo "módulo" com frequência ao
trabalhar com Rust, então deve compreender sua relação com um determinado *crate*.

## Package

Um *package* é uma coleção de arquivos-fonte e um arquivo
[*manifesto*](#manifest) `Cargo.toml` que descreve o *package*. Um *package* possui um nome
e uma versão que são usados para especificar dependências entre *packages*.

Um *package* contém múltiplos [*alvos*](#target), cada um dos quais é um
[*crate*](#crate). O arquivo `Cargo.toml` descreve o tipo dos *crates*
(binário ou biblioteca) dentro do *package*, juntamente com alguns metadados sobre cada
um --- como cada um deve ser compilado, quais são suas dependências diretas, etc., conforme
descrito ao longo deste livro.

A *raiz do package* (*package root*) é o diretório onde o manifesto `Cargo.toml` do *package*
está localizado. (Compare com [*raiz do workspace*](#workspace).)

A [*especificação de ID de package*][pkgid-spec], ou *SPEC*, é uma string usada para
referenciar de forma única uma versão específica de um *package* de uma fonte específica.

Projetos Rust de pequeno a médio porte precisarão apenas de um único *package*, embora seja
comum que tenham múltiplos *crates*.

Projetos maiores podem envolver múltiplos *packages*, caso em que
[*workspaces*](#workspace) do Cargo podem ser usados para gerenciar dependências comuns e outros
metadados relacionados entre os *packages*.

<a id="package-manager"></a>
## Gerenciador de Packages

De modo geral, um *gerenciador de pacotes* (*package manager*) é um programa (ou coleção de
programas relacionados) em um ecossistema de software que automatiza o processo de obter,
instalar e atualizar artefatos. Dentro de um ecossistema de linguagem de programação,
um gerenciador de pacotes é uma ferramenta voltada a desenvolvedores cuja funcionalidade principal é
baixar artefatos de bibliotecas e suas dependências de algum repositório
central; essa capacidade geralmente é combinada com a habilidade de realizar
compilações de software (invocando o compilador específico da linguagem).

O [*Cargo*](#cargo) é o gerenciador de *packages* dentro do ecossistema Rust. O Cargo
baixa as dependências do seu [package](#package) Rust
([*artefatos*](#artifact) conhecidos como [*crates*](#crate)), compila seus
*packages*, cria *packages* distribuíveis e (opcionalmente) os envia para o
[crates.io][], o [*registry* de *packages*](#registry) da comunidade Rust.

<a id="package-registry"></a>
## Registry de Packages

Veja [*registry*](#registry).

<a id="project"></a>
## Projeto

Outro nome para um [package](#package).

## Registry

Um *registry* é um serviço que contém uma coleção de
[*crates*](#crate) para download que podem ser instalados ou usados como dependências para um
[*package*](#package). O *registry* padrão no ecossistema Rust é o
[crates.io](https://crates.io). O *registry* possui um [*índice*](#index) que
contém uma lista de todos os *crates* e informa ao Cargo como baixar os *crates* que
são necessários.

<a id="source"></a>
## Fonte

Uma *fonte* (*source*) é um provedor que contém [*crates*](#crate) que podem ser incluídos
como dependências para um [*package*](#package). Existem vários tipos de
fontes:

- **Fonte de registry** (*Registry source*) --- Veja [registry](#registry).
- **Fonte de registry local** (*Local registry source*) --- Um conjunto de *crates* armazenados como arquivos compactados no
  sistema de arquivos. Consulte [Fontes de Registry Local][Local Registry Sources].
- **Fonte de diretório** (*Directory source*) --- Um conjunto de *crates* armazenados como arquivos descompactados no
  sistema de arquivos. Consulte [Fontes de Diretório][Directory Sources].
- **Fonte de caminho** (*Path source*) --- Um *package* individual localizado no sistema de arquivos (como uma
  [dependência de caminho][path dependency]) ou um conjunto de múltiplos *packages* (como [sobrescritas de caminho][path overrides]).
- **Fonte git** (*Git source*) --- *Packages* localizados em um repositório git (como uma [dependência git][git dependency] ou [fonte git][git source]).

Consulte [Substituição de Fontes][Source Replacement] para mais informações.

## Spec

Veja [especificação de ID de package](#package).

<a id="target"></a>
## Alvo (*Target*)

O significado do termo *alvo* (*target*) depende do contexto:

- **Alvo do Cargo** (*Cargo Target*) --- [*Packages*](#package) do Cargo consistem em *alvos* (*targets*) que
  correspondem aos [*artefatos*](#artifact) que serão produzidos. *Packages* podem
  ter alvos de biblioteca, binário, exemplo, teste e benchmark. A
  [lista de alvos][targets] é configurada no [*manifesto*](#manifest) `Cargo.toml`,
  muitas vezes inferida automaticamente pelo [layout de
  diretórios][directory layout] dos arquivos-fonte.
- **Diretório Target** (*Target Directory*) --- O Cargo coloca os artefatos compilados no diretório *target*.
  Por padrão, este é um diretório chamado `target` na raiz do [*workspace*](#workspace),
  ou na raiz do *package* se não estiver usando um *workspace*. O diretório pode ser alterado com
  a opção de linha de comando `--target-dir`, a [variável de ambiente][environment variable] `CARGO_TARGET_DIR`
  ou a [opção de configuração][config option] `build.target-dir`.
  Para mais informações, consulte a documentação do [cache de build][build cache].
- **Arquitetura Alvo** (*Target Architecture*) --- O sistema operacional e a arquitetura de máquina para os
  artefatos compilados são normalmente chamados de *alvo* (*target*).
- **Tupla de Alvo** (*Target Tuple*) --- Uma tupla é um formato específico para especificar uma arquitetura
  alvo. As tuplas podem ser chamadas de *target tuple* (tupla de alvo), que é a
  arquitetura para o artefato produzido, e *host tuple* (tupla de hospedeiro), que é a
  arquitetura na qual o compilador está sendo executado. A *target tuple* pode ser
  especificada com a opção de linha de comando `--target` ou a [opção de configuração][config option] `build.target`.
  O formato geral da tupla é
  `<arch><sub>-<vendor>-<sys>-<abi>`, onde:

  - `arch` = A arquitetura base da CPU, por exemplo `x86_64`, `i686`, `arm`,
    `thumb`, `mips`, etc.
  - `sub` = A subarquitetura da CPU, por exemplo `arm` tem `v7`, `v7s`,
    `v5te`, etc.
  - `vendor` = O fornecedor, por exemplo `unknown`, `apple`, `pc`, `nvidia`, etc.
  - `sys` = O nome do sistema, por exemplo `linux`, `windows`, `darwin`, etc.
    `none` é normalmente usado para *bare-metal* sem um sistema operacional.
  - `abi` = A ABI, por exemplo `gnu`, `android`, `eabi`, etc.

  Alguns parâmetros podem ser omitidos. Execute `rustc --print target-list` para ver uma lista de
  alvos (*targets*) suportados.

<a id="test-targets"></a>
## Alvos de Teste (*Test Targets*)

Os *alvos de teste* (*test targets*) do Cargo geram binários que ajudam a verificar o funcionamento adequado e a
corretude do código. Existem dois tipos de artefatos de teste:

* **Teste unitário** (*Unit test*) --- Um *teste unitário* é um binário executável compilado diretamente
  a partir de um alvo de biblioteca ou binário. Ele contém todo o conteúdo do código da biblioteca
  ou binário e executa funções anotadas com `#[test]`, com o objetivo de verificar
  unidades individuais de código.
* **Alvo de teste de integração** (*Integration test target*) --- Um [*alvo de teste de integração*][integration-tests]
  é um binário executável compilado a partir de um *alvo de teste* (*test target*)
  que é um [*crate*](#crate) distinto cujo código-fonte está localizado no
  diretório `tests` ou especificado pela [tabela `[[test]]`][targets] no
  [*manifesto*](#manifest) `Cargo.toml`. Ele se destina apenas a testar a API pública
  de uma biblioteca ou executar um binário para verificar seu funcionamento.

## Workspace

Um [*workspace*][workspace] é uma coleção de um ou mais
[*packages*](#package) que compartilham resolução de dependências comum (com um
[*arquivo de trava*](#lock-file) `Cargo.lock` compartilhado), diretório de saída e várias
configurações, como perfis.

Um [*workspace virtual*][virtual] é um *workspace* em que o [*manifesto*](#manifest) `Cargo.toml` raiz
não define um *package* e apenas lista os
[*membros*](#member) do *workspace*.

A *raiz do workspace* (*workspace root*) é o diretório onde o manifesto `Cargo.toml` do *workspace*
está localizado. (Compare com [*raiz do package*](#package).)


[Cargo.toml vs Cargo.lock]: ../guide/cargo-toml-vs-cargo-lock.md
[Directory Sources]: ../reference/source-replacement.md#directory-sources
[Local Registry Sources]: ../reference/source-replacement.md#local-registry-sources
[Source Replacement]: ../reference/source-replacement.md
[build cache]: ../reference/build-cache.html
[cargo-unstable]: ../reference/unstable.md
[config option]: ../reference/config.md
[crates.io]: https://crates.io/
[directory layout]: ../guide/project-layout.md
[edition guide]: https://doc.rust-lang.org/edition-guide/index.html
[edition-field]: ../reference/manifest.md#the-edition-field
[environment variable]: ../reference/environment-variables.md
[feature]: ../reference/features.md
[git dependency]: ../reference/specifying-dependencies.md#specifying-dependencies-from-git-repositories
[git source]: ../reference/source-replacement.md
[integration-tests]: ../reference/cargo-targets.md#integration-tests
[manifest]: ../reference/manifest.md
[path dependency]: ../reference/specifying-dependencies.md#specifying-path-dependencies
[path overrides]: ../reference/overriding-dependencies.md#paths-overrides
[pkgid-spec]: ../reference/pkgid-spec.md
[rustdoc-unstable]: https://doc.rust-lang.org/nightly/rustdoc/unstable-features.html
[target-feature]: https://doc.rust-lang.org/reference/attributes/codegen.html#the-target_feature-attribute
[targets]: ../reference/cargo-targets.md#configuring-a-target
[unstable-book]: https://doc.rust-lang.org/nightly/unstable-book/index.html
[virtual]: ../reference/workspaces.md
[workspace]: ../reference/workspaces.md
