# Cargo Home

A "Cargo home" funciona como um cache de downloads e códigos-fonte.
Ao compilar um [crate][def-crate], o Cargo armazena as dependências de build baixadas na Cargo home.
Você pode alterar a localização da Cargo home definindo a [variável de ambiente][env] `CARGO_HOME`.
O *crate* [home](https://crates.io/crates/home) fornece uma API para obter esse local caso você precise dessa informação dentro do seu *crate* Rust.
Por padrão, a Cargo home fica localizada em `$HOME/.cargo/`.

Observe que a estrutura interna da Cargo home não é estabilizada e pode estar sujeita a alterações a qualquer momento.

A Cargo home consiste nos seguintes componentes:

<a id="files"></a>
## Arquivos:

* `config.toml`
	O arquivo de configuração global do Cargo; consulte a [entrada de configuração na referência][config].

* `credentials.toml`
 	Credenciais privadas de login do [`cargo login`] para fazer login em um [*registry*][def-registry].

* `.crates.toml`, `.crates2.json`
	Esses arquivos ocultos contêm informações de [package][def-package] dos *crates* instalados via [`cargo install`]. NÃO edite manualmente!

<a id="directories"></a>
## Diretórios:

* `bin`
O diretório bin contém executáveis de *crates* que foram instalados via [`cargo install`] ou [`rustup`](https://rust-lang.github.io/rustup/).
Para tornar esses binários acessíveis, adicione o caminho desse diretório à sua variável de ambiente `$PATH`.

 *  `git`
	Fontes Git são armazenadas aqui:

    * `git/db`
		Quando um *crate* depende de um repositório git, o Cargo clona o repositório como um repositório bare dentro deste diretório e o atualiza se necessário.

    * `git/checkouts`
		Se uma fonte git for usada, o commit necessário do repositório é extraído (*checked out*) do repositório bare dentro de `git/db` para este diretório.
		Isso fornece ao compilador os arquivos reais contidos no repositório do commit especificado para aquela dependência.
		Múltiplos checkouts de commits diferentes do mesmo repositório são possíveis.

* `registry`
	*Packages* e metadados de *registries* de *crates* (como o [crates.io](https://crates.io/)) ficam localizados aqui.

  * `registry/index`
		O índice é um repositório git bare que contém os metadados (versões, dependências, etc.) de todos os *crates* disponíveis de um *registry*.

  *  `registry/cache`
		Dependências baixadas são armazenadas no cache. Os *crates* são arquivos compactados com gzip nomeados com a extensão `.crate`.

  * `registry/src`
		Se um arquivo `.crate` baixado for necessário para um *package*, ele é descompactado na pasta `registry/src`, onde o rustc encontrará os arquivos `.rs`.


<a id="caching-the-cargo-home-in-ci"></a>
## Fazendo cache da Cargo home no CI

Para evitar baixar novamente todas as dependências de *crates* durante a integração contínua, você pode fazer cache do diretório `$CARGO_HOME`.
No entanto, fazer cache do diretório inteiro costuma ser ineficiente, pois ele conterá os códigos-fonte baixados em duplicidade.
Se dependermos de um *crate* como `serde 1.0.92` e fizermos cache de todo o `$CARGO_HOME`, na verdade armazenaremos as fontes duas vezes: o `serde-1.0.92.crate` dentro de `registry/cache` e os arquivos `.rs` extraídos do serde dentro de `registry/src`.
Isso pode deixar o build desnecessariamente lento, pois baixar, extrair, recomprimir e reenviar o cache para os servidores de CI pode levar algum tempo.

Se você deseja fazer cache de binários instalados com [`cargo install`], precisa fazer cache da pasta `bin/` e dos arquivos `.crates.toml` e `.crates2.json`.

Deve ser suficiente fazer cache dos seguintes arquivos e diretórios entre builds:

* `.crates.toml`
* `.crates2.json`
* `bin/`
* `registry/index/`
* `registry/cache/`
* `git/db/`



<a id="vendoring-all-dependencies-of-a-project"></a>
## Fazendo *vendoring* de todas as dependências de um projeto

Consulte o subcomando [`cargo vendor`].



<a id="clearing-the-cache"></a>
## Limpando o cache

Em teoria, você sempre pode remover qualquer parte do cache e o Cargo fará o possível para restaurar as fontes caso um *crate* precise delas, seja extraindo novamente um arquivo compactado, fazendo checkout de um repositório bare ou simplesmente baixando as fontes novamente da web.

Como alternativa, o *crate* [cargo-cache](https://crates.io/crates/cargo-cache) fornece uma ferramenta CLI simples para limpar apenas partes selecionadas do cache ou mostrar os tamanhos de seus componentes na sua linha de comando.

[`cargo install`]: ../commands/cargo-install.md
[`cargo login`]: ../commands/cargo-login.md
[`cargo vendor`]: ../commands/cargo-vendor.md
[config]: ../reference/config.md
[def-crate]:     ../appendix/glossary.md#crate     '"crate" (entrada do glossário)'
[def-package]:   ../appendix/glossary.md#package   '"package" (entrada do glossário)'
[def-registry]:  ../appendix/glossary.md#registry  '"registry" (entrada do glossário)'
[env]: ../reference/environment-variables.md
