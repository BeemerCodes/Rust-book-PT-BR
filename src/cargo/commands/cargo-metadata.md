# cargo-metadata(1)

<a id="name"></a>
## NOME

cargo-metadata --- Metadados legíveis por máquina sobre o *package* atual

<a id="synopsis"></a>
## SINOPSE

`cargo metadata` [_opções_]

<a id="description"></a>
## DESCRIÇÃO

Emite JSON na saída padrão (`stdout`) contendo informações sobre os membros do *workspace* e
as dependências resolvidas do *package* atual.

O formato de saída está sujeito a alterações em versões futuras do Cargo. É
recomendável incluir a flag `--format-version` para tornar seu código preparado para o futuro
e garantir que a saída esteja no formato esperado. Para mais detalhes sobre as
expectativas, consulte ["Compatibilidade"](#compatibility).

Consulte o [crate cargo_metadata](https://crates.io/crates/cargo_metadata)
para uma API em Rust para ler os metadados.

<a id="output-format"></a>
## FORMATO DE SAÍDA

<a id="compatibility"></a>
### Compatibilidade

Dentro da mesma versão do formato de saída, a compatibilidade é mantida, exceto em
alguns cenários. A seguir está uma lista não exaustiva de alterações que não são
consideradas incompatíveis:

* **Adição de novos campos** — Novos campos serão adicionados quando necessário. Reservar essa possibilidade
  ajuda o Cargo a evoluir sem incrementar a versão do formato com muita frequência.
* **Adição de novos valores para campos semelhantes a enums** — O mesmo que adicionar novos campos. Mantém
  os metadados evoluindo sem estagnação.
* **Alteração de representações opacas** — As representações internas de alguns
  campos são detalhes de implementação. Por exemplo, campos relacionados a
  "Source ID" são tratados como identificadores opacos para diferenciar *packages* ou
  fontes. Os consumidores não devem depender dessas representações, a menos que especificado.

<a id="json-format"></a>
### Formato JSON

A saída JSON tem o seguinte formato:

```javascript
{
    /* Array com todos os packages no workspace.
       Também inclui todas as dependências habilitadas por features, a menos que --no-deps seja usado.
    */
    "packages": [
        {
            /* O nome do package. */
            "name": "my-package",
            /* A versão do package. */
            "version": "0.1.0",
            /* O ID do Package para referenciar o
               package dentro do documento e como argumento de `--package` para vários comandos
            */
            "id": "file:///path/to/my-package#0.1.0",
            /* O valor de license do manifesto, ou null. */
            "license": "MIT/Apache-2.0",
            /* O valor de license-file do manifesto, ou null. */
            "license_file": "LICENSE",
            /* O valor de description do manifesto, ou null. */
            "description": "Package description.",
            /* O Source ID do package, um identificador "opaco" que representa
               de onde um package é obtido. Veja "Compatibilidade" acima para
               a garantia de estabilidade.

               Isso é null para dependências de caminho e membros do workspace.

               Para outras dependências, é uma string no formato:
               - "registry+URL" para dependências baseadas em registry.
                 Exemplo: "registry+https://github.com/rust-lang/crates.io-index"
               - "git+URL" para dependências baseadas em git.
                 Exemplo: "git+https://github.com/rust-lang/cargo?rev=5e85ba14aaa20f8133863373404cb0af69eeef2c#5e85ba14aaa20f8133863373404cb0af69eeef2c"
               - "sparse+URL" para dependências de um registry esparso (sparse registry)
                 Exemplo: "sparse+https://my-sparse-registry.org"

               O valor após o `+` não é explicitamente definido, podendo mudar
               entre versões do Cargo e podendo não corresponder diretamente a outros
               itens, como definições de registry em um arquivo de configuração. Novos tipos
               de fonte podem ser adicionados no futuro, os quais terão identificadores com
               prefixos `+` diferentes.
            */
            "source": null,
            /* Array de dependências declaradas no manifesto do package. */
            "dependencies": [
                {
                    /* O nome da dependência. */
                    "name": "bitflags",
                    /* O Source ID da dependência. Pode ser null; veja a
                       descrição da fonte (source) do package.
                    */
                    "source": "registry+https://github.com/rust-lang/crates.io-index",
                    /* O requisito de versão da dependência.
                       Dependências sem um requisito de versão têm o valor "*".
                    */
                    "req": "^1.0",
                    /* O tipo da dependência.
                       "dev", "build", ou null para uma dependência normal.
                    */
                    "kind": null,
                    /* Se a dependência for renomeada, este é o novo nome para
                       a dependência como uma string. null se não for renomeada.
                    */
                    "rename": null,
                    /* Booleano indicando se esta é ou não uma dependência opcional. */
                    "optional": false,
                    /* Booleano indicando se as features padrão estão habilitadas. */
                    "uses_default_features": true,
                    /* Array de features habilitadas. */
                    "features": [],
                    /* A plataforma alvo para a dependência.
                       null se não for uma dependência específica de alvo.
                    */
                    "target": "cfg(windows)",
                    /* O caminho no sistema de arquivos para uma dependência de caminho local.
                       ausente se não for uma dependência de caminho.
                    */
                    "path": "/path/to/dep",
                    /* Uma string com a URL do registry de onde esta dependência provém.
                       Se não for especificado ou for null, a dependência vem do registry
                       padrão (crates.io).
                    */
                    "registry": null,
                    /* (instável) Flag booleana indicando se esta é ou não uma dependência
                       pública. Este campo está presente apenas quando
                       `-Zpublic-dependency` está habilitada.
                    */
                    "public": false
                }
            ],
            /* Array de alvos (targets) do Cargo. */
            "targets": [
                {
                    /* Array de tipos de alvo.
                       - alvos lib listam os valores `crate-type` do
                         manifesto, como "lib", "rlib", "dylib",
                         "proc-macro", etc. (padrão ["lib"])
                       - binário é ["bin"]
                       - exemplo é ["example"]
                       - teste de integração é ["test"]
                       - benchmark é ["bench"]
                       - script de build é ["custom-build"]
                    */
                    "kind": [
                        "bin"
                    ],
                    /* Array de tipos de crate.
                       - bibliotecas lib e example listam os valores `crate-type`
                         do manifesto, como "lib", "rlib", "dylib",
                         "proc-macro", etc. (padrão ["lib"])
                       - todos os outros tipos de alvo são ["bin"]
                    */
                    "crate_types": [
                        "bin"
                    ],
                    /* O nome do alvo.
                       Para alvos lib, hífens serão substituídos por sublinhados.
                    */
                    "name": "my-package",
                    /* Caminho absoluto para o arquivo-fonte raiz do alvo. */
                    "src_path": "/path/to/my-package/src/main.rs",
                    /* A edição do Rust do alvo.
                       O padrão é a edição do package.
                    */
                    "edition": "2018",
                    /* Array de features obrigatórias.
                       Esta propriedade não é incluída se nenhuma feature obrigatória estiver definida.
                    */
                    "required-features": ["feat1"],
                    /* Se o alvo deve ser documentado por `cargo doc`. */
                    "doc": true,
                    /* Se este alvo tem testes de documentação habilitados e
                       se o alvo é compatível com testes de documentação.
                    */
                    "doctest": false,
                    /* Se este alvo deve ser compilado e executado com `--test`
                    */
                    "test": true
                }
            ],
            /* Conjunto de features definidas para o package.
               Cada feature mapeia para um array de features ou dependências que
               ela habilita.
            */
            "features": {
                "default": [
                    "feat1"
                ],
                "feat1": [],
                "feat2": []
            },
            /* Caminho absoluto para o manifesto deste package. */
            "manifest_path": "/path/to/my-package/Cargo.toml",
            /* Metadados do package.
               É null se nenhum metadado for especificado.
            */
            "metadata": {
                "docs": {
                    "rs": {
                        "all-features": true
                    }
                }
            },
            /* Lista de registries nos quais este package pode ser publicado.
               A publicação é irrestrita se for null e proibida se for um array vazio. */
            "publish": [
                "crates-io"
            ],
            /* Array de autores do manifesto.
               Array vazio se nenhum autor for especificado.
            */
            "authors": [
                "Jane Doe <user@example.com>"
            ],
            /* Array de categorias do manifesto. */
            "categories": [
                "command-line-utilities"
            ],
            /* String opcional que é o binário padrão escolhido por cargo run. */
            "default_run": null,
            /* String opcional que é a versão mínima suportada do Rust */
            "rust_version": "1.56",
            /* Array de palavras-chave do manifesto. */
            "keywords": [
                "cli"
            ],
            /* O valor de readme do manifesto ou null se não especificado. */
            "readme": "README.md",
            /* O valor de repository do manifesto ou null se não especificado. */
            "repository": "https://github.com/rust-lang/cargo",
            /* O valor de homepage do manifesto ou null se não especificado. */
            "homepage": "https://rust-lang.org",
            /* O valor de documentation do manifesto ou null se não especificado. */
            "documentation": "https://doc.rust-lang.org/stable/std",
            /* A edição padrão do package.
               Note que alvos individuais podem ter edições diferentes.
            */
            "edition": "2018",
            /* String opcional que é o nome de uma biblioteca nativa à qual o package
               está sendo vinculado.
            */
            "links": null,
        }
    ],
    /* Array de membros do workspace.
       Cada entrada é o ID do Package para o package.
    */
    "workspace_members": [
        "file:///path/to/my-package#0.1.0",
    ],
    /* Array de membros padrão do workspace.
       Cada entrada é o ID do Package para o package.
    */
    "workspace_default_members": [
        "file:///path/to/my-package#0.1.0",
    ],
    // O grafo de dependências resolvido para todo o workspace. As features
    // habilitadas baseiam-se nas features habilitadas para o package "atual".
    // Dependências opcionais inativas não são listadas.
    //
    // É null se --no-deps for especificado.
    //
    // Por padrão, isso inclui todas as dependências para todas as plataformas alvo.
    // A flag `--filter-platform` pode ser usada para restringir a uma
    // tupla de alvo específica.
    "resolve": {
        /* Array de nós dentro do grafo de dependências.
           Cada nó é um package.
        */
        "nodes": [
            {
                /* O ID do Package deste nó. */
                "id": "file:///path/to/my-package#0.1.0",
                /* As dependências deste package, um array de IDs de Package. */
                "dependencies": [
                    "https://github.com/rust-lang/crates.io-index#bitflags@1.0.4"
                ],
                /* As dependências deste package. Esta é uma alternativa a
                   "dependencies" que contém informações adicionais. Em
                   particular, isso lida com dependências renomeadas.
                */
                "deps": [
                    {
                        /* O nome do alvo de biblioteca da dependência.
                           Se esta for uma dependência renomeada, este é o novo
                           nome.
                        */
                        "name": "bitflags",
                        /* O ID do Package da dependência. */
                        "pkg": "https://github.com/rust-lang/crates.io-index#bitflags@1.0.4"
                        /* Array de tipos de dependência. Adicionado no Cargo 1.40. */
                        "dep_kinds": [
                            {
                                /* O tipo da dependência.
                                   "dev", "build", ou null para uma dependência normal.
                                */
                                "kind": null,
                                /* A plataforma alvo para a dependência.
                                   null se não for uma dependência específica de alvo.
                                */
                                "target": "cfg(windows)"
                            }
                        ]
                    }
                ],
                /* Array de features habilitadas neste package. */
                "features": [
                    "default"
                ]
            }
        ],
        /* O package no diretório de trabalho atual (se --manifest-path não for informado).
           É null se houver um workspace virtual. Caso contrário, é
           o ID do Package do package.
        */
        "root": "file:///path/to/my-package#0.1.0",
    },
    /* O caminho absoluto para o diretório target onde o Cargo coloca sua saída. */
    "target_directory": "/path/to/my-package/target",
    /* O caminho absoluto para o diretório de build onde o Cargo coloca artefatos de build intermediários. (instável) */
    "build_directory": "/path/to/my-package/build-dir",
    /* A versão do esquema para esta estrutura de metadados.
       Isso será alterado caso mudanças incompatíveis sejam feitas algum dia.
    */
    "version": 1,
    /* O caminho absoluto para a raiz do workspace. */
    "workspace_root": "/path/to/my-package"
    /* Metadados do workspace.
       É null se nenhum metadado for especificado. */
    "metadata": {
        "docs": {
            "rs": {
                "all-features": true
            }
        }
    }
}
```

Notas:
- Para a sintaxe do campo `"id"`, consulte [Especificações de ID de Package][Package ID Specifications] na referência.

<a id="options"></a>
## OPÇÕES

<a id="output-options"></a>
### Opções de Saída

<dl>

<dt class="option-term" id="option-cargo-metadata---no-deps"><a class="option-anchor" href="#option-cargo-metadata---no-deps"><code>--no-deps</code></a></dt>
<dd class="option-desc"><p>Emite informações apenas sobre os membros do <em>workspace</em> e não obtém
dependências.</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---format-version"><a class="option-anchor" href="#option-cargo-metadata---format-version"><code>--format-version</code> <em>version</em></a></dt>
<dd class="option-desc"><p>Especifica a versão do formato de saída a ser usada. Atualmente, <code>1</code> é o único
valor possível.</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---filter-platform"><a class="option-anchor" href="#option-cargo-metadata---filter-platform"><code>--filter-platform</code> <em>tuple</em></a></dt>
<dd class="option-desc"><p>Filtra a saída de <code>resolve</code> para incluir apenas dependências para a
<a href="../appendix/glossary.html#target">tupla de alvo (<em>target tuple</em>)</a> fornecida.
Um literal <code>"host-tuple"</code> pode ser usado, o qual será internamente substituído pelo alvo do hospedeiro.
Sem esta flag, o <code>resolve</code> inclui todos os alvos.</p>
<p>Note que as dependências listadas no array “packages” ainda incluem todas as
dependências. Cada definição de <em>package</em> pretende ser uma reprodução
inalterada das informações contidas no <code>Cargo.toml</code>.</p>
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

<dt class="option-term" id="option-cargo-metadata--F"><a class="option-anchor" href="#option-cargo-metadata--F"><code>-F</code> <em>features</em></a></dt>
<dt class="option-term" id="option-cargo-metadata---features"><a class="option-anchor" href="#option-cargo-metadata---features"><code>--features</code> <em>features</em></a></dt>
<dd class="option-desc"><p>Lista separada por espaço ou vírgula de <em>features</em> para ativar. As <em>features</em> de membros do
<em>workspace</em> podem ser habilitadas com a sintaxe <code>package-name/feature-name</code>. Esta flag pode
ser especificada várias vezes, o que habilita todas as <em>features</em> especificadas.</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---all-features"><a class="option-anchor" href="#option-cargo-metadata---all-features"><code>--all-features</code></a></dt>
<dd class="option-desc"><p>Ativa todas as <em>features</em> disponíveis de todos os <em>packages</em> selecionados.</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---no-default-features"><a class="option-anchor" href="#option-cargo-metadata---no-default-features"><code>--no-default-features</code></a></dt>
<dd class="option-desc"><p>Não ativa a <em>feature</em> <code>default</code> dos <em>packages</em> selecionados.</p>
</dd>


</dl>

<a id="display-options"></a>
### Opções de Exibição

<dl>
<dt class="option-term" id="option-cargo-metadata--v"><a class="option-anchor" href="#option-cargo-metadata--v"><code>-v</code></a></dt>
<dt class="option-term" id="option-cargo-metadata---verbose"><a class="option-anchor" href="#option-cargo-metadata---verbose"><code>--verbose</code></a></dt>
<dd class="option-desc"><p>Usa saída detalhada. Pode ser especificado duas vezes para uma saída “muito detalhada”, que
inclui informações extras como avisos de dependências e saída de scripts de build.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.verbose</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-metadata--q"><a class="option-anchor" href="#option-cargo-metadata--q"><code>-q</code></a></dt>
<dt class="option-term" id="option-cargo-metadata---quiet"><a class="option-anchor" href="#option-cargo-metadata---quiet"><code>--quiet</code></a></dt>
<dd class="option-desc"><p>Não imprime mensagens de log do Cargo.
Também pode ser especificado com o <a href="../reference/config.html">valor de configuração</a>
<code>term.quiet</code>.</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---color"><a class="option-anchor" href="#option-cargo-metadata---color"><code>--color</code> <em>when</em></a></dt>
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

<a id="manifest-options"></a>
### Opções de Manifesto

<dl>
<dt class="option-term" id="option-cargo-metadata---manifest-path"><a class="option-anchor" href="#option-cargo-metadata---manifest-path"><code>--manifest-path</code> <em>path</em></a></dt>
<dd class="option-desc"><p>Caminho para o arquivo <code>Cargo.toml</code>. Por padrão, o Cargo procura pelo
arquivo <code>Cargo.toml</code> no diretório atual ou em qualquer diretório pai.</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---locked"><a class="option-anchor" href="#option-cargo-metadata---locked"><code>--locked</code></a></dt>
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


<dt class="option-term" id="option-cargo-metadata---offline"><a class="option-anchor" href="#option-cargo-metadata---offline"><code>--offline</code></a></dt>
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


<dt class="option-term" id="option-cargo-metadata---frozen"><a class="option-anchor" href="#option-cargo-metadata---frozen"><code>--frozen</code></a></dt>
<dd class="option-desc"><p>Equivalente a especificar tanto <code>--locked</code> quanto <code>--offline</code>.</p>
</dd>


</dl>

<a id="common-options"></a>
### Opções Comuns

<dl>

<dt class="option-term" id="option-cargo-metadata-+toolchain"><a class="option-anchor" href="#option-cargo-metadata-+toolchain"><code>+</code><em>toolchain</em></a></dt>
<dd class="option-desc"><p>Se o Cargo tiver sido instalado com o rustup e o primeiro argumento para <code>cargo</code>
começar com <code>+</code>, ele será interpretado como um nome de toolchain do rustup (como
<code>+stable</code> ou <code>+nightly</code>).
Consulte a <a href="https://rust-lang.github.io/rustup/overrides.html">documentação do rustup</a>
para mais informações sobre como funcionam as sobrescritas de toolchain.</p>
</dd>


<dt class="option-term" id="option-cargo-metadata---config"><a class="option-anchor" href="#option-cargo-metadata---config"><code>--config</code> <em>KEY=VALUE</em> ou <em>PATH</em></a></dt>
<dd class="option-desc"><p>Sobrescreve um valor de configuração do Cargo. O argumento deve estar na sintaxe TOML de <code>KEY=VALUE</code>,
ou ser fornecido como um caminho para um arquivo de configuração extra. Esta flag pode ser especificada várias vezes.
Consulte a <a href="../reference/config.html#command-line-overrides">seção de sobrescritas de linha de comando</a> para mais informações.</p>
</dd>


<dt class="option-term" id="option-cargo-metadata--C"><a class="option-anchor" href="#option-cargo-metadata--C"><code>-C</code> <em>PATH</em></a></dt>
<dd class="option-desc"><p>Altera o diretório de trabalho atual antes de executar quaisquer operações especificadas. Isso afeta
aspectos como onde o Cargo procura por padrão pelo manifesto do projeto (<code>Cargo.toml</code>), bem como
os diretórios pesquisados para descobrir <code>.cargo/config.toml</code>, por exemplo. Esta opção deve
aparecer antes do nome do comando, por exemplo <code>cargo -C path/to/my-project build</code>.</p>
<p>Esta opção está disponível apenas no <a href="../../appendix-07-nightly-rust.html">canal
<em>nightly</em></a> e
requer a flag <code>-Z unstable-options</code> para ser habilitada (veja
<a href="https://github.com/rust-lang/cargo/issues/10098">#10098</a>).</p>
</dd>


<dt class="option-term" id="option-cargo-metadata--h"><a class="option-anchor" href="#option-cargo-metadata--h"><code>-h</code></a></dt>
<dt class="option-term" id="option-cargo-metadata---help"><a class="option-anchor" href="#option-cargo-metadata---help"><code>--help</code></a></dt>
<dd class="option-desc"><p>Imprime informações de ajuda.</p>
</dd>


<dt class="option-term" id="option-cargo-metadata--Z"><a class="option-anchor" href="#option-cargo-metadata--Z"><code>-Z</code> <em>flag</em></a></dt>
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

1. Emitir JSON sobre o *package* atual:

   ```console
   cargo metadata --format-version=1
   ```

<a id="see-also"></a>
## VEJA TAMBÉM

[cargo(1)](cargo.html), [cargo-pkgid(1)](cargo-pkgid.html), [Especificações de ID de Package][Package ID Specifications], [Mensagens JSON][JSON messages]

[Package ID Specifications]: ../reference/pkgid-spec.html
[JSON messages]: ../reference/external-tools.html#json-messages
