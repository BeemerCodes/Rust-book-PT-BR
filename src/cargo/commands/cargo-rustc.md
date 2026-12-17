# cargo-rustc(1)

<a id="name"></a>
## NOME

cargo-rustc --- Compila o *package* atual e passa opções extras para o compilador

<a id="synopsis"></a>
## SINOPSE

`cargo rustc` [_opções_] [`--` _args_]

<a id="description"></a>
## DESCRIÇÃO

O alvo especificado para o *package* atual (ou o *package* especificado por `-p`, se
fornecido) será compilado junto com todas as suas dependências. Todos os
_args_ especificados serão passados para a invocação final do compilador, e não para nenhuma das
dependências. Observe que o compilador ainda receberá incondicionalmente
argumentos como `-L`, `--extern` e `--crate-type`, e os _args_ especificados
serão simplesmente adicionados à invocação do compilador.

Consulte <https://doc.rust-lang.org/rustc/index.html> para documentação sobre flags do
rustc.

Este comando exige que apenas um alvo esteja sendo compilado quando argumentos
adicionais são fornecidos. Se mais de um alvo estiver disponível para o *package*
atual, os filtros `--lib`, `--bin`, etc. devem ser usados para selecionar qual
alvo será compilado.

Para passar flags para todos os processos do compilador iniciados pelo Cargo, use a
[variável de ambiente](../reference/environment-variables.html) `RUSTFLAGS` ou o
[valor de configuração](../reference/config.html) `build.rustflags`.

<a id="options"></a>
## OPÇÕES

<a id="package-selection"></a>
### Seleção de Packages

Por padrão, o *package* no diretório de trabalho atual é selecionado. A flag `-p`
pode ser usada para escolher um *package* diferente em um *workspace*.

<dl>

<dt class="option-term" id="option-cargo-rustc--p"><a class="option-anchor" href="#option-cargo-rustc--p"><code>-p</code> <em>spec</em></a></dt>
<dt class="option-term" id="option-cargo-rustc---package"><a class="option-anchor" href="#option-cargo-rustc---package"><code>--package</code> <em>spec</em></a></dt>
<dd class="option-desc"><p>O package a ser compilado. Veja <a href="cargo-pkgid.html">cargo-pkgid(1)</a> para o formato
SPEC.</p>
</dd>


</dl>

<a id="target-selection"></a>
### Seleção de Alvos

Quando nenhuma opção de seleção de alvos é fornecida, `cargo rustc` compilará todos os
alvos binários e de biblioteca do *package* selecionado.

Alvos binários são compilados automaticamente se houver um teste de integração ou
benchmark selecionado para compilação. Isso permite que um teste de integração
execute o binário para exercitar e testar seu comportamento.
A [variável de ambiente](../reference/environment-variables.html#environment-variables-cargo-sets-for-crates)
`CARGO_BIN_EXE_<name>` é definida quando o teste de integração é compilado e executado para que ele possa usar a
[macro `env`](https://doc.rust-lang.org/std/macro.env.html) ou a
[função `var`](https://doc.rust-lang.org/std/env/fn.var.html) para localizar o
executável.

Passar flags de seleção de alvos compilará apenas os alvos
especificados.

Observe que as flags `--bin`, `--example`, `--test` e `--bench` também
suportam padrões glob comuns do Unix, como `*`, `?` e `[]`. No entanto, para evitar que o seu
shell expanda acidentalmente os padrões glob antes que o Cargo os processe, você deve
usar aspas simples ou aspas duplas ao redor de cada padrão glob.

<dl>

<dt class="option-term" id="option-cargo-rustc---lib"><a class="option-anchor" href="#option-cargo-rustc---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>Compila a biblioteca do package.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---bin"><a class="option-anchor" href="#option-cargo-rustc---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Compila o binário especificado. Essa flag pode ser especificada várias vezes
e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---bins"><a class="option-anchor" href="#option-cargo-rustc---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>Compila todos os alvos binários.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---example"><a class="option-anchor" href="#option-cargo-rustc---example"><code>--example</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Compila o exemplo especificado. Essa flag pode ser especificada várias vezes
e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---examples"><a class="option-anchor" href="#option-cargo-rustc---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>Compila todos os alvos de exemplo.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---test"><a class="option-anchor" href="#option-cargo-rustc---test"><code>--test</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Compila o teste de integração especificado. Essa flag pode ser especificada
várias vezes e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---tests"><a class="option-anchor" href="#option-cargo-rustc---tests"><code>--tests</code></a></dt>
<dd class="option-desc"><p>Compila todos os alvos que têm a flag <code>test = true</code> definida no
manifesto. Por padrão, isso inclui a biblioteca e os binários compilados como
testes unitários, além dos testes de integração. Esteja ciente de que isso também compilará quaisquer
dependências necessárias, portanto o alvo de biblioteca pode ser compilado duas vezes (uma como
teste unitário e outra como dependência para binários, testes de integração, etc.).
Os alvos podem ser habilitados ou desabilitados definindo a flag <code>test</code> nas
configurações do manifesto para o alvo.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---bench"><a class="option-anchor" href="#option-cargo-rustc---bench"><code>--bench</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Compila o benchmark especificado. Essa flag pode ser especificada várias
vezes e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---benches"><a class="option-anchor" href="#option-cargo-rustc---benches"><code>--benches</code></a></dt>
<dd class="option-desc"><p>Compila todos os alvos que têm a flag <code>bench = true</code>
definida no manifesto. Por padrão, isso inclui a biblioteca e os binários compilados
como benchmarks, além dos alvos de benchmark. Esteja ciente de que isso também compilará quaisquer
dependências necessárias, portanto o alvo de biblioteca pode ser compilado duas vezes (uma como
benchmark e outra como dependência para binários, benchmarks, etc.).
Os alvos podem ser habilitados ou desabilitados definindo a flag <code>bench</code> nas
configurações do manifesto para o alvo.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---all-targets"><a class="option-anchor" href="#option-cargo-rustc---all-targets"><code>--all-targets</code></a></dt>
<dd class="option-desc"><p>Compila todos os alvos. Isso equivale a especificar <code>--lib --bins --tests --benches --examples</code>.</p>
</dd>


</dl>

<a id="feature-selection"></a>
### Seleção de Features

As flags de *feature* permitem controlar quais *features* estão habilitadas. Quando nenhuma
opção de *feature* é fornecida, a *feature* `default` é ativada para cada
*package* selecionado.

Consulte [a documentação de features](../reference/features.html#command-line-feature-options)
para mais detalhes.

<dl>

<dt class="option-term" id="option-cargo-rustc--F"><a class="option-anchor" href="#option-cargo-rustc--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-rustc---features"><a class="option-anchor" href="#option-cargo-rustc---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>Lista separada por espaços ou vírgulas de features a serem ativadas. Features de membros de
workspace podem ser habilitadas com a sintaxe <code>package-name/feature-name</code>. Essa flag pode
ser especificada várias vezes, o que habilita todas as features especificadas.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---all-features"><a class="option-anchor" href="#option-cargo-rustc---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>Ativa todas as features disponíveis de todos os packages selecionados.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---no-default-features"><a class="option-anchor" href="#option-cargo-rustc---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>Não ativa a feature <code>default</code> dos packages selecionados.</p>
</dd>


</dl>

<a id="compilation-options"></a>
### Opções de Compilação

<dl>

<dt class="option-term" id="option-cargo-rustc---target"><a class="option-anchor" href="#option-cargo-rustc---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>Compila para a arquitetura-alvo (<em>target</em>) especificada. A flag pode ser especificada várias vezes. O padrão é a arquitetura hospedeira (<em>host</em>). O formato geral da tupla é
<code>&lt;arch&gt;&lt;sub&gt;-&lt;vendor&gt;-&lt;sys&gt;-&lt;abi&gt;</code>.</p>
<p>Valores possíveis:</p>
<ul>
<li>Qualquer alvo suportado em <code>rustc --print target-list</code>.</li>
<li><code>"host-tuple"</code>, que será substituído internamente pelo alvo da máquina hospedeira. Isso pode ser particularmente útil se você estiver fazendo compilação cruzada (<em>cross-compiling</em>) de alguns crates e não quiser especificar a máquina hospedeira como alvo (por exemplo, um <code>xtask</code> em um projeto compartilhado no qual várias máquinas hospedeiras possam trabalhar).</li>
<li>Um caminho para uma especificação de alvo personalizada. Veja <a href="https://doc.rust-lang.org/rustc/targets/custom.html#custom-target-lookup-path">Custom Target Lookup Path</a> para mais informações.</li>
</ul>
<p>Isso também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a> <code>build.target</code>.</p>
<p>Observe que especificar essa flag faz com que o Cargo execute em um modo diferente, no qual os
artefatos do alvo são colocados em um diretório separado. Consulte a
documentação de <a href="../reference/build-cache.html">cache de build</a> para mais detalhes.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---debug"><a class="option-anchor" href="#option-cargo-rustc---debug"><code>--debug</code></a></dt>
<dd class="option-desc"><p>Compila artefatos com o perfil <code>debug</code>, que habilita informações completas de depuração por padrão.
Veja também a opção <code>--profile</code> para escolher um perfil específico pelo nome.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc--r"><a class="option-anchor" href="#option-cargo-rustc--r"><code>-r</code></a></dt>
<dt class="option-term" id="option-cargo-rustc---release"><a class="option-anchor" href="#option-cargo-rustc---release"><code>--release</code></a></dt>
<dd class="option-desc"><p>Compila artefatos otimizados com o perfil <code>release</code>.
Veja também a opção <code>--profile</code> para escolher um perfil específico pelo nome.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---profile"><a class="option-anchor" href="#option-cargo-rustc---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>Compila com o perfil fornecido.</p>
<p>O subcomando <code>rustc</code> tratará os seguintes perfis nomeados com comportamentos especiais:</p>
<ul>
<li><code>check</code> — Compila da mesma maneira que o comando <a href="cargo-check.html">cargo-check(1)</a> com
o perfil <code>dev</code>.</li>
<li><code>test</code> — Compila da mesma maneira que o comando <a href="cargo-test.html">cargo-test(1)</a>,
habilitando a compilação no modo de teste, o que habilitará testes e habilitará a opção
cfg <code>test</code>. Veja <a href="https://doc.rust-lang.org/rustc/tests/index.html">testes do
rustc</a> para mais detalhes.</li>
<li><code>bench</code> — Compila da mesma maneira que o comando <a href="cargo-bench.html">cargo-bench(1)</a>,
de forma semelhante ao perfil <code>test</code>.</li>
</ul>
<p>Veja <a href="../reference/profiles.html">a referência</a> para mais detalhes sobre perfis.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---timings"><a class="option-anchor" href="#option-cargo-rustc---timings"><code>--timings</code></a></dt>
<dd class="option-desc"><p>Exibe informações sobre quanto tempo cada compilação leva e acompanha informações
de concorrência ao longo do tempo.</p>
<p>Um arquivo <code>cargo-timing.html</code> será gravado no diretório <code>target/cargo-timings</code>
ao final do build. Um relatório adicional com um carimbo de data/hora (<em>timestamp</em>)
no nome do arquivo também é gravado caso você queira consultar uma execução anterior.
Esses relatórios são adequados apenas para consumo humano e não fornecem
dados de tempo legíveis por máquina.</p>
</dd>



<dt class="option-term" id="option-cargo-rustc---crate-type"><a class="option-anchor" href="#option-cargo-rustc---crate-type"><code>--crate-type</code> <em>crate-type</em></a></dt>
<dd class="option-desc"><p>Compila para o tipo de crate fornecido. Essa flag aceita uma lista separada por vírgulas de
1 ou mais tipos de crate, cujos valores permitidos são os mesmos do campo <code>crate-type</code>
no manifesto para configurar um alvo do Cargo. Veja o
<a href="../reference/cargo-targets.html#the-crate-type-field">campo <code>crate-type</code></a>
para os valores possíveis.</p>
<p>Se o manifesto contiver uma lista e <code>--crate-type</code> for fornecido,
o valor do argumento na linha de comando sobrescreverá o que está no manifesto.</p>
<p>Essa flag só funciona ao compilar um alvo de biblioteca (<code>lib</code>) ou de biblioteca de exemplo (<code>example</code>).</p>
</dd>


</dl>

<a id="output-options"></a>
### Opções de Saída

<dl>
<dt class="option-term" id="option-cargo-rustc---target-dir"><a class="option-anchor" href="#option-cargo-rustc---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>Diretório para todos os artefatos gerados e arquivos intermediários. Também pode ser
especificado com a variável de ambiente <code>CARGO_TARGET_DIR</code> ou com o
<a href="../reference/config.html">valor de configuração</a> <code>build.target-dir</code>.
O padrão é <code>target</code> na raiz do workspace.</p>
</dd>

</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>

<dt class="option-term" id="option-cargo-rustc--v"><a class="option-anchor" href="#option-cargo-rustc--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-rustc---verbose"><a class="option-anchor" href="#option-cargo-rustc---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada (<em>verbose</em>). Pode ser especificado duas vezes para uma saída “muito detalhada”, que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc--q"><a class="option-anchor" href="#option-cargo-rustc--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-rustc---quiet"><a class="option-anchor" href="#option-cargo-rustc---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---color"><a class="option-anchor" href="#option-cargo-rustc---color"><code>--color</code> <em>when</em></a></dt>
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


<dt class="option-term" id="option-cargo-rustc---message-format"><a class="option-anchor" href="#option-cargo-rustc---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
<dd class="option-desc"><p>O formato de saída para mensagens de diagnóstico. Pode ser especificado várias vezes
e consiste em valores separados por vírgulas. Valores válidos:</p>
<ul>
<li><code>human</code> (padrão): Exibe em um formato de texto legível por humanos. Entra em conflito com
<code>short</code> e <code>json</code>.</li>
<li><code>short</code>: Emite mensagens de texto mais curtas e legíveis por humanos. Entra em conflito com <code>human</code>
e <code>json</code>.</li>
<li><code>json</code>: Emite mensagens JSON para a saída padrão (<code>stdout</code>). Consulte
<a href="../reference/external-tools.html#json-messages">a referência</a>
para mais detalhes. Entra em conflito com <code>human</code> e <code>short</code>.</li>
<li><code>json-diagnostic-short</code>: Garante que o campo <code>rendered</code> das mensagens JSON contenha
a renderização “curta” (<em>short</em>) do rustc. Não pode ser usado com <code>human</code> ou <code>short</code>.</li>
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

<dt class="option-term" id="option-cargo-rustc---manifest-path"><a class="option-anchor" href="#option-cargo-rustc---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura o
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---ignore-rust-version"><a class="option-anchor" href="#option-cargo-rustc---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>Ignora a especificação de <code>rust-version</code> nos packages.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---locked"><a class="option-anchor" href="#option-cargo-rustc---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-rustc---offline"><a class="option-anchor" href="#option-cargo-rustc---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-rustc---frozen"><a class="option-anchor" href="#option-cargo-rustc---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar <code>--locked</code> e <code>--offline</code> juntos.</p>
</dd>



</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-rustc-+toolchain"><a class="option-anchor" href="#option-cargo-rustc-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc---config"><a class="option-anchor" href="#option-cargo-rustc---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Essa flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas na linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc--C"><a class="option-anchor" href="#option-cargo-rustc--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
aspectos como onde o Cargo procura por padrão pelo manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Essa opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C caminho/para/meu-projeto build</code>.</p>
<p>Essa opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
nightly</a> e
exige a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-rustc--h"><a class="option-anchor" href="#option-cargo-rustc--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-rustc---help"><a class="option-anchor" href="#option-cargo-rustc---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-rustc--Z"><a class="option-anchor" href="#option-cargo-rustc--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Flags instáveis (exclusivas do canal nightly) para o Cargo. Execute <code>cargo -Z help</code> para detalhes.</p>
</dd>


</dl>

<a id="miscellaneous-options"></a>
### Opções Diversas

<dl>
<dt class="option-term" id="option-cargo-rustc--j"><a class="option-anchor" href="#option-cargo-rustc--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-rustc---jobs"><a class="option-anchor" href="#option-cargo-rustc---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>Número de tarefas (<em>jobs</em>) em paralelo a serem executadas. Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>build.jobs</code>. O padrão é
o número de CPUs lógicas. Se for negativo, define o número máximo de
tarefas em paralelo como o número de CPUs lógicas mais o valor fornecido. Se
a string <code>default</code> for fornecida, redefine o valor para o padrão.
Não deve ser 0.</p>
</dd>

<dt class="option-term" id="option-cargo-rustc---keep-going"><a class="option-anchor" href="#option-cargo-rustc---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>Compila o máximo possível de crates no grafo de dependências, em vez de abortar
o build no primeiro que falhar ao compilar.</p>
<p>Por exemplo, se o package atual depender das dependências <code>fails</code> e <code>works</code>,
sendo que uma delas falha ao compilar, <code>cargo rustc -j1</code> pode ou não compilar a
que tem sucesso (dependendo de qual das duas compilações o Cargo escolheu executar
primeiro), enquanto <code>cargo rustc -j1 --keep-going</code> certamente executará ambas as
compilações, mesmo se a executada primeiro falhar.</p>
</dd>

<dt class="option-term" id="option-cargo-rustc---future-incompat-report"><a class="option-anchor" href="#option-cargo-rustc---future-incompat-report"><code>--future-incompat-report</code></a></dt>
<dd class="option-desc"><p>Exibe um relatório de incompatibilidade futura para quaisquer avisos de incompatibilidade
futura produzidos durante a execução deste comando</p>
<p>Veja <a href="cargo-report.html">cargo-report(1)</a></p>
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

1. Verificar se o seu *package* (não incluindo dependências) usa código *unsafe*:

   ```console
   cargo rustc --lib -- -D unsafe-code
   ```

2. Experimentar uma flag experimental no compilador *nightly*, como esta que imprime
   o tamanho de cada tipo:

   ```console
   cargo rustc --lib -- -Z print-type-sizes
   ```

3. Sobrescrever o campo `crate-type` no `Cargo.toml` com uma opção de linha de comando:

   ```console
   cargo rustc --lib --crate-type lib,cdylib
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-build(1)](cargo-build.html), [rustc(1)](https://doc.rust-lang.org/rustc/index.html)
