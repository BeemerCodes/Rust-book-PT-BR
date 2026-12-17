<a id="dependency-resolution"></a>
# Resolução de Dependências

Uma das principais tarefas do Cargo é determinar as versões das dependências a serem
usadas com base nos requisitos de versão especificados em cada *package*. Esse processo
é chamado de "resolução de dependências" e é executado pelo "resolvedor" (*resolver*). O
resultado da resolução é armazenado no [arquivo `Cargo.lock`][`Cargo.lock` file], que "trava" as
dependências em versões específicas e as mantém fixas ao longo do tempo.
O comando [`cargo tree`] pode ser usado para visualizar o resultado do
resolvedor.

[`Cargo.lock` file]: ../guide/cargo-toml-vs-cargo-lock.md
[dependency specifications]: specifying-dependencies.md
[dependency specification]: specifying-dependencies.md
[`cargo tree`]: ../commands/cargo-tree.md

<a id="constraints-and-heuristics"></a>
## Restrições e Heurísticas

Em muitos casos, não há uma única "melhor" resolução de dependências.
O resolvedor opera sob várias restrições e heurísticas para encontrar uma resolução geralmente aplicável.
Para entender como elas interagem, é útil ter uma compreensão geral de como a resolução de dependências funciona.

Este pseudocódigo aproxima o que o resolvedor do Cargo faz:
```rust,ignore
pub fn resolve(workspace: &[Package], policy: Policy) -> Option<ResolveGraph> {
    let dep_queue = Queue::new(workspace);
    let resolved = ResolveGraph::new();
    resolve_next(dep_queue, resolved, policy)
}

fn resolve_next(dep_queue: Queue, resolved: ResolveGraph, policy: Policy) -> Option<ResolveGraph> {
    let Some(dep_spec) = policy.pick_next_dep(&mut dep_queue) else {
        // Concluído
        return Some(resolved);
    };

    if let Some(resolved) = policy.try_unify_version(dep_spec, resolved.clone()) {
        return Some(resolved);
    }

    let dep_versions = dep_spec.lookup_versions()?;
    let mut dep_versions = policy.filter_versions(dep_spec, dep_versions);
    while let Some(dep_version) = policy.pick_next_version(&mut dep_versions) {
        if policy.needs_version_unification(&dep_version, &resolved) {
            continue;
        }

        let mut dep_queue = dep_queue.clone();
        dep_queue.enqueue(&dep_version.dependencies);
        let mut resolved = resolved.clone();
        resolved.register(dep_version);
        if let Some(resolved) = resolve_next(dep_queue, resolved, policy) {
            return Some(resolved);
        }
    }

    // Nenhuma solução válida encontrada, faz backtrack e chama `pick_next_version`
    None
}
```

Etapas principais:
- Percorrendo dependências (`pick_next_dep`):
  A ordem em que as dependências são percorridas pode afetar
  como requisitos de versão relacionados para a mesma dependência são resolvidos (veja unificação de versões)
  e quanto o resolvedor faz *backtrack*, afetando o desempenho do resolvedor.
- Unificando versões (`try_unify_version`, `needs_version_unification`):
  O Cargo reutiliza versões sempre que possível para reduzir o tempo de compilação e permitir que tipos de dependências comuns sejam passados entre APIs.
  Se múltiplas versões tivessem sido unificadas caso não houvesse conflitos em suas [especificações de dependência][dependency specifications], o Cargo fará *backtrack*, gerando erro se nenhuma solução for encontrada, em vez de selecionar múltiplas versões.
  Uma [especificação de dependência][dependency specification] ou o Cargo pode decidir que uma versão é indesejável,
  preferindo fazer *backtrack* ou gerar erro em vez de usá-la.
- Preferindo versões (`pick_next_version`):
  O Cargo pode decidir que deve preferir uma versão específica,
  recuando para a próxima versão ao fazer *backtrack*.

<a id="version-numbers"></a>
### Números de versão

Geralmente, o Cargo prefere a versão mais alta disponível no momento.

Por exemplo, se você tivesse um *package* no grafo de resolução com:
```toml
[dependencies]
bitflags = "*"
```
Se, no momento em que o arquivo `Cargo.lock` for gerado, a maior versão de
`bitflags` for `1.2.1`, então o *package* usará `1.2.1`.

Para um exemplo de uma possível exceção, consulte [Versão do Rust](#rust-version).

<a id="version-requirements"></a>
### Requisitos de versão

*Packages* especificam quais versões suportam, rejeitando todas as outras, por meio de
[requisitos de versão][version requirements].

Por exemplo, se você tivesse um *package* no grafo de resolução com:
```toml
[dependencies]
bitflags = "1.0"  # significando `>=1.0.0,<2.0.0`
```
Se, no momento em que o arquivo `Cargo.lock` for gerado, a maior versão de
`bitflags` for `1.2.1`, então o *package* usará `1.2.1` porque é a
maior dentro do intervalo de compatibilidade. Se `2.0.0` for publicada, ele
ainda usará `1.2.1` porque `2.0.0` é considerada incompatível.

[version requirements]: specifying-dependencies.md#version-requirement-syntax

<a id="semver-compatibility"></a>
### Compatibilidade SemVer

O Cargo assume que os *packages* seguem o [SemVer] e unificará versões de dependências se elas forem
compatíveis com [SemVer] de acordo com os [requisitos de versão com circunflexo][Caret version requirements].
Se duas versões compatíveis não puderem ser unificadas devido a requisitos de versão conflitantes,
o Cargo gerará um erro.

Consulte o capítulo [Compatibilidade SemVer][SemVer Compatibility] para orientação sobre o que é considerado uma
mudança "compatível".

Exemplos:

Os dois *packages* a seguir terão suas dependências em `bitflags` unificadas porque qualquer versão escolhida será compatível entre ambos.
```toml
# Package A
[dependencies]
bitflags = "1.0"  # significando `>=1.0.0,<2.0.0`

# Package B
[dependencies]
bitflags = "1.1"  # significando `>=1.1.0,<2.0.0`
```

Os *packages* a seguir gerarão erro porque os requisitos de versão entram em conflito, selecionando duas versões compatíveis distintas.
```toml
# Package A
[dependencies]
log = "=0.4.11"

# Package B
[dependencies]
log = "=0.4.8"
```

Os dois *packages* a seguir não terão suas dependências em `rand` unificadas porque apenas versões incompatíveis estão disponíveis para cada um.
Em vez disso, duas versões diferentes (por exemplo, 0.6.5 e 0.7.3) serão resolvidas e compiladas.
Isso pode levar a problemas potenciais; consulte a seção [Riscos de incompatibilidade de versão][Version-incompatibility hazards] para mais detalhes.
```toml
# Package A
[dependencies]
rand = "0.7"  # significando `>=0.7.0,<0.8.0`

# Package B
[dependencies]
rand = "0.6"  # significando `>=0.6.0,<0.7.0`
```

Geralmente, os dois *packages* a seguir não terão suas dependências unificadas porque versões incompatíveis que satisfazem os requisitos de versão estão disponíveis.
Em vez disso, duas versões diferentes (por exemplo, 0.6.5 e 0.7.3) serão resolvidas e compiladas.
A aplicação de outras restrições ou heurísticas pode fazer com que elas sejam unificadas,
escolhendo uma única versão (por exemplo, 0.6.5).
```toml
# Package A
[dependencies]
rand = ">=0.6,<0.8.0"

# Package B
[dependencies]
rand = "0.6"  # significando `>=0.6.0,<0.7.0`
```

[SemVer]: https://semver.org/
[SemVer Compatibility]: semver.md
[Caret version requirements]: specifying-dependencies.md#default-requirements
[Version-incompatibility hazards]: #version-incompatibility-hazards

<a id="version-incompatibility-hazards"></a>
#### Riscos de incompatibilidade de versão

Quando múltiplas versões de um *crate* aparecem no grafo de resolução, isso pode causar
problemas quando tipos desses *crates* são expostos pelos *crates* que os utilizam.
Isso ocorre porque os tipos e itens são considerados diferentes pelo compilador
Rust, mesmo que tenham o mesmo nome. Bibliotecas devem tomar cuidado ao
publicar uma versão incompatível com SemVer (por exemplo, publicar `2.0.0`
após `1.0.0` já estar em uso), particularmente para bibliotecas que são amplamente
utilizadas.

O "[*semver trick*][semver trick]" é uma solução alternativa para esse problema de publicar uma mudança
incompatível mantendo a compatibilidade com versões mais antigas. A página vinculada entra
em detalhes sobre qual é o problema e como abordá-lo. Em resumo, quando uma
biblioteca quer publicar um lançamento que quebra SemVer, publica o novo lançamento
e também publica uma versão *point release* da versão anterior que reexporta os
tipos da versão mais nova.

Essas incompatibilidades geralmente se manifestam como um erro em tempo de compilação, mas
às vezes aparecem apenas como um comportamento incorreto em tempo de execução. Por exemplo, digamos
que exista uma biblioteca comum chamada `foo` que acaba aparecendo com ambas as
versões `1.0.0` e `2.0.0` no grafo de resolução. Se [`downcast_ref`] for usado
em um objeto criado por uma biblioteca que usa a versão `1.0.0`, e o código que chama
`downcast_ref` estiver fazendo downcast para um tipo da versão `2.0.0`, o downcast
falhará em tempo de execução.

É importante certificar-se de que, se você tiver múltiplas versões de uma biblioteca,
esteja usando-as corretamente, especialmente se houver possibilidade de que os
tipos de versões diferentes sejam usados juntos. O comando [`cargo tree
-d`][`cargo tree`] pode ser usado para identificar versões duplicadas e
de onde elas vêm. Da mesma forma, é importante considerar o impacto no
ecossistema se você publicar uma versão incompatível com SemVer de uma biblioteca popular.

[semver trick]: https://github.com/dtolnay/semver-trick
[`downcast_ref`]: https://doc.rust-lang.org/std/any/trait.Any.html#method.downcast_ref

<a id="lock-file"></a>
### Arquivo de trava (*lockfile*)

O Cargo dá a maior prioridade às versões contidas no [arquivo `Cargo.lock`][`Cargo.lock` file], quando usado.
Isso visa equilibrar compilações reproduzíveis com a adaptação a alterações no manifesto (`Cargo.toml`).

Por exemplo, se você tivesse um *package* no grafo de resolução com:
```toml
[dependencies]
bitflags = "*"
```
Se, no momento em que o seu arquivo `Cargo.lock` for gerado, a maior versão de
`bitflags` for `1.2.1`, então o *package* usará `1.2.1`, que será gravada no arquivo `Cargo.lock`.

Na próxima vez em que o Cargo for executado, `bitflags` `1.3.5` foi lançada.
Ao resolver dependências,
`1.2.1` ainda será usada porque está presente no seu arquivo `Cargo.lock`.

O *package* é então editado para:
```toml
[dependencies]
bitflags = "1.3.0"
```
`bitflags` `1.2.1` não corresponde a esse requisito de versão e, portanto, essa entrada no seu arquivo `Cargo.lock` é ignorada, passando a ser usada e gravada no seu arquivo `Cargo.lock` a versão `1.3.5`.

<a id="rust-version"></a>
### Versão do Rust

Para dar suporte ao desenvolvimento de software com uma [versão do Rust][Rust version] mínima suportada,
o resolvedor pode levar em conta a compatibilidade da versão de uma dependência com a sua versão do Rust.
Isso é controlado pelo campo de configuração [`resolver.incompatible-rust-versions`].

Com a configuração `fallback`, o resolvedor preferirá *packages* com uma versão do Rust que seja
menor ou igual à sua própria versão do Rust.
Por exemplo, você está usando o Rust 1.85 para desenvolver o seguinte *package*:
```toml
[package]
name = "my-cli"
rust-version = "1.62"

[dependencies]
clap = "4.0"  # resolve para 4.0.32
```
O resolvedor escolheria a versão 4.0.32 porque ela tem uma versão do Rust de 1.60.0.
- A 4.0.0 não é escolhida porque é um [número de versão menor](#version-numbers), apesar de também ter uma versão do Rust de 1.60.0.
- A 4.5.20 não é escolhida porque é incompatível com a versão do Rust 1.62 de `my-cli`, apesar de ter uma [versão muito maior](#version-numbers) e de ter uma versão do Rust de 1.74.0, que é compatível com o seu toolchain 1.85.

Se um requisito de versão não incluir uma versão de dependência compatível com a versão do Rust,
o resolvedor não gerará erro, mas escolherá uma versão mesmo que seja potencialmente subótima.
Por exemplo, você altera a dependência em `clap`:
```toml
[package]
name = "my-cli"
rust-version = "1.62"

[dependencies]
clap = "4.2"  # resolve para 4.5.20
```
Nenhuma versão de `clap` corresponde a esse [requisito de versão](#version-requirements)
que seja compatível com a versão do Rust 1.62.
O resolvedor escolherá então uma versão incompatível, como 4.5.20, apesar de ela ter uma versão do Rust de 1.74.

Quando o resolvedor seleciona uma versão de dependência de um *package*,
ele não sabe todos os membros do *workspace* que eventualmente terão uma dependência transitiva nessa versão
e, portanto, não pode levar em conta apenas as versões do Rust relevantes para aquela dependência.
O resolvedor possui heurísticas para encontrar uma solução "boa o suficiente" quando membros do *workspace* têm versões do Rust diferentes.
Isso se aplica mesmo a *packages* em um *workspace* sem uma versão do Rust definida.

Quando um *workspace* tem membros com versões do Rust diferentes,
o resolvedor pode escolher uma versão de dependência menor que o necessário.
Por exemplo, você tem os seguintes membros no *workspace*:
```toml
[package]
name = "a"
rust-version = "1.62"

[package]
name = "b"

[dependencies]
clap = "4.2"  # resolve para 4.5.20
```
Embora o *package* `b` não tenha uma versão do Rust e pudesse usar uma versão mais alta como 4.5.20,
a 4.0.32 será selecionada por causa da versão do Rust 1.62 do *package* `a`.

Ou o resolvedor pode escolher uma versão alta demais.
Por exemplo, você tem os seguintes membros no *workspace*:
```toml
[package]
name = "a"
rust-version = "1.62"

[dependencies]
clap = "4.2"  # resolve para 4.5.20

[package]
name = "b"

[dependencies]
clap = "4.5"  # resolve para 4.5.20
```
Embora cada *package* tenha um requisito de versão para `clap` que atenderia à sua própria versão do Rust,
por causa da [unificação de versões](#version-numbers),
o resolvedor precisará escolher uma única versão que funcione em ambos os casos e essa seria uma versão como 4.5.20.

[Rust version]: rust-version.md
[`resolver.incompatible-rust-versions`]: config.md#resolverincompatible-rust-versions

<a id="publish-age"></a>
### Idade de publicação

Versões com um horário de publicação mais recente que o configurado em [`min-publish-age`][`registry.global-min-publish-age`]
são consideradas incompatíveis com o tempo de publicação (*pubtime-incompatible*).
Quando [`resolver.incompatible-publish-age`] é definido como `deny`,
o resolvedor ignorará essas versões,
a menos que elas já existam no arquivo `Cargo.lock`.
Definir a configuração como `allow` desabilitaria a verificação,
o que, se combinado com `cargo update --precise`,
faria o Cargo puxar uma versão específica e suas dependências transitivas.

[`registry.global-min-publish-age`]: config.md#registryglobal-min-publish-age
[`resolver.incompatible-publish-age`]: config.md#resolverincompatible-publish-age

### *Features*

Para fins de gerar o `Cargo.lock`, o resolvedor constrói o grafo de
dependências como se todas as [*features*][features] de todos os membros do [*workspace*][workspace] estivessem habilitadas. Isso
garante que quaisquer dependências opcionais estejam disponíveis e devidamente resolvidas
com o restante do grafo quando *features* são adicionadas ou removidas com a
[flag de linha de comando `--features`](features.md#command-line-feature-options).
O resolvedor executa uma segunda vez para determinar as *features* reais usadas ao
*compilar* um *crate*, com base nas *features* selecionadas na linha de comando.

Dependências são resolvidas com a união de todas as *features* habilitadas nelas. Por
exemplo, se um *package* depende do *package* [`im`] com a [dependência
`serde`][`serde` dependency] habilitada e outro *package* depende dele com a [dependência
`rayon`][`rayon` dependency] habilitada, então `im` será compilado com ambas as *features* habilitadas, e
os *crates* `serde` e `rayon` serão incluídos no grafo de resolução. Se nenhum
*package* depender de `im` com essas *features*, então essas dependências opcionais
serão ignoradas e não afetarão a resolução.

Ao compilar múltiplos *packages* em um *workspace* (como com `--workspace` ou
múltiplas flags `-p`), as *features* das dependências de todos esses
*packages* são unificadas. Se você tiver uma circunstância em que deseja evitar essa
unificação para diferentes membros do *workspace*, precisará compilá-los por meio de
invocações separadas do `cargo`.

O resolvedor pulará versões de *packages* que não possuam as *features*
exigidas. Por exemplo, se um *package* depende da versão `^1` de [`regex`] com
a [*feature* `perf`][`perf` feature], então a versão mais antiga que ele pode selecionar é `1.3.0`,
porque versões anteriores a essa não continham a *feature* `perf`. Da mesma forma,
se uma *feature* for removida em um novo lançamento, então os *packages* que exigem essa
*feature* ficarão presos nos lançamentos mais antigos que contêm essa *feature*. Não é
recomendável remover *features* em um lançamento compatível com SemVer. Esteja ciente de que
dependências opcionais também definem uma *feature* implícita, portanto remover uma dependência
opcional ou torná-la não opcional pode causar problemas; consulte [removendo uma
dependência opcional][removing an optional dependency].

[`im`]: https://crates.io/crates/im
[`perf` feature]: https://github.com/rust-lang/regex/blob/1.3.0/Cargo.toml#L56
[`rayon` dependency]: https://github.com/bodil/im-rs/blob/v15.0.0/Cargo.toml#L47
[`regex`]: https://crates.io/crates/regex
[`serde` dependency]: https://github.com/bodil/im-rs/blob/v15.0.0/Cargo.toml#L46
[features]: features.md
[removing an optional dependency]: semver.md#cargo-remove-opt-dep
[workspace]: workspaces.md

<a id="feature-resolver-version-2"></a>
#### Resolvedor de *features* versão 2

Quando `resolver = "2"` é especificado no `Cargo.toml` (consulte [versões do
resolvedor](#resolver-versions) abaixo), um resolvedor de *features* diferente é usado,
o qual utiliza um algoritmo diferente para unificar *features*. O resolvedor versão
`"1"` unificará *features* para um *package* independentemente de onde ele for especificado.
O resolvedor versão `"2"` evitará unificar *features* nas seguintes
situações:

* *Features* para dependências específicas de *target* não são habilitadas se o *target* não
  estiver sendo compilado no momento. Por exemplo:

  ```toml
  [dependencies.common]
  version = "1.0"
  features = ["f1"]

  [target.'cfg(windows)'.dependencies.common]
  version = "1.0"
  features = ["f2"]
  ```

  Ao compilar esse exemplo para uma plataforma não Windows, a *feature* `f2` *não* será
  habilitada.

* *Features* habilitadas em [`build-dependencies`][build-dependencies] ou *proc-macros* não serão unificadas
  quando essas mesmas dependências forem usadas como uma dependência normal. Por exemplo:

  ```toml
  [dependencies]
  log = "0.4"

  [build-dependencies]
  log = {version = "0.4", features=['std']}
  ```

  Ao compilar o script de build (`build.rs`), o *crate* `log` será compilado com a *feature*
  `std`. Ao compilar a biblioteca do seu *package*, ela não habilitará a
  *feature*.

* *Features* habilitadas em [`dev-dependencies`][dev-dependencies] não serão unificadas quando essas mesmas
  dependências forem usadas como uma dependência normal, a menos que essas *dev-dependencies*
  estejam sendo compiladas no momento. Por exemplo:

  ```toml
  [dependencies]
  serde = {version = "1.0", default-features = false}

  [dev-dependencies]
  serde = {version = "1.0", features = ["std"]}
  ```

  Nesse exemplo, a biblioteca normalmente fará link contra `serde` sem a
  *feature* `std`. No entanto, quando compilada como um teste ou exemplo, incluirá a
  *feature* `std`. Por exemplo, `cargo test` ou `cargo build --all-targets`
  unificarão essas *features*. Observe que *dev-dependencies* em dependências são sempre
  ignoradas; isso só é relevante para o *package* de nível raiz ou membros do
  *workspace*.

[build-dependencies]: specifying-dependencies.md#build-dependencies
[dev-dependencies]: specifying-dependencies.md#development-dependencies
[resolver-field]: features.md#resolver-versions

### `links`

O [campo `links`][`links` field] é usado para garantir que apenas uma cópia de uma biblioteca nativa seja
vinculada a um binário. O resolvedor tentará encontrar um grafo em que haja
apenas uma instância de cada nome de `links`. Se não conseguir encontrar um grafo que
satisfaça essa restrição, ele retornará um erro.

Por exemplo, é um erro se um *package* depender de [`libgit2-sys`] versão
`0.11` e outro depender da `0.12`, porque o Cargo não consegue unificar essas versões,
mas ambos fazem link com a biblioteca nativa `git2`. Devido a esse requisito,
recomenda-se ter muito cuidado ao fazer lançamentos incompatíveis com SemVer com
o campo `links` se sua biblioteca for de uso comum.

[`links` field]: manifest.md#the-links-field
[`libgit2-sys`]: https://crates.io/crates/libgit2-sys

<a id="yanked-versions"></a>
### Versões retiradas (*yanked*)

[Lançamentos retirados (*yanked*)][yank] são aqueles marcados indicando que não devem ser
usados. Quando o resolvedor está construindo o grafo, ele ignorará todos os lançamentos
retirados (*yanked*), a menos que já existam no arquivo `Cargo.lock` ou sejam explicitamente
solicitados pela flag [`--precise`] do `cargo update`.

[yank]: publishing.md#cargo-yank
[`--precise`]: ../commands/cargo-update.md#option-cargo-update---precise

<a id="dependency-updates"></a>
## Atualizações de dependências

A resolução de dependências é realizada automaticamente por todos os comandos do Cargo que
precisam conhecer o grafo de dependências. Por exemplo, [`cargo build`] executará
o resolvedor para descobrir todas as dependências a compilar. Após a primeira vez que
ele é executado, o resultado é armazenado no arquivo `Cargo.lock`. Comandos subsequentes
executarão o resolvedor, mantendo as dependências travadas nas versões presentes no
`Cargo.lock` *se possível*.

Se a lista de dependências no `Cargo.toml` tiver sido modificada, por exemplo alterando
a versão de uma dependência de `1.0` para `2.0`, o resolvedor selecionará
uma nova versão para essa dependência que corresponda aos novos requisitos. Se essa
nova dependência introduzir novos requisitos, esses novos requisitos também poderão
desencadear atualizações adicionais. O arquivo `Cargo.lock` será atualizado com o novo
resultado. As flags `--locked` ou `--frozen` podem ser usadas para alterar esse comportamento
a fim de impedir atualizações automáticas quando os requisitos mudarem, retornando um erro
em vez disso.

[`cargo update`] pode ser usado para atualizar as entradas no `Cargo.lock` quando novas
versões são publicadas. Sem nenhuma opção, ele tentará atualizar todos os
*packages* no arquivo de trava (*lockfile*). A flag `-p` pode ser usada para direcionar a atualização para
um *package* específico, e outras flags como `--recursive` ou `--precise` podem
ser usadas para controlar como as versões são selecionadas.

[`cargo build`]: ../commands/cargo-build.md
[`cargo update`]: ../commands/cargo-update.md

<a id="overrides"></a>
## Sobrescritas

O Cargo possui vários mecanismos para sobrescrever dependências dentro do grafo. O
capítulo [Sobrescrevendo Dependências][Overriding Dependencies] entra em detalhes sobre como usar sobrescritas.
As sobrescritas aparecem como uma camada sobreposta a um *registry*, substituindo a versão
corrigida com *patch* pela nova entrada. Fora isso, a resolução é realizada normalmente.

[Overriding Dependencies]: overriding-dependencies.md

<a id="dependency-kinds"></a>
## Tipos de dependência

Existem três tipos de dependências em um *package*: normais, [de build][build] e
[de desenvolvimento][dev-dependencies]. Na maior parte, todas são tratadas da mesma forma da
perspectiva do resolvedor. Uma diferença é que *dev-dependencies* para
membros que não fazem parte do *workspace* são sempre ignoradas e não influenciam a resolução.

[Dependências específicas de plataforma][Platform-specific dependencies] com a tabela `[target]` são resolvidas como se
todas as plataformas estivessem habilitadas. Em outras palavras, o resolvedor ignora a plataforma
ou a expressão `cfg`.

[build]: specifying-dependencies.md#build-dependencies
[dev-dependencies]: specifying-dependencies.md#development-dependencies
[Platform-specific dependencies]: specifying-dependencies.md#platform-specific-dependencies

<a id="dev-dependency-cycles"></a>
### Ciclos de *dev-dependencies*

Normalmente o resolvedor não permite ciclos no grafo, mas ele os permite
para [*dev-dependencies*][dev-dependencies]. Por exemplo, o projeto "foo" tem uma *dev-dependency*
em "bar", que tem uma dependência normal em "foo" (geralmente como uma dependência
"path"). Isso é permitido porque na verdade não existe um ciclo da
perspectiva dos artefatos de build. Nesse exemplo, a biblioteca "foo" é
compilada (o que não precisa de "bar", pois "bar" é usada apenas para testes) e,
então, "bar" pode ser compilada dependendo de "foo", e depois os testes de "foo" podem ser compilados
fazendo link com "bar".

Esteja ciente de que isso pode levar a erros confusos. No caso de compilar testes
unitários de biblioteca, há na verdade duas cópias da biblioteca vinculadas ao binário de
teste final: a que foi vinculada a "bar" e a compilada que
contém os testes unitários. Semelhante aos problemas destacados na
seção [Riscos de incompatibilidade de versão][Version-incompatibility hazards], os tipos entre as duas não são
compatíveis. Tenha cuidado ao expor tipos de "foo" a partir de "bar" nessa
situação, pois os testes unitários de "foo" não os tratarão da mesma forma que os tipos
locais.

Se possível, tente dividir seu *package* em múltiplos *packages* e reestruturá-lo
para que permaneça estritamente acíclico.

<a id="resolver-versions"></a>
## Versões do resolvedor

Diferentes comportamentos do resolvedor podem ser especificados por meio da versão
do resolvedor no `Cargo.toml`, assim:

```toml
[package]
name = "my-package"
version = "1.0.0"
resolver = "3"
```
- `"1"` (padrão)
- `"2"` (padrão de [`edition = "2021"`](manifest.md#the-edition-field)): Introduz mudanças na [unificação de
*features*](#features). Consulte o [capítulo de *features*][features-2] para mais
detalhes.
- `"3"` (padrão de [`edition = "2024"`](manifest.md#the-edition-field), requer Rust 1.84+): Altera o padrão de [`resolver.incompatible-rust-versions`] de `allow` para `fallback`

O resolvedor é uma opção global que afeta todo o *workspace*. A
versão de `resolver` em dependências é ignorada; apenas o valor no *package* de
nível raiz será usado. Se estiver usando um [*workspace* virtual][virtual workspace], a versão deve ser
especificada na tabela `[workspace]`, por exemplo:

```toml
[workspace]
members = ["member1", "member2"]
resolver = "3"
```

> **MSRV:**
> - `"2"` requer 1.51+
> - `"3"` requer 1.84+

[virtual workspace]: workspaces.md#virtual-workspace
[features-2]: features.md#feature-resolver-version-2

<a id="recommendations"></a>
## Recomendações

A seguir estão algumas recomendações para definir a versão dentro do seu
*package* e para especificar requisitos de dependências. Estas são diretrizes
gerais que devem se aplicar a situações comuns, mas, claro, algumas
situações podem exigir a especificação de requisitos incomuns.

* Siga as [diretrizes do SemVer][SemVer guidelines] ao decidir como atualizar seu número de
  versão e se você precisará ou não fazer uma alteração de versão
  incompatível com SemVer.
* Use requisitos com circunflexo para dependências, como `"1.2.3"`, na maioria
  das situações. Isso garante que o resolvedor possa ser o mais flexível possível ao
  escolher uma versão mantendo a compatibilidade de compilação.
  * Especifique todos os três componentes com a versão que você está usando atualmente.
    Isso ajuda a definir a versão mínima que será usada e garante que
    outros usuários não acabem com uma versão mais antiga da dependência que
    possa estar sem algo que seu *package* exija.
  * Evite requisitos `*`, pois eles não são permitidos no [crates.io] e
    podem puxar mudanças incompatíveis com SemVer durante um `cargo update` normal.
  * Evite requisitos de versão excessivamente amplos. Por exemplo, `>=2.0.0` pode puxar
    qualquer versão incompatível com SemVer, como a versão `5.0.0`, o que pode resultar
    em compilações quebradas no futuro.
  * Evite requisitos de versão excessivamente restritos, se possível. Por exemplo, se você
    especificar um requisito com til como `bar="~1.3"`, e outro *package*
    especificar um requisito `bar="1.4"`, isso falhará na resolução, mesmo
    que lançamentos *minor* devam ser compatíveis.
* Tente manter as versões das dependências atualizadas com as versões mínimas
  reais que sua biblioteca exige. Por exemplo, se você tiver um requisito
  `bar="1.0.12"` e, em um lançamento futuro, começar a usar novas *features*
  adicionadas no lançamento `1.1.0` de "bar", atualize seu requisito de dependência para
  `bar="1.1.0"`.

  Se você deixar de fazer isso, pode não ser imediatamente óbvio porque o Cargo pode
  escolher oportunisticamente a versão mais nova quando você executa um `cargo
  update` geral. No entanto, se outro usuário depender da sua biblioteca e executar `cargo
  update your-library`, ele *não* atualizará "bar" automaticamente se ela estiver
  travada no `Cargo.lock` dele. Ele só atualizará "bar" nessa situação se
  a declaração da dependência também for atualizada. Deixar de fazer isso pode causar
  erros de compilação confusos para o usuário que executa `cargo update your-library`.
* Se dois *packages* forem fortemente acoplados, um requisito de dependência `=` pode
  ajudar a garantir que permaneçam sincronizados. Por exemplo, uma biblioteca com uma biblioteca
  *proc-macro* auxiliar às vezes fará suposições entre as duas bibliotecas
  que não funcionarão bem se as duas estiverem dessincronizadas (e nunca se espera
  usar as duas bibliotecas de forma independente). A biblioteca pai pode usar um requisito `=`
  na *proc-macro* e reexportar as macros para fácil acesso.
* Versões `0.0.x` podem ser usadas para *packages* que são permanentemente instáveis.

Em geral, quanto mais estritos você tornar os requisitos de dependência, mais provável
será que o resolvedor falhe. Por outro lado, se você usar requisitos
muito frouxos, poderá haver possibilidade de novas versões serem publicadas e
quebrarem a compilação.

[SemVer guidelines]: semver.md
[crates.io]: https://crates.io/

<a id="troubleshooting"></a>
## Solução de problemas

Os itens a seguir ilustram alguns problemas que você pode enfrentar e algumas possíveis
soluções.

<a id="why-was-a-dependency-included"></a>
### Por que uma dependência foi incluída?

Digamos que você veja a dependência `rand` na saída do `cargo check`, mas ache que ela não é necessária e queira entender por que está sendo puxada.

Você pode executar
```console
$ cargo tree --workspace --target all --all-features --invert rand
rand v0.8.5
└── ...

rand v0.8.5
└── ...
```

<a id="why-was-that-feature-on-this-dependency-enabled"></a>
### Por que essa *feature* nesta dependência foi habilitada?

Você pode identificar que foi uma *feature* ativada que fez com que `rand` aparecesse. **Para descobrir qual *package* ativou a *feature*, você pode adicionar `--edges features`**
```console
$ cargo tree --workspace --target all --all-features --edges features --invert rand
rand v0.8.5
└── ...

rand v0.8.5
└── ...
```

<a id="unexpected-dependency-duplication"></a>
### Duplicação inesperada de dependência

Você vê múltiplas instâncias de `rand` ao executar
```console
$ cargo tree --workspace --target all --all-features --duplicates
rand v0.7.3
└── ...

rand v0.8.5
└── ...
```

O algoritmo do resolvedor convergiu para uma solução que inclui duas cópias de uma
dependência quando uma seria suficiente. Por exemplo:

```toml
# Package A
[dependencies]
rand = "0.7"

# Package B
[dependencies]
rand = ">=0.6"  # nota: requisitos abertos como este são desencorajados
```

Nesse exemplo, o Cargo pode compilar duas cópias do *crate* `rand`, mesmo que uma
única cópia na versão `0.7.3` atendesse a todos os requisitos. Isso acontece porque o
algoritmo do resolvedor favorece compilar a versão mais recente disponível de `rand` para o
*Package* B, que é `0.8.5` no momento em que este texto foi escrito, e isso é
incompatível com a especificação do *Package* A. Atualmente, o algoritmo do resolvedor não
tenta "desduplicar" nessa situação.

O uso de requisitos de versão abertos como `>=0.6` é desencorajado no Cargo.
Porém, se você se deparar com essa situação, o comando [`cargo update`] com a
flag `--precise` pode ser usado para remover manualmente tais duplicações.

[`cargo update`]: ../commands/cargo-update.md

<a id="why-wasnt-a-newer-version-selected"></a>
### Por que uma versão mais recente não foi selecionada?

Digamos que você notou que a versão mais recente de uma dependência não foi selecionada quando você executou:
```console
$ cargo update
```
Você pode habilitar alguns logs extras para ver por que isso aconteceu:
```console
$ env CARGO_LOG=cargo::resolver=trace cargo update
```

> **Nota:** Os alvos (*targets*) e níveis de log do Cargo podem mudar ao longo do tempo.

<a id="semver-breaking-patch-release-breaks-the-build"></a>
### Lançamento de *patch* que quebra o SemVer quebra o build

Às vezes, um projeto pode inadvertidamente publicar uma *point release* com uma
mudança incompatível com SemVer. Quando os usuários atualizam com `cargo update`, eles pegam
esse novo lançamento e, então, sua compilação pode quebrar. Nessa situação,
recomenda-se que o projeto faça [*yank*][yank] do lançamento e remova a
mudança incompatível com SemVer ou o publique como um novo incremento de versão *SemVer-major*.

Se a mudança ocorreu em um projeto de terceiros, se possível tente
(educadamente!) trabalhar com o projeto para resolver o problema.

Enquanto aguarda o *yank* do lançamento, algumas soluções alternativas dependem das
circunstâncias:

* Se o seu projeto for o produto final (como um executável binário), apenas evite
  atualizar o *package* problemático no `Cargo.lock`. Isso pode ser feito com a
  flag `--precise` em [`cargo update`].
* Se você publica um binário no [crates.io], pode adicionar temporariamente um requisito
  `=` para forçar a dependência a uma versão boa específica.
  * Projetos binários podem alternativamente recomendar que os usuários usem a flag `--locked`
    com [`cargo install`] para usar o `Cargo.lock` original que contém
    a versão boa conhecida.
* Bibliotecas também podem considerar publicar um novo lançamento temporário com requisitos
  mais estritos que evitem a dependência problemática. Você pode querer considerar
  usar requisitos de intervalo (em vez de `=`) para evitar requisitos excessivamente
  estritos que possam conflitar com outros *packages* usando a mesma
  dependência. Assim que o problema tiver sido resolvido, você pode publicar outra
  *point release* que relaxe a dependência de volta para um requisito com circunflexo.
* Se parecer que o projeto de terceiros não pode ou não quer retirar (*yank*) o
  lançamento, uma opção é atualizar seu código para ficar compatível com as
  mudanças e atualizar o requisito da dependência para definir a versão mínima como o
  novo lançamento. Você também precisará considerar se isso é uma mudança incompatível com
  SemVer da sua própria biblioteca, por exemplo, se ela expõe tipos da
  dependência.

[`cargo install`]: ../commands/cargo-install.md
