<a id="source-replacement"></a>
# Substituição de Fontes

Este documento trata do redirecionamento da comunicação com [*registries*][registries]
ou repositórios de [dependências baseadas em git][git-based dependencies] para outra fonte de dados, como um
servidor espelhando o *registry* original ou uma cópia local exata.

Se você deseja aplicar *patch* em dependências individuais, consulte a seção [sobrescrevendo dependências][overriding dependencies] desta
documentação. Se você deseja controlar como o Cargo faz requisições de rede, consulte as configurações [`[http]`](config.md#http)
e [`[net]`](config.md#net).

Uma *fonte* (*source*) é um provedor que contém *crates* que podem ser incluídos como
dependências para um *package*. O Cargo suporta a capacidade de **substituir uma fonte
por outra** para expressar estratégias como:

* *Vendoring* --- fontes personalizadas podem ser definidas para representar *crates* no sistema de arquivos
  local. Essas fontes são subconjuntos da fonte que estão substituindo e
  podem ser incluídas no controle de versão dos *packages*, se necessário.

* Espelhamento (*Mirroring*) --- fontes podem ser substituídas por uma versão equivalente que atua como um
  cache para o próprio crates.io.

O Cargo parte de uma premissa fundamental sobre a substituição de fontes de que o código-fonte é
exatamente o mesmo em ambas as fontes. Observe que isso também significa que
uma fonte substituta não tem permissão para conter *crates* que não estejam presentes na
fonte original.

Como consequência, a substituição de fontes não é apropriada para situações como
aplicar *patch* em uma dependência ou usar um *registry* privado. O Cargo suporta aplicar *patch*
em dependências por meio do uso da [chave `[patch]`][overriding dependencies], e o suporte a *registries* privados é descrito no [capítulo Registries][registries].

Ao usar substituição de fontes, executar comandos que precisam
contatar o *registry* diretamente[^1] exige passar a opção `--registry`. Isso ajuda a evitar
qualquer ambiguidade sobre qual *registry* contatar e usará o token de autenticação
para o *registry* especificado.

[^1]: Exemplos desses comandos estão em [Comandos de Publicação][Publishing Commands].

[Publishing Commands]: ../commands/publishing-commands.md
[overriding dependencies]: overriding-dependencies.md
[registries]: registries.md

<a id="configuration"></a>
## Configuração

A configuração de fontes substitutas é feita por meio do [`.cargo/config.toml`][config]
e o conjunto completo de chaves disponíveis é:

```toml
# A tabela `source` é onde todas as chaves relacionadas à substituição de fontes
# são armazenadas.
[source]

# Sob a tabela `source` há diversas outras tabelas cujas chaves são um
# nome para a respectiva fonte. Por exemplo, esta seção define uma nova
# fonte, chamada `my-vendor-source`, que vem de um diretório
# localizado em `vendor` relativo ao diretório que contém este arquivo `.cargo/config.toml`
[source.my-vendor-source]
directory = "vendor"

# A fonte padrão do crates.io para crates está disponível sob o nome
# "crates-io", e aqui usamos a chave `replace-with` para indicar que ela é
# substituída pela nossa fonte acima.
#
# A chave `replace-with` também pode referenciar um nome de registry alternativo
# definido na tabela `[registries]`.
[source.crates-io]
replace-with = "my-vendor-source"

# Cada fonte tem sua própria tabela onde a chave é o nome da fonte
[source.the-source-name]

# Indica que `the-source-name` será substituída por `another-source`,
# definida em outro lugar
replace-with = "another-source"

# Diversos tipos de fontes podem ser especificados (descritos em mais detalhes abaixo):
registry = "https://example.com/path/to/index"
local-registry = "path/to/registry"
directory = "path/to/vendor"

# Fontes Git também podem especificar opcionalmente um branch/tag/rev
git = "https://example.com/path/to/repo"
# branch = "master"
# tag = "v1.0.1"
# rev = "313f44e8"
```

[config]: config.md

<a id="registry-sources"></a>
## Fontes de *Registry*

Uma "fonte de *registry*" é aquela que funciona como o próprio crates.io. Trata-se de um índice
que está em conformidade com a especificação em https://doc.rust-lang.org/cargo/reference/registry-index.html
com um arquivo de configuração indicando de onde baixar os *crates*.

Fontes de *registry* podem usar [tanto o protocolo git quanto o protocolo HTTP esparso][protocols]:

```toml
# Protocolo Git
registry = "ssh://git@example.com/path/to/index.git"

# Protocolo HTTP esparso
registry = "sparse+https://example.com/path/to/index"

# Protocolo git sobre HTTPS
registry = "https://example.com/path/to/index"
```

[protocols]: registries.md#registry-protocols

[crates.io index]: registry-index.md

<a id="local-registry-sources"></a>
## Fontes de *Registry* Local

Uma "fonte de *registry* local" destina-se a ser um subconjunto de outra fonte de
*registry*, porém disponível no sistema de arquivos local (também conhecido como *vendoring*). *Registries* locais
são baixados antecipadamente, normalmente sincronizados com um `Cargo.lock`, e são
compostos por um conjunto de arquivos `*.crate` e um índice como o de um *registry* normal.

A principal maneira de gerenciar e criar fontes de *registry* locais é por meio do
subcomando [`cargo-local-registry`][cargo-local-registry],
[disponível no crates.io][cargo-local-registry], que pode ser instalado com
`cargo install --locked cargo-local-registry`.

[cargo-local-registry]: https://crates.io/crates/cargo-local-registry

*Registries* locais ficam contidos em um único diretório e contêm vários
arquivos `*.crate` baixados do crates.io, bem como um diretório `index` com
o mesmo formato do projeto crates.io-index (populado apenas com entradas para
os *crates* que estão presentes).

<a id="directory-sources"></a>
## Fontes de Diretório

Uma "fonte de diretório" é semelhante a uma fonte de *registry* local, na qual contém uma
série de *crates* disponíveis no sistema de arquivos local, adequada para *vendoring* de
dependências. Fontes de diretório são gerenciadas principalmente pelo subcomando `cargo vendor`.

Entretanto, fontes de diretório diferem de *registries* locais por conterem
a versão descompactada dos arquivos `*.crate`, tornando mais adequado em algumas
situações incluir tudo no controle de versão. Uma fonte de diretório é apenas um
diretório contendo vários outros diretórios que contêm o código-fonte
dos *crates* (a versão descompactada dos arquivos `*.crate`). Atualmente, nenhuma restrição
é imposta ao nome de cada diretório.

Cada *crate* em uma fonte de diretório também possui um arquivo de metadados associado,
`.cargo-checksum.json`, para proteger contra modificações acidentais.
Ele não é um mecanismo de segurança e não protege contra alterações maliciosas.

<a id="git-sources"></a>
## Fontes Git

Fontes Git representam repositórios usados por [dependências baseadas em git][git-based dependencies]. Elas são
usadas para especificar quais dependências baseadas em git devem ser substituídas por fontes alternativas.

Fontes Git *não* estão relacionadas aos [*registries* git][protocols]
e não podem ser usadas para substituir fontes de *registry*.

[git-based dependencies]: specifying-dependencies.md#specifying-dependencies-from-git-repositories
