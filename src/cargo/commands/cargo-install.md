# cargo-install(1)

<a id="name"></a>
## NOME

cargo-install --- Compila e instala um binário Rust

<a id="synopsis"></a>
## SINOPSE

`cargo install` [_opções_] _crate_[@_versão_]...\
`cargo install` [_opções_] `--path` _caminho_\
`cargo install` [_opções_] `--git` _url_ [_crate_...]\
`cargo install` [_opções_] `--list`

<a id="description"></a>
## DESCRIÇÃO

Este comando gerencia o conjunto local de *crates* binários instalados pelo Cargo. Somente
*packages* que possuem alvos (*targets*) executáveis `[[bin]]` ou `[[example]]` podem ser
instalados, e todos os executáveis são instalados na pasta `bin` da raiz de instalação.
Por padrão, apenas binários são instalados, não exemplos.

A raiz de instalação é determinada, em ordem de precedência:

- opção `--root`
- variável de ambiente `CARGO_INSTALL_ROOT`
- [valor de configuração](../reference/config.html) `install.root` do Cargo
- variável de ambiente `CARGO_HOME`
- `$HOME/.cargo`

Existem várias fontes a partir das quais um *crate* pode ser instalado. O local de origem
padrão é o crates.io, mas as flags `--git`, `--path` e `--registry` podem alterar essa fonte.
Se a fonte contiver mais de um *package* (como o crates.io ou um repositório git com múltiplos *crates*),
o argumento _crate_ é obrigatório para indicar qual *crate* deve ser instalado.

*Crates* do crates.io podem opcionalmente especificar a versão que desejam instalar por meio das
flags `--version`, e de forma semelhante *packages* de repositórios git podem opcionalmente
especificar o branch, a tag ou a revisão que deve ser instalada. Se um *crate* tiver múltiplos
binários, o argumento `--bin` pode instalar seletivamente apenas um deles e, se você preferir
instalar exemplos, o argumento `--example` também pode ser usado.

Se o *package* já estiver instalado, o Cargo o reinstalará caso a versão instalada não pareça
estar atualizada. Se qualquer um dos seguintes valores mudar, o Cargo reinstalará o *package*:

- A versão e a fonte do *package*.
- O conjunto de nomes de binários instalados.
- As *features* escolhidas.
- O perfil (*profile*) (`--profile`).
- O alvo (*target*) (`--target`).

Instalar com `--path` sempre compilará e instalará, a menos que existam binários
conflitantes de outro *package*. A flag `--force` pode ser usada para forçar o Cargo
a sempre reinstalar o *package*.

Se a fonte for o crates.io ou `--git`, por padrão o *crate* será compilado em um diretório
*target* temporário. Para evitar isso, o diretório *target* pode ser especificado definindo a
variável de ambiente `CARGO_TARGET_DIR` para um caminho. Em particular, isso pode ser útil
para armazenar artefatos de build em cache em sistemas de integração contínua.

<a id="dealing-with-the-lockfile"></a>
### Lidando com o Lockfile

Por padrão, o Cargo usa o arquivo `Cargo.lock` incluído com o *package*, se ele estiver
disponível. Isso garante que o executável instalado use as versões de dependências selecionadas
quando o *package* foi publicado. Se nenhum *lockfile* estiver disponível, incluindo para
*packages* publicados com versões do Cargo anteriores à 1.37, o Cargo resolve as dependências
normalmente.

A flag `--locked` atualmente não altera a resolução de dependências para `cargo install`.
Se nenhum `Cargo.lock` estiver disponível, usar `--locked` emite um aviso.

<a id="configuration-discovery"></a>
### Descoberta de Configuração

Este comando opera em nível de sistema ou usuário, não em nível de projeto.
Isso significa que a [descoberta de configuração] local é ignorada.
Em vez disso, a descoberta de configuração começa em `$CARGO_HOME/config.toml`.
Se o *package* for instalado com `--path $PATH`, a configuração local será usada,
iniciando a descoberta em `$PATH/.cargo/config.toml`.

[descoberta de configuração]: ../reference/config.html#hierarchical-structure

<a id="options"></a>
## OPÇÕES

<a id="install-options"></a>
### Opções de Instalação

<dl>

<dt class="option-term" id="option-cargo-install---vers"><a class="option-anchor" href="#option-cargo-install---vers"><code>--vers</code> <em>version</em></a></dt>
<dt class="option-term" id="option-cargo-install---version"><a class="option-anchor" href="#option-cargo-install---version"><code>--version</code> <em>version</em></a></dt>
<dd class="option-desc"><p>Especifica uma versão para instalar. Pode ser um <a href="../reference/specifying-dependencies.html">requisito de versão</a>,
como <code>~1.2</code>, para fazer com que o Cargo selecione a versão mais recente dentro
do requisito informado. Se a versão não tiver um operador de requisito (como <code>^</code> ou <code>~</code>),
ela deve estar no formato <em>MAJOR.MINOR.PATCH</em> e instalará exatamente essa versão;
ela <em>não</em> é tratada como um requisito circunflexo (<em>caret</em>) como acontece com dependências do Cargo.</p>
</dd>


<dt class="option-term" id="option-cargo-install---git"><a class="option-anchor" href="#option-cargo-install---git"><code>--git</code> <em>url</em></a></dt>
<dd class="option-desc"><p>URL Git da qual instalar o <em>crate</em> especificado.</p>
</dd>


<dt class="option-term" id="option-cargo-install---branch"><a class="option-anchor" href="#option-cargo-install---branch"><code>--branch</code> <em>branch</em></a></dt>
<dd class="option-desc"><p>Branch a ser usado ao instalar a partir do git.</p>
</dd>


<dt class="option-term" id="option-cargo-install---tag"><a class="option-anchor" href="#option-cargo-install---tag"><code>--tag</code> <em>tag</em></a></dt>
<dd class="option-desc"><p>Tag a ser usada ao instalar a partir do git.</p>
</dd>


<dt class="option-term" id="option-cargo-install---rev"><a class="option-anchor" href="#option-cargo-install---rev"><code>--rev</code> <em>sha</em></a></dt>
<dd class="option-desc"><p>Commit específico a ser usado ao instalar a partir do git.</p>
</dd>


<dt class="option-term" id="option-cargo-install---path"><a class="option-anchor" href="#option-cargo-install---path"><code>--path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho no sistema de arquivos para o <em>crate</em> local a partir do qual instalar.</p>
</dd>


<dt class="option-term" id="option-cargo-install---list"><a class="option-anchor" href="#option-cargo-install---list"><code>--list</code></a></dt>
<dd class="option-desc"><p>Lista todos os <em>packages</em> instalados e suas versões.</p>
</dd>


<dt class="option-term" id="option-cargo-install--n"><a class="option-anchor" href="#option-cargo-install--n"><code>-n</code></a></dt>
<dt class="option-term" id="option-cargo-install---dry-run"><a class="option-anchor" href="#option-cargo-install---dry-run"><code>--dry-run</code></a></dt>
<dd class="option-desc"><p>(instável) Executa todas as verificações sem instalar.</p>
</dd>


<dt class="option-term" id="option-cargo-install--f"><a class="option-anchor" href="#option-cargo-install--f"><code>-f</code></a></dt>
<dt class="option-term" id="option-cargo-install---force"><a class="option-anchor" href="#option-cargo-install---force"><code>--force</code></a></dt>
<dd class="option-desc"><p>Força a sobrescrita de <em>crates</em> ou binários existentes. Isso pode ser usado se um <em>package</em>
tiver instalado um binário com o mesmo nome que outro <em>package</em>. Isso também é
útil se algo tiver mudado no sistema com o qual você queira recompilar,
como uma versão mais recente do <code>rustc</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-install---no-track"><a class="option-anchor" href="#option-cargo-install---no-track"><code>--no-track</code></a></dt>
<dd class="option-desc"><p>Por padrão, o Cargo mantém o controle dos <em>packages</em> instalados com um arquivo de metadados
armazenado no diretório raiz de instalação. Esta flag diz ao Cargo para não usar nem
criar esse arquivo. Com esta flag, o Cargo se recusará a sobrescrever quaisquer arquivos
existentes, a menos que a flag <code>--force</code> seja usada. Isso também desabilita a capacidade
do Cargo de proteger contra múltiplas invocações simultâneas do Cargo instalando ao
mesmo tempo.</p>
</dd>


<dt class="option-term" id="option-cargo-install---bin"><a class="option-anchor" href="#option-cargo-install---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Instala apenas o binário especificado.</p>
</dd>


<dt class="option-term" id="option-cargo-install---bins"><a class="option-anchor" href="#option-cargo-install---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>Instala todos os binários. Este é o comportamento padrão.</p>
</dd>


<dt class="option-term" id="option-cargo-install---example"><a class="option-anchor" href="#option-cargo-install---example"><code>--example</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Instala apenas o exemplo especificado.</p>
</dd>


<dt class="option-term" id="option-cargo-install---examples"><a class="option-anchor" href="#option-cargo-install---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>Instala todos os exemplos.</p>
</dd>


<dt class="option-term" id="option-cargo-install---root"><a class="option-anchor" href="#option-cargo-install---root"><code>--root</code> <em>dir</em></a></dt>
<dd class="option-desc"><p>Diretório no qual instalar os <em>packages</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-install---registry"><a class="option-anchor" href="#option-cargo-install---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>Nome do <em>registry</em> a ser usado. Os nomes de <em>registries</em> são definidos nos <a href="../reference/config.html">arquivos
de configuração do Cargo</a>. Se não for especificado, é usado o <em>registry</em> padrão,
que é definido pela chave de configuração <code>registry.default</code>, cujo valor padrão é
<code>crates-io</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-install---index"><a class="option-anchor" href="#option-cargo-install---index"><code>--index</code> <em>index</em></a></dt>
<dd class="option-desc"><p>A URL do índice do <em>registry</em> a ser usado.</p>
</dd>


</dl>

<a id="feature-selection"></a>
### Seleção de Features

As flags de *feature* permitem controlar quais *features* são habilitadas. Quando nenhuma
opção de *feature* é informada, a *feature* `default` é ativada para cada
*package* selecionado.

Veja [a documentação de features](../reference/features.html#command-line-feature-options)
para mais detalhes.

<dl>

<dt class="option-term" id="option-cargo-install--F"><a class="option-anchor" href="#option-cargo-install--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-install---features"><a class="option-anchor" href="#option-cargo-install---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>Lista de <em>features</em> separadas por espaço ou vírgula a serem ativadas. <em>Features</em> de membros do
<em>workspace</em> podem ser habilitadas com a sintaxe <code>package-name/feature-name</code>. Esta flag pode
ser especificada várias vezes, o que habilita todas as <em>features</em> especificadas.</p>
</dd>


<dt class="option-term" id="option-cargo-install---all-features"><a class="option-anchor" href="#option-cargo-install---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>Ativa todas as <em>features</em> disponíveis de todos os <em>packages</em> selecionados.</p>
</dd>


<dt class="option-term" id="option-cargo-install---no-default-features"><a class="option-anchor" href="#option-cargo-install---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>Não ativa a <em>feature</em> <code>default</code> dos <em>packages</em> selecionados.</p>
</dd>


</dl>

<a id="compilation-options"></a>
### Opções de Compilação

<dl>

<dt class="option-term" id="option-cargo-install---target"><a class="option-anchor" href="#option-cargo-install---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>Instala para a arquitetura-alvo (<em>target</em>) especificada. O padrão é a arquitetura do hospedeiro (<em>host</em>). O formato geral da tupla é
<code>&lt;arch&gt;&lt;sub&gt;-&lt;vendor&gt;-&lt;sys&gt;-&lt;abi&gt;</code>.</p>
<p>Valores possíveis:</p>
<ul>
<li>Qualquer alvo (<em>target</em>) suportado em <code>rustc --print target-list</code>.</li>
<li><code>"host-tuple"</code>, que será substituído internamente pelo alvo do hospedeiro. Isso pode ser especialmente útil se você estiver fazendo compilação cruzada de alguns <em>crates</em> e não quiser especificar a máquina hospedeira como um alvo (por exemplo, um <code>xtask</code> em um projeto compartilhado no qual várias máquinas hospedeiras trabalham).</li>
<li>Um caminho para uma especificação de alvo personalizada. Veja <a href="https://doc.rust-lang.org/rustc/targets/custom.html#custom-target-lookup-path">Custom Target Lookup Path</a> para mais informações.</li>
</ul>
<p>Isso também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a> <code>build.target</code>.</p>
<p>Note que especificar esta flag faz o Cargo executar em um modo diferente, no qual os
artefatos do alvo são colocados em um diretório separado. Veja a
documentação do <a href="../reference/build-cache.html">cache de build</a> para mais detalhes.</p>
</dd>


<dt class="option-term" id="option-cargo-install---target-dir"><a class="option-anchor" href="#option-cargo-install---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>Diretório para todos os artefatos gerados e arquivos intermediários. Também pode ser
especificado com a variável de ambiente <code>CARGO_TARGET_DIR</code> ou o
<a href="../reference/config.html">valor de configuração</a> <code>build.target-dir</code>.
O padrão é uma nova pasta temporária localizada no
diretório temporário da plataforma.</p>
<p>Ao usar <code>--path</code>, por padrão será usado o diretório <code>target</code> no <em>workspace</em>
do <em>crate</em> local, a menos que <code>--target-dir</code>
seja especificado.</p>
</dd>


<dt class="option-term" id="option-cargo-install---debug"><a class="option-anchor" href="#option-cargo-install---debug"><code>--debug</code></a></dt>
<dd class="option-desc"><p>Compila com o perfil (<em>profile</em>) <code>debug</code> em vez do perfil <code>release</code>.
Veja também a opção <code>--profile</code> para escolher um perfil específico pelo nome.</p>
</dd>


<dt class="option-term" id="option-cargo-install---profile"><a class="option-anchor" href="#option-cargo-install---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>Instala com o perfil (<em>profile</em>) informado.
Veja <a href="../reference/profiles.html">a referência</a> para mais detalhes sobre perfis.</p>
</dd>


<dt class="option-term" id="option-cargo-install---timings"><a class="option-anchor" href="#option-cargo-install---timings"><code>--timings</code></a></dt>
<dd class="option-desc"><p>Exibe informações sobre quanto tempo cada compilação leva e rastreia informações
de concorrência ao longo do tempo.</p>
<p>Um arquivo <code>cargo-timing.html</code> será gravado no diretório <code>target/cargo-timings</code>
ao final do build. Um relatório adicional com um carimbo de data/hora (<em>timestamp</em>)
no nome do arquivo também é gravado caso você queira consultar uma execução anterior.
Esses relatórios são adequados apenas para leitura humana e não fornecem
dados de tempo legíveis por máquina.</p>
</dd>



</dl>

<a id="manifest-options"></a>
### Opções de Manifesto

<dl>
<dt class="option-term" id="option-cargo-install---ignore-rust-version"><a class="option-anchor" href="#option-cargo-install---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>Ignora a especificação <code>rust-version</code> nos <em>packages</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-install---locked"><a class="option-anchor" href="#option-cargo-install---locked"><code>--locked</code></a></dt>
<dd class="option-desc"><p>Garante que exatamente as mesmas dependências e versões sejam usadas em relação a quando o
arquivo <code>Cargo.lock</code> existente foi gerado originalmente. O Cargo sairá com um
erro quando qualquer um dos seguintes cenários ocorrer:</p>
<ul>
<li>O <em>lockfile</em> estiver ausente.</li>
<li>O Cargo tentar alterar o <em>lockfile</em> devido a uma resolução de dependências diferente.</li>
</ul>
<p>Pode ser usado em ambientes onde builds determinísticos são desejados,
como em pipelines de CI.</p>
</dd>


<dt class="option-term" id="option-cargo-install---offline"><a class="option-anchor" href="#option-cargo-install---offline"><code>--offline</code></a></dt>
<dd class="option-desc"><p>Impede que o Cargo acesse a rede por qualquer motivo. Sem esta
flag, o Cargo parará com um erro se precisar acessar a rede e
a rede não estiver disponível. Com esta flag, o Cargo tentará
prosseguir sem a rede, se possível.</p>
<p>Tenha em mente que isso pode resultar em uma resolução de dependências diferente do modo
online. O Cargo restringirá a si mesmo aos <em>crates</em> que já estão baixados localmente, mesmo
que possa haver uma versão mais recente conforme indicado na cópia local do índice.
Veja o comando <a href="cargo-fetch.html">cargo-fetch(1)</a> para baixar dependências antes de ficar
offline.</p>
<p>Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a> <code>net.offline</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-install---frozen"><a class="option-anchor" href="#option-cargo-install---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar tanto <code>--locked</code> quanto <code>--offline</code>.</p>
</dd>

</dl>

<a id="miscellaneous-options"></a>
### Opções Diversas

<dl>
<dt class="option-term" id="option-cargo-install--j"><a class="option-anchor" href="#option-cargo-install--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-install---jobs"><a class="option-anchor" href="#option-cargo-install---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>Número de tarefas (<em>jobs</em>) paralelas a serem executadas. Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>build.jobs</code>. O padrão é
o número de CPUs lógicas. Se for negativo, define o número máximo de
tarefas paralelas como o número de CPUs lógicas somado ao valor fornecido. Se
uma string <code>default</code> for fornecida, redefine o valor para o padrão.
Não deve ser 0.</p>
</dd>

<dt class="option-term" id="option-cargo-install---keep-going"><a class="option-anchor" href="#option-cargo-install---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>Compila o maior número possível de <em>crates</em> no grafo de dependências, em vez de abortar
a compilação no primeiro que falhar.</p>
<p>Por exemplo, se o <em>package</em> atual depender das dependências <code>fails</code> e <code>works</code>,
uma das quais falha ao compilar, <code>cargo install -j1</code> pode ou não compilar a
que tem sucesso (dependendo de qual das duas compilações o Cargo escolheu executar
primeiro), enquanto <code>cargo install -j1 --keep-going</code> definitivamente executaria ambas as
compilações, mesmo se a que foi executada primeiro falhar.</p>
</dd>

</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>
<dt class="option-term" id="option-cargo-install--v"><a class="option-anchor" href="#option-cargo-install--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-install---verbose"><a class="option-anchor" href="#option-cargo-install---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada” (<em>very verbose</em>), que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-install--q"><a class="option-anchor" href="#option-cargo-install--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-install---quiet"><a class="option-anchor" href="#option-cargo-install---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-install---color"><a class="option-anchor" href="#option-cargo-install---color"><code>--color</code> <em>when</em></a></dt>
<dd class="option-desc"><p>Controla quando a saída colorida é usada. Valores válidos:</p>
<ul>
<li><code>auto</code> (padrão): Detecta automaticamente se há suporte a cores no
terminal.</li>
<li><code>always</code>: Sempre exibe cores.</li>
<li><code>never</code>: Nunca exibe cores.</li>
</ul>
<p>Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.color</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-install---message-format"><a class="option-anchor" href="#option-cargo-install---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
<dd class="option-desc"><p>O formato de saída para mensagens de diagnóstico. Pode ser especificado várias vezes
e consiste em valores separados por vírgula. Valores válidos:</p>
<ul>
<li><code>human</code> (padrão): Exibe em formato de texto legível por humanos. Entra em conflito com
<code>short</code> e <code>json</code>.</li>
<li><code>short</code>: Emite mensagens de texto mais curtas e legíveis por humanos. Entra em conflito com <code>human</code>
e <code>json</code>.</li>
<li><code>json</code>: Emite mensagens JSON na saída padrão (<code>stdout</code>). Veja
<a href="../reference/external-tools.html#json-messages">a referência</a>
para mais detalhes. Entra em conflito com <code>human</code> e <code>short</code>.</li>
<li><code>json-diagnostic-short</code>: Garante que o campo <code>rendered</code> das mensagens JSON contenha
a renderização “curta” (<em>short</em>) do <code>rustc</code>. Não pode ser usado com <code>human</code> ou <code>short</code>.</li>
<li><code>json-diagnostic-rendered-ansi</code>: Garante que o campo <code>rendered</code> das mensagens JSON
contenha códigos de cor ANSI embutidos para respeitar o esquema de cores padrão do
<code>rustc</code>. Não pode ser usado com <code>human</code> ou <code>short</code>.</li>
<li><code>json-render-diagnostics</code>: Instrui o Cargo a não incluir diagnósticos do <code>rustc</code>
nas mensagens JSON impressas; em vez disso, o próprio Cargo renderiza os diagnósticos
JSON vindos do <code>rustc</code>. Os próprios diagnósticos JSON do Cargo e outros
vindos do <code>rustc</code> ainda são emitidos. Não pode ser usado com <code>human</code> ou <code>short</code>.</li>
</ul>
</dd>


</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-install-+toolchain"><a class="option-anchor" href="#option-cargo-install-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o <code>rustup</code> e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de <em>toolchain</em> do <code>rustup</code> (como
<code>+stable</code> ou <code>+nightly</code>).
Veja a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de <em>toolchain</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-install---config"><a class="option-anchor" href="#option-cargo-install---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Veja a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas pela linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-install--C"><a class="option-anchor" href="#option-cargo-install--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
coisas como onde o Cargo procura por padrão o manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-install--h"><a class="option-anchor" href="#option-cargo-install--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-install---help"><a class="option-anchor" href="#option-cargo-install---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-install--Z"><a class="option-anchor" href="#option-cargo-install--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Flags instáveis (exclusivas do canal <em>nightly</em>) para o Cargo. Execute <code>cargo -Z help</code> para detalhes.</p>
</dd>


</dl>

<a id="environment"></a>
## AMBIENTE

Veja [a referência](../reference/environment-variables.html) para
detalhes sobre as variáveis de ambiente que o Cargo lê.

<a id="exit-status"></a>
## STATUS DE SAÍDA

* `0`: O Cargo foi concluído com sucesso.
* `101`: O Cargo falhou ao concluir a operação.

<a id="examples"></a>
## EXEMPLOS

1. Instala ou atualiza um *package* a partir do crates.io:

   ```console
   cargo install ripgrep
   ```

2. Instala ou reinstala o *package* no diretório atual:

   ```console
   cargo install --path .
   ```

3. Exibe a lista de *packages* instalados:

   ```console
   cargo install --list
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-uninstall(1)](cargo-uninstall.html), [cargo-search(1)](cargo-search.html), [cargo-publish(1)](cargo-publish.html)
