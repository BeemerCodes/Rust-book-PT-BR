# cargo-report-future-incompatibilities(1)

<a id="name"></a>
## NOME

cargo-report-future-incompatibilities --- Relata quaisquer *crates* que eventualmente deixarão de compilar

<a id="synopsis"></a>
## SINOPSE

`cargo report future-incompatibilities` [_opções_]

<a id="description"></a>
## DESCRIÇÃO

Exibe um relatório de avisos de incompatibilidade futura que foram emitidos durante
builds anteriores.
Esses são avisos sobre alterações que podem se tornar erros rígidos no futuro,
fazendo com que dependências parem de compilar em uma versão futura do `rustc`.

Para saber mais, consulte o capítulo sobre [Relatório de incompatibilidade futura](../reference/future-incompat-report.html).

<a id="options"></a>
## OPÇÕES

<dl>

<dt class="option-term" id="option-cargo-report-future-incompatibilities---id"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities---id"><code>--id</code> <em>id</em></a></dt>
<dd class="option-desc"><p>Exibe o relatório com o id especificado gerado pelo Cargo.
Se não for especificado, exibe o relatório mais recente.</p>
</dd>


</dl>

<a id="package-selection"></a>
### Seleção de Packages

Por padrão, o *package* no diretório de trabalho atual é selecionado. A flag `-p`
pode ser usada para escolher um *package* diferente em um *workspace*.

<dl>

<dt class="option-term" id="option-cargo-report-future-incompatibilities--p"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities--p"><code>-p</code> <em>spec</em></a></dt>
<dt class="option-term" id="option-cargo-report-future-incompatibilities---package"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities---package"><code>--package</code> <em>spec</em></a></dt>
<dd class="option-desc"><p>O package para o qual exibir um relatório. Veja <a href="cargo-pkgid.html">cargo-pkgid(1)</a> para o formato
SPEC.</p>
</dd>


</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>
<dt class="option-term" id="option-cargo-report-future-incompatibilities--v"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-report-future-incompatibilities---verbose"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada (<em>verbose</em>). Pode ser especificado duas vezes para uma saída “muito detalhada”, que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-report-future-incompatibilities--q"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-report-future-incompatibilities---quiet"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-report-future-incompatibilities---color"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>Controla quando a saída colorida é usada. Valores válidos:</p>
<ul>
<li><code>auto</code> (padrão): Detecta automaticamente se há suporte a cores disponível no
terminal.</li>
<li><code>always</code>: Sempre exibe cores.</li>
<li><code>never</code>: Nunca exibe cores.</li>
</ul>
<p>Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>term.color</code>.</p>
</dd>

</dl>

<a id="manifest-options"></a>
### Opções de Manifesto

<dl>
<dt class="option-term" id="option-cargo-report-future-incompatibilities---locked"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>Garante que exatamente as mesmas dependências e versões sejam usadas como quando o
lockfile <code>Cargo.lock</code> existente foi gerado originalmente. O Cargo encerrará com um
erro quando ocorrer qualquer um dos seguintes cenários:</p>
<ul>
<li>O lockfile está ausente.</li>
<li>O Cargo tentou alterar o lockfile devido a uma resolução de dependências diferente.</li>
</ul>
<p>Pode ser usado em ambientes onde builds determinísticos são desejados,
como em pipelines de CI.</p>
</dd>


<dt class="option-term" id="option-cargo-report-future-incompatibilities---offline"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>Impede que o Cargo acesse a rede por qualquer motivo. Sem essa
flag, o Cargo parará com um erro se precisar acessar a rede e
a rede não estiver disponível. Com essa flag, o Cargo tentará
prosseguir sem a rede, se possível.</p>
<p>Tenha cuidado, pois isso pode resultar em uma resolução de dependências diferente do modo
online. O Cargo se restringirá a crates que estejam baixados localmente, mesmo
que possa haver uma versão mais recente conforme indicado na cópia local do índice.
Consulte o comando <a href="cargo-fetch.html">cargo-fetch(1)</a> para baixar dependências antes de ficar
offline.</p>
<p>Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a> <code>net.offline</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-report-future-incompatibilities---frozen"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar <code>--locked</code> e <code>--offline</code> juntos.</p>
</dd>

</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-report-future-incompatibilities-+toolchain"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-report-future-incompatibilities---config"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Essa flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas na linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-report-future-incompatibilities--C"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
aspectos como onde o Cargo procura por padrão pelo manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Essa opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C caminho/para/meu-projeto build</code>.</p>
<p>Essa opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
nightly</a> e
exige a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-report-future-incompatibilities--h"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-report-future-incompatibilities---help"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-report-future-incompatibilities--Z"><a class="option-anchor" href="#option-cargo-report-future-incompatibilities--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Flags instáveis (exclusivas do canal nightly) para o Cargo. Execute <code>cargo -Z help</code> para detalhes.</p>
</dd>


</dl>

<a id="environment"></a>
## AMBIENTE

Consulte [a referência](../reference/environment-variables.html) para obter
detalhes sobre as variáveis de ambiente que o Cargo lê.

<a id="exit-status"></a>
## STATUS DE SAÍDA

* `0`: O Cargo foi concluído com sucesso.
* `101`: O Cargo falhou ao concluir.

<a id="examples"></a>
## EXEMPLOS

1. Exibir o relatório de incompatibilidade futura mais recente:

   ```console
   cargo report future-incompat
   ```

2. Exibir o relatório de incompatibilidade futura mais recente para um *package* específico:

   ```console
   cargo report future-incompat --package my-dep@0.0.1
   ```

<a id="see-also"></a>
## VEJA TAMBÉM

[cargo(1)](cargo.html), [cargo-report(1)](cargo-report.html), [cargo-build(1)](cargo-build.html)
