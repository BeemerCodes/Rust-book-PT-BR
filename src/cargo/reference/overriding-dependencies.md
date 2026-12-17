<a id="overriding-dependencies"></a>
# Sobrescrevendo Dependências

A necessidade de sobrescrever uma dependência pode surgir em diversos cenários.
A maioria deles, no entanto, resume-se à capacidade de trabalhar com um *crate* antes
que ele tenha sido publicado no [crates.io]. Por exemplo:

* Um *crate* no qual você está trabalhando também é usado em uma aplicação muito maior que você
  está desenvolvendo, e você gostaria de testar uma correção de bug na biblioteca dentro da
  aplicação maior.
* Um *crate* *upstream* no qual você não trabalha tem uma nova *feature* ou correção de bug no
  branch master de seu repositório git que você gostaria de testar.
* Você está prestes a publicar uma nova versão *major* do seu *crate*, mas gostaria de
  fazer testes de integração em um *package* inteiro para garantir que a nova versão
  *major* funcione.
* Você enviou uma correção para um *crate* *upstream* referente a um bug que encontrou, mas
  gostaria que sua aplicação começasse a depender imediatamente da versão corrigida
  do *crate* para não ficar bloqueado aguardando o *merge* da correção.

Esses cenários podem ser resolvidos com a [seção `[patch]` do
manifesto (`Cargo.toml`)](#the-patch-section).

Este capítulo percorre alguns casos de uso diferentes e inclui detalhes
sobre as diferentes formas de sobrescrever uma dependência.

* Exemplos de casos de uso
    * [Testando uma correção de bug](#testing-a-bugfix)
    * [Trabalhando com uma versão *minor* não publicada](#working-with-an-unpublished-minor-version)
        * [Sobrescrevendo a URL do repositório](#overriding-repository-url)
    * [Pré-publicando uma mudança incompatível (*breaking change*)](#prepublishing-a-breaking-change)
    * [Usando `[patch]` com múltiplas versões](#using-patch-with-multiple-versions)
* Referência
    * [A seção `[patch]`](#the-patch-section)
    * [A seção `[replace]`](#the-replace-section)
    * [Sobrescritas com `paths`](#paths-overrides)

> **Nota:** Veja também como especificar uma dependência com [múltiplos locais][multiple locations], que
> pode ser usado para sobrescrever a fonte de uma única declaração de dependência em um
> *package* local.

<a id="testing-a-bugfix"></a>
## Testando uma correção de bug

Digamos que você esteja trabalhando com o [*crate* `uuid`][`uuid` crate], mas enquanto trabalha nele
você descobre um bug. Como você é bastante proativo, decide também tentar
corrigir o bug! Originalmente, seu manifesto (`Cargo.toml`) terá esta aparência:

[`uuid` crate]: https://crates.io/crates/uuid

```toml
[package]
name = "my-library"
version = "0.1.0"

[dependencies]
uuid = "1.0"
```

A primeira coisa que faremos é clonar o [repositório do `uuid`][uuid-repository]
localmente via:

```console
$ git clone https://github.com/uuid-rs/uuid.git
```

Em seguida, editaremos o manifesto (`Cargo.toml`) de `my-library` para conter:

```toml
[patch.crates-io]
uuid = { path = "../path/to/uuid" }
```

Aqui declaramos que estamos aplicando um *patch* na fonte `crates-io` com uma nova
dependência. Isso adicionará efetivamente a versão obtida localmente do `uuid` ao
*registry* do crates.io para o nosso *package* local.

Em seguida, precisamos garantir que nosso arquivo de trava (*lockfile*) seja atualizado para usar essa nova versão
do `uuid`, de modo que nosso *package* use a cópia local em vez da versão do
crates.io. O funcionamento do `[patch]` consiste em carregar a dependência em
`../path/to/uuid` e, sempre que o crates.io for consultado por versões de `uuid`,
ele *também* retornará a versão local.

Isso significa que o número de versão da cópia local é significativo e afetará
se o *patch* será usado. Nosso manifesto (`Cargo.toml`) declarou `uuid = "1.0"`, o que
significa que resolveremos apenas para `>= 1.0.0, < 2.0.0`, e o algoritmo ganancioso de resolução
do Cargo também significa que resolveremos para a versão máxima dentro desse
intervalo. Normalmente isso não importa, pois a versão do repositório git já
será maior ou igual à versão máxima publicada no crates.io, mas é
importante ter isso em mente!

De qualquer forma, normalmente tudo o que você precisa fazer agora é:

```console
$ cargo build
   Compiling uuid v1.0.0 (.../uuid)
   Compiling my-library v0.1.0 (.../my-library)
    Finished dev [unoptimized + debuginfo] target(s) in 0.32 secs
```

E pronto! Agora você está compilando com a versão local do `uuid` (observe o
caminho entre parênteses na saída da compilação). Se você não vir a versão do caminho local sendo
compilada, pode ser necessário executar `cargo update uuid --precise $version`, onde
`$version` é a versão da cópia local do `uuid`.

Depois de corrigir o bug encontrado originalmente, a próxima coisa que você provavelmente
vai querer fazer é enviar essa correção como um *pull request* para o próprio *crate* `uuid`. Depois
de fazer isso, você também pode atualizar a seção `[patch]`. A listagem
dentro de `[patch]` funciona exatamente como a seção `[dependencies]`; portanto, assim que seu *pull
request* passar pelo *merge*, você pode alterar sua dependência `path` para:

```toml
[patch.crates-io]
uuid = { git = 'https://github.com/uuid-rs/uuid.git' }
```

[uuid-repository]: https://github.com/uuid-rs/uuid

<a id="working-with-an-unpublished-minor-version"></a>
## Trabalhando com uma versão *minor* não publicada

Agora vamos mudar um pouco o foco de correções de bugs para a adição de *features*. Enquanto trabalha em
`my-library`, você descobre que uma nova *feature* inteira é necessária no *crate*
`uuid`. Você implementou essa *feature*, testou-a localmente conforme acima com `[patch]`
e enviou um *pull request*. Vamos ver como você pode continuar usando e testando-a
antes de ela ser efetivamente publicada.

Digamos também que a versão atual do `uuid` no crates.io seja `1.0.0`, mas,
desde então, o branch master do repositório git foi atualizado para `1.0.1`. Esse
branch inclui a nova *feature* que você enviou anteriormente. Para usar esse
repositório, editaremos nosso `Cargo.toml` para que fique assim:

```toml
[package]
name = "my-library"
version = "0.1.0"

[dependencies]
uuid = "1.0.1"

[patch.crates-io]
uuid = { git = 'https://github.com/uuid-rs/uuid.git' }
```

Observe que nossa dependência local em `uuid` foi atualizada para `1.0.1`, pois é
o que realmente precisaremos assim que o *crate* for publicado. Essa versão ainda não
existe no crates.io, porém a fornecemos usando a seção `[patch]` do
manifesto (`Cargo.toml`).

Agora, quando nossa biblioteca for compilada, o Cargo buscará `uuid` no repositório git e
resolverá para a versão 1.0.1 dentro do repositório em vez de tentar baixar uma versão
do crates.io. Assim que a 1.0.1 for publicada no crates.io, a seção `[patch]` poderá
ser removida.

Também vale notar que `[patch]` se aplica *transitivamente*. Digamos que você use
`my-library` em um *package* maior, como:

```toml
[package]
name = "my-binary"
version = "0.1.0"

[dependencies]
my-library = { git = 'https://example.com/git/my-library' }
uuid = "1.0"

[patch.crates-io]
uuid = { git = 'https://github.com/uuid-rs/uuid.git' }
```

Lembre-se de que `[patch]` é aplicável *transitivamente*, mas só pode ser definido no
*nível raiz* (*top level*), então os consumidores de `my-library` precisam repetir a seção `[patch]`
se necessário. Aqui, porém, o novo *crate* `uuid` se aplica *tanto* à nossa dependência em
`uuid` quanto à dependência `my-library -> uuid`. O *crate* `uuid` será resolvido para
uma única versão para todo este grafo de *crates*, 1.0.1, e será obtido do repositório
git.

<a id="overriding-repository-url"></a>
### Sobrescrevendo a URL do repositório

Caso a dependência que você deseja sobrescrever não seja carregada do `crates.io`,
você precisará mudar um pouco a forma como usa `[patch]`. Por exemplo, se a
dependência for uma dependência git, você pode sobrescrevê-la para um caminho local com:

```toml
[patch."https://github.com/your/repository"]
my-library = { path = "../my-library/path" }
```

E pronto!

<a id="prepublishing-a-breaking-change"></a>
## Pré-publicando uma mudança incompatível (*breaking change*)

Vamos analisar o trabalho com uma nova versão *major* de um *crate*, normalmente
acompanhada por mudanças incompatíveis (*breaking changes*). Mantendo nossos *crates* anteriores, isso
significa que estaremos criando a versão 2.0.0 do *crate* `uuid`. Depois de
enviar todas as alterações *upstream*, podemos atualizar nosso manifesto (`Cargo.toml`) de
`my-library` para ficar assim:

```toml
[dependencies]
uuid = "2.0"

[patch.crates-io]
uuid = { git = "https://github.com/uuid-rs/uuid.git", branch = "2.0.0" }
```

E pronto! Assim como no exemplo anterior, a versão 2.0.0 ainda não
existe no crates.io, mas ainda podemos incluí-la por meio de uma dependência git através
do uso da seção `[patch]`. Como exercício mental, vamos dar mais uma
olhada no manifesto (`Cargo.toml`) de `my-binary` mostrado acima também:

```toml
[package]
name = "my-binary"
version = "0.1.0"

[dependencies]
my-library = { git = 'https://example.com/git/my-library' }
uuid = "1.0"

[patch.crates-io]
uuid = { git = 'https://github.com/uuid-rs/uuid.git', branch = '2.0.0' }
```

Observe que isso na verdade resolverá para duas versões do *crate* `uuid`. O
*crate* `my-binary` continuará usando a série 1.x.y do *crate* `uuid`, mas
o *crate* `my-library` usará a versão `2.0.0` do `uuid`. Isso permitirá que você
implemente gradualmente mudanças incompatíveis em um *crate* ao longo de um grafo de dependências
sem ser forçado a atualizar tudo de uma só vez.

<a id="using-patch-with-multiple-versions"></a>
## Usando `[patch]` com múltiplas versões

Você pode aplicar *patch* em múltiplas versões do mesmo *crate* com a chave `package`
usada para renomear dependências. Por exemplo, digamos que o *crate* `serde` tenha
uma correção de bug que gostaríamos de usar na sua série `1.*`, mas também gostaríamos de
prototipar usando uma versão `2.0.0` do serde que temos em nosso repositório git. Para
configurar isso, faríamos:

```toml
[patch.crates-io]
serde = { git = 'https://github.com/serde-rs/serde.git' }
serde2 = { git = 'https://github.com/example/serde.git', package = 'serde', branch = 'v2' }
```

A primeira diretiva `serde = ...` indica que serde `1.*` deve ser usado
a partir do repositório git (puxando a correção de bug de que precisamos) e a segunda diretiva `serde2
= ...` indica que o *package* `serde` também deve ser obtido do
branch `v2` de `https://github.com/example/serde`. Estamos assumindo aqui
que o `Cargo.toml` nesse branch menciona a versão `2.0.0`.

Observe que, ao usar a chave `package`, o identificador `serde2` aqui é, na verdade,
ignorado. Precisamos apenas de um nome único que não entre em conflito com outros *crates*
com *patch* aplicado.

<a id="the-patch-section"></a>
## A seção `[patch]`

A seção `[patch]` do `Cargo.toml` pode ser usada para sobrescrever dependências
por outras cópias. A sintaxe é semelhante à da
seção [`[dependencies]`][dependencies]:

```toml
[patch.crates-io]
foo = { git = 'https://github.com/example/foo.git' }
bar = { path = 'my/local/bar' }

[dependencies.baz]
git = 'https://github.com/example/baz.git'

[patch.'https://github.com/example/baz']
baz = { git = 'https://github.com/example/patched-baz.git', branch = 'my-branch' }
```

> **Nota:** A tabela `[patch]` também pode ser especificada como uma [opção de
> configuração](config.md), como em um arquivo `.cargo/config.toml` ou uma opção de linha de comando
> como `--config 'patch.crates-io.rand.path="rand"'`. Isso pode ser útil para
> alterações apenas locais que você não deseja enviar por commit, ou para testar temporariamente um
> *patch*.

A tabela `[patch]` é composta por subtabelas semelhantes às de dependências. Cada chave após
`[patch]` é uma URL da fonte que está sendo modificada (*patched*), ou o nome de um
*registry*. O nome `crates-io` pode ser usado para sobrescrever o *registry* padrão
[crates.io]. O primeiro `[patch]` no exemplo acima demonstra a sobrescrita do
[crates.io], e o segundo `[patch]` demonstra a sobrescrita de uma fonte git.

Cada entrada nessas tabelas é uma especificação de dependência normal, a mesma
encontrada na seção `[dependencies]` do manifesto (`Cargo.toml`). As dependências listadas
na seção `[patch]` são resolvidas e usadas para aplicar *patch* na fonte da
URL especificada. O trecho de manifesto acima aplica *patch* na fonte `crates-io` (ou seja,
o próprio crates.io) com o *crate* `foo` e o *crate* `bar`. Ele também
aplica *patch* na fonte `https://github.com/example/baz` com um `my-branch` que
vem de outro lugar.

Fontes podem receber *patch* com versões de *crates* que não existem, e também
podem receber *patch* com versões de *crates* que já existem. Se uma fonte receber
*patch* com uma versão de *crate* que já existe na fonte, então o
*crate* original da fonte é substituído.

O Cargo analisa apenas as configurações de *patch* no manifesto `Cargo.toml` na
raiz do *workspace*. Configurações de *patch* definidas em dependências serão
ignoradas.

<a id="the-replace-section"></a>
## A seção `[replace]`

> **Importante:** `[replace]` está obsoleto (*deprecated*). Você deve usar a
> tabela [`[patch]`](#the-patch-section) em vez disso.

Esta seção do `Cargo.toml` pode ser usada para sobrescrever dependências por outras
cópias. A sintaxe é semelhante à da seção `[dependencies]`:

```toml
[replace]
"foo:0.1.0" = { git = 'https://github.com/example/foo.git' }
"bar:1.0.2" = { path = 'my/local/bar' }
```

Cada chave na tabela `[replace]` é uma [especificação de ID de
*package*](pkgid-spec.md), que permite escolher arbitrariamente um nó no
grafo de dependências para sobrescrever (o número de versão de 3 partes é obrigatório). O
valor de cada chave é igual à sintaxe de `[dependencies]` para especificar
dependências, exceto pelo fato de que você não pode especificar *features*. Observe que, quando um *crate*
é sobrescrito, a cópia pela qual ele é substituído deve ter tanto o mesmo nome quanto a mesma
versão, mas pode vir de uma fonte diferente (por exemplo, git ou um caminho local).

O Cargo analisa apenas as configurações de *replace* no manifesto `Cargo.toml` na
raiz do *workspace*. Configurações de *replace* definidas em dependências serão
ignoradas.

<a id="paths-overrides"></a>
## Sobrescritas com `paths`

Às vezes você está trabalhando apenas temporariamente em um *crate* e não quer ter que
modificar o `Cargo.toml` como acontece com a seção `[patch]` acima. Para esse caso de
uso, o Cargo oferece uma versão muito mais limitada de sobrescritas chamada **sobrescritas de
caminho (*path overrides*)**.

Sobrescritas de caminho são especificadas por meio de [`.cargo/config.toml`](config.md) em vez de
`Cargo.toml`. Dentro de `.cargo/config.toml`, você especificará uma chave chamada `paths`:

```toml
paths = ["/path/to/uuid"]
```

Esse array deve ser preenchido com diretórios que contenham um `Cargo.toml`. Nesse
caso, estamos adicionando apenas `uuid`, então ele será o único que será
sobrescrito. Esse caminho pode ser absoluto ou relativo ao diretório que
contém a pasta `.cargo`.

Sobrescritas de caminho são mais restritas do que a seção `[patch]`, no entanto, porque
não podem alterar a estrutura do grafo de dependências. Quando uma
substituição de caminho é usada, o conjunto anterior de dependências
deve corresponder exatamente à nova especificação do `Cargo.toml`. Por exemplo, isso
significa que sobrescritas de caminho não podem ser usadas para testar a adição de uma dependência a um
*crate*. Em vez disso, `[patch]` deve ser usado nessa situação. Como resultado, o uso de uma
sobrescrita de caminho normalmente é restrito a correções rápidas de bugs em vez de alterações
maiores.

> **Nota:** Usar uma configuração local para sobrescrever caminhos funcionará apenas para
> *crates* que foram publicados no [crates.io]. Você não pode usar esse recurso
> para dizer ao Cargo como encontrar *crates* locais não publicados.


[crates.io]: https://crates.io/
[multiple locations]: specifying-dependencies.md#multiple-locations
[dependencies]: specifying-dependencies.md
