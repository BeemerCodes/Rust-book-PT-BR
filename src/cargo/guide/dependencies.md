<a id="dependencies"></a>
# Dependências

[crates.io] é o [*registry* de *packages*][def-package-registry] central da comunidade Rust que serve como um local para descobrir e baixar [packages][def-package]. O `cargo` é configurado para usá-lo por padrão ao procurar *packages* solicitados.

Para depender de uma biblioteca hospedada no [crates.io], adicione-a ao seu `Cargo.toml`.

[crates.io]: https://crates.io/

<a id="adding-a-dependency"></a>
## Adicionando uma dependência

Se o seu `Cargo.toml` ainda não tiver uma seção `[dependencies]`, adicione-a e liste o nome do [crate][def-crate] e a versão que você gostaria de usar. Este exemplo adiciona uma dependência no *crate* `time`:

```toml
[dependencies]
time = "0.1.12"
```

A string de versão é um requisito de versão [SemVer]. A documentação de [especificando dependências](../reference/specifying-dependencies.md) tem mais informações sobre as opções que você tem aqui.

[SemVer]: https://semver.org

Se você também quiser adicionar uma dependência no *crate* `regex`, não precisará adicionar `[dependencies]` para cada *crate* listado. Veja como o seu arquivo `Cargo.toml` inteiro ficaria com dependências nos *crates* `time` e `regex`:

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
time = "0.1.12"
regex = "0.1.41"
```

Execute `cargo build` novamente, e o Cargo buscará as novas dependências e todas as dependências delas, compilará todas elas e atualizará o `Cargo.lock`:

```console
$ cargo build
      Updating crates.io index
   Downloading memchr v0.1.5
   Downloading libc v0.1.10
   Downloading regex-syntax v0.2.1
   Downloading memchr v0.1.5
   Downloading aho-corasick v0.3.0
   Downloading regex v0.1.41
     Compiling memchr v0.1.5
     Compiling libc v0.1.10
     Compiling regex-syntax v0.2.1
     Compiling memchr v0.1.5
     Compiling aho-corasick v0.3.0
     Compiling regex v0.1.41
     Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
```

O `Cargo.lock` contém as informações exatas sobre qual revisão foi usada para todas essas dependências.

Agora, se o `regex` for atualizado, você continuará compilando com a mesma revisão até escolher executar `cargo update`.

Agora você pode usar a biblioteca `regex` em `main.rs`.

```rust,ignore
use regex::Regex;

fn main() {
    let re = Regex::new(r"^\d{4}-\d{2}-\d{2}$").unwrap();
    println!("Did our date match? {}", re.is_match("2014-01-01"));
}
```

Executá-lo mostrará:

```console
$ cargo run
   Running `target/hello_world`
Did our date match? true
```

[def-crate]:             ../appendix/glossary.md#crate             '"crate" (entrada do glossário)'
[def-package]:           ../appendix/glossary.md#package           '"package" (entrada do glossário)'
[def-package-registry]:  ../appendix/glossary.md#package-registry  '"package-registry" (entrada do glossário)'
