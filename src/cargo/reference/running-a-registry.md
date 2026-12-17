<a id="running-a-registry"></a>
# Executando um Registry

Um *registry* mínimo pode ser implementado tendo um repositório Git que contenha
um índice e um servidor que contenha os arquivos `.crate` compactados criados pelo
[`cargo package`]. Os usuários não poderão usar o Cargo para publicar nele, mas isso
pode ser suficiente para ambientes fechados. O formato do índice está descrito em
[Índice do Registry][Registry Index].

Um *registry* completo que ofereça suporte à publicação precisará adicionalmente
de um serviço de API web em conformidade com a API usada pelo Cargo. A API web está
descrita em [API Web do Registry][Registry Web API].

Existem projetos comerciais e comunitários disponíveis para construir e executar um
*registry*. Consulte <https://github.com/rust-lang/cargo/wiki/Third-party-registries>
para ver uma lista do que está disponível.

[Registry Web API]: registry-web-api.md
[Registry Index]: registry-index.md
[`cargo publish`]: ../commands/cargo-publish.md
[`cargo package`]: ../commands/cargo-package.md
