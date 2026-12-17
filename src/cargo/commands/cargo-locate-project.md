# cargo-locate-project(1)

<a id="name"></a>
## NOME

cargo-locate-project --- Imprime uma representação JSON da localização de um arquivo Cargo.toml

<a id="synopsis"></a>
## SINOPSE

`cargo locate-project` [_opções_]

<a id="description"></a>
## DESCRIÇÃO

Este comando imprimirá um objeto JSON na saída padrão (`stdout`) com o caminho completo para o manifesto. O
manifesto é encontrado procurando em diretórios superiores por um arquivo chamado `Cargo.toml` a partir do
diretório de trabalho atual.

Se o projeto fizer parte de um *workspace*, o manifesto do projeto, em vez da
raiz do *workspace*, será exibido. Isso pode ser sobrescrito pela flag `--workspace`. A raiz do
*workspace* é encontrada percorrendo mais acima nos diretórios ou usando o campo `package.workspace` após
localizar o manifesto de um membro do *workspace*.

<a id="options"></a>
## OPÇÕES

<dl>

<dt class="option-term" id="option-cargo-locate-project---workspace"><a class="option-anchor" href="#option-cargo-locate-project---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>Localiza o <code>Cargo.toml</code> na raiz do <em>workspace</em>, em vez do membro atual do
<em>workspace</em>.</p>
</dd>


</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>

<dt class="option-term" id="option-cargo-locate-project---message-format"><a class="option-anchor" href="#option-cargo-locate-project---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
<dd class="option-desc"><p>A representação na qual imprimir a localização do projeto. Valores válidos:</p>
<ul>
<li><code>json</code> (padrão): Objeto JSON com o caminho sob a chave “root”.</li>
<li><code>plain</code>: Apenas o caminho.</li>
</ul>
</dd>


<dt class="option-term" id="option-cargo-locate-project--v"><a class="option-anchor" href="#option-cargo-locate-project--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-locate-project---verbose"><a class="option-anchor" href="#option-cargo-locate-project---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada”, que
inclui informações extras como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-locate-project--q"><a class="option-anchor" href="#option-cargo-locate-project--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-locate-project---quiet"><a class="option-anchor" href="#option-cargo-locate-project---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-locate-project---color"><a class="option-anchor" href="#option-cargo-locate-project---color"><code>--color</code> <em>when</em></a></dt>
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
<dt class="option-term" id="option-cargo-locate-project---manifest-path"><a class="option-anchor" href="#option-cargo-locate-project---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura pelo
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>

</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-locate-project-+toolchain"><a class="option-anchor" href="#option-cargo-locate-project-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-locate-project---config"><a class="option-anchor" href="#option-cargo-locate-project---config"><code>--config</code> <em>KEY=VALUE</em> ou <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas de linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-locate-project--C"><a class="option-anchor" href="#option-cargo-locate-project--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
aspectos como onde o Cargo procura por padrão pelo manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-locate-project--h"><a class="option-anchor" href="#option-cargo-locate-project--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-locate-project---help"><a class="option-anchor" href="#option-cargo-locate-project---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-locate-project--Z"><a class="option-anchor" href="#option-cargo-locate-project--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. Exibir o caminho para o manifesto com base no diretório atual:

   ```console
   cargo locate-project
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-metadata(1)](cargo-metadata.html)
