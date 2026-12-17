<a id="creating-a-new-package"></a>
# Criando um Novo Package

Para iniciar um novo [package][def-package] com o Cargo, use `cargo new`:

```console
$ cargo new hello_world --bin
```

Estamos passando `--bin` porque estamos criando um programa binário: se estivéssemos criando uma biblioteca, passaríamos `--lib`. Isso também inicializa um novo repositório `git` por padrão. Se você não quiser que ele faça isso, passe `--vcs none`.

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

Vamos dar uma olhada mais de perto no `Cargo.toml`:

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]

```

Isso é chamado de [***manifesto***][def-manifest] e contém todos os metadados de que o Cargo precisa para compilar o seu *package*. Este arquivo é escrito no formato [TOML] (pronuncia-se /tɑməl/).

Aqui está o que há em `src/main.rs`:

```rust
fn main() {
    println!("Hello, world!");
}
```

O Cargo gerou um programa “hello world” para você, também conhecido como um [*crate* binário][def-crate]. Vamos compilá-lo:

```console
$ cargo build
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

E então executá-lo:

```console
$ ./target/debug/hello_world
Hello, world!
```

Você também pode usar `cargo run` para compilar e depois executar, tudo em uma única etapa (você não verá a linha `Compiling` se não tiver feito nenhuma alteração desde a última vez que compilou):

```console
$ cargo run
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
     Running `target/debug/hello_world`
Hello, world!
```

Agora você notará um novo arquivo, `Cargo.lock`. Ele contém informações sobre as suas dependências. Como ainda não há nenhuma, ele não é muito interessante.

Quando estiver tudo pronto para lançamento (*release*), você pode usar `cargo build --release` para compilar seus arquivos com as otimizações ativadas:

```console
$ cargo build --release
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

`cargo build --release` coloca o binário resultante em `target/release` em vez de `target/debug`.

Compilar no modo de debug é o padrão para desenvolvimento. O tempo de compilação é menor porque o compilador não faz otimizações, mas o código executará mais devagar. O modo release leva mais tempo para compilar, mas o código executará mais rápido.

[TOML]: https://toml.io/
[def-crate]:     ../appendix/glossary.md#crate     '"crate" (entrada do glossário)'
[def-manifest]:  ../appendix/glossary.md#manifest  '"manifest" (entrada do glossário)'
[def-package]:   ../appendix/glossary.md#package   '"package" (entrada do glossário)'
