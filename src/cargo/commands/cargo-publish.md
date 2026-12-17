# cargo-publish(1)

<a id="name"></a>
## NOME

cargo-publish --- Envia um *package* para o *registry*

<a id="synopsis"></a>
## SINOPSE

`cargo publish` [_opções_]

<a id="description"></a>
## DESCRIÇÃO

Este comando criará um arquivo `.crate` compactado e distribuível com o
código-fonte do *package* no diretório atual e o enviará para um
*registry*. O *registry* padrão é <https://crates.io>. Isso executa as
seguintes etapas:

1. Executa algumas verificações, incluindo:
   - Verifica a chave `package.publish` no manifesto quanto a restrições sobre
     para quais *registries* você tem permissão para publicar.
2. Cria um arquivo `.crate` seguindo as etapas em [cargo-package(1)](cargo-package.html).
3. Envia o *crate* para o *registry*. O servidor executará verificações
   adicionais no *crate*.
4. O cliente fará *polling* aguardando o *package* aparecer no índice,
   e pode atingir o tempo limite (*timeout*). Nesse caso, você precisará verificar a conclusão
   manualmente. Esse *timeout* não afeta o envio.

Este comando exige que você esteja autenticado usando [cargo-login(1)](cargo-login.html)
ou variáveis de ambiente dos campos de configuração [`registry.token`](../reference/config.html#registrytoken)
e [`registries.<name>.token`](../reference/config.html#registriesnametoken).

Veja [a referência](../reference/publishing.html) para mais detalhes sobre
empacotamento e publicação.

<a id="options"></a>
## OPÇÕES

<a id="publish-options"></a>
### Opções de Publicação

<dl>

<dt class="option-term" id="option-cargo-publish---dry-run"><a class="option-anchor" href="#option-cargo-publish---dry-run"><code>--dry-run</code></a></dt>
<dd class="option-desc"><p>Executa todas as verificações sem fazer o envio.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---no-verify"><a class="option-anchor" href="#option-cargo-publish---no-verify"><code>--no-verify</code></a></dt>
<dd class="option-desc"><p>Não verifica o conteúdo compilando-o.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---allow-dirty"><a class="option-anchor" href="#option-cargo-publish---allow-dirty"><code>--allow-dirty</code></a></dt>
<dd class="option-desc"><p>Permite que diretórios de trabalho com alterações no VCS não confirmadas (<em>uncommitted</em>) sejam empacotados.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---index"><a class="option-anchor" href="#option-cargo-publish---index"><code>--index</code> <em>index</em></a></dt>
<dd class="option-desc"><p>A URL do índice do <em>registry</em> a ser usado.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---registry"><a class="option-anchor" href="#option-cargo-publish---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>Nome do <em>registry</em> no qual publicar. Os nomes de <em>registries</em> são definidos nos <a href="../reference/config.html">arquivos
de configuração do Cargo</a>. Se não for especificado e houver um campo
<a href="../reference/manifest.html#the-publish-field"><code>package.publish</code></a> no
<code>Cargo.toml</code> com um único <em>registry</em>, ele publicará nesse <em>registry</em>.
Caso contrário, usará o <em>registry</em> padrão, definido pela chave de configuração
<a href="../reference/config.html#registrydefault"><code>registry.default</code></a>,
que tem como padrão <code>crates-io</code>.</p>
</dd>


</dl>

<a id="package-selection"></a>
### Seleção de Packages

Por padrão, quando nenhuma opção de seleção de *package* é informada, os *packages* selecionados
dependem do arquivo de manifesto selecionado (com base no diretório de trabalho atual se
`--manifest-path` não for informado). Se o manifesto for a raiz de um *workspace*, então
os membros padrão do *workspace* são selecionados; caso contrário, apenas o *package* definido
pelo manifesto será selecionado.

Os membros padrão de um *workspace* podem ser definidos explicitamente com a chave
`workspace.default-members` no manifesto raiz. Se isso não estiver definido, um
*workspace* virtual incluirá todos os membros do *workspace* (equivalente a passar
`--workspace`), e um *workspace* não virtual incluirá apenas o próprio *crate* raiz.

<dl>

<dt class="option-term" id="option-cargo-publish--p"><a class="option-anchor" href="#option-cargo-publish--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-publish---package"><a class="option-anchor" href="#option-cargo-publish---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>Publica apenas os <em>packages</em> especificados. Veja <a href="cargo-pkgid.html">cargo-pkgid(1)</a> para o
formato de SPEC. Esta flag pode ser especificada várias vezes e suporta padrões glob comuns do Unix,
como <code>*</code>, <code>?</code> e <code>[]</code>. No entanto, para evitar que seu shell
expanda acidentalmente padrões glob antes que o Cargo os manipule, você deve usar aspas simples ou
aspas duplas ao redor de cada padrão.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---workspace"><a class="option-anchor" href="#option-cargo-publish---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>Publica todos os membros do <em>workspace</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---all"><a class="option-anchor" href="#option-cargo-publish---all"><code>--all</code></a></dt>
<dd class="option-desc"><p>Apelido obsoleto (<em>deprecated</em>) para <code>--workspace</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---exclude"><a class="option-anchor" href="#option-cargo-publish---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
<dd class="option-desc"><p>Exclui os <em>packages</em> especificados. Deve ser usado em conjunto com a
flag <code>--workspace</code>. Esta flag pode ser especificada várias vezes e suporta
padrões glob comuns do Unix, como <code>*</code>, <code>?</code> e <code>[]</code>. No entanto, para evitar que seu shell
expanda acidentalmente padrões glob antes que o Cargo os manipule, você deve usar
aspas simples ou aspas duplas ao redor de cada padrão.</p>
</dd>


</dl>

<a id="compilation-options"></a>
### Opções de Compilação

<dl>

<dt class="option-term" id="option-cargo-publish---target"><a class="option-anchor" href="#option-cargo-publish---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>Publica para a arquitetura-alvo (<em>target</em>) especificada. A flag pode ser especificada várias vezes. O padrão é a arquitetura do hospedeiro (<em>host</em>). O formato geral da tupla é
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


<dt class="option-term" id="option-cargo-publish---target-dir"><a class="option-anchor" href="#option-cargo-publish---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>Diretório para todos os artefatos gerados e arquivos intermediários. Também pode ser
especificado com a variável de ambiente <code>CARGO_TARGET_DIR</code> ou o
<a href="../reference/config.html">valor de configuração</a> <code>build.target-dir</code>.
O padrão é <code>target</code> na raiz do <em>workspace</em>.</p>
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

<dt class="option-term" id="option-cargo-publish--F"><a class="option-anchor" href="#option-cargo-publish--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-publish---features"><a class="option-anchor" href="#option-cargo-publish---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>Lista de <em>features</em> separadas por espaço ou vírgula a serem ativadas. <em>Features</em> de membros do
<em>workspace</em> podem ser habilitadas com a sintaxe <code>package-name/feature-name</code>. Esta flag pode
ser especificada várias vezes, o que habilita todas as <em>features</em> especificadas.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---all-features"><a class="option-anchor" href="#option-cargo-publish---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>Ativa todas as <em>features</em> disponíveis de todos os <em>packages</em> selecionados.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---no-default-features"><a class="option-anchor" href="#option-cargo-publish---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>Não ativa a <em>feature</em> <code>default</code> dos <em>packages</em> selecionados.</p>
</dd>


</dl>

<a id="manifest-options"></a>
### Opções de Manifesto

<dl>

<dt class="option-term" id="option-cargo-publish---manifest-path"><a class="option-anchor" href="#option-cargo-publish---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura o
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---locked"><a class="option-anchor" href="#option-cargo-publish---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-publish---offline"><a class="option-anchor" href="#option-cargo-publish---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-publish---frozen"><a class="option-anchor" href="#option-cargo-publish---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar tanto <code>--locked</code> quanto <code>--offline</code>.</p>
</dd>



</dl>

<a id="miscellaneous-options"></a>
### Opções Diversas

<dl>
<dt class="option-term" id="option-cargo-publish--j"><a class="option-anchor" href="#option-cargo-publish--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-publish---jobs"><a class="option-anchor" href="#option-cargo-publish---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>Número de tarefas (<em>jobs</em>) paralelas a serem executadas. Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>build.jobs</code>. O padrão é
o número de CPUs lógicas. Se for negativo, define o número máximo de
tarefas paralelas como o número de CPUs lógicas somado ao valor fornecido. Se
uma string <code>default</code> for fornecida, redefine o valor para o padrão.
Não deve ser 0.</p>
</dd>

<dt class="option-term" id="option-cargo-publish---keep-going"><a class="option-anchor" href="#option-cargo-publish---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>Compila o maior número possível de <em>crates</em> no grafo de dependências, em vez de abortar
a compilação no primeiro que falhar.</p>
<p>Por exemplo, se o <em>package</em> atual depender das dependências <code>fails</code> e <code>works</code>,
uma das quais falha ao compilar, <code>cargo publish -j1</code> pode ou não compilar a
que tem sucesso (dependendo de qual das duas compilações o Cargo escolheu executar
primeiro), enquanto <code>cargo publish -j1 --keep-going</code> definitivamente executaria ambas as
compilações, mesmo se a que foi executada primeiro falhar.</p>
</dd>

</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>
<dt class="option-term" id="option-cargo-publish--v"><a class="option-anchor" href="#option-cargo-publish--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-publish---verbose"><a class="option-anchor" href="#option-cargo-publish---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada” (<em>very verbose</em>), que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-publish--q"><a class="option-anchor" href="#option-cargo-publish--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-publish---quiet"><a class="option-anchor" href="#option-cargo-publish---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---color"><a class="option-anchor" href="#option-cargo-publish---color"><code>--color</code> <em>when</em></a></dt>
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

</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-publish-+toolchain"><a class="option-anchor" href="#option-cargo-publish-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o <code>rustup</code> e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de <em>toolchain</em> do <code>rustup</code> (como
<code>+stable</code> ou <code>+nightly</code>).
Veja a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de <em>toolchain</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-publish---config"><a class="option-anchor" href="#option-cargo-publish---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Veja a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas pela linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-publish--C"><a class="option-anchor" href="#option-cargo-publish--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
coisas como onde o Cargo procura por padrão o manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-publish--h"><a class="option-anchor" href="#option-cargo-publish--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-publish---help"><a class="option-anchor" href="#option-cargo-publish---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-publish--Z"><a class="option-anchor" href="#option-cargo-publish--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. Publica o *package* atual:

   ```console
   cargo publish
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-package(1)](cargo-package.html), [cargo-login(1)](cargo-login.html)
