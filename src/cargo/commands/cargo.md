# cargo(1)

<a id="name"></a>
## NOME

cargo --- O gerenciador de *packages* do Rust

<a id="synopsis"></a>
## SINOPSE

`cargo` [_opções_] _comando_ [_args_]\
`cargo` [_opções_] `--version`\
`cargo` [_opções_] `--list`\
`cargo` [_opções_] `--help`\
`cargo` [_opções_] `--explain` _código_

<a id="description"></a>
## DESCRIÇÃO

Este programa é um gerenciador de *packages* e ferramenta de build para a linguagem Rust,
disponível em <https://rust-lang.org>.

_comando_ pode ser um entre:
- comandos embutidos, veja abaixo
- [aliases]
- [ferramentas externas]

[aliases]: ../reference/config.html#alias
[ferramentas externas]: ../reference/external-tools.html#custom-subcommands

<a id="commands"></a>
## COMANDOS

<a id="build-commands"></a>
### Comandos de Build

[cargo-bench(1)](cargo-bench.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Executa benchmarks de um *package*.

[cargo-build(1)](cargo-build.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Compila um *package*.

[cargo-check(1)](cargo-check.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Verifica erros em um *package* local e em todas as suas dependências.

[cargo-clean(1)](cargo-clean.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Remove artefatos que o Cargo gerou anteriormente.

[cargo-doc(1)](cargo-doc.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Constrói a documentação de um *package*.

[cargo-fetch(1)](cargo-fetch.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Baixa as dependências de um *package* da rede.

[cargo-fix(1)](cargo-fix.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Corrige automaticamente avisos de *lint* relatados pelo rustc.

[cargo-run(1)](cargo-run.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Executa um binário ou exemplo do *package* local.

[cargo-rustc(1)](cargo-rustc.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Compila um *package* e passa opções extras ao compilador.

[cargo-rustdoc(1)](cargo-rustdoc.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Constrói a documentação de um *package*, usando flags personalizadas especificadas.

[cargo-test(1)](cargo-test.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Executa testes unitários e de integração de um *package*.

<a id="manifest-commands"></a>
### Comandos de Manifesto

[cargo-add(1)](cargo-add.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Adiciona dependências a um arquivo de manifesto `Cargo.toml`.

[cargo-generate-lockfile(1)](cargo-generate-lockfile.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Gera o `Cargo.lock` para um projeto.

[cargo-info(1)](cargo-info.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Exibe informações sobre um *package* no *registry*. O *registry* padrão é o crates.io.

[cargo-locate-project(1)](cargo-locate-project.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Imprime uma representação JSON da localização de um arquivo `Cargo.toml`.

[cargo-metadata(1)](cargo-metadata.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Exibe as dependências resolvidas de um *package* em formato legível por máquina.

[cargo-pkgid(1)](cargo-pkgid.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Imprime uma especificação de *package* totalmente qualificada.

[cargo-remove(1)](cargo-remove.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Remove dependências de um arquivo de manifesto `Cargo.toml`.

[cargo-tree(1)](cargo-tree.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Exibe uma visualização em árvore de um grafo de dependências.

[cargo-update(1)](cargo-update.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Atualiza dependências conforme registradas no *lockfile* local.

[cargo-vendor(1)](cargo-vendor.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Armazena localmente (*vendor*) todas as dependências.

<a id="package-commands"></a>
### Comandos de Package

[cargo-init(1)](cargo-init.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Cria um novo *package* do Cargo em um diretório existente.

[cargo-install(1)](cargo-install.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Compila e instala um binário Rust.

[cargo-new(1)](cargo-new.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Cria um novo *package* do Cargo.

[cargo-search(1)](cargo-search.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Pesquisa *packages* no crates.io.

[cargo-uninstall(1)](cargo-uninstall.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Remove um binário Rust.

<a id="publishing-commands"></a>
### Comandos de Publicação

[cargo-login(1)](cargo-login.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Salva localmente um token de API do *registry*.

[cargo-logout(1)](cargo-logout.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Remove localmente um token de API do *registry*.

[cargo-owner(1)](cargo-owner.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Gerencia os proprietários de um *crate* no *registry*.

[cargo-package(1)](cargo-package.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Empacota o *package* local em um tarball distribuível.

[cargo-publish(1)](cargo-publish.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Envia um *package* para o *registry*.

[cargo-yank(1)](cargo-yank.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Remove do índice um *crate* publicado.

<a id="report-commands"></a>
### Comandos de Relatório

[cargo-report(1)](cargo-report.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Gera e exibe vários tipos de relatórios.

[cargo-report-future-incompatibilities(1)](cargo-report-future-incompatibilities.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Relata quaisquer *crates* que eventualmente deixarão de compilar.

<a id="general-commands"></a>
### Comandos Gerais

[cargo-help(1)](cargo-help.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Exibe informações de ajuda sobre o Cargo.

[cargo-version(1)](cargo-version.html)\
&nbsp;&nbsp;&nbsp;&nbsp;Mostra informações de versão.

<a id="options"></a>
## OPÇÕES

<a id="special-options"></a>
### Opções Especiais

<dl>

<dt class="option-term" id="option-cargo--V"><a class="option-anchor" href="#option-cargo--V"><code>-V</code></a></dt>
<dt class="option-term" id="option-cargo---version"><a class="option-anchor" href="#option-cargo---version"><code>--version</code></a></dt>
<dd class="option-desc"><p>Imprime informações de versão e sai. Se usada com <code>--verbose</code>, imprime informações
extras.</p>
</dd>


<dt class="option-term" id="option-cargo---list"><a class="option-anchor" href="#option-cargo---list"><code>--list</code></a></dt>
<dd class="option-desc"><p>Lista todos os subcomandos do Cargo instalados. Se usada com <code>--verbose</code>, imprime informações
extras.</p>
</dd>


<dt class="option-term" id="option-cargo---explain"><a class="option-anchor" href="#option-cargo---explain"><code>--explain</code> <em>código</em></a></dt>
<dd class="option-desc"><p>Executa <code>rustc --explain CODE</code>, que imprimirá uma explicação detalhada de uma
mensagem de erro (por exemplo, <code>E0004</code>).</p>
</dd>


</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>

<dt class="option-term" id="option-cargo--v"><a class="option-anchor" href="#option-cargo--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo---verbose"><a class="option-anchor" href="#option-cargo---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificada duas vezes para uma saída “muito detalhada”, que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificada com o
<a href="../reference/config.html">valor de configuração</a> <code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo--q"><a class="option-anchor" href="#option-cargo--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo---quiet"><a class="option-anchor" href="#option-cargo---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificada com o
<a href="../reference/config.html">valor de configuração</a> <code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo---color"><a class="option-anchor" href="#option-cargo---color"><code>--color</code> <em>quando</em></a></dt>
<dd class="option-desc"><p>Controla quando a saída colorida é usada. Valores válidos:</p>
<ul>
<li><code>auto</code> (padrão): Detecta automaticamente se há suporte a cores disponível no
terminal.</li>
<li><code>always</code>: Sempre exibe cores.</li>
<li><code>never</code>: Nunca exibe cores.</li>
</ul>
<p>Também pode ser especificada com o
<a href="../reference/config.html">valor de configuração</a> <code>term.color</code>.</p>
</dd>


</dl>

<a id="manifest-options"></a>
### Opções de Manifesto

<dl>
<dt class="option-term" id="option-cargo---locked"><a class="option-anchor" href="#option-cargo---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>Garante que exatamente as mesmas dependências e versões sejam usadas de quando o
arquivo <code>Cargo.lock</code> existente foi gerado originalmente. O Cargo encerrará com um
erro quando qualquer um dos seguintes cenários ocorrer:</p>
<ul>
<li>O <em>lockfile</em> estiver ausente.</li>
<li>O Cargo tentar alterar o <em>lockfile</em> devido a uma resolução de dependências diferente.</li>
</ul>
<p>Pode ser usada em ambientes onde builds determinísticos são desejados,
como em pipelines de CI.</p>
</dd>


<dt class="option-term" id="option-cargo---offline"><a class="option-anchor" href="#option-cargo---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>Impede que o Cargo acesse a rede por qualquer motivo. Sem esta
flag, o Cargo parará com um erro se precisar acessar a rede e
a rede não estiver disponível. Com esta flag, o Cargo tentará
prosseguir sem a rede, se possível.</p>
<p>Esteja ciente de que isso pode resultar em uma resolução de dependências diferente do modo
online. O Cargo se restringirá aos <em>crates</em> que estão baixados localmente, mesmo
que possa haver uma versão mais nova conforme indicado na cópia local do índice.
Consulte o comando <a href="cargo-fetch.html">cargo-fetch(1)</a> para baixar dependências antes de ficar
offline.</p>
<p>Também pode ser especificada com o <a href="../reference/config.html">valor de configuração</a> <code>net.offline</code>.</p>
</dd>


<dt class="option-term" id="option-cargo---frozen"><a class="option-anchor" href="#option-cargo---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar tanto <code>--locked</code> quanto <code>--offline</code>.</p>
</dd>

</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-+toolchain"><a class="option-anchor" href="#option-cargo-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para o <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo---config"><a class="option-anchor" href="#option-cargo---config"><code>--config</code> <em>KEY=VALUE</em> ou <em>CAMINHO</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas na linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo--C"><a class="option-anchor" href="#option-cargo--C"><code>-C</code> <em>CAMINHO</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
coisas como onde o Cargo procura por padrão o manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
exige a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo--h"><a class="option-anchor" href="#option-cargo--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo---help"><a class="option-anchor" href="#option-cargo---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo--Z"><a class="option-anchor" href="#option-cargo--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Flags instáveis (exclusivas do <em>nightly</em>) para o Cargo. Execute <code>cargo -Z help</code> para detalhes.</p>
</dd>


</dl>

<a id="environment"></a>
## AMBIENTE

Consulte [a referência](../reference/environment-variables.html) para
detalhes sobre as variáveis de ambiente que o Cargo lê.

<a id="exit-status"></a>
## STATUS DE SAÍDA

* `0`: O Cargo foi concluído com sucesso.
* `101`: O Cargo falhou ao ser concluído.

<a id="files"></a>
## ARQUIVOS

`~/.cargo/`\
&nbsp;&nbsp;&nbsp;&nbsp;Localização padrão para o diretório "home" do Cargo onde ele
armazena vários arquivos. A localização pode ser alterada com a variável de
ambiente `CARGO_HOME`.

`$CARGO_HOME/bin/`\
&nbsp;&nbsp;&nbsp;&nbsp;Binários instalados por [cargo-install(1)](cargo-install.html) ficarão localizados aqui. Se estiver usando o
[rustup], executáveis distribuídos com o Rust também ficam localizados aqui.

`$CARGO_HOME/config.toml`\
&nbsp;&nbsp;&nbsp;&nbsp;O arquivo de configuração global. Consulte [a referência](../reference/config.html)
para mais informações sobre arquivos de configuração.

`.cargo/config.toml`\
&nbsp;&nbsp;&nbsp;&nbsp;O Cargo procura automaticamente um arquivo chamado `.cargo/config.toml` no
diretório atual e em todos os diretórios pai. Esses arquivos de configuração
serão mesclados com o arquivo de configuração global.

`$CARGO_HOME/credentials.toml`\
&nbsp;&nbsp;&nbsp;&nbsp;Informações privadas de autenticação para fazer login em um *registry*.

`$CARGO_HOME/registry/`\
&nbsp;&nbsp;&nbsp;&nbsp;Este diretório contém downloads em cache do índice do *registry* e quaisquer
dependências baixadas.

`$CARGO_HOME/git/`\
&nbsp;&nbsp;&nbsp;&nbsp;Este diretório contém downloads em cache de dependências git.

Observe que a estrutura interna do diretório `$CARGO_HOME` ainda não é
estável e pode estar sujeita a alterações.

[rustup]: https://rust-lang.github.io/rustup/

<a id="examples"></a>
## EXEMPLOS

1. Compilar um *package* local e todas as suas dependências:

   ```console
   cargo build
   ```

2. Compilar um *package* com otimizações:

   ```console
   cargo build --release
   ```

3. Executar testes para um alvo (*target*) de compilação cruzada:

   ```console
   cargo test --target i686-unknown-linux-gnu
   ```

4. Criar um novo *package* que compila um executável:

   ```console
   cargo new foobar
   ```

5. Criar um *package* no diretório atual:

   ```console
   mkdir foo && cd foo
   cargo init .
   ```

6. Aprender sobre as opções e o uso de um comando:

   ```console
   cargo help clean
   ```

## BUGS

Consulte <https://github.com/rust-lang/cargo/issues> para problemas (*issues*).

<a id="see-also"></a>
## VEJA TAMBÉM

[rustc(1)](https://doc.rust-lang.org/rustc/index.html), [rustdoc(1)](https://doc.rust-lang.org/rustdoc/index.html)
