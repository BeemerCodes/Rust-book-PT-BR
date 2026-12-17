<a id="build-scripts"></a>
# Scripts de Build

Alguns *packages* precisam compilar código de terceiros que não é Rust, por exemplo bibliotecas C.
Outros *packages* precisam se vincular a bibliotecas C que podem estar
localizadas no sistema ou que possivelmente precisem ser compiladas a partir do código-fonte. Outros ainda
precisam de recursos para funcionalidades como geração de código antes da compilação (pense em
geradores de *parsers*).

O Cargo não tem como objetivo substituir outras ferramentas que já são bem otimizadas para essas
tarefas, mas ele se integra a elas com scripts de build personalizados. Colocar um
arquivo chamado `build.rs` na raiz de um *package* fará com que o Cargo compile
esse script e o execute imediatamente antes de compilar o *package*.

```rust,ignore
// Exemplo de script de build personalizado.
fn main() {
    // Informa ao Cargo que, se o arquivo fornecido mudar, este script de build deve ser executado novamente.
    println!("cargo::rerun-if-changed=src/hello.c");
    // Usa o crate `cc` para compilar um arquivo C e vinculá-lo estaticamente.
    cc::Build::new()
        .file("src/hello.c")
        .compile("hello");
}
```

Alguns exemplos de casos de uso para scripts de build são:

* Compilar uma biblioteca C empacotada no projeto.
* Encontrar uma biblioteca C no sistema hospedeiro.
* Gerar um módulo Rust a partir de uma especificação.
* Realizar qualquer configuração específica de plataforma necessária para o *crate*.

As seções abaixo descrevem como os scripts de build funcionam, e o [capítulo de
exemplos](build-script-examples.md) mostra uma variedade de exemplos de como escrever
scripts.

> **Nota:**
> A [chave `package.build` do manifesto](manifest.md#the-build-field) pode ser
> usada para alterar o nome do script de build ou desabilitá-lo completamente.

<a id="life-cycle-of-a-build-script"></a>
## Ciclo de Vida de um Script de Build

Imediatamente antes de um *package* ser compilado, o Cargo compilará um script de build em um
executável (se ele ainda não tiver sido compilado). Em seguida, ele executará o script,
que poderá realizar qualquer número de tarefas. O script pode se comunicar com o Cargo
imprimindo comandos especialmente formatados com o prefixo `cargo::` na saída padrão (`stdout`).

O script de build será recompilado se qualquer um de seus arquivos-fonte ou dependências
mudar.

Por padrão, o Cargo executará novamente o script de build se qualquer um dos arquivos do
*package* mudar. Normalmente é melhor usar os comandos `rerun-if`,
descritos na seção [detecção de alterações](#change-detection) abaixo, para
restringir o escopo do que aciona uma nova execução do script de build.

Assim que o script de build terminar de executar com sucesso, o restante do *package*
será compilado. Os scripts devem encerrar com um código de saída diferente de zero para interromper o
build se houver um erro; nesse caso, a saída do script de build será
exibida no terminal.

<a id="inputs-to-the-build-script"></a>
## Entradas para o Script de Build

Quando o script de build é executado, há diversas entradas para o script de build,
todas passadas na forma de [variáveis de ambiente][build-env].

Além das variáveis de ambiente, o diretório atual do script de build é
o diretório raiz do *package* do script de build.

[build-env]: environment-variables.md#environment-variables-cargo-sets-for-build-scripts

> **Aviso:**
> Ao verificar [opções de configuração][configuration options] como `target_os` ou `target_arch`
> em um script de build, não use a *macro* `cfg!` nem o atributo `#[cfg]`; eles
> verificam a máquina **hospedeira** (*host*, onde o script de build é executado), e não a plataforma **alvo**
> (*target*) para a qual você está compilando. Essa distinção importa ao fazer compilação cruzada (*cross-compiling*).
>
> Em vez disso, leia as [variáveis de ambiente `CARGO_CFG_*`][build-env] correspondentes,
> que refletem corretamente a configuração do *target*. Para uma API tipada, considere
> usar o *crate* [`build-rs`]. Veja os [exemplos de script de build][build script examples] para mais detalhes.

[configuration options]: https://doc.rust-lang.org/reference/conditional-compilation.html
[`build-rs`]: https://crates.io/crates/build-rs
[build script examples]: build-script-examples.md#conditional-compilation

<a id="outputs-of-the-build-script"></a>
## Saídas do Script de Build

Os scripts de build podem salvar quaisquer arquivos de saída ou artefatos intermediários no
diretório especificado na [variável de ambiente `OUT_DIR`][build-env]. Os scripts
não devem modificar nenhum arquivo fora desse diretório.

> **Importante:**
> O Cargo não limpa nem redefine `OUT_DIR` entre builds. O conteúdo
> desse diretório pode persistir entre recompilações, mesmo se o script de build for
> executado novamente. Esse comportamento é intencional para dar suporte a builds incrementais, como
> compilação de código nativo.
>
> Scripts de build não devem depender de `OUT_DIR` estar vazio, pois seu conteúdo pode
> persistir entre recompilações. Se um script precisar de um diretório limpo, atualmente ele é
> responsável por gerenciar ou limpar quaisquer arquivos ou subdiretórios que criar.
> Melhorias futuras nessa área estão sendo discutidas (veja
> [#16427](https://github.com/rust-lang/cargo/issues/16427) e
> [#9661](https://github.com/rust-lang/cargo/issues/9661)).

Os scripts de build se comunicam com o Cargo imprimindo em stdout. O Cargo
interpretará cada linha que começa com `cargo::` como uma instrução que
influenciará a compilação do *package*. Todas as outras linhas são ignoradas.

> A ordem das instruções `cargo::` impressas pelo script de build *pode*
> afetar a ordem dos argumentos que o `cargo` passa para o `rustc`. Por sua vez, a
> ordem dos argumentos passados para o `rustc` pode afetar a ordem dos argumentos passados
> para o vinculador (*linker*). Portanto, você vai querer prestar atenção à ordem das
> instruções do script de build. Por exemplo, se o objeto `foo` precisar se vincular à
> biblioteca `bar`, talvez você queira garantir que a instrução
> [`cargo::rustc-link-lib`](#rustc-link-lib) da biblioteca `bar` apareça *depois* das
> instruções para vincular o objeto `foo`.

A saída do script fica oculta do terminal durante a compilação
normal. Se você quiser ver a saída diretamente no seu terminal,
invoque o Cargo no modo "muito verboso" ("very verbose") com a *flag* `-vv`. Isso acontece apenas quando o
script de build é executado. Se o Cargo determinar que nada mudou, ele não
executará o script novamente; veja [detecção de alterações](#change-detection) abaixo para mais detalhes.

Todas as linhas impressas em stdout por um script de build são gravadas em um arquivo como
`target/debug/build/<pkg>/output` (a localização exata pode depender da sua
configuração). A saída stderr também é salva nesse mesmo diretório.

A seguir está um resumo das instruções que o Cargo reconhece, com cada
uma detalhada abaixo.

* [`cargo::rerun-if-changed=PATH`](#rerun-if-changed) --- Informa ao Cargo quando
  executar novamente o script.
* [`cargo::rerun-if-env-changed=VAR`](#rerun-if-env-changed) --- Informa ao Cargo quando
  executar novamente o script.
* [`cargo::rustc-link-arg=FLAG`](#rustc-link-arg) --- Passa *flags* personalizadas para um
  vinculador (*linker*) em benchmarks, binários, *crates* `cdylib`, exemplos e testes.
* [`cargo::rustc-link-arg-cdylib=FLAG`](#rustc-cdylib-link-arg) --- Passa *flags*
  personalizadas para um vinculador em *crates* cdylib.
* [`cargo::rustc-link-arg-bin=BIN=FLAG`](#rustc-link-arg-bin) --- Passa *flags*
  personalizadas para um vinculador no binário `BIN`.
* [`cargo::rustc-link-arg-bins=FLAG`](#rustc-link-arg-bins) --- Passa *flags*
  personalizadas para um vinculador em binários.
* [`cargo::rustc-link-arg-tests=FLAG`](#rustc-link-arg-tests) --- Passa *flags*
  personalizadas para um vinculador em testes.
* [`cargo::rustc-link-arg-examples=FLAG`](#rustc-link-arg-examples) --- Passa *flags*
  personalizadas para um vinculador em exemplos.
* [`cargo::rustc-link-arg-benches=FLAG`](#rustc-link-arg-benches) --- Passa *flags*
  personalizadas para um vinculador em benchmarks.
* [`cargo::rustc-link-lib=LIB`](#rustc-link-lib) --- Adiciona uma biblioteca para
  vincular.
* [`cargo::rustc-link-search=[KIND=]PATH`](#rustc-link-search) --- Adiciona ao
  caminho de busca de bibliotecas.
* [`cargo::rustc-flags=FLAGS`](#rustc-flags) --- Passa certas *flags* para o
  compilador.
* [`cargo::rustc-cfg=KEY[="VALUE"]`](#rustc-cfg) --- Habilita configurações `cfg` em
  tempo de compilação.
* [`cargo::rustc-check-cfg=CHECK_CFG`](#rustc-check-cfg) -- Registra `cfg`s personalizados como
  esperados para verificação em tempo de compilação de configurações.
* [`cargo::rustc-env=VAR=VALUE`](#rustc-env) --- Define uma variável de ambiente.
- [`cargo::error=MESSAGE`](#cargo-error) --- Exibe um erro no terminal.
* [`cargo::warning=MESSAGE`](#cargo-warning) --- Exibe um aviso no
  terminal.
* [`cargo::metadata=KEY=VALUE`](#the-links-manifest-key) --- Metadados, usados por scripts
  `links`.

> **MSRV:** A versão 1.77 é necessária para a sintaxe `cargo::KEY=VALUE`.
> Para dar suporte a versões mais antigas, use a sintaxe `cargo:KEY=VALUE`.

### `cargo::rustc-link-arg=FLAG` {#rustc-link-arg}

A instrução `rustc-link-arg` informa ao Cargo para passar a [opção `-C link-arg=FLAG`][link-arg]
para o compilador, mas apenas ao compilar alvos suportados
(benchmarks, binários, *crates* `cdylib`, exemplos e testes). Seu uso é
altamente específico de plataforma. É útil para definir a versão da biblioteca compartilhada ou
um script de vinculação (*linker script*).

[link-arg]: https://doc.rust-lang.org/rustc/codegen-options/index.html#link-arg

### `cargo::rustc-link-arg-cdylib=FLAG` {#rustc-cdylib-link-arg}

A instrução `rustc-link-arg-cdylib` informa ao Cargo para passar a [opção `-C
link-arg=FLAG`][link-arg] para o compilador, mas apenas ao compilar um
alvo de biblioteca `cdylib`. Seu uso é altamente específico de plataforma. É útil
para definir a versão da biblioteca compartilhada ou o *runtime-path*.

Por razões históricas, a forma `cargo::rustc-cdylib-link-arg` é um apelido (*alias*)
para `cargo::rustc-link-arg-cdylib`, e tem o mesmo significado.

### `cargo::rustc-link-arg-bin=BIN=FLAG` {#rustc-link-arg-bin}

A instrução `rustc-link-arg-bin` informa ao Cargo para passar a [opção `-C
link-arg=FLAG`][link-arg] para o compilador, mas apenas ao compilar
o alvo binário com o nome `BIN`. Seu uso é altamente específico de plataforma. É útil
para definir um script de vinculação (*linker script*) ou outras opções do vinculador.

### `cargo::rustc-link-arg-bins=FLAG` {#rustc-link-arg-bins}

A instrução `rustc-link-arg-bins` informa ao Cargo para passar a [opção `-C
link-arg=FLAG`][link-arg] para o compilador, mas apenas ao compilar um
alvo binário. Seu uso é altamente específico de plataforma. É útil
para definir um script de vinculação ou outras opções do vinculador.

### `cargo::rustc-link-arg-tests=FLAG` {#rustc-link-arg-tests}

A instrução `rustc-link-arg-tests` informa ao Cargo para passar a [opção `-C
link-arg=FLAG`][link-arg] para o compilador, mas apenas ao compilar um
alvo de testes.

### `cargo::rustc-link-arg-examples=FLAG` {#rustc-link-arg-examples}

A instrução `rustc-link-arg-examples` informa ao Cargo para passar a [opção `-C
link-arg=FLAG`][link-arg] para o compilador, mas apenas ao compilar um alvo de
exemplos.

### `cargo::rustc-link-arg-benches=FLAG` {#rustc-link-arg-benches}

A instrução `rustc-link-arg-benches` informa ao Cargo para passar a [opção `-C
link-arg=FLAG`][link-arg] para o compilador, mas apenas ao compilar um alvo de
benchmark.

### `cargo::rustc-link-lib=LIB` {#rustc-link-lib}

A instrução `rustc-link-lib` informa ao Cargo para vincular a biblioteca fornecida usando
a [*flag* `-l`][option-link] do compilador. Isso é normalmente usado para vincular uma
biblioteca nativa usando [FFI].

A string `LIB` é passada diretamente para o `rustc`, portanto dá suporte a qualquer sintaxe que
`-l` aceita. \
Atualmente, a sintaxe totalmente suportada para `LIB` é `[KIND[:MODIFIERS]=]NAME[:RENAME]`.

A *flag* `-l` só é passada para o alvo de biblioteca do *package*, a menos que
não haja alvo de biblioteca, caso em que é passada para todos os alvos. Isso é
feito porque todos os outros alvos têm uma dependência implícita do alvo de
biblioteca, e a biblioteca fornecida para vinculação deve ser incluída apenas uma vez. Isso significa
que, se um *package* tiver tanto um alvo de biblioteca quanto um alvo binário, a *biblioteca* tem
acesso aos símbolos da biblioteca fornecida, e o binário deve acessá-los
por meio da API pública do alvo de biblioteca.

O `KIND` opcional pode ser `dylib`, `static` ou `framework`. Consulte o
[livro do rustc][option-link] para mais detalhes.

[option-link]: https://doc.rust-lang.org/rustc/command-line-arguments.html#option-l-link-lib
[FFI]: https://doc.rust-lang.org/nomicon/ffi.html

### `cargo::rustc-link-search=[KIND=]PATH` {#rustc-link-search}

A instrução `rustc-link-search` informa ao Cargo para passar a [*flag* `-L`][option-search]
ao compilador para adicionar um diretório ao caminho de busca de
bibliotecas.

O `KIND` opcional pode ser `dependency`, `crate`, `native`,
`framework` ou `all`. Consulte o [livro do rustc][option-search] para mais detalhes.

Esses caminhos também são adicionados à [variável de ambiente do caminho de busca de
bibliotecas dinâmicas](environment-variables.md#dynamic-library-paths) se estiverem dentro
de `OUT_DIR`. Depender desse comportamento é desencorajado, pois torna
difícil usar o binário resultante. Em geral, é melhor evitar
criar bibliotecas dinâmicas em um script de build (usar bibliotecas já existentes no sistema
não tem problema).

[option-search]: https://doc.rust-lang.org/rustc/command-line-arguments.html#option-l-search-path

### `cargo::rustc-flags=FLAGS` {#rustc-flags}

A instrução `rustc-flags` informa ao Cargo para passar as *flags* fornecidas separadas por espaço
para o compilador. Isso só permite as *flags* `-l` e `-L`, e é
equivalente a usar [`rustc-link-lib`](#rustc-link-lib) e
[`rustc-link-search`](#rustc-link-search).

### `cargo::rustc-cfg=KEY[="VALUE"]` {#rustc-cfg}

A instrução `rustc-cfg` informa ao Cargo para passar o valor fornecido para a
[*flag* `--cfg`][option-cfg] do compilador. Isso pode ser usado para detecção em tempo de
compilação de recursos para habilitar [compilação condicional][conditional compilation]. `cfg`s personalizados
devem ser declarados como esperados usando a instrução [`cargo::rustc-check-cfg`](#rustc-check-cfg)
ou o código precisará permitir o *lint* [`unexpected_cfgs`][unexpected-cfgs]
para evitar avisos de `cfg`s inesperados.

Observe que isso *não* afeta a resolução de dependências do Cargo. Isso não pode ser
usado para habilitar uma dependência opcional nem habilitar outras *features* do Cargo.

Esteja ciente de que [features do Cargo][cargo features] usam o formato `feature="foo"`. Valores `cfg`
passados com essa *flag* não se restringem a esse formato, podendo fornecer apenas um
único identificador ou qualquer par chave/valor arbitrário. Por exemplo, emitir
`cargo::rustc-cfg=abc` permitirá que o código use `#[cfg(abc)]` (observe a ausência
de `feature=`). Ou um par chave/valor arbitrário pode ser usado com um símbolo `=`,
como `cargo::rustc-cfg=my_component="foo"`. A chave deve ser um identificador
Rust e o valor deve ser uma string.

[cargo features]: features.md
[conditional compilation]: https://doc.rust-lang.org/reference/conditional-compilation.html
[option-cfg]: https://doc.rust-lang.org/rustc/command-line-arguments.html#option-cfg
[unexpected-cfgs]: https://doc.rust-lang.org/rustc/lints/listing/warn-by-default.html#unexpected-cfgs

### `cargo::rustc-check-cfg=CHECK_CFG` {#rustc-check-cfg}

Adiciona à lista de nomes e valores de configuração esperados que é usada ao verificar
as expressões `cfg` _alcançáveis_ com o *lint* [`unexpected_cfgs`][unexpected-cfgs].

A sintaxe de `CHECK_CFG` espelha a [*flag* `--check-cfg`][option-check-cfg] do `rustc`; consulte
[Verificando configurações condicionais][checking-conditional-configurations] para mais detalhes.

A instrução pode ser usada desta forma:

```rust,ignore
// build.rs
println!("cargo::rustc-check-cfg=cfg(foo, values(\"bar\"))");
if foo_bar_condition {
    println!("cargo::rustc-cfg=foo=\"bar\"");
}
```

Observe que todos os `cfg`s possíveis devem ser definidos, independentemente de quais `cfg`s estão
atualmente habilitados. Isso inclui todos os valores possíveis de um determinado nome de `cfg`.

Recomenda-se agrupar as instruções `cargo::rustc-check-cfg` e
[`cargo::rustc-cfg`][option-cfg] o mais próximo possível para
evitar erros de digitação, `check-cfg` ausentes, `cfg`s obsoletos, etc.

Veja também o exemplo de
[compilação condicional][conditional-compilation-example].

> **MSRV:** Respeitado a partir da versão 1.80

[checking-conditional-configurations]: https://doc.rust-lang.org/rustc/check-cfg.html
[option-check-cfg]: https://doc.rust-lang.org/rustc/command-line-arguments.html#option-check-cfg
[conditional-compilation-example]: build-script-examples.md#conditional-compilation

### `cargo::rustc-env=VAR=VALUE` {#rustc-env}

A instrução `rustc-env` informa ao Cargo para definir a variável de ambiente fornecida
ao compilar o *package*. O valor pode então ser obtido pela [*macro*
`env!`][env-macro] no *crate* compilado. Isso é útil para incorporar
metadados adicionais no código do *crate*, como o hash do HEAD do git ou o
identificador único de um servidor de integração contínua.

Veja também as [variáveis de ambiente incluídas automaticamente pelo
Cargo][env-cargo].

> **Nota:**
> Essas variáveis de ambiente também são definidas ao executar um
> executável com `cargo run` ou `cargo test`. No entanto, esse uso é
> desencorajado, pois vincula o executável ao ambiente de execução do Cargo.
> Normalmente, essas variáveis de ambiente devem ser verificadas apenas em tempo de compilação
> com a *macro* `env!`.

[env-macro]: https://doc.rust-lang.org/std/macro.env.html
[env-cargo]: environment-variables.md#environment-variables-cargo-sets-for-crates

### `cargo::error=MESSAGE` {#cargo-error}

A instrução `error` informa ao Cargo para exibir um erro após a conclusão
da execução do script de build e, em seguida, falhar o build.

> **Nota:**
> Bibliotecas de scripts de build devem considerar cuidadosamente se desejam
> usar `cargo::error` em vez de retornar um `Result`. Pode ser melhor retornar
> um `Result` e permitir que o chamador decida se o erro é fatal ou não.
> O chamador pode então decidir se deseja ou não exibir a variante `Err`
> usando `cargo::error`.

> **MSRV:** Respeitado a partir da versão 1.84

### `cargo::warning=MESSAGE` {#cargo-warning}

A instrução `warning` informa ao Cargo para exibir um aviso após a conclusão
da execução do script de build. Avisos só são mostrados para dependências `path`
(ou seja, aquelas nas quais você está trabalhando localmente); portanto, por exemplo, avisos impressos
em *crates* do [crates.io] não são emitidos por padrão, a menos que o build falhe.
A *flag* `-vv` ("very verbose") pode ser usada para fazer com que o Cargo exiba avisos para
todos os *crates*.

<a id="build-dependencies"></a>
## Dependências de Build

Scripts de build também podem ter dependências de outros *crates* baseados no Cargo.
As dependências são declaradas por meio da seção `build-dependencies` do
manifesto.

```toml
[build-dependencies]
cc = "1.0.46"
```

O script de build **não** tem acesso às dependências listadas nas seções
`dependencies` ou `dev-dependencies` (elas ainda não foram compiladas!). Além disso,
dependências de build não ficam disponíveis para o *package* em si, a menos que também sejam
adicionadas explicitamente na tabela `[dependencies]`.

Recomenda-se considerar cuidadosamente cada dependência adicionada, avaliando
o impacto no tempo de compilação, licenciamento, manutenção, etc. O Cargo
tentará reutilizar uma dependência se ela for compartilhada entre dependências de build e
dependências normais. No entanto, isso nem sempre é possível, por exemplo, ao fazer
compilação cruzada, então leve isso em consideração quanto ao impacto no tempo de compilação.

<a id="change-detection"></a>
## Detecção de Alterações

Ao recompilar um *package*, o Cargo não sabe necessariamente se o script de build
precisa ser executado novamente. Por padrão, ele adota uma abordagem conservadora de sempre
executar o script de build novamente se qualquer arquivo dentro do *package* for alterado (ou a
lista de arquivos controlada pelos [campos `exclude` e `include`][`exclude` and `include` fields]). Na maioria dos
casos, essa não é uma boa escolha, por isso recomenda-se que todo script de build
emita pelo menos uma das instruções `rerun-if` (descritas abaixo). Se elas
forem emitidas, o Cargo só executará o script novamente se o valor especificado tiver
mudado. Se o Cargo estiver executando novamente os scripts de build do seu próprio *crate* ou de uma
dependência e você não souber o motivo, consulte ["Por que o Cargo está recompilando meu código?" no
FAQ](../faq.md#why-is-cargo-rebuilding-my-code).

[`exclude` and `include` fields]: manifest.md#the-exclude-and-include-fields

### `cargo::rerun-if-changed=PATH` {#rerun-if-changed}

A instrução `rerun-if-changed` informa ao Cargo para executar novamente o script de build se
o arquivo no caminho fornecido tiver sido alterado. Atualmente, o Cargo usa apenas o
carimbo de data/hora de última modificação "mtime" do sistema de arquivos para determinar se o arquivo
mudou. Ele compara com um carimbo de data/hora em cache interno de quando o script de
build foi executado pela última vez.

Se o caminho apontar para um diretório, ele verificará todo o diretório em busca de
quaisquer modificações.

Se o script de build inerentemente não precisar ser executado novamente sob nenhuma circunstância,
emitir `cargo::rerun-if-changed=build.rs` é uma maneira simples de evitar que ele
seja executado novamente (caso contrário, o padrão quando nenhuma instrução `rerun-if` é
emitida é verificar todo o diretório do *package* em busca de alterações). O Cargo
lida automaticamente com a necessidade ou não de recompilar o próprio script e,
é claro, o script será executado novamente após ser recompilado.
Fora isso, especificar `build.rs` é redundante e desnecessário.

### `cargo::rerun-if-env-changed=NAME` {#rerun-if-env-changed}

A instrução `rerun-if-env-changed` informa ao Cargo para executar novamente o script de build
se o valor de uma variável de ambiente com o nome fornecido tiver mudado.

Observe que as variáveis de ambiente aqui se destinam a variáveis de ambiente globais,
como `CC` e semelhantes; não é possível usar isso para variáveis de ambiente
como `TARGET` que o [Cargo define para scripts de build][build-env]. As
variáveis de ambiente em uso são aquelas recebidas pelas invocações do `cargo`, e não
aquelas recebidas pelo executável do script de build.

A partir da versão 1.46, usar [`env!`][env-macro] e [`option_env!`][option-env-macro] no
código-fonte detectará alterações automaticamente e acionará recompilações.
`rerun-if-env-changed` não é mais necessário para variáveis já referenciadas por
essas *macros*.

[option-env-macro]: https://doc.rust-lang.org/std/macro.option_env.html

<a id="the-links-manifest-key"></a>
## A Chave `links` do Manifesto

A chave `package.links` pode ser definida no manifesto `Cargo.toml` para declarar
que o *package* se vincula à biblioteca nativa fornecida. O objetivo dessa
chave do manifesto é dar ao Cargo uma compreensão sobre o conjunto de dependências
nativas que um *package* possui, além de fornecer um sistema estruturado para
passar metadados entre scripts de build de *packages*.

```toml
[package]
# ...
links = "foo"
```

Este manifesto declara que o *package* se vincula à biblioteca nativa `libfoo`.
Ao usar a chave `links`, o *package* deve ter um script de build, e o
script de build deve usar a [instrução `rustc-link-lib`](#rustc-link-lib) para
vincular a biblioteca.

Primariamente, o Cargo exige que haja no máximo um *package* por valor de `links`.
Em outras palavras, é proibido ter dois *packages* vinculados à mesma biblioteca
nativa. Isso ajuda a evitar símbolos duplicados entre *crates*. Observe, no entanto,
que existem [convenções estabelecidas](#-sys-packages) para atenuar isso.

Os scripts de build podem gerar um conjunto arbitrário de metadados na forma de
pares chave-valor. Esses metadados são definidos com a instrução `cargo::metadata=KEY=VALUE`.

Os metadados são passados aos scripts de build de *packages* **dependentes**. Por
exemplo, se o *package* `foo` depende de `bar`, que vincula `baz`, então, se
`bar` gerar `key=value` como parte dos metadados do seu script de build, o
script de build de `foo` terá a variável de ambiente `DEP_BAZ_KEY=value`
(observe que o valor da chave `links` é usado, bem como a conversão de maiúsculas/minúsculas para `key`).
Consulte ["Usando outro *crate* `sys`"][using-another-sys] para ver um exemplo de
como isso pode ser usado.

Observe que os metadados são passados apenas para dependentes imediatos, e não para dependentes
transitivos.

> **MSRV:** A versão 1.77 é necessária para `cargo::metadata=KEY=VALUE`.
> Para dar suporte a versões mais antigas, use `cargo:KEY=VALUE` (diretivas não suportadas são assumidas como chaves de metadados).

[using-another-sys]: build-script-examples.md#using-another-sys-crate

<a id="-sys-packages"></a>
## *Packages* `*-sys`

Alguns *packages* do Cargo que se vinculam a bibliotecas do sistema têm uma convenção de nomenclatura de
possuir um sufixo `-sys`. Qualquer *package* chamado `foo-sys` deve fornecer duas partes principais
de funcionalidade:

* O *crate* de biblioteca deve vincular a biblioteca nativa `libfoo`. Isso frequentemente
  sondará o sistema atual em busca de `libfoo` antes de recorrer à compilação a partir do
  código-fonte.
* O *crate* de biblioteca deve fornecer **declarações** para tipos e funções em
  `libfoo`, mas **não** abstrações de nível mais alto.

O conjunto de *packages* `*-sys` fornece um conjunto comum de dependências para vincular
bibliotecas nativas. Há vários benefícios obtidos ao adotar essa
convenção de *packages* relacionados a bibliotecas nativas:

* Dependências comuns em `foo-sys` atenuam a regra sobre um *package* por
  valor de `links`.
* Outros *packages* `-sys` podem tirar proveito das variáveis de ambiente `DEP_LINKS_KEY=value`
  para se integrar melhor a outros *packages*. Veja o exemplo
  ["Usando outro *crate* `sys`"][using-another-sys].
* Uma dependência comum permite centralizar a lógica de descoberta da própria `libfoo`
  (ou sua compilação a partir do código-fonte).
* Essas dependências são facilmente [sobrescritas](#overriding-build-scripts).

É comum ter um *package* complementar sem o sufixo `-sys` que
fornece abstrações seguras e de alto nível sobre o *package* `-sys`. Por
exemplo, o [*crate* `git2`][`git2` crate] fornece uma interface de alto nível para o
[*crate* `libgit2-sys`][`libgit2-sys` crate].

[`git2` crate]: https://crates.io/crates/git2
[`libgit2-sys` crate]: https://crates.io/crates/libgit2-sys

<a id="overriding-build-scripts"></a>
## Sobrescrevendo Scripts de Build

Se um manifesto contiver uma chave `links`, o Cargo oferece suporte para sobrescrever o script de
build especificado com uma biblioteca personalizada. O objetivo dessa funcionalidade é
evitar completamente a execução do script de build em questão e, em vez disso, fornecer os
metadados antecipadamente.

Para sobrescrever um script de build, coloque a seguinte configuração em qualquer arquivo [`config.toml`](config.md) aceitável.

```toml
[target.x86_64-unknown-linux-gnu.foo]
rustc-link-lib = ["foo"]
rustc-link-search = ["/path/to/foo"]
rustc-flags = "-L /some/path"
rustc-cfg = ['key="value"']
rustc-env = {key = "value"}
rustc-cdylib-link-arg = ["…"]
metadata_key1 = "value"
metadata_key2 = "value"
```

Com essa configuração, se um *package* declarar que se vincula a `foo`, o
script de build **não** será compilado nem executado, e os metadados especificados serão
usados em seu lugar.

As chaves `warning`, `rerun-if-changed` e `rerun-if-env-changed` não devem
ser usadas e serão ignoradas.

## Jobserver

O Cargo e o `rustc` usam o [protocolo jobserver][jobserver protocol], desenvolvido para o GNU make, para
coordenar a concorrência entre processos. Ele é essencialmente um semáforo que
controla o número de tarefas executadas simultaneamente. A concorrência pode ser definida
com a *flag* `--jobs`, cujo padrão é o número de CPUs lógicas.

Cada script de build herda um slot de tarefa (*job slot*) do Cargo e deve se esforçar para
usar apenas uma CPU enquanto estiver em execução. Se o script quiser usar mais CPUs em
paralelo, ele deve usar o [*crate* `jobserver`][`jobserver` crate] para coordenar com o Cargo.

Como exemplo, o [*crate* `cc`][`cc` crate] pode habilitar a *feature* opcional `parallel`,
que usará o protocolo jobserver para tentar compilar vários arquivos C
ao mesmo tempo.

[`cc` crate]: https://crates.io/crates/cc
[`jobserver` crate]: https://crates.io/crates/jobserver
[jobserver protocol]: http://make.mad-scientist.net/papers/jobserver-implementation/
[crates.io]: https://crates.io/
