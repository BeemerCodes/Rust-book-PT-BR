# cargo-run(1)

<a id="name"></a>
## NOME

cargo-run --- Executa o *package* atual

<a id="synopsis"></a>
## SINOPSE

`cargo run` [_opções_] [`--` _args_]

<a id="description"></a>
## DESCRIÇÃO

Executa um binário ou exemplo do *package* local.

Todos os argumentos após os dois hifens (`--`) são passados para o binário a ser
executado. Se você estiver passando argumentos tanto para o Cargo quanto para o binário, os que vêm depois
de `--` vão para o binário, e os que vêm antes vão para o Cargo.

Ao contrário de [cargo-test(1)](cargo-test.html) e [cargo-bench(1)](cargo-bench.html), o `cargo run` define o
diretório de trabalho do binário executado como o diretório de trabalho atual, o mesmo
que aconteceria se ele fosse executado diretamente no shell.

<a id="options"></a>
## OPÇÕES

<a id="package-selection"></a>
### Seleção de Packages

Por padrão, o *package* no diretório de trabalho atual é selecionado. A flag `-p`
pode ser usada para escolher um *package* diferente em um *workspace*.

<dl>

<dt class="option-term" id="option-cargo-run--p"><a class="option-anchor" href="#option-cargo-run--p"><code>-p</code> <em>spec</em></a></dt>
<dt class="option-term" id="option-cargo-run---package"><a class="option-anchor" href="#option-cargo-run---package"><code>--package</code> <em>spec</em></a></dt>
<dd class="option-desc"><p>O package a ser executado. Veja <a href="cargo-pkgid.html">cargo-pkgid(1)</a> para o formato
SPEC.</p>
</dd>


</dl>

<a id="target-selection"></a>
### Seleção de Alvos

Quando nenhuma opção de seleção de alvos é fornecida, `cargo run` executará o alvo
binário. Se houver múltiplos alvos binários, você deve passar uma flag de alvo para
escolher um. Ou o campo `default-run` pode ser especificado na seção `[package]`
do `Cargo.toml` para escolher o nome do binário a ser executado por padrão.

<dl>

<dt class="option-term" id="option-cargo-run---bin"><a class="option-anchor" href="#option-cargo-run---bin"><code>--bin</code> <em>name</em></a></dt>
<dd class="option-desc"><p>Executa o binário especificado.</p>
</dd>


<dt class="option-term" id="option-cargo-run---example"><a class="option-anchor" href="#option-cargo-run---example"><code>--example</code> <em>name</em></a></dt>
<dd class="option-desc"><p>Executa o exemplo especificado.</p>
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

<dt class="option-term" id="option-cargo-run--F"><a class="option-anchor" href="#option-cargo-run--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-run---features"><a class="option-anchor" href="#option-cargo-run---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>Lista separada por espaços ou vírgulas de features a serem ativadas. Features de membros de
workspace podem ser habilitadas com a sintaxe <code>package-name/feature-name</code>. Essa flag pode
ser especificada várias vezes, o que habilita todas as features especificadas.</p>
</dd>


<dt class="option-term" id="option-cargo-run---all-features"><a class="option-anchor" href="#option-cargo-run---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>Ativa todas as features disponíveis de todos os packages selecionados.</p>
</dd>


<dt class="option-term" id="option-cargo-run---no-default-features"><a class="option-anchor" href="#option-cargo-run---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>Não ativa a feature <code>default</code> dos packages selecionados.</p>
</dd>


</dl>

<a id="compilation-options"></a>
### Opções de Compilação

<dl>

<dt class="option-term" id="option-cargo-run---target"><a class="option-anchor" href="#option-cargo-run---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>Executa para a arquitetura-alvo (<em>target</em>) especificada. O padrão é a arquitetura hospedeira (<em>host</em>). O formato geral da tupla é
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


<dt class="option-term" id="option-cargo-run---debug"><a class="option-anchor" href="#option-cargo-run---debug"><code>--debug</code></a></dt>
<dd class="option-desc"><p>Executa artefatos com o perfil <code>debug</code>, que habilita informações completas de depuração por padrão.
Veja também a opção <code>--profile</code> para escolher um perfil específico pelo nome.</p>
</dd>


<dt class="option-term" id="option-cargo-run--r"><a class="option-anchor" href="#option-cargo-run--r"><code>-r</code></a></dt>
<dt class="option-term" id="option-cargo-run---release"><a class="option-anchor" href="#option-cargo-run---release"><code>--release</code></a></dt>
<dd class="option-desc"><p>Executa artefatos otimizados com o perfil <code>release</code>.
Veja também a opção <code>--profile</code> para escolher um perfil específico pelo nome.</p>
</dd>


<dt class="option-term" id="option-cargo-run---profile"><a class="option-anchor" href="#option-cargo-run---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>Executa com o perfil fornecido.
Veja <a href="../reference/profiles.html">a referência</a> para mais detalhes sobre perfis.</p>
</dd>


<dt class="option-term" id="option-cargo-run---timings"><a class="option-anchor" href="#option-cargo-run---timings"><code>--timings</code></a></dt>
<dd class="option-desc"><p>Exibe informações sobre quanto tempo cada compilação leva e acompanha informações
de concorrência ao longo do tempo.</p>
<p>Um arquivo <code>cargo-timing.html</code> será gravado no diretório <code>target/cargo-timings</code>
ao final do build. Um relatório adicional com um carimbo de data/hora (<em>timestamp</em>)
no nome do arquivo também é gravado caso você queira consultar uma execução anterior.
Esses relatórios são adequados apenas para consumo humano e não fornecem
dados de tempo legíveis por máquina.</p>
</dd>



</dl>

<a id="output-options"></a>
### Opções de Saída

<dl>
<dt class="option-term" id="option-cargo-run---target-dir"><a class="option-anchor" href="#option-cargo-run---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>Diretório para todos os artefatos gerados e arquivos intermediários. Também pode ser
especificado com a variável de ambiente <code>CARGO_TARGET_DIR</code> ou com o
<a href="../reference/config.html">valor de configuração</a> <code>build.target-dir</code>.
O padrão é <code>target</code> na raiz do workspace.</p>
</dd>

</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>

<dt class="option-term" id="option-cargo-run--v"><a class="option-anchor" href="#option-cargo-run--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-run---verbose"><a class="option-anchor" href="#option-cargo-run---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada (<em>verbose</em>). Pode ser especificado duas vezes para uma saída “muito detalhada”, que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-run--q"><a class="option-anchor" href="#option-cargo-run--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-run---quiet"><a class="option-anchor" href="#option-cargo-run---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-run---color"><a class="option-anchor" href="#option-cargo-run---color"><code>--color</code> <em>when</em></a></dt>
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


<dt class="option-term" id="option-cargo-run---message-format"><a class="option-anchor" href="#option-cargo-run---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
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

<dt class="option-term" id="option-cargo-run---manifest-path"><a class="option-anchor" href="#option-cargo-run---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura o
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-run---ignore-rust-version"><a class="option-anchor" href="#option-cargo-run---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>Ignora a especificação de <code>rust-version</code> nos packages.</p>
</dd>


<dt class="option-term" id="option-cargo-run---locked"><a class="option-anchor" href="#option-cargo-run---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-run---offline"><a class="option-anchor" href="#option-cargo-run---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-run---frozen"><a class="option-anchor" href="#option-cargo-run---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar <code>--locked</code> e <code>--offline</code> juntos.</p>
</dd>



</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-run-+toolchain"><a class="option-anchor" href="#option-cargo-run-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-run---config"><a class="option-anchor" href="#option-cargo-run---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Essa flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas na linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-run--C"><a class="option-anchor" href="#option-cargo-run--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
aspectos como onde o Cargo procura por padrão pelo manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Essa opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C caminho/para/meu-projeto build</code>.</p>
<p>Essa opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
nightly</a> e
exige a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-run--h"><a class="option-anchor" href="#option-cargo-run--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-run---help"><a class="option-anchor" href="#option-cargo-run---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-run--Z"><a class="option-anchor" href="#option-cargo-run--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Flags instáveis (exclusivas do canal nightly) para o Cargo. Execute <code>cargo -Z help</code> para detalhes.</p>
</dd>


</dl>

<a id="miscellaneous-options"></a>
### Opções Diversas

<dl>
<dt class="option-term" id="option-cargo-run--j"><a class="option-anchor" href="#option-cargo-run--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-run---jobs"><a class="option-anchor" href="#option-cargo-run---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>Número de tarefas (<em>jobs</em>) em paralelo a serem executadas. Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>build.jobs</code>. O padrão é
o número de CPUs lógicas. Se for negativo, define o número máximo de
tarefas em paralelo como o número de CPUs lógicas mais o valor fornecido. Se
a string <code>default</code> for fornecida, redefine o valor para o padrão.
Não deve ser 0.</p>
</dd>

<dt class="option-term" id="option-cargo-run---keep-going"><a class="option-anchor" href="#option-cargo-run---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>Compila o máximo possível de crates no grafo de dependências, em vez de abortar
o build no primeiro que falhar ao compilar.</p>
<p>Por exemplo, se o package atual depender das dependências <code>fails</code> e <code>works</code>,
sendo que uma delas falha ao compilar, <code>cargo run -j1</code> pode ou não compilar a
que tem sucesso (dependendo de qual das duas compilações o Cargo escolheu executar
primeiro), enquanto <code>cargo run -j1 --keep-going</code> certamente executará ambas as
compilações, mesmo se a executada primeiro falhar.</p>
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

1. Compilar o *package* local e executar seu alvo principal (assumindo apenas um binário):

   ```console
   cargo run
   ```

2. Executar um exemplo com argumentos extras:

   ```console
   cargo run --example exname -- --exoption exarg1 exarg2
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-build(1)](cargo-build.html)
