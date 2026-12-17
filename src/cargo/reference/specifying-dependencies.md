<a id="specifying-dependencies"></a>
# Especificando Dependências

Seus *crates* podem depender de outras bibliotecas do [crates.io] ou de outros
*registries*, repositórios `git` ou subdiretórios no seu sistema de arquivos local.
Você também pode sobrescrever temporariamente a localização de uma dependência --- por exemplo,
para poder testar uma correção de bug na dependência em que você está trabalhando
localmente. Você pode ter dependências diferentes para plataformas diferentes e
dependências que são usadas apenas durante o desenvolvimento. Vamos ver como
fazer cada uma dessas coisas.

<a id="specifying-dependencies-from-cratesio"></a>
## Especificando dependências do crates.io

O Cargo é configurado para procurar dependências no [crates.io] por padrão. Apenas
o nome e uma string de versão são necessários nesse caso. No [guia do
Cargo](../guide/index.md), especificamos uma dependência no *crate* `time`:

```toml
[dependencies]
time = "0.1.12"
```

A string de versão `"0.1.12"` é chamada de [requisito de versão](#version-requirement-syntax).
Ela especifica um intervalo de versões que podem ser selecionadas ao [resolver dependências](resolver.md).
Nesse caso, `"0.1.12"` representa o intervalo de versões `>=0.1.12, <0.2.0`.
Uma atualização é permitida se estiver dentro desse intervalo.
Nesse caso, se executarmos `cargo update time`, o Cargo deverá
nos atualizar para a versão `0.1.13` se ela for o lançamento `0.1.z` mais recente, mas não
nos atualizará para a `0.2.0`.

<a id="version-requirement-syntax"></a>
## Sintaxe de requisitos de versão

<a id="default-requirements"></a>
### Requisitos padrão

**Requisitos padrão** especificam uma versão mínima com a capacidade de atualizar para versões compatíveis com [SemVer].
As versões são consideradas compatíveis se o seu componente *major*/*minor*/*patch* não zero mais à esquerda for o mesmo.
Isso é diferente do [SemVer], que considera todos os *packages* pré-1.0.0 incompatíveis.

`1.2.3` é um exemplo de requisito padrão.

```notrust
1.2.3  :=  >=1.2.3, <2.0.0
1.2    :=  >=1.2.0, <2.0.0
1      :=  >=1.0.0, <2.0.0
0.2.3  :=  >=0.2.3, <0.3.0
0.2    :=  >=0.2.0, <0.3.0
0.0.3  :=  >=0.0.3, <0.0.4
0.0    :=  >=0.0.0, <0.1.0
0      :=  >=0.0.0, <1.0.0
```

<a id="caret-requirements"></a>
### Requisitos com circunflexo

**Requisitos com circunflexo** são a estratégia padrão de requisito de versão.
Essa estratégia de versionamento permite atualizações compatíveis com [SemVer].
Eles são especificados como requisitos de versão com um circunflexo inicial (`^`).

`^1.2.3` é um exemplo de requisito com circunflexo.

Omitir o circunflexo é uma sintaxe simplificada equivalente ao uso de requisitos com circunflexo.
Embora os requisitos com circunflexo sejam o padrão, recomenda-se usar a
sintaxe simplificada quando possível.

`log = "^1.2.3"` é exatamente equivalente a `log = "1.2.3"`.

<a id="tilde-requirements"></a>
### Requisitos com til

**Requisitos com til** especificam uma versão mínima com alguma capacidade de atualização.
Se você especificar uma versão *major*, *minor* e *patch* ou apenas uma versão *major* e *minor*,
somente alterações em nível de *patch* são permitidas. Se você especificar apenas uma versão
*major*, então alterações em nível de *minor* e *patch* são permitidas.

`~1.2.3` é um exemplo de requisito com til.

```notrust
~1.2.3  := >=1.2.3, <1.3.0
~1.2    := >=1.2.0, <1.3.0
~1      := >=1.0.0, <2.0.0
```

<a id="wildcard-requirements"></a>
### Requisitos com curinga

**Requisitos com curinga** permitem qualquer versão na posição em que o curinga está
posicionado.

`*`, `1.*` e `1.2.*` são exemplos de requisitos com curinga.

```notrust
*     := >=0.0.0
1.*   := >=1.0.0, <2.0.0
1.2.* := >=1.2.0, <1.3.0
```

> **Nota:** O [crates.io] não permite versões contendo apenas `*`.

<a id="comparison-requirements"></a>
### Requisitos de comparação

**Requisitos de comparação** permitem especificar manualmente um intervalo de versões ou uma
versão exata da qual depender.

Aqui estão alguns exemplos de requisitos de comparação:

```notrust
>= 1.2.0
> 1
< 2
= 1.2.3
```

<span id="multiple-requirements"></span>

<a id="multiple-version-requirements"></a>
### Múltiplos requisitos de versão

Como mostrado nos exemplos acima, múltiplos requisitos de versão podem ser
separados com uma vírgula, por exemplo, `>= 1.2, < 1.5`.
Todos os requisitos devem ser satisfeitos,
portanto requisitos que não se sobrepõem, como `<1.2, ^1.2.2`, resultam em nenhuma versão correspondente.

<a id="pre-releases"></a>
### Pré-lançamentos

Requisitos de versão excluem [versões de pré-lançamento](manifest.md#the-version-field), como `1.0.0-alpha`,
a menos que sejam solicitadas especificamente.
Por exemplo, se `1.0.0-alpha` do *package*
`foo` for publicada, um requisito `foo = "1.0"` *não* corresponderá e
retornará um erro. O pré-lançamento deve ser especificado, como `foo =
"1.0.0-alpha"`.
Da mesma forma, [`cargo install`] evitará pré-lançamentos, a menos que
seja explicitamente solicitado a instalar um.

O Cargo permite que pré-lançamentos "mais recentes" sejam usados automaticamente. Por exemplo, se
`1.0.0-beta` for publicada, um requisito `foo = "1.0.0-alpha"` permitirá
atualizar para a versão `beta`. Observe que isso funciona apenas na mesma versão de
lançamento; `foo = "1.0.0-alpha"` não permitirá atualizar para `foo = "1.0.1-alpha"`
ou `foo = "1.0.1-beta"`.

O Cargo também atualizará automaticamente de pré-lançamentos para versões lançadas compatíveis com SemVer.
O requisito `foo = "1.0.0-alpha"` permitirá atualizar para
`foo = "1.0.0"`, bem como para `foo = "1.2.0"`.

Esteja ciente de que versões de pré-lançamento podem ser instáveis e, por isso, deve-se tomar
cuidado ao usá-las. Alguns projetos podem optar por publicar mudanças incompatíveis
entre versões de pré-lançamento. Recomenda-se não usar dependências de pré-lançamento
em uma biblioteca se sua biblioteca também não for um pré-lançamento. Deve-se ter
cuidado também ao atualizar seu `Cargo.lock` e estar preparado caso uma
atualização de pré-lançamento cause problemas.

[`cargo install`]: ../commands/cargo-install.md

<a id="version-metadata"></a>
### Metadados de versão

[Metadados de versão](manifest.md#the-version-field), como `1.0.0+21AF26D3`,
são ignorados e não devem ser usados em requisitos de versão.

> **Cuidado:** Na dúvida, use o operador padrão de requisito de versão.
>
> Em circunstâncias raras, um *package* com uma "dependência pública"
> (que reexporta a dependência ou interopera com ela em sua API pública)
> que seja compatível com múltiplas versões incompatíveis com SemVer
> (por exemplo, usa apenas um tipo simples que não mudou entre lançamentos, como um `Id`)
> pode permitir que os usuários escolham qual versão da "dependência pública" usar.
> Nesse caso, um requisito de versão como `">=0.4, <2"` pode ser interessante.
> *No entanto*, os usuários do *package* provavelmente encontrarão erros e precisarão
> selecionar manualmente uma versão da "dependência pública" via `cargo update` se
> também dependerem dela, pois o Cargo pode escolher versões diferentes da "dependência
> pública" ao [resolver versões de dependências](resolver.md) (veja
> [#10599]).
>
> Evite restringir o limite superior de uma versão para qualquer valor menor que a
> próxima versão incompatível com SemVer
> (por exemplo, evite `">=2.0, <2.4"`, `"2.0.*"` ou `~2.0`),
> pois outros *packages* na árvore de dependências podem
> exigir uma versão mais recente, levando a um erro sem resolução possível (veja [#9029]).
> Considere se controlar a versão no seu [`Cargo.lock`] não seria mais
> apropriado.
>
> Em alguns casos, isso não importará ou os benefícios podem superar o custo, incluindo:
> - Quando ninguém mais depende do seu *package*; por exemplo, ele possui apenas um `[[bin]]`
> - Ao depender de um *package* em pré-lançamento e desejar evitar mudanças
>   incompatíveis, um `"=1.2.3-alpha.3"` totalmente especificado pode se justificar (veja
>   [#2222])
> - Quando uma biblioteca reexporta uma *proc-macro*, mas a *proc-macro* gera código que
>   chama a biblioteca que a reexporta, um `=1.2.3` totalmente especificado pode se
>   justificar para garantir que a *proc-macro* não seja mais recente que a biblioteca reexportadora
>   e não gere código que use partes da API que não existem na
>   versão atual

[`Cargo.lock`]: ../guide/cargo-toml-vs-cargo-lock.md
[#2222]: https://github.com/rust-lang/cargo/issues/2222
[#9029]: https://github.com/rust-lang/cargo/issues/9029
[#10599]: https://github.com/rust-lang/cargo/issues/10599

<a id="specifying-dependencies-from-other-registries"></a>
## Especificando dependências de outros *registries*

Para especificar uma dependência de um *registry* diferente do [crates.io], defina a chave `registry`
com o nome do *registry* a ser usado:

```toml
[dependencies]
some-crate = { version = "1.0", registry = "my-registry" }
```

onde `my-registry` é o nome do *registry* configurado no arquivo `.cargo/config.toml`.
Consulte a [documentação de *registries*][registries documentation] para mais informações.

> **Nota:** O [crates.io] não permite que *packages* sejam publicados com
> dependências em código publicado fora do [crates.io].

[registries documentation]: registries.md

<a id="specifying-dependencies-from-git-repositories"></a>
## Especificando dependências de repositórios `git`

Para depender de uma biblioteca localizada em um repositório `git`, a informação mínima
que você precisa especificar é a localização do repositório com a chave `git`:

```toml
[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git" }
```

O Cargo busca o repositório `git` nessa localização e percorre a árvore de arquivos para encontrar
o arquivo `Cargo.toml` do *crate* solicitado em qualquer lugar dentro do repositório `git`.
Por exemplo, `regex-lite` e `regex-syntax` são membros do repositório `rust-lang/regex`
e podem ser referenciados pela URL raiz do repositório (`https://github.com/rust-lang/regex.git`),
independentemente de onde residam na árvore de arquivos.

```toml
regex-lite   = { git = "https://github.com/rust-lang/regex.git" }
regex-syntax = { git = "https://github.com/rust-lang/regex.git" }
```

A regra acima não se aplica a [dependências de caminho (`path`)](#specifying-path-dependencies).

<a id="choice-of-commit"></a>
### Escolha de commit

O Cargo assume que pretendemos usar o commit mais recente no branch padrão para compilar
nosso *package* se especificarmos apenas a URL do repositório, como nos exemplos acima.

Você pode combinar a chave `git` com as chaves `rev`, `tag` ou `branch` para ser mais específico sobre
qual commit usar. Aqui está um exemplo usando o commit mais recente em um branch chamado `next`:

```toml
[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git", branch = "next" }
```

Qualquer coisa que não seja um branch ou uma tag enquadra-se na chave `rev`. Isso pode ser um hash de
commit como `rev = "4c59b707"`, ou uma referência nomeada exposta pelo repositório
remoto, como `rev = "refs/pull/493/head"`.

Quais referências estão disponíveis para a chave `rev` varia conforme onde o repositório está hospedado.
O GitHub expõe uma referência para o commit mais recente de cada *pull request*, como no exemplo acima.
Outros servidores git podem fornecer algo equivalente sob um esquema de nomenclatura diferente.

**Mais exemplos de dependências `git`:**

```toml
# o sufixo .git pode ser omitido se o servidor aceitar essas URLs - ambos os exemplos funcionam igual
regex = { git = "https://github.com/rust-lang/regex" }
regex = { git = "https://github.com/rust-lang/regex.git" }

# um commit com uma tag específica
regex = { git = "https://github.com/rust-lang/regex.git", tag = "1.10.3" }

# um commit pelo seu hash SHA1
regex = { git = "https://github.com/rust-lang/regex.git", rev = "0c0990399270277832fbb5b91a1fa118e6f63dba" }

# commit HEAD do PR 493
regex = { git = "https://github.com/rust-lang/regex.git", rev = "refs/pull/493/head" }

# EXEMPLOS INVÁLIDOS

# especificar o commit após # ignora o ID do commit e gera um aviso
regex = { git = "https://github.com/rust-lang/regex.git#4c59b70" }

# git e path não podem ser usados ao mesmo tempo
regex = { git = "https://github.com/rust-lang/regex.git#4c59b70", path = "../regex" }
```

O Cargo fixa (*locks*) os commits de dependências `git` no arquivo `Cargo.lock` no momento em que são adicionadas
e verifica atualizações apenas quando você executa o comando `cargo update`.

<a id="the-role-of-the-version-key"></a>
### O papel da chave `version`

A chave `version` sempre implica que o *package* está disponível em um *registry*,
independentemente da presença das chaves `git` ou `path`.

A chave `version` _não_ afeta qual commit é usado quando o Cargo obtém a dependência `git`,
mas o Cargo verifica a informação de versão no arquivo `Cargo.toml` da dependência
em relação à chave `version` e gera um erro se a verificação falhar.

Neste exemplo, o Cargo obtém o commit HEAD do branch chamado `next` do Git e verifica se a versão do *crate*
é compatível com `version = "1.10.3"`:

```toml
[dependencies]
regex = { version = "1.10.3", git = "https://github.com/rust-lang/regex.git", branch = "next" }
```

As chaves `version`, `git` e `path` são consideradas locais separados para resolver a dependência.
Consulte a seção [Múltiplos locais](#multiple-locations) abaixo para explicações detalhadas.

> **Nota:** O [crates.io] não permite que *packages* sejam publicados com
> dependências em código publicado fora do próprio [crates.io]
> ([dev-dependencies] são ignoradas). Consulte a seção [Múltiplos
> locais](#multiple-locations) para uma alternativa de fallback para dependências `git`
> e `path`.

<a id="git-submodules"></a>
### Submódulos Git

Ao clonar uma dependência `git`,
o Cargo busca automaticamente seus submódulos de forma recursiva
para que todo o código necessário esteja disponível para a compilação.

Para pular a obtenção de submódulos não relacionados à compilação,
você pode definir [`submodule.<name>.update = none`][submodule-update] no `.gitmodules` do repositório da dependência.
Isso requer acesso de escrita ao repositório e desabilitará atualizações de submódulos de forma mais geral.

[submodule-update]: https://git-scm.com/docs/gitmodules#Documentation/gitmodules.txt-submodulenameupdate

<a id="accessing-private-git-repositories"></a>
### Acessando repositórios Git privados

Consulte [Autenticação Git](../appendix/git-authentication.md) para obter ajuda com autenticação Git para repositórios privados.

<a id="specifying-path-dependencies"></a>
## Especificando dependências de caminho (*path*)

Com o tempo, nosso *package* `hello_world` do [guia](../guide/index.md) cresceu
significativamente em tamanho! Chegou ao ponto em que provavelmente queremos
separar um *crate* distinto para que outros possam usar. Para fazer isso, o Cargo suporta **dependências
de caminho (*path*)**, que normalmente são sub-*crates* que vivem dentro de um único repositório.
Vamos começar criando um novo *crate* dentro do nosso *package* `hello_world`:

```console
# dentro de hello_world/
$ cargo new hello_utils
```

Isso criará uma nova pasta `hello_utils`, dentro da qual um `Cargo.toml` e uma
pasta `src` estão prontos para serem configurados. Para informar o Cargo sobre isso, abra
`hello_world/Cargo.toml` e adicione `hello_utils` às suas dependências:

```toml
[dependencies]
hello_utils = { path = "hello_utils" }
```

Isso diz ao Cargo que dependemos de um *crate* chamado `hello_utils`, que é encontrado
na pasta `hello_utils`, relativa ao arquivo `Cargo.toml` no qual isso está escrito.

O próximo `cargo build` compilará automaticamente `hello_utils` e
todas as suas dependências.

<a id="no-local-path-traversal"></a>
### Sem travessia de caminhos locais

Os caminhos locais devem apontar para a pasta exata com o `Cargo.toml` da dependência.
Ao contrário das dependências `git`, o Cargo não percorre caminhos locais.
Por exemplo, se `regex-lite` e `regex-syntax` forem membros de um
repositório `rust-lang/regex` clonado localmente, eles deverão ser referenciados pelo caminho completo:

```toml
# a chave git aceita a URL raiz do repositório e o Cargo percorre a árvore para encontrar o crate
[dependencies]
regex-lite   = { git = "https://github.com/rust-lang/regex.git" }
regex-syntax = { git = "https://github.com/rust-lang/regex.git" }

# a chave path exige que o nome do membro seja incluído no caminho local
[dependencies]
regex-lite   = { path = "../regex/regex-lite" }
regex-syntax = { path = "../regex/regex-syntax" }
```

<a id="local-paths-in-published-crates"></a>
### Caminhos locais em *crates* publicados

*Crates* que usam dependências especificadas apenas com um caminho (`path`) não são
permitidos no [crates.io].

Se quiséssemos publicar nosso *crate* `hello_world`,
precisaríamos publicar uma versão de `hello_utils` no [crates.io] como um *crate* separado
e especificar sua versão na linha de dependências de `hello_world`:

```toml
[dependencies]
hello_utils = { path = "hello_utils", version = "0.1.0" }
```

O uso das chaves `path` e `version` juntas é explicado na seção [Múltiplos locais](#multiple-locations).

> **Nota:** O [crates.io] não permite que *packages* sejam publicados com
> dependências em código publicado fora do [crates.io], exceto para [dev-dependencies].
> Consulte a seção [Múltiplos locais](#multiple-locations)
> para uma alternativa de fallback para dependências `git` e `path`.

<a id="multiple-locations"></a>
## Múltiplos locais

É possível especificar tanto uma versão de *registry* quanto uma localização `git` ou
`path`. A dependência `git` ou `path` será usada localmente (caso em que
a `version` é verificada em relação à cópia local), e quando publicado em um
*registry* como o [crates.io], ele usará a versão do *registry*. Outras
combinações não são permitidas. Exemplos:

```toml
[dependencies]
# Usa `my-bitflags` quando usado localmente e usa a
# versão 1.0 do crates.io quando publicado.
bitflags = { path = "my-bitflags", version = "1.0" }

# Usa o repositório git fornecido quando usado localmente e usa a
# versão 1.0 do crates.io quando publicado.
smallvec = { git = "https://github.com/servo/rust-smallvec.git", version = "1.0" }

# Nota: se uma versão não corresponder, o Cargo falhará ao compilar!
```

Um exemplo em que isso pode ser útil é quando você dividiu uma biblioteca em
múltiplos *packages* dentro do mesmo *workspace*. Você pode então usar dependências `path`
para apontar para os *packages* locais dentro do *workspace* a fim de usar a
versão local durante o desenvolvimento e, em seguida, usar a versão do [crates.io] depois que ela
for publicada. Isso é semelhante a especificar uma
[sobrescrita](overriding-dependencies.md), mas aplica-se apenas a esta
declaração de dependência específica.

<a id="platform-specific-dependencies"></a>
## Dependências específicas de plataforma

Dependências específicas de plataforma seguem o mesmo formato, mas são listadas sob uma
seção `target`. Normalmente, uma [sintaxe semelhante ao
`#[cfg]`](https://doc.rust-lang.org/reference/conditional-compilation.html) do Rust será usada para definir
essas seções:

```toml
[target.'cfg(windows)'.dependencies]
winhttp = "0.4.0"

[target.'cfg(unix)'.dependencies]
openssl = "1.0.1"

[target.'cfg(target_arch = "x86")'.dependencies]
native-i686 = { path = "native/i686" }

[target.'cfg(target_arch = "x86_64")'.dependencies]
native-x86_64 = { path = "native/x86_64" }
```

Assim como no Rust, a sintaxe aqui suporta os operadores `not`, `any` e `all`
para combinar vários pares de nome/valor de `cfg`.

Se você quiser saber quais *targets* `cfg` estão disponíveis na sua plataforma, execute
`rustc --print=cfg` na linha de comando. Se você quiser saber quais *targets* `cfg`
estão disponíveis para outra plataforma, como Windows de 64 bits,
execute `rustc --print=cfg --target=x86_64-pc-windows-msvc`.

Diferentemente do seu código-fonte Rust, você não pode usar
`[target.'cfg(feature = "fancy-feature")'.dependencies]` para adicionar dependências
com base em *features* opcionais. Em vez disso, use [a seção `[features]`](features.md):

```toml
[dependencies]
foo = { version = "1.0", optional = true }
bar = { version = "1.0", optional = true }

[features]
fancy-feature = ["foo", "bar"]
```

O mesmo se aplica a `cfg(debug_assertions)`, `cfg(test)` e `cfg(proc_macro)`.
Esses valores não funcionarão como esperado e sempre terão o valor padrão
retornado por `rustc --print=cfg`.
Atualmente não há maneira de adicionar dependências com base nesses valores de configuração.

Além da sintaxe `#[cfg]`, o Cargo também suporta listar o *target* completo
ao qual as dependências se aplicam:

```toml
[target.x86_64-pc-windows-gnu.dependencies]
winhttp = "0.4.0"

[target.i686-unknown-linux-gnu.dependencies]
openssl = "1.0.1"
```

<a id="custom-target-specifications"></a>
### Especificações de *target* personalizadas

Se você estiver usando uma especificação de *target* personalizada (como `--target
foo/bar.json`), use o nome base do arquivo sem a extensão `.json`:

```toml
[target.bar.dependencies]
winhttp = "0.4.0"

[target.my-special-i686-platform.dependencies]
openssl = "1.0.1"
native = { path = "native/i686" }
```

> **Nota:** Especificações de *target* personalizadas não são utilizáveis no canal estável (*stable*).

<a id="development-dependencies"></a>
## Dependências de desenvolvimento

Você pode adicionar uma seção `[dev-dependencies]` ao seu `Cargo.toml`, cujo formato
é equivalente a `[dependencies]`:

```toml
[dev-dependencies]
tempfile = "3"
```

Dependências de desenvolvimento (*dev-dependencies*) não são usadas ao compilar
um *package* para construção normal, mas são usadas para compilar testes, exemplos e
benchmarks.

Essas dependências *não* são propagadas para outros *packages* que dependam deste
*package*.

Você também pode ter dependências de desenvolvimento específicas de *target* usando
`dev-dependencies` no cabeçalho da seção `target` em vez de `dependencies`. Por
exemplo:

```toml
[target.'cfg(unix)'.dev-dependencies]
mio = "0.0.1"
```

> **Nota:** Quando um *package* é publicado, apenas `dev-dependencies` que especificam uma
> `version` serão incluídas no *crate* publicado. Para a maioria dos casos de uso,
> `dev-dependencies` não são necessárias quando o *package* é publicado, embora alguns usuários (como
> empacotadores de sistemas operacionais) possam querer executar testes dentro de um *crate*, portanto fornecer uma `version`, se
> possível, ainda pode ser benéfico.

<a id="build-dependencies"></a>
## Dependências de build

Você pode depender de outros *crates* baseados em Cargo para usar nos seus scripts de build (`build.rs`).
Dependências são declaradas através da seção `build-dependencies` do
manifesto (`Cargo.toml`):

```toml
[build-dependencies]
cc = "1.0.3"
```


Você também pode ter dependências de build específicas de *target* usando
`build-dependencies` no cabeçalho da seção `target` em vez de `dependencies`. Por
exemplo:

```toml
[target.'cfg(unix)'.build-dependencies]
cc = "1.0.3"
```

Nesse caso, a dependência só será compilada quando a plataforma hospedeira corresponder ao
alvo (*target*) especificado.

O script de build (`build.rs`) **não** tem acesso às dependências listadas
na seção `dependencies` ou `dev-dependencies`. Da mesma forma, dependências de build
não estarão disponíveis para o próprio *package*,
a menos que também estejam listadas na seção `dependencies`. Um *package*
em si e seu script de build (`build.rs`) são compilados separadamente, portanto suas
dependências não precisam coincidir. O Cargo é mantido mais simples e limpo ao
usar dependências independentes para propósitos independentes.

<a id="choosing-features"></a>
## Escolhendo *features*

Se um *package* do qual você depende oferece *features* condicionais, você pode
especificar quais usar:

```toml
[dependencies.awesome]
version = "1.3.5"
default-features = false # não inclui as features padrão e, opcionalmente,
                         # seleciona features individuais
features = ["secure-password", "civet"]
```

Mais informações sobre *features* podem ser encontradas no [capítulo de
*features*](features.md#dependency-features).

<a id="renaming-dependencies-in-cargotoml"></a>
## Renomeando dependências no `Cargo.toml`

Ao escrever uma seção `[dependencies]` no `Cargo.toml`, a chave que você escreve para uma
dependência normalmente corresponde ao nome do *crate* do qual você importa no
código. Para alguns projetos, no entanto, você pode desejar referenciar o *crate* com um
nome diferente no código, independentemente de como ele esteja publicado no crates.io. Por
exemplo, você pode desejar:

* Evitar a necessidade de `use foo as bar` no código-fonte Rust.
* Depender de múltiplas versões de um *crate*.
* Depender de *crates* com o mesmo nome vindos de diferentes *registries*.

Para dar suporte a isso, o Cargo oferece uma chave `package` na seção `[dependencies]`
para indicar de qual *package* se deve depender:

```toml
[package]
name = "mypackage"
version = "0.0.1"

[dependencies]
foo = "0.1"
bar = { git = "https://github.com/example/project.git", package = "foo" }
baz = { version = "0.1", registry = "custom", package = "foo" }
```

Neste exemplo, três *crates* passam a estar disponíveis no seu código Rust:

```rust,ignore
extern crate foo; // crates.io
extern crate bar; // repositório git
extern crate baz; // registry `custom`
```

Todos esses três *crates* têm o nome de *package* `foo` em seus próprios
`Cargo.toml`, então estamos usando explicitamente a chave `package` para informar ao Cargo que
queremos o *package* `foo`, embora o estejamos chamando por outro nome localmente.
A chave `package`, se não especificada, assume por padrão o nome da dependência
que está sendo solicitada.

Observe que se você tiver uma dependência opcional como:

```toml
[dependencies]
bar = { version = "0.1", package = 'foo', optional = true }
```

você está dependendo do *crate* `foo` do crates.io, mas o seu *crate* tem uma *feature* `bar`
em vez de uma *feature* `foo`. Ou seja, nomes de *features* adotam o
nome da dependência, e não o nome do *package*, quando renomeados.

Habilitar dependências transitivas funciona de forma semelhante; por exemplo, poderíamos adicionar o
seguinte ao manifesto (`Cargo.toml`) acima:

```toml
[features]
log-debug = ['bar/log-debug'] # usar 'foo/log-debug' seria um erro!
```

<a id="inheriting-a-dependency-from-a-workspace"></a>
## Herdando uma dependência de um *workspace*

Dependências podem ser herdadas de um *workspace* especificando a
dependência na tabela [`[workspace.dependencies]`][workspace.dependencies] do *workspace*.
Depois disso, adicione-a à tabela `[dependencies]` com `workspace = true`.

Junto com a chave `workspace`, dependências também podem incluir estas chaves:
- [`optional`][optional]: Observe que a tabela `[workspace.dependencies]` não tem permissão para especificar `optional`.
- [`features`][features]: Estas são aditivas em relação às *features* declaradas em `[workspace.dependencies]`
- [`default-features`][default-features] (*Packages* da edição 2024, requer Rust 1.99+):
  Sobrescreve o valor definido em `[workspace.dependencies]`.
  Se nem o *package* nem o *workspace* especificarem `default-features`, o padrão é `true`.
  Antes do Rust 1.99, ou em edições anteriores, `default-features = false` no nível do *package*
  pode ser ignorado ou rejeitado, a menos que a dependência do *workspace* também desabilite as *features* padrão.

Além de `optional`, `features` e `default-features`, dependências herdadas
não podem usar nenhuma outra chave de dependência (como `version`).

Dependências nas seções `[dependencies]`, `[dev-dependencies]`, `[build-dependencies]` e
`[target."...".dependencies]` suportam a capacidade de referenciar a
definição das dependências em `[workspace.dependencies]`.

```toml
[package]
name = "bar"
version = "0.2.0"
edition = "2024"

[dependencies]
regex = { workspace = true, features = ["unicode"] }
serde = { workspace = true, default-features = false }

[build-dependencies]
cc.workspace = true

[dev-dependencies]
rand = { workspace = true, optional = true }
```


[SemVer]: https://semver.org
[crates.io]: https://crates.io/
[dev-dependencies]: #development-dependencies
[workspace.dependencies]: workspaces.md#the-dependencies-table
[optional]: features.md#optional-dependencies
[features]: features.md
[default-features]: features.md#dependency-features
