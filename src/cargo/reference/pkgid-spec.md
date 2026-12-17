<a id="package-id-specifications"></a>
# Especificações de ID de Package

<a id="package-id-specifications-1"></a>
## Especificações de ID de *package*

Subcomandos do Cargo frequentemente precisam se referir a um *package* específico dentro de um grafo de dependências para diversas operações, como atualizar, limpar, compilar, etc. Para resolver esse problema, o Cargo dá suporte a *Especificações de ID de Package* (*Package ID Specifications*). Uma especificação é uma string usada para se referir de forma única a um *package* dentro de um grafo de *packages*.

A especificação pode ser totalmente qualificada, como
`registry+https://github.com/rust-lang/crates.io-index#regex@1.4.3`, ou pode ser
abreviada, como `regex`. A forma abreviada pode ser usada desde que
identifique de forma única um único *package* no grafo de dependências. Se houver
ambiguidade, qualificadores adicionais podem ser adicionados para torná-la única. Por exemplo,
se houver duas versões do *package* `regex` no grafo, ela pode ser
qualificada com uma versão para torná-la única, como `regex@1.4.3`.

As especificações de ID de *package* emitidas pelo Cargo, por exemplo na saída de [cargo metadata](../commands/cargo-metadata.md), são totalmente qualificadas.

<a id="specification-grammar"></a>
### Gramática da especificação

A gramática formal para uma Especificação de ID de Package é:

```notrust
spec := pkgname |
        [ kind "+" ] proto "://" hostname-and-path [ "?" query] [ "#" ( pkgname | semver ) ]
query = ( "branch" | "tag" | "rev" ) "=" ref
pkgname := name [ ("@" | ":" ) semver ]
semver := digits [ "." digits [ "." digits [ "-" prerelease ] [ "+" build ]]]

kind = "registry" | "git" | "path"
proto := "http" | "git" | "file" | ...
```

Aqui, os colchetes indicam que o conteúdo é opcional.

A forma de URL pode ser usada para dependências git ou para diferenciar *packages*
que vêm de fontes diferentes, como *registries* diferentes.

<a id="example-specifications"></a>
### Exemplos de especificações

A seguir estão referências ao *package* `regex` no `crates.io`:

| Especificação                                                     | Nome    | Versão  |
|:------------------------------------------------------------------|:-------:|:-------:|
| `regex`                                                           | `regex` | `*`     |
| `regex@1.4`                                                       | `regex` | `1.4.*` |
| `regex@1.4.3`                                                     | `regex` | `1.4.3` |
| `https://github.com/rust-lang/crates.io-index#regex`              | `regex` | `*`     |
| `https://github.com/rust-lang/crates.io-index#regex@1.4.3`        | `regex` | `1.4.3` |
| `registry+https://github.com/rust-lang/crates.io-index#regex@1.4.3` | `regex` | `1.4.3` |

A seguir estão alguns exemplos de especificações para várias dependências git diferentes:

| Especificação                                              | Nome             | Versão   |
|:-----------------------------------------------------------|:----------------:|:--------:|
| `https://github.com/rust-lang/cargo#0.52.0`                | `cargo`          | `0.52.0` |
| `https://github.com/rust-lang/cargo#cargo-platform@0.1.2`  | <nobr>`cargo-platform`</nobr> | `0.1.2`  |
| `ssh://git@github.com/rust-lang/regex.git#regex@1.4.3`     | `regex`          | `1.4.3`  |
| `git+ssh://git@github.com/rust-lang/regex.git#regex@1.4.3` | `regex`          | `1.4.3`  |
| `git+ssh://git@github.com/rust-lang/regex.git?branch=dev#regex@1.4.3` | `regex`          | `1.4.3`  |

*Packages* locais no sistema de arquivos podem usar URLs `file://` para referenciá-los:

| Especificação                               | Nome  | Versão  |
|:--------------------------------------------|:-----:|:-------:|
| `file:///path/to/my/project/foo`            | `foo` | `*`     |
| `file:///path/to/my/project/foo#1.1.8`      | `foo` | `1.1.8` |
| `path+file:///path/to/my/project/foo#1.1.8` | `foo` | `1.1.8` |

<a id="brevity-of-specifications"></a>
### Concisão das especificações

O objetivo disso é permitir sintaxes tanto sucintas quanto exaustivas para
se referir a *packages* em um grafo de dependências. Referências ambíguas podem apontar para
um ou mais *packages*. A maioria dos comandos gera um erro se mais de um *package*
puder ser referenciado com a mesma especificação.
