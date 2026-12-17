<a id="publishing-on-cratesio"></a>
# Publicando no crates.io

Depois de ter uma biblioteca que você gostaria de compartilhar com o mundo, é hora de
publicá-la no [crates.io]! Publicar um *crate* é quando uma versão
específica é enviada para ser hospedada no [crates.io].

Tenha cuidado ao publicar um *crate*, pois uma publicação é
[geralmente permanente](https://crates.io/policies#package-ownership).
A versão nunca pode ser sobrescrita, e o código não pode ser excluído. Não há
limite para o número de versões que podem ser publicadas, no entanto.

<a id="before-your-first-publish"></a>
## Antes da sua primeira publicação

Antes de tudo, você precisará de uma conta no [crates.io] para obter
um token de API. Para fazer isso, [visite a página inicial][crates.io] e faça login por meio de uma conta do GitHub
(obrigatório por enquanto). Você também precisará fornecer e verificar seu endereço de
e-mail na página [Configurações da Conta](https://crates.io/settings/profile). Feito isso,
[crie um token de API](https://crates.io/settings/tokens) e certifique-se de
copiá-lo. Depois que você sair da página, não poderá vê-lo novamente.

Em seguida, execute o comando [`cargo login`].

```console
$ cargo login
```

Então, no prompt, insira o token especificado.
```console
please paste the API Token found on https://crates.io/me below
abcdefghijklmnopqrstuvwxyz012345
```

Esse comando informará seu token de API ao Cargo e o armazenará localmente no seu
`~/.cargo/credentials.toml`. Note que esse token é um **segredo** e não deve ser
compartilhado com mais ninguém. Se ele vazar por qualquer motivo, você deve revogá-lo
imediatamente.

> **Nota:** O comando [`cargo logout`] pode ser usado para remover o token de
> `credentials.toml`. Isso pode ser útil se você não precisar mais que ele fique armazenado na
> máquina local.

<a id="before-publishing-a-new-crate"></a>
## Antes de publicar um novo crate

Tenha em mente que os nomes de *crates* no [crates.io] são alocados por ordem de
chegada. Uma vez que um nome de *crate* é ocupado, ele não pode ser usado por outro *crate*.

Confira os [metadados que você pode especificar](manifest.md) no `Cargo.toml` para
garantir que o seu *crate* possa ser encontrado com mais facilidade! Antes de publicar, certifique-se
de ter preenchido os seguintes campos:

- [`license` ou `license-file`][`license` or `license-file`]
- [`description`]
- [`homepage`]
- [`repository`]
- [`readme`]

Também é uma boa ideia incluir algumas [`keywords`] e [`categories`],
embora não sejam obrigatórias.

Se você estiver publicando uma biblioteca, também pode consultar as [Diretrizes de API do Rust (Rust API
Guidelines)][Rust API Guidelines].

<a id="packaging-a-crate"></a>
### Empacotando um crate

O próximo passo é empacotar o seu *crate* e enviá-lo para o [crates.io]. Para
isso, usaremos o subcomando [`cargo publish`]. Esse comando executa as seguintes
etapas:

1. Realizar algumas verificações no seu *package*.
2. Comprimir seu código-fonte em um arquivo `.crate`.
3. Extrair o arquivo `.crate` em um diretório temporário e verificar se ele
   compila.
4. Enviar o arquivo `.crate` para o [crates.io].
5. O *registry* executará algumas verificações adicionais no *package* enviado
   antes de adicioná-lo.

Recomenda-se que você execute primeiro `cargo publish --dry-run` (ou [`cargo
package`], que é equivalente) para garantir que não haja avisos ou erros
antes de publicar. Isso executará as três primeiras etapas listadas acima.

```console
$ cargo publish --dry-run
```

Você pode inspecionar o arquivo `.crate` gerado no diretório `target/package`.
O [crates.io] atualmente tem um limite de tamanho de 10 MB para o arquivo `.crate`. Você pode querer
verificar o tamanho do arquivo `.crate` para garantir que não empacotou acidentalmente
ativos grandes que não são necessários para compilar o seu *package*, como
dados de teste, documentação de site ou geração de código. Você pode verificar quais
arquivos estão incluídos com o seguinte comando:

```console
$ cargo package --list
```

O Cargo ignorará automaticamente os arquivos ignorados pelo seu sistema de controle de versão
ao empacotar, mas se você quiser especificar um conjunto extra de arquivos a ignorar,
poderá usar a [chave `exclude`](manifest.md#the-exclude-and-include-fields) no
manifesto:

```toml
[package]
# ...
exclude = [
    "public/assets/*",
    "videos/*",
]
```

Se você preferir listar explicitamente os arquivos a incluir, o Cargo também suporta uma
[chave `include`](manifest.md#the-exclude-and-include-fields), que, se definida, sobrescreve a chave `exclude`:

```toml
[package]
# ...
include = [
    "**/*.rs",
]
```

<a id="uploading-the-crate"></a>
## Enviando o crate

Quando estiver pronto para publicar, use o comando [`cargo publish`]
para enviar para o [crates.io]:

```console
$ cargo publish
```

E é isso, você publicou seu primeiro *crate*!

<a id="publishing-a-new-version-of-an-existing-crate"></a>
## Publicando uma nova versão de um crate existente

Para lançar uma nova versão, altere [o valor de `version`](manifest.md#the-version-field) especificado no seu manifesto `Cargo.toml`.
Tenha em mente [as regras de SemVer](semver.md), que fornecem diretrizes sobre o que é uma mudança compatível.
Em seguida, execute [`cargo publish`] conforme descrito acima para enviar a nova versão.

> **Dica:** Considere o processo completo de lançamento e automatize o que puder.
>
> Cada versão deve incluir:
> - Uma entrada de changelog, de preferência [curada manualmente](https://keepachangelog.com/en/1.0.0/), embora uma gerada automaticamente seja melhor do que nada
> - Uma [tag git](https://git-scm.com/book/en/v2/Git-Basics-Tagging) apontando para o commit publicado
>
> Exemplos de ferramentas de terceiros representativas de diferentes fluxos de trabalho incluem (em ordem alfabética):
> - [cargo-release](https://crates.io/crates/cargo-release)
> - [cargo-smart-release](https://crates.io/crates/cargo-smart-release)
> - [release-plz](https://crates.io/crates/release-plz)
>
> Para saber mais, veja [crates.io](https://crates.io/search?q=cargo%20release).

<a id="managing-a-cratesio-based-crate"></a>
## Gerenciando um crate baseado no crates.io

O gerenciamento de *crates* é feito principalmente pela ferramenta de linha de comando `cargo`,
e não pela interface web do [crates.io]. Para isso, há alguns subcomandos
para gerenciar um *crate*.

### `cargo yank`

Podem surgir situações em que você publica uma versão de um *crate* que acaba
estando quebrada por um motivo ou outro (erro de sintaxe, esquecimento de incluir um arquivo,
etc.). Para situações como essa, o Cargo suporta retirar (*yank*) uma versão de um
*crate*.

```console
$ cargo yank --version 1.0.1
$ cargo yank --version 1.0.1 --undo
```

Um *yank* **não** exclui nenhum código. Esse recurso não se destina a excluir
segredos enviados acidentalmente, por exemplo. Se isso acontecer, você deve redefinir
esses segredos imediatamente.

A semântica de uma versão retirada (*yanked*) é que nenhuma nova dependência pode ser criada
contra essa versão, mas todas as dependências existentes continuam funcionando. Um dos
principais objetivos do [crates.io] é atuar como um arquivo permanente de *crates* que não
muda com o tempo, e permitir a exclusão de uma versão iria contra esse
objetivo. Essencialmente, um *yank* significa que todos os *packages* com um `Cargo.lock` não
quebrarão, enquanto quaisquer arquivos `Cargo.lock` gerados no futuro não listarão a versão
retirada.

### `cargo owner`

Um *crate* frequentemente é desenvolvido por mais de uma pessoa, ou o mantenedor principal
pode mudar ao longo do tempo! O proprietário (*owner*) de um *crate* é a única pessoa com permissão para publicar
novas versões do *crate*, mas um proprietário pode designar proprietários adicionais.

```console
$ cargo owner --add github-handle
$ cargo owner --remove github-handle
$ cargo owner --add github:rust-lang:owners
$ cargo owner --remove github:rust-lang:owners
```

Os IDs de proprietário passados para esses comandos devem ser nomes de usuário do GitHub ou equipes do GitHub.

Se um nome de usuário for passado para `--add`, esse usuário será convidado como um proprietário "nomeado", com
direitos totais sobre o *crate*. Além de poder publicar ou fazer *yank* de versões
do *crate*, ele tem a capacidade de adicionar ou remover proprietários, *incluindo* o
proprietário que *o* tornou proprietário. Nem é preciso dizer que você não deve tornar pessoas em quem
não confia plenamente proprietárias nomeadas. Para se tornar um proprietário nomeado, um usuário
deve ter feito login no [crates.io] anteriormente.

Se um nome de equipe for passado para `--add`, essa equipe será convidada como proprietária de "equipe", com
direitos restritos sobre o *crate*. Embora tenham permissão para publicar ou fazer *yank* de
versões do *crate*, elas *não* têm a capacidade de adicionar ou remover proprietários.
Além de serem mais convenientes para gerenciar grupos de proprietários, as equipes são
um pouco mais seguras contra proprietários que se tornem mal-intencionados.

A sintaxe para equipes é atualmente `github:org:team` (veja os exemplos acima).
Para convidar uma equipe como proprietária, é preciso ser membro dessa equipe. Nenhuma
restrição desse tipo se aplica à remoção de uma equipe como proprietária.

<a id="github-permissions"></a>
## Permissões do GitHub

A associação a equipes não é algo a que o GitHub forneça acesso público simples, e é
provável que você encontre a seguinte mensagem ao trabalhar com elas:

> Parece que você não tem permissão para consultar uma propriedade necessária no
GitHub para concluir esta solicitação. Talvez seja necessário autenticar-se novamente no [crates.io]
para conceder permissão para ler associações a organizações do GitHub.

Basicamente, isso é uma mensagem genérica para "você tentou consultar uma equipe, e um dos
cinco níveis de controle de acesso de associação negou isso". Isso não é um
exagero. O suporte do GitHub para controle de acesso de equipes é de nível corporativo (*Enterprise Grade*).

A causa mais provável disso é simplesmente que você fez login pela última vez antes de esse
recurso ser adicionado. Originalmente, não solicitávamos *nenhuma* permissão do GitHub ao
autenticar usuários, porque nunca usávamos o token do usuário para
nada além de conectá-los. No entanto, para consultar associações de equipes em seu
nome, agora exigimos [o escopo `read:org`][oauth-scopes].

Você é livre para nos negar esse escopo, e tudo o que funcionava antes de as equipes
serem introduzidas continuará funcionando. No entanto, você nunca poderá adicionar uma equipe
como proprietária nem publicar um *crate* como proprietário de equipe. Se tentar fazer isso,
você receberá o erro acima. Você também poderá ver esse erro se tentar
publicar um *crate* que não pertence a você de forma alguma, mas que por acaso tem uma equipe.

Se você mudar de ideia, ou simplesmente não tiver certeza se o [crates.io] tem permissão
suficiente, você pode sempre acessar <https://crates.io/> e autenticar-se novamente,
o que solicitará permissão se o [crates.io] não tiver todos os escopos
que gostaria.

Uma barreira adicional para consultar o GitHub é que a organização pode estar
negando ativamente o acesso de terceiros. Para verificar isso, você pode acessar:

```text
https://github.com/organizations/:org/settings/oauth_application_policy
```

onde `:org` é o nome da organização (por exemplo, `rust-lang`). Você poderá ver
algo como:

![Controle de Acesso da Organização](../images/org-level-acl.png)

Onde você pode optar por remover explicitamente o [crates.io] da lista de bloqueio da sua
organização, ou simplesmente pressionar o botão “Remove Restrictions” para permitir que todos os
aplicativos de terceiros acessem esses dados.

Alternativamente, quando o [crates.io] solicitou o escopo `read:org`, você poderia ter
autorizado explicitamente o [crates.io] a consultar a organização em questão pressionando
o botão “Grant Access” ao lado do nome dela:

![Controle de Acesso de Autenticação](../images/auth-level-acl.png)

<a id="troubleshooting-github-team-access-errors"></a>
### Solucionando problemas de acesso de equipes do GitHub

Ao tentar adicionar uma equipe do GitHub como proprietária de um *crate*, você pode ver um erro como:

```text
error: failed to invite owners to crate <crate_name>: api errors (status 200 OK): could not find the github team org/repo
```
Nesse caso, você deve ir para [a página de configurações de Aplicativos do GitHub][the GitHub Application settings page] e
verificar se o crates.io está listado na aba `Authorized OAuth Apps`.
Se não estiver, você deve ir para <https://crates.io/> e autorizá-lo.
Em seguida, volte para a página de Configurações de Aplicativos no GitHub, clique no
aplicativo crates.io na lista e certifique-se de que você ou sua organização esteja
listada na lista "Organization access" com uma marca de seleção verde. Se houver
um botão rotulado como `Grant` ou `Request`, você deve conceder o acesso ou
solicitar ao proprietário da organização que o faça.

[Rust API Guidelines]: https://rust-lang.github.io/api-guidelines/
[`cargo login`]: ../commands/cargo-login.md
[`cargo logout`]: ../commands/cargo-logout.md
[`cargo package`]: ../commands/cargo-package.md
[`cargo publish`]: ../commands/cargo-publish.md
[`categories`]: manifest.md#the-categories-field
[`description`]: manifest.md#the-description-field
[`documentation`]: manifest.md#the-documentation-field
[`homepage`]: manifest.md#the-homepage-field
[`keywords`]: manifest.md#the-keywords-field
[`license` or `license-file`]: manifest.md#the-license-and-license-file-fields
[`readme`]: manifest.md#the-readme-field
[`repository`]: manifest.md#the-repository-field
[crates.io]: https://crates.io/
[oauth-scopes]: https://developer.github.com/apps/building-oauth-apps/understanding-scopes-for-oauth-apps/
[the GitHub Application settings page]: https://github.com/settings/applications
