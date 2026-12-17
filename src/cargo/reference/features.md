# Features

As "*features*" do Cargo fornecem um mecanismo para expressar [compilação condicional][conditional compilation] e
[dependências opcionais](#optional-dependencies). Um *package* define um conjunto de
*features* nomeadas na tabela `[features]` do `Cargo.toml`, e cada *feature* pode
ser habilitada ou desabilitada. *Features* para o *package* que está sendo compilado podem ser
habilitadas na linha de comando com flags como `--features`. *Features* para
dependências podem ser habilitadas na declaração da dependência no `Cargo.toml`.

> **Nota:** Novos *crates* ou versões publicados no crates.io agora são limitados a
> um máximo de 300 *features*. Exceções são concedidas caso a caso.
> Consulte este [artigo no blog][blog post] para detalhes. A participação em discussões de soluções é
> incentivada por meio do canal crates.io no Zulip.

[blog post]: https://blog.rust-lang.org/2023/10/26/broken-badges-and-23k-keywords.html

Veja também o capítulo [Exemplos de Features][Features Examples] para alguns exemplos de como as *features* podem
ser usadas.

[conditional compilation]: https://doc.rust-lang.org/reference/conditional-compilation.html
[Features Examples]: features-examples.md

<a id="the-features-section"></a>
## A seção `[features]`

As *features* são definidas na tabela `[features]` no `Cargo.toml`. Cada *feature*
especifica um array de outras *features* ou dependências opcionais que ela habilita.
Os exemplos a seguir ilustram como as *features* podem ser usadas em uma biblioteca de processamento
de imagens 2D onde o suporte a diferentes formatos de imagem pode ser incluído
opcionalmente:

```toml
[features]
# Define uma feature chamada `webp` que não habilita nenhuma outra feature.
webp = []
```

Com essa *feature* definida, [expressões `cfg`][`cfg` expressions] podem ser usadas para incluir
condicionalmente código que dê suporte à *feature* solicitada em tempo de compilação. Por exemplo,
dentro de `lib.rs` do *package* poderíamos incluir isto:

```rust,ignore
// Isso inclui condicionalmente um módulo que implementa suporte a WEBP.
#[cfg(feature = "webp")]
pub mod webp;
```

O Cargo define as *features* no *package* usando a [flag `--cfg`][`--cfg` flag] do `rustc`, e o código
pode testar a presença delas com o [atributo `cfg`][`cfg` attribute] ou a [macro `cfg`][`cfg` macro].

As *features* podem listar outras *features* para habilitar. Por exemplo, o formato de imagem ICO
pode conter imagens BMP e PNG, portanto, quando ele estiver habilitado, deverá garantir que
essas outras *features* também estejam habilitadas:

```toml
[features]
bmp = []
png = []
ico = ["bmp", "png"]
webp = []
```

Nomes de *features* podem incluir caracteres do [padrão Unicode XID][Unicode XID standard] (que
inclui a maioria das letras) e, além disso, permitem começar com `_` ou dígitos de
`0` a `9`, e após o primeiro caractere também podem conter `-`, `+` ou
`.`.

> **Nota:** O [crates.io] impõe restrições adicionais à sintaxe de nomes de *features*,
> exigindo que sejam apenas caracteres [alfanuméricos ASCII][ASCII alphanumeric] ou `_`, `-` ou `+`.

[crates.io]: https://crates.io/
[Unicode XID standard]: https://unicode.org/reports/tr31/
[ASCII alphanumeric]: https://doc.rust-lang.org/std/primitive.char.html#method.is_ascii_alphanumeric
[`--cfg` flag]: https://doc.rust-lang.org/rustc/command-line-arguments.html#option-cfg
[`cfg` expressions]: https://doc.rust-lang.org/reference/conditional-compilation.html
[`cfg` attribute]: https://doc.rust-lang.org/reference/conditional-compilation.html#the-cfg-attribute
[`cfg` macro]: https://doc.rust-lang.org/std/macro.cfg.html

<a id="the-default-feature"></a>
## A *feature* `default`

Por padrão, todas as *features* são desabilitadas, a menos que sejam explicitamente habilitadas. Isso pode ser
alterado especificando a *feature* `default`:

```toml
[features]
default = ["ico", "webp"]
bmp = []
png = []
ico = ["bmp", "png"]
webp = []
```

Quando o *package* é compilado, a *feature* `default` é habilitada e, por sua vez,
habilita as *features* listadas. Esse comportamento pode ser alterado por:

* A [flag de linha de comando](#command-line-feature-options) `--no-default-features`
  desabilita as *features* padrão do
  *package*.
* A opção `default-features = false` pode ser especificada em uma [declaração de
  dependência](#dependency-features).

> **Importante:** Tenha cuidado ao escolher o conjunto de *features* padrão. As *features*
> padrão são uma conveniência que facilita o uso de um *package* sem
> forçar o usuário a selecionar cuidadosamente quais *features* habilitar para uso
> comum, mas existem algumas desvantagens. Dependências habilitam automaticamente as *features*
> padrão, a menos que `default-features = false` seja especificado. Isso pode tornar
> difícil garantir que as *features* padrão não sejam habilitadas, especialmente
> para uma dependência que aparece múltiplas vezes no grafo de dependências. Todo
> *package* precisa garantir que `default-features = false` esteja especificado para evitar
> habilitá-las.
>
> Outro problema é que remover uma *feature* do conjunto padrão pode ser uma [mudança
> incompatível com SemVer](#semver-compatibility), portanto
> você deve ter certeza de que manterá essas *features*.

<a id="optional-dependencies"></a>
## Dependências opcionais

Dependências podem ser marcadas como "opcionais" (`optional`), o que significa que não serão compiladas
por padrão. Por exemplo, digamos que nossa biblioteca de processamento de imagens 2D use
um *package* externo para lidar com imagens GIF. Isso pode ser expresso assim:

```toml
[dependencies]
gif = { version = "0.11.1", optional = true }
```

Por padrão, essa dependência opcional define implicitamente uma *feature* parecida com
esta:

```toml
[features]
gif = ["dep:gif"]
```

Isso significa que essa dependência só será incluída se a *feature* `gif`
estiver habilitada.
A mesma sintaxe `cfg(feature = "gif")` pode ser usada no código, e a
dependência pode ser habilitada como qualquer *feature*, como `--features gif` (veja
[Opções de *features* na linha de comando](#command-line-feature-options) abaixo).

Em alguns casos, você pode não querer expor uma *feature* que tenha o mesmo nome
da dependência opcional.
Por exemplo, talvez a dependência opcional seja um detalhe interno, ou você
queira agrupar várias dependências opcionais juntas, ou simplesmente queira usar
um nome melhor.
Se você especificar a dependência opcional com o prefixo `dep:` em qualquer lugar
na tabela `[features]`, isso desabilita a *feature* implícita.

> **Nota:** A sintaxe `dep:` só está disponível a partir do Rust 1.60.
> Versões anteriores só podem usar o nome de *feature* implícito.

Por exemplo, digamos que, para suportar o formato de imagem AVIF, nossa biblioteca
precise que outras duas dependências sejam habilitadas:

```toml
[dependencies]
ravif = { version = "0.6.3", optional = true }
rgb = { version = "0.8.25", optional = true }

[features]
avif = ["dep:ravif", "dep:rgb"]
```

Nesse exemplo, a *feature* `avif` habilitará as duas dependências listadas.
Isso também evita a criação das *features* implícitas `ravif` e `rgb`, já que
não queremos que os usuários as habilitem individualmente por serem detalhes internos ao
nosso *crate*.

> **Nota:** Outra forma de incluir uma dependência opcionalmente é usar
> [dependências específicas de plataforma][platform-specific dependencies]. Em vez de usar *features*, elas são
> condicionais com base na plataforma de destino (*target*).

[platform-specific dependencies]: specifying-dependencies.md#platform-specific-dependencies

<a id="dependency-features"></a>
## *Features* de dependências

*Features* de dependências podem ser habilitadas dentro da declaração da dependência. A
chave `features` indica quais *features* habilitar:

```toml
[dependencies]
# Habilita a feature `derive` do serde.
serde = { version = "1.0.118", features = ["derive"] }
```

As [*features* `default`](#the-default-feature) podem ser desabilitadas usando
`default-features = false`:

```toml
[dependencies]
flate2 = { version = "1.0.3", default-features = false, features = ["zlib-rs"] }
```

> **Nota:** Isso pode não garantir que as *features* padrão sejam desabilitadas. Se outra
> dependência incluir `flate2` sem especificar `default-features = false`,
> então as *features* padrão serão habilitadas. Consulte [unificação de
> *features*](#feature-unification) abaixo para mais detalhes.

*Features* de dependências também podem ser habilitadas na tabela `[features]`. A
sintaxe é `"package-name/feature-name"`. Por exemplo:

```toml
[dependencies]
jpeg-decoder = { version = "0.1.20", default-features = false }

[features]
# Habilita o suporte a processamento paralelo habilitando a feature "rayon" do jpeg-decoder.
parallel = ["jpeg-decoder/rayon"]
```

A sintaxe `"package-name/feature-name"` também habilitará `package-name`
se ela for uma dependência opcional. Muitas vezes, não é isso o que você deseja.
Você pode adicionar um `?`, como em `"package-name?/feature-name"`, que só habilitará
a *feature* informada se outra coisa habilitar a dependência opcional.

> **Nota:** A sintaxe `?` só está disponível a partir do Rust 1.60.

Por exemplo, digamos que adicionamos suporte à serialização à nossa
biblioteca, e isso exige habilitar uma *feature* correspondente em algumas dependências
opcionais.
Isso pode ser feito assim:

```toml
[dependencies]
serde = { version = "1.0.133", optional = true }
rgb = { version = "0.8.25", optional = true }

[features]
serde = ["dep:serde", "rgb?/serde"]
```

Nesse exemplo, habilitar a *feature* `serde` habilitará a dependência
`serde`.
Ela também habilitará a *feature* `serde` para a dependência `rgb`, mas apenas se
outra coisa tiver habilitado a dependência `rgb`.

<a id="command-line-feature-options"></a>
## Opções de *features* na linha de comando

As seguintes flags de linha de comando podem ser usadas para controlar quais *features* são
habilitadas:

* `--features` _FEATURES_: Habilita as *features* listadas. Múltiplas *features* podem
  ser separadas por vírgulas ou espaços. Se usar espaços, certifique-se de colocar aspas
  ao redor de todas as *features* ao executar o Cargo a partir de um shell (como `--features
  "foo bar"`). Ao compilar múltiplos *packages* em um [*workspace*][workspace], a
  sintaxe `package-name/feature-name` pode ser usada para especificar *features* para
  membros específicos do *workspace*.
* `--all-features`: Ativa todas as *features* de todos os *packages* selecionados na linha de comando.
* `--no-default-features`: Não ativa a [*feature*
  `default`](#the-default-feature) dos *packages* selecionados.

> **Nota:** Consulte a documentação individual de cada subcomando para obter detalhes. Nem todas as flags estão disponíveis para todos os subcomandos.

[workspace]: workspaces.md

<a id="feature-unification"></a>
## Unificação de *features*

As *features* são exclusivas do *package* que as define. Habilitar uma *feature* em um
*package* não habilita uma *feature* de mesmo nome em outros *packages*.

Quando uma dependência é usada por múltiplos *packages*, o Cargo usará a união de
todas as *features* habilitadas nessa dependência ao compilá-la. Isso ajuda a garantir
que apenas uma única cópia da dependência seja usada. Consulte a [seção de *features*][features section]
da documentação do resolvedor (*resolver*) para mais detalhes.

Por exemplo, vejamos o *package* [`winapi`], que usa um [grande
número][winapi-features] de *features*. Se o seu *package* depender de um *package*
`foo` que habilita as *features* "fileapi" e "handleapi" do `winapi`, e de
outra dependência `bar` que habilita as *features* "std" e "winnt" do
`winapi`, então o `winapi` será compilado com todas essas quatro *features* habilitadas.

![Exemplo de features do winapi](../images/winapi-features.svg)

[`winapi`]: https://crates.io/crates/winapi
[winapi-features]: https://github.com/retep998/winapi-rs/blob/0.3.9/Cargo.toml#L25-L431

Uma consequência disso é que as *features* devem ser *aditivas*. Ou seja, habilitar
uma *feature* não deve desabilitar funcionalidades, e normalmente deve ser seguro
habilitar qualquer combinação de *features*. Uma *feature* não deve introduzir uma
[mudança incompatível com SemVer](#semver-compatibility).

Por exemplo, se você quiser suportar opcionalmente ambientes [`no_std`], **não**
use uma *feature* `no_std`. Em vez disso, use uma *feature* `std` que *habilite*
`std`. Por exemplo:

```rust,ignore
#![no_std]

#[cfg(feature = "std")]
extern crate std;

#[cfg(feature = "std")]
pub fn function_that_requires_std() {
    // ...
}
```

[`no_std`]: https://doc.rust-lang.org/reference/names/preludes.html#the-no_std-attribute
[features section]: resolver.md#features

<a id="mutually-exclusive-features"></a>
### *Features* mutuamente exclusivas

Existem casos raros em que *features* podem ser mutuamente incompatíveis entre
si. Isso deve ser evitado sempre que possível, porque exige
coordenar todos os usos do *package* no grafo de dependências para que cooperem a fim de
evitar habilitá-las juntas. Se não for possível, considere adicionar um erro de
compilação para detectar esse cenário. Por exemplo:

```rust,ignore
#[cfg(all(feature = "foo", feature = "bar"))]
compile_error!("feature \"foo\" and feature \"bar\" cannot be enabled at the same time");
```

Em vez de usar *features* mutuamente exclusivas, considere outras opções:

* Dividir a funcionalidade em *packages* separados.
* Quando houver conflito, [escolher uma *feature* em detrimento de
  outra][feature-precedence]. O *package* [`cfg-if`] pode ajudar a escrever
  expressões `cfg` mais complexas.
* Arquitetar o código para permitir que as *features* sejam habilitadas simultaneamente e usar
  opções em tempo de execução para controlar qual é usada. Por exemplo, use um arquivo de configuração,
  argumento de linha de comando ou variável de ambiente para escolher qual comportamento
  habilitar.

[`cfg-if`]: https://crates.io/crates/cfg-if
[feature-precedence]: features-examples.md#feature-precedence

<a id="inspecting-resolved-features"></a>
### Inspecionando *features* resolvidas

Em grafos de dependências complexos, às vezes pode ser difícil entender como
diferentes *features* acabam sendo habilitadas em vários *packages*. O comando [`cargo tree`]
oferece várias opções para ajudar a inspecionar e visualizar quais *features* estão
habilitadas. Algumas opções para experimentar:

* `cargo tree -e features`: Isso mostrará as *features* no grafo de dependências.
  Cada *feature* aparecerá mostrando qual *package* a habilitou.
* `cargo tree -f "{p} {f}"`: Esta é uma visualização mais compacta que mostra uma
  lista separada por vírgulas das *features* habilitadas em cada *package*.
* `cargo tree -e features -i foo`: Isso inverterá a árvore, mostrando como
  as *features* fluem para o *package* "foo" informado. Isso pode ser útil porque
  visualizar todo o grafo pode ser bastante grande e esmagador. Use isso quando
  estiver tentando descobrir quais *features* estão habilitadas em um *package*
  específico e por quê. Veja o exemplo no final da página de [`cargo tree`] sobre
  como ler essa saída.

[`cargo tree`]: ../commands/cargo-tree.md

<a id="feature-resolver-version-2"></a>
## Resolvedor de *features* versão 2

Um resolvedor (*resolver*) de *features* diferente pode ser especificado com o campo `resolver` no
`Cargo.toml`, desta forma:

```toml
[package]
name = "my-package"
version = "1.0.0"
resolver = "2"
```

Consulte a seção [versões do resolvedor][resolver versions] para mais detalhes sobre como especificar versões do
resolvedor (*resolver*).

O resolvedor versão `"2"` evita unificar *features* em algumas situações em que
essa unificação pode ser indesejada. As situações exatas estão descritas no
[capítulo do resolvedor][resolver-v2], mas, em resumo, ele evita unificar nestas
situações:

* *Features* habilitadas em [dependências específicas de plataforma][platform-specific dependencies] para [arquiteturas de destino (*target*)][target] que não
  estão sendo compiladas no momento são ignoradas.
* [Dependências de build][Build-dependencies] e *proc-macros* não compartilham *features* com dependências
  normais.
* [Dependências de desenvolvimento][Dev-dependencies] não ativam *features*, a menos que se esteja compilando um [alvo (*target*) do Cargo][target] que
  precise delas (como testes ou exemplos).

Evitar a unificação é necessário em algumas situações. Por exemplo, se uma
dependência de build habilita uma *feature* `std`, e a mesma dependência é usada como uma
dependência normal para um ambiente `no_std`, habilitar `std` quebraria a
compilação.

No entanto, uma desvantagem é que isso pode aumentar os tempos de compilação porque a
dependência é compilada múltiplas vezes (cada uma com *features* diferentes). Ao usar
o resolvedor versão `"2"`, recomenda-se verificar se há dependências que
são compiladas múltiplas vezes para reduzir o tempo total de compilação. Se não for *obrigatório*
compilar esses *packages* duplicados com *features* separadas, considere adicionar
*features* à lista `features` na [declaração da
dependência](#dependency-features) para que as duplicatas acabem com as mesmas
*features* (e assim o Cargo a compile apenas uma vez). Você pode detectar essas
dependências duplicadas com o comando [`cargo tree --duplicates`][`cargo tree`].
Ele mostrará quais *packages* são compilados múltiplas vezes; procure por quaisquer
entradas listadas com a mesma versão. Consulte [Inspecionando *features*
resolvidas](#inspecting-resolved-features) para mais informações sobre como obter dados sobre
as *features* resolvidas. Para dependências de build, isso não é necessário se você
estiver fazendo compilação cruzada com a flag `--target`, pois dependências de build são
sempre compiladas separadamente das dependências normais nesse cenário.

[target]: ../appendix/glossary.md#target

<a id="resolver-version-2-command-line-flags"></a>
### Flags de linha de comando do resolvedor versão 2

A configuração `resolver = "2"` também altera o comportamento das [opções de linha de comando](#command-line-feature-options) `--features` e
`--no-default-features`.

Com a versão `"1"`, você só pode habilitar *features* para o *package* no
diretório de trabalho atual. Por exemplo, em um *workspace* com os *packages* `foo` e
`bar`, se você estivesse no diretório do *package* `foo` e executasse o comando
`cargo build -p bar --features bar-feat`, isso falharia porque a flag
`--features` só permitia habilitar *features* em `foo`.

Com `resolver = "2"`, as flags de *features* permitem habilitar *features* para qualquer um
dos *packages* selecionados na linha de comando com as flags `-p` e `--workspace`.
Por exemplo:

```sh
# Este comando é permitido com resolver = "2", independentemente de qual diretório
# você esteja.
cargo build -p foo -p bar --features foo-feat,bar-feat

# Este equivalente explícito funciona com qualquer versão do resolvedor:
cargo build -p foo -p bar --features foo/foo-feat,bar/bar-feat
```

Além disso, com `resolver = "1"`, a flag `--no-default-features` apenas
desabilita a *feature* padrão para o *package* no diretório atual. Com a
versão "2", ela desabilitará as *features* padrão para todos os membros do *workspace*.

[resolver versions]: resolver.md#resolver-versions
[build-dependencies]: specifying-dependencies.md#build-dependencies
[dev-dependencies]: specifying-dependencies.md#development-dependencies
[resolver-v2]: resolver.md#feature-resolver-version-2

<a id="build-scripts"></a>
## Scripts de build

[Scripts de build][Build scripts] podem detectar quais *features* estão habilitadas no *package*
inspecionando a variável de ambiente `CARGO_FEATURE_<name>`, onde `<name>` é
o nome da *feature* convertido para maiúsculas e `-` convertido para `_`.

[build scripts]: build-scripts.md

<a id="required-features"></a>
## *Features* obrigatórias

O [campo `required-features`][`required-features` field] pode ser usado para desabilitar [alvos do Cargo][Cargo targets]
específicos caso uma *feature* não esteja habilitada. Consulte a documentação vinculada para mais
detalhes.

[`required-features` field]: cargo-targets.md#the-required-features-field
[Cargo targets]: cargo-targets.md

<a id="semver-compatibility"></a>
## Compatibilidade SemVer

Habilitar uma *feature* não deve introduzir uma mudança incompatível com SemVer. Por
exemplo, a *feature* não deve alterar uma API existente de uma maneira que possa
quebrar usos existentes. Mais detalhes sobre quais mudanças são compatíveis podem ser
encontrados no [capítulo Compatibilidade SemVer](semver.md).

Deve-se tomar cuidado ao adicionar e remover definições de *features* e dependências
opcionais, pois essas alterações às vezes podem quebrar a compatibilidade retroativa. Mais
detalhes podem ser encontrados na [seção Cargo](semver.md#cargo) do capítulo
Compatibilidade SemVer. Em resumo, siga estas regras:

* O seguinte normalmente é seguro de se fazer em um lançamento *minor*:
  * Adicionar uma [nova *feature*][cargo-feature-add] ou [dependência opcional][cargo-dep-add].
  * [Alterar as *features* usadas em uma dependência][cargo-change-dep-feature].
* O seguinte normalmente **não** deve ser feito em um lançamento *minor*:
  * [Remover uma *feature*][cargo-feature-remove] ou [dependência opcional][cargo-remove-opt-dep].
  * [Mover código público existente para trás de uma *feature*][item-remove].
  * [Remover uma *feature* de uma lista de *features*][cargo-feature-remove-another].

Consulte os links para ressalvas e exemplos.

[cargo-change-dep-feature]: semver.md#cargo-change-dep-feature
[cargo-dep-add]: semver.md#cargo-dep-add
[cargo-feature-add]: semver.md#cargo-feature-add
[item-remove]: semver.md#item-remove
[cargo-feature-remove]: semver.md#cargo-feature-remove
[cargo-remove-opt-dep]: semver.md#cargo-remove-opt-dep
[cargo-feature-remove-another]: semver.md#cargo-feature-remove-another

<a id="feature-documentation-and-discovery"></a>
## Documentação e descoberta de *features*

Recomenda-se que você documente quais *features* estão disponíveis no seu *package*.
Isso pode ser feito adicionando [comentários de documentação][doc comments] no topo de `lib.rs`. Como
exemplo, veja o [código-fonte do *crate* `regex`][regex crate source], que quando renderizado pode ser visualizado no
[docs.rs][regex-docs-rs]. Se você tiver outra documentação, como um guia do
usuário, considere adicionar a documentação lá (por exemplo, veja [serde.rs]).
Se você tiver um projeto binário, considere documentar as *features* no README
ou em outra documentação do projeto (por exemplo, veja [sccache]).

Documentar claramente as *features* pode definir expectativas sobre *features* que são
consideradas "instáveis" ou que de outro modo não devem ser usadas. Por exemplo, se houver
uma dependência opcional, mas você não quiser que os usuários listem explicitamente essa
dependência opcional como uma *feature*, exclua-a da lista documentada.

Documentações publicadas no [docs.rs] podem usar metadados no `Cargo.toml` para
controlar quais *features* são habilitadas quando a documentação é gerada. Consulte a
[documentação de metadados do docs.rs][docs.rs metadata documentation] para mais detalhes.

> **Nota:** O Rustdoc possui suporte experimental para anotar a documentação
> a fim de indicar quais *features* são necessárias para usar determinadas APIs. Consulte a
> documentação de `doc_cfg` para mais detalhes. Um exemplo é a [documentação do
> `syn`][`syn` documentation], onde você pode ver caixas coloridas que indicam quais *features*
> são necessárias para utilizá-la.

[docs.rs metadata documentation]: https://docs.rs/about/metadata
[docs.rs]: https://docs.rs/
[serde.rs]: https://serde.rs/feature-flags.html
[doc comments]: https://doc.rust-lang.org/rustdoc/how-to-write-documentation.html
[regex crate source]: https://github.com/rust-lang/regex/blob/1.4.2/src/lib.rs#L488-L583
[regex-docs-rs]: https://docs.rs/regex/1.4.2/regex/#crate-features
[sccache]: https://github.com/mozilla/sccache/blob/0.2.13/README.md#build-requirements
[`syn` documentation]: https://docs.rs/syn/1.0.54/syn/#modules

<a id="discovering-features"></a>
### Descobrindo *features*

Quando as *features* são documentadas na API da biblioteca, isso pode tornar mais fácil para
os seus usuários descobrirem quais *features* estão disponíveis e o que elas fazem. Se a
documentação de *features* de um *package* não estiver prontamente disponível, você pode olhar o
arquivo `Cargo.toml`, embora às vezes possa ser difícil encontrá-lo. A
página do *crate* no [crates.io] tem um link para o repositório de código-fonte, se disponível.
Ferramentas como [`cargo vendor`] ou [cargo-clone-crate] podem ser usadas para baixar o
código-fonte e inspecioná-lo.

[`cargo vendor`]: ../commands/cargo-vendor.md
[cargo-clone-crate]: https://crates.io/crates/cargo-clone-crate

<a id="feature-combinations"></a>
## Combinações de *features*

Como as *features* são uma forma de compilação condicional, elas exigem um número exponencial de configurações e casos de teste para serem 100% cobertas. Por padrão, testes, documentações e outras ferramentas como o [Clippy](https://github.com/rust-lang/rust-clippy) serão executados apenas com o conjunto padrão de *features*.

Incentivamos você a considerar sua estratégia e ferramental em relação às diferentes combinações de *features* --- Cada projeto terá requisitos diferentes em conjunto com tempo, recursos e a relação custo-benefício de cobrir cenários específicos. Configurações comuns podem ser com / sem *features* padrão, combinações específicas de *features* ou todas as combinações de *features*.
