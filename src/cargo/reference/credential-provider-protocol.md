<a id="credential-provider-protocol"></a>
# Protocolo de Provedor de Credenciais
Este documento descreve informações para construir um provedor de credenciais do Cargo. Para informações sobre
como configurar ou usar um provedor de credenciais, consulte [Autenticação de Registry](registry-authentication.md).

Ao usar um provedor de credenciais externo, o Cargo se comunica com o provedor de
credenciais usando mensagens via `stdin`/`stdout` passadas como linhas únicas de JSON.

O Cargo sempre executará o provedor de credenciais com o argumento `--cargo-plugin`.
Isso permite que o executável de um provedor de credenciais tenha funcionalidades adicionais além
do que o Cargo precisa. Argumentos adicionais são incluídos no JSON por meio do campo `args`.

<a id="json-messages"></a>
## Mensagens JSON
As mensagens JSON neste documento contêm quebras de linha adicionadas para facilitar a leitura.
As mensagens reais não devem conter quebras de linha.

<a id="credential-hello"></a>
### Saudação de credencial (Hello)
* Enviado por: provedor de credenciais
* Finalidade: usado para identificar os protocolos suportados na inicialização do processo
```javascript
{
    "v":[1]
}
```

As requisições enviadas pelo Cargo incluirão um campo `v` definido para uma das versões listadas aqui.
Se o Cargo não suportar nenhuma das versões oferecidas pelo provedor de credenciais, ele emitirá um
erro e encerrará o processo de credenciais.

<a id="registry-information"></a>
### Informações do registry
* Enviado por: Cargo
Não é uma mensagem por si só. Incluído em todas as mensagens enviadas pelo Cargo como o campo `registry`.
```javascript
{
    // URL do índice do registry
    "index-url":"https://github.com/rust-lang/crates.io-index",
    // Nome do registry na configuração (opcional)
    "name": "crates-io",
    // Cabeçalhos HTTP recebidos ao tentar acessar um registry autenticado (opcional)
    "headers": ["WWW-Authenticate: cargo"]
}
```

<a id="login-request"></a>
### Requisição de login
* Enviado por: Cargo
* Finalidade: coletar e armazenar credenciais
```javascript
{
    // Versão do protocolo
    "v":1,
    // Ação a ser executada: login
    "kind":"login",
    // Informações do registry (consulte Informações do registry)
    "registry":{"index-url":"sparse+https://registry-url/index/", "name": "my-registry"},
    // Token especificado pelo usuário via stdin ou linha de comando (opcional)
    "token": "<the token value>",
    // URL que o usuário pode visitar para obter um token (opcional)
    "login-url": "http://registry-url/login",
    // Argumentos adicionais de linha de comando (opcional)
    "args":[]
}
```

Se o campo `token` estiver definido, o provedor de credenciais deverá usar o token fornecido. Se
o `token` não estiver definido, o provedor de credenciais deverá solicitar um token ao usuário.

Além dos argumentos que podem ser passados para o provedor de credenciais na
configuração, o `cargo login` também suporta passar argumentos adicionais de linha de comando
via `cargo login -- <argumentos adicionais>`. Esses argumentos adicionais serão incluídos
no campo `args` após quaisquer argumentos vindos da configuração do Cargo.

<a id="read-request"></a>
### Requisição de leitura
* Enviado por: Cargo
* Finalidade: obter a credencial para ler informações de *crates*
```javascript
{
    // Versão do protocolo
    "v":1,
    // Tipo da requisição: obter credenciais
    "kind":"get",
    // Ação a ser executada: ler informações de crates
    "operation":"read",
    // Informações do registry (consulte Informações do registry)
    "registry":{"index-url":"sparse+https://registry-url/index/", "name": "my-registry"},
    // Argumentos adicionais de linha de comando (opcional)
    "args":[]
}
```

<a id="publish-request"></a>
### Requisição de publicação
* Enviado por: Cargo
* Finalidade: obter a credencial para publicar um *crate*
```javascript
{
    // Versão do protocolo
    "v":1,
    // Tipo da requisição: obter credenciais
    "kind":"get",
    // Ação a ser executada: publicar crate
    "operation":"publish",
    // Nome do crate
    "name":"sample",
    // Versão do crate
    "vers":"0.1.0",
    // Checksum do crate
    "cksum":"...",
    // Informações do registry (consulte Informações do registry)
    "registry":{"index-url":"sparse+https://registry-url/index/", "name": "my-registry"},
    // Argumentos adicionais de linha de comando (opcional)
    "args":[]
}
```

<a id="get-success-response"></a>
### Resposta de sucesso para `get`
* Enviado por: provedor de credenciais
* Finalidade: fornece a credencial ao Cargo
```javascript
{"Ok":{
    // Tipo da resposta: esta foi uma requisição get
    "kind":"get",
    // Token a ser enviado ao registry
    "token":"...",
    // Controle de cache. Pode ser um dos seguintes:
    // * "never": não fazer cache
    // * "session": fazer cache para a sessão atual do cargo
    // * "expires": fazer cache para a sessão atual do cargo até a expiração
    "cache":"expires",
    // Timestamp Unix (apenas para "cache": "expires")
    "expiration":1693942857,
    // O token é independente da operação?
    "operation_independent":true
}}
```

O `token` será enviado ao *registry* como o valor do cabeçalho HTTP `Authorization`.

`operation_independent` indica se o token pode ser armazenado em cache entre diferentes
operações (como publicar ou buscar). Em geral, isso deve ser `true`, a menos que
o provedor queira gerar tokens com escopo restrito a operações específicas.

<a id="login-success-response"></a>
### Resposta de sucesso para `login`
* Enviado por: provedor de credenciais
* Finalidade: indica que o login foi bem-sucedido
```javascript
{"Ok":{
    // Tipo da resposta: esta foi uma requisição login
    "kind":"login"
}}
```

<a id="logout-success-response"></a>
### Resposta de sucesso para `logout`
* Enviado por: provedor de credenciais
* Finalidade: indica que o logout foi bem-sucedido
```javascript
{"Ok":{
    // Tipo da resposta: esta foi uma requisição logout
    "kind":"logout"
}}
```

<a id="failure-response-url-not-supported"></a>
### Resposta de falha (URL não suportada)
* Enviado por: provedor de credenciais
* Finalidade: fornece informações de erro ao Cargo
```javascript
{"Err":{
    "kind":"url-not-supported"
}}
```
Enviada se o provedor de credenciais for projetado
para lidar apenas com URLs de *registry* específicas e a URL fornecida
não for suportada. O Cargo tentará outro provedor, se
houver um disponível.

<a id="failure-response-not-found"></a>
### Resposta de falha (não encontrado)
* Enviado por: provedor de credenciais
* Finalidade: fornece informações de erro ao Cargo
```javascript
{"Err":{
    // Erro: A credencial não pôde ser encontrada no provedor.
    "kind":"not-found"
}}
```
Enviada se a credencial não pôde ser encontrada. Isso é esperado em
requisições `get` quando a credencial não está disponível, ou em requisições `logout`
quando não há nada encontrado para apagar.

<a id="failure-response-operation-not-supported"></a>
### Resposta de falha (operação não suportada)
* Enviado por: provedor de credenciais
* Finalidade: fornece informações de erro ao Cargo
```javascript
{"Err":{
    // Erro: A credencial não pôde ser encontrada no provedor.
    "kind":"operation-not-supported"
}}
```
Enviada se o provedor de credenciais não suportar a operação solicitada.
Se um provedor suportar apenas `get` e um `login` for solicitado, o
provedor deverá responder com este erro.

<a id="failure-response-other"></a>
### Resposta de falha (outro)
* Enviado por: provedor de credenciais
* Finalidade: fornece informações de erro ao Cargo
```javascript
{"Err":{
    // Erro: algo mais falhou
    "kind":"other",
    // String de mensagem de erro a ser exibida
    "message": "free form string error message",
    // Cadeia detalhada de causas para o erro (opcional)
    "caused-by": ["cause 1", "cause 2"]
}}
```

<a id="example-communication-to-request-a-token-for-reading"></a>
## Exemplo de comunicação para solicitar um token de leitura:
1. O Cargo inicia o processo de credenciais, capturando `stdin` e `stdout`.
2. O processo de credenciais envia a mensagem Hello para o Cargo
    ```javascript
    { "v": [1] }
   ```
3. O Cargo envia a mensagem CredentialRequest para o processo de credenciais (quebras de linha adicionadas para legibilidade).
    ```javascript
    {
        "v": 1,
        "kind": "get",
        "operation": "read",
        "registry":{"index-url":"sparse+https://registry-url/index/"}
    }
    ```
4. O processo de credenciais envia a mensagem CredentialResponse para o Cargo (quebras de linha adicionadas para legibilidade).
    ```javascript
    {
        "token": "...",
        "cache": "session",
        "operation_independent": true
    }
    ```
5. O Cargo fecha o pipe de `stdin` para o provedor de credenciais e ele é encerrado.
6. O Cargo usa o token pelo restante da sessão (até que o Cargo seja encerrado) ao interagir com este *registry*.
