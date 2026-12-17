<a id="cargo-targets"></a>
# Alvos do Cargo

Os *packages* do Cargo consistem em *alvos* (*targets*), que correspondem a arquivos-fonte que podem
ser compilados em um *crate*. Os *packages* podem ter alvos de [biblioteca](#library),
[binário](#binaries), [exemplo](#examples), [teste](#tests) e
[benchmark](#benchmarks). A lista de alvos pode ser configurada no
manifesto `Cargo.toml`, embora frequentemente seja [inferida automaticamente](#target-auto-discovery)
pelo [layout de diretórios][package layout] dos arquivos-fonte.

Veja [Configurando um alvo](#configuring-a-target) abaixo para obter detalhes sobre
como configurar as opções de um alvo.

<a id="library"></a>
## Biblioteca

O alvo de biblioteca define uma "biblioteca" que pode ser usada e vinculada por outras
bibliotecas e executáveis. O nome do arquivo padrão é `src/lib.rs`, e o nome
da biblioteca assume por padrão o nome do *package*, com quaisquer hífens substituídos
por sublinhados (`_`). Um *package* pode ter apenas uma biblioteca. As configurações da
biblioteca podem ser [personalizadas][customized] na tabela `[lib]` no `Cargo.toml`.

```toml
# Exemplo de personalização da biblioteca no Cargo.toml.
[lib]
crate-type = ["cdylib"]
bench = false
```

<a id="binaries"></a>
## Binários

Alvos binários são programas executáveis que podem ser rodados após serem compilados.
O código-fonte de um binário pode estar em `src/main.rs` e/ou armazenado no [diretório
`src/bin/`][package layout]. Para `src/main.rs`, o nome padrão do binário é o
nome do *package*. As configurações de cada binário podem ser [personalizadas][customized] nas tabelas `[[bin]]`
no `Cargo.toml`.

Os binários podem usar a API pública da biblioteca do *package*. Eles também são vinculados
com as [`[dependencies]`][dependencies] definidas no `Cargo.toml`.

Você pode executar binários individuais com o comando [`cargo run`] utilizando a opção `--bin
<bin-name>`. O comando [`cargo install`] pode ser usado para copiar o executável para um
local comum.

```toml
# Exemplo de personalização de binários no Cargo.toml.
[[bin]]
name = "cool-tool"
test = false
bench = false

[[bin]]
name = "frobnicator"
required-features = ["frobnicate"]
```

<a id="examples"></a>
## Exemplos

Arquivos localizados no [diretório `examples`][package layout] são usos de exemplo
da funcionalidade fornecida pela biblioteca. Quando compilados, eles são
colocados no [diretório `target/debug/examples`][build cache].

Os exemplos podem usar a API pública da biblioteca do *package*. Eles também são vinculados
com as [`[dependencies]`][dependencies] e
[`[dev-dependencies]`][dev-dependencies] definidas no `Cargo.toml`.

Por padrão, exemplos são binários executáveis (com uma função `main()`). Você
pode especificar o [campo `crate-type`](#the-crate-type-field) para fazer com que um exemplo
seja compilado como uma biblioteca:

```toml
[[example]]
name = "foo"
crate-type = ["staticlib"]
```

Você pode rodar exemplos executáveis individuais com o comando [`cargo run`] usando
a opção `--example <example-name>`. Exemplos de biblioteca podem ser compilados com
[`cargo build`] usando a opção `--example <example-name>`. O comando [`cargo install`]
com a opção `--example <example-name>` pode ser usado para copiar binários
executáveis para um local comum. Exemplos são compilados pelo [`cargo test`] por
padrão para protegê-los contra obsolescência (evitando que deixem de compilar com o tempo). Defina [o campo
`test`](#the-test-field) como `true` se você tiver funções `#[test]` no
exemplo e quiser executá-las com [`cargo test`].

<a id="tests"></a>
## Testes

Existem dois estilos de testes dentro de um projeto Cargo:

* *Testes unitários*, que são funções marcadas com o [atributo
  `#[test]`][test-attribute] localizadas dentro da sua biblioteca ou binários (ou de qualquer
  alvo habilitado com [o campo `test`](#the-test-field)). Esses testes têm
  acesso às APIs privadas localizadas dentro do alvo em que são definidos.
* *Testes de integração*, que são um binário executável separado, também contendo
  funções `#[test]`, que é vinculado à biblioteca do projeto e tem
  acesso à sua API *pública*.

Os testes são executados com o comando [`cargo test`]. Por padrão, o Cargo e o `rustc`
usam o [executor (*harness*) do libtest][libtest harness], que é responsável por coletar funções
anotadas com o [atributo `#[test]`][test-attribute] e executá-las em
paralelo, relatando o sucesso e a falha de cada teste. Veja [o campo
`harness`](#the-harness-field) se você quiser usar um *harness* ou estratégia de teste
diferente.

> **Nota:** Existe outro estilo especial de teste no Cargo:
> [testes de documentação][documentation examples].
> Eles são tratados pelo `rustdoc` e possuem um modelo de execução ligeiramente diferente.
> Para mais informações, consulte [`cargo test`][cargo-test-documentation-tests].

[libtest harness]: https://doc.rust-lang.org/rustc/tests/index.html
[cargo-test-documentation-tests]: ../commands/cargo-test.md#documentation-tests

<a id="integration-tests"></a>
### Testes de integração

Arquivos localizados no [diretório `tests`][package layout] são testes de
integração. Quando você executa [`cargo test`], o Cargo compilará cada um desses arquivos como
um *crate* separado e os executará.

Os testes de integração podem usar a API pública da biblioteca do *package*. Eles
também são vinculados com as [`[dependencies]`][dependencies] e
[`[dev-dependencies]`][dev-dependencies] definidas no `Cargo.toml`.

Se você quiser compartilhar código entre vários testes de integração, poderá colocá-lo
em um módulo separado, como `tests/common/mod.rs`, e então adicionar `mod common;`
em cada teste para importá-lo.

Cada teste de integração resulta em um binário executável separado, e o [`cargo
test`] os executará em série. Em alguns casos isso pode ser ineficiente, pois
pode levar mais tempo para compilar e não aproveitar totalmente múltiplas CPUs ao
executar os testes. Se você tiver muitos testes de integração, talvez queira
considerar criar um único teste de integração e dividir os testes em múltiplos
módulos. O *harness* do libtest encontrará automaticamente todas as funções anotadas com
`#[test]` e as executará em paralelo. Você pode passar nomes de módulos para
[`cargo test`] para executar apenas os testes dentro daquele módulo.

Alvos binários são compilados automaticamente se houver um teste de integração. Isso
permite que um teste de integração execute o binário para exercitar e testar o seu
comportamento. A [variável de ambiente][environment variable] `CARGO_BIN_EXE_<name>` é definida quando o
teste de integração é compilado e executado, para que ele possa usar a [macro `env`][`env` macro] ou a [função `var`][`var` function]
para localizar o executável.

[environment variable]: environment-variables.md#environment-variables-cargo-sets-for-crates
[`env` macro]: https://doc.rust-lang.org/std/macro.env.html
[`var` function]: https://doc.rust-lang.org/std/env/fn.var.html

## Benchmarks

Benchmarks oferecem uma maneira de testar o desempenho do seu código usando o comando
[`cargo bench`]. Eles seguem a mesma estrutura dos [testes](#tests),
com cada função de benchmark anotada com o atributo `#[bench]`.
De forma semelhante aos testes:

* Os benchmarks são colocados no [diretório `benches`][package layout].
* Funções de benchmark definidas em bibliotecas e binários têm acesso à API
  *privada* dentro do alvo em que são definidas. Benchmarks no
  diretório `benches` podem usar a API *pública*.
* [O campo `bench`](#the-bench-field) pode ser usado para definir quais alvos
  passam por benchmark por padrão.
* [O campo `harness`](#the-harness-field) pode ser usado para desabilitar o
  *harness* embutido.

> **Nota:** O [atributo
> `#[bench]`](https://doc.rust-lang.org/unstable-book/library-features/test.html) é atualmente
> instável e está disponível apenas no [canal nightly][nightly channel]. Existem alguns
> *packages* disponíveis no [crates.io](https://crates.io/keywords/benchmark) que
> podem ajudar a executar benchmarks no canal estável, como o
> [Criterion](https://crates.io/crates/criterion).

<a id="configuring-a-target"></a>
## Configurando um alvo

Todas as seções `[lib]`, `[[bin]]`, `[[example]]`, `[[test]]` e `[[bench]]`
no `Cargo.toml` suportam configurações semelhantes para especificar como um
alvo deve ser compilado. As seções com colchetes duplos como `[[bin]]` são
[arrays de tabelas do TOML](https://toml.io/en/v1.0.0-rc.3#array-of-tables),
o que significa que você pode escrever mais de uma seção `[[bin]]` para criar vários
executáveis no seu *crate*. Você só pode especificar uma biblioteca, portanto `[lib]` é uma
tabela TOML normal.

A seguir está uma visão geral das configurações TOML para cada alvo, com cada
campo descrito em detalhes abaixo.

```toml
[lib]
name = "foo"           # O nome do alvo.
path = "src/lib.rs"    # O arquivo-fonte do alvo.
test = true            # É testado por padrão.
doctest = true         # Exemplos de documentação são testados por padrão.
bench = true           # Passa por benchmark por padrão.
doc = true             # É documentado por padrão.
proc-macro = false     # Defina como `true` para uma biblioteca proc-macro.
harness = true         # Usa o harness do libtest.
crate-type = ["lib"]   # Os tipos de crate a serem gerados.
required-features = [] # Features necessárias para compilar este alvo (N/A para lib).
```

<a id="the-name-field"></a>
### O campo `name`

O campo `name` especifica o nome do alvo, que corresponde ao
nome de arquivo do artefato que será gerado. Para uma biblioteca, este é o
nome do *crate* que os dependentes usarão para referenciá-la.

Para o alvo de biblioteca, ele assume por padrão o nome do *package*, com quaisquer
hífens substituídos por sublinhados (`_`). Para o binário padrão (`src/main.rs`),
ele também assume por padrão o nome do *package*, sem substituição de hífens.
Para alvos [descobertos automaticamente](#target-auto-discovery), ele assume por padrão o
nome do diretório ou do arquivo.

Este campo é obrigatório para todos os alvos, exceto `[lib]`.

<a id="the-path-field"></a>
### O campo `path`

O campo `path` especifica onde o código-fonte do *crate* está localizado, relativo
ao arquivo `Cargo.toml`.

Se não for especificado, o [caminho inferido](#target-auto-discovery) é usado com base no
nome do alvo.

<a id="the-test-field"></a>
### O campo `test`

O campo `test` indica se o alvo é ou não testado por padrão pelo
[`cargo test`]. O padrão é `true` para `lib`, `bins` e `tests`.

> **Nota:** Exemplos são compilados pelo [`cargo test`] por padrão para garantir que
> continuem compilando, mas não são *testados* por padrão. Definir `test =
> true` para um exemplo também o compilará como um teste e executará quaisquer
> funções [`#[test]`][test-attribute] definidas no exemplo.

<a id="the-doctest-field"></a>
### O campo `doctest`

O campo `doctest` indica se [exemplos de documentação][documentation examples] são ou não
testados por padrão pelo [`cargo test`]. Isso é relevante apenas para bibliotecas; não
tem efeito em outras seções. O padrão é `true` para a biblioteca.

<a id="the-bench-field"></a>
### O campo `bench`

O campo `bench` indica se o alvo passa ou não por benchmark por
padrão pelo [`cargo bench`]. O padrão é `true` para `lib`, `bins` e
`benchmarks`.

<a id="the-doc-field"></a>
### O campo `doc`

O campo `doc` indica se o alvo é ou não incluído na
documentação gerada pelo [`cargo doc`] por padrão. O padrão é `true` para
bibliotecas e binários.

> **Nota:** O binário será ignorado se o seu nome for o mesmo do alvo `lib`.

<a id="the-plugin-field"></a>
### O campo `plugin`

Esta opção está obsoleta e não é utilizada.

<a id="the-proc-macro-field"></a>
### O campo `proc-macro`

O campo `proc-macro` indica que a biblioteca é uma [macro procedural][procedural macro]
([referência][proc-macro-reference]). Isso é válido apenas para o alvo `[lib]`.

<a id="the-harness-field"></a>
### O campo `harness`

O campo `harness` indica que a [flag `--test`][`--test` flag] será passada ao
`rustc`, o que incluirá automaticamente a biblioteca `libtest`, que é o
condutor responsável por coletar e executar testes marcados com o [atributo `#[test]`][test-attribute]
ou benchmarks com o atributo `#[bench]`. O
padrão é `true` para todos os alvos.

Se definido como `false`, então você será responsável por definir uma função `main()`
para executar os testes e benchmarks.

Os testes têm a [expressão condicional `cfg(test)`][cfg-test] habilitada quer
o *harness* esteja habilitado ou não.

<a id="the-crate-type-field"></a>
### O campo `crate-type`

O campo `crate-type` define os [tipos de crate][crate types] que serão gerados pelo
alvo. Ele é um array de strings, permitindo especificar múltiplos tipos de *crate*
para um único alvo. Isso só pode ser especificado para bibliotecas e
exemplos. Binários, testes e benchmarks são sempre do tipo de *crate* `"bin"`. Os
padrões são:

Alvo | Tipo de Crate
-----|--------------
Biblioteca normal | `"lib"`
Biblioteca proc-macro | `"proc-macro"`
Exemplo | `"bin"`

As opções disponíveis são `bin`, `lib`, `rlib`, `dylib`, `cdylib`,
`staticlib` e `proc-macro`. Você pode ler mais sobre os diferentes tipos de
*crate* no [Manual de Referência do Rust][crate types].

<a id="the-required-features-field"></a>
### O campo `required-features`

O campo `required-features` especifica de quais [*features*][features] o alvo precisa para
ser compilado. Se alguma das *features* necessárias não estiver habilitada, o
alvo será ignorado. Isso é relevante apenas para as seções `[[bin]]`, `[[bench]]`,
`[[test]]` e `[[example]]`; não tem efeito em `[lib]`.

```toml
[features]
# ...
postgres = []
sqlite = []
tools = []

[[bin]]
name = "my-pg-tool"
required-features = ["postgres", "tools"]
```

<a id="the-edition-field"></a>
### O campo `edition`

O campo `edition` define a [edição do Rust][Rust edition] que o alvo usará. Se não for
especificado, ele assume por padrão o [campo `edition`][package-edition] do
`[package]`.

> **Importante:** Este campo está obsoleto e será removido em uma Edição futura.

<a id="target-auto-discovery"></a>
## Descoberta automática de alvos

Por padrão, o Cargo determina automaticamente os alvos a compilar com base no
[layout dos arquivos][package layout] no sistema de arquivos. As tabelas de configuração de
alvos, como `[lib]`, `[[bin]]`, `[[test]]`, `[[bench]]` ou
`[[example]]`, podem ser usadas para adicionar alvos adicionais que não seguem o
layout de diretórios padrão.

A descoberta automática de alvos pode ser desabilitada para que apenas os alvos configurados
manualmente sejam compilados. Definir as chaves `autolib`, `autobins`, `autoexamples`,
`autotests` ou `autobenches` como `false` na seção `[package]`
desabilitará a descoberta automática do tipo de alvo correspondente.

```toml
[package]
# ...
autolib = false
autobins = false
autoexamples = false
autotests = false
autobenches = false
```

Desabilitar a descoberta automática só deve ser necessário em situações
especializadas. Por exemplo, se você tiver uma biblioteca na qual deseja um *módulo* chamado
`bin`, isso apresentaria um problema porque o Cargo normalmente tentaria
compilar qualquer coisa no diretório `bin` como um executável. Aqui está um exemplo de
layout desse cenário:

```text
├── Cargo.toml
└── src
    ├── lib.rs
    └── bin
        └── mod.rs
```

Para impedir que o Cargo infira `src/bin/mod.rs` como um executável, defina
`autobins = false` no `Cargo.toml` para desabilitar a descoberta automática:

```toml
[package]
# …
autobins = false
```

> **Nota:** Para *packages* com a edição 2015, o padrão para descoberta automática
> é `false` se pelo menos um alvo estiver definido manualmente no `Cargo.toml`.
> A partir da edição 2018, o padrão é sempre `true`.

> **MSRV:** Respeitado a partir da versão 1.27 para `autobins`, `autoexamples`, `autotests` e `autobenches`

> **MSRV:** Respeitado a partir da versão 1.83 para `autolib`

[Build cache]: build-cache.md
[Rust Edition]: https://doc.rust-lang.org/edition-guide/index.html
[`--test` flag]: https://doc.rust-lang.org/rustc/command-line-arguments.html#option-test
[`cargo bench`]: ../commands/cargo-bench.md
[`cargo build`]: ../commands/cargo-build.md
[`cargo doc`]: ../commands/cargo-doc.md
[`cargo install`]: ../commands/cargo-install.md
[`cargo run`]: ../commands/cargo-run.md
[`cargo test`]: ../commands/cargo-test.md
[cfg-test]: https://doc.rust-lang.org/reference/conditional-compilation.html#test
[crate types]: https://doc.rust-lang.org/reference/linkage.html
[crates.io]: https://crates.io/
[customized]: #configuring-a-target
[dependencies]: specifying-dependencies.md
[dev-dependencies]: specifying-dependencies.md#development-dependencies
[documentation examples]: https://doc.rust-lang.org/rustdoc/documentation-tests.html
[features]: features.md
[nightly channel]: ../../appendix-07-nightly-rust.html
[package layout]: ../guide/project-layout.md
[package-edition]: manifest.md#the-edition-field
[proc-macro-reference]: https://doc.rust-lang.org/reference/procedural-macros.html
[procedural macro]: ../../ch20-05-macros.html
[test-attribute]: https://doc.rust-lang.org/reference/attributes/testing.html#the-test-attribute
