<a id="web-api"></a>
# API Web

Um *registry* pode hospedar uma API web no local definido em `config.json` para
dar suporte a qualquer uma das ações listadas abaixo.

O Cargo inclui o cabeçalho `Authorization` para requisições que exigem
autenticação. O valor do cabeçalho é o token da API. O servidor deve responder
com um código de resposta 403 se o token não for válido. Espera-se que os usuários
visitem o site do *registry* para obter um token, e o Cargo pode armazenar o token
usando o comando [`cargo login`] ou passando o token pela
linha de comando.

As respostas usam um código de resposta 2xx para sucesso.
Erros devem usar um código de resposta apropriado, como 404.
Respostas de falha devem conter um objeto JSON com a seguinte estrutura:

```javascript
{
    // Array de erros a serem exibidos ao usuário.
    "errors": [
        {
            // A mensagem de erro como uma string.
            "detail": "error message text"
        }
    ]
}
```

Se a resposta tiver essa estrutura, o Cargo exibirá a mensagem detalhada ao usuário, mesmo que o código de resposta seja 200.
Se o código de resposta indicar um erro e o conteúdo não tiver essa estrutura, o Cargo exibirá ao usuário uma
mensagem destinada a ajudar a depurar o erro do servidor. Um servidor que retorna um objeto `errors` permite que um *registry* forneça uma
mensagem de erro mais detalhada ou centrada no usuário.

Para compatibilidade retroativa, os servidores devem ignorar quaisquer parâmetros de consulta (*query parameters*)
ou campos JSON inesperados. Se um campo JSON estiver ausente, deve-se assumir que ele é
nulo (`null`). Os endpoints são versionados com o componente `v1` do caminho, e o
Cargo é responsável por lidar com fallbacks de compatibilidade retroativa caso algum
seja necessário no futuro.

O Cargo define o cabeçalho `User-Agent` para todas as requisições com a versão do Cargo,
como `cargo/1.32.0 (8610973aa 2019-01-02)`. Isso pode ser modificado pelo usuário em
um valor de configuração. Adicionado na versão 1.29.

Outros cabeçalhos variam conforme o endpoint e estão documentados abaixo.

<a id="publish"></a>
## Publicação

- Endpoint: `/api/v1/crates/new`
- Método: PUT
- Authorization: Incluído
- Cabeçalhos:
    - `Content-Type`: `application/octet-stream`
    - `Accept`: `application/json`
- Corpo: Incluído (veja abaixo)

O endpoint de publicação é usado para publicar uma nova versão de um *crate*. O servidor
deve validar o *crate*, disponibilizá-lo para download e adicioná-lo ao
índice.

Não é obrigatório que o índice seja atualizado antes que a resposta de sucesso seja enviada.
Após uma resposta bem-sucedida, o Cargo consultará o índice (*polling*) por um curto período de tempo para identificar que o novo *crate* foi adicionado.
Se o *crate* não aparecer no índice após um curto período de tempo, o Cargo exibirá um aviso informando ao usuário que o novo *crate* ainda não está disponível.

O corpo dos dados enviados pelo Cargo é:

- Inteiro sem sinal de 32 bits em *little-endian* representando o tamanho dos dados JSON.
- Metadados do *package* como um objeto JSON.
- Inteiro sem sinal de 32 bits em *little-endian* representando o tamanho do arquivo `.crate`.
- O arquivo `.crate`.

A seguir está um exemplo comentado do objeto JSON. Algumas notas sobre
restrições impostas pelo [crates.io] são incluídas apenas para ilustrar
sugestões sobre tipos de validação que podem ser feitas e não devem ser
consideradas uma lista exaustiva das restrições que o [crates.io] impõe.

```javascript
{
    // O nome do package.
    "name": "foo",
    // A versão do package sendo publicado.
    "vers": "0.1.0",
    // Array de dependências diretas do package.
    "deps": [
        {
            // Nome da dependência.
            // Se a dependência for renomeada a partir do nome original do package,
            // este é o nome original. O novo nome do package é armazenado no
            // campo `explicit_name_in_toml`.
            "name": "rand",
            // O requisito SemVer para esta dependência.
            "version_req": "^0.6",
            // Array de features (como strings) habilitadas para esta dependência.
            "features": ["i128_support"],
            // Booleano indicando se esta é ou não uma dependência opcional.
            "optional": false,
            // Booleano indicando se as features padrão estão habilitadas ou não.
            "default_features": true,
            // A plataforma alvo (target) da dependência.
            // null se não for uma dependência específica de target.
            // Caso contrário, uma string como "cfg(windows)".
            "target": null,
            // O tipo da dependência.
            // "dev", "build" ou "normal".
            "kind": "normal",
            // A URL do índice do registry de onde esta dependência vem,
            // como uma string. Se não especificado ou null, assume-se que a
            // dependência está no registry atual.
            "registry": null,
            // Se a dependência for renomeada, esta é uma string com o novo nome
            // do package. Se não especificado ou null, esta dependência não
            // foi renomeada.
            "explicit_name_in_toml": null,
        }
    ],
    // Conjunto de features definidas para o package.
    // Cada feature mapeia para um array de features ou dependências que ela habilita.
    // O Cargo não impõe limitações aos nomes de features, mas o crates.io
    // exige caracteres ASCII alfanuméricos, `_` ou `-`.
    "features": {
        "extras": ["rand/simd_support"]
    },
    // Lista de strings dos autores.
    // Pode estar vazia.
    "authors": ["Alice <a@example.com>"],
    // Campo description do manifesto.
    // Pode ser null. O crates.io exige pelo menos algum conteúdo.
    "description": null,
    // String da URL do site para a documentação deste package.
    // Pode ser null.
    "documentation": null,
    // String da URL do site para a página inicial deste package.
    // Pode ser null.
    "homepage": null,
    // String do conteúdo do arquivo README.
    // Pode ser null.
    "readme": null,
    // String de um caminho relativo para um arquivo README no crate.
    // Pode ser null.
    "readme_file": null,
    // Array de strings de palavras-chave (keywords) do package.
    "keywords": [],
    // Array de strings de categorias do package.
    "categories": [],
    // String da licença do package.
    // Pode ser null. O crates.io exige que `license` ou `license_file` esteja definido.
    "license": null,
    // String de um caminho relativo para um arquivo de licença no crate.
    // Pode ser null.
    "license_file": null,
    // String da URL do site para o repositório de código-fonte deste package.
    // Pode ser null.
    "repository": null,
    // Objeto opcional de selos (badges) de "status". Cada valor é um objeto de
    // mapeamentos arbitrários de string para string.
    // O crates.io tem interpretação especial para o formato dos badges.
    "badges": {
        "travis-ci": {
            "branch": "master",
            "repository": "rust-lang/cargo"
        }
    },
    // O valor da string `links` do manifesto do package, ou null se não
    // especificado. Este campo é opcional e assume null por padrão.
    "links": null,
    // A versão mínima suportada do Rust (opcional)
    // Deve ser um requisito de versão válido sem operador (por exemplo, sem `=`)
    "rust_version": null
}
```

Uma resposta bem-sucedida inclui o objeto JSON:

```javascript
{
    // Objeto opcional de avisos a serem exibidos ao usuário.
    "warnings": {
        // Array de strings de categorias que são inválidas e ignoradas.
        "invalid_categories": [],
        // Array de strings de nomes de badges que são inválidos e ignorados.
        "invalid_badges": [],
        // Array de strings de avisos arbitrários a serem exibidos ao usuário.
        "other": []
    }
}
```

## Yank

- Endpoint: `/api/v1/crates/{crate_name}/{version}/yank`
- Método: DELETE
- Authorization: Incluído
- Cabeçalhos:
    - `Accept`: `application/json`
- Corpo: Nenhum

O endpoint de *yank* definirá o campo `yank` da versão especificada de um *crate* como
`true` no índice.

Uma resposta bem-sucedida inclui o objeto JSON:

```javascript
{
    // Indica que o yank foi bem-sucedido, sempre true.
    "ok": true,
}
```

## Unyank

- Endpoint: `/api/v1/crates/{crate_name}/{version}/unyank`
- Método: PUT
- Authorization: Incluído
- Cabeçalhos:
    - `Accept`: `application/json`
- Corpo: Nenhum

O endpoint de *unyank* definirá o campo `yank` da versão especificada de um *crate*
como `false` no índice.

Uma resposta bem-sucedida inclui o objeto JSON:

```javascript
{
    // Indica que o unyank foi bem-sucedido, sempre true.
    "ok": true,
}
```

<a id="owners"></a>
## Proprietários (Owners)

O Cargo não tem uma noção inerente de usuários e proprietários (*owners*), mas fornece
o comando `owner` para ajudar a gerenciar quem tem autorização para
controlar um *crate*. Cabe ao *registry* decidir exatamente como usuários e
proprietários são tratados. Consulte a [documentação de publicação][publishing documentation] para uma descrição de
como o [crates.io] lida com proprietários por meio de usuários e equipes do GitHub.

<a id="owners-list"></a>
### Proprietários: Listar

- Endpoint: `/api/v1/crates/{crate_name}/owners`
- Método: GET
- Authorization: Incluído
- Cabeçalhos:
    - `Accept`: `application/json`
- Corpo: Nenhum

O endpoint de proprietários retorna uma lista de proprietários do *crate*.

Uma resposta bem-sucedida inclui o objeto JSON:

```javascript
{
    // Array de proprietários do crate.
    "users": [
        {
            // Inteiro sem sinal de 32 bits único do proprietário.
            "id": 70,
            // O nome de usuário único do proprietário.
            "login": "github:rust-lang:core",
            // Nome do proprietário.
            // Isto é opcional e pode ser null.
            "name": "Core",
        }
    ]
}
```

<a id="owners-add"></a>
### Proprietários: Adicionar

- Endpoint: `/api/v1/crates/{crate_name}/owners`
- Método: PUT
- Authorization: Incluído
- Cabeçalhos:
    - `Content-Type`: `application/json`
    - `Accept`: `application/json`
- Corpo: Incluído (veja abaixo)

Uma requisição PUT enviará uma solicitação ao *registry* para adicionar um novo proprietário a um
*crate*. Cabe ao *registry* decidir como lidar com a solicitação. Por exemplo,
o [crates.io] envia um convite ao usuário que ele deve aceitar antes de ser
adicionado.

A requisição deve incluir o seguinte objeto JSON:

```javascript
{
    // Array de strings `login` dos proprietários a adicionar.
    "users": ["login_name"]
}
```

Uma resposta bem-sucedida inclui o objeto JSON:

```javascript
{
    // Indica que a adição foi bem-sucedida, sempre true.
    "ok": true,
    // Uma string a ser exibida ao usuário.
    "msg": "user ehuss has been invited to be an owner of crate cargo"
}
```

<a id="owners-remove"></a>
### Proprietários: Remover

- Endpoint: `/api/v1/crates/{crate_name}/owners`
- Método: DELETE
- Authorization: Incluído
- Cabeçalhos:
    - `Content-Type`: `application/json`
    - `Accept`: `application/json`
- Corpo: Incluído (veja abaixo)

Uma requisição DELETE removerá um proprietário de um *crate*. A requisição deve incluir
o seguinte objeto JSON:

```javascript
{
    // Array de strings `login` dos proprietários a remover.
    "users": ["login_name"]
}
```

Uma resposta bem-sucedida inclui o objeto JSON:

```javascript
{
    // Indica que a remoção foi bem-sucedida, sempre true.
    "ok": true
    // Uma string a ser exibida ao usuário. Atualmente ignorada pelo cargo.
    "msg": "owners successfully removed",
}
```

<a id="search"></a>
## Busca

- Endpoint: `/api/v1/crates`
- Método: GET
- Authorization: Não incluído
- Cabeçalhos:
    - `Accept`: `application/json`
- Corpo: Nenhum
- Parâmetros de consulta:
    - `q`: A string de consulta da busca.
    - `per_page`: Número de resultados, padrão 10, máximo 100.

A requisição de busca realizará uma pesquisa por *crates*, usando critérios definidos no
servidor.

Uma resposta bem-sucedida inclui o objeto JSON:

```javascript
{
    // Array de resultados.
    "crates": [
        {
            // Nome do crate.
            "name": "rand",
            // A maior versão disponível.
            "max_version": "0.6.1",
            // Descrição textual do crate.
            "description": "Random number generators and other randomness functionality.\n",
        }
    ],
    "meta": {
        // Número total de resultados disponíveis no servidor.
        "total": 119
    }
}
```

## Login

- Endpoint: `/me`

O endpoint de "login" não é uma requisição de API real. Ele existe apenas para que o
comando [`cargo login`] exiba uma URL instruindo o usuário a visitá-la em um navegador
web para fazer login e obter um token de API.

[`cargo login`]: ../commands/cargo-login.md
[`cargo package`]: ../commands/cargo-package.md
[`cargo publish`]: ../commands/cargo-publish.md
[alphanumeric]: https://doc.rust-lang.org/std/primitive.char.html#method.is_alphanumeric
[config]: config.md
[crates.io]: https://crates.io/
[publishing documentation]: publishing.md#cargo-owner
