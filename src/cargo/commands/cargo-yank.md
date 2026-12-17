# cargo-yank(1)

<a id="name"></a>
## NOME

cargo-yank --- Remove do índice um *crate* já enviado

<a id="synopsis"></a>
## SINOPSE

`cargo yank` [_opções_] _crate_@_versão_\
`cargo yank` [_opções_] `--version` _versão_ [_crate_]

<a id="description"></a>
## DESCRIÇÃO

O comando yank remove a versão de um *crate* publicado anteriormente do
índice do servidor. Este comando não exclui nenhum dado, e o *crate*
continuará disponível para download por meio do link de download do *registry*.

O Cargo não usará uma versão marcada com yank (*yanked*) para nenhum projeto novo ou checkout sem um
*lockfile* pré-existente, e gerará um erro se não houver mais
nenhuma versão compatível para o seu *crate*.

Este comando exige que você esteja autenticado com a opção `--token`
ou usando [cargo-login(1)](cargo-login.html).

Se o nome do *crate* não for especificado, será usado o nome do *package* do
diretório atual.

<a id="how-yank-works"></a>
### Como funciona o yank

Por exemplo, o *crate* `foo` publicou a versão `1.5.0` e outro *crate* `bar`
declarou uma dependência na versão `foo = "1.5"`. Agora `foo` lança uma nova versão,
incompatível segundo o SemVer, `2.0.0`, e encontra um problema crítico na `1.5.0`.
Se a `1.5.0` sofrer yank, nenhum projeto novo ou checkout sem um *lockfile* existente
conseguirá usar o *crate* `bar`, pois ele depende de `1.5`.

Nesse caso, os mantenedores de `foo` devem primeiro publicar uma versão compatível segundo o SemVer,
como `1.5.1`, antes de fazer yank da `1.5.0`, para que `bar` e todos os projetos
que dependem de `bar` continuem funcionando.

Como outro exemplo, considere um *crate* `bar` com as versões publicadas `1.5.0`,
`1.5.1`, `1.5.2`, `2.0.0` e `3.0.0`. A tabela a seguir identifica as
versões que o Cargo poderia usar na ausência de um *lockfile* para diferentes requisitos SemVer,
após um determinado lançamento sofrer yank:

| Versão com yank / Requisito SemVer | `bar = "1.5.0"`                 | `bar = "=1.5.0"` | `bar = "2.0.0"`  |
|------------------------------------|---------------------------------|------------------|------------------|
| `1.5.0`                            | Usa `1.5.1` ou `1.5.2`          | **Retorna Erro** | Usa `2.0.0`      |
| `1.5.1`                            | Usa `1.5.0` ou `1.5.2`          | Usa `1.5.0`      | Usa `2.0.0`      |
| `2.0.0`                            | Usa `1.5.0`, `1.5.1` ou `1.5.2` | Usa `1.5.0`      | **Retorna Erro** |

<a id="when-to-yank"></a>
### Quando fazer yank

*Crates* só devem sofrer yank em circunstâncias excepcionais, por exemplo, uma
publicação acidental, quebras involuntárias de SemVer ou um *crate* significativamente
quebrado e inutilizável. No caso de vulnerabilidades de segurança, o [RustSec]
costuma ser um mecanismo menos disruptivo para informar os usuários e incentivá-los
a atualizar, além de evitar a possibilidade de interrupção significativa *downstream*
independentemente da suscetibilidade à vulnerabilidade em questão.

Um fluxo de trabalho comum é fazer yank de um *crate* após já ter publicado uma versão compatível
segundo o SemVer, para reduzir a probabilidade de impedir que *crates* dependentes
sejam compilados.

Ao lidar com problemas de direitos autorais, licenciamento ou dados pessoais em um *crate*
publicado, apenas fazer yank pode não ser suficiente. Nesses casos, entre em contato com os mantenedores
do *registry* que você utilizou. Para o crates.io, consulte suas [políticas] e entre em contato
pelo e-mail <help@crates.io>.

Se credenciais tiverem sido vazadas, a ação recomendada é revogá-las
imediatamente. Uma vez que um *crate* tenha sido publicado, é impossível determinar
se as credenciais vazadas foram copiadas. O yank apenas impede que o Cargo
selecione essa versão ao resolver dependências por padrão. *Lockfiles* existentes
ou downloads diretos não são afetados, portanto o yank não pode impedir a propagação
adicional das credenciais vazadas.

[RustSec]: https://rustsec.org/
[políticas]: https://crates.io/policies

<a id="options"></a>
## OPÇÕES

<a id="yank-options"></a>
### Opções de Yank

<dl>

<dt class="option-term" id="option-cargo-yank---vers"><a class="option-anchor" href="#option-cargo-yank---vers"><code>--vers</code> <em>version</em></a></dt>
<dt class="option-term" id="option-cargo-yank---version"><a class="option-anchor" href="#option-cargo-yank---version"><code>--version</code> <em>version</em></a></dt>
<dd class="option-desc"><p>A versão para fazer ou desfazer o yank.</p>
</dd>


<dt class="option-term" id="option-cargo-yank---undo"><a class="option-anchor" href="#option-cargo-yank---undo"><code>--undo</code></a></dt>
<dd class="option-desc"><p>Desfaz um yank, colocando uma versão de volta no índice.</p>
</dd>


<dt class="option-term" id="option-cargo-yank---token"><a class="option-anchor" href="#option-cargo-yank---token"><code>--token</code> <em>token</em></a></dt>
<dd class="option-desc"><p>Token de API a ser usado na autenticação. Isso sobrescreve o token armazenado no
arquivo de credenciais (criado pelo <a href="cargo-login.html">cargo-login(1)</a>).</p>
<p>As variáveis de ambiente de <a href="../reference/config.html">configuração do Cargo</a> podem ser
usadas para sobrescrever os tokens armazenados no arquivo de credenciais. O token para o
crates.io pode ser especificado com a variável de ambiente <code>CARGO_REGISTRY_TOKEN</code>.
Tokens para outros <em>registries</em> podem ser especificados com variáveis de ambiente
no formato <code>CARGO_REGISTRIES_NAME_TOKEN</code>, onde <code>NAME</code> é o nome
do <em>registry</em> em letras maiúsculas.</p>
</dd>


<dt class="option-term" id="option-cargo-yank---index"><a class="option-anchor" href="#option-cargo-yank---index"><code>--index</code> <em>index</em></a></dt>
<dd class="option-desc"><p>A URL do índice do <em>registry</em> a ser usado.</p>
</dd>


<dt class="option-term" id="option-cargo-yank---registry"><a class="option-anchor" href="#option-cargo-yank---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>Nome do <em>registry</em> a ser usado. Os nomes de <em>registries</em> são definidos nos <a href="../reference/config.html">arquivos
de configuração do Cargo</a>. Se não for especificado, é usado o <em>registry</em> padrão,
que é definido pela chave de configuração <code>registry.default</code>, cujo valor padrão é
<code>crates-io</code>.</p>
</dd>


</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>

<dt class="option-term" id="option-cargo-yank--v"><a class="option-anchor" href="#option-cargo-yank--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-yank---verbose"><a class="option-anchor" href="#option-cargo-yank---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada” (<em>very verbose</em>), que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-yank--q"><a class="option-anchor" href="#option-cargo-yank--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-yank---quiet"><a class="option-anchor" href="#option-cargo-yank---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-yank---color"><a class="option-anchor" href="#option-cargo-yank---color"><code>--color</code> <em>when</em></a></dt>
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

<dt class="option-term" id="option-cargo-yank-+toolchain"><a class="option-anchor" href="#option-cargo-yank-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o <code>rustup</code> e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de <em>toolchain</em> do <code>rustup</code> (como
<code>+stable</code> ou <code>+nightly</code>).
Veja a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de <em>toolchain</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-yank---config"><a class="option-anchor" href="#option-cargo-yank---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Veja a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas pela linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-yank--C"><a class="option-anchor" href="#option-cargo-yank--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
coisas como onde o Cargo procura por padrão o manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-yank--h"><a class="option-anchor" href="#option-cargo-yank--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-yank---help"><a class="option-anchor" href="#option-cargo-yank---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-yank--Z"><a class="option-anchor" href="#option-cargo-yank--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. Faz yank de um *crate* do índice:

   ```console
   cargo yank foo@1.0.7
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-login(1)](cargo-login.html), [cargo-publish(1)](cargo-publish.html)
