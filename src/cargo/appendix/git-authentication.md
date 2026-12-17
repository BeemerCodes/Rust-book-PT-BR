<a id="git-authentication"></a>
# Autenticação Git

Por padrão, o Cargo delega ao git a autenticação ao usar dependências git e *registries*.
Este apêndice contém algumas informações para configurar a
autenticação git de uma maneira que funcione com o Cargo
quando [`net.git-fetch-with-cli`] está desabilitada.

> **Nota:**
> O Cargo não requer autenticação para dependências git públicas;
> portanto, se você vir uma falha de autenticação nesse contexto, certifique-se de que a
> URL está correta.

<a id="https-authentication"></a>
## Autenticação HTTPS

A autenticação HTTPS requer o mecanismo [`credential.helper`]. Existem
múltiplos auxiliares de credenciais (*credential helpers*), e você especifica aquele que deseja usar no seu
arquivo de configuração global do git.

```ini
# ~/.gitconfig

[credential]
helper = store
```

O Cargo não solicita senhas, portanto, para a maioria dos *helpers*, você precisará fornecer
ao *helper* o nome de usuário e a senha iniciais antes de executar o Cargo. Uma maneira de fazer
isso é executar `git clone` do repositório git privado e inserir o
nome de usuário e a senha.

> **Dica:**
> Usuários de macOS podem considerar usar o helper osxkeychain.<br>
> Usuários de Windows podem considerar usar o helper [GCM].

> **Nota:**
> Usuários de Windows precisarão garantir que o shell `sh` esteja
> disponível no seu `PATH`. Isso normalmente fica disponível com a instalação do Git for
> Windows.

<a id="ssh-authentication"></a>
## Autenticação SSH

A autenticação SSH requer que o `ssh-agent` esteja em execução para obter a chave SSH.
Certifique-se de que as variáveis de ambiente apropriadas estejam configuradas (`SSH_AUTH_SOCK` na
maioria dos sistemas do tipo Unix) e que as chaves corretas tenham sido adicionadas (com `ssh-add`).

No Windows, é possível usar o Pageant (parte do [PuTTY]) ou o `ssh-agent`.
Para usar o `ssh-agent`, o Cargo precisa usar o OpenSSH distribuído como parte
do Windows, pois o Cargo não dá suporte aos soquetes de domínio Unix simulados usados
pelo MinGW ou Cygwin.
Mais informações sobre como instalar no Windows podem ser encontradas na [documentação de
instalação da Microsoft][Microsoft installation documentation], e a página sobre [gerenciamento de chaves][key management] contém instruções
sobre como iniciar o `ssh-agent` e adicionar chaves.

> **Nota:**
> O Cargo não dá suporte às URLs SSH abreviadas do git, como
> `git@example.com:user/repo.git`. Use uma URL SSH completa, como
> `ssh://git@example.com/user/repo.git`.

> **Nota:**
> Arquivos de configuração SSH (como o `~/.ssh/config` do OpenSSH) não são
> usados pela biblioteca SSH integrada do Cargo. Requisitos mais avançados devem usar
> [`net.git-fetch-with-cli`].

<a id="ssh-known-hosts"></a>
### Hosts Conhecidos SSH (*SSH Known Hosts*)

Ao se conectar a um host SSH, o Cargo deve verificar a identidade do host
usando "hosts conhecidos" (*known hosts*), que são uma lista de chaves de host. O Cargo pode procurar esses
hosts conhecidos em arquivos `known_hosts` no estilo OpenSSH localizados em seus locais
padrão (`.ssh/known_hosts` no seu diretório home, ou
`/etc/ssh/ssh_known_hosts` em plataformas do tipo Unix, ou
`%PROGRAMDATA%\ssh\ssh_known_hosts` no Windows). Mais informações sobre esses
arquivos podem ser encontradas na [página de manual do sshd][sshd man page]. Como alternativa, as chaves podem ser
configuradas em um arquivo de configuração do Cargo com [`net.ssh.known-hosts`].

Ao se conectar a um host SSH antes de os hosts conhecidos terem sido configurados,
o Cargo exibirá uma mensagem de erro instruindo você sobre como adicionar a chave do host.
Isso também inclui uma "impressão digital" (*fingerprint*), que é um hash menor da chave do host,
que deve ser mais fácil de verificar visualmente. O administrador do servidor pode obter
a impressão digital executando `ssh-keygen` na chave pública (por exemplo,
`ssh-keygen -l -f /etc/ssh/ssh_host_ecdsa_key.pub`). Sites bem conhecidos podem
publicar suas impressões digitais na web; por exemplo, o GitHub publica as suas em
<https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints>.

O Cargo já vem com as chaves de host para o [github.com](https://github.com) integradas.
Se elas mudarem um dia, você poderá adicionar as novas chaves à configuração ou ao arquivo `known_hosts`.

> **Aviso:**
> O Cargo não dá suporte aos marcadores `@cert-authority` ou `@revoked`
> em arquivos `known_hosts`. Para fazer uso dessa funcionalidade, use
> [`net.git-fetch-with-cli`]. Esta também é uma boa dica se o cliente SSH do Cargo
> não estiver se comportando da maneira que você espera.

[`credential.helper`]: https://git-scm.com/book/en/v2/Git-Tools-Credential-Storage
[`net.git-fetch-with-cli`]: ../reference/config.md#netgit-fetch-with-cli
[`net.ssh.known-hosts`]: ../reference/config.md#netsshknown-hosts
[GCM]: https://github.com/microsoft/Git-Credential-Manager-Core/
[PuTTY]: https://www.chiark.greenend.org.uk/~sgtatham/putty/
[Microsoft installation documentation]: https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse
[key management]: https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement
[sshd man page]: https://man.openbsd.org/sshd#SSH_KNOWN_HOSTS_FILE_FORMAT
