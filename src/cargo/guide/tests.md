<a id="tests"></a>
# Testes

O Cargo pode executar seus testes com o comando `cargo test`. O Cargo procura testes para executar em dois lugares: em cada um dos seus arquivos em `src` e em quaisquer testes em `tests/`. Os testes nos seus arquivos em `src` devem ser testes unitários e [testes de documentação][documentation tests]. Os testes em `tests/` devem ser testes no estilo de integração. Como tal, você precisará importar seus *crates* nos arquivos em `tests`.

Aqui está um exemplo de execução de `cargo test` em nosso [package][def-package], que atualmente não tem testes:

```console
$ cargo test
   Compiling regex v1.5.0 (https://github.com/rust-lang/regex.git#9f9f693)
   Compiling hello_world v0.1.0 (file:///path/to/package/hello_world)
     Running target/test/hello_world-9c2b65bbb79eabce

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

Se o seu *package* tivesse testes, você veria mais saída com a quantidade correta de testes.

Você também pode executar um teste específico passando um filtro:

```console
$ cargo test foo
```

Isso executará qualquer teste que tenha `foo` no nome.

`cargo test` também executa verificações adicionais. Ele compilará quaisquer exemplos que você tenha incluído para garantir que eles ainda compilam. Ele também executa testes de documentação para garantir que os exemplos de código dos seus comentários de documentação compilam. Consulte o [guia de testes][testing] na documentação do Rust para uma visão geral sobre como escrever e organizar testes. Consulte [Alvos do Cargo: Testes][Cargo Targets: Tests] para saber mais sobre os diferentes estilos de testes no Cargo.

[documentation tests]: https://doc.rust-lang.org/rustdoc/write-documentation/documentation-tests.html
[def-package]:  ../appendix/glossary.md#package  '"package" (entrada do glossário)'
[testing]: ../../ch11-00-testing.html
[Cargo Targets: Tests]: ../reference/cargo-targets.html#tests
