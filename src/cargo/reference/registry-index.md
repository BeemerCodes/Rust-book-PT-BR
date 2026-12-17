<a id="index-format"></a>
# Formato do Índice

A seguir está definido o formato do índice. Novos recursos são adicionados
ocasionalmente e só são compreendidos a partir da versão do Cargo que os
introduziu. Versões mais antigas do Cargo podem não conseguir usar *packages* que
fazem uso de novos recursos. No entanto, o formato para *packages* mais antigos não
deve mudar, de modo que versões mais antigas do Cargo devem conseguir usá-los.

<a id="index-configuration"></a>
## Configuração do Índice
A raiz do índice contém um arquivo chamado `config.json` que contém informações
em JSON usadas pelo Cargo para acessar o *registry*. Este é um exemplo da aparência
do arquivo de configuração do [crates.io]:

```javascript
{
    "dl": "https://crates.io/api/v1/crates",
    "api": "https://crates.io"
}
```

As chaves são:
- `dl`: Esta é a URL para baixar os *crates* listados no índice. O valor
  pode conter os seguintes marcadores, que serão substituídos por seu
  valor correspondente:

  - `{crate}`: O nome do *crate*.
  - `{version}`: A versão do *crate*.
  - `{prefix}`: Um prefixo de diretório calculado a partir do nome do *crate*. Por exemplo,
    um *crate* chamado `cargo` tem um prefixo `ca/rg`. Veja abaixo para mais detalhes.
  - `{lowerprefix}`: Variante em letras minúsculas de `{prefix}`.
  - `{sha256-checksum}`: O checksum sha256 do *crate*.

  Se nenhum dos marcadores estiver presente, o valor
  `/{crate}/{version}/download` será anexado ao final.
- `api`: Esta é a URL base para a API web. Esta chave é opcional, mas se não
  for especificada, comandos como [`cargo publish`] não funcionarão. A API web
  é descrita abaixo. Esta URL não deve ter uma barra final.
- `auth-required`: indica se este é um *registry* privado que exige que
  todas as operações sejam autenticadas, incluindo requisições à API, downloads de *crates*
  e atualizações do índice esparso (*sparse index*).


<a id="download-endpoint"></a>
## Endpoint de Download
O endpoint de download deve enviar o arquivo `.crate` do *package* solicitado.
O Cargo suporta URLs https, http e file, redirecionamentos HTTP, HTTP1 e HTTP2.
Os detalhes exatos do suporte a TLS dependem da plataforma em que o Cargo está
sendo executado, da versão do Cargo e de como ele foi compilado.

Se `auth-required: true` estiver definido em `config.json`, o cabeçalho `Authorization`
será incluído nas requisições de download http(s).

<a id="index-files"></a>
## Arquivos do índice
O restante do repositório do índice contém um arquivo para cada *package*, onde o
nome do arquivo é o nome do *package* em letras minúsculas. Cada versão do *package*
tem uma linha separada no arquivo. Os arquivos são organizados em uma hierarquia de
diretórios:

- *Packages* com nomes de 1 caractere são colocados em um diretório chamado `1`.
- *Packages* com nomes de 2 caracteres são colocados em um diretório chamado `2`.
- *Packages* com nomes de 3 caracteres são colocados no diretório
  `3/{first-character}`, onde `{first-character}` é o primeiro caractere do
  nome do *package*.
- Todos os demais *packages* são armazenados em diretórios chamados
  `{first-two}/{second-two}`, onde o diretório superior corresponde aos dois primeiros
  caracteres do nome do *package*, e o próximo subdiretório corresponde ao terceiro e ao
  quarto caracteres do nome do *package*. Por exemplo, `cargo` seria armazenado
  em um arquivo chamado `ca/rg/cargo`.

> **Nota:**
> Embora os nomes dos arquivos do índice estejam em letras minúsculas, os campos que contêm
> nomes de *packages* no `Cargo.toml` e nos dados JSON do índice diferenciam maiúsculas de
> minúsculas (*case-sensitive*) e podem conter caracteres maiúsculos e minúsculos.

O nome do diretório acima é calculado com base no nome do *package* convertido para
minúsculas; ele é representado pelo marcador `{lowerprefix}`. Quando o nome original
do *package* é usado sem conversão de caixa, o nome do diretório resultante é
representado pelo marcador `{prefix}`. Por exemplo, o *package* `MyCrate` teria
um `{prefix}` igual a `My/Cr` e um `{lowerprefix}` igual a `my/cr`. Em geral,
recomenda-se usar `{prefix}` em vez de `{lowerprefix}`, mas há prós e
contras em cada escolha. Usar `{prefix}` em sistemas de arquivos que não diferenciam
maiúsculas de minúsculas (*case-insensitive*) resulta em aliasing de diretórios
(inofensivo, porém pouco elegante). Por exemplo, `crate` e `CrateTwo` têm valores de
`{prefix}` iguais a `cr/at` e `Cr/at`; eles são distintos em máquinas Unix, mas
apontam para o mesmo diretório no Windows. Usar diretórios com caixa normalizada
evita aliasing, mas em sistemas de arquivos que diferenciam maiúsculas de minúsculas
(*case-sensitive*) é mais difícil oferecer suporte a versões mais antigas do Cargo que
não possuem `{prefix}`/`{lowerprefix}`. Por exemplo, regras de reescrita do nginx
conseguem construir `{prefix}` facilmente, mas não conseguem realizar conversão de
maiúsculas/minúsculas para construir `{lowerprefix}`.

<a id="name-restrictions"></a>
## Restrições de nome

Os *registries* devem considerar impor limitações aos nomes de *packages* adicionados ao
seu índice. O próprio Cargo permite nomes com quaisquer caracteres [alfanuméricos][alphanumeric], `-` ou `_`.
O [crates.io] impõe suas próprias limitações, incluindo as seguintes:

- Permite apenas caracteres ASCII.
- Apenas caracteres alfanuméricos, `-` e `_`.
- O primeiro caractere deve ser alfabético.
- Detecção de colisão sem diferenciação de maiúsculas e minúsculas (*case-insensitive*).
- Impede diferenças apenas entre `-` e `_`.
- Abaixo de um comprimento específico (máximo de 64).
- Rejeita nomes reservados, como nomes de arquivos especiais do Windows, por exemplo `"nul"`.

Os *registries* devem considerar incorporar restrições semelhantes e avaliar
as implicações de segurança, como [ataques homográficos de IDN](https://en.wikipedia.org/wiki/IDN_homograph_attack) e outras
preocupações em [UTR36](https://www.unicode.org/reports/tr36/) e
[UTS39](https://www.unicode.org/reports/tr39/).

<a id="version-uniqueness"></a>
## Unicidade de versão

Os índices *devem* garantir que cada versão apareça apenas uma vez para cada *package*.
Isso inclui ignorar metadados de build do SemVer.
Por exemplo, o índice *não* deve conter duas entradas com versões `1.0.7` e `1.0.7+extra`.

<a id="json-schema"></a>
## Esquema JSON

Cada linha em um arquivo de *package* contém um objeto JSON que descreve uma versão
publicada do *package*. O trecho a seguir é um exemplo formatado com comentários
explicando o formato da entrada.

```javascript
{
    // O nome do package.
    // Deve conter apenas caracteres alfanuméricos, `-` ou `_`.
    "name": "foo",
    // A versão do package que esta linha está descrevendo.
    // Deve ser um número de versão válido de acordo com a especificação
    // Semantic Versioning 2.0.0 em https://semver.org/.
    "vers": "0.1.0",
    // Array de dependências diretas do package.
    "deps": [
        {
            // Nome da dependência.
            // Se a dependência for renomeada a partir do nome original do package,
            // este é o novo nome. O nome original do package é armazenado no
            // campo `package`.
            "name": "rand",
            // O requisito SemVer para esta dependência.
            // Deve ser um requisito de versão válido definido em
            // https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html.
            "req": "^0.6",
            // Array de features (como strings) habilitadas para esta dependência.
            // Desde o Cargo 1.84, assume `[]` por padrão se não especificado.
            "features": ["i128_support"],
            // Booleano indicando se esta é ou não uma dependência opcional.
            // Desde o Cargo 1.84, assume `false` por padrão se não especificado.
            "optional": false,
            // Booleano indicando se as features padrão estão habilitadas ou não.
            // Desde o Cargo 1.84, assume `true` por padrão se não especificado.
            "default_features": true,
            // A plataforma alvo (target) da dependência.
            // Se não especificado ou `null`, não é uma dependência específica de target.
            // Caso contrário, uma string como "cfg(windows)".
            "target": null,
            // O tipo da dependência.
            // "dev", "build" ou "normal".
            // Se não especificado ou `null`, assume "normal" por padrão.
            "kind": "normal",
            // A URL do índice do registry de onde esta dependência vem,
            // como uma string. Se não especificado ou `null`, assume-se que a
            // dependência está no registry atual.
            "registry": null,
            // Se a dependência for renomeada, esta é uma string com o nome real
            // do package. Se não especificado ou `null`, esta dependência não
            // foi renomeada.
            "package": null,
        }
    ],
    // Um checksum SHA256 do arquivo `.crate`.
    "cksum": "d867001db0e2b6e0496f9fac96930e2d42233ecd3ca0413e0753d4c7695d289c",
    // Conjunto de features definidas para o package.
    // Cada feature mapeia para um array de features ou dependências que ela habilita.
    // Desde o Cargo 1.84, assume `{}` por padrão se não especificado.
    "features": {
        "extras": ["rand/simd_support"]
    },
    // Booleano indicando se esta versão sofreu yank (foi retirada) ou não.
    "yanked": false,
    // O valor da string `links` do manifesto do package, ou null se não
    // especificado. Este campo é opcional e assume null por padrão.
    "links": null,
    // Um valor inteiro sem sinal de 32 bits indicando a versão do esquema
    // desta entrada.
    //
    // Se não for especificado, deve ser interpretado como o padrão 1.
    //
    // O Cargo (a partir da versão 1.51) ignorará versões que não
    // reconhece. Isso fornece um método para introduzir mudanças com segurança nas
    // entradas do índice e permitir que versões mais antigas do Cargo ignorem entradas
    // mais novas que não compreendem. Versões anteriores à 1.51 ignoram este campo e,
    // portanto, podem interpretar incorretamente o significado da entrada do índice.
    //
    // Os valores atuais são:
    //
    // * 1: O esquema conforme documentado aqui, não incluindo adições mais recentes.
    //      Isto é respeitado na versão 1.51 do Rust e posteriores.
    // * 2: A adição do campo `features2`.
    //      Isto é respeitado na versão 1.60 do Rust e posteriores.
    "v": 2,
    // Este campo opcional contém features com sintaxe nova e estendida.
    // Especificamente, features com namespace (`dep:`) e dependências fracas
    // (`pkg?/feat`).
    //
    // Isto é separado de `features` porque versões anteriores à 1.19
    // falharão ao carregar por não conseguirem analisar a nova sintaxe, mesmo
    // com um arquivo `Cargo.lock`.
    //
    // O Cargo mesclará quaisquer valores listados aqui com o campo "features".
    //
    // Se este campo for incluído, o campo "v" deve ser definido como pelo menos 2.
    //
    // Registries não são obrigados a usar este campo para sintaxe estendida
    // de features; eles têm permissão para incluí-las no campo "features".
    // Usar isto só é necessário se o registry quiser oferecer suporte a versões
    // do Cargo anteriores à 1.19, o que na prática é apenas o crates.io, já que
    // essas versões mais antigas não suportam outros registries.
    "features2": {
        "serde": ["dep:serde", "chrono?/serde"]
    }
    // A versão mínima suportada do Rust (opcional)
    // Deve ser um requisito de versão válido sem operador (por exemplo, sem `=`)
    "rust_version": "1.60",
    // O horário de publicação desta versão do package (opcional).
    //
    // O formato é um subconjunto da ISO8601:
    // - `yyyy-mm-ddThh:mm:ssZ`
    // - sem segundos fracionários
    // - sempre `Z` para fuso horário UTC, sem suporte a deslocamentos de fuso horário
    // - campos preenchidos com zero à esquerda
    //
    // Exemplo: 2025-11-12T19:30:12Z
    //
    // Este deve ser o horário original da publicação e não deve ser alterado em
    // mudanças de status, como `yanked`.
    "pubtime": "2025-11-12T19:30:12Z"
}
```

Os objetos JSON não devem ser modificados após serem adicionados, exceto pelo
campo `yanked`, cujo valor pode mudar a qualquer momento.

> **Importante:**
> O formato JSON do índice possui diferenças sutis em relação ao formato JSON da [API de Publicação][Publish API] e do [`cargo metadata`].
> Se você estiver usando um deles como fonte para gerar entradas de índice, recomenda-se inspecionar cuidadosamente as diferenças de documentação entre eles.
>
> Para a [API de Publicação][Publish API], as diferenças são:
>
> * `deps`
>     * `name` --- Quando a dependência é [renomeada][renamed] no `Cargo.toml`, a API de publicação coloca o nome original do *package* no campo `name` e o nome alternativo (*alias*) no campo `explicit_name_in_toml`.
>       O índice coloca o nome alternativo no campo `name` e o nome original do *package* no campo `package`.
>     * `req` --- O campo na API de Publicação se chama `version_req`.
> * `cksum` --- A API de publicação não especifica o checksum; ele deve ser calculado pelo *registry* antes de adicionar ao índice.
> * `features` --- Algumas *features* podem ser colocadas no campo `features2`.
>   Nota: Isto é apenas um requisito legado para o [crates.io]; outros *registries* não devem precisar se preocupar em modificar o mapa de *features*.
>   O campo `v` indica a presença do campo `features2`.
> * A API de publicação inclui vários outros campos, como `description` e `readme`, que não aparecem no índice.
>   Eles têm o objetivo de facilitar a obtenção dos metadados sobre o *crate* por um *registry* para exibição em um site sem precisar extrair e analisar o arquivo `.crate`.
>   Essas informações adicionais normalmente são adicionadas a um banco de dados no servidor do *registry*.
> * Embora `rust_version` esteja incluído aqui, o [crates.io] ignorará este campo
>   e, em vez disso, o lerá a partir do `Cargo.toml` contido no arquivo `.crate`.
>
> Para o [`cargo metadata`], as diferenças são:
>
> * `vers` --- O campo no `cargo metadata` se chama `version`.
> * `deps`
>   * `name` --- Quando a dependência é [renomeada][renamed] no `Cargo.toml`, o `cargo metadata` coloca o nome original do *package* no campo `name` e o nome alternativo no campo `rename`.
>     O índice coloca o nome alternativo no campo `name` e o nome original do *package* no campo `package`.
>   * `default_features` --- O campo no `cargo metadata` se chama `uses_default_features`.
>   * `registry` --- O `cargo metadata` usa o valor `null` para indicar que a dependência vem do [crates.io].
>     O índice usa o valor `null` para indicar que a dependência vem do mesmo *registry* que o índice.
>     Ao criar uma entrada de índice, um *registry* diferente do [crates.io] deve traduzir o valor `null` para `https://github.com/rust-lang/crates.io-index` e traduzir uma URL que corresponda ao índice atual para `null`.
>   * `cargo metadata` inclui alguns campos extras, como `source` e `path`.
> * O índice inclui campos adicionais, como `yanked`, `cksum` e `v`.

[renamed]: specifying-dependencies.md#renaming-dependencies-in-cargotoml
[Publish API]: registry-web-api.md#publish
[`cargo metadata`]: ../commands/cargo-metadata.md

<a id="index-protocols"></a>
## Protocolos de Índice
O Cargo suporta dois protocolos de *registry* remoto: `git` e `sparse`. O protocolo `git`
armazena arquivos de índice em um repositório Git e o protocolo `sparse` busca arquivos
individuais via HTTP.

<a id="git-protocol"></a>
### Protocolo Git
O protocolo Git não possui prefixo de protocolo na URL do índice. Por exemplo, a URL do índice Git
para o [crates.io] é `https://github.com/rust-lang/crates.io-index`.

O Cargo armazena em cache o repositório Git em disco para que possa buscar atualizações
de forma incremental e eficiente.

<a id="sparse-protocol"></a>
### Protocolo Sparse
O protocolo *sparse* usa o prefixo de protocolo `sparse+` na URL do *registry*. Por exemplo,
a URL do índice *sparse* para o [crates.io] é `sparse+https://index.crates.io/`.

O protocolo *sparse* baixa cada arquivo de índice usando uma requisição HTTP individual. Como
isso resulta em um grande número de pequenas requisições HTTP, o desempenho é significativamente
melhorado com um servidor que suporte pipelining e HTTP/2.

<a id="sparse-authentication"></a>
#### Autenticação sparse
O Cargo tentará buscar o arquivo `config.json` antes de
buscar quaisquer outros arquivos. Se o servidor responder com HTTP 401, o Cargo assumirá
que o *registry* exige autenticação e tentará novamente a requisição de `config.json`
com o token de autenticação incluído.

Em caso de falha de autenticação (ou ausência de token de autenticação), o servidor pode incluir um
cabeçalho `www-authenticate` com um desafio `Cargo login_url="<URL>"` para indicar onde o usuário
pode acessar para obter um token.

Os *registries* que exigem autenticação devem definir `auth-required: true` em `config.json`.

<a id="caching"></a>
#### Cache
O Cargo armazena em cache os arquivos de metadados de *crates* e captura o cabeçalho HTTP `ETag` ou `Last-Modified`
do servidor para cada entrada. Ao atualizar os metadados dos *crates*, o Cargo
envia o cabeçalho `If-None-Match` ou `If-Modified-Since` para permitir que o servidor responda
com HTTP 304 "Not Modified" caso o cache local seja válido, economizando tempo e largura de banda.
Se ambos os cabeçalhos `ETag` e `Last-Modified` estiverem presentes, o Cargo usa apenas o `ETag`.

<a id="cache-invalidation"></a>
#### Invalidação de Cache
Se um *registry* estiver usando algum tipo de CDN ou proxy que faça cache do acesso aos arquivos do índice,
recomenda-se que os *registries* implementem alguma forma de invalidação de cache quando
os arquivos forem atualizados. Se esses caches não forem atualizados, os usuários podem não conseguir
acessar novos *crates* até que o cache seja limpo.

<a id="nonexistent-crates"></a>
#### Crates Inexistentes
Para *crates* que não existem, o *registry* deve responder com um código 404 "Not Found", 410 "Gone"
ou 451 "Unavailable For Legal Reasons".

<a id="sparse-limitations"></a>
#### Limitações do Sparse
Como a URL do *registry* é armazenada no arquivo de trava (*lockfile*), não é recomendado oferecer
um *registry* com ambos os protocolos. A discussão sobre um plano de transição está em andamento na issue
[#10964]. O *registry* [crates.io] é uma exceção, pois o Cargo substitui internamente
pela URL Git equivalente quando o protocolo *sparse* é usado.

Se um *registry* realmente oferecer ambos os protocolos, recomenda-se atualmente escolher um protocolo
como o protocolo canônico e usar [substituição de fontes][source replacement] para o outro protocolo.


[`cargo publish`]: ../commands/cargo-publish.md
[alphanumeric]: https://doc.rust-lang.org/std/primitive.char.html#method.is_alphanumeric
[crates.io]: https://crates.io/
[source replacement]: ../reference/source-replacement.md
[#10964]: https://github.com/rust-lang/cargo/issues/10964
