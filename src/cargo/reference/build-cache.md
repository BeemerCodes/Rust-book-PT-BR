<a id="build-cache"></a>
# Cache de Build

O Cargo armazena a saída de um build nos diretórios "target" e "build". Por padrão,
ambos os diretórios apontam para um diretório chamado `target` na raiz do seu
[*workspace*][def-workspace]. Para alterar a localização do `target-dir`, você pode definir a
[variável de ambiente][environment variable] `CARGO_TARGET_DIR`, o valor de configuração [`build.target-dir`],
ou a *flag* de linha de comando `--target-dir`. Para alterar a localização do `build-dir`, você pode definir a
[variável de ambiente][environment variable] `CARGO_BUILD_BUILD_DIR` ou o valor de configuração [`build.build-dir`].

Os artefatos são divididos em duas categorias:
* Artefatos finais de build
  * Artefatos finais de build são saídas destinadas aos usuários finais do Cargo
  * por exemplo, binários de *crates* binários, saída do `cargo doc`, relatórios `--timings` do Cargo
  * Armazenados no `target-dir`
* Artefatos intermediários de build
  * Artefatos intermediários de build são internos ao Cargo e ao compilador Rust
  * Usuários finais geralmente não precisam interagir com artefatos intermediários de build
  * Armazenados no `build-dir` do Cargo

O layout do diretório depende de você estar usando ou não a *flag* `--target`
para compilar para uma plataforma específica. Se `--target` não for especificado, o Cargo
executa em um modo no qual compila para a arquitetura hospedeira (*host*). A saída vai para
a raiz do diretório `target`, com cada [perfil][profile] armazenado em um
subdiretório separado:

Diretório | Descrição
----------|------------
<code style="white-space: nowrap">target/debug/</code> | Contém a saída para o perfil `dev`.
<code style="white-space: nowrap">target/release/</code> | Contém a saída para o perfil `release` (com a opção `--release`).
<code style="white-space: nowrap">target/foo/</code> | Contém a saída de build para o perfil `foo` (com a opção `--profile=foo`).

Por motivos históricos, os perfis `dev` e `test` são armazenados no diretório
`debug`, e os perfis `release` e `bench` são armazenados no diretório
`release`. Perfis definidos pelo usuário são armazenados em um diretório com o
mesmo nome do perfil.

Ao compilar para outro alvo (*target*) com `--target`, a saída é colocada em um
diretório com o nome do [alvo (*target*)][target]:

Diretório | Exemplo
----------|--------
<code style="white-space: nowrap">target/&lt;tuple&gt;/debug/</code> | <code style="white-space: nowrap">target/thumbv7em-none-eabihf/debug/</code>
<code style="white-space: nowrap">target/&lt;tuple&gt;/release/</code> | <code style="white-space: nowrap">target/thumbv7em-none-eabihf/release/</code>

> **Nota:**
> Quando não se usa `--target`, isso tem a consequência de que o Cargo
> compartilhará suas dependências com scripts de build e *proc macros*. [`RUSTFLAGS`]
> será compartilhada com todas as invocações do `rustc`. Com a *flag* `--target`,
> scripts de build e *proc macros* são compilados separadamente (para a arquitetura
> hospedeira) e não compartilham `RUSTFLAGS`.

Dentro do diretório do perfil (como `debug` ou `release`), os artefatos são
colocados nos seguintes diretórios:

Diretório | Descrição
----------|------------
<code style="white-space: nowrap">target/debug/</code> | Contém a saída do *package* sendo compilado (os [executáveis binários][binary executables] e os [alvos de biblioteca][library targets]).
<code style="white-space: nowrap">target/debug/examples/</code> | Contém os [alvos de exemplo][example targets].

Alguns comandos colocam sua saída em diretórios dedicados no nível superior do
diretório `target`:

Diretório | Descrição
----------|------------
<code style="white-space: nowrap">target/doc/</code> | Contém a documentação do rustdoc ([`cargo doc`]).
<code style="white-space: nowrap">target/package/</code> | Contém a saída do [`cargo package`].

O Cargo também cria vários outros diretórios e arquivos no `build-dir` necessários para o
processo de build. O layout do `build-dir` é considerado interno ao Cargo e está sujeito a
alterações. Alguns desses diretórios são:

Diretório | Descrição
----------|------------
<code style="white-space: nowrap">\<build-dir>/debug/incremental/</code> | [Saída incremental][incremental output] do `rustc`, um cache usado para acelerar builds subsequentes.
<code style="white-space: nowrap">\<build-dir>/debug/build/</code> | Resultados das etapas de build, incluindo artefatos de compilação e saída do [script de build][build script].

> **Nota:**
> O layout do `build-dir` foi alterado no Cargo 1.100.0; portanto, versões anteriores usam um layout diferente. (veja [#15010](https://github.com/rust-lang/cargo/issues/15010))

<a id="dep-info-files"></a>
## Arquivos dep-info

Ao lado de cada artefato compilado há um arquivo chamado arquivo "dep info" com o sufixo
`.d`. Esse arquivo usa uma sintaxe semelhante à de um Makefile que indica todas as
dependências de arquivos necessárias para recompilar o artefato. Eles se destinam ao uso
com sistemas de build externos para que possam detectar se o Cargo precisa ser
executado novamente. Os caminhos no arquivo são absolutos por padrão. Veja a opção de
configuração [`build.dep-info-basedir`] para usar caminhos relativos.

```Makefile
# Exemplo de arquivo dep-info encontrado em target/debug/foo.d
/path/to/myproj/target/debug/foo: /path/to/myproj/src/lib.rs /path/to/myproj/src/main.rs
```

<a id="shared-cache"></a>
## Cache compartilhado

Uma ferramenta de terceiros, o [sccache], pode ser usada para compartilhar dependências compiladas entre
diferentes *workspaces*.

Para configurar o `sccache`, instale-o com `cargo install --locked sccache` e defina a
variável de ambiente `RUSTC_WRAPPER` como `sccache` antes de invocar o Cargo. Se
você usa bash, faz sentido adicionar `export RUSTC_WRAPPER=sccache` ao
`.bashrc`. Como alternativa, você pode definir [`build.rustc-wrapper`] na [configuração
do Cargo][config]. Consulte a documentação do sccache para mais detalhes.

[`RUSTFLAGS`]: ../reference/config.md#buildrustflags
[`build.dep-info-basedir`]: ../reference/config.md#builddep-info-basedir
[`build.rustc-wrapper`]: ../reference/config.md#buildrustc-wrapper
[`build.target-dir`]: ../reference/config.md#buildtarget-dir
[`build.build-dir`]: ../reference/config.md#buildbuild-dir
[`cargo doc`]: ../commands/cargo-doc.md
[`cargo package`]: ../commands/cargo-package.md
[`cargo publish`]: ../commands/cargo-publish.md
[build script]: ../reference/build-scripts.md
[config]: ../reference/config.md
[def-workspace]:  ../appendix/glossary.md#workspace  '"workspace" (glossary entry)'
[target]: ../appendix/glossary.md#target '"target" (glossary entry)'
[environment variable]: ../reference/environment-variables.md
[incremental output]: ../reference/profiles.md#incremental
[sccache]: https://github.com/mozilla/sccache
[profile]: ../reference/profiles.md
[binary executables]: ../reference/cargo-targets.md#binaries
[library targets]: ../reference/cargo-targets.md#library
[example targets]: ../reference/cargo-targets.md#examples
