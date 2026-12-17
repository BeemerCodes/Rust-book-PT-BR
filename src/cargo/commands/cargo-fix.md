# cargo-fix(1)

<a id="name"></a>
## NOME

cargo-fix --- Corrige automaticamente avisos de *lint* relatados pelo rustc

<a id="synopsis"></a>
## SINOPSE

`cargo fix` [_opções_]

<a id="description"></a>
## DESCRIÇÃO

Este subcomando do Cargo pegará automaticamente as sugestões do rustc a partir de
diagnósticos como avisos e as aplicará ao seu código-fonte. Isso tem como objetivo
ajudar a automatizar tarefas que o próprio rustc já sabe como orientar você a corrigir!

Executar `cargo fix` executará internamente [cargo-check(1)](cargo-check.html). Quaisquer avisos
aplicáveis ao seu *crate* serão corrigidos automaticamente (se possível) e todos os
avisos restantes serão exibidos quando o processo de verificação terminar. Por
exemplo, se você quiser aplicar todas as correções ao *package* atual, pode executar:

```console
cargo fix
```

o que se comporta da mesma forma que `cargo check --all-targets`.

O `cargo fix` só é capaz de corrigir código que normalmente é compilado com
`cargo check`. Se o código for habilitado condicionalmente com *features* opcionais, você
precisará habilitar essas *features* para que esse código seja analisado:

```console
cargo fix --features foo
```

Da mesma forma, outras expressões `cfg`, como código específico de plataforma, exigirão
passar `--target` para corrigir o código para o alvo (*target*) em questão.

```console
cargo fix --target x86_64-pc-windows-gnu
```

Se você encontrar quaisquer problemas com `cargo fix` ou tiver quaisquer dúvidas
ou solicitações de *features*, não hesite em abrir uma issue em
<https://github.com/rust-lang/cargo>.

<a id="edition-migration"></a>
### Migração de edição

O subcomando `cargo fix` também pode ser usado para migrar um *package* de uma
[edição][edition] para a próxima. O procedimento geral é:

1. Execute `cargo fix --edition`. Considere também usar a flag `--all-features` se
   o seu projeto tiver múltiplas *features*. Você também pode querer executar `cargo fix
   --edition` várias vezes com diferentes flags `--target` se o seu projeto
   tiver código específico de plataforma controlado por atributos `cfg`.
2. Modifique `Cargo.toml` para definir o [campo edition][edition field] para a nova edição.
3. Execute os testes do seu projeto para verificar se tudo ainda funciona. Se novos
   avisos forem emitidos, considere executar `cargo fix` novamente
   (sem a flag `--edition`) para aplicar quaisquer sugestões fornecidas pelo
   compilador.

E, com sorte, é só isso! Apenas tenha em mente as ressalvas mencionadas acima de que o
`cargo fix` não pode atualizar código para *features* inativas ou expressões `cfg`.
Além disso, em alguns casos raros, o compilador não consegue migrar automaticamente todo o
código para a nova edição, e isso pode exigir alterações manuais após compilar
com a nova edição.

[edition]: https://doc.rust-lang.org/edition-guide/editions/transitioning-an-existing-project-to-a-new-edition.html
[edition field]: ../reference/manifest.html#the-edition-field

<a id="options"></a>
## OPÇÕES

<a id="fix-options"></a>
### Opções de Correção

<dl>

<dt class="option-term" id="option-cargo-fix---broken-code"><a class="option-anchor" href="#option-cargo-fix---broken-code"><code>--broken-code</code></a></dt>
<dd class="option-desc"><p>Corrige o código mesmo que ele já contenha erros de compilação. Isso é útil se o <code>cargo fix</code>
falhar ao aplicar as alterações. Ele aplicará as alterações e deixará o código quebrado
no diretório de trabalho para você inspecionar e corrigir manualmente.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---edition"><a class="option-anchor" href="#option-cargo-fix---edition"><code>--edition</code></a></dt>
<dd class="option-desc"><p>Aplica alterações que atualizarão o código para a próxima edição. Isso não
atualizará a edição no manifesto <code>Cargo.toml</code>, que deve ser atualizado
manualmente após o término de <code>cargo fix --edition</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---edition-idioms"><a class="option-anchor" href="#option-cargo-fix---edition-idioms"><code>--edition-idioms</code></a></dt>
<dd class="option-desc"><p>Aplica sugestões que atualizarão o código para o estilo preferido da edição
atual.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---allow-no-vcs"><a class="option-anchor" href="#option-cargo-fix---allow-no-vcs"><code>--allow-no-vcs</code></a></dt>
<dd class="option-desc"><p>Corrige o código mesmo que um sistema de controle de versão (VCS) não tenha sido detectado.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---allow-dirty"><a class="option-anchor" href="#option-cargo-fix---allow-dirty"><code>--allow-dirty</code></a></dt>
<dd class="option-desc"><p>Corrige o código mesmo que o diretório de trabalho tenha alterações (incluindo alterações preparadas no <em>stage</em>).</p>
</dd>


<dt class="option-term" id="option-cargo-fix---allow-staged"><a class="option-anchor" href="#option-cargo-fix---allow-staged"><code>--allow-staged</code></a></dt>
<dd class="option-desc"><p>Corrige o código mesmo que o diretório de trabalho tenha alterações preparadas no <em>stage</em>.</p>
</dd>


</dl>

<a id="package-selection"></a>
### Seleção de Packages

Por padrão, quando nenhuma opção de seleção de *packages* é fornecida, os *packages* selecionados
dependem do arquivo de manifesto (`Cargo.toml`) selecionado (com base no diretório de trabalho atual se
`--manifest-path` não for fornecido). Se o manifesto for a raiz de um *workspace*, os
membros padrão do *workspace* serão selecionados; caso contrário, apenas o *package* definido
pelo manifesto será selecionado.

Os membros padrão de um *workspace* podem ser definidos explicitamente com a chave
`workspace.default-members` no manifesto raiz. Se isso não estiver definido, um
*workspace* virtual incluirá todos os membros do *workspace* (o equivalente a passar
`--workspace`), e um *workspace* não virtual incluirá apenas o próprio *crate* raiz.

<dl>

<dt class="option-term" id="option-cargo-fix--p"><a class="option-anchor" href="#option-cargo-fix--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-fix---package"><a class="option-anchor" href="#option-cargo-fix---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>Corrige apenas os packages especificados. Veja <a href="cargo-pkgid.html">cargo-pkgid(1)</a> para o
formato SPEC. Essa flag pode ser especificada várias vezes e suporta padrões glob comuns
do Unix, como <code>*</code>, <code>?</code> e <code>[]</code>. No entanto, para evitar que o seu shell expanda
acidentalmente os padrões glob antes que o Cargo os processe, você deve usar aspas simples ou
aspas duplas ao redor de cada padrão.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---workspace"><a class="option-anchor" href="#option-cargo-fix---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>Corrige todos os membros do workspace.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---all"><a class="option-anchor" href="#option-cargo-fix---all"><code>--all</code></a></dt>
<dd class="option-desc"><p>Apelido obsoleto para <code>--workspace</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---exclude"><a class="option-anchor" href="#option-cargo-fix---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
<dd class="option-desc"><p>Exclui os packages especificados. Deve ser usada em conjunto com a
flag <code>--workspace</code>. Essa flag pode ser especificada várias vezes e suporta
padrões glob comuns do Unix, como <code>*</code>, <code>?</code> e <code>[]</code>. No entanto, para evitar que o seu shell
expanda acidentalmente os padrões glob antes que o Cargo os processe, você deve usar
aspas simples ou aspas duplas ao redor de cada padrão.</p>
</dd>


</dl>

<a id="target-selection"></a>
### Seleção de Alvos

Quando nenhuma opção de seleção de alvos é fornecida, `cargo fix` corrigirá todos os alvos
(`--all-targets` implícito). Binários serão ignorados se tiverem
`required-features` que estejam faltando.

Passar flags de seleção de alvos corrigirá apenas os alvos
especificados.

Observe que as flags `--bin`, `--example`, `--test` e `--bench` também
suportam padrões glob comuns do Unix, como `*`, `?` e `[]`. No entanto, para evitar que o seu
shell expanda acidentalmente os padrões glob antes que o Cargo os processe, você deve
usar aspas simples ou aspas duplas ao redor de cada padrão glob.

<dl>

<dt class="option-term" id="option-cargo-fix---lib"><a class="option-anchor" href="#option-cargo-fix---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>Corrige a biblioteca do package.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---bin"><a class="option-anchor" href="#option-cargo-fix---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Corrige o binário especificado. Essa flag pode ser especificada várias vezes
e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---bins"><a class="option-anchor" href="#option-cargo-fix---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>Corrige todos os alvos binários.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---example"><a class="option-anchor" href="#option-cargo-fix---example"><code>--example</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Corrige o exemplo especificado. Essa flag pode ser especificada várias vezes
e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---examples"><a class="option-anchor" href="#option-cargo-fix---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>Corrige todos os alvos de exemplo.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---test"><a class="option-anchor" href="#option-cargo-fix---test"><code>--test</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Corrige o teste de integração especificado. Essa flag pode ser especificada
várias vezes e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---tests"><a class="option-anchor" href="#option-cargo-fix---tests"><code>--tests</code></a></dt>
<dd class="option-desc"><p>Corrige todos os alvos que têm a flag <code>test = true</code> definida no
manifesto. Por padrão, isso inclui a biblioteca e os binários compilados como
testes unitários, além dos testes de integração. Esteja ciente de que isso também compilará quaisquer
dependências necessárias, portanto o alvo de biblioteca pode ser compilado duas vezes (uma como
teste unitário e outra como dependência para binários, testes de integração, etc.).
Os alvos podem ser habilitados ou desabilitados definindo a flag <code>test</code> nas
configurações do manifesto para o alvo.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---bench"><a class="option-anchor" href="#option-cargo-fix---bench"><code>--bench</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Corrige o benchmark especificado. Essa flag pode ser especificada várias
vezes e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---benches"><a class="option-anchor" href="#option-cargo-fix---benches"><code>--benches</code></a></dt>
<dd class="option-desc"><p>Corrige todos os alvos que têm a flag <code>bench = true</code>
definida no manifesto. Por padrão, isso inclui a biblioteca e os binários compilados
como benchmarks, além dos alvos de benchmark. Esteja ciente de que isso também compilará quaisquer
dependências necessárias, portanto o alvo de biblioteca pode ser compilado duas vezes (uma como
benchmark e outra como dependência para binários, benchmarks, etc.).
Os alvos podem ser habilitados ou desabilitados definindo a flag <code>bench</code> nas
configurações do manifesto para o alvo.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---all-targets"><a class="option-anchor" href="#option-cargo-fix---all-targets"><code>--all-targets</code></a></dt>
<dd class="option-desc"><p>Corrige todos os alvos. Isso equivale a especificar <code>--lib --bins --tests --benches --examples</code>.</p>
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

<dt class="option-term" id="option-cargo-fix--F"><a class="option-anchor" href="#option-cargo-fix--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-fix---features"><a class="option-anchor" href="#option-cargo-fix---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>Lista separada por espaços ou vírgulas de features a serem ativadas. Features de membros de
workspace podem ser habilitadas com a sintaxe <code>package-name/feature-name</code>. Essa flag pode
ser especificada várias vezes, o que habilita todas as features especificadas.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---all-features"><a class="option-anchor" href="#option-cargo-fix---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>Ativa todas as features disponíveis de todos os packages selecionados.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---no-default-features"><a class="option-anchor" href="#option-cargo-fix---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>Não ativa a feature <code>default</code> dos packages selecionados.</p>
</dd>


</dl>

<a id="compilation-options"></a>
### Opções de Compilação

<dl>

<dt class="option-term" id="option-cargo-fix---target"><a class="option-anchor" href="#option-cargo-fix---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>Corrige para a arquitetura-alvo (<em>target</em>) especificada. A flag pode ser especificada várias vezes. O padrão é a arquitetura hospedeira (<em>host</em>). O formato geral da tupla é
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


<dt class="option-term" id="option-cargo-fix---debug"><a class="option-anchor" href="#option-cargo-fix---debug"><code>--debug</code></a></dt>
<dd class="option-desc"><p>Corrige artefatos com o perfil <code>debug</code>, que habilita informações completas de depuração por padrão.
Veja também a opção <code>--profile</code> para escolher um perfil específico pelo nome.</p>
</dd>


<dt class="option-term" id="option-cargo-fix--r"><a class="option-anchor" href="#option-cargo-fix--r"><code>-r</code></a></dt>
<dt class="option-term" id="option-cargo-fix---release"><a class="option-anchor" href="#option-cargo-fix---release"><code>--release</code></a></dt>
<dd class="option-desc"><p>Corrige artefatos otimizados com o perfil <code>release</code>.
Veja também a opção <code>--profile</code> para escolher um perfil específico pelo nome.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---profile"><a class="option-anchor" href="#option-cargo-fix---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>Corrige com o perfil fornecido.</p>
<p>Como caso especial, especificar o perfil <code>test</code> também habilitará a verificação no
modo de teste, o que habilitará a verificação de testes e habilitará a opção cfg <code>test</code>.
Veja <a href="https://doc.rust-lang.org/rustc/tests/index.html">testes do rustc</a> para mais
detalhes.</p>
<p>Veja <a href="../reference/profiles.html">a referência</a> para mais detalhes sobre perfis.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---timings"><a class="option-anchor" href="#option-cargo-fix---timings"><code>--timings</code></a></dt>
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
<dt class="option-term" id="option-cargo-fix---target-dir"><a class="option-anchor" href="#option-cargo-fix---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>Diretório para todos os artefatos gerados e arquivos intermediários. Também pode ser
especificado com a variável de ambiente <code>CARGO_TARGET_DIR</code> ou com o
<a href="../reference/config.html">valor de configuração</a> <code>build.target-dir</code>.
O padrão é <code>target</code> na raiz do workspace.</p>
</dd>

</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>
<dt class="option-term" id="option-cargo-fix--v"><a class="option-anchor" href="#option-cargo-fix--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-fix---verbose"><a class="option-anchor" href="#option-cargo-fix---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada (<em>verbose</em>). Pode ser especificado duas vezes para uma saída “muito detalhada”, que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-fix--q"><a class="option-anchor" href="#option-cargo-fix--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-fix---quiet"><a class="option-anchor" href="#option-cargo-fix---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---color"><a class="option-anchor" href="#option-cargo-fix---color"><code>--color</code> <em>when</em></a></dt>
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


<dt class="option-term" id="option-cargo-fix---message-format"><a class="option-anchor" href="#option-cargo-fix---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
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
<dt class="option-term" id="option-cargo-fix---manifest-path"><a class="option-anchor" href="#option-cargo-fix---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura o
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---ignore-rust-version"><a class="option-anchor" href="#option-cargo-fix---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>Ignora a especificação de <code>rust-version</code> nos packages.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---locked"><a class="option-anchor" href="#option-cargo-fix---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-fix---offline"><a class="option-anchor" href="#option-cargo-fix---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-fix---frozen"><a class="option-anchor" href="#option-cargo-fix---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar <code>--locked</code> e <code>--offline</code> juntos.</p>
</dd>


</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-fix-+toolchain"><a class="option-anchor" href="#option-cargo-fix-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-fix---config"><a class="option-anchor" href="#option-cargo-fix---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Essa flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas na linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-fix--C"><a class="option-anchor" href="#option-cargo-fix--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
aspectos como onde o Cargo procura por padrão pelo manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Essa opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C caminho/para/meu-projeto build</code>.</p>
<p>Essa opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
nightly</a> e
exige a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-fix--h"><a class="option-anchor" href="#option-cargo-fix--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-fix---help"><a class="option-anchor" href="#option-cargo-fix---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-fix--Z"><a class="option-anchor" href="#option-cargo-fix--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Flags instáveis (exclusivas do canal nightly) para o Cargo. Execute <code>cargo -Z help</code> para detalhes.</p>
</dd>


</dl>

<a id="miscellaneous-options"></a>
### Opções Diversas

<dl>
<dt class="option-term" id="option-cargo-fix--j"><a class="option-anchor" href="#option-cargo-fix--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-fix---jobs"><a class="option-anchor" href="#option-cargo-fix---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>Número de tarefas (<em>jobs</em>) em paralelo a serem executadas. Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>build.jobs</code>. O padrão é
o número de CPUs lógicas. Se for negativo, define o número máximo de
tarefas em paralelo como o número de CPUs lógicas mais o valor fornecido. Se
a string <code>default</code> for fornecida, redefine o valor para o padrão.
Não deve ser 0.</p>
</dd>

<dt class="option-term" id="option-cargo-fix---keep-going"><a class="option-anchor" href="#option-cargo-fix---keep-going"><code>--keep-going</code></a></dt>
<dd class="option-desc"><p>Compila o máximo possível de crates no grafo de dependências, em vez de abortar
o build no primeiro que falhar ao compilar.</p>
<p>Por exemplo, se o package atual depender das dependências <code>fails</code> e <code>works</code>,
sendo que uma delas falha ao compilar, <code>cargo fix -j1</code> pode ou não compilar a
que tem sucesso (dependendo de qual das duas compilações o Cargo escolheu executar
primeiro), enquanto <code>cargo fix -j1 --keep-going</code> certamente executará ambas as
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

1. Aplicar sugestões do compilador ao *package* local:

   ```console
   cargo fix
   ```

2. Atualizar um *package* para prepará-lo para a próxima edição:

   ```console
   cargo fix --edition
   ```

3. Aplicar idiomas sugeridos para a edição atual:

   ```console
   cargo fix --edition-idioms
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-check(1)](cargo-check.html)
