# cargo-test(1)

<a id="name"></a>
## NOME

cargo-test --- Executa testes unitários e de integração de um *package*

<a id="synopsis"></a>
## SINOPSE

`cargo test` [_opções_] [_testname_] [`--` _opções-de-teste_]

<a id="description"></a>
## DESCRIÇÃO

Compila e executa testes unitários, de integração e de documentação.

O argumento de filtragem de testes `TESTNAME` e todos os argumentos após os dois
hifens (`--`) são passados para os binários de teste e, portanto, para o _libtest_ (o framework
embutido do rustc para testes unitários e microbenchmarks). Se você estiver passando
argumentos tanto para o Cargo quanto para o binário, os que vêm depois de `--` vão para o binário,
e os que vêm antes vão para o Cargo. Para obter detalhes sobre os argumentos do libtest, veja a
saída de `cargo test -- --help` e confira o capítulo do livro do rustc sobre
como os testes funcionam em <https://doc.rust-lang.org/rustc/tests/index.html>.

Por exemplo, este comando filtrará testes que contenham `foo` no nome e os executará
em 3 threads em paralelo:

```console
cargo test foo -- --test-threads 3
```

Os testes são compilados com a opção `--test` para o `rustc`, que cria um executável
especial vinculando seu código ao libtest. O executável executa automaticamente
todas as funções anotadas com o atributo `#[test]` em múltiplas threads.
Funções anotadas com `#[bench]` também serão executadas com uma iteração para verificar
se estão funcionais.

Se o *package* contiver múltiplos alvos de teste, cada alvo é compilado para um
executável especial, conforme mencionado acima, e então executado em série.

O executor (_harness_) do libtest pode ser desabilitado definindo `harness = false` nas
configurações do alvo no manifesto; caso em que seu código precisará fornecer sua própria função `main`
para lidar com a execução dos testes.

Por padrão, `cargo test` usa o [perfil `test`][`test` profile], que habilita
algumas otimizações e desabilita informações de depuração para um retorno rápido. Se você precisar depurar um
teste, pode usar a opção de linha de comando `--profile=debug` para alternar para
o perfil `debug`. Você poderá então executar o teste com informações de depuração dentro de um
depurador (*debugger*).

[`test` profile]: ../reference/profiles.html#test

<a id="documentation-tests"></a>
### Testes de documentação

Testes de documentação também são executados por padrão, o que é tratado pelo `rustdoc`. Ele
extrai exemplos de código dos comentários de documentação do alvo de biblioteca e
então os executa.

Diferentemente de alvos de teste normais, cada bloco de código é compilado para um executável de doctest
dinamicamente (*on the fly*) com o `rustc`. Esses executáveis são executados em paralelo em
processos separados. A compilação de um bloco de código é, na verdade, parte de uma função
de teste controlada pelo libtest, portanto algumas opções como `--jobs` podem não
surtir efeito. Observe que esse modelo de execução de doctests não é garantido
e pode mudar no futuro; evite depender dele.

Consulte o [livro do rustdoc](https://doc.rust-lang.org/rustdoc/) para mais informações
sobre como escrever testes de documentação (*doc tests*).

<a id="working-directory-of-tests"></a>
### Diretório de trabalho dos testes

O diretório de trabalho ao executar cada teste unitário e de integração é definido como o
diretório raiz do *package* ao qual o teste pertence.
Definir o diretório de trabalho dos testes como o diretório raiz do *package* torna
possível que os testes acessem de forma confiável os arquivos do *package* usando caminhos relativos,
independentemente de onde `cargo test` foi executado.

Para testes de documentação, o diretório de trabalho ao invocar o `rustdoc` é definido como
o diretório raiz do *workspace*, que também é o diretório que o `rustdoc` usa como
diretório de compilação de cada teste de documentação.
O diretório de trabalho ao executar cada teste de documentação é definido como o diretório
raiz do *package* ao qual o teste pertence e é controlado por meio da opção
`--test-run-directory` do `rustdoc`.

<a id="options"></a>
## OPÇÕES

<a id="test-options"></a>
### Opções de Teste

<dl>

<dt class="option-term" id="option-cargo-test---no-run"><a class="option-anchor" href="#option-cargo-test---no-run"><code>--no-run</code></a></dt>
<dd class="option-desc"><p>Compila, mas não executa os testes.</p>
</dd>


<dt class="option-term" id="option-cargo-test---no-fail-fast"><a class="option-anchor" href="#option-cargo-test---no-fail-fast"><code>--no-fail-fast</code></a></dt>
<dd class="option-desc"><p>Executa todos os testes independentemente de falhas. Sem essa flag, o Cargo encerrará
após a falha do primeiro executável. O test harness do Rust executará todos os testes
dentro do executável até a conclusão; essa flag se aplica apenas ao executável
como um todo.</p>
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

<dt class="option-term" id="option-cargo-test--p"><a class="option-anchor" href="#option-cargo-test--p"><code>-p</code> <em>spec</em>…</a></dt>
<dt class="option-term" id="option-cargo-test---package"><a class="option-anchor" href="#option-cargo-test---package"><code>--package</code> <em>spec</em>…</a></dt>
<dd class="option-desc"><p>Testa apenas os packages especificados. Veja <a href="cargo-pkgid.html">cargo-pkgid(1)</a> para o
formato SPEC. Essa flag pode ser especificada várias vezes e suporta padrões glob comuns
do Unix, como <code>*</code>, <code>?</code> e <code>[]</code>. No entanto, para evitar que o seu shell expanda
acidentalmente os padrões glob antes que o Cargo os processe, você deve usar aspas simples ou
aspas duplas ao redor de cada padrão.</p>
</dd>


<dt class="option-term" id="option-cargo-test---workspace"><a class="option-anchor" href="#option-cargo-test---workspace"><code>--workspace</code></a></dt>
<dd class="option-desc"><p>Testa todos os membros do workspace.</p>
</dd>


<dt class="option-term" id="option-cargo-test---all"><a class="option-anchor" href="#option-cargo-test---all"><code>--all</code></a></dt>
<dd class="option-desc"><p>Apelido obsoleto para <code>--workspace</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-test---exclude"><a class="option-anchor" href="#option-cargo-test---exclude"><code>--exclude</code> <em>SPEC</em>…</a></dt>
<dd class="option-desc"><p>Exclui os packages especificados. Deve ser usada em conjunto com a
flag <code>--workspace</code>. Essa flag pode ser especificada várias vezes e suporta
padrões glob comuns do Unix, como <code>*</code>, <code>?</code> e <code>[]</code>. No entanto, para evitar que o seu shell
expanda acidentalmente os padrões glob antes que o Cargo os processe, você deve usar
aspas simples ou aspas duplas ao redor de cada padrão.</p>
</dd>


</dl>

<a id="target-selection"></a>
### Seleção de Alvos

Quando nenhuma opção de seleção de alvos é fornecida, `cargo test` compilará os
seguintes alvos dos *packages* selecionados:

- lib --- usada para vincular com binários, exemplos, testes de integração e testes de documentação (*doc tests*)
- bins (apenas se testes de integração forem compilados e as *features* necessárias estiverem
  disponíveis)
- examples --- para garantir que eles compilem
- lib como um teste unitário
- bins como testes unitários
- testes de integração
- testes de documentação (*doc tests*) para o alvo de biblioteca

O comportamento padrão pode ser alterado definindo a flag `test` para o alvo
nas configurações do manifesto. Definir `test = true` para exemplos compilará e executará
o exemplo como um teste, substituindo a função `main` do exemplo pelo
harness do libtest. Se você não quiser que a função `main` seja substituída, inclua também
`harness = false`, caso em que o exemplo será compilado e executado como está.

Definir `test = false` nos alvos impedirá que sejam testados por padrão.
Opções de seleção de alvos que recebem um alvo pelo nome (como `--example foo`)
ignoram a flag `test` e sempre testarão o alvo fornecido.

Testes de documentação para bibliotecas podem ser desabilitados definindo `doctest = false` para a
biblioteca no manifesto.

Consulte [Configurando um alvo](../reference/cargo-targets.html#configuring-a-target)
para mais informações sobre configurações por alvo.

Alvos binários são compilados automaticamente se houver um teste de integração ou
benchmark selecionado para teste. Isso permite que um teste de integração
execute o binário para exercitar e testar seu comportamento.
A [variável de ambiente](../reference/environment-variables.html#environment-variables-cargo-sets-for-crates)
`CARGO_BIN_EXE_<name>` é definida quando o teste de integração é compilado e executado para que ele possa usar a
[macro `env`](https://doc.rust-lang.org/std/macro.env.html) ou a
[função `var`](https://doc.rust-lang.org/std/env/fn.var.html) para localizar o
executável.

Passar flags de seleção de alvos testará apenas os alvos
especificados.

Observe que as flags `--bin`, `--example`, `--test` e `--bench` também
suportam padrões glob comuns do Unix, como `*`, `?` e `[]`. No entanto, para evitar que o seu
shell expanda acidentalmente os padrões glob antes que o Cargo os processe, você deve
usar aspas simples ou aspas duplas ao redor de cada padrão glob.

<dl>

<dt class="option-term" id="option-cargo-test---lib"><a class="option-anchor" href="#option-cargo-test---lib"><code>--lib</code></a></dt>
<dd class="option-desc"><p>Testa a biblioteca do package.</p>
</dd>


<dt class="option-term" id="option-cargo-test---bin"><a class="option-anchor" href="#option-cargo-test---bin"><code>--bin</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Testa o binário especificado. Essa flag pode ser especificada várias vezes
e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-test---bins"><a class="option-anchor" href="#option-cargo-test---bins"><code>--bins</code></a></dt>
<dd class="option-desc"><p>Testa todos os alvos binários.</p>
</dd>


<dt class="option-term" id="option-cargo-test---example"><a class="option-anchor" href="#option-cargo-test---example"><code>--example</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Testa o exemplo especificado. Essa flag pode ser especificada várias vezes
e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-test---examples"><a class="option-anchor" href="#option-cargo-test---examples"><code>--examples</code></a></dt>
<dd class="option-desc"><p>Testa todos os alvos de exemplo.</p>
</dd>


<dt class="option-term" id="option-cargo-test---test"><a class="option-anchor" href="#option-cargo-test---test"><code>--test</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Testa o teste de integração especificado. Essa flag pode ser especificada
várias vezes e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-test---tests"><a class="option-anchor" href="#option-cargo-test---tests"><code>--tests</code></a></dt>
<dd class="option-desc"><p>Testa todos os alvos que têm a flag <code>test = true</code> definida no
manifesto. Por padrão, isso inclui a biblioteca e os binários compilados como
testes unitários, além dos testes de integração. Esteja ciente de que isso também compilará quaisquer
dependências necessárias, portanto o alvo de biblioteca pode ser compilado duas vezes (uma como
teste unitário e outra como dependência para binários, testes de integração, etc.).
Os alvos podem ser habilitados ou desabilitados definindo a flag <code>test</code> nas
configurações do manifesto para o alvo.</p>
</dd>


<dt class="option-term" id="option-cargo-test---bench"><a class="option-anchor" href="#option-cargo-test---bench"><code>--bench</code> <em>name</em>…</a></dt>
<dd class="option-desc"><p>Testa o benchmark especificado. Essa flag pode ser especificada várias
vezes e suporta padrões glob comuns do Unix.</p>
</dd>


<dt class="option-term" id="option-cargo-test---benches"><a class="option-anchor" href="#option-cargo-test---benches"><code>--benches</code></a></dt>
<dd class="option-desc"><p>Testa todos os alvos que têm a flag <code>bench = true</code>
definida no manifesto. Por padrão, isso inclui a biblioteca e os binários compilados
como benchmarks, além dos alvos de benchmark. Esteja ciente de que isso também compilará quaisquer
dependências necessárias, portanto o alvo de biblioteca pode ser compilado duas vezes (uma como
benchmark e outra como dependência para binários, benchmarks, etc.).
Os alvos podem ser habilitados ou desabilitados definindo a flag <code>bench</code> nas
configurações do manifesto para o alvo.</p>
</dd>


<dt class="option-term" id="option-cargo-test---all-targets"><a class="option-anchor" href="#option-cargo-test---all-targets"><code>--all-targets</code></a></dt>
<dd class="option-desc"><p>Testa todos os alvos. Isso equivale a especificar <code>--lib --bins --tests --benches --examples</code>.</p>
</dd>


</dl>

<dl>

<dt class="option-term" id="option-cargo-test---doc"><a class="option-anchor" href="#option-cargo-test---doc"><code>--doc</code></a></dt>
<dd class="option-desc"><p>Testa apenas a documentação da biblioteca. Essa opção não pode ser combinada com outras
opções de alvo.</p>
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

<dt class="option-term" id="option-cargo-test--F"><a class="option-anchor" href="#option-cargo-test--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-test---features"><a class="option-anchor" href="#option-cargo-test---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>Lista separada por espaços ou vírgulas de features a serem ativadas. Features de membros de
workspace podem ser habilitadas com a sintaxe <code>package-name/feature-name</code>. Essa flag pode
ser especificada várias vezes, o que habilita todas as features especificadas.</p>
</dd>


<dt class="option-term" id="option-cargo-test---all-features"><a class="option-anchor" href="#option-cargo-test---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>Ativa todas as features disponíveis de todos os packages selecionados.</p>
</dd>


<dt class="option-term" id="option-cargo-test---no-default-features"><a class="option-anchor" href="#option-cargo-test---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>Não ativa a feature <code>default</code> dos packages selecionados.</p>
</dd>


</dl>

<a id="compilation-options"></a>
### Opções de Compilação

<dl>

<dt class="option-term" id="option-cargo-test---target"><a class="option-anchor" href="#option-cargo-test---target"><code>--target</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>Testa para a arquitetura-alvo (<em>target</em>) especificada. A flag pode ser especificada várias vezes. O padrão é a arquitetura hospedeira (<em>host</em>). O formato geral da tupla é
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


<dt class="option-term" id="option-cargo-test---debug"><a class="option-anchor" href="#option-cargo-test---debug"><code>--debug</code></a></dt>
<dd class="option-desc"><p>Testa artefatos com o perfil <code>debug</code>, que habilita informações completas de depuração por padrão.
Veja também a opção <code>--profile</code> para escolher um perfil específico pelo nome.</p>
</dd>


<dt class="option-term" id="option-cargo-test--r"><a class="option-anchor" href="#option-cargo-test--r"><code>-r</code></a></dt>
<dt class="option-term" id="option-cargo-test---release"><a class="option-anchor" href="#option-cargo-test---release"><code>--release</code></a></dt>
<dd class="option-desc"><p>Testa artefatos otimizados com o perfil <code>release</code>.
Veja também a opção <code>--profile</code> para escolher um perfil específico pelo nome.</p>
</dd>


<dt class="option-term" id="option-cargo-test---profile"><a class="option-anchor" href="#option-cargo-test---profile"><code>--profile</code> <em>name</em></a></dt>
<dd class="option-desc"><p>Testa com o perfil fornecido.
Veja <a href="../reference/profiles.html">a referência</a> para mais detalhes sobre perfis.</p>
</dd>


<dt class="option-term" id="option-cargo-test---timings"><a class="option-anchor" href="#option-cargo-test---timings"><code>--timings</code></a></dt>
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
<dt class="option-term" id="option-cargo-test---target-dir"><a class="option-anchor" href="#option-cargo-test---target-dir"><code>--target-dir</code> <em>directory</em></a></dt>
<dd class="option-desc"><p>Diretório para todos os artefatos gerados e arquivos intermediários. Também pode ser
especificado com a variável de ambiente <code>CARGO_TARGET_DIR</code> ou com o
<a href="../reference/config.html">valor de configuração</a> <code>build.target-dir</code>.
O padrão é <code>target</code> na raiz do workspace.</p>
</dd>

</dl>

<a id="display-options"></a>
### Opções de Exibição

Por padrão, o test harness do Rust oculta a saída da execução dos testes para manter os
resultados legíveis. A saída dos testes pode ser recuperada (por exemplo, para depuração) passando
`--no-capture` para os binários de teste:

```console
cargo test -- --no-capture
```

<dl>

<dt class="option-term" id="option-cargo-test--v"><a class="option-anchor" href="#option-cargo-test--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-test---verbose"><a class="option-anchor" href="#option-cargo-test---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada (<em>verbose</em>). Pode ser especificado duas vezes para uma saída “muito detalhada”, que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-test--q"><a class="option-anchor" href="#option-cargo-test--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-test---quiet"><a class="option-anchor" href="#option-cargo-test---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-test---color"><a class="option-anchor" href="#option-cargo-test---color"><code>--color</code> <em>when</em></a></dt>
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


<dt class="option-term" id="option-cargo-test---message-format"><a class="option-anchor" href="#option-cargo-test---message-format"><code>--message-format</code> <em>fmt</em></a></dt>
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

<dt class="option-term" id="option-cargo-test---manifest-path"><a class="option-anchor" href="#option-cargo-test---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura o
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-test---ignore-rust-version"><a class="option-anchor" href="#option-cargo-test---ignore-rust-version"><code>--ignore-rust-version</code></a></dt>
<dd class="option-desc"><p>Ignora a especificação de <code>rust-version</code> nos packages.</p>
</dd>


<dt class="option-term" id="option-cargo-test---locked"><a class="option-anchor" href="#option-cargo-test---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-test---offline"><a class="option-anchor" href="#option-cargo-test---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-test---frozen"><a class="option-anchor" href="#option-cargo-test---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar <code>--locked</code> e <code>--offline</code> juntos.</p>
</dd>



</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-test-+toolchain"><a class="option-anchor" href="#option-cargo-test-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-test---config"><a class="option-anchor" href="#option-cargo-test---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Essa flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas na linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-test--C"><a class="option-anchor" href="#option-cargo-test--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
aspectos como onde o Cargo procura por padrão pelo manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Essa opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C caminho/para/meu-projeto build</code>.</p>
<p>Essa opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
nightly</a> e
exige a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-test--h"><a class="option-anchor" href="#option-cargo-test--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-test---help"><a class="option-anchor" href="#option-cargo-test---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-test--Z"><a class="option-anchor" href="#option-cargo-test--Z"><code>-Z</code> <em>flag</em></a></dt>
<dd class="option-desc"><p>Flags instáveis (exclusivas do canal nightly) para o Cargo. Execute <code>cargo -Z help</code> para detalhes.</p>
</dd>


</dl>

<a id="miscellaneous-options"></a>
### Opções Diversas

O argumento `--jobs` afeta a compilação do executável de teste, mas não
afeta quantas threads são usadas ao executar os testes. O test harness do Rust
inclui uma opção para controlar o número de threads usadas:

```console
cargo test -j 2 -- --test-threads=2
```

<dl>

<dt class="option-term" id="option-cargo-test--j"><a class="option-anchor" href="#option-cargo-test--j"><code>-j</code> <em>N</em></a></dt>
<dt class="option-term" id="option-cargo-test---jobs"><a class="option-anchor" href="#option-cargo-test---jobs"><code>--jobs</code> <em>N</em></a></dt>
<dd class="option-desc"><p>Número de tarefas (<em>jobs</em>) em paralelo a serem executadas. Também pode ser especificado com o
<a href="../reference/config.html">valor de configuração</a> <code>build.jobs</code>. O padrão é
o número de CPUs lógicas. Se for negativo, define o número máximo de
tarefas em paralelo como o número de CPUs lógicas mais o valor fornecido. Se
a string <code>default</code> for fornecida, redefine o valor para o padrão.
Não deve ser 0.</p>
</dd>

<dt class="option-term" id="option-cargo-test---future-incompat-report"><a class="option-anchor" href="#option-cargo-test---future-incompat-report"><code>--future-incompat-report</code></a></dt>
<dd class="option-desc"><p>Exibe um relatório de incompatibilidade futura para quaisquer avisos de incompatibilidade
futura produzidos durante a execução deste comando</p>
<p>Veja <a href="cargo-report.html">cargo-report(1)</a></p>
</dd>


</dl>

Embora `cargo test` envolva compilação, ele não fornece uma flag `--keep-going`.
Use `--no-fail-fast` para executar o máximo de testes possível sem parar na
primeira falha. Para "compilar" o máximo de testes possível, use `--tests` para
compilar os binários de teste separadamente. Por exemplo:

```console
cargo build --tests --keep-going
cargo test --tests --no-fail-fast
```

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

1. Executar todos os testes unitários e de integração do *package* atual:

   ```console
   cargo test
   ```

2. Executar apenas os testes cujos nomes correspondam a uma string de filtro:

   ```console
   cargo test name_filter
   ```

3. Executar apenas um teste específico dentro de um teste de integração específico:

   ```console
   cargo test --test int_test_name -- modname::test_name
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-bench(1)](cargo-bench.html), [tipos de testes](../reference/cargo-targets.html#tests), [como escrever testes](https://doc.rust-lang.org/rustc/tests/index.html)
