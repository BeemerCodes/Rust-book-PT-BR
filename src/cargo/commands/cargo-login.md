# cargo-login(1)

<a id="name"></a>
## NOME

cargo-login --- Faz login em um *registry*

<a id="synopsis"></a>
## SINOPSE

`cargo login` [_opções_] [`--` _args_]

<a id="description"></a>
## DESCRIÇÃO

Este comando executará um provedor de credenciais para salvar um token, de modo que comandos
que exigem autenticação, como [cargo-publish(1)](cargo-publish.html), sejam
autenticados automaticamente.

Todos os argumentos após os dois traços (`--`) são passados para o provedor de credenciais.

Para o provedor de credenciais padrão `cargo:token`, o token é salvo
em `$CARGO_HOME/credentials.toml`. `CARGO_HOME` assume por padrão `.cargo`
no seu diretório pessoal (*home*).

Se um *registry* tiver um provedor de credenciais (`credential-provider`) especificado, ele será usado. Caso contrário,
os provedores do valor de configuração `registry.global-credential-providers` serão
tentados, começando pelo final da lista.

O _token_ será lido da entrada padrão (`stdin`).

O token de API para o crates.io pode ser obtido em <https://crates.io/me>.

Tenha o cuidado de manter o token em segredo; ele não deve ser compartilhado com mais ninguém.

<a id="options"></a>
## OPÇÕES

<a id="login-options"></a>
### Opções de Login

<dl>
<dt class="option-term" id="option-cargo-login---registry"><a class="option-anchor" href="#option-cargo-login---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>Nome do <em>registry</em> a ser usado. Os nomes de <em>registries</em> são definidos nos <a href="../reference/config.html">arquivos
de configuração do Cargo</a>. Se não for especificado, é usado o <em>registry</em> padrão,
que é definido pela chave de configuração <code>registry.default</code>, cujo valor padrão é
<code>crates-io</code>.</p>
</dd>

</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>
<dt class="option-term" id="option-cargo-login--v"><a class="option-anchor" href="#option-cargo-login--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-login---verbose"><a class="option-anchor" href="#option-cargo-login---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada” (<em>very verbose</em>), que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-login--q"><a class="option-anchor" href="#option-cargo-login--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-login---quiet"><a class="option-anchor" href="#option-cargo-login---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-login---color"><a class="option-anchor" href="#option-cargo-login---color"><code>--color</code> <em>when</em></a></dt>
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

<dt class="option-term" id="option-cargo-login-+toolchain"><a class="option-anchor" href="#option-cargo-login-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o <code>rustup</code> e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de <em>toolchain</em> do <code>rustup</code> (como
<code>+stable</code> ou <code>+nightly</code>).
Veja a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de <em>toolchain</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-login---config"><a class="option-anchor" href="#option-cargo-login---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Veja a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas pela linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-login--C"><a class="option-anchor" href="#option-cargo-login--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
coisas como onde o Cargo procura por padrão o manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-login--h"><a class="option-anchor" href="#option-cargo-login--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-login---help"><a class="option-anchor" href="#option-cargo-login---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-login--Z"><a class="option-anchor" href="#option-cargo-login--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. Salva o token para o *registry* padrão:

   ```console
   cargo login
   ```

2. Salva o token para um *registry* específico:

   ```console
   cargo login --registry my-registry
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-logout(1)](cargo-logout.html), [cargo-publish(1)](cargo-publish.html)
