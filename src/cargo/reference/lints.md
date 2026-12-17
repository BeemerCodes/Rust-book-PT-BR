# Lints

> **Nota:**
> Este capítulo é sobre *lints* emitidos pelo próprio `cargo`.

<a id="configuring-cargo-lints"></a>
## Configurando lints do Cargo

Os *lints* do Cargo podem ser configurados na tabela `[lints.cargo]` do manifesto `Cargo.toml`.
A chave é o nome do *lint* sem o prefixo `cargo::`.
Por exemplo:

```toml
[lints.cargo]
unused_dependencies = "deny"
```

Veja [a seção `[lints]`](manifest.md#the-lints-section)
para detalhes sobre níveis e prioridades de *lints*.

<a id="lint-groups"></a>
## Grupos de lints

O Cargo tem o conceito de um "grupo de *lints*",
onde você pode alternar vários avisos por meio de um único nome.


| Grupo                | Descrição                                                                       | Nível padrão |
|----------------------|---------------------------------------------------------------------------------|--------------|
| `cargo::default`     | todos os *lints* ativados por padrão (*correctness*, *style*, *suspicious*)     | warn/deny    |
| `cargo::correctness` | código que está totalmente errado ou é inútil                                   | deny         |
| `cargo::style`       | código que deveria ser escrito de uma maneira mais idiomática                   | warn         |
| `cargo::suspicious`  | código que muito provavelmente está errado ou é inútil                          | warn         |
| `cargo::pedantic`    | *lints* que são bastante rigorosos ou têm falsos positivos ocasionais           | allow        |
| `cargo::restriction` | *lints* que impedem o uso de recursos do Cargo                                  | allow        |


<a id="allowed-by-default"></a>
## Permitidos por padrão

Esses *lints* são todos definidos no nível 'allow' por padrão.
- [`manual_readme`](#manual_readme)
- [`non_kebab_case_bins`](#non_kebab_case_bins)
- [`non_kebab_case_features`](#non_kebab_case_features)
- [`non_kebab_case_packages`](#non_kebab_case_packages)
- [`non_snake_case_features`](#non_snake_case_features)
- [`non_snake_case_packages`](#non_snake_case_packages)

<a id="warn-by-default"></a>
## Avisos por padrão

Esses *lints* são todos definidos no nível 'warn' por padrão.
- [`blanket_hint_mostly_unused`](#blanket_hint_mostly_unused)
- [`missing_lints_inheritance`](#missing_lints_inheritance)
- [`redundant_homepage`](#redundant_homepage)
- [`unknown_lints`](#unknown_lints)
- [`unused_dependencies`](#unused_dependencies)
- [`unused_workspace_dependencies`](#unused_workspace_dependencies)
- [`unused_workspace_package_fields`](#unused_workspace_package_fields)

<a id="deny-by-default"></a>
## Negados por padrão

Esses *lints* são todos definidos no nível 'deny' por padrão.
- [`text_direction_codepoint_in_comment`](#text_direction_codepoint_in_comment)
- [`text_direction_codepoint_in_literal`](#text_direction_codepoint_in_literal)

## `blanket_hint_mostly_unused`

- Grupo: `suspicious`
- Nível: `warn`
- [`package.rust-version`] mínimo: `1.79.0`


<a id="what-it-does"></a>
### O que faz
Verifica se `hint-mostly-unused` está sendo aplicado a todas as dependências.

<a id="why-is-this-bad"></a>
### Por que isso é ruim?
`hint-mostly-unused` indica que a maior parte da superfície da API de um *crate* não será
usada por nada que dependa dele; essa dica pode acelerar o build
tentando minimizar o tempo de compilação para itens que não são usados de forma alguma.
A aplicação incorreta a *crates* que não atendem a esse critério tornará o build mais lento
em vez de acelerá-lo. Ele deve ser aplicado seletivamente a dependências
que atendam a esses critérios. Aplicá-lo globalmente é sempre uma aplicação incorreta e
provavelmente tornará o build mais lento.

<a id="example"></a>
### Exemplo
```toml
[profile.dev.package."*"]
hint-mostly-unused = true
```

Em vez disso, deveria ser:
```toml
[profile.dev.package.huge-mostly-unused-dependency]
hint-mostly-unused = true
```


## `manual_readme`

- Grupo: `pedantic`
- Nível: `allow`
- [`package.rust-version`] mínimo: `1.79.0`


<a id="what-it-does-1"></a>
### O que faz

Verifica se há campos `package.readme` que podem ser inferidos.

Veja também [a documentação de referência de `package.readme`](manifest.md#the-readme-field).

<a id="why-is-this-bad-1"></a>
### Por que isso é ruim?

Adiciona código repetitivo (*boilerplate*).

<a id="drawbacks"></a>
### Desvantagens

Pode não ser óbvio se a pessoa nomeou seu arquivo corretamente.

<a id="example-1"></a>
### Exemplo

```toml
[package]
name = "foo"
readme = "README.md"
```

Deveria ser escrito como:

```toml
[package]
name = "foo"
```


## `missing_lints_inheritance`

- Grupo: `suspicious`
- Nível: `warn`
- [`package.rust-version`] mínimo: `1.79.0`


<a id="what-it-does-2"></a>
### O que faz

Verifica *packages* sem uma tabela `lints` quando `workspace.lints` está presente.

<a id="why-is-this-bad-2"></a>
### Por que isso é ruim?

Muitas pessoas pensam erroneamente que `workspace.lints` é herdado implicitamente, quando não é.

<a id="drawbacks-1"></a>
### Desvantagens

<a id="example-2"></a>
### Exemplo

```toml
[workspace.lints.cargo]
```

Deveria ser escrito como:

```toml
[workspace.lints.cargo]

[lints]
workspace = true
```

ou torne explícito que você não pretende herdar adicionando uma tabela `[lints]` vazia:

```toml
[workspace.lints.cargo]

[lints]
```


## `non_kebab_case_bins`

- Grupo: `pedantic`
- Nível: `allow`
- [`package.rust-version`] mínimo: `1.79.0`


<a id="what-it-does-3"></a>
### O que faz

Detecta nomes de binários, explícitos e implícitos, que não estão em *kebab-case*.

<a id="why-is-this-bad-3"></a>
### Por que isso é ruim?

Nomes de binários em *kebab-case* são uma convenção comum entre ferramentas de linha de comando.

<a id="drawbacks-2"></a>
### Desvantagens

Seria disruptivo para usuários existentes alterar o nome do binário.

Um binário pode precisar estar em conformidade com convenções controladas externamente, o que pode incluir uma convenção de nomenclatura diferente.

Aplicações GUI podem querer escolher uma convenção de nomenclatura mais focada no usuário, como "Title Case" ou "Sentence case".

<a id="example-3"></a>
### Exemplo

```toml
[[bin]]
name = "foo_bar"
```

Deveria ser escrito como:

```toml
[[bin]]
name = "foo-bar"
```


## `non_kebab_case_features`

- Grupo: `restriction`
- Nível: `allow`


<a id="what-it-does-4"></a>
### O que faz

Detecta nomes de *features* que não estão em *kebab-case*.

<a id="why-restrict-this"></a>
### Por que restringir isso?

Ter vários estilos de nomenclatura dentro de um *workspace* pode ser confuso.

<a id="drawbacks-3"></a>
### Desvantagens

Os usuários esperariam que uma *feature* fortemente acoplada a uma dependência correspondesse ao nome da dependência.

<a id="example-4"></a>
### Exemplo

```toml
[features]
foo_bar = []
```

Deveria ser escrito como:

```toml
[features]
foo-bar = []
```


## `non_kebab_case_packages`

- Grupo: `restriction`
- Nível: `allow`


<a id="what-it-does-5"></a>
### O que faz

Detecta nomes de *packages* que não estão em *kebab-case*.

<a id="why-restrict-this-1"></a>
### Por que restringir isso?

Ter vários estilos de nomenclatura dentro de um *workspace* pode ser confuso.

<a id="drawbacks-4"></a>
### Desvantagens

Os usuários têm que traduzir mentalmente nomes de *packages* para *namespaces* em Rust.

<a id="example-5"></a>
### Exemplo

```toml
[package]
name = "foo_bar"
```

Deveria ser escrito como:

```toml
[package]
name = "foo-bar"
```


## `non_snake_case_features`

- Grupo: `restriction`
- Nível: `allow`


<a id="what-it-does-6"></a>
### O que faz

Detecta nomes de *features* que não estão em *snake-case*.

<a id="why-restrict-this-2"></a>
### Por que restringir isso?

Ter vários estilos de nomenclatura dentro de um *workspace* pode ser confuso.

<a id="drawbacks-5"></a>
### Desvantagens

Os usuários esperariam que uma *feature* fortemente acoplada a uma dependência correspondesse ao nome da dependência.

<a id="example-6"></a>
### Exemplo

```toml
[features]
foo-bar = []
```

Deveria ser escrito como:

```toml
[features]
foo_bar = []
```


## `non_snake_case_packages`

- Grupo: `restriction`
- Nível: `allow`


<a id="what-it-does-7"></a>
### O que faz

Detecta nomes de *packages* que não estão em *snake-case*.

<a id="why-restrict-this-3"></a>
### Por que restringir isso?

Ter vários estilos de nomenclatura dentro de um *workspace* pode ser confuso.

<a id="drawbacks-6"></a>
### Desvantagens

Os usuários têm que traduzir mentalmente nomes de *packages* para *namespaces* em Rust.

<a id="example-7"></a>
### Exemplo

```toml
[package]
name = "foo_bar"
```

Deveria ser escrito como:

```toml
[package]
name = "foo-bar"
```


## `redundant_homepage`

- Grupo: `style`
- Nível: `warn`
- [`package.rust-version`] mínimo: `1.79.0`


<a id="what-it-does-8"></a>
### O que faz

Verifica se o valor de `package.homepage` já está coberto por outro campo.

Veja também [a documentação de referência de `package.homepage`](manifest.md#the-homepage-field).

<a id="why-is-this-bad-4"></a>
### Por que isso é ruim?

Quando navegadores de *packages* renderizam cada link, um link redundante adiciona ruído visual.

<a id="drawbacks-7"></a>
### Desvantagens

<a id="example-8"></a>
### Exemplo

```toml
[package]
name = "foo"
homepage = "https://github.com/rust-lang/cargo/"
repository = "https://github.com/rust-lang/cargo/"
```

Deveria ser escrito como:

```toml
[package]
name = "foo"
repository = "https://github.com/rust-lang/cargo/"
```


## `text_direction_codepoint_in_comment`

- Grupo: `correctness`
- Nível: `deny`
- [`package.rust-version`] mínimo: `1.79.0`


<a id="what-it-does-9"></a>
### O que faz
Detecta *codepoints* Unicode em comentários do manifesto que alteram a representação visual do texto na tela
de uma forma que não corresponde à sua representação em memória.

<a id="why-is-this-bad-5"></a>
### Por que isso é ruim?
O Unicode permite alterar o fluxo visual do texto na tela
para dar suporte a escritas da direita para a esquerda,
mas um comentário especialmente elaborado pode fazer com que código que será compilado pareça ser parte de um comentário,
dependendo do software usado para ler o código.
Para evitar possíveis problemas ou confusões,
como na CVE-2021-42574,
por padrão negamos seu uso.


## `text_direction_codepoint_in_literal`

- Grupo: `correctness`
- Nível: `deny`
- [`package.rust-version`] mínimo: `1.79.0`


<a id="what-it-does-10"></a>
### O que faz
Detecta *codepoints* Unicode em literais em manifestos que alteram a representação visual do texto na tela
de uma forma que não corresponde à sua representação em memória.

<a id="why-is-this-bad-6"></a>
### Por que isso é ruim?
O Unicode permite alterar o fluxo visual do texto na tela
para dar suporte a escritas da direita para a esquerda,
mas um literal especialmente elaborado pode fazer com que código que será compilado pareça ser parte de um literal,
dependendo do software usado para ler o código.
Para evitar possíveis problemas ou confusões,
como na CVE-2021-42574,
por padrão negamos seu uso.


## `unknown_lints`

- Grupo: `suspicious`
- Nível: `warn`
- [`package.rust-version`] mínimo: `1.79.0`


<a id="what-it-does-11"></a>
### O que faz
Verifica *lints* desconhecidos na tabela `[lints.cargo]`

<a id="why-is-this-bad-7"></a>
### Por que isso é ruim?
- O nome do *lint* pode estar escrito incorretamente, levando a confusão sobre por que ele
  não está funcionando como esperado
- O *lint* desconhecido pode acabar causando um erro se o `cargo` decidir criar
  um *lint* com o mesmo nome no futuro

<a id="example-9"></a>
### Exemplo
```toml
[lints.cargo]
this-lint-does-not-exist = "warn"
```


## `unused_dependencies`

- Grupo: `style`
- Nível: `warn`
- [`package.rust-version`] mínimo: `1.79.0`


<a id="what-it-does-12"></a>
### O que faz

Verifica se há dependências que não são usadas por nenhum dos alvos do Cargo.

<a id="why-is-this-bad-8"></a>
### Por que isso é ruim?

Torna o tempo de compilação mais lento.

<a id="drawbacks-8"></a>
### Desvantagens

O *lint* só é emitido em circunstâncias específicas, pois existem múltiplos alvos do Cargo para as
diferentes tabelas de dependências e todos eles precisam ser compilados para saber se uma dependência não está sendo usada.
Atualmente, apenas os *packages* selecionados são verificados, e não todas as dependências `path` como na maioria dos *lints*.
As *flags* de seleção de alvos do Cargo,
independentemente de quais *packages* são selecionados, determinam quais tabelas de dependências são verificadas.
Como não há uma maneira de selecionar todos os alvos do Cargo que usam `[dev-dependencies]`,
elas não são verificadas.

Exemplos:
- `cargo check` verificará `[build-dependencies]` e `[dependencies]`
- `cargo check --all-targets` ainda verificará apenas `[build-dependencies]` e `[dependencies]` e não `[dev-dependencies]`
- `cargo check --bin foo` não verificará `[dependencies]`, mesmo que `foo` seja o único binário, embora `[build-dependencies]` sejam verificadas
- `cargo check -p foo` não verificará nenhuma tabela de dependências para a dependência `path` `bar`, mesmo que `bar` tenha apenas um `[lib]`

Pode haver falsos positivos ao depender de uma dependência transitiva para ativar uma *feature*.

Para falsos positivos decorrentes da fixação da versão de uma dependência transitiva no `Cargo.toml`,
mova a dependência para a tabela `target."cfg(false)".dependencies`.

<a id="example-10"></a>
### Exemplo

```toml
[package]
name = "foo"

[dependencies]
unused = "1"
```

Deveria ser escrito como:

```toml
[package]
name = "foo"
```


## `unused_workspace_dependencies`

- Grupo: `suspicious`
- Nível: `warn`
- [`package.rust-version`] mínimo: `1.79.0`


<a id="what-it-does-13"></a>
### O que faz
Verifica se há alguma entrada em `[workspace.dependencies]` que não foi herdada

<a id="why-is-this-bad-9"></a>
### Por que isso é ruim?
Elas podem dar a falsa impressão de que essas dependências são usadas

<a id="example-11"></a>
### Exemplo
```toml
[workspace.dependencies]
regex = "1"

[dependencies]
```


## `unused_workspace_package_fields`

- Grupo: `suspicious`
- Nível: `warn`
- [`package.rust-version`] mínimo: `1.79.0`


<a id="what-it-does-14"></a>
### O que faz
Verifica se há campos em `[workspace.package]` que não foram herdados

<a id="why-is-this-bad-10"></a>
### Por que isso é ruim?
Eles podem dar a falsa impressão de que esses campos são usados

<a id="example-12"></a>
### Exemplo
```toml
[workspace.package]
edition = "2024"

[package]
name = "foo"
```



[`package.rust-version`]: rust-version.md
