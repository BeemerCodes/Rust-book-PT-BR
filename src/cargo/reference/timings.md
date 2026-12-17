<a id="reporting-build-timings"></a>
# Relatórios de Tempo de Build
A opção `--timings` fornece informações sobre quanto tempo cada compilação leva e rastreia informações de concorrência ao longo do tempo.

```sh
cargo build --timings
```

Isso grava um relatório em HTML em `target/cargo-timings/cargo-timing.html`. Também grava uma cópia do relatório no mesmo diretório com um carimbo de data/hora (*timestamp*) no nome do arquivo, caso você queira consultar execuções anteriores.

<a id="reading-the-graphs"></a>
## Lendo os gráficos

Há duas tabelas e dois gráficos na saída.

A primeira tabela exibe as informações de build do projeto, incluindo o número de unidades compiladas, o número máximo de concorrência, o tempo de build e as informações de versão do compilador atualmente usado.

![build-info](../images/build-info.png)

O gráfico de "unidades" ("unit" graph) mostra a duração de cada unidade ao longo do tempo.
Uma "unidade" (*unit*) é uma única invocação do compilador.
Há linhas que mostram quais unidades adicionais são "desbloqueadas" quando uma unidade termina.
Ou seja, ele mostra as novas unidades que agora podem ser executadas porque todas as suas dependências foram concluídas.
Passe o mouse sobre uma unidade para destacar as linhas.
Isso pode ajudar a visualizar o caminho crítico das dependências.
Isso pode mudar entre execuções porque as unidades podem terminar em ordens diferentes.

Os tempos de "codegen" (geração de código) são destacados em uma cor lavanda. Em alguns casos, o *pipelining* de build permite que unidades iniciem quando suas dependências estão realizando a geração de código. Essa informação nem sempre é exibida (por exemplo, unidades binárias não mostram quando a geração de código começa).

As unidades "custom build" são scripts `build.rs`, que, quando executados, são destacados em laranja.

![build-unit-time](../images/build-unit-time.png)

O segundo gráfico mostra a concorrência do Cargo ao longo do tempo. O plano de fundo indica o uso de CPU. As três linhas são:
- "Waiting" (vermelho) --- Este é o número de unidades aguardando um espaço de CPU ficar disponível.
- "Inactive" (azul) --- Este é o número de unidades que estão aguardando a conclusão de suas dependências.
- "Active" (verde) --- Este é o número de unidades em execução no momento.

![cargo-concurrency-over-time](../images/cargo-concurrency-over-time.png)

> **Nota:**
> Isso não mostra a concorrência dentro do próprio compilador. O `rustc` coordena com o Cargo por meio do "job server" para permanecer dentro do limite de concorrência. Atualmente, isso se aplica principalmente à fase de geração de código.

Dicas para lidar com tempos de compilação:
- Procure por dependências lentas.
    - Verifique se elas têm *features* que você pode considerar desabilitar.
    - Considere tentar remover a dependência completamente.
- Procure por um *crate* que esteja sendo compilado várias vezes com versões diferentes. Tente remover as versões mais antigas do grafo de dependências.
- Divida *crates* grandes em partes menores.
- Se houver um grande número de *crates* bloqueados por um único *crate*, concentre sua atenção em melhorar esse *crate* para aumentar o paralelismo.

A última tabela lista o tempo total e o tempo de "codegen" gasto em cada unidade,
seu pico de uso de memória (*resident set size*),
e as *features* que estavam habilitadas durante a compilação de cada unidade.

> **Nota:**
> O pico de memória é atualmente um limite inferior (*lower bound*).
> No Unix, é o maior RSS de um único processo na árvore de processos da unidade.
> No Windows, cobre apenas o próprio processo da unidade.
