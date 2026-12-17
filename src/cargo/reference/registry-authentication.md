<a id="registry-authentication"></a>
# Autenticação de Registry
O Cargo se autentica em *registries* usando provedores de credenciais (*credential providers*). Esses
provedores de credenciais são executáveis externos ou provedores integrados que o Cargo
utiliza para armazenar e recuperar credenciais.

Usar *registries* alternativos com autenticação *exige* que um provedor de credenciais esteja configurado
para evitar o armazenamento inadvertido de credenciais não criptografadas em disco. Por razões históricas, *registries*
públicos (sem autenticação) não exigem configuração de provedor de credenciais, e o provedor `cargo:token`
é usado caso nenhum provedor esteja configurado.

O Cargo também inclui provedores específicos de plataforma que usam o sistema operacional para armazenar
tokens com segurança. O provedor `cargo:token` também está incluído e armazena credenciais em texto puro
não criptografado no arquivo de [credenciais](config.md#credentials).

<a id="recommended-configuration"></a>
## Configuração recomendada
Recomenda-se configurar uma lista global de provedores de credenciais em `$CARGO_HOME/config.toml`,
cujo padrão é:
* Windows: `%USERPROFILE%\.cargo\config.toml`
* Unix: `~/.cargo/config.toml`

Esta configuração recomendada usa o provedor do sistema operacional, com um fallback para `cargo:token`
para procurar no arquivo de [credenciais](config.md#credentials) do Cargo ou em variáveis de ambiente:
```toml
# ~/.cargo/config.toml
[registry]
global-credential-providers = ["cargo:token", "cargo:libsecret", "cargo:macos-keychain", "cargo:wincred"]
```
*Observe que entradas posteriores têm maior precedência.
Consulte [`registry.global-credential-providers`](config.md#registryglobal-credential-providers)
para mais detalhes.*

Alguns *registries* privados também podem recomendar um provedor de credenciais específico do *registry*. Verifique a
documentação do seu *registry* para saber se esse é o caso.

<a id="built-in-providers"></a>
## Provedores integrados
O Cargo inclui vários provedores de credenciais integrados. Os provedores integrados disponíveis
podem mudar em versões futuras do Cargo (embora atualmente não haja planos de fazê-lo).

### `cargo:token`
Usa o arquivo de [credenciais](config.md#credentials) do Cargo para armazenar tokens sem criptografia em texto puro.
Ao recuperar tokens, verifica a variável de ambiente `CARGO_REGISTRIES_<NAME>_TOKEN`.
Se este provedor de credenciais não estiver listado, as variáveis de ambiente `*_TOKEN` não funcionarão.

### `cargo:wincred`
Usa o Gerenciador de Credenciais do Windows (Windows Credential Manager) para armazenar tokens.

As credenciais são armazenadas como `cargo-registry:<index-url>` no Gerenciador de Credenciais
em "Windows Credentials".

### `cargo:macos-keychain`
Usa o Acesso às Chaves do macOS (macOS Keychain) para armazenar tokens.

O aplicativo Keychain Access (Acesso às Chaves) pode ser usado para visualizar os tokens armazenados.

### `cargo:libsecret`
Usa o [libsecret](https://wiki.gnome.org/Projects/Libsecret) para armazenar tokens.

Qualquer gerenciador de senhas com suporte a libsecret pode ser usado para visualizar os tokens armazenados.
A seguir estão alguns exemplos (lista não exaustiva):

- [GNOME Keyring](https://wiki.gnome.org/Projects/GnomeKeyring)
- [KDE Wallet Manager](https://apps.kde.org/kwalletmanager5/) (desde o KDE Frameworks 5.97.0)
- [KeePassXC](https://keepassxc.org/) (desde a versão 2.5.0)

### `cargo:token-from-stdout <command> <args>`
Executa um subprocesso que retorna um token na saída padrão (`stdout`). Quebras de linha serão removidas.
* O processo herda a entrada padrão (`stdin`) e a saída de erro padrão (`stderr`) do usuário.
* Ele deve sair com código 0 em caso de sucesso e com um código diferente de zero em caso de erro.
* [`cargo login`] e [`cargo logout`] não são suportados e retornam um erro se forem usados.

As seguintes variáveis de ambiente serão fornecidas ao comando executado:

* `CARGO` --- Caminho para o binário `cargo` que está executando o comando.
* `CARGO_REGISTRY_INDEX_URL` --- A URL do índice do *registry*.
* `CARGO_REGISTRY_NAME_OPT` --- Nome opcional do *registry*. Não deve ser usado como chave de busca.

Os argumentos serão repassados ao subcomando.

[`cargo login`]: ../commands/cargo-login.md
[`cargo logout`]: ../commands/cargo-logout.md

<a id="credential-plugins"></a>
## Plugins de credenciais
Para plugins de provedores de credenciais que seguem o [protocolo de provedor de credenciais](credential-provider-protocol.md) do Cargo,
o valor de configuração deve ser uma string com o caminho para o executável (ou o nome do executável se estiver no `PATH`).

Por exemplo, para instalar o [cargo-credential-1password](https://crates.io/crates/cargo-credential-1password)
a partir do crates.io, faça o seguinte:

Instale o provedor com `cargo install cargo-credential-1password`

Na configuração, adicione à (ou crie a) chave `registry.global-credential-providers`:
```toml
[registry]
global-credential-providers = ["cargo:token", "cargo-credential-1password --account my.1password.com"]
```

Os valores em `global-credential-providers` são divididos nos espaços em caminho e argumentos de linha de comando. Para
definir um provedor de credenciais global em que o caminho ou os argumentos contenham espaços, use
a [tabela `[credential-alias]`](config.md#credential-alias).
