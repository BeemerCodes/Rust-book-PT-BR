<a id="optimizing-build-performance"></a>
# Otimizando o Desempenho de Build

Opções de configuração do Cargo e padrões de organização de código-fonte podem ajudar a melhorar o desempenho de build, priorizando-o em relação a outros aspectos que podem não ser tão importantes para as suas circunstâncias.

Assim como ao otimizar o desempenho em tempo de execução, certifique-se de medir essas alterações nos fluxos de trabalho que realmente importam para você, pois fornecemos diretrizes gerais e suas circunstâncias podem ser diferentes — é possível que algumas dessas abordagens acabem piorando o desempenho de build para o seu caso de uso.

Exemplos de fluxos de trabalho a considerar incluem:
- Retorno do compilador enquanto você desenvolve (`cargo check` após fazer uma alteração no código)
- Retorno dos testes enquanto você desenvolve (`cargo test` após fazer uma alteração no código)
- Builds de CI

<a id="cargo-and-compiler-configuration"></a>
## Configuração do Cargo e do Compilador

O Cargo usa padrões de configuração que tentam equilibrar vários aspectos, incluindo depurabilidade, desempenho em tempo de execução, desempenho de build, tamanho do binário e outros. Esta seção descreve várias abordagens para alterar esses padrões, projetadas para maximizar o desempenho de build.

Locais comuns para sobrescrever os padrões são:
- [Manifesto `Cargo.toml`](../reference/profiles.md)
  - Disponível para todos os desenvolvedores que contribuem com o seu projeto
  - Limitado quanto ao tipo de configuração suportada (consulte [#12738](https://github.com/rust-lang/cargo/issues/12738) para a expansão disso)
- [Arquivo de configuração `$WORKSPACE_ROOT/.cargo/config.toml`](../reference/config.md)
  - Disponível para todos os desenvolvedores que contribuem com o seu projeto
  - Ao contrário do `Cargo.toml`, este é sensível ao diretório a partir do qual você invoca o `cargo` (consulte [#2930](https://github.com/rust-lang/cargo/issues/2930))
- [Arquivo de configuração `$CARGO_HOME/.cargo/config.toml`](../reference/config.md)
  - Para que um desenvolvedor controle os padrões para o seu próprio desenvolvimento

<a id="reduce-amount-of-generated-debug-information"></a>
### Reduzir a quantidade de informações de debug geradas

Recomendação: Adicione ao seu `Cargo.toml` ou `.cargo/config.toml`:

```toml
[profile.dev]
debug = "line-tables-only"

[profile.dev.package."*"]
debug = false
```

Isso irá:
- Alterar o [perfil `dev`](../reference/profiles.md#dev) (padrão para comandos de desenvolvimento) para:
  - Limitar as [informações de debug](../reference/profiles.md#debug) para os membros do *workspace* ao que é necessário para *backtraces* de pânico (*panic*) úteis
  - Evitar gerar quaisquer informações de debug para dependências

Compromissos (*trade-offs*):
- ✅ Geração de código mais rápida (`cargo build`)
- ✅ Tempos de *linkagem* mais rápidos
- ✅ Menor uso de disco no diretório `target`
- ❌ Requer uma recompilação completa com [`--profile debug`](../reference/profiles.md#debug-profile) para ter uma experiência de depuração de alta qualidade

<a id="use-an-alternative-codegen-backend"></a>
### Usar um backend de *codegen* alternativo

Recomendação:

- Instale o componente do rustup do backend de *codegen* Cranelift
    ```console
    $ rustup component add rustc-codegen-cranelift-preview --toolchain nightly
    ```
- Adicione ao seu `Cargo.toml` ou `.cargo/config.toml`:
    ```toml
    [profile.dev]
    codegen-backend = "cranelift"
    ```
- Execute o Cargo com `-Z codegen-backend` ou habilite a *feature* [`codegen-backend`](../reference/unstable.md#codegen-backend) em `.cargo/config.toml`.
  - Isso é necessário porque esta é atualmente uma *feature* instável.

Isso alterará o [perfil `dev`](../reference/profiles.md#dev) para usar o [backend de *codegen* Cranelift](https://github.com/rust-lang/rustc_codegen_cranelift) para gerar código de máquina, em vez do backend LLVM padrão. O backend Cranelift deve gerar código mais rápido que o LLVM, o que deve resultar em melhor desempenho de build.

Compromissos (*trade-offs*):
- ✅ Geração de código mais rápida (`cargo build`)
- ❌ **Requer o uso de Rust *nightly* e uma [*feature* instável do Cargo][codegen-backend-feature]**
- ❌ Desempenho pior em tempo de execução do código gerado
  - Acelera a parte de compilação do `cargo test`, mas pode aumentar a parte de execução dos testes
- ❌ Disponível apenas para [certos *targets*](https://github.com/rust-lang/rustc_codegen_cranelift?tab=readme-ov-file#platform-support)
- ❌ Pode não suportar todas as *features* do Rust (por exemplo, *unwinding*)

[codegen-backend-feature]: ../reference/unstable.md#codegen-backend

<a id="enable-the-experimental-parallel-frontend"></a>
### Habilitar o *frontend* paralelo experimental

Recomendação: Adicione ao seu `.cargo/config.toml`:

```toml
[build]
rustflags = "-Zthreads=8"
```

Essas [`rustflags`][build.rustflags] habilitarão o [*frontend* paralelo][parallel-frontend-blog] do compilador Rust e instruirão que ele use `n` *threads*. O valor de `n` deve ser escolhido de acordo com o número de núcleos disponíveis no seu sistema, embora existam retornos decrescentes. Recomendamos usar no máximo `8` *threads*.

Compromissos (*trade-offs*):
- ✅ Tempos de build mais rápidos (tanto `cargo check` quanto `cargo build`)
- ❌ **Requer o uso de Rust *nightly* e uma [*feature* instável do Rust][parallel-frontend-issue]**

[parallel-frontend-blog]: https://blog.rust-lang.org/2023/11/09/parallel-rustc/
[parallel-frontend-issue]: https://github.com/rust-lang/rust/issues/113349
[build.rustflags]: ../reference/config.md#buildrustflags

<a id="use-an-alternative-linker"></a>
### Usar um *linker* alternativo

Considere: instalar e configurar um *linker* alternativo, como [LLD](https://lld.llvm.org/), [mold](https://github.com/rui314/mold) ou [wild](https://github.com/davidlattimore/wild). Por exemplo, para configurar o mold no Linux, você pode adicionar ao seu `.cargo/config.toml`:

```toml
[target.'cfg(target_os = "linux")']
# mold, se você tiver GCC 12+
rustflags = ["-C", "link-arg=-fuse-ld=mold"]

# mold, caso contrário
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=/path/to/mold"]
```

Embora as dependências possam ser compiladas em paralelo, a *linkagem* de todas as suas dependências acontece de uma só vez no final do seu build, o que pode fazer com que a *linkagem* domine os tempos de build, especialmente para recompilações incrementais. Muitas vezes, o *linker* que o Rust usa já é bastante rápido e os ganhos ao trocar podem não valer a pena, mas nem sempre é o caso. Por exemplo, *targets* Linux além de `x86_64-unknown-linux-gnu` ainda usam o *linker* do sistema Linux, que é bem lento (consulte [rust#39915](https://github.com/rust-lang/rust/issues/39915) para mais detalhes).

Compromissos (*trade-offs*):
- ✅ Tempos de *linkagem* mais rápidos
- ❌ Pode não suportar todos os casos de uso, em particular se você depender de dependências em C ou C++

<a id="resolve-features-for-the-whole-workspace"></a>
### Resolver *features* para todo o *workspace*

Considere: adicionar ao `.cargo/config.toml` do seu projeto

```toml
[resolver]
feature-unification = "workspace"
```

Ao invocar o `cargo`,
as [*features* são ativadas][resolver-features] com base em quais membros do *workspace* você selecionou.
No entanto, ao contribuir para uma aplicação,
você pode precisar compilar e testar vários *packages* dentro da aplicação,
o que pode causar recompilações desnecessárias porque diferentes conjuntos de *features* podem ser ativados para dependências comuns.
Com [`feature-unification`][feature-unification],
você pode reutilizar mais builds de dependências garantindo que o mesmo conjunto de *features* de dependências seja ativado,
independentemente de qual *package* você esteja compilando e testando no momento.

Compromissos (*trade-offs*):
- ✅ Menos recompilações ao compilar diferentes *packages* em um *workspace*
- ❌ **Requer o uso de Rust *nightly* e uma [*feature* instável do Cargo][feature-unification]**
- ❌ Um *package* ativando uma *feature* pode mascarar bugs em outros *packages* que deveriam ativá-la, mas não o fazem
- ❌ Se a unificação de *features* de `--workspace` não funcionar para você, esta também não funcionará

[resolver-features]: ../reference/resolver.md#features
[feature-unification]: ../reference/unstable.md#feature-unification

<a id="reducing-built-code"></a>
## Reduzindo o código compilado

<a id="removing-unused-dependencies"></a>
### Removendo dependências não utilizadas

O lint [`cargo::unused_dependencies`](../reference/lints.md#unused_dependencies) identificará a maioria das dependências não utilizadas com poucos falsos positivos.

Para todo o restante, revise periodicamente os resultados ocultos de [`cargo::unused_dependencies`]:
```console
$ CARGO_LOG=cargo::diagnostics::rules::unused_dependencies=debug cargo check --workspace --all-targets
```
Isso mostrará possíveis dependências não utilizadas para:
- dependências de *registry* e git
- quando a sua [`package.rust-version`] for antiga demais para usar `[lints.cargo]`
- quando a sua dependência *possa* ser usada para restringir uma versão em uma dependência transitiva (em vez disso, use `[target."cfg(false)".dependencies]`)
- quando a sua dependência *possa* ser usada para ativar *features* em uma dependência transitiva
- suas `[dev-dependencies]`, pois ainda não há uma maneira de garantir que todos os consumidores delas sejam compilados

Ao alterar código,
pode ser fácil deixar passar que uma dependência não é mais usada e pode ser removida.

Compromissos (*trade-offs*):
- ✅ Tempos de build completo e de *linkagem* mais rápidos
- ❌ É preciso esforço para identificar dependências não utilizadas entre os falsos positivos

[`cargo::unused_dependencies`]: ../reference/lints.md#unused_dependencies
[`package.rust-version`]: ../reference/rust-version.md

<a id="removing-unused-features-from-dependencies"></a>
### Removendo *features* não utilizadas de dependências

Recomendação: Revise periodicamente *features* não utilizadas de dependências para remoção usando ferramentas de terceiros como
[cargo-features-manager](https://crates.io/crates/cargo-features-manager),
[cargo-unused-features](https://crates.io/crates/cargo-unused-features).

Ao alterar código,
pode ser fácil deixar passar que uma *feature* de uma dependência não é mais usada e pode ser removida.
Isso pode reduzir o número de dependências transitivas sendo compiladas ou
reduzir a quantidade de código dentro de um *crate* sendo compilado.
Ao remover *features*, é necessário cuidado extra porque *features*
também podem ser usadas para comportamentos desejados ou alterações de desempenho
que nem sempre são óbvios ao compilar ou testar.

Compromissos (*trade-offs*):
- ✅ Tempos de build completo e de *linkagem* mais rápidos
- ❌ Pode sinalizar *features* incorretamente como não utilizadas
