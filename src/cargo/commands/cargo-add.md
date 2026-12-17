# cargo-add(1)

<a id="name"></a>
## NOME

cargo-add --- Adiciona dependências a um arquivo de manifesto Cargo.toml

<a id="synopsis"></a>
## SINOPSE

`cargo add` [_opções_] _crate_...\
`cargo add` [_opções_] `--path` _path_\
`cargo add` [_opções_] `--git` _url_ [_crate_...]


<a id="description"></a>
## DESCRIÇÃO

Este comando pode adicionar ou modificar dependências.

A fonte da dependência pode ser especificada com:

* _crate_`@`_version_: Obtém de um *registry* com uma restrição de versão de "_version_"
* `--path` _path_: Obtém a partir do _path_ especificado
* `--git` _url_: Obtém a partir de um repositório git em _url_

Se nenhuma fonte for especificada, será feito o melhor esforço para selecionar uma, incluindo:

* Dependências existentes em outras tabelas (como `dev-dependencies`)
* Membros do *workspace*
* Lançamento mais recente no *registry*

Quando você adiciona um *package* que já está presente, a entrada existente será atualizada com as flags especificadas.

Após uma invocação bem-sucedida, as [*features*][features] habilitadas (`+`) e desabilitadas (`-`) da dependência
especificada serão listadas na saída do comando.

[features]: ../reference/features.html

<a id="options"></a>
## OPÇÕES

<a id="source-options"></a>
### Opções de Fonte

<dl>

<dt class="option-term" id="option-cargo-add---git"><a class="option-anchor" href="#option-cargo-add---git"><code>--git</code> <em>url</em></a></dt>
<dd class="option-desc"><p><a href="../reference/specifying-dependencies.html#specifying-dependencies-from-git-repositories">URL Git da qual adicionar o <em>crate</em> especificado</a>.</p>
</dd>


<dt class="option-term" id="option-cargo-add---branch"><a class="option-anchor" href="#option-cargo-add---branch"><code>--branch</code> <em>branch</em></a></dt>
<dd class="option-desc"><p>Branch a ser usada ao adicionar a partir do git.</p>
</dd>


<dt class="option-term" id="option-cargo-add---tag"><a class="option-anchor" href="#option-cargo-add---tag"><code>--tag</code> <em>tag</em></a></dt>
<dd class="option-desc"><p>Tag a ser usada ao adicionar a partir do git.</p>
</dd>


<dt class="option-term" id="option-cargo-add---rev"><a class="option-anchor" href="#option-cargo-add---rev"><code>--rev</code> <em>sha</em></a></dt>
<dd class="option-desc"><p>Commit específico a ser usado ao adicionar a partir do git.</p>
</dd>


<dt class="option-term" id="option-cargo-add---path"><a class="option-anchor" href="#option-cargo-add---path"><code>--path</code> <em>path</em></a></dt>
<dd class="option-desc"><p><a href="../reference/specifying-dependencies.html#specifying-path-dependencies">Caminho no sistema de arquivos</a> para o <em>crate</em> local a ser adicionado.</p>
</dd>


<dt class="option-term" id="option-cargo-add---base"><a class="option-anchor" href="#option-cargo-add---base"><code>--base</code> <em>base</em></a></dt>
<dd class="option-desc"><p>A <a href="../reference/unstable.html#path-bases">base de caminho (<em>path base</em>)</a> a ser usada ao adicionar um <em>crate</em> local.</p>
<p><a href="../reference/unstable.html#path-bases">Instável (apenas no <em>nightly</em>)</a></p>
</dd>


<dt class="option-term" id="option-cargo-add---registry"><a class="option-anchor" href="#option-cargo-add---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>Nome do <em>registry</em> a ser usado. Nomes de <em>registries</em> são definidos nos <a href="../reference/config.html">arquivos de
configuração do Cargo</a>. Se não for especificado, o <em>registry</em> padrão é usado,
o qual é definido pela chave de configuração <code>registry.default</code> cujo padrão é
<code>crates-io</code>.</p>
</dd>


</dl>

<a id="section-options"></a>
### Opções de Seção

<dl>

<dt class="option-term" id="option-cargo-add---dev"><a class="option-anchor" href="#option-cargo-add---dev"><code>--dev</code></a></dt>
<dd class="option-desc"><p>Adiciona como uma <a href="../reference/specifying-dependencies.html#development-dependencies">dependência de desenvolvimento</a>.</p>
</dd>


<dt class="option-term" id="option-cargo-add---build"><a class="option-anchor" href="#option-cargo-add---build"><code>--build</code></a></dt>
<dd class="option-desc"><p>Adiciona como uma <a href="../reference/specifying-dependencies.html#build-dependencies">dependência de build</a>.</p>
</dd>


<dt class="option-term" id="option-cargo-add---target"><a class="option-anchor" href="#option-cargo-add---target"><code>--target</code> <em>target</em></a></dt>
<dd class="option-desc"><p>Adiciona como uma dependência à <a href="../reference/specifying-dependencies.html#platform-specific-dependencies">plataforma alvo fornecida</a>.</p>
<p>Para evitar expansões inesperadas do shell, você pode usar aspas ao redor de cada alvo, por exemplo, <code>--target 'cfg(unix)'</code>.</p>
</dd>


</dl>

<a id="dependency-options"></a>
### Opções de Dependência

<dl>

<dt class="option-term" id="option-cargo-add---dry-run"><a class="option-anchor" href="#option-cargo-add---dry-run"><code>--dry-run</code></a></dt>
<dd class="option-desc"><p>Não grava efetivamente o manifesto.</p>
</dd>


<dt class="option-term" id="option-cargo-add---rename"><a class="option-anchor" href="#option-cargo-add---rename"><code>--rename</code> <em>name</em></a></dt>
<dd class="option-desc"><p><a href="../reference/specifying-dependencies.html#renaming-dependencies-in-cargotoml">Renomeia</a> a dependência.</p>
</dd>


<dt class="option-term" id="option-cargo-add---optional"><a class="option-anchor" href="#option-cargo-add---optional"><code>--optional</code></a></dt>
<dd class="option-desc"><p>Marca a dependência como <a href="../reference/features.html#optional-dependencies">opcional</a>.</p>
</dd>


<dt class="option-term" id="option-cargo-add---no-optional"><a class="option-anchor" href="#option-cargo-add---no-optional"><code>--no-optional</code></a></dt>
<dd class="option-desc"><p>Marca a dependência como <a href="../reference/features.html#optional-dependencies">obrigatória</a>.</p>
</dd>


<dt class="option-term" id="option-cargo-add---public"><a class="option-anchor" href="#option-cargo-add---public"><code>--public</code></a></dt>
<dd class="option-desc"><p>Marca a dependência como pública.</p>
<p>A dependência pode ser referenciada na API pública da sua biblioteca.</p>
<p><a href="../reference/unstable.html#public-dependency">Instável (apenas no <em>nightly</em>)</a></p>
</dd>


<dt class="option-term" id="option-cargo-add---no-public"><a class="option-anchor" href="#option-cargo-add---no-public"><code>--no-public</code></a></dt>
<dd class="option-desc"><p>Marca a dependência como privada.</p>
<p>Embora você possa usar o <em>crate</em> na sua implementação, ele não pode ser referenciado na sua API pública.</p>
<p><a href="../reference/unstable.html#public-dependency">Instável (apenas no <em>nightly</em>)</a></p>
</dd>


<dt class="option-term" id="option-cargo-add---no-default-features"><a class="option-anchor" href="#option-cargo-add---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>Desabilita as <a href="../reference/features.html#dependency-features"><em>features</em> padrão</a>.</p>
</dd>


<dt class="option-term" id="option-cargo-add---default-features"><a class="option-anchor" href="#option-cargo-add---default-features"><code>--default-features</code></a></dt>
<dd class="option-desc"><p>Reabilita as <a href="../reference/features.html#dependency-features"><em>features</em> padrão</a>.</p>
</dd>


<dt class="option-term" id="option-cargo-add--F"><a class="option-anchor" href="#option-cargo-add--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-add---features"><a class="option-anchor" href="#option-cargo-add---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>Lista separada por espaço ou vírgula de <a href="../reference/features.html#dependency-features"><em>features</em> a
ativar</a>. Ao adicionar múltiplos
<em>crates</em>, as <em>features</em> para um <em>crate</em> específico podem ser habilitadas com a
sintaxe <code>package-name/feature-name</code>. Esta flag pode ser especificada várias vezes,
o que habilita todas as <em>features</em> especificadas.</p>
</dd>


</dl>


<a id="display-options"></a>
### Opções de Exibição

<dl>
<dt class="option-term" id="option-cargo-add--v"><a class="option-anchor" href="#option-cargo-add--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-add---verbose"><a class="option-anchor" href="#option-cargo-add---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada”, que
inclui informações extras como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-add--q"><a class="option-anchor" href="#option-cargo-add--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-add---quiet"><a class="option-anchor" href="#option-cargo-add---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-add---color"><a class="option-anchor" href="#option-cargo-add---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>Controla quando a saída colorida é usada. Valores válidos:</p>
<ul>
<li><code>auto</code> (padrão): Detecta automaticamente se há suporte a cores disponível no
terminal.</li>
<li><code>always</code>: Sempre exibe cores.</li>
<li><code>never</code>: Nunca exibe cores.</li>
</ul>
<p>Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.color</code>.</p>
</dd>

</dl>

<a id="manifest-options"></a>
### Opções de Manifesto

<dl>
<dt class="option-term" id="option-cargo-add---manifest-path"><a class="option-anchor" href="#option-cargo-add---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura pelo
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-add--p"><a class="option-anchor" href="#option-cargo-add--p"><code>-p</code> <em>spec</em></a></dt>
<dt class="option-term" id="option-cargo-add---package"><a class="option-anchor" href="#option-cargo-add---package"><code>--package</code> <em>spec</em></a></dt>
<dd class="option-desc"><p>Adiciona dependências apenas ao <em>package</em> especificado.</p>
</dd>


<dt class="option-term" id="option-cargo-add---ignore-rust-version"><a class="option-anchor" href="#option-cargo-add---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>Ignora a especificação de <code>rust-version</code> nos <em>packages</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-add---locked"><a class="option-anchor" href="#option-cargo-add---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>Garante que exatamente as mesmas dependências e versões sejam usadas em relação a quando o
arquivo <code>Cargo.lock</code> existente foi originalmente gerado. O Cargo sairá com um
erro quando qualquer um dos seguintes cenários ocorrer:</p>
<ul>
<li>O <em>lockfile</em> estiver ausente.</li>
<li>O Cargo tentar alterar o <em>lockfile</em> devido a uma resolução de dependências diferente.</li>
</ul>
<p>Pode ser usada em ambientes onde builds determinísticos são desejados,
como em pipelines de CI.</p>
</dd>


<dt class="option-term" id="option-cargo-add---offline"><a class="option-anchor" href="#option-cargo-add---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>Impede o Cargo de acessar a rede por qualquer motivo. Sem esta
flag, o Cargo irá parar com um erro se precisar acessar a rede e
a rede não estiver disponível. Com esta flag, o Cargo tentará
prosseguir sem a rede, se possível.</p>
<p>Tenha em mente que isso pode resultar em uma resolução de dependências diferente do modo
online. O Cargo se restringirá aos <em>crates</em> que estão baixados localmente, mesmo
que possa haver uma versão mais recente conforme indicado na cópia local do índice.
Veja o comando <a href="cargo-fetch.html">cargo-fetch(1)</a> para baixar dependências antes de ficar
offline.</p>
<p>Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a> <code>net.offline</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-add---frozen"><a class="option-anchor" href="#option-cargo-add---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar tanto <code>--locked</code> quanto <code>--offline</code>.</p>
</dd>


</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-add-+toolchain"><a class="option-anchor" href="#option-cargo-add-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-add---config"><a class="option-anchor" href="#option-cargo-add---config"><code>--config</code> <em>KEY=VALUE</em> ou <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas de linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-add--C"><a class="option-anchor" href="#option-cargo-add--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
aspectos como onde o Cargo procura por padrão pelo manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-add--h"><a class="option-anchor" href="#option-cargo-add--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-add---help"><a class="option-anchor" href="#option-cargo-add---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-add--Z"><a class="option-anchor" href="#option-cargo-add--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Flags instáveis (apenas no <em>nightly</em>) para o Cargo. Execute <code>cargo -Z help</code> para detalhes.</p>
</dd>


</dl>

<a id="environment"></a>
## AMBIENTE

Consulte [a referência](../reference/environment-variables.html) para
detalhes sobre variáveis de ambiente que o Cargo lê.

<a id="exit-status"></a>
## STATUS DE SAÍDA

* `0`: O Cargo foi concluído com sucesso.
* `101`: O Cargo falhou ao ser concluído.

<a id="examples"></a>
## EXEMPLOS

1. Adicionar `regex` como uma dependência

   ```console
   cargo add regex
   ```

2. Adicionar `trybuild` como uma dependência de desenvolvimento (*dev-dependency*)

   ```console
   cargo add --dev trybuild
   ```

3. Adicionar uma versão mais antiga de `nom` como dependência

   ```console
   cargo add nom@5
   ```

4. Adicionar suporte para serializar estruturas de dados para JSON com `derive`s

   ```console
   cargo add serde serde_json -F serde/derive
   ```

5. Adicionar `windows` como uma dependência específica de plataforma em `cfg(windows)`

   ```console
   cargo add windows --target 'cfg(windows)'
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-remove(1)](cargo-remove.html)
