<a id="package-layout"></a>
# Layout de Package

O Cargo usa convenções para o posicionamento de arquivos para facilitar a imersão em um novo [package][def-package] Cargo:

```text
.
├── Cargo.lock
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── main.rs
│   └── bin/
│       ├── named-executable.rs
│       ├── another-executable.rs
│       └── multi-file-executable/
│           ├── main.rs
│           └── some_module.rs
├── benches/
│   ├── large-input.rs
│   └── multi-file-bench/
│       ├── main.rs
│       └── bench_module.rs
├── examples/
│   ├── simple.rs
│   └── multi-file-example/
│       ├── main.rs
│       └── ex_module.rs
└── tests/
    ├── some-integration-tests.rs
    └── multi-file-test/
        ├── main.rs
        └── test_module.rs
```

* `Cargo.toml` e `Cargo.lock` são armazenados na raiz do seu *package* (*package root*).
* O código-fonte vai no diretório `src`.
* O arquivo padrão de biblioteca é `src/lib.rs`.
* O arquivo padrão de executável é `src/main.rs`.
    * Outros executáveis podem ser colocados em `src/bin/`.
* Benchmarks vão no diretório `benches`.
* Exemplos vão no diretório `examples`.
* Testes de integração vão no diretório `tests`.

Se um binário, exemplo, benchmark ou teste de integração consistir em múltiplos arquivos-fonte, coloque um arquivo `main.rs` junto com os [*módulos*][def-module] extras dentro de um subdiretório do diretório `src/bin`, `examples`, `benches` ou `tests`. O nome do executável será o nome do diretório.

> **Nota:**
> Por convenção, binários, exemplos, benchmarks e testes de integração seguem o estilo de nomenclatura `kebab-case`, a menos que existam razões de compatibilidade para fazer o contrário (por exemplo, compatibilidade com um nome de binário preexistente). Módulos dentro desses alvos (*targets*) seguem `snake_case`, conforme o [padrão do Rust](https://rust-lang.github.io/rfcs/0430-finalizing-naming-convenventions.html).

Você pode aprender mais sobre o sistema de módulos do Rust no [livro][book-modules].

Consulte [Configurando um alvo][Configuring a target] para mais detalhes sobre como configurar alvos manualmente.
Consulte [Descoberta automática de alvos][Target auto-discovery] para mais informações sobre como controlar como o Cargo infere automaticamente os nomes dos alvos.

[book-modules]: ../../ch07-00-managing-growing-projects-with-packages-crates-and-modules.html
[Configuring a target]: ../reference/cargo-targets.md#configuring-a-target
[def-package]:           ../appendix/glossary.md#package          '"package" (entrada do glossário)'
[def-module]:            ../appendix/glossary.md#module           '"module" (entrada do glossário)'
[Target auto-discovery]: ../reference/cargo-targets.md#target-auto-discovery
