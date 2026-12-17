# cargo-logout(1)

<a id="name"></a>
## NOME

cargo-logout --- Remove localmente um token de API do *registry*

<a id="synopsis"></a>
## SINOPSE

`cargo logout` [_opções_]

<a id="description"></a>
## DESCRIÇÃO

Este comando executará um provedor de credenciais para remover um token salvo.

Para o provedor de credenciais padrão `cargo:token`, as credenciais são armazenadas
em `$CARGO_HOME/credentials.toml`, onde `$CARGO_HOME` assume por padrão `.cargo`
no seu diretório pessoal (*home*).

Se um *registry* tiver um provedor de credenciais (`credential-provider`) especificado, ele será usado. Caso contrário,
os provedores do valor de configuração `registry.global-credential-providers` serão
tentados, começando pelo final da lista.

Se `--registry` não for especificado, as credenciais para o *registry* padrão
serão removidas (configurado por
[`registry.default`](../reference/config.html#registrydefault), cujo padrão
é <https://crates.io/>).

Isso não revogará o token no servidor. Se você precisar revogar o token,
visite o site do *registry* e siga suas instruções (veja
<https://crates.io/me> para revogar o token de <https://crates.io/>).

<a id="options"></a>
## OPÇÕES

<a id="logout-options"></a>
### Opções de Logout

<dl>
<dt class="option-term" id="option-cargo-logout---registry"><a class="option-anchor" href="#option-cargo-logout---registry"><code>--registry</code> <em>registry</em></a></dt>
<dd class="option-desc"><p>Nome do <em>registry</em> a ser usado. Os nomes de <em>registries</em> são definidos nos <a href="../reference/config.html">arquivos
de configuração do Cargo</a>. Se não for especificado, é usado o <em>registry</em> padrão,
que é definido pela chave de configuração <code>registry.default</code>, cujo valor padrão é
<code>crates-io</code>.</p>
</dd>

</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>
<dt class="option-term" id="option-cargo-logout--v"><a class="option-anchor" href="#option-cargo-logout--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-logout---verbose"><a class="option-anchor" href="#option-cargo-logout---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada” (<em>very verbose</em>), que
inclui informações extras, como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-logout--q"><a class="option-anchor" href="#option-cargo-logout--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-logout---quiet"><a class="option-anchor" href="#option-cargo-logout---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-logout---color"><a class="option-anchor" href="#option-cargo-logout---color"><code>--color</code> <em>when</em></a></dt>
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

<dt class="option-term" id="option-cargo-logout-+toolchain"><a class="option-anchor" href="#option-cargo-logout-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o <code>rustup</code> e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de <em>toolchain</em> do <code>rustup</code> (como
<code>+stable</code> ou <code>+nightly</code>).
Veja a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de <em>toolchain</em>.</p>
</dd>


<dt class="option-term" id="option-cargo-logout---config"><a class="option-anchor" href="#option-cargo-logout---config"><code>--config</code> <em>KEY=VALUE</em> or <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Veja a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas pela linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-logout--C"><a class="option-anchor" href="#option-cargo-logout--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
coisas como onde o Cargo procura por padrão o manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-logout--h"><a class="option-anchor" href="#option-cargo-logout--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-logout---help"><a class="option-anchor" href="#option-cargo-logout---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-logout--Z"><a class="option-anchor" href="#option-cargo-logout--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. Remove o token do *registry* padrão:

   ```console
   cargo logout
   ```

2. Remove o token para um *registry* específico:

   ```console
   cargo logout --registry my-registry
   ```

<a id="see-also"></a>
## VEJA TAMBÉM
[cargo(1)](cargo.html), [cargo-login(1)](cargo-login.html)
