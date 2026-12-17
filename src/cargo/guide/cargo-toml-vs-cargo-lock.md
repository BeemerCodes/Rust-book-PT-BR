# Cargo.toml vs Cargo.lock

`Cargo.toml` e `Cargo.lock` servem a dois propósitos diferentes. Antes de falarmos sobre eles, aqui está um resumo:

* `Cargo.toml` trata de descrever suas dependências em um sentido amplo e é escrito por você.
* `Cargo.lock` contém informações exatas sobre suas dependências. Ele é mantido pelo Cargo e não deve ser editado manualmente.

Em caso de dúvida, adicione o `Cargo.lock` ao sistema de controle de versão (por exemplo, Git). Para entender melhor o porquê e quais podem ser as alternativas, consulte [“Por que ter Cargo.lock no controle de versão?” nas Perguntas Frequentes](../faq.md#why-have-cargolock-in-version-control). Recomendamos combinar isso com [Verificando as Dependências Mais Recentes](continuous-integration.md#verifying-latest-dependencies).

Vamos nos aprofundar um pouco mais.

`Cargo.toml` é um arquivo de [**manifesto**][def-manifest] no qual você pode especificar vários metadados diferentes sobre o seu *package*. Por exemplo, você pode dizer que depende de outro *package*:

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git" }
```

Este *package* tem uma única dependência, na biblioteca `regex`. Nesse caso, ele declara que depende de um repositório Git específico hospedado no GitHub. Como você não especificou nenhuma outra informação, o Cargo assume que você pretende usar o commit mais recente da branch padrão para compilar o nosso *package*.

Parece bom? Bem, há um problema: se você compilar este *package* hoje, enviar uma cópia para mim e eu compilar este *package* amanhã, algo ruim pode acontecer. Pode haver novos commits no `regex` nesse meio tempo, e o meu build incluiria novos commits enquanto o seu não. Portanto, obteríamos builds diferentes. Isso seria ruim porque queremos builds reproduzíveis.

Você poderia corrigir esse problema definindo um valor `rev` específico no nosso `Cargo.toml`, para que o Cargo soubesse exatamente qual revisão usar ao compilar o *package*:

```toml
[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git", rev = "9f9f693" }
```

Agora nossos builds serão iguais. Mas há uma grande desvantagem: agora você precisa pensar manualmente em hashes SHA-1 toda vez que quiser atualizar nossa biblioteca. Isso é tanto tedioso quanto propenso a erros.

Entra em cena o `Cargo.lock`. Graças à sua existência, você não precisa acompanhar manualmente as revisões exatas: o Cargo fará isso por você. Quando você tem um manifesto como este:

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2024"

[dependencies]
regex = { git = "https://github.com/rust-lang/regex.git" }
```

O Cargo pegará o commit mais recente e gravará essa informação no seu `Cargo.lock` quando você compilar pela primeira vez. Esse arquivo ficará parecido com isto:

```toml
[[package]]
name = "hello_world"
version = "0.1.0"
dependencies = [
 "regex 1.5.0 (git+https://github.com/rust-lang/regex.git#9f9f693768c584971a4d53bc3c586c33ed3a6831)",
]

[[package]]
name = "regex"
version = "1.5.0"
source = "git+https://github.com/rust-lang/regex.git#9f9f693768c584971a4d53bc3c586c33ed3a6831"
```

Você pode ver que há muito mais informações aqui, incluindo a revisão exata que você usou para compilar. Agora, quando você entregar o seu *package* para outra pessoa, ela usará exatamente o mesmo SHA, mesmo que você não o tenha especificado no seu `Cargo.toml`.

Quando você estiver pronto para adotar uma nova versão da biblioteca, o Cargo pode recalcular as dependências e atualizar tudo para você:

```console
$ cargo update         # atualiza todas as dependências
$ cargo update regex   # atualiza apenas "regex"
```

Isso gravará um novo `Cargo.lock` com as novas informações de versão. Observe que o argumento para `cargo update` é, na verdade, uma [Especificação de ID de Package](../reference/pkgid-spec.md) e `regex` é apenas uma especificação curta.

[def-manifest]:  ../appendix/glossary.md#manifest  '"manifest" (entrada do glossário)'
[def-package]:   ../appendix/glossary.md#package   '"package" (entrada do glossário)'
