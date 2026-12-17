<a id="future-incompat-report"></a>
# Relatório de Incompatibilidade Futura

O Cargo verifica a existência de avisos de incompatibilidade futura em todas as dependências. Esses são avisos sobre alterações que podem se tornar erros rígidos (*hard errors*) no futuro, fazendo com que a dependência pare de compilar em uma versão futura do `rustc`. Se algum aviso for encontrado, um pequeno aviso será exibido indicando que os avisos foram encontrados e fornecendo instruções sobre como exibir um relatório completo.

Por exemplo, você pode ver algo assim ao final de um build:

```text
warning: the following packages contain code that will be rejected by a future
         version of Rust: rental v0.5.5
note: to see what the problems were, use the option `--future-incompat-report`,
      or run `cargo report future-incompatibilities --id 1`
```

Um relatório completo pode ser exibido com o comando `cargo report future-incompatibilities --id ID`, ou executando o build novamente com a *flag* `--future-incompat-report`. O desenvolvedor deve então atualizar suas dependências para uma versão em que o problema esteja corrigido, ou trabalhar com os desenvolvedores das dependências para ajudar a resolver o problema.

<a id="configuration"></a>
## Configuração

Esse recurso pode ser configurado por meio de uma seção [`[future-incompat-report]`][config] em `.cargo/config.toml`. Atualmente, as opções suportadas são:

```toml
[future-incompat-report]
frequency = "always"
```

Os valores suportados para `frequency` são `"always"` e `"never"`, que controlam se uma mensagem é exibida ou não ao final de `cargo build` / `cargo check`.

[config]: config.md#future-incompat-report
