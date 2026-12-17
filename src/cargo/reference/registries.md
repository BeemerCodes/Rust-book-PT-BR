# Registries

O Cargo instala *crates* e busca dependências a partir de um "*registry*" (registro). O
*registry* padrão é o [crates.io]. Um *registry* contém um "índice" que armazena uma
lista pesquisável de *crates* disponíveis. Um *registry* também pode fornecer uma API web para
dar suporte à publicação de novos *crates* diretamente pelo Cargo.

> **Nota:**
> Se você tiver interesse em espelhar (*mirroring*) ou empacotar localmente (*vendoring*) um *registry* existente,
> dê uma olhada em [Substituição de Fontes][Source Replacement].

Se você estiver implementando um servidor de *registry*, consulte [Executando um Registry][Running a Registry] para obter mais
detalhes sobre o protocolo entre o Cargo e um *registry*.

Se você estiver usando um *registry* que exige autenticação, consulte [Autenticação de Registry][Registry Authentication].
Se você estiver implementando um provedor de credenciais, consulte [Protocolo de Provedor de Credenciais][Credential Provider Protocol]
para obter detalhes.

<a id="using-an-alternate-registry"></a>
## Usando um Registry Alternativo

Para usar um *registry* diferente do [crates.io], o nome e a URL do índice do
*registry* devem ser adicionados a um [arquivo `.cargo/config.toml`][config]. A tabela `registries`
possui uma chave para cada *registry*, por exemplo:

```toml
[registries]
my-registry = { index = "https://my-intranet:8080/git/index" }
```

A chave `index` deve ser uma URL para um repositório Git com o índice do *registry* ou uma
URL de *registry* esparso (*sparse*) do Cargo com o prefixo `sparse+`.

Um *crate* pode então depender de um *crate* de outro *registry* especificando a
chave `registry` com o valor do nome do *registry* na entrada dessa dependência
no `Cargo.toml`:

```toml
# Exemplo de Cargo.toml
[package]
name = "my-project"
version = "0.1.0"
edition = "2024"

[dependencies]
other-crate = { version = "1.0", registry = "my-registry" }
```

Como na maioria dos valores de configuração, o índice pode ser especificado por meio de uma variável
de ambiente em vez de um arquivo de configuração. Por exemplo, definir a seguinte
variável de ambiente fará a mesma coisa que definir um arquivo de configuração:

```ignore
CARGO_REGISTRIES_MY_REGISTRY_INDEX=https://my-intranet:8080/git/index
```

> **Nota:**
> O [crates.io] não aceita *packages* que dependem de *crates* de outros
> *registries*.

<a id="publishing-to-an-alternate-registry"></a>
## Publicando em um Registry Alternativo

Se o *registry* oferecer suporte a acesso via API web, os *packages* poderão ser publicados
diretamente no *registry* a partir do Cargo. Vários comandos do Cargo, como
[`cargo publish`], aceitam a flag de linha de comando `--registry` para indicar qual
*registry* usar. Por exemplo, para publicar o *package* no diretório atual:

1. `cargo login --registry=my-registry`

    Isso precisa ser feito apenas uma vez. Você deve inserir o token secreto da API
    obtido no site do *registry*. Como alternativa, o token pode ser
    passado diretamente ao comando `publish` com a flag de linha de comando `--token`
    ou por meio de uma variável de ambiente com o nome do *registry*, como
    `CARGO_REGISTRIES_MY_REGISTRY_TOKEN`.

2. `cargo publish --registry=my-registry`

Em vez de sempre passar a opção `--registry` na linha de comando, o *registry*
padrão pode ser definido em [`.cargo/config.toml`][config] com a chave `registry.default`.
Por exemplo:

```toml
[registry]
default = "my-registry"
```

Definir a chave `package.publish` no manifesto `Cargo.toml` restringe em quais
*registries* é permitido publicar o *package*. Isso é útil para
evitar a publicação acidental de um *package* de código fechado no [crates.io]. O
valor pode ser uma lista de nomes de *registries*, por exemplo:

```toml
[package]
# ...
publish = ["my-registry"]
```

O valor de `publish` também pode ser `false` para restringir toda e qualquer publicação, o que
equivale a uma lista vazia.

As informações de autenticação salvas pelo [`cargo login`] são armazenadas no
arquivo `credentials.toml` no diretório home do Cargo (por padrão `$HOME/.cargo`). Ele
possui uma tabela separada para cada *registry*, por exemplo:

```toml
[registries.my-registry]
token = "854DvwSlUwEHtIo3kWy6x7UCPKHfzCmy"
```

<a id="registry-protocols"></a>
## Protocolos de Registry
O Cargo suporta dois protocolos de *registry* remoto: `git` e `sparse`. Se a URL do índice do *registry*
começar com `sparse+`, o Cargo usa o protocolo `sparse`. Caso contrário,
o Cargo usa o protocolo `git`.

O protocolo `git` armazena os metadados do índice em um repositório Git e exige que o Cargo clone
todo o repositório.

O protocolo `sparse` busca arquivos de metadados individuais usando requisições HTTP simples.
Como o Cargo baixa apenas os metadados dos *crates* relevantes, o protocolo `sparse` pode
economizar uma quantidade significativa de tempo e largura de banda.

O *registry* [crates.io] suporta ambos os protocolos. O protocolo para o crates.io é
controlado por meio da chave de configuração [`registries.crates-io.protocol`].

[Source Replacement]: source-replacement.md
[Running a Registry]: running-a-registry.md
[Credential Provider Protocol]: credential-provider-protocol.md
[Registry Authentication]: registry-authentication.md
[`cargo publish`]: ../commands/cargo-publish.md
[`cargo package`]: ../commands/cargo-package.md
[`cargo login`]: ../commands/cargo-login.md
[config]: config.md
[crates.io]: https://crates.io/
[`registries.crates-io.protocol`]: config.md#registriescrates-ioprotocol
