<a id="first-steps-with-cargo"></a>
# Primeiros Passos com o Cargo

Esta seção oferece uma visão rápida da ferramenta de linha de comando `cargo`. Demonstramos sua capacidade de gerar um novo [***package***][def-package] para nós, sua capacidade de compilar o [***crate***][def-crate] dentro do *package* e sua capacidade de executar o programa resultante.

Para iniciar um novo *package* com o Cargo, use `cargo new`:

```console
$ cargo new hello_world
```

O Cargo usa `--bin` por padrão para criar um programa binário. Para criar uma biblioteca, passaríamos `--lib` em vez disso.

Vamos conferir o que o Cargo gerou para nós:

```console
$ cd hello_world
$ tree .
.
├── Cargo.toml
└── src
    └── main.rs

1 directory, 2 files
```

Isso é tudo de que precisamos para começar. Primeiro, vamos conferir o `Cargo.toml`:

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
```

Isso é chamado de [***manifesto***][def-manifest] e contém todos os metadados de que o Cargo precisa para compilar o seu *package*.

Aqui está o que há em `src/main.rs`:

```rust
fn main() {
    println!("Hello, world!");
}
```

O Cargo gerou um programa “hello world” para nós, também conhecido como um [***crate binário***][def-crate]. Vamos compilá-lo:

```console
$ cargo build
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

E então executá-lo:

```console
$ ./target/debug/hello_world
Hello, world!
```

Também podemos usar `cargo run` para compilar e depois executar, tudo em uma única etapa:

```console
$ cargo run
     Fresh hello_world v0.1.0 (file:///path/to/package/hello_world)
   Running `target/hello_world`
Hello, world!
```

<a id="going-further"></a>
## Indo além

Para mais detalhes sobre como usar o Cargo, confira o [Guia do Cargo](../guide/index.md)

[def-crate]:     ../appendix/glossary.md#crate     '"crate" (entrada do glossário)'
[def-manifest]:  ../appendix/glossary.md#manifest  '"manifest" (entrada do glossário)'
[def-package]:   ../appendix/glossary.md#package   '"package" (entrada do glossário)'
