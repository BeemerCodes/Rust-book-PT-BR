# cargo-build(1)

<a id="name"></a>
## NOME

cargo-build --- Compila o *package* atual

<a id="synopsis"></a>
## SINOPSE

`cargo build` [_opções_]

<a id="description"></a>
## DESCRIÇÃO

Compila *packages* locais e todas as suas dependências.

<a id="options"></a>
## OPÇÕES

<a id="package-selection"></a>
### Seleção de Packages

Por padrão, quando nenhuma opção de seleção de *packages* é informada, os *packages* selecionados
dependem do arquivo de manifesto escolhido (com base no diretório de trabalho atual, caso
`--manifest-path` não seja informado). Se o manifesto for a raiz de um *workspace*, então
os membros padrão do *workspace* serão selecionados; caso contrário, apenas o *package* definido
pelo manifesto será selecionado.

Os membros padrão de um *workspace* podem ser definidos explicitamente com a
chave `workspace.default-members` no manifesto raiz. Se ela não estiver definida, um
*workspace* virtual incluirá todos os membros do *workspace* (o equivalente a passar
`--workspace`), e um *workspace* não virtual incluirá apenas o próprio *crate* raiz.

<dl>

<dt class="option-term" id="option-cargo-build--p"><a class="option-anchor" href="#option-cargo-build--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-build---package"><a class="option-anchor" href="#option-cargo-build---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>Compila apenas os <em>packages</em> especificados. Veja <a href="cargo-pkgid.html">cargo-pkgid(1)</a> para o
formato SPEC. Esta flag pode ser especificada várias vezes e oferece suporte a padrões glob
comuns do Unix, como <code>*</code>, <code>?</code> e <code>[]</code>. No entanto, para evitar que o seu shell expanda
acidentalmente os padrões glob antes que o Cargo os processe, você deve usar aspas simples ou
aspas duplas ao redor de cada padrão.</p>
</dd>


<dt class="option-term" id="option-cargo-build---workspace"><a class="option-anchor" href="#option-cargo-build---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>Compila todos os membros no <em>workspace</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-build---all"><a class="option-anchor" href="#option-cargo-build---all"><code>--all</code></a></dt>
<dd class="option-desc"><p>Alias obsoleto para <code>--workspace</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-build---exclude"><a class="option-anchor" href="#option-cargo-build---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
<dd class="option-desc"><p>Exclui os <em>packages</em> especificados. Deve ser usada em conjunto com a
flag <code>--workspace</code>. Esta flag pode ser especificada várias vezes e oferece suporte a
padrões glob comuns do Unix, como <code>*</code>, <code>?</code> e <code>[]</code>. No entanto, para evitar que o seu shell
expanda acidentalmente os padrões glob antes que o Cargo os processe, você deve usar
aspas simples ou aspas duplas ao redor de cada padrão.</p>
</dd>


</dl>

<a id="target-selection"></a>
### Seleção de Alvos

Quando nenhuma opção de seleção de alvos é informada, `cargo build` compilará todos os
alvos binários e de biblioteca dos *packages* selecionados. Binários são ignorados se
tiverem `required-features` que estejam ausentes.

Alvos binários são compilados automaticamente se houver um teste de integração ou
benchmark selecionado para compilação. Isso permite que um teste de
integração execute o binário para exercitar e testar seu comportamento.
A [variável de ambiente](../reference/environment-variables.html#environment-variables-cargo-sets-for-crates) `CARGO_BIN_EXE_<name>`
é definida quando o teste de integração é compilado e executado, para que ele possa usar a
[macro `env`](https://doc.rust-lang.org/std/macro.env.html) ou a
[função `var`](https://doc.rust-lang.org/std/env/fn.var.html) para localizar o
executável.

Passar flags de seleção de alvos compilará apenas os alvos
especificados.

Observe que as flags `--bin`, `--example`, `--test` e `--bench` também
oferecem suporte a padrões glob comuns do Unix, como `*`, `?` e `[]`. No entanto, para evitar que o seu
shell expanda acidentalmente os padrões glob antes que o Cargo os processe, você deve
usar aspas simples ou aspas duplas ao redor de cada padrão glob.

<dl>

<dt class="option-term" id="option-cargo-build---lib"><a class="option-anchor" href="#option-cargo-build---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>Compila a biblioteca do <em>package</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-build---bin"><a class="option-anchor" href="#option-cargo-build---bin"><code>--bin</code> <em>nome</em>…</a></dt>
<dd class="option-desc"><p>Compila o binário especificado. Esta flag pode ser especificada várias vezes
e oferece suporte a padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-build---bins"><a class="option-anchor" href="#option-cargo-build---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>Compila todos os alvos binários.</p>
</dd>


<dt class="option-term" id="option-cargo-build---example"><a class="option-anchor" href="#option-cargo-build---example"><code>--example</code> <em>nome</em>…</a></dt>
<dd class="option-desc"><p>Compila o exemplo especificado. Esta flag pode ser especificada várias vezes
e oferece suporte a padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-build---examples"><a class="option-anchor" href="#option-cargo-build---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>Compila todos os alvos de exemplo.</p>
</dd>


<dt class="option-term" id="option-cargo-build---test"><a class="option-anchor" href="#option-cargo-build---test"><code>--test</code> <em>nome</em>…</a></dt>
<dd class="option-desc"><p>Compila o teste de integração especificado. Esta flag pode ser especificada
várias vezes e oferece suporte a padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-build---tests"><a class="option-anchor" href="#option-cargo-build---tests"><code>--tests</code></a></dt>
<dd class="option-desc"><p>Compila todos os alvos que têm a flag de manifesto <code>test = true</code>
definida. Por padrão, isso inclui a biblioteca e binários compilados como
testes unitários, além de testes de integração. Esteja ciente de que isso também compilará quaisquer
dependências necessárias, portanto o alvo de biblioteca pode ser compilado duas vezes (uma vez como
teste unitário e outra como dependência para binários, testes de integração, etc.).
Os alvos podem ser habilitados ou desabilitados definindo a flag <code>test</code> nas
configurações do manifesto para o alvo.</p>
</dd>


<dt class="option-term" id="option-cargo-build---bench"><a class="option-anchor" href="#option-cargo-build---bench"><code>--bench</code> <em>nome</em>…</a></dt>
<dd class="option-desc"><p>Compila o benchmark especificado. Esta flag pode ser especificada várias
vezes e oferece suporte a padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-build---benches"><a class="option-anchor" href="#option-cargo-build---benches"><code>--benches</code></a></dt>
<dd class="option-desc"><p>Compila todos os alvos que têm a flag de manifesto <code>bench = true</code>
definida. Por padrão, isso inclui a biblioteca e binários compilados
como benchmarks, além de alvos de benchmark. Esteja ciente de que isso também compilará quaisquer
dependências necessárias, portanto o alvo de biblioteca pode ser compilado duas vezes (uma vez como
benchmark e outra como dependência para binários, benchmarks, etc.).
Os alvos podem ser habilitados ou desabilitados definindo a flag <code>bench</code> nas
configurações do manifesto para o alvo.</p>
</dd>


<dt class="option-term" id="option-cargo-build---all-targets"><a class="option-anchor" href="#option-cargo-build---all-targets"><code>--all-targets</code></a></dt>
<dd class="option-desc"><p>Compila todos os alvos. Isso é equivalente a especificar <code>--lib --bins --tests --benches --examples</code>.</p>
</dd>


</dl>

<a id="feature-selection"></a>
### Seleção de Features

As flags de *feature* permitem controlar quais *features* são habilitadas. Quando nenhuma
opção de *feature* é informada, a *feature* `default` é ativada para todo
*package* selecionado.

Veja [a documentação de *features*](../reference/features.html#command-line-feature-options)
para mais detalhes.

<dl>

<dt class="option-term" id="option-cargo-build--F"><a class="option-anchor" href="#option-cargo-build--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-build---features"><a class="option-anchor" href="#option-cargo-build---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>Lista separada por espaços ou vírgulas de <em>features</em> a ativar. <em>Features</em> de membros do <em>workspace</em>
podem ser habilitadas com a sintaxe <code>package-name/feature-name</code>. Esta flag pode
ser especificada várias vezes, o que habilita todas as <em>features</em> especificadas.</p>
</dd>


<dt class="option-term" id="option-cargo-build---all-features"><a class="option-anchor" href="#option-cargo-build---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>Ativa todas as <em>features</em> disponíveis de todos os <em>packages</em> selecionados.</p>
</dd>


<dt class="option-term" id="option-cargo-build---no-default-features"><a class="option-anchor" href="#option-cargo-build---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>Não ativa a <em>feature</em> <code>default</code> dos <em>packages</em> selecionados.</p>
</dd>


</dl>

<a id="compilation-options"></a>
### Opções de Compilação

<dl>

<dt class="option-term" id="option-cargo-build---target"><a class="option-anchor" href="#option-cargo-build---target"><code>--target</code> <em>tupla</em></a></dt>
<dd class="option-desc"><p>Compila para a arquitetura alvo (<em>target</em>) especificada. A flag pode ser especificada várias vezes. O padrão é a arquitetura hospedeira (<em>host</em>). O formato geral da tupla é
<code>&lt;arch&gt;&lt;sub&gt;-&lt;vendor&gt;-&lt;sys&gt;-&lt;abi&gt;</code>.</p>
<p>Valores possíveis:</p>
<ul>
<li>Qualquer alvo suportado em <code>rustc --print target-list</code>.</li>
<li><code>"host-tuple"</code>, que será substituído internamente pelo alvo do <em>host</em>. Isso pode ser particularmente útil se você estiver fazendo compilação cruzada (<em>cross-compilation</em>) de alguns <em>crates</em> e não quiser especificar a máquina do seu <em>host</em> como um alvo (por exemplo, uma <code>xtask</code> em um projeto compartilhado no qual muitos <em>hosts</em> podem trabalhar).</li>
<li>Um caminho para uma especificação de alvo personalizada. Consulte <a href="https://doc.rust-lang.org/rustc/targets/custom.html#custom-target-lookup-path">Caminho de Busca de Alvo Personalizado</a> para mais informações.</li>
</ul>
<p>Isso também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a> <code>build.target</code>.</p>
<p>Observe que especificar esta flag faz o Cargo executar em um modo diferente, no qual os
artefatos do alvo são colocados em um diretório separado. Consulte a
documentação de <a href="../reference/build-cache.html">cache de build</a> para mais detalhes.</p>
</dd>


<dt class="option-term" id="option-cargo-build---debug"><a class="option-anchor" href="#option-cargo-build---debug"><code>--debug</code></a></dt>
<dd class="option-desc"><p>Compila artefatos com o perfil <code>debug</code>, que habilita informações completas de depuração por padrão.
Veja também a opção <code>--profile</code> para escolher um perfil específico pelo nome.</p>
</dd>


<dt class="option-term" id="option-cargo-build--r"><a class="option-anchor" href="#option-cargo-build--r"><code>-r</code></a></dt>
<dt class="option-term" id="option-cargo-build---release"><a class="option-anchor" href="#option-cargo-build---release"><code>--release</code></a></dt>
<dd class="option-desc"><p>Compila artefatos otimizados com o perfil <code>release</code>.
Veja também a opção <code>--profile</code> para escolher um perfil específico pelo nome.</p>
</dd>


<dt class="option-term" id="option-cargo-build---profile"><a class="option-anchor" href="#option-cargo-build---profile"><code>--profile</code> <em>nome</em></a></dt>
<dd class="option-desc"><p>Compila com o perfil informado.
Consulte <a href="../reference/profiles.html">a referência</a> para mais detalhes sobre perfis.</p>
</dd>


<dt class="option-term" id="option-cargo-build---timings"><a class="option-anchor" href="#option-cargo-build---timings"><code>--timings</code></a></dt>
<dd class="option-desc"><p>Exibe informações sobre quanto tempo cada compilação leva e rastreia informações
de concorrência ao longo do tempo.</p>
<p>Um arquivo <code>cargo-timing.html</code> será gravado no diretório <code>target/cargo-timings</code>
ao final do build. Um relatório adicional com um carimbo de data/hora (<em>timestamp</em>)
em seu nome de arquivo também é gravado, caso você queira consultar uma execução anterior.
Esses relatórios são adequados apenas para consumo humano e não fornecem
dados de tempo legíveis por máquina.</p>
</dd>



</dl>

<a id="output-options"></a>
### Opções de Saída

<dl>
<dt class="option-term" id="option-cargo-build---target-dir"><a class="option-anchor" href="#option-cargo-build---target-dir"><code>--target-dir</code> <em>diretório</em></a></dt>
<dd class="option-desc"><p>Diretório para todos os artefatos gerados e arquivos intermediários. Também pode ser
especificado com a variável de ambiente <code>CARGO_TARGET_DIR</code> ou com o
<a href="../reference/config.html">valor de configuração</a> <code>build.target-dir</code>.
O padrão é <code>target</code> na raiz do <em>workspace</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-build---artifact-dir"><a class="option-anchor" href="#option-cargo-build---artifact-dir"><code>--artifact-dir</code> <em>diretório</em></a></dt>
<dd class="option-desc"><p>Copia os artefatos finais para este diretório.</p>
<p>Esta opção é instável, está disponível apenas no
<a href="../../appendix-07-nightly-rust.html">canal <em>nightly</em></a>
e exige a flag <code>-Z unstable-options</code> para ser habilitada.
Veja <a href="https://github.com/rust-lang/cargo/issues/6790">https://github.com/rust-lang/cargo/issues/6790</a> para mais informações.</p>
</dd>


</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>
<dt class="option-term" id="option-cargo-build--v"><a class="option-anchor" href="#option-cargo-build--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-build---verbose"><a class="option-anchor" href="#option-cargo-build---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificada duas vezes para uma saída “muito detalhada”, que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificada com o
<a href="../reference/config.html">valor de configuração</a> <code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-build--q"><a class="option-anchor" href="#option-cargo-build--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-build---quiet"><a class="option-anchor" href="#option-cargo-build---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificada com o
<a href="../reference/config.html">valor de configuração</a> <code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-build---color"><a class="option-anchor" href="#option-cargo-build---color"><code>--color</code> <em>quando</em></a></dt>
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


<dt class="option-term" id="option-cargo-build---message-format"><a class="option-anchor" href="#option-cargo-build---message-format"><code>--message-format</code> <em>formato</em></a></dt>
<dd class="option-desc"><p>O formato de saída para mensagens de diagnóstico. Pode ser especificado várias vezes
e consiste em valores separados por vírgulas. Valores válidos:</p>
<ul>
<li><code>human</code> (padrão): Exibe em um formato de texto legível por humanos. Entra em conflito com
<code>short</code> e <code>json</code>.</li>
<li><code>short</code>: Emite mensagens de texto mais curtas e legíveis por humanos. Entra em conflito com <code>human</code>
e <code>json</code>.</li>
<li><code>json</code>: Emite mensagens JSON para stdout. Consulte
<a href="../reference/external-tools.html#json-messages">a referência</a>
para mais detalhes. Entra em conflito com <code>human</code> e <code>short</code>.</li>
<li><code>json-diagnostic-short</code>: Garante que o campo <code>rendered</code> das mensagens JSON contenha
a renderização “curta” do rustc. Não pode ser usado com <code>human</code> ou <code>short</code>.</li>
<li><code>json-diagnostic-rendered-ansi</code>: Garante que o campo <code>rendered</code> das mensagens JSON
contenha códigos de cores ANSI incorporados para respeitar o esquema de cores padrão
do rustc. Não pode ser usado com <code>human</code> ou <code>short</code>.</li>
<li><code>json-render-diagnostics</code>: Instrui o Cargo a não incluir diagnósticos do rustc
nas mensagens JSON impressas, fazendo com que o próprio Cargo renderize os
diagnósticos JSON vindos do rustc. Os próprios diagnósticos JSON do Cargo e outros
vindos do rustc ainda são emitidos. Não pode ser usado com <code>human</code> ou <code>short</code>.</li>
</ul>
</dd>


</dl>

<a id="manifest-options"></a>
### Opções de Manifesto

<dl>
<dt class="option-term" id="option-cargo-build---manifest-path"><a class="option-anchor" href="#option-cargo-build---manifest-path"><code>--manifest-path</code> <em>caminho</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura pelo
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-build---ignore-rust-version"><a class="option-anchor" href="#option-cargo-build---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>Ignora a especificação <code>rust-version</code> nos <em>packages</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-build---locked"><a class="option-anchor" href="#option-cargo-build---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-build---offline"><a class="option-anchor" href="#option-cargo-build---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-build---frozen"><a class="option-anchor" href="#option-cargo-build---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar tanto <code>--locked</code> quanto <code>--offline</code>.</p>
</dd>


</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-build-+toolchain"><a class="option-anchor" href="#option-cargo-build-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para o <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-build---config"><a class="option-anchor" href="#option-cargo-build---config"><code>--config</code> <em>KEY=VALUE</em> ou <em>CAMINHO</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas na linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-build--C"><a class="option-anchor" href="#option-cargo-build--C"><code>-C</code> <em>CAMINHO</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
coisas como onde o Cargo procura por padrão o manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
exige a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-build--h"><a class="option-anchor" href="#option-cargo-build--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-build---help"><a class="option-anchor" href="#option-cargo-build---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-build--Z"><a class="option-anchor" href="#option-cargo-build--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Flags instáveis (exclusivas do <em>nightly</em>) para o Cargo. Execute <code>cargo -Z help</code> para detalhes.</p>
</dd>


</dl>

<a id="miscellaneous-options"></a>
### Opções Diversas

<dl>
<dt class="option-term" id="option-cargo-build--j"><a class="option-anchor" href="#option-cargo-build--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-build---jobs"><a class="option-anchor" href="#option-cargo-build---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>Número de trabalhos paralelos a executar. Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>build.jobs</code>. O padrão é
o número de CPUs lógicas. Se negativo, define o número máximo de
trabalhos paralelos como o número de CPUs lógicas mais o valor fornecido. Se
uma string <code>default</code> for fornecida, redefine o valor de volta para o padrão.
Não deve ser 0.</p>
</dd>

<dt class="option-term" id="option-cargo-build---keep-going"><a class="option-anchor" href="#option-cargo-build---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>Compila o máximo de <em>crates</em> possível no grafo de dependências, em vez de abortar
o build no primeiro que falhar ao compilar.</p>
<p>Por exemplo, se o <em>package</em> atual depender das dependências <code>fails</code> e <code>works</code>,
uma das quais falha ao compilar, <code>cargo build -j1</code> pode ou não compilar a
que obtém sucesso (dependendo de qual das duas compilações o Cargo escolheu executar
primeiro), ao passo que <code>cargo build -j1 --keep-going</code> definitivamente executaria ambas as
compilações, mesmo se a executada primeiro falhar.</p>
</dd>

<dt class="option-term" id="option-cargo-build---future-incompat-report"><a class="option-anchor" href="#option-cargo-build---future-incompat-report"><code>--future-incompat-report</code></a></dt>
<dd class="option-desc"><p>Exibe um relatório de incompatibilidade futura para quaisquer avisos de incompatibilidade futura
produzidos durante a execução deste comando</p>
<p>Veja <a href="cargo-report.html">cargo-report(1)</a></p>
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

<a id="examples"></a>
## EXEMPLOS

1. Compilar o *package* local e todas as suas dependências:

   ```console
   cargo build
   ```

2. Compilar com otimizações:

   ```console
   cargo build --release
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-rustc(1)](cargo-rustc.html)
