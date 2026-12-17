# cargo-remove(1)

<a id="name"></a>
## NOME

cargo-remove --- Remove dependências de um arquivo de manifesto Cargo.toml

<a id="synopsis"></a>
## SINOPSE

`cargo remove` [_opções_] _dependência_...

<a id="description"></a>
## DESCRIÇÃO

Remove uma ou mais dependências de um manifesto `Cargo.toml`.

<a id="options"></a>
## OPÇÕES

<a id="section-options"></a>
### Opções de Seção

<dl>

<dt class="option-term" id="option-cargo-remove---dev"><a class="option-anchor" href="#option-cargo-remove---dev"><code>--dev</code></a></dt>
<dd class="option-desc"><p>Remove como uma <a href="../reference/specifying-dependencies.html#development-dependencies">dependência de desenvolvimento</a>.</p>
</dd>


<dt class="option-term" id="option-cargo-remove---build"><a class="option-anchor" href="#option-cargo-remove---build"><code>--build</code></a></dt>
<dd class="option-desc"><p>Remove como uma <a href="../reference/specifying-dependencies.html#build-dependencies">dependência de build</a>.</p>
</dd>


<dt class="option-term" id="option-cargo-remove---target"><a class="option-anchor" href="#option-cargo-remove---target"><code>--target</code> <em>target</em></a></dt>
<dd class="option-desc"><p>Remove como uma dependência da <a href="../reference/specifying-dependencies.html#platform-specific-dependencies">plataforma alvo fornecida</a>.</p>
<p>Para evitar expansões inesperadas do shell, você pode usar aspas ao redor de cada alvo, por exemplo, <code>--target 'cfg(unix)'</code>.</p>
</dd>


</dl>

<a id="miscellaneous-options"></a>
### Opções Diversas

<dl>

<dt class="option-term" id="option-cargo-remove---dry-run"><a class="option-anchor" href="#option-cargo-remove---dry-run"><code>--dry-run</code></a></dt>
<dd class="option-desc"><p>Não grava efetivamente no manifesto.</p>
</dd>


</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>
<dt class="option-term" id="option-cargo-remove--v"><a class="option-anchor" href="#option-cargo-remove--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-remove---verbose"><a class="option-anchor" href="#option-cargo-remove---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada”, que
inclui informações extras como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-remove--q"><a class="option-anchor" href="#option-cargo-remove--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-remove---quiet"><a class="option-anchor" href="#option-cargo-remove---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-remove---color"><a class="option-anchor" href="#option-cargo-remove---color"><code>--color</code> <em>when</em></a></dt>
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
<dt class="option-term" id="option-cargo-remove---manifest-path"><a class="option-anchor" href="#option-cargo-remove---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura pelo
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-remove---locked"><a class="option-anchor" href="#option-cargo-remove---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-remove---offline"><a class="option-anchor" href="#option-cargo-remove---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-remove---frozen"><a class="option-anchor" href="#option-cargo-remove---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar tanto <code>--locked</code> quanto <code>--offline</code>.</p>
</dd>


</dl>

<a id="package-selection"></a>
### Seleção de Packages

<dl>

<dt class="option-term" id="option-cargo-remove--p"><a class="option-anchor" href="#option-cargo-remove--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-remove---package"><a class="option-anchor" href="#option-cargo-remove---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p><em>Package</em> do qual remover.</p>
</dd>


</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-remove-+toolchain"><a class="option-anchor" href="#option-cargo-remove-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-remove---config"><a class="option-anchor" href="#option-cargo-remove---config"><code>--config</code> <em>KEY=VALUE</em> ou <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas de linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-remove--C"><a class="option-anchor" href="#option-cargo-remove--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
aspectos como onde o Cargo procura por padrão pelo manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-remove--h"><a class="option-anchor" href="#option-cargo-remove--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-remove---help"><a class="option-anchor" href="#option-cargo-remove---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-remove--Z"><a class="option-anchor" href="#option-cargo-remove--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. Remover `regex` como uma dependência

   ```console
   cargo remove regex
   ```

2. Remover `trybuild` como uma dependência de desenvolvimento (*dev-dependency*)

   ```console
   cargo remove --dev trybuild
   ```

3. Remover `nom` da tabela de dependências de `wasm32-unknown-unknown`

   ```console
   cargo remove --target wasm32-unknown-unknown nom
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-add(1)](cargo-add.html)
