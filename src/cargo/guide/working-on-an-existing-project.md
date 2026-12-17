<a id="working-on-an-existing-cargo-package"></a>
# Trabalhando em um Package Cargo Existente

Se você baixar um [package][def-package] existente que usa o Cargo, é muito fácil começar.

Primeiro, obtenha o *package* de algum lugar. Neste exemplo, usaremos o `regex` clonado do seu repositório no GitHub:

```console
$ git clone https://github.com/rust-lang/regex.git
$ cd regex
```

Para compilar, use `cargo build`:

```console
$ cargo build
   Compiling regex v1.5.0 (file:///path/to/package/regex)
```

Isso buscará todas as dependências e, em seguida, as compilará, juntamente com o *package*.

[def-package]:  ../appendix/glossary.md#package  '"package" (entrada do glossário)'
