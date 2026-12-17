<a id="external-tools"></a>
# Ferramentas Externas

Um dos objetivos do Cargo é a integração simples com ferramentas de terceiros, como
IDEs e outros sistemas de build. Para facilitar a integração, o Cargo possui vários
recursos:

* um comando [`cargo metadata`], que exibe a estrutura do *package* e informações
  de dependências em JSON,

* uma *flag* `--message-format`, que exibe informações sobre um build específico,
  e

* suporte a subcomandos personalizados.


<a id="information-about-package-structure"></a>
## Informações sobre a estrutura do *package*

Você pode usar o comando [`cargo metadata`] para obter informações sobre a estrutura
do *package* e suas dependências. Consulte a documentação de [`cargo metadata`]
para obter detalhes sobre o formato da saída.

O formato é estável e versionado. Ao chamar `cargo metadata`, você deve
passar a *flag* `--format-version` explicitamente para evitar riscos de incompatibilidade
futura.

Se você estiver usando Rust, o *crate* [cargo_metadata] pode ser usado para analisar a
saída.

[cargo_metadata]: https://crates.io/crates/cargo_metadata
[`cargo metadata`]: ../commands/cargo-metadata.md

<a id="json-messages"></a>
## Mensagens JSON

Ao passar `--message-format=json`, o Cargo exibirá as seguintes
informações durante o build:

* erros e avisos do compilador,

* artefatos produzidos,

* resultados dos scripts de build (por exemplo, dependências nativas).

A saída vai para stdout no formato de um objeto JSON por linha. O campo `reason`
distingue diferentes tipos de mensagens.
O campo `package_id` é um identificador único para se referir ao *package*, e
como argumento `--package` para muitos comandos. A gramática da sintaxe pode ser encontrada no
capítulo [Especificações de ID de Package][Package ID Specifications].

> **Nota:**
> `--message-format=json` controla apenas a saída do Cargo e do Rustc.
> Isso não pode controlar a saída de outras ferramentas,
> por exemplo, `cargo run --message-format=json`,
> ou saídas arbitrárias de *macros* procedurais.
> Uma solução alternativa possível nessas situações é interpretar uma linha como JSON somente se ela começar com `{`.

A opção `--message-format` também pode receber valores adicionais de formatação que
alteram a maneira como as mensagens JSON são computadas e renderizadas. Consulte a descrição
da opção `--message-format` na [documentação do comando build][build command documentation] para mais
detalhes.

Se você estiver usando Rust, o *crate* [cargo_metadata] pode ser usado para analisar essas
mensagens.

> **MSRV:** A versão 1.77 é necessária para que `package_id` seja uma Especificação de ID de Package. Antes disso, ele era opaco.

[build command documentation]: ../commands/cargo-build.md
[cargo_metadata]: https://crates.io/crates/cargo_metadata
[Package ID Specifications]: ./pkgid-spec.md

<a id="compiler-messages"></a>
### Mensagens do compilador

A mensagem "compiler-message" inclui a saída do compilador, como
avisos e erros. Consulte o [capítulo sobre JSON do rustc](https://doc.rust-lang.org/rustc/json.html) para obter
detalhes sobre o formato de mensagem do `rustc`, que é incorporado na seguinte
estrutura:

```javascript
{
    /* O campo "reason" indica o tipo de mensagem. */
    "reason": "compiler-message",
    /* O Package ID, um identificador único para se referir ao package. */
    "package_id": "file:///path/to/my-package#0.1.0",
    /* Caminho absoluto para o manifesto do package. */
    "manifest_path": "/path/to/my-package/Cargo.toml",
    /* O alvo (target) do Cargo (lib, bin, example, etc.) que gerou a mensagem. */
    "target": {
        /* Array de tipos de alvo (target kinds).
           - alvos lib listam os valores de `crate-type` do
             manifesto, como "lib", "rlib", "dylib",
             "proc-macro", etc. (padrão ["lib"])
           - binário é ["bin"]
           - exemplo é ["example"]
           - teste de integração é ["test"]
           - benchmark é ["bench"]
           - script de build é ["custom-build"]
        */
        "kind": [
            "lib"
        ],
        /* Array de tipos de crate.
           - bibliotecas lib e example listam os valores de `crate-type`
             do manifesto, como "lib", "rlib", "dylib",
             "proc-macro", etc. (padrão ["lib"])
           - todos os outros tipos de alvo são ["bin"]
        */
        "crate_types": [
            "lib"
        ],
        /* O nome do alvo (target).
           Para alvos lib, hifens serão substituídos por sublinhados.
        */
        "name": "my_package",
        /* Caminho absoluto para o arquivo-fonte raiz do alvo. */
        "src_path": "/path/to/my-package/src/lib.rs",
        /* A edição Rust do alvo.
           O padrão é a edição do package.
        */
        "edition": "2018",
        /* Array de features exigidas.
           Esta propriedade não é incluída se nenhuma feature exigida estiver definida.
        */
        "required-features": ["feat1"],
        /* Se o alvo deve ser documentado por `cargo doc`. */
        "doc": true,
        /* Se este alvo tem doctests habilitados e se
           o alvo é compatível com testes de documentação.
        */
        "doctest": true
        /* Se este alvo deve ser compilado e executado com `--test`
        */
        "test": true
    },
    /* A mensagem emitida pelo compilador.

    Consulte https://doc.rust-lang.org/rustc/json.html para detalhes.
    */
    "message": {
        /* ... */
    }
}
```

<a id="artifact-messages"></a>
### Mensagens de artefato

Para cada etapa de compilação, uma mensagem "compiler-artifact" é emitida com a
seguinte estrutura:

```javascript
{
    /* O campo "reason" indica o tipo de mensagem. */
    "reason": "compiler-artifact",
    /* O Package ID, um identificador único para se referir ao package. */
    "package_id": "file:///path/to/my-package#0.1.0",
    /* Caminho absoluto para o manifesto do package. */
    "manifest_path": "/path/to/my-package/Cargo.toml",
    /* O alvo (target) do Cargo (lib, bin, example, etc.) que gerou os artefatos.
       Consulte a definição acima para `compiler-message` para detalhes.
    */
    "target": {
        "kind": [
            "lib"
        ],
        "crate_types": [
            "lib"
        ],
        "name": "my_package",
        "src_path": "/path/to/my-package/src/lib.rs",
        "edition": "2018",
        "doc": true,
        "doctest": true,
        "test": true
    },
    /* O perfil indica quais configurações do compilador foram usadas. */
    "profile": {
        /* O nível de otimização. */
        "opt_level": "0",
        /* O nível de depuração, um inteiro 0, 1 ou 2, ou uma string
           "line-directives-only" ou "line-tables-only". Se `null`, implica
           o padrão 0 do rustc.
        */
        "debuginfo": 2,
        /* Se as asserções de depuração estão habilitadas ou não. */
        "debug_assertions": true,
        /* Se as verificações de overflow estão habilitadas ou não. */
        "overflow_checks": true,
        /* Se a flag `--test` está sendo usada ou não. */
        "test": false
    },
    /* Array de features habilitadas. */
    "features": ["feat1", "feat2"],
    /* Array de arquivos gerados por esta etapa. */
    "filenames": [
        "/path/to/my-package/target/debug/deps/libmy_package-be9f3faac0a26ef0.rlib",
        "/path/to/my-package/target/debug/deps/libmy_package-be9f3faac0a26ef0.rmeta"
    ],
    /* Uma string com o caminho do executável que foi criado, ou null se
       esta etapa não gerou um executável.
    */
    "executable": null,
    /* Se esta etapa foi realmente executada ou não.
       Quando `true`, significa que os artefatos pré-existentes estavam
       atualizados e o `rustc` não foi executado. Quando `false`, significa que
       o `rustc` foi executado para gerar os artefatos.
    */
    "fresh": true
}

```

<a id="build-script-output"></a>
### Saída do script de build

A mensagem "build-script-executed" inclui a saída analisada de um script de
build. Observe que essa mensagem é emitida mesmo que o script de build não seja executado; ela
exibirá o valor armazenado em cache anteriormente. Mais detalhes sobre a saída de scripts de build
podem ser encontrados no [capítulo sobre scripts de build](build-scripts.md).

```javascript
{
    /* O campo "reason" indica o tipo de mensagem. */
    "reason": "build-script-executed",
    /* O Package ID, um identificador único para se referir ao package. */
    "package_id": "file:///path/to/my-package#0.1.0",
    /* Array de bibliotecas a vincular, conforme indicado pela instrução
       `cargo::rustc-link-lib`. Observe que isso pode incluir um prefixo "KIND="
       na string, onde KIND é o tipo da biblioteca.
    */
    "linked_libs": ["foo", "static=bar"],
    /* Array de caminhos a incluir no caminho de busca de bibliotecas, conforme indicado
       pela instrução `cargo::rustc-link-search`. Observe que isso pode incluir um
       prefixo "KIND=" na string, onde KIND é o tipo da biblioteca.
    */
    "linked_paths": ["/some/path", "native=/another/path"],
    /* Array de valores cfg a habilitar, conforme indicado pela instrução
       `cargo::rustc-cfg`.
    */
    "cfgs": ["cfg1", "cfg2=\"string\""],
    /* Array de pares [KEY, VALUE] de variáveis de ambiente a definir, conforme
       indicado pela instrução `cargo::rustc-env`.
    */
    "env": [
        ["SOME_KEY", "some value"],
        ["ANOTHER_KEY", "another value"]
    ],
    /* Um caminho absoluto usado como valor da variável de ambiente `OUT_DIR`
       ao compilar o package atual.
    */
    "out_dir": "/some/path/in/target/dir"
}
```

<a id="build-finished"></a>
### Build finalizado

A mensagem "build-finished" é emitida ao final do build.

```javascript
{
    /* O campo "reason" indica o tipo de mensagem. */
    "reason": "build-finished",
    /* Se o build terminou com sucesso ou não. */
    "success": true,
}
````

Esta mensagem pode ser útil para ferramentas saberem quando parar de ler mensagens
JSON. Comandos como `cargo test` ou `cargo run` podem produzir saída adicional
após o término do build. Esta mensagem informa à ferramenta que o Cargo
não produzirá mensagens JSON adicionais, mas pode haver saída adicional
que venha a ser gerada depois (como a saída gerada pelo programa
executado por `cargo run`).

> **Nota:**
> Há suporte experimental exclusivo de *nightly* para saída JSON em testes;
> portanto, mensagens JSON específicas de teste adicionais podem começar a chegar após a
> mensagem "build-finished" se isso estiver habilitado.

<a id="custom-subcommands"></a>
## Subcomandos personalizados

O Cargo foi projetado para ser extensível com novos subcomandos sem precisar modificar
o próprio Cargo. Isso é alcançado traduzindo uma invocação do cargo da forma
cargo `(?<command>[^ ]+)` em uma invocação de uma ferramenta externa
`cargo-${command}`. A ferramenta externa deve estar presente em um dos diretórios
`$PATH` do usuário.

> **Nota:**
> Por padrão, o Cargo prioriza ferramentas externas em `$CARGO_HOME/bin`
> em relação a `$PATH`. Os usuários podem sobrescrever essa precedência adicionando `$CARGO_HOME/bin`
> a `$PATH`.

Quando o Cargo invoca um subcomando personalizado, o primeiro argumento para o subcomando
será o nome do arquivo do subcomando personalizado, como de costume. O segundo argumento
será o próprio nome do subcomando. Por exemplo, o segundo argumento seria
`${command}` ao invocar `cargo-${command}`. Quaisquer argumentos adicionais na
linha de comando serão encaminhados sem alterações.

O Cargo também pode exibir a saída de ajuda de um subcomando personalizado com `cargo help
${command}`. O Cargo pressupõe que o subcomando imprimirá uma mensagem de ajuda se seu
terceiro argumento for `--help`. Portanto, `cargo help ${command}` invocaria
`cargo-${command} ${command} --help`.

Subcomandos personalizados podem usar a variável de ambiente `CARGO` para chamar o
Cargo de volta. Como alternativa, eles podem se vincular ao *crate* `cargo` como uma biblioteca, mas essa
abordagem tem desvantagens:

* o Cargo como biblioteca é instável: a API pode mudar sem depreciação
* as versões da biblioteca Cargo vinculada podem ser diferentes do binário do Cargo

Em vez disso, recomenda-se usar a interface de CLI para controlar o Cargo. O comando [`cargo
metadata`] pode ser usado para obter informações sobre o projeto atual
(o *crate* [`cargo_metadata`] fornece uma interface Rust para esse comando).

[`cargo metadata`]: ../commands/cargo-metadata.md
[`cargo_metadata`]: https://crates.io/crates/cargo_metadata
