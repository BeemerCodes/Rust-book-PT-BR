<a id="frequently-asked-questions"></a>
# Perguntas Frequentes

<a id="is-the-plan-to-use-github-as-a-package-repository"></a>
## O plano é usar o GitHub como repositório de *packages*?

Não. O plano para o Cargo é usar o [crates.io], assim como o npm ou o Rubygems fazem com o
[npmjs.com][1] e o [rubygems.org][3].

Planejamos dar suporte a repositórios git como fonte de *packages* para sempre,
porque eles podem ser usados para desenvolvimento inicial e correções (*patches*) temporárias,
mesmo quando as pessoas usam o *registry* como fonte principal de *packages*.

<a id="why-build-cratesio-rather-than-use-github-as-a-registry"></a>
## Por que construir o crates.io em vez de usar o GitHub como um *registry*?

Achamos muito importante dar suporte a múltiplas maneiras de baixar
*packages*, incluindo baixar do GitHub e copiar *packages* para dentro do
seu próprio *package*.

Dito isso, acreditamos que o [crates.io] oferece vários benefícios importantes e
provavelmente se tornará a principal maneira pela qual as pessoas baixam *packages* no Cargo.

Como precedente, tanto o [npm][1] do Node.js quanto o [bundler][2] do Ruby dão suporte tanto a um
modelo de *registry* central quanto a um modelo baseado em Git, e a maioria dos *packages*
é baixada pelo *registry* nesses ecossistemas, com uma
minoria importante de *packages* fazendo uso de *packages* baseados em git.

[1]: https://www.npmjs.com
[2]: https://bundler.io
[3]: https://rubygems.org

Algumas das vantagens que tornam um *registry* central popular em outras
linguagens incluem:

* **Capacidade de descoberta (*Discoverability*)**. Um *registry* central fornece um lugar fácil para procurar
  *packages* existentes. Combinado com *tags*, isso também permite
  que um *registry* forneça informações de todo o ecossistema, como uma
  lista dos *packages* mais populares ou dos quais mais outros *packages* dependem.
* **Velocidade**. Um *registry* central permite buscar apenas
  os metadados dos *packages* de forma rápida e eficiente, e então
  baixar eficientemente apenas o *package* publicado, e não outros arquivos desnecessários
  que porventura existam no repositório. Isso resulta em uma melhoria
  significativa na velocidade da resolução de dependências e da busca. À medida que
  os grafos de dependências crescem, baixar todos os repositórios git fica
  lento rapidamente. Lembre-se também de que nem todo mundo tem uma conexão de Internet
  de alta velocidade e baixa latência.

<a id="will-cargo-work-with-c-code-or-other-languages"></a>
## O Cargo funcionará com código C (ou outras linguagens)?

Sim!

O Cargo lida com a compilação de código Rust, mas sabemos que muitos *packages* Rust
vinculam (*link*) código C. Também sabemos que existem décadas de ferramentas
construídas para compilar linguagens diferentes de Rust.

Nossa solução: o Cargo permite que um *package* [especifique um script](reference/build-scripts.md)
(escrito em Rust) para ser executado antes de invocar o `rustc`. O Rust é aproveitado para
implementar configurações específicas de plataforma e refatorar funcionalidades comuns
de build entre *packages*.

<a id="can-cargo-be-used-inside-of-make-or-ninja-or-"></a>
## O Cargo pode ser usado dentro do `make` (ou `ninja`, ou ...)

Com certeza. Embora pretendamos que o Cargo seja útil como uma forma independente de
compilar *packages* Rust no nível superior, sabemos que algumas pessoas vão
querer invocar o Cargo a partir de outras ferramentas de build.

Projetamos o Cargo para funcionar bem nesses contextos, prestando atenção
a coisas como códigos de erro e modos de saída legíveis por máquina. Ainda
temos algum trabalho a fazer nessas frentes, mas usar o Cargo no contexto de
scripts convencionais é algo para o qual o projetamos desde o início e que
continuaremos a priorizar.

<a id="does-cargo-handle-multi-platform-packages-or-cross-compilation"></a>
## O Cargo lida com *packages* multiplataforma ou compilação cruzada (*cross-compilation*)?

O próprio Rust fornece recursos para configurar seções de código com base
na plataforma. O Cargo também dá suporte a [dependências específicas de
plataforma][target-deps], e planejamos dar suporte a mais configurações
por plataforma no `Cargo.toml` no futuro.

[target-deps]: reference/specifying-dependencies.md#platform-specific-dependencies

A longo prazo, estamos buscando maneiras convenientes de fazer compilação cruzada de
*packages* usando o Cargo.

<a id="does-cargo-support-environments-like-production-or-test"></a>
## O Cargo dá suporte a ambientes, como `production` ou `test`?

Damos suporte a ambientes por meio do uso de [perfis][profiles] para oferecer suporte a:

[profiles]: reference/profiles.md

* flags específicas de ambiente (como `-g --opt-level=0` para desenvolvimento
  e `--opt-level=3` para produção).
* dependências específicas de ambiente (como `hamcrest` para asserções de teste).
* `#[cfg]` específico de ambiente
* um comando `cargo test`

<a id="does-cargo-work-on-windows"></a>
## O Cargo funciona no Windows?

Sim!

Todos os commits no Cargo são obrigados a passar na suíte de testes local no Windows.
Se você encontrar um problema ao executar no Windows, nós o consideramos um bug, então [por favor, abra uma
issue][cargo-issues].

[cargo-issues]: https://github.com/rust-lang/cargo/issues

<a id="why-have-cargolock-in-version-control"></a>
## Por que ter `Cargo.lock` no controle de versão?

Embora [`cargo new`] rastreie o `Cargo.lock` no controle de versão por padrão,
fazer isso ou não depende das necessidades do seu *package*.

O propósito de um arquivo de trava (*lockfile*) `Cargo.lock` é descrever o estado do mundo no
momento de um build bem-sucedido.
O Cargo usa o *lockfile* para fornecer builds determinísticos em momentos diferentes e
em sistemas diferentes,
garantindo que exatamente as mesmas dependências e versões sejam usadas de quando o
arquivo `Cargo.lock` foi originalmente gerado.

Builds determinísticos ajudam com:
- Executar `git bisect` para encontrar a causa raiz de um bug
- Garantir que o CI só falhe devido a novos commits e não a fatores externos
- Reduzir a confusão quando colaboradores veem um comportamento diferente em comparação a
  outros colaboradores ou ao CI

Ter esse instantâneo (*snapshot*) de dependências também pode ajudar quando os projetos precisam ser
verificados em relação a versões consistentes de dependências, como ao:
- Verificar uma versão mínima suportada do Rust (MSRV) que seja inferior àquela a que a versão
  mais recente de uma dependência dá suporte
- Verificar saídas legíveis por humanos que não têm garantias de compatibilidade
  (por exemplo, testes de *snapshot* de mensagens de erro para garantir que sejam "compreensíveis", uma
  métrica vaga demais para automatizar)

No entanto, esse determinismo pode dar uma falsa sensação de segurança porque o
`Cargo.lock` não afeta os consumidores do seu *package*, apenas o `Cargo.toml` faz isso.
Por exemplo, novas dependências, como as adicionadas com [`cargo add`],
serão travadas na versão mais recente.

O *lockfile* também pode ser uma fonte de conflitos de mesclagem (*merge conflicts*).

Para estratégias de verificação de versões mais recentes de dependências via CI,
consulte [Verificando as Dependências Mais Recentes](guide/continuous-integration.md#verifying-latest-dependencies).

[`cargo new`]: commands/cargo-new.md
[`cargo add`]: commands/cargo-add.md
[`cargo install`]: commands/cargo-install.md

<a id="can-libraries-use--as-a-version-for-their-dependencies"></a>
## Bibliotecas podem usar `*` como versão para suas dependências?

**A partir de 22 de janeiro de 2016, o [crates.io] rejeita todos os *packages* (não apenas bibliotecas)
com restrições de dependência curinga (*wildcard*).**

Embora bibliotecas _possam_, estritamente falando, elas não deveriam. Um requisito de versão
de `*` diz “Isto funcionará com toda e qualquer versão para sempre”, o que nunca
será verdade. Bibliotecas devem sempre especificar o intervalo com o qual realmente funcionam,
mesmo que seja algo tão geral quanto “toda versão 1.x.y”.

<a id="why-cargotoml"></a>
## Por que `Cargo.toml`?

Como uma das interações mais frequentes com o Cargo, a pergunta sobre por que o
arquivo de configuração se chama `Cargo.toml` surge de tempos em tempos. O `C` maiúsculo
inicial foi escolhido para garantir que o manifesto fosse agrupado com outros
arquivos de configuração semelhantes nas listagens de diretórios. A ordenação de arquivos frequentemente coloca
letras maiúsculas antes de letras minúsculas, garantindo que arquivos como `Makefile` e
`Cargo.toml` fiquem juntos. O `.toml` final foi escolhido para enfatizar
o fato de que o arquivo está no [formato de configuração
TOML](https://toml.io/).

O Cargo não permite outros nomes, como `cargo.toml` ou `Cargofile`, para
enfatizar a facilidade com que um repositório Cargo pode ser identificado. Uma opção com
muitos nomes possíveis historicamente levou a confusões em que um caso era tratado,
mas outros eram acidentalmente esquecidos.

[crates.io]: https://crates.io/

<a id="how-can-cargo-work-offline"></a>
## Como o Cargo pode funcionar offline?

As flags [`--offline`](commands/cargo.html#option-cargo---offline) ou
 [`--frozen`](commands/cargo.html#option-cargo---frozen) instruem o Cargo a não
 tocar na rede. Ele retorna um erro caso precise acessar a rede.
Você pode usar [`cargo fetch`] em um projeto para baixar as
dependências antes de ficar offline e, em seguida, usar essas mesmas dependências em
outro projeto. Consulte o [valor de configuração][offline config] para definir isso via
configuração do Cargo.



O *vendoring* também está relacionado; para mais informações, consulte a documentação sobre [substituição de
fontes][replace].

[replace]: reference/source-replacement.md
[`cargo fetch`]: commands/cargo-fetch.md
[offline config]: reference/config.md#netoffline

<a id="why-is-cargo-rebuilding-my-code"></a>
## Por que o Cargo está recompilando meu código?

O Cargo é responsável por compilar incrementalmente os *crates* do seu projeto. Isso
significa que, se você digitar `cargo build` duas vezes, a segunda execução não deveria recompilar suas
dependências do crates.io, por exemplo. Ainda assim, bugs acontecem e o Cargo pode
às vezes recompilar código quando você não está esperando!

Há muito tempo [queremos fornecer melhores diagnósticos sobre
isso](https://github.com/rust-lang/cargo/issues/2904), mas infelizmente não conseguimos
avançar nessa issue há algum tempo. Enquanto isso,
porém, você pode depurar uma recompilação pelo menos um pouco definindo a variável de ambiente
`CARGO_LOG`:

```sh
$ CARGO_LOG=cargo::compiler::fingerprint=info cargo build
```

Isso fará com que o Cargo imprima muitas informações sobre diagnósticos e
recompilação. Isso frequentemente pode conter pistas sobre o motivo pelo qual seu projeto está sendo
recompilado, embora você muitas vezes precise ligar alguns pontos por conta própria, já que essa
saída ainda não é super fácil de ler. Observe que `CARGO_LOG` precisa ser
definida para o comando que recompila quando você acha que ele não deveria. Infelizmente,
o Cargo não tem atualmente nenhuma forma de depurar retrospectivamente "por que aquilo foi recompilado?"

Alguns problemas que vimos historicamente e que podem fazer com que *crates* sejam recompilados são:

* Um script de build imprime `cargo::rerun-if-changed=foo` onde `foo` é um arquivo que
  não existe e nada o gera. Nesse caso, o Cargo continuará executando
  o script de build achando que ele gerará o arquivo, mas nada nunca o faz. A
  correção é evitar imprimir `rerun-if-changed` nesse cenário.

* Dois builds sucessivos do Cargo podem diferir no conjunto de *features* habilitadas para algumas
  dependências. Por exemplo, se o primeiro comando de build compilar todo o
  *workspace* e o segundo comando compilar apenas um *crate*, isso pode fazer com que uma
  dependência no crates.io tenha um conjunto diferente de *features* habilitadas, fazendo com que
  ela e tudo o que depende dela sejam recompilados. Infelizmente, não há realmente
  uma ótima correção para isso, embora, se possível, seja melhor manter constante o conjunto de
  *features* habilitadas em um *crate*, independentemente do que você esteja compilando no
  seu *workspace*.

* Alguns sistemas de arquivos exibem comportamentos incomuns em relação a carimbos de data/hora (*timestamps*). O Cargo usa
  principalmente os *timestamps* nos arquivos para determinar se a recompilação precisa acontecer, mas se
  você estiver usando um sistema de arquivos não padrão, ele pode estar afetando os *timestamps*
  de alguma forma (por exemplo, truncando-os, fazendo com que sofram desvios, etc.). Nesse cenário,
  sinta-se à vontade para abrir uma issue e podemos ver se conseguimos acomodar o sistema de arquivos
  de alguma forma.

* Um processo de build concorrente está excluindo artefatos ou modificando arquivos.
  Às vezes, você pode ter um processo em segundo plano que tenta compilar ou
  verificar seu projeto. Esses processos em segundo plano podem surpreendentemente excluir alguns
  artefatos de build ou modificar arquivos (ou talvez apenas por acidente), o que pode fazer as
  recompilações parecerem espúrias! A melhor correção aqui seria gerenciar o
  processo em segundo plano para evitar conflitos com o seu trabalho.

Se, após tentar depurar o problema, você ainda estiver enfrentando dificuldades,
sinta-se à vontade para [abrir uma
issue](https://github.com/rust-lang/cargo/issues/new)!

<a id="what-does-version-conflict-mean-and-how-to-resolve-it"></a>
## O que significa "conflito de versão" (*version conflict*) e como resolvê-lo?

> failed to select a version for `x` which could resolve this conflict

Você já viu a mensagem de erro acima?

Essa é uma das mensagens de erro mais irritantes para usuários do Cargo. Existem várias
situações que podem levar a um conflito de versão. Abaixo, percorreremos as causas possíveis
e forneceremos técnicas de diagnóstico para ajudar você:

- O projeto e suas dependências usam [links] para vincular repetidamente a biblioteca
  local. O Cargo proíbe vincular dois *packages* com a mesma biblioteca nativa, portanto,
  mesmo com múltiplas camadas de dependências, isso não é permitido. Nesse caso, a
  mensagem de erro exibirá: `Only one package in the dependency graph may specify
  the same links value`; você pode precisar verificar manualmente e excluir valores `links`
  duplicados. A comunidade também possui [convenções estabelecidas][conventions in place] para aliviar isso.

- Ao depender de diferentes *crates* no projeto, se esses *crates* usarem a mesma
  biblioteca dependente, mas a versão usada estiver restrita, impossibilitando
  determinar a versão correta, isso também causará conflitos. A mensagem de erro
  exibirá: `all possible versions conflict with previously selected packages`.
  Você pode precisar modificar os requisitos de versão para torná-los consistentes.

- Se houver múltiplas versões de dependências no projeto, ao usar
  [`direct-minimal-versions`], os requisitos de versão mínima não poderão ser atendidos,
  o que causará conflitos. Você pode precisar modificar os requisitos de versão das suas
  dependências diretas para atender à versão SemVer mínima adequadamente.

- Se o *crate* dependente não tiver as *features* que você escolheu, isso também
  causará conflitos. Nesse momento, você precisa verificar a versão da dependência e suas
  *features*.

- Conflitos podem ocorrer ao mesclar branches ou PRs; se houver conflitos não triviais,
  você pode redefinir todas as alterações "suas" (*yours*), corrigir todos os outros conflitos na
  branch e então executar algum comando do cargo (como `cargo tree` ou `cargo check`),
  o que deve atualizar novamente o *lockfile* com suas próprias alterações locais. Se você executou anteriormente
  alguns comandos `cargo update` na sua branch, pode executá-los novamente neste
  momento. A comunidade tem buscado resolver conflitos de mesclagem com `Cargo.lock`
  e `Cargo.toml` usando uma [ferramenta de mesclagem personalizada][custom merge tool].


[links]: reference/resolver.md#links
[conventions in place]: reference/build-scripts.md#-sys-packages
[`direct-minimal-versions`]: https://doc.rust-lang.org/nightly/cargo/reference/unstable.html#direct-minimal-versions
[custom merge tool]: https://github.com/rust-lang/cargo/issues/1818

<a id="why-does-my-build-take-up-so-much-space"></a>
## Por que meu build ocupa tanto espaço?

O Cargo troca espaço em disco por builds mais rápidos, incluindo:
- Manter um [cache] de artefatos de build intermediários para evitar recompilar tudo ao fazer alterações em um *package*
- Manter entradas de [cache] distintas para diferentes combinações de versões de toolchain, versões de *package*, *features*, etc., para evitar recompilar *packages* ao alternar entre configurações
- Habilitar a [compilação incremental][incremental compilation] para *packages* locais para recompilações mais rápidas no *package* que mudou
- Habilitar [informações de debug][debuginfo] no [perfil `dev`][`dev` profile] caso você use um depurador

[incremental compilation]: reference/profiles.md#incremental
[debuginfo]: reference/profiles.md#debug
[`dev` profile]: reference/profiles.md#dev
[cache]: reference/build-cache.md
