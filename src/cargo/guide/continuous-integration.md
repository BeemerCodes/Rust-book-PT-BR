<a id="continuous-integration"></a>
# Integração Contínua

<a id="getting-started"></a>
## Primeiros Passos

Um CI básico compilará e testará seus projetos:

### GitHub Actions

Para testar seu *package* no GitHub Actions, aqui está um exemplo de arquivo `.github/workflows/ci.yml`:

```yaml
name: Cargo Build & Test

on:
  push:
  pull_request:

env:
  CARGO_TERM_COLOR: always

jobs:
  build_and_test:
    name: Rust project - latest
    runs-on: ubuntu-latest
    strategy:
      matrix:
        toolchain:
          - stable
          - beta
          - nightly
    steps:
      - uses: actions/checkout@v6
      - run: rustup update ${{ matrix.toolchain }} && rustup default ${{ matrix.toolchain }}
      - run: cargo build --verbose
      - run: cargo test --verbose

```

Isso testará todos os três canais de lançamento (observe que uma falha em qualquer versão da toolchain fará o trabalho inteiro falhar). Você também pode clicar em `"Actions" > "new workflow"` na interface do GitHub e selecionar Rust para adicionar a [configuração padrão](https://github.com/actions/starter-workflows/blob/main/ci/rust.yml) ao seu repositório. Consulte a [documentação do GitHub Actions](https://docs.github.com/en/actions) para mais informações.

### GitLab CI

Para testar seu *package* no GitLab CI, aqui está um exemplo de arquivo `.gitlab-ci.yml`:

```yaml
stages:
  - build

rust-latest:
  stage: build
  image: rust:latest
  script:
    - cargo build --verbose
    - cargo test --verbose

rust-nightly:
  stage: build
  image: rustlang/rust:nightly
  script:
    - cargo build --verbose
    - cargo test --verbose
  allow_failure: true
```

Isso testará no canal estável e no canal *nightly*, mas qualquer quebra no *nightly* não fará o seu build geral falhar. Consulte a [documentação do GitLab CI](https://docs.gitlab.com/ce/ci/yaml/index.html) para mais informações.

### builds.sr.ht

Para testar seu *package* no sr.ht, aqui está um exemplo de arquivo `.build.yml`.
Certifique-se de alterar `<your repo>` e `<your project>` para o repositório a ser clonado e
o diretório onde ele foi clonado.

```yaml
image: archlinux
packages:
  - rustup
sources:
  - <your repo>
tasks:
  - setup: |
      rustup toolchain install nightly stable
      cd <your project>/
      rustup run stable cargo fetch
  - stable: |
      rustup default stable
      cd <your project>/
      cargo build --verbose
      cargo test --verbose
  - nightly: |
      rustup default nightly
      cd <your project>/
      cargo build --verbose ||:
      cargo test --verbose  ||:
  - docs: |
      cd <your project>/
      rustup run stable cargo doc --no-deps
      rustup run nightly cargo doc --no-deps ||:
```

Isso testará e compilará a documentação no canal estável e no canal *nightly*, mas qualquer quebra no *nightly* não fará o seu build geral falhar. Consulte a [documentação do builds.sr.ht](https://man.sr.ht/builds.sr.ht/) para mais informações.


### CircleCI

Para testar seu *package* no CircleCI, aqui está um exemplo de arquivo `.circleci/config.yml`:

```yaml
version: 2.1
jobs:
  build:
    docker:
      # confira https://circleci.com/developer/images/image/cimg/rust#image-tags para a versão mais recente
      - image: cimg/rust:1.77.2
    steps:
      - checkout
      - run: cargo test
```

Para executar pipelines mais complexos, incluindo detecção de testes instáveis (*flaky tests*), cache e gerenciamento de artefatos, consulte a [Referência de Configuração do CircleCI](https://circleci.com/docs/configuration-reference/).

<a id="verifying-latest-dependencies"></a>
## Verificando as Dependências Mais Recentes

Ao [especificar dependências](../reference/specifying-dependencies.md) no `Cargo.toml`, elas geralmente correspondem a um intervalo de versões. Testar exaustivamente todas as combinações de versões seria inviável. Verificar as versões mais recentes pelo menos testaria o cenário para usuários que executam [`cargo add`] ou [`cargo install`].

Ao testar as versões mais recentes, algumas considerações são:
- Minimizar fatores externos que afetam o desenvolvimento local ou o CI
- Taxa de publicação de novas dependências
- Nível de risco que um projeto está disposto a aceitar
- Custos de CI, incluindo custos indiretos, como quando um serviço de CI tem um limite máximo de *runners* paralelos, fazendo com que novos *jobs* sejam serializados ao atingir o máximo.

Algumas soluções possíveis incluem:
- [Não versionar o `Cargo.lock`][why-have-cargolock-in-version-control]
  - Dependendo da velocidade dos PRs, muitas versões podem ficar sem testes
  - Isso tem como custo a perda de determinismo
- Ter um *job* de CI para verificar as dependências mais recentes, mas marcá-lo para "continuar em caso de falha"
  - Dependendo do serviço de CI, as falhas podem não ficar óbvias
  - Dependendo da velocidade dos PRs, pode usar mais recursos do que o necessário
- Ter um *job* de CI agendado para verificar as dependências mais recentes
  - Um serviço de CI hospedado pode desabilitar *jobs* agendados para repositórios que não são modificados há algum tempo, afetando *packages* mantidos de forma passiva
  - Dependendo do serviço de CI, as notificações podem não ser encaminhadas para pessoas que possam agir sobre a falha
  - Se não for equilibrado com a taxa de publicação das dependências, pode não testar versões suficientes ou fazer testes redundantes
- Atualizar dependências regularmente por meio de PRs, como com o [Dependabot] ou o [RenovateBot]
  - Pode isolar dependências em seus próprios PRs ou agrupá-las em um único PR
  - Usa apenas os recursos necessários
  - Permite configurar a frequência para equilibrar os recursos de CI e a cobertura das versões das dependências

Um exemplo de *job* de CI para verificar as dependências mais recentes, usando o GitHub Actions:
```yaml
jobs:
  latest_deps:
    name: Latest Dependencies
    runs-on: ubuntu-latest
    continue-on-error: true
    env:
      CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS: allow
    steps:
      - uses: actions/checkout@v6
      - run: rustup update stable && rustup default stable
      - run: cargo update --verbose
      - run: cargo build --verbose
      - run: cargo test --verbose
```
Notas:
- [`CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS`](../reference/config.md#resolverincompatible-rust-versions) é definida para garantir que o [resolvedor](../reference/resolver.md) não limite as dependências selecionadas por causa da [versão do Rust](../reference/rust-version.md) do seu projeto.

Para projetos com maiores riscos de falhas por plataforma ou por versão do Rust, pode ser desejável testar mais combinações.

<a id="verifying-rust-version"></a>
## Verificando `rust-version`

Ao publicar *packages* que especificam [`rust-version`](../reference/manifest.md#the-rust-version-field), é importante verificar a exatidão desse campo.

Algumas ferramentas de terceiros que podem ajudar com isso incluem:
- [`cargo-msrv`](https://crates.io/crates/cargo-msrv)
- [`cargo-hack`](https://crates.io/crates/cargo-hack)

Um exemplo de uma forma de fazer isso, usando o GitHub Actions:
```yaml
jobs:
  msrv:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v6
    - uses: taiki-e/install-action@cargo-hack
    - run: cargo hack check --rust-version --workspace --all-targets --ignore-private
```
Isso tenta equilibrar rigor com tempo de resposta:
- Uma única plataforma é usada, pois a maioria dos projetos é independente de plataforma, confiando nas dependências específicas de plataforma para verificar seu comportamento.
- `cargo check` é usado porque a maioria dos problemas que os colaboradores enfrentarão são de disponibilidade de API e não de comportamento.
- *Packages* não publicados são ignorados, pois presume-se que apenas consumidores do projeto verificado, por meio de um *registry*, se importarão com `rust-version`.

<a id="checking-for-warnings"></a>
## Verificando avisos (*warnings*)

Habitualmente, projetos querem estar livres de avisos ("warnings clean") nas branches oficiais, sendo mais flexíveis no desenvolvimento local. [`build.warnings = "deny"`] pode ser usada para fazer um *job* de CI falhar se houver avisos.

Um exemplo de *job* de CI para verificar avisos usando o GitHub Actions:
```yaml
jobs:
  warnings:
    runs-on: ubuntu-latest
    env:
      CARGO_BUILD_WARNINGS: deny
    steps:
      - uses: actions/checkout@v6
      - run: rustup update stable && rustup default stable
      - run: rustup component add clippy
      - run: cargo clippy --all-targets --all-features --keep-going
```

Considerações:
- O CI pode falhar devido a novas versões da toolchain porque há garantias limitadas de compatibilidade em relação a avisos.
  Considere fixar a versão da toolchain com um *job* automatizado que crie um PR para atualizar a toolchain em novos lançamentos.
- Equilibrar entre exaustividade e tempo de resposta ao selecionar as combinações de plataformas, *features* e combinações de *package*/alvo de build a serem verificadas
- Alguns sistemas de CI têm integração direta para relatar *lints*, por exemplo, usando [`clippy-sarif`] com o GitHub

<a id="ensuring-the-lockfile-is-updated"></a>
## Garantindo que o arquivo de trava (*lockfile*) esteja atualizado

Ter um *lockfile* desatualizado anula os [benefícios de versionar um *lockfile*][why-have-cargolock-in-version-control].

Um exemplo de *job* de CI para verificar *lockfiles* desatualizados usando o GitHub Actions:
```yaml
jobs:
  lockfile:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: rustup update stable && rustup default stable
      - run: cargo update --workspace --locked
```

[`build.warnings = "deny"`]: ../reference/config.md#buildwarnings
[`cargo add`]: ../commands/cargo-add.md
[`cargo install`]: ../commands/cargo-install.md
[`clippy-sarif`]: https://crates.io/crates/clippy-sarif
[Dependabot]: https://docs.github.com/en/code-security/dependabot/working-with-dependabot
[RenovateBot]: https://renovatebot.com/
[why-have-cargolock-in-version-control]: ../faq.md#why-have-cargolock-in-version-control
