<a id="rust-version"></a>
# Versão do Rust

O campo `rust-version` é uma chave opcional que informa ao Cargo qual versão do
*toolchain* Rust você suporta para o seu *package*.

```toml
[package]
# ...
rust-version = "1.56"
```

A versão do Rust deve ser um número de versão simples com pelo menos um componente; ela
não pode incluir operadores SemVer nem identificadores de pré-lançamento (*pre-release*). Identificadores
de pré-lançamento do compilador, como `-nightly`, serão ignorados ao verificar a versão do Rust.

> **MSRV:** Respeitado a partir da versão 1.56

<a id="uses"></a>
## Usos

**Diagnósticos:**

Quando o seu *package* é compilado em um *toolchain* não suportado, o Cargo relatará isso como um erro para o usuário. Isso deixa as expectativas de suporte claras e evita relatar um diagnóstico menos direto, como sintaxe inválida ou funcionalidade ausente
na biblioteca padrão. Isso afeta todos os [alvos do Cargo](cargo-targets.md) no
*package*, incluindo binários, exemplos, suítes de testes, *benchmarks*, etc.
Um usuário pode optar por permitir uma compilação não suportada de um *package* usando a flag `--ignore-rust-version`.


**Auxílio no desenvolvimento:**

O `cargo add` selecionará automaticamente o requisito de versão da dependência para que seja a versão mais recente compatível com o seu `rust-version`.
Se essa não for a versão mais recente, o `cargo add` informará os usuários para que eles possam escolher entre mantê-la ou atualizar o seu `rust-version`.

O [resolvedor (*resolver*)](resolver.md#rust-version) pode levar a versão do Rust em consideração ao escolher dependências.

Outras ferramentas também podem tirar proveito disso, como o
[lint `incompatible_msrv`](https://rust-lang.github.io/rust-clippy/stable/index.html#incompatible_msrv) do `cargo clippy`.

> **Nota:** O `rust-version` pode ser ignorado usando a opção `--ignore-rust-version`.

<a id="support-expectations"></a>
## Expectativas de Suporte

Estas são expectativas gerais; alguns *packages* podem documentar quando não seguem estas regras.

**Completo:**

Todas as funcionalidades, incluindo binários e API, estão disponíveis nas versões do Rust suportadas sob qualquer [*feature*](features.md).

**Verificado:**

A funcionalidade de um *package* é verificada em suas versões do Rust suportadas, incluindo testes automatizados.
Veja também o nosso
[guia de CI para versão do Rust](../guide/continuous-integration.md#verifying-rust-version).

**Patchável:**

Quando as licenças permitirem,
os usuários podem [sobrescrever sua dependência local](overriding-dependencies.md) com um fork do seu *package*.
Nessa situação, o Cargo pode carregar o *workspace* inteiro para a dependência modificada (*patched*), o que deve funcionar nas versões do Rust suportadas, mesmo que outros *packages* no *workspace* tenham diferentes versões do Rust suportadas.

**Suporte a Dependências:**

Para dar suporte ao que foi descrito acima,
espera-se que o requisito de versão de cada dependência suporte pelo menos uma versão compatível com o seu `rust-version`.
No entanto,
**não** se espera que a especificação da dependência exclua versões incompatíveis com o seu `rust-version`.
Na verdade, suportar ambas permite equilibrar as necessidades dos usuários que suportam versões mais antigas do Rust com as daqueles que não suportam.

<a id="setting-and-updating-rust-version"></a>
## Definindo e Atualizando a Versão do Rust

Quais versões do Rust suportar é uma escolha de compromisso (*trade-off*) entre:
- Custos para o mantenedor por não usar *features* mais recentes do *toolchain* Rust ou de suas dependências
- Custos para usuários que se beneficiariam de um *package* usando *features* mais recentes de um *toolchain*, por exemplo, reduzindo tempos de build ao migrar de um *polyfill* para um recurso na biblioteca padrão
- Disponibilidade de um *package* para usuários que suportam versões mais antigas do Rust

> **Nota:** [Alterar `rust-version`](semver.md#env-new-rust) é considerado uma incompatibilidade menor (*minor*).

> **Dica:** Escolha uma política para quais versões do Rust suportar e quando isso muda, para que os usuários possam compará-la com a sua própria política e,
> caso não seja compatível,
> decidir se a perda de melhorias gerais ou o risco de um bug bloqueador que não será corrigido é aceitável ou não.
>
> A política mais simples de suportar é sempre usar a versão mais recente do Rust.
>
> Dependendo do seu perfil de risco, a próxima abordagem mais simples é continuar dando suporte a versões major ou minor antigas do seu *package* que suportam versões mais antigas do Rust.

<a id="selecting-supported-rust-versions"></a>
### Selecionando versões do Rust suportadas

Os usuários do seu *package* provavelmente alinham as suas versões do Rust suportadas com:
- A política de suporte do fornecedor do seu *toolchain* Rust, por exemplo, o Projeto Rust (The Rust Project) ou uma distribuição Linux
  - Nota: o Projeto Rust só oferece correções de bugs e atualizações de segurança para a versão mais recente.
- Um cronograma fixo para que os usuários verifiquem novamente seus *packages* com o novo *toolchain*, por exemplo, o primeiro lançamento do ano, ou a cada 5 lançamentos.

Além disso, os usuários provavelmente não usarão a nova versão do Rust imediatamente, pois precisam de tempo para notar e verificar novamente, ou podem não estar alinhados exatamente no mesmo cronograma.

Exemplos de políticas de versão:
- "N-2", significando "versão mais recente com uma janela de tolerância de 2 lançamentos para atualização"
- Toda versão par com uma janela de tolerância de 2 lançamentos para atualização
- Toda versão deste ano civil com uma janela de tolerância de um ano para atualização

> **Nota:** Para encontrar o `rust-version` mínimo compatível com o seu projeto como ele está atualmente, você pode usar ferramentas de terceiros como o [`cargo-msrv`](https://crates.io/crates/cargo-msrv).

<a id="update-timeline"></a>
### Cronograma de atualização

Quando a sua política especificar que você não precisa mais dar suporte a uma versão do Rust, você pode atualizar `rust-version` imediatamente ou quando necessário.

Ao permitir que `rust-version` se desvie (*drift*) da sua política,
você oferece aos usuários uma janela de tolerância maior para atualização.
No entanto, isso é imprevisível demais para ser usado como base para alinhar com a versão do Rust que os usuários acompanham.

Quanto mais `rust-version` se desvia da sua política especificada,
maior é a probabilidade de os usuários inferirem uma política que você não pretendia adotar,
gerando frustração pelas expectativas não atendidas.

Quando o desvio (*drift*) é permitido,
surge a questão do que é "justificável o suficiente" para abandonar o suporte a versões antigas.
Cada pessoa pode chegar a uma justificativa razoavelmente diferente;
conduzir essa discussão pode ser frustrante para as partes envolvidas.
Isso acaba desencorajando aqueles que prefeririam evitar esse tipo de conflito,
o que ocorre especialmente com colaboradores novos ou casuais que
sentem que não estão em posição de levantar a questão ou
que o conflito pode prejudicar as chances de sua alteração ser aceita (*merged*).

<a id="multiple-policies-in-a-workspace"></a>
### Múltiplas Políticas em um Workspace

O Cargo permite suportar múltiplas políticas dentro de um mesmo *workspace*.

Verificar *packages* específicos sob versões específicas do Rust pode ficar complicado.
Ferramentas como o [`cargo-hack`](https://crates.io/crates/cargo-hack) podem ajudar.

Para qualquer dependência compartilhada entre políticas,
as versões mínimas comuns precisam ser usadas, pois o Cargo
[unifica versões compatíveis com SemVer](resolver.md#semver-compatibility),
o que potencialmente limita o acesso a *features* da dependência compartilhada para o membro do *workspace* com o `rust-version` mais alto.

Para permitir que os usuários apliquem um *patch* a uma dependência em um dos membros do seu *workspace*,
cada *package* no *workspace* precisaria poder ser carregado na versão mais antiga do Rust suportada pelo *workspace*.

Ao usar [`incompatible-rust-versions = "fallback"`](config.md#resolverincompatible-rust-versions),
a versão do Rust de um *package* pode afetar as versões de dependência selecionadas para outro *package* com uma versão do Rust diferente.
Veja o capítulo do [resolvedor (*resolver*)](resolver.md#rust-version) para mais detalhes.

<a id="one-or-more-policies"></a>
### Uma ou Mais Políticas

Uma maneira de mitigar as desvantagens de suportar versões mais antigas do Rust é aplicar sua política a versões major ou minor mais antigas do seu *package* às quais você continua dando suporte.
Você provavelmente ainda precisará de uma política sobre quais versões do Rust o *branch* de desenvolvimento suporta em comparação com os *branches* de lançamento dessas versões major ou minor.

Atualizar o *branch* de desenvolvimento apenas quando "necessário" pode ajudar a reduzir o número de *branches* de lançamento suportados.

Existe a questão do que pode ser portado retroativamente (*backported*) para esses *branches* de lançamento.
Ao fazer *backport* de novas funcionalidades entre versões minor,
a próxima versão disponível não as teria, o que poderia ser considerado uma mudança incompatível (*breaking change*), violando o SemVer.
Fazer *backport* de alterações também traz o risco de introduzir bugs.

Suportar versões mais antigas tem um custo.
Esse custo depende do risco e do impacto dos bugs dentro do *package* e do que é aceitável para *backporting*.
Criar os *branches* de lançamento sob demanda e deixar o ônus do *backport* com a comunidade são maneiras de equilibrar esse custo.

Ainda não existe uma maneira de ferramentas de gerenciamento de dependências informarem que uma versão que não é a mais recente ainda tem suporte,
transferindo para os usuários a responsabilidade de notar isso na documentação.

Por exemplo, uma política de suporte a versões do Rust poderia se parecer com isto:
- O *branch* de desenvolvimento acompanha o lançamento estável mais recente do Projeto Rust, atualizado quando necessário
  - A versão minor será incrementada ao alterar `rust-version`
- O projeto suporta todas as versões deste ano civil, com mais um ano de janela de tolerância
  - A última versão minor que suporta uma versão do Rust suportada receberá correções de bugs fornecidas pela comunidade
  - As correções devem receber *backport* para todos os lançamentos minor suportados entre o *branch* de desenvolvimento e a versão do Rust suportada necessária
