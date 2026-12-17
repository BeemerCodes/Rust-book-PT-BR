# cargo-package(1)

<a id="name"></a>
## NOME

cargo-package --- Monta o *package* local em um arquivo compactado distribuível

<a id="synopsis"></a>
## SINOPSE

`cargo package` [_opções_]

<a id="description"></a>
## DESCRIÇÃO

Este comando criará um arquivo `.crate` compactado e distribuível com o
código-fonte do *package* no diretório atual. O arquivo resultante será
armazenado no diretório `target/package`. Isso executa as seguintes etapas:

1. Carrega e verifica o *workspace* atual, realizando algumas verificações básicas.
    - Dependências de caminho (*path dependencies*) não são permitidas, a menos que tenham uma chave `version`. O Cargo
      ignorará a chave `path` para dependências em *packages* publicados.
      `dev-dependencies` não têm essa restrição.
2. Cria o arquivo `.crate` compactado.
    - O arquivo `Cargo.toml` original é reescrito e normalizado.
    - As seções `[patch]`, `[replace]` e `[workspace]` são removidas do
      manifesto.
    - `Cargo.lock` é sempre incluído. Quando estiver ausente, um novo *lockfile* será
      gerado, a menos que a flag `--exclude-lockfile` seja usada. O [cargo-install(1)](cargo-install.html)
      usará o *lockfile* empacotado se a flag `--locked` for usada.
    - Um arquivo `.cargo_vcs_info.json` é incluído contendo informações
      sobre o hash de checkout atual do VCS, se disponível, bem como uma flag indicando se a
      árvore de trabalho está suja (*dirty*).
    - Links simbólicos (*symlinks*) são convertidos nos arquivos de destino (achatados).
    - Arquivos e diretórios são incluídos ou excluídos com base nas regras mencionadas nos
      [campos `[include]` e `[exclude]`](../reference/manifest.html#the-exclude-and-include-fields).

3. Extrai o arquivo `.crate` e o compila para verificar se é compilável.
    - Isso recompilará seu *package* do zero para garantir que ele possa ser
      compilado a partir de um estado limpo. A flag `--no-verify` pode ser usada para pular
      esta etapa.
4. Verifica se os scripts de build não modificaram nenhum arquivo-fonte.

A lista de arquivos incluídos pode ser controlada com os campos `include` e `exclude`
no manifesto.

Veja [a referência](../reference/publishing.html) para mais detalhes sobre
empacotamento e publicação.

<a id="cargo_vcs_infojson-format"></a>
### Formato de .cargo_vcs_info.json

Gerará um `.cargo_vcs_info.json` no seguinte formato

```javascript
{
 "git": {
   "sha1": "aac20b6e7e543e6dd4118b246c77225e3a3a1302",
   "dirty": true
 },
 "path_in_vcs": ""
}
```

`dirty` indica que a árvore de trabalho do Git estava suja (*dirty*) quando o *package*
foi compilado.

`path_in_vcs` será definido como um caminho relativo ao repositório para *packages*
em subdiretórios do repositório de controle de versão.

A compatibilidade deste arquivo é mantida sob a mesma política
da saída JSON de [cargo-metadata(1)](cargo-metadata.html).

Note que este arquivo fornece um registro de melhor esforço das informações do VCS.
No entanto, a proveniência do *package* não é verificada.
Não há garantia de que o código-fonte no arquivo compactado corresponda às informações do VCS.

<a id="options"></a>
## OPÇÕES

<a id="package-options"></a>
### Opções de Empacotamento

<dl>

<dt class="option-term" id="option-cargo-package--l"><a class="option-anchor" href="#option-cargo-package--l"><code>-l</code></a></dt>
<dt class="option-term" id="option-cargo-package---list"><a class="option-anchor" href="#option-cargo-package---list"><code>--list</code></a></dt>
<dd class="option-desc"><p>Imprime os arquivos incluídos em um <em>package</em> sem criar um.</p>
</dd>


<dt class="option-term" id="option-cargo-package---no-verify"><a class="option-anchor" href="#option-cargo-package---no-verify"><code>--no-verify</code></a></dt>
<dd class="option-desc"><p>Não verifica o conteúdo compilando-o.</p>
</dd>


<dt class="option-term" id="option-cargo-package---no-metadata"><a class="option-anchor" href="#option-cargo-package---no-metadata"><code>--no-metadata</code></a></dt>
<dd class="option-desc"><p>Ignora avisos sobre falta de metadados legíveis por humanos (como a descrição
ou a licença).</p>
</dd>


<dt class="option-term" id="option-cargo-package---allow-dirty"><a class="option-anchor" href="#option-cargo-package---allow-dirty"><code>--allow-dirty</code></a></dt>
<dd class="option-desc"><p>Permite que diretórios de trabalho com alterações no VCS não confirmadas (<em>uncommitted</em>) sejam empacotados.</p>
</dd>


<dt class="option-term" id="option-cargo-package---exclude-lockfile"><a class="option-anchor" href="#option-cargo-package---exclude-lockfile"><code>--exclude-lockfile</code></a></dt>
<dd class="option-desc"><p>Não inclui o <em>lockfile</em> ao empacotar.</p>
<p>Esta flag não é para uso geral.
Algumas ferramentas podem esperar que um <em>lockfile</em> esteja presente (por exemplo, <code>cargo install --locked</code>).
Considere outras opções antes de usar esta.</p>
</dd>


<dt class="option-term" id="option-cargo-package---index"><a class="option-anchor" href="#option-cargo-package---index"><code>--index</code> <em>index</em></a></dt>
<dd class="option-desc"><p>A URL do índice do <em>registry</em> a ser usado.</p>
</dd>


<dt class="option-term" id="option-cargo-package---registry"><a class="option-anchor" href="#option-cargo-package---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>Nome do <em>registry</em> para o qual empacotar; veja <code>cargo publish --help</code> para mais detalhes
sobre a configuração de nomes de <em>registries</em>. Os <em>packages</em> não serão publicados
neste <em>registry</em>, mas, se estivermos empacotando múltiplos <em>crates</em> interdependentes,
os <em>lockfiles</em> serão gerados partindo da premissa de que as dependências serão
publicadas neste <em>registry</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-package---message-format"><a class="option-anchor" href="#option-cargo-package---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
<dd class="option-desc"><p>Especifica o formato das mensagens de saída.
Atualmente, funciona apenas com <code>--list</code> e afeta o formato de listagem de arquivos.
Isso é instável e requer <code>-Zunstable-options</code>.
Formatos de saída válidos:</p>
<ul>
<li><code>human</code> (padrão): Exibe no formato de um arquivo por linha.</li>
<li><code>json</code>: Emite informações JSON legíveis por máquina sobre cada <em>package</em>.
Um <em>package</em> por linha JSON (JSON delimitado por nova linha / <em>Newline delimited JSON</em>).
<pre><code class="language-javascript">{
  /* A especificação de ID de package do package. */
  "id": "path+file:///home/foo#0.0.0",
  /* Arquivos deste package */
  "files" {
    /* Caminho relativo no arquivo compactado. */
    "Cargo.toml.orig": {
      /* De onde o arquivo vem.
         - "generate" para arquivo sendo gerado durante o empacotamento
         - "copy" para arquivo sendo copiado de outro local.
      */
      "kind": "copy",
      /* Para o tipo "copy",
         é um caminho absoluto para o conteúdo real do arquivo.
         Para o tipo "generate",
         é o arquivo original no qual o arquivo gerado se baseia.
      */
      "path": "/home/foo/Cargo.toml"
    },
    "Cargo.toml": {
      "kind": "generate",
      "path": "/home/foo/Cargo.toml"
    },
    "src/main.rs": {
      "kind": "copy",
      "path": "/home/foo/src/main.rs"
    }
  }
}
</code></pre>
</li>
</ul>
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

<dt class="option-term" id="option-cargo-package--p"><a class="option-anchor" href="#option-cargo-package--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-package---package"><a class="option-anchor" href="#option-cargo-package---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>Empacota apenas os <em>packages</em> especificados. Veja <a href="cargo-pkgid.html">cargo-pkgid(1)</a> para o
formato de SPEC. Esta flag pode ser especificada várias vezes e suporta padrões glob comuns do Unix,
como <code>*</code>, <code>?</code> e <code>[]</code>. No entanto, para evitar que seu shell
expanda acidentalmente padrões glob antes que o Cargo os manipule, você deve usar aspas simples ou
aspas duplas ao redor de cada padrão.</p>
</dd>


<dt class="option-term" id="option-cargo-package---workspace"><a class="option-anchor" href="#option-cargo-package---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>Empacota todos os membros do <em>workspace</em>.</p>
</dd>



<dt class="option-term" id="option-cargo-package---exclude"><a class="option-anchor" href="#option-cargo-package---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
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

<dt class="option-term" id="option-cargo-package---target"><a class="option-anchor" href="#option-cargo-package---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>Empacota para a arquitetura-alvo (<em>target</em>) especificada. A flag pode ser especificada várias vezes. O padrão é a arquitetura do hospedeiro (<em>host</em>). O formato geral da tupla é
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


<dt class="option-term" id="option-cargo-package---target-dir"><a class="option-anchor" href="#option-cargo-package---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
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

<dt class="option-term" id="option-cargo-package--F"><a class="option-anchor" href="#option-cargo-package--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-package---features"><a class="option-anchor" href="#option-cargo-package---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>Lista de <em>features</em> separadas por espaço ou vírgula a serem ativadas. <em>Features</em> de membros do
<em>workspace</em> podem ser habilitadas com a sintaxe <code>package-name/feature-name</code>. Esta flag pode
ser especificada várias vezes, o que habilita todas as <em>features</em> especificadas.</p>
</dd>


<dt class="option-term" id="option-cargo-package---all-features"><a class="option-anchor" href="#option-cargo-package---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>Ativa todas as <em>features</em> disponíveis de todos os <em>packages</em> selecionados.</p>
</dd>


<dt class="option-term" id="option-cargo-package---no-default-features"><a class="option-anchor" href="#option-cargo-package---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>Não ativa a <em>feature</em> <code>default</code> dos <em>packages</em> selecionados.</p>
</dd>


</dl>

<a id="manifest-options"></a>
### Opções de Manifesto

<dl>

<dt class="option-term" id="option-cargo-package---manifest-path"><a class="option-anchor" href="#option-cargo-package---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura o
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-package---locked"><a class="option-anchor" href="#option-cargo-package---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-package---offline"><a class="option-anchor" href="#option-cargo-package---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-package---frozen"><a class="option-anchor" href="#option-cargo-package---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar tanto <code>--locked</code> quanto <code>--offline</code>.</p>
</dd>



</dl>

<a id="miscellaneous-options"></a>
### Opções Diversas

<dl>
<dt class="option-term" id="option-cargo-package--j"><a class="option-anchor" href="#option-cargo-package--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-package---jobs"><a class="option-anchor" href="#option-cargo-package---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>Número de tarefas (<em>jobs</em>) paralelas a serem executadas. Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>build.jobs</code>. O padrão é
o número de CPUs lógicas. Se for negativo, define o número máximo de
tarefas paralelas como o número de CPUs lógicas somado ao valor fornecido. Se
uma string <code>default</code> for fornecida, redefine o valor para o padrão.
Não deve ser 0.</p>
</dd>

<dt class="option-term" id="option-cargo-package---keep-going"><a class="option-anchor" href="#option-cargo-package---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>Compila o maior número possível de <em>crates</em> no grafo de dependências, em vez de abortar
a compilação no primeiro que falhar.</p>
<p>Por exemplo, se o <em>package</em> atual depender das dependências <code>fails</code> e <code>works</code>,
uma das quais falha ao compilar, <code>cargo package -j1</code> pode ou não compilar a
que tem sucesso (dependendo de qual das duas compilações o Cargo escolheu executar
primeiro), enquanto <code>cargo package -j1 --keep-going</code> definitivamente executaria ambas as
compilações, mesmo se a que foi executada primeiro falhar.</p>
</dd>

</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>
<dt class="option-term" id="option-cargo-package--v"><a class="option-anchor" href="#option-cargo-package--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-package---verbose"><a class="option-anchor" href="#option-cargo-package---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada” (<em>very verbose</em>), que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-package--q"><a class="option-anchor" href="#option-cargo-package--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-package---quiet"><a class="option-anchor" href="#option-cargo-package---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-package---color"><a class="option-anchor" href="#option-cargo-package---color"><code>--color</code> <em>when</em></a></dt>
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

<dt class="option-term" id="option-cargo-package-+toolchain"><a class="option-anchor" href="#option-cargo-package-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o <code>rustup</code> e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de <em>toolchain</em> do <code>rustup</code> (como
<code>+stable</code> ou <code>+nightly</code>).
Veja a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de <em>toolchain</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-package---config"><a class="option-anchor" href="#option-cargo-package---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Veja a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas pela linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-package--C"><a class="option-anchor" href="#option-cargo-package--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
coisas como onde o Cargo procura por padrão o manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-package--h"><a class="option-anchor" href="#option-cargo-package--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-package---help"><a class="option-anchor" href="#option-cargo-package---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-package--Z"><a class="option-anchor" href="#option-cargo-package--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. Cria um arquivo `.crate` compactado do *package* atual:

   ```console
   cargo package
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-publish(1)](cargo-publish.html)
