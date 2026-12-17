# cargo-vendor(1)

<a id="name"></a>
## NOME

cargo-vendor --- Faz *vendoring* de todas as dependências localmente

<a id="synopsis"></a>
## SINOPSE

`cargo vendor` [_opções_] [_path_]

<a id="description"></a>
## DESCRIÇÃO

Este subcomando do Cargo fará *vendoring* de todas as dependências do crates.io e git de um
projeto para o diretório especificado em `<path>`. Após a conclusão deste comando,
o diretório de vendor especificado por `<path>` conterá todas as fontes remotas das
dependências especificadas. Manifestos adicionais além do padrão podem ser
especificados com a opção `-s`.

A configuração necessária para usar as fontes em *vendor* será impressa na
saída padrão (`stdout`) depois que `cargo vendor` concluir o processo de *vendoring*.
Você precisará adicioná-la ou redirecioná-la para o seu arquivo de configuração do Cargo,
que geralmente é `.cargo/config.toml` localmente para o *package* atual.

O Cargo trata as fontes em *vendor* como somente leitura, assim como faz com as fontes de *registry* e git.
Se você pretende modificar um *crate* de uma fonte remota,
use `[patch]` ou uma dependência `path` apontando para uma cópia local desse *crate*.
O Cargo então lidará corretamente com o *crate* em recompilações incrementais,
pois sabe que ele não é mais uma dependência somente leitura.

<a id="options"></a>
## OPÇÕES

<a id="vendor-options"></a>
### Opções de Vendor

<dl>

<dt class="option-term" id="option-cargo-vendor--s"><a class="option-anchor" href="#option-cargo-vendor--s"><code>-s</code> <em>manifest</em></a></dt>
<dt class="option-term" id="option-cargo-vendor---sync"><a class="option-anchor" href="#option-cargo-vendor---sync"><code>--sync</code> <em>manifest</em></a></dt>
<dd class="option-desc"><p>Especifica um manifesto <code>Cargo.toml</code> extra para <em>workspaces</em> que também devem passar por
<em>vendoring</em> e ser sincronizados na saída. Pode ser especificado várias vezes.</p>
</dd>


<dt class="option-term" id="option-cargo-vendor---no-delete"><a class="option-anchor" href="#option-cargo-vendor---no-delete"><code>--no-delete</code></a></dt>
<dd class="option-desc"><p>Não apaga o diretório “vendor” ao fazer <em>vendoring</em>; em vez disso, mantém todo o
conteúdo existente no diretório de vendor.</p>
</dd>


<dt class="option-term" id="option-cargo-vendor---respect-source-config"><a class="option-anchor" href="#option-cargo-vendor---respect-source-config"><code>--respect-source-config</code></a></dt>
<dd class="option-desc"><p>Em vez de ignorar a configuração <code>[source]</code> por padrão em <code>.cargo/config.toml</code>,
lê e utiliza essa configuração ao baixar <em>crates</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-vendor---versioned-dirs"><a class="option-anchor" href="#option-cargo-vendor---versioned-dirs"><code>--versioned-dirs</code></a></dt>
<dd class="option-desc"><p>Normalmente as versões são adicionadas apenas para desambiguar múltiplas versões do
mesmo <em>package</em>. Esta opção faz com que todos os diretórios no diretório “vendor”
sejam versionados, o que facilita rastrear o histórico de <em>packages</em>
em <em>vendor</em> ao longo do tempo e pode ajudar no desempenho ao refazer o <em>vendoring</em> quando
apenas um subconjunto dos <em>packages</em> foi alterado.</p>
</dd>


</dl>

<a id="manifest-options"></a>
### Opções de Manifesto

<dl>

<dt class="option-term" id="option-cargo-vendor---manifest-path"><a class="option-anchor" href="#option-cargo-vendor---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura pelo
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-vendor---locked"><a class="option-anchor" href="#option-cargo-vendor---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-vendor---offline"><a class="option-anchor" href="#option-cargo-vendor---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-vendor---frozen"><a class="option-anchor" href="#option-cargo-vendor---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar tanto <code>--locked</code> quanto <code>--offline</code>.</p>
</dd>



</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>

<dt class="option-term" id="option-cargo-vendor--v"><a class="option-anchor" href="#option-cargo-vendor--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-vendor---verbose"><a class="option-anchor" href="#option-cargo-vendor---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada”, que
inclui informações extras como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-vendor--q"><a class="option-anchor" href="#option-cargo-vendor--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-vendor---quiet"><a class="option-anchor" href="#option-cargo-vendor---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-vendor---color"><a class="option-anchor" href="#option-cargo-vendor---color"><code>--color</code> <em>when</em></a></dt>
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

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-vendor-+toolchain"><a class="option-anchor" href="#option-cargo-vendor-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-vendor---config"><a class="option-anchor" href="#option-cargo-vendor---config"><code>--config</code> <em>KEY=VALUE</em> ou <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas de linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-vendor--C"><a class="option-anchor" href="#option-cargo-vendor--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
aspectos como onde o Cargo procura por padrão pelo manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-vendor--h"><a class="option-anchor" href="#option-cargo-vendor--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-vendor---help"><a class="option-anchor" href="#option-cargo-vendor---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-vendor--Z"><a class="option-anchor" href="#option-cargo-vendor--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. Fazer *vendoring* de todas as dependências em uma pasta local "vendor"

   ```console
   cargo vendor
   ```

2. Fazer *vendoring* de todas as dependências em uma pasta local "third-party/vendor"

   ```console
   cargo vendor third-party/vendor
   ```

3. Fazer *vendoring* do *workspace* atual bem como de outro em "vendor"

   ```console
   cargo vendor -s ../path/to/Cargo.toml
   ```

4. Fazer *vendoring* e redirecionar as configurações de vendor necessárias para um arquivo de configuração.

   ```console
   cargo vendor > path/to/my/cargo/config.toml
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html)
