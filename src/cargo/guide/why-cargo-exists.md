<a id="why-cargo-exists"></a>
# Por que o Cargo Existe

<a id="preliminaries"></a>
## Preliminares

Em Rust, como você já deve saber, uma biblioteca ou programa executável é chamado de [*crate*][def-crate]. *Crates* são compilados usando o compilador Rust, `rustc`. Ao começar com Rust, o primeiro código-fonte que a maioria das pessoas encontra é o do clássico programa “hello world”, que elas compilam invocando o `rustc` diretamente:

```console
$ rustc hello.rs
$ ./hello
Hello, world!
```

Observe que o comando acima exigiu que você especificasse o nome do arquivo explicitamente. Se você fosse usar diretamente o `rustc` para compilar um programa diferente, uma invocação de linha de comando diferente seria necessária. Se você precisasse especificar quaisquer flags específicas do compilador ou incluir dependências externas, o comando necessário seria ainda mais específico (e complexo).

Além disso, a maioria dos programas não triviais provavelmente terá dependências de bibliotecas externas e, portanto, também dependerá transitivamente das dependências *delas*. Obter as versões corretas de todas as dependências necessárias e mantê-las atualizadas seria difícil e propenso a erros se feito manualmente.

Em vez de trabalhar apenas com *crates* e `rustc`, você pode evitar as dificuldades envolvidas na execução das tarefas acima introduzindo uma abstração de nível superior chamada ["*package*"][def-package] e usando um [*gerenciador de packages*][def-package-manager].

<a id="enter-cargo"></a>
## Entra em Cena: O Cargo

O *Cargo* é o gerenciador de *packages* do Rust. Ele é uma ferramenta que permite que [*packages*][def-package] Rust declarem suas várias dependências e garante que você sempre obtenha um build reproduzível.

Para atingir esse objetivo, o Cargo faz quatro coisas:

* Introduz dois arquivos de metadados com várias informações sobre o *package*.
* Busca e compila as dependências do seu *package*.
* Invoca o `rustc` ou outra ferramenta de build com os parâmetros corretos para compilar o seu *package*.
* Introduz convenções para facilitar o trabalho com *packages* Rust.

Em grande medida, o Cargo normaliza os comandos necessários para compilar um determinado programa ou biblioteca; esse é um aspecto das convenções mencionadas acima. Como mostraremos mais adiante, o mesmo comando pode ser usado para compilar diferentes [artefatos][def-artifact], independentemente de seus nomes. Em vez de invocar o `rustc` diretamente, você pode invocar algo genérico como `cargo build` e deixar o Cargo se preocupar em construir a invocação correta do `rustc`. Além disso, o Cargo buscará automaticamente quaisquer dependências que você tenha definido para o seu artefato em um [*registry*][def-registry] e providenciará para que sejam adicionadas ao seu build conforme necessário.

É apenas um leve exagero dizer que, depois que você sabe como compilar um projeto baseado no Cargo, você sabe como compilar *todos* eles.

[def-artifact]:         ../appendix/glossary.md#artifact         '"artifact" (entrada do glossário)'
[def-crate]:            ../appendix/glossary.md#crate            '"crate" (entrada do glossário)'
[def-package]:          ../appendix/glossary.md#package          '"package" (entrada do glossário)'
[def-package-manager]:  ../appendix/glossary.md#package-manager  '"package manager" (entrada do glossário)'
[def-registry]:         ../appendix/glossary.md#registry         '"registry" (entrada do glossário)'
