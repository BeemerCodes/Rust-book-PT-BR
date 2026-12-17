# cargo-tree(1)

<a id="name"></a>
## NOME

cargo-tree --- Exibe uma visualização em árvore de um grafo de dependências

<a id="synopsis"></a>
## SINOPSE

`cargo tree` [_opções_]

<a id="description"></a>
## DESCRIÇÃO

Este comando exibirá uma árvore de dependências no terminal. Um exemplo
de um projeto simples que depende do *package* "rand":

```text
myproject v0.1.0 (/myproject)
└── rand v0.7.3
    ├── getrandom v0.1.14
    │   ├── cfg-if v0.1.10
    │   └── libc v0.2.68
    ├── libc v0.2.68 (*)
    ├── rand_chacha v0.2.2
    │   ├── ppv-lite86 v0.2.6
    │   └── rand_core v0.5.1
    │       └── getrandom v0.1.14 (*)
    └── rand_core v0.5.1 (*)
[build-dependencies]
└── cc v1.0.50
```

Os *packages* marcados com `(*)` foram "desduplicados". As dependências do
*package* já foram exibidas em outro ponto do grafo e, portanto, não são
repetidas. Use a opção `--no-dedupe` para repetir os duplicados.

A flag `-e` pode ser usada para selecionar os tipos de dependência a serem exibidos. O
tipo "features" altera a saída para exibir as *features* habilitadas por
cada dependência. Por exemplo, `cargo tree -e features`:

```text
myproject v0.1.0 (/myproject)
└── log feature "serde"
    └── log v0.4.8
        ├── serde v1.0.106
        └── cfg-if feature "default"
            └── cfg-if v0.1.10
```

Nesta árvore, `myproject` depende de `log` com a *feature* `serde`. O `log`, por sua
vez, depende de `cfg-if` com as *features* "default". Ao usar `-e features`, pode
ser útil usar a flag `-i` para mostrar como as *features* fluem para dentro de um *package*.
Veja os exemplos abaixo para mais detalhes.

<a id="feature-unification"></a>
### Unificação de Features

Este comando mostra um grafo muito mais próximo de um grafo com *features* unificadas que o Cargo
compilará, em vez do que você lista no `Cargo.toml`. Por exemplo, se você especificar
a mesma dependência tanto em `[dependencies]` quanto em `[dev-dependencies]`, mas com
*features* diferentes ativadas, este comando pode mesclar todas as *features* e mostrar um `(*)` em
uma das dependências para indicar a duplicata.

Como resultado, para uma visão geral praticamente equivalente ao que `cargo build` faz,
`cargo tree -e normal,build` é bem próximo; para uma visão geral praticamente equivalente
ao que `cargo test` faz, `cargo tree` é bem próximo. No entanto, isso não
garante a equivalência exata com o que o Cargo vai compilar, pois uma
compilação é complexa e depende de muitos fatores diferentes.

Para saber mais sobre unificação de *features*, confira esta
[seção dedicada](../reference/features.html#feature-unification).

<a id="options"></a>
## OPÇÕES

<a id="tree-options"></a>
### Opções da Árvore

<dl>

<dt class="option-term" id="option-cargo-tree--i"><a class="option-anchor" href="#option-cargo-tree--i"><code>-i</code> <em>spec</em></a></dt>
<dt class="option-term" id="option-cargo-tree---invert"><a class="option-anchor" href="#option-cargo-tree---invert"><code>--invert</code> <em>spec</em></a></dt>
<dd class="option-desc"><p>Mostra as dependências reversas para o <em>package</em> especificado. Esta flag inverterá
a árvore e exibirá os <em>packages</em> que dependem do <em>package</em> informado.</p>
<p>Note que, em um <em>workspace</em>, por padrão ela exibirá apenas as
dependências reversas do <em>package</em> dentro da árvore do membro do <em>workspace</em> no diretório
atual. A flag <code>--workspace</code> pode ser usada para estender isso de modo que
mostre as dependências reversas do <em>package</em> em todo o <em>workspace</em>. A flag <code>-p</code>
pode ser usada para exibir as dependências reversas do <em>package</em> apenas dentro da
subárvore do <em>package</em> passado para <code>-p</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-tree---prune"><a class="option-anchor" href="#option-cargo-tree---prune"><code>--prune</code> <em>spec</em></a></dt>
<dd class="option-desc"><p>Remove o <em>package</em> informado da exibição da árvore de dependências.</p>
</dd>


<dt class="option-term" id="option-cargo-tree---depth"><a class="option-anchor" href="#option-cargo-tree---depth"><code>--depth</code> <em>depth</em></a></dt>
<dd class="option-desc"><p>Profundidade máxima de exibição da árvore de dependências. Uma profundidade de 1 exibe as
dependências diretas, por exemplo.</p>
<p>Se o valor fornecido for <code>workspace</code>, mostra apenas as dependências que são membros
do <em>workspace</em> atual.</p>
</dd>


<dt class="option-term" id="option-cargo-tree---no-dedupe"><a class="option-anchor" href="#option-cargo-tree---no-dedupe"><code>--no-dedupe</code></a></dt>
<dd class="option-desc"><p>Não desduplica dependências repetidas. Normalmente, quando um <em>package</em> já
exibiu suas dependências, ocorrências posteriores não exibirão novamente suas
dependências e incluirão um <code>(*)</code> para indicar que ele já foi mostrado.
Esta flag fará com que essas duplicatas sejam repetidas.</p>
</dd>


<dt class="option-term" id="option-cargo-tree--d"><a class="option-anchor" href="#option-cargo-tree--d"><code>-d</code></a></dt>
<dt class="option-term" id="option-cargo-tree---duplicates"><a class="option-anchor" href="#option-cargo-tree---duplicates"><code>--duplicates</code></a></dt>
<dd class="option-desc"><p>Mostra apenas dependências que aparecem em múltiplas versões (implica <code>--invert</code>).
Quando usada com a flag <code>-p</code>, mostra apenas duplicatas dentro da subárvore do
<em>package</em> especificado.</p>
<p>Pode ser benéfico para os tempos de build e tamanhos de executáveis evitar compilar
esse mesmo <em>package</em> várias vezes. Esta flag pode ajudar a identificar os <em>packages</em>
causadores. Você pode então investigar se o <em>package</em> que depende da
duplicata com a versão mais antiga pode ser atualizado para a versão mais nova, de modo que
apenas uma instância seja compilada.</p>
</dd>


<dt class="option-term" id="option-cargo-tree--e"><a class="option-anchor" href="#option-cargo-tree--e"><code>-e</code> <em>kinds</em></a></dt>
<dt class="option-term" id="option-cargo-tree---edges"><a class="option-anchor" href="#option-cargo-tree---edges"><code>--edges</code> <em>kinds</em></a></dt>
<dd class="option-desc"><p>Os tipos de dependência a exibir. Recebe uma lista de valores separados por vírgula:</p>
<ul>
<li><code>all</code> — Mostra todos os tipos de aresta.</li>
<li><code>normal</code> — Mostra dependências normais.</li>
<li><code>build</code> — Mostra dependências de build.</li>
<li><code>dev</code> — Mostra dependências de desenvolvimento.</li>
<li><code>features</code> — Mostra as <em>features</em> habilitadas por cada dependência. Se este for o único
tipo informado, os demais tipos de dependência serão incluídos automaticamente.</li>
<li><code>no-normal</code> — Não inclui dependências normais.</li>
<li><code>no-build</code> — Não inclui dependências de build.</li>
<li><code>no-dev</code> — Não inclui dependências de desenvolvimento.</li>
<li><code>no-proc-macro</code> — Não inclui dependências de macros procedurais.</li>
</ul>
<p>Os tipos de dependência <code>normal</code>, <code>build</code>, <code>dev</code> e <code>all</code> não podem ser misturados com
os tipos de dependência <code>no-normal</code>, <code>no-build</code> ou <code>no-dev</code>.</p>
<p>O padrão é <code>normal,build,dev</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-tree---target"><a class="option-anchor" href="#option-cargo-tree---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>Filtra dependências que correspondem à <a href="../appendix/glossary.html#target">tupla de alvo (<em>target tuple</em>)</a> informada.
O padrão é a plataforma hospedeira. Use o valor <code>all</code> para incluir <em>todos</em> os alvos.</p>
</dd>


</dl>

<a id="tree-formatting-options"></a>
### Opções de Formatação da Árvore

<dl>

<dt class="option-term" id="option-cargo-tree---charset"><a class="option-anchor" href="#option-cargo-tree---charset"><code>--charset</code> <em>charset</em></a></dt>
<dd class="option-desc"><p>Escolhe o conjunto de caracteres a ser usado para a árvore. Valores válidos são “utf8” ou
“ascii”. Quando não especificado, o Cargo selecionará automaticamente um valor.</p>
</dd>


<dt class="option-term" id="option-cargo-tree--f"><a class="option-anchor" href="#option-cargo-tree--f"><code>-f</code> <em>format</em></a></dt>
<dt class="option-term" id="option-cargo-tree---format"><a class="option-anchor" href="#option-cargo-tree---format"><code>--format</code> <em>format</em></a></dt>
<dd class="option-desc"><p>Define a string de formato para cada <em>package</em>. O padrão é “{p}”.</p>
<p>Esta é uma string arbitrária que será usada para exibir cada <em>package</em>. As seguintes
strings serão substituídas pelo valor correspondente:</p>
<ul>
<li><code>{p}</code>, <code>{package}</code> — O nome do <em>package</em>.</li>
<li><code>{l}</code>, <code>{license}</code> — A licença do <em>package</em>.</li>
<li><code>{r}</code>, <code>{repository}</code> — A URL do repositório do <em>package</em>.</li>
<li><code>{f}</code>, <code>{features}</code> — Lista separada por vírgula das <em>features</em> habilitadas do <em>package</em>.</li>
<li><code>{lib}</code> — O nome, conforme usado em uma instrução <code>use</code>, da biblioteca do <em>package</em>.</li>
</ul>
</dd>


<dt class="option-term" id="option-cargo-tree---prefix"><a class="option-anchor" href="#option-cargo-tree---prefix"><code>--prefix</code> <em>prefix</em></a></dt>
<dd class="option-desc"><p>Define como cada linha é exibida. O valor de <em>prefix</em> pode ser um destes:</p>
<ul>
<li><code>indent</code> (padrão) — Mostra cada linha indentada como uma árvore.</li>
<li><code>depth</code> — Mostra como uma lista, com a profundidade numérica impressa antes de cada entrada.</li>
<li><code>none</code> — Mostra como uma lista plana.</li>
</ul>
</dd>


</dl>

<a id="package-selection"></a>
### Seleção de Packages

Por padrão, quando nenhuma opção de seleção de *package* é fornecida, os *packages* selecionados
dependem do arquivo de manifesto selecionado (com base no diretório de trabalho atual caso
`--manifest-path` não seja informado). Se o manifesto for a raiz de um *workspace*, então
os membros padrão do *workspace* serão selecionados; caso contrário, apenas o *package* definido
pelo manifesto será selecionado.

Os membros padrão de um *workspace* podem ser definidos explicitamente com a chave
`workspace.default-members` no manifesto raiz. Se isso não estiver definido, um
*workspace* virtual incluirá todos os membros do *workspace* (equivalente a passar
`--workspace`), e um *workspace* não virtual incluirá apenas o próprio *crate* raiz.

<dl>

<dt class="option-term" id="option-cargo-tree--p"><a class="option-anchor" href="#option-cargo-tree--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-tree---package"><a class="option-anchor" href="#option-cargo-tree---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>Exibe apenas os <em>packages</em> especificados. Consulte <a href="cargo-pkgid.html">cargo-pkgid(1)</a> para o
formato de SPEC. Esta flag pode ser especificada várias vezes e dá suporte a padrões glob comuns do Unix
como <code>*</code>, <code>?</code> e <code>[]</code>. Entretanto, para evitar que seu shell acidentalmente
expanda padrões glob antes que o Cargo os trate, você deve usar aspas simples ou
aspas duplas ao redor de cada padrão.</p>
</dd>


<dt class="option-term" id="option-cargo-tree---workspace"><a class="option-anchor" href="#option-cargo-tree---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>Exibe todos os membros no <em>workspace</em>.</p>
</dd>



<dt class="option-term" id="option-cargo-tree---exclude"><a class="option-anchor" href="#option-cargo-tree---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
<dd class="option-desc"><p>Exclui os <em>packages</em> especificados. Deve ser usada em conjunto com a
flag <code>--workspace</code>. Esta flag pode ser especificada várias vezes e dá suporte a
padrões glob comuns do Unix como <code>*</code>, <code>?</code> e <code>[]</code>. Entretanto, para evitar que seu shell
acidentalmente expanda padrões glob antes que o Cargo os trate, você deve usar
aspas simples ou aspas duplas ao redor de cada padrão.</p>
</dd>


</dl>

<a id="manifest-options"></a>
### Opções de Manifesto

<dl>

<dt class="option-term" id="option-cargo-tree---manifest-path"><a class="option-anchor" href="#option-cargo-tree---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura pelo
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-tree---locked"><a class="option-anchor" href="#option-cargo-tree---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-tree---offline"><a class="option-anchor" href="#option-cargo-tree---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-tree---frozen"><a class="option-anchor" href="#option-cargo-tree---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar tanto <code>--locked</code> quanto <code>--offline</code>.</p>
</dd>


</dl>

<a id="feature-selection"></a>
### Seleção de Features

As flags de *feature* permitem controlar quais *features* estão habilitadas. Quando nenhuma
opção de *feature* é fornecida, a *feature* `default` é ativada para cada
*package* selecionado.

Consulte [a documentação de *features*](../reference/features.html#command-line-feature-options)
para mais detalhes.

<dl>

<dt class="option-term" id="option-cargo-tree--F"><a class="option-anchor" href="#option-cargo-tree--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-tree---features"><a class="option-anchor" href="#option-cargo-tree---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>Lista separada por espaço ou vírgula de <em>features</em> para ativar. As <em>features</em> de membros do
<em>workspace</em> podem ser habilitadas com a sintaxe <code>package-name/feature-name</code>. Esta flag pode
ser especificada várias vezes, o que habilita todas as <em>features</em> especificadas.</p>
</dd>


<dt class="option-term" id="option-cargo-tree---all-features"><a class="option-anchor" href="#option-cargo-tree---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>Ativa todas as <em>features</em> disponíveis de todos os <em>packages</em> selecionados.</p>
</dd>


<dt class="option-term" id="option-cargo-tree---no-default-features"><a class="option-anchor" href="#option-cargo-tree---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>Não ativa a <em>feature</em> <code>default</code> dos <em>packages</em> selecionados.</p>
</dd>


</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>

<dt class="option-term" id="option-cargo-tree--v"><a class="option-anchor" href="#option-cargo-tree--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-tree---verbose"><a class="option-anchor" href="#option-cargo-tree---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada”, que
inclui informações extras como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-tree--q"><a class="option-anchor" href="#option-cargo-tree--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-tree---quiet"><a class="option-anchor" href="#option-cargo-tree---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-tree---color"><a class="option-anchor" href="#option-cargo-tree---color"><code>--color</code> <em>when</em></a></dt>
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

<dt class="option-term" id="option-cargo-tree-+toolchain"><a class="option-anchor" href="#option-cargo-tree-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-tree---config"><a class="option-anchor" href="#option-cargo-tree---config"><code>--config</code> <em>KEY=VALUE</em> ou <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas de linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-tree--C"><a class="option-anchor" href="#option-cargo-tree--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
aspectos como onde o Cargo procura por padrão pelo manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-tree--h"><a class="option-anchor" href="#option-cargo-tree--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-tree---help"><a class="option-anchor" href="#option-cargo-tree---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-tree--Z"><a class="option-anchor" href="#option-cargo-tree--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. Exibir a árvore para o *package* no diretório atual:

   ```console
   cargo tree
   ```

2. Exibir todos os *packages* que dependem do *package* `syn`:

   ```console
   cargo tree -i syn
   ```

3. Mostrar as *features* habilitadas em cada *package*:

   ```console
   cargo tree --format "{p} {f}"
   ```

4. Mostrar todos os *packages* que são compilados múltiplas vezes. Isso pode acontecer se múltiplas
   versões incompatíveis segundo o SemVer aparecerem na árvore (como 1.0.0 e 2.0.0).

   ```console
   cargo tree -d
   ```

5. Explicar por que as *features* estão habilitadas para o *package* `syn`:

   ```console
   cargo tree -e features -i syn
   ```

   A flag `-e features` é usada para mostrar *features*. A flag `-i` é usada para
   inverter o grafo de modo que ele exiba os *packages* que dependem de `syn`. Um
   exemplo do que isso exibiria:

   ```text
   syn v1.0.17
   ├── syn feature "clone-impls"
   │   └── syn feature "default"
   │       └── rustversion v1.0.2
   │           └── rustversion feature "default"
   │               └── myproject v0.1.0 (/myproject)
   │                   └── myproject feature "default" (command-line)
   ├── syn feature "default" (*)
   ├── syn feature "derive"
   │   └── syn feature "default" (*)
   ├── syn feature "full"
   │   └── rustversion v1.0.2 (*)
   ├── syn feature "parsing"
   │   └── syn feature "default" (*)
   ├── syn feature "printing"
   │   └── syn feature "default" (*)
   ├── syn feature "proc-macro"
   │   └── syn feature "default" (*)
   └── syn feature "quote"
       ├── syn feature "printing" (*)
       └── syn feature "proc-macro" (*)
   ```

   Para ler este grafo, você pode seguir a cadeia de cada *feature* a partir da raiz
   para ver por que ela foi incluída. Por exemplo, a *feature* "full" é adicionada pelo
   *crate* `rustversion`, que é incluído a partir de `myproject` (com as *features*
   padrão), e `myproject` é o *package* selecionado na linha de comando. Todas
   as outras *features* de `syn` são adicionadas pela *feature* "default" ("quote" é
   adicionada por "printing" e "proc-macro", ambas *features* padrão).

   Se você estiver tendo dificuldade para cruzar referências das entradas desduplicadas `(*)`,
   tente usar a flag `--no-dedupe` para obter a saída completa.

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-metadata(1)](cargo-metadata.html)
