<a id="semver-compatibility"></a>
# Compatibilidade SemVer

Este capítulo apresenta detalhes sobre o que é convencionalmente considerado uma
mudança compatível ou incompatível com SemVer para novos lançamentos de um *package*. Consulte a
seção [Compatibilidade SemVer][SemVer compatibility] para obter detalhes sobre o que é o SemVer e como o Cargo
o utiliza para garantir a compatibilidade de bibliotecas.

Estas são apenas *diretrizes*, e não necessariamente regras rígidas e inflexíveis às quais todos
os projetos obedecerão. A seção [Categorias de mudanças][Change categories] detalha como este guia
classifica o nível e a severidade de uma mudança. A maior parte deste guia concentra-se em
mudanças que farão com que o `cargo` e o `rustc` falhem ao compilar algo que
funcionava anteriormente. Quase toda mudança carrega algum risco de afetar
negativamente o comportamento em tempo de execução e, para esses casos, geralmente cabe ao
julgamento dos mantenedores do projeto decidir se ela é ou não uma
mudança incompatível com o SemVer.

[Change categories]: #change-categories
[SemVer compatibility]: resolver.md#semver-compatibility

<a id="change-categories"></a>
## Categorias de mudanças

Todas as políticas listadas abaixo são categorizadas pelo nível da mudança:

* **Mudança *major***: uma mudança que exige um incremento *major* no SemVer.
* **Mudança *minor***: uma mudança que exige apenas um incremento *minor* no SemVer.
* **Mudança possivelmente incompatível**: uma mudança que alguns projetos podem considerar *major*
  e outros podem considerar *minor*.

A categoria "Possivelmente incompatível" abrange mudanças que têm o *potencial* de
quebrar durante uma atualização, mas podem não causar necessariamente uma quebra. O impacto
dessas mudanças deve ser considerado com cuidado. A natureza exata dependerá
da mudança e dos princípios dos mantenedores do projeto.

Alguns projetos podem optar por incrementar apenas o número de *patch* em uma mudança *minor*. Recomenda-se
seguir a especificação SemVer e aplicar apenas correções de bugs em lançamentos
de *patch*. No entanto, uma correção de bug pode exigir uma alteração de API que esteja marcada como uma
"mudança *minor*", e isso não deve afetar a compatibilidade. Este guia não toma
partido sobre como cada "mudança *minor*" individual deve ser tratada, pois as
diferenças entre mudanças *minor* e *patch* são convenções que dependem da
natureza da alteração.

Algumas mudanças são marcadas como "*minor*", mesmo que carreguem o risco potencial
de quebrar uma compilação. Isso ocorre em situações em que o potencial é extremamente
baixo e o código potencialmente afetado dificilmente seria escrito em Rust
idiomático, ou seu uso é especificamente desencorajado.

Este guia usa os termos "*major*" e "*minor*" assumindo que isso se refere a um
lançamento "1.0.0" ou posterior. Lançamentos iniciais de desenvolvimento que começam com "0.y.z"
podem tratar mudanças em "y" como um lançamento *major* e em "z" como um lançamento *minor*.
Lançamentos "0.0.z" são sempre mudanças *major*. Isso ocorre porque o Cargo adota a
convenção de que apenas alterações no componente não nulo mais à esquerda são
consideradas incompatíveis.

* Compatibilidade de API
    * Itens
        * [Major: renomear/mover/remover quaisquer itens públicos](#item-remove)
        * [Minor: adicionar novos itens públicos](#item-new)
    * Tipos
        * [Major: Alterar o alinhamento, o layout ou o tamanho de um tipo bem definido](#type-layout)
    * *Structs*
        * [Major: adicionar um campo privado em uma *struct* quando todos os campos atuais são públicos](#struct-add-private-field-when-public)
        * [Major: adicionar um campo público quando não existe nenhum campo privado](#struct-add-public-field-when-no-private)
        * [Minor: adicionar ou remover campos privados quando pelo menos um já existe](#struct-private-fields-with-private)
        * [Minor: passar de uma *tuple struct* com todos os campos privados (com pelo menos um campo) para uma *struct* normal, ou vice-versa](#struct-tuple-normal-with-private)
    * *Enums*
        * [Major: adicionar novas variantes de *enum* (sem `non_exhaustive`)](#enum-variant-new)
        * [Major: adicionar novos campos a uma variante de *enum*](#enum-fields-new)
    * *Traits*
        * [Major: adicionar um item de *trait* sem implementação padrão](#trait-new-item-no-default)
        * [Major: qualquer alteração nas assinaturas de itens de *trait*](#trait-item-signature)
        * [Possivelmente incompatível: adicionar um item de *trait* com implementação padrão](#trait-new-default-item)
        * [Major: adicionar um item de *trait* que torna a *trait* não *object-safe*](#trait-object-safety)
        * [Major: adicionar um parâmetro de tipo sem um padrão](#trait-new-parameter-no-default)
        * [Minor: adicionar um parâmetro de tipo com valor padrão em *trait*](#trait-new-parameter-default)
    * Implementações
        * [Mudança possivelmente incompatível: adicionar quaisquer itens inerentes](#impl-item-new)
    * Genéricos
        * [Major: restringir limites genéricos (*generic bounds*)](#generic-bounds-tighten)
        * [Minor: afrouxar limites genéricos (*generic bounds*)](#generic-bounds-loosen)
        * [Minor: adicionar parâmetros de tipo com valor padrão](#generic-new-default)
        * [Minor: generalizar um tipo para usar genéricos (com tipos idênticos)](#generic-generalize-identical)
        * [Major: generalizar um tipo para usar genéricos (com tipos possivelmente diferentes)](#generic-generalize-different)
        * [Minor: alterar um tipo genérico para um tipo mais genérico](#generic-more-generic)
        * [Major: capturar mais parâmetros genéricos em RPIT](#generic-rpit-capture)
    * Funções
        * [Major: adicionar/remover parâmetros de função](#fn-change-arity)
        * [Possivelmente incompatível: introduzir um novo parâmetro de tipo em função](#fn-generic-new)
        * [Minor: generalizar uma função para usar genéricos (suportando o tipo original)](#fn-generalize-compatible)
        * [Major: generalizar uma função para usar genéricos com incompatibilidade de tipos](#fn-generalize-mismatch)
        * [Minor: tornar segura uma função `unsafe`](#fn-unsafe-safe)
    * Atributos
        * [Major: mudar do suporte a `no_std` para exigir `std`](#attr-no-std-to-std)
        * [Major: adicionar `non_exhaustive` a um *enum*, uma variante ou uma *struct* existente sem campos privados](#attr-adding-non-exhaustive)
* Compatibilidade de ferramentas e ambiente
    * [Possivelmente incompatível: alterar a versão mínima exigida do Rust](#env-new-rust)
    * [Possivelmente incompatível: alterar os requisitos de plataforma e ambiente](#env-change-requirements)
    * [Minor: introduzir novos *lints*](#new-lints)
    * Cargo
        * [Minor: adicionar uma nova *feature* do Cargo](#cargo-feature-add)
        * [Major: remover uma *feature* do Cargo](#cargo-feature-remove)
        * [Major: remover uma *feature* de uma lista de *features* se isso alterar funcionalidades ou itens públicos](#cargo-feature-remove-another)
        * [Possivelmente incompatível: remover uma dependência opcional](#cargo-remove-opt-dep)
        * [Minor: alterar *features* de dependências](#cargo-change-dep-feature)
        * [Minor: adicionar dependências](#cargo-dep-add)
* [Compatibilidade de aplicações](#application-compatibility)

<a id="api-compatibility"></a>
## Compatibilidade de API

Todos os exemplos abaixo contêm três partes: o código original, o código
após ter sido modificado e um exemplo de uso do código que poderia aparecer
em outro projeto. Em uma mudança *minor*, o exemplo de uso deve compilar com sucesso
tanto com a versão anterior quanto com a versão posterior.

### Major: renomear/mover/remover quaisquer itens públicos {#item-remove}

A ausência de um [item][items] exposto publicamente fará com que quaisquer usos desse item
falhem ao compilar.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub fn foo() {}

///////////////////////////////////////////////////////////
// Depois
// ... o item foi removido

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
fn main() {
    updated_crate::foo(); // Erro: não é possível encontrar a função `foo`
}
```

Isso inclui adicionar qualquer tipo de [atributo `cfg`][`cfg` attribute] que possa alterar quais
itens ou comportamentos estão disponíveis com base na [compilação condicional][conditional compilation].

Estratégias de mitigação:
* Marque os itens a serem removidos como [obsoletos][deprecated] e remova-os em uma data
  posterior em um lançamento incompatível com SemVer.
* Marque os itens renomeados como [obsoletos][deprecated] e use um item [`pub use`] para reexportar
  para o nome antigo.

### Minor: adicionar novos itens públicos {#item-new}

Adicionar novos [itens][items] públicos é uma mudança *minor*.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
// ... ausência do item

///////////////////////////////////////////////////////////
// Depois
pub fn foo() {}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
// `foo` não é usado, pois não existia anteriormente.
```

Observe que, em alguns casos raros, isso pode ser uma **mudança incompatível (*breaking change*)** devido a
importações *glob*. Por exemplo, se você adicionar uma nova *trait*, e um projeto tiver usado uma importação *glob*
que traz essa *trait* para o escopo, e a nova *trait* introduzir um
item associado que entre em conflito com quaisquer tipos nos quais ela esteja implementada, isso pode
causar um erro em tempo de compilação devido à ambiguidade. Exemplo:

```rust,ignore
// Exemplo de mudança incompatível

///////////////////////////////////////////////////////////
// Antes
// ... ausência da trait

///////////////////////////////////////////////////////////
// Depois
pub trait NewTrait {
    fn foo(&self) {}
}

impl NewTrait for i32 {}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::*;

pub trait LocalTrait {
    fn foo(&self) {}
}

impl LocalTrait for i32 {}

fn main() {
    123i32.foo(); // Erro: múltiplos itens aplicáveis no escopo
}
```

Isso não é considerado uma mudança *major* porque, convencionalmente, importações *glob* são
um risco conhecido de compatibilidade futura. Importações *glob* de itens de *crates*
externos devem ser evitadas.

### Major: Alterar o alinhamento, o layout ou o tamanho de um tipo bem definido {#type-layout}

É uma mudança incompatível (*breaking change*) alterar o alinhamento, o layout ou o tamanho de um tipo que era anteriormente bem definido.

Em geral, tipos que usam [a representação padrão][the default representation] não possuem um alinhamento, um layout ou um tamanho bem definidos.
O compilador é livre para alterar o alinhamento, o layout ou o tamanho, portanto o código não deve fazer suposições sobre isso.

> **Nota:**
> Pode ser possível que *crates* externos quebrem se fizerem suposições sobre o alinhamento, o layout ou o tamanho de um tipo mesmo que ele não seja bem definido.
> Isso não é considerado uma mudança incompatível (*breaking change*) de SemVer, uma vez que essas suposições não devem ser feitas.

Alguns exemplos de mudanças que não são uma mudança incompatível (*breaking change*) são (supondo que nenhuma outra regra deste guia seja violada):

* Adicionar, remover, reordenar ou alterar campos de uma *struct*, *union* ou *enum* de representação padrão de modo que a mudança siga as outras regras deste guia (por exemplo, usar `non_exhaustive` para permitir essas mudanças, ou alterações em campos privados que já são privados).
  Veja [struct-add-private-field-when-public](#struct-add-private-field-when-public), [struct-add-public-field-when-no-private](#struct-add-public-field-when-no-private), [struct-private-fields-with-private](#struct-private-fields-with-private), [enum-fields-new](#enum-fields-new).
* Adicionar variantes a um *enum* de representação padrão, se o *enum* usar `non_exhaustive`.
  Isso pode alterar o alinhamento ou o tamanho da enumeração, mas eles não são bem definidos.
  Veja [enum-variant-new](#enum-variant-new).
* Adicionar, remover, reordenar ou alterar campos privados de uma *struct*, *union* ou *enum* `repr(C)`, seguindo as outras regras deste guia (por exemplo, usar `non_exhaustive`, ou adicionar campos privados quando outros campos privados já existem).
  Veja [repr-c-private-change](#repr-c-private-change).
* Adicionar variantes a um *enum* `repr(C)`, se o *enum* usar `non_exhaustive`.
  Veja [repr-c-enum-variant-new](#repr-c-enum-variant-new).
* Adicionar `repr(C)` a uma *struct*, *union* ou *enum* de representação padrão.
  Veja [repr-c-add](#repr-c-add).
* Adicionar [representação primitiva][primitive representation] `repr(<int>)` a um *enum*.
  Veja [repr-int-enum-add](#repr-int-enum-add).
* Adicionar `repr(transparent)` a uma *struct* ou um *enum* de representação padrão.
  Veja [repr-transparent-add](#repr-transparent-add).

Pode-se dizer que tipos que usam o [atributo `repr`][`repr` attribute] possuem um alinhamento e um layout definidos de alguma maneira sobre a qual o código pode fazer suposições que podem quebrar como resultado da alteração desse tipo.

Em alguns casos, tipos com um atributo `repr` podem não ter um alinhamento, um layout ou um tamanho bem definidos.
Nesses casos, pode ser seguro fazer alterações nos tipos, embora seja necessário ter cuidado.
Por exemplo, tipos com campos privados que não documentam de outra forma suas garantias de alinhamento, layout ou tamanho não podem ser tomados como base por *crates* externos, já que a API pública não define completamente o alinhamento, o layout ou o tamanho do tipo.

Um exemplo comum em que um tipo com campos *privados* é bem definido é um tipo com um único campo privado de tipo genérico, usando `repr(transparent)`,
e o texto da documentação discute que ele é transparente para o tipo genérico.
Por exemplo, veja [`UnsafeCell`].

Alguns exemplos de mudanças incompatíveis (*breaking changes*) são:

* Adicionar `repr(packed)` a uma *struct* ou *union*.
  Veja [repr-packed-add](#repr-packed-add).
* Adicionar `repr(align)` a uma *struct*, *union* ou *enum*.
  Veja [repr-align-add](#repr-align-add).
* Remover `repr(packed)` de uma *struct* ou *union*.
  Veja [repr-packed-remove](#repr-packed-remove).
* Alterar o valor N de `repr(packed(N))` se isso alterar o alinhamento ou o layout.
  Veja [repr-packed-n-change](#repr-packed-n-change).
* Alterar o valor N de `repr(align(N))` se isso alterar o alinhamento.
  Veja [repr-align-n-change](#repr-align-n-change).
* Remover `repr(align)` de uma *struct*, *union* ou *enum*.
  Veja [repr-align-remove](#repr-align-remove).
* Alterar a ordem dos campos públicos de um tipo `repr(C)`.
  Veja [repr-c-shuffle](#repr-c-shuffle).
* Remover `repr(C)` de uma *struct*, *union* ou *enum*.
  Veja [repr-c-remove](#repr-c-remove).
* Remover `repr(<int>)` de um *enum*.
  Veja [repr-int-enum-remove](#repr-int-enum-remove).
* Alterar a representação primitiva de um *enum* `repr(<int>)`.
  Veja [repr-int-enum-change](#repr-int-enum-change).
* Remover `repr(transparent)` de uma *struct* ou um *enum*.
  Veja [repr-transparent-remove](#repr-transparent-remove).

[the default representation]: https://doc.rust-lang.org/reference/type-layout.html#the-default-representation
[primitive representation]: https://doc.rust-lang.org/reference/type-layout.html#primitive-representations
[`repr` attribute]: https://doc.rust-lang.org/reference/type-layout.html#representations
[`std::mem::transmute`]: https://doc.rust-lang.org/std/mem/fn.transmute.html
[`UnsafeCell`]: https://doc.rust-lang.org/std/cell/struct.UnsafeCell.html#memory-layout

#### Minor: `repr(C)` adicionar, remover ou alterar um campo privado {#repr-c-private-change}

Geralmente é seguro adicionar, remover ou alterar um campo privado de uma *struct*, *union* ou *enum* `repr(C)`, supondo que siga as outras diretrizes deste guia (veja [struct-add-private-field-when-public](#struct-add-private-field-when-public), [struct-add-public-field-when-no-private](#struct-add-public-field-when-no-private), [struct-private-fields-with-private](#struct-private-fields-with-private), [enum-fields-new](#enum-fields-new)).

Por exemplo, adicionar campos privados só pode ser feito se já houver outros campos privados, ou se for `non_exhaustive`.
Campos públicos podem ser adicionados se houver campos privados, ou se for `non_exhaustive`, e a adição não alterar o layout dos outros campos.

No entanto, isso pode alterar o tamanho e o alinhamento do tipo.
Deve-se ter cuidado caso o tamanho ou o alinhamento mudem.
O código não deve fazer suposições sobre o tamanho ou o alinhamento de tipos com campos privados ou `non_exhaustive`, a menos que possuam um tamanho ou alinhamento documentado.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
#[derive(Default)]
#[repr(C)]
pub struct Example {
    pub f1: i32,
    f2: i32, // um campo privado
}

///////////////////////////////////////////////////////////
// Depois
#[derive(Default)]
#[repr(C)]
pub struct Example {
    pub f1: i32,
    f2: i32,
    f3: i32, // um novo campo
}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
fn main() {
    // NOTA: Usuários não devem fazer suposições sobre o tamanho ou o alinhamento,
    // pois eles não são documentados.
    let f = updated_crate::Example::default();
}
```

#### Minor: `repr(C)` adicionar variante de *enum* {#repr-c-enum-variant-new}

Geralmente é seguro adicionar variantes a um *enum* `repr(C)` se o *enum* usar `non_exhaustive`.
Veja [enum-variant-new](#enum-variant-new) para mais discussão.

Observe que isso pode ser uma mudança incompatível (*breaking change*) porque altera o tamanho e o alinhamento do tipo.
Veja [repr-c-private-change](#repr-c-private-change) para preocupações semelhantes.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
#[repr(C)]
#[non_exhaustive]
pub enum Example {
    Variant1 { f1: i16 },
    Variant2 { f1: i32 },
}

///////////////////////////////////////////////////////////
// Depois
#[repr(C)]
#[non_exhaustive]
pub enum Example {
    Variant1 { f1: i16 },
    Variant2 { f1: i32 },
    Variant3 { f1: i64 }, // adicionado
}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
fn main() {
    // NOTA: Usuários não devem fazer suposições sobre o tamanho ou o alinhamento,
    // pois eles não são especificados. Por exemplo, isso aumentou o tamanho de 8
    // para 16 bytes.
    let f = updated_crate::Example::Variant2 { f1: 123 };
}
```

#### Minor: Adicionar `repr(C)` a uma representação padrão {#repr-c-add}

É seguro adicionar `repr(C)` a uma *struct*, *union* ou *enum* com [a representação padrão][the default representation].
Isso é seguro porque os usuários não devem fazer suposições sobre o alinhamento, o layout ou o tamanho de tipos com a representação padrão.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
pub struct Example {
    pub f1: i32,
    pub f2: i16,
}

///////////////////////////////////////////////////////////
// Depois
#[repr(C)] // adicionado
pub struct Example {
    pub f1: i32,
    pub f2: i16,
}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
fn main() {
    let f = updated_crate::Example { f1: 123, f2: 456 };
}
```

#### Minor: Adicionar `repr(<int>)` a um *enum* {#repr-int-enum-add}

É seguro adicionar [representação primitiva][primitive representation] `repr(<int>)` a um *enum* com [a representação padrão][the default representation].
Isso é seguro porque os usuários não devem fazer suposições sobre o alinhamento, o layout ou o tamanho de um *enum* com a representação padrão.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
pub enum E {
    Variant1,
    Variant2(i32),
    Variant3 { f1: f64 },
}

///////////////////////////////////////////////////////////
// Depois
#[repr(i32)] // adicionado
pub enum E {
    Variant1,
    Variant2(i32),
    Variant3 { f1: f64 },
}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
fn main() {
    let x = updated_crate::E::Variant3 { f1: 1.23 };
}
```

#### Minor: Adicionar `repr(transparent)` a uma *struct* ou um *enum* com representação padrão {#repr-transparent-add}

É seguro adicionar `repr(transparent)` a uma *struct* ou um *enum* com [a representação padrão][the default representation].
Isso é seguro porque os usuários não devem fazer suposições sobre o alinhamento, o layout ou o tamanho de uma *struct* ou de um *enum* com a representação padrão.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
#[derive(Default)]
pub struct Example<T>(T);

///////////////////////////////////////////////////////////
// Depois
#[derive(Default)]
#[repr(transparent)] // adicionado
pub struct Example<T>(T);

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
fn main() {
    let x = updated_crate::Example::<i32>::default();
}
```

#### Major: Adicionar `repr(packed)` a uma *struct* ou *union* {#repr-packed-add}

É uma mudança incompatível (*breaking change*) adicionar `repr(packed)` a uma *struct* ou *union*.
Tornar um tipo `repr(packed)` realiza alterações que podem quebrar código, como tornar inválido obter uma referência para um campo ou causar truncamento de capturas disjuntas em *closures*.

<!-- TODO: If all fields are private, should this be safe to do? -->

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub struct Example {
    pub f1: u8,
    pub f2: u16,
}

///////////////////////////////////////////////////////////
// Depois
#[repr(packed)] // adicionado
pub struct Example {
    pub f1: u8,
    pub f2: u16,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
fn main() {
    let f = updated_crate::Example { f1: 1, f2: 2 };
    let x = &f.f2; // Erro: error[E0793]: referência ao campo de struct empacotada está desalinhada
}
```

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub struct Example(pub i32, pub i32);

///////////////////////////////////////////////////////////
// Depois
#[repr(packed)]
pub struct Example(pub i32, pub i32);

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
fn main() {
    let mut f = updated_crate::Example(123, 456);
    let c = || {
        // Sem repr(packed), a closure captura precisamente `&f.0`.
        // Com repr(packed), a closure captura `&f` para evitar comportamento indefinido.
        let a = f.0;
    };
    f.1 = 789; // Erro: não é possível atribuir a `f.1` porque ele está emprestado
    c();
}
```

#### Major: Adicionar `repr(align)` a uma *struct*, *union* ou *enum* {#repr-align-add}

É uma mudança incompatível (*breaking change*) adicionar `repr(align)` a uma *struct*, *union* ou *enum*.
Elevar o alinhamento de um tipo acima de `N` de um tipo `repr(packed(N))` que o contenha
tornaria as referências a esse campo desalinhadas, o que não é permitido.

<!-- TODO: This seems like it should be extraordinarily rare. Should there be any exceptions carved out for this? -->

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub struct Aligned {
    pub a: i32,
}

///////////////////////////////////////////////////////////
// Depois
#[repr(align(8))] // adicionado
pub struct Aligned {
    pub a: i32,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Aligned;

#[repr(packed(4))]
pub struct Packed {
    f1: Aligned,
}

fn main() {
    let p = Packed {
        f1: Aligned { a: 123 },
    };
    let f1 = &p.f1; // Erro: referência ao campo de struct empacotada está desalinhada
}
```

#### Major: Remover `repr(packed)` de uma *struct* ou *union* {#repr-packed-remove}

É uma mudança incompatível (*breaking change*) remover `repr(packed)` de uma *struct* ou *union*.
Isso pode alterar o alinhamento ou o layout nos quais *crates* externos estão confiando.

Se houver quaisquer campos públicos, remover `repr(packed)` pode alterar a forma como capturas disjuntas de *closures* funcionam.
Em alguns casos, isso pode fazer com que o código quebre, de forma semelhante aos casos descritos no [guia de edição][edition-closures].

[edition-closures]: https://doc.rust-lang.org/edition-guide/rust-2021/disjoint-capture-in-closures.html

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#[repr(C, packed)]
pub struct Packed {
    pub a: u8,
    pub b: u16,
}

///////////////////////////////////////////////////////////
// Depois
#[repr(C)] // packed removido
pub struct Packed {
    pub a: u8,
    pub b: u16,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Packed;

fn main() {
    let p = Packed { a: 1, b: 2 };
    // Alguma suposição sobre o tamanho do tipo.
    // Sem `packed`, isso falha pois o tamanho é 4.
    const _: () = assert!(std::mem::size_of::<Packed>() == 3); // Erro: asserção falhou
}
```

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#[repr(C, packed)]
pub struct Packed {
    pub a: *mut i32,
    pub b: i32,
}
unsafe impl Send for Packed {}

///////////////////////////////////////////////////////////
// Depois
#[repr(C)] // packed removido
pub struct Packed {
    pub a: *mut i32,
    pub b: i32,
}
unsafe impl Send for Packed {}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Packed;

fn main() {
    let mut x = 123;

    let p = Packed {
        a: &mut x as *mut i32,
        b: 456,
    };

    // Quando a estrutura era packed, a closure capturava `p`, que é Send.
    // Quando `packed` é removido, isso acaba capturando `p.a`, que não é Send.
    std::thread::spawn(move || unsafe {
        *(p.a) += 1; // Erro: não pode ser enviado entre threads com segurança
    });
}
```

#### Major: Alterar o valor N de `repr(packed(N))` se isso alterar o alinhamento ou layout {#repr-packed-n-change}

É uma mudança incompatível (*breaking change*) alterar o valor de N de `repr(packed(N))` se isso alterar o alinhamento ou o layout.
Isso pode alterar o alinhamento ou o layout nos quais *crates* externos estão confiando.

Se o valor `N` for reduzido abaixo do alinhamento de um campo público, isso quebrará qualquer código que tente obter uma referência para esse campo.

Observe que algumas alterações em `N` podem não alterar o alinhamento ou o layout, por exemplo, aumentá-lo quando o valor atual já é igual ao alinhamento natural do tipo.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#[repr(packed(4))]
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// Depois
#[repr(packed(2))] // alterado para 2
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Packed;

fn main() {
    let p = Packed { a: 1, b: 2 };
    let x = &p.b; // Erro: error[E0793]: referência ao campo de struct empacotada está desalinhada
}
```

#### Major: Alterar o valor N de `repr(align(N))` se isso alterar o alinhamento {#repr-align-n-change}

É uma mudança incompatível (*breaking change*) alterar o valor `N` de `repr(align(N))` se isso alterar o alinhamento.
Isso pode alterar o alinhamento no qual *crates* externos estão confiando.

Essa alteração deve ser segura de fazer se o tipo não for bem definido, conforme discutido em [layout de tipos](#type-layout) (como possuir quaisquer campos privados e ter um alinhamento ou layout não documentado).

Observe que algumas alterações em `N` podem não alterar o alinhamento ou o layout, por exemplo, diminuí-lo quando o valor atual já é igual ou menor que o alinhamento natural do tipo.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#[repr(align(8))]
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// Depois
#[repr(align(4))] // alterado para 4
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Packed;

fn main() {
    let p = Packed { a: 1, b: 2 };
    // Alguma suposição sobre o tamanho do tipo.
    // O alinhamento mudou de 8 para 4.
    const _: () = assert!(std::mem::align_of::<Packed>() == 8); // Erro: asserção falhou
}
```

#### Major: Remover `repr(align)` de uma *struct*, *union* ou *enum* {#repr-align-remove}

É uma mudança incompatível (*breaking change*) remover `repr(align)` de uma *struct*, *union* ou *enum*, se o seu layout era bem definido.
Isso pode alterar o alinhamento ou o layout nos quais *crates* externos estão confiando.

Essa alteração deve ser segura de fazer se o tipo não for bem definido, conforme discutido em [layout de tipos](#type-layout) (como possuir quaisquer campos privados e ter um alinhamento não documentado).

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#[repr(C, align(8))]
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// Depois
#[repr(C)] // align removido
pub struct Packed {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Packed;

fn main() {
    let p = Packed { a: 1, b: 2 };
    // Alguma suposição sobre o tamanho do tipo.
    // O alinhamento mudou de 8 para 4.
    const _: () = assert!(std::mem::align_of::<Packed>() == 8); // Erro: asserção falhou
}
```

#### Major: Alterar a ordem dos campos públicos de um tipo `repr(C)` {#repr-c-shuffle}

É uma mudança incompatível (*breaking change*) alterar a ordem dos campos públicos de um tipo `repr(C)`.
*Crates* externos podem estar confiando na ordenação específica dos campos.

```rust,ignore,run-fail
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#[repr(C)]
pub struct SpecificLayout {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// Depois
#[repr(C)]
pub struct SpecificLayout {
    pub b: u32, // ordem alterada
    pub a: u8,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::SpecificLayout;

unsafe extern "C" {
    // Esta função em C assume um layout específico definido em um cabeçalho C.
    fn c_fn_get_b(x: &SpecificLayout) -> u32;
}

fn main() {
    let p = SpecificLayout { a: 1, b: 2 };
    unsafe { assert_eq!(c_fn_get_b(&p), 2) } // Erro: valor não é igual a 2
}

# mod cdep {
#     // Isso simula o que normalmente seria algo incluído a partir de um script de build.
#     // Essa definição estaria em um cabeçalho C.
#     #[repr(C)]
#     pub struct SpecificLayout {
#         pub a: u8,
#         pub b: u32,
#     }
#
#     #[no_mangle]
#     pub fn c_fn_get_b(x: &SpecificLayout) -> u32 {
#         x.b
#     }
# }
```

#### Major: Remover `repr(C)` de uma *struct*, *union* ou *enum* {#repr-c-remove}

É uma mudança incompatível (*breaking change*) remover `repr(C)` de uma *struct*, *union* ou *enum*.
*Crates* externos podem estar confiando no layout específico do tipo.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#[repr(C)]
pub struct SpecificLayout {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// Depois
// repr(C) removido
pub struct SpecificLayout {
    pub a: u8,
    pub b: u32,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::SpecificLayout;

unsafe extern "C" {
    // Esta função em C assume um layout específico definido em um cabeçalho C.
    fn c_fn_get_b(x: &SpecificLayout) -> u32; // Erro: não é seguro para FFI
}

fn main() {
    let p = SpecificLayout { a: 1, b: 2 };
    unsafe { assert_eq!(c_fn_get_b(&p), 2) }
}

# mod cdep {
#     // Isso simula o que normalmente seria algo incluído a partir de um script de build.
#     // Essa definição estaria em um cabeçalho C.
#     #[repr(C)]
#     pub struct SpecificLayout {
#         pub a: u8,
#         pub b: u32,
#     }
#
#     #[no_mangle]
#     pub fn c_fn_get_b(x: &SpecificLayout) -> u32 {
#         x.b
#     }
# }
```

#### Major: Remover `repr(<int>)` de um *enum* {#repr-int-enum-remove}

É uma mudança incompatível (*breaking change*) remover `repr(<int>)` de um *enum*.
*Crates* externos podem estar assumindo que o discriminante tem um tamanho específico.
Por exemplo, [`std::mem::transmute`] de um *enum* pode falhar.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#[repr(u16)]
pub enum Example {
    Variant1,
    Variant2,
    Variant3,
}

///////////////////////////////////////////////////////////
// Depois
// repr(u16) removido
pub enum Example {
    Variant1,
    Variant2,
    Variant3,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.

fn main() {
    let e = updated_crate::Example::Variant2;
    let i: u16 = unsafe { std::mem::transmute(e) }; // Erro: não é possível fazer transmute entre tipos de tamanhos diferentes
}
```

#### Major: Alterar a representação primitiva de um *enum* `repr(<int>)` {#repr-int-enum-change}

É uma mudança incompatível (*breaking change*) alterar a representação primitiva de um *enum* `repr(<int>)`.
*Crates* externos podem estar assumindo que o discriminante tem um tamanho específico.
Por exemplo, [`std::mem::transmute`] de um *enum* pode falhar.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#[repr(u16)]
pub enum Example {
    Variant1,
    Variant2,
    Variant3,
}

///////////////////////////////////////////////////////////
// Depois
#[repr(u8)] // tamanho da repr alterado
pub enum Example {
    Variant1,
    Variant2,
    Variant3,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.

fn main() {
    let e = updated_crate::Example::Variant2;
    let i: u16 = unsafe { std::mem::transmute(e) }; // Erro: não é possível fazer transmute entre tipos de tamanhos diferentes
}
```

#### Major: Remover `repr(transparent)` de uma *struct* ou um *enum* {#repr-transparent-remove}

É uma mudança incompatível (*breaking change*) remover `repr(transparent)` de uma *struct* ou um *enum*.
*Crates* externos podem estar confiando que o tipo possui o alinhamento, o layout ou o tamanho do campo transparente.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#[repr(transparent)]
pub struct Transparent<T>(T);

///////////////////////////////////////////////////////////
// Depois
// repr removido
pub struct Transparent<T>(T);

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
#![deny(improper_ctypes)]
use updated_crate::Transparent;

unsafe extern "C" {
    fn c_fn() -> Transparent<f64>; // Erro: não é seguro para FFI
}

fn main() {}
```

### Major: adicionar um campo privado em uma *struct* quando todos os campos atuais são públicos {#struct-add-private-field-when-public}

Quando um campo privado é adicionado a uma *struct* que anteriormente tinha todos os campos públicos,
isso quebrará qualquer código que tente construí-la com um [literal de *struct*][struct literal].

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub struct Foo {
    pub f1: i32,
}

///////////////////////////////////////////////////////////
// Depois
pub struct Foo {
    pub f1: i32,
    f2: i32,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
fn main() {
    let x = updated_crate::Foo { f1: 123 }; // Erro: não é possível construir `Foo`
}
```

Estratégias de mitigação:
* Não adicione novos campos a *structs* com todos os campos públicos.
* Marque *structs* como [`#[non_exhaustive]`][non_exhaustive] ao introduzir
  uma *struct* pela primeira vez para impedir que os usuários utilizem a sintaxe literal de *struct* e, em vez disso,
  forneça um método construtor e/ou uma implementação de [Default].

### Major: adicionar um campo público quando não existe nenhum campo privado {#struct-add-public-field-when-no-private}

Quando um campo público é adicionado a uma *struct* que tem todos os campos públicos, isso
quebrará qualquer código que tente construí-la com um [literal de *struct*][struct literal].

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub struct Foo {
    pub f1: i32,
}

///////////////////////////////////////////////////////////
// Depois
pub struct Foo {
    pub f1: i32,
    pub f2: i32,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
fn main() {
    let x = updated_crate::Foo { f1: 123 }; // Erro: campo `f2` ausente
}
```

Estratégias de mitigação:
* Não adicione novos campos a *structs* com todos os campos públicos.
* Marque *structs* como [`#[non_exhaustive]`][non_exhaustive] ao introduzir
  uma *struct* pela primeira vez para impedir que os usuários utilizem a sintaxe literal de *struct* e, em vez disso,
  forneça um método construtor e/ou uma implementação de [Default].

### Minor: adicionar ou remover campos privados quando pelo menos um já existe {#struct-private-fields-with-private}

É seguro adicionar ou remover campos privados de uma *struct* quando a *struct*
já possui pelo menos um campo privado.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
#[derive(Default)]
pub struct Foo {
    f1: i32,
}

///////////////////////////////////////////////////////////
// Depois
#[derive(Default)]
pub struct Foo {
    f2: f64,
}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
fn main() {
    // Não é possível acessar campos privados.
    let x = updated_crate::Foo::default();
}
```

Isso é seguro porque o código existente não pode usar um [literal de *struct*][struct literal] para construí-la,
nem fazer correspondência exaustiva (*exhaustive match*) com seu conteúdo.

Observe que, para *tuple structs*, essa é uma **mudança *major*** se a tupla contiver
campos públicos e a adição ou remoção de um campo privado alterar o
índice de qualquer campo público.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#[derive(Default)]
pub struct Foo(pub i32, i32);

///////////////////////////////////////////////////////////
// Depois
#[derive(Default)]
pub struct Foo(f64, pub i32, i32);

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
fn main() {
    let x = updated_crate::Foo::default();
    let y = x.0; // Erro: é privado
}
```

### Minor: passar de uma *tuple struct* com todos os campos privados (com pelo menos um campo) para uma *struct* normal, ou vice-versa {#struct-tuple-normal-with-private}

Alterar uma *tuple struct* para uma *struct* normal (ou vice-versa) é seguro se todos
os campos forem privados.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
#[derive(Default)]
pub struct Foo(i32);

///////////////////////////////////////////////////////////
// Depois
#[derive(Default)]
pub struct Foo {
    f1: i32,
}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
fn main() {
    // Não é possível acessar campos privados.
    let x = updated_crate::Foo::default();
}
```

Isso é seguro porque o código existente não pode usar um [literal de *struct*][struct literal] para construí-la,
nem fazer correspondência com seu conteúdo.

### Major: adicionar novas variantes de *enum* (sem `non_exhaustive`) {#enum-variant-new}

É uma mudança incompatível (*breaking change*) adicionar uma nova variante de *enum* se o *enum* não usar o
atributo [`#[non_exhaustive]`][non_exhaustive].

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub enum E {
    Variant1,
}

///////////////////////////////////////////////////////////
// Depois
pub enum E {
    Variant1,
    Variant2,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
fn main() {
    use updated_crate::E;
    let x = E::Variant1;
    match x { // Erro: `E::Variant2` não coberto
        E::Variant1 => {}
    }
}
```

Estratégias de mitigação:
* Ao introduzir o *enum*, marque-o como [`#[non_exhaustive]`][non_exhaustive]
  para forçar os usuários a usarem [padrões curinga][wildcard patterns] para capturar novas variantes.

### Major: adicionar novos campos a uma variante de *enum* {#enum-fields-new}

É uma mudança incompatível (*breaking change*) adicionar novos campos a uma variante de *enum*, pois todos
os campos são públicos, e construtores e correspondências de padrões (*matching*) falharão ao compilar.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub enum E {
    Variant1 { f1: i32 },
}

///////////////////////////////////////////////////////////
// Depois
pub enum E {
    Variant1 { f1: i32, f2: i32 },
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
fn main() {
    use updated_crate::E;
    let x = E::Variant1 { f1: 1 }; // Erro: f2 ausente
    match x {
        E::Variant1 { f1 } => {} // Erro: f2 ausente
    }
}
```

Estratégias de mitigação:
* Ao introduzir o *enum*, marque a variante como [`non_exhaustive`][non_exhaustive]
  para que ela não possa ser construída ou correspondida sem curingas.
  ```rust,ignore,skip
  pub enum E {
      #[non_exhaustive]
      Variant1{f1: i32}
  }
  ```
* Ao introduzir o *enum*, use uma *struct* explícita como valor, na qual você pode
  ter controle sobre a visibilidade dos campos.
  ```rust,ignore,skip
  pub struct Foo {
     f1: i32,
     f2: i32,
  }
  pub enum E {
      Variant1(Foo)
  }
  ```

### Major: adicionar um item de *trait* sem implementação padrão {#trait-new-item-no-default}

É uma mudança incompatível (*breaking change*) adicionar um item sem implementação padrão a uma *trait*. Isso
quebrará quaisquer implementadores da *trait*.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub trait Trait {}

///////////////////////////////////////////////////////////
// Depois
pub trait Trait {
    fn foo(&self);
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Trait;
struct Foo;

impl Trait for Foo {}  // Erro: nem todos os itens da trait foram implementados
```

Estratégias de mitigação:
* Sempre forneça uma implementação ou um valor padrão para novos itens
  associados de *trait*.
* Ao introduzir a *trait*, use a técnica de [*sealed trait*][sealed trait] para impedir que
  usuários fora do *crate* implementem a *trait*.

### Major: qualquer alteração nas assinaturas de itens de *trait* {#trait-item-signature}

É uma mudança incompatível (*breaking change*) fazer qualquer alteração na assinatura de um item de *trait*. Isso pode
quebrar implementadores externos da *trait*.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub trait Trait {
    fn f(&self, x: i32) {}
}

///////////////////////////////////////////////////////////
// Depois
pub trait Trait {
    // Para sealed traits ou funções normais, isso seria uma mudança minor
    // porque generalizar com genéricos amplia estritamente os usos possíveis.
    // Mas, neste caso, as implementações da trait devem usar a mesma assinatura.
    fn f<V>(&self, x: V) {}
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Trait;
struct Foo;

impl Trait for Foo {
    fn f(&self, x: i32) {}  // Erro: a declaração da trait possui 1 parâmetro de tipo
}
```

Estratégias de mitigação:
* Introduza novos itens com implementações padrão para cobrir a nova
  funcionalidade em vez de modificar itens existentes.
* Ao introduzir a *trait*, use a técnica de [*sealed trait*][sealed trait] para impedir que
  usuários fora do *crate* implementem a *trait*.

### Possivelmente incompatível: adicionar um item de *trait* com implementação padrão {#trait-new-default-item}

Normalmente é seguro adicionar um item de *trait* com implementação padrão. No entanto, às vezes isso pode
causar um erro de compilação. Por exemplo, isso pode introduzir uma ambiguidade se um
método com o mesmo nome existir em outra *trait*.

```rust,ignore
// Exemplo de mudança incompatível

///////////////////////////////////////////////////////////
// Antes
pub trait Trait {}

///////////////////////////////////////////////////////////
// Depois
pub trait Trait {
    fn foo(&self) {}
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Trait;
struct Foo;

trait LocalTrait {
    fn foo(&self) {}
}

impl Trait for Foo {}
impl LocalTrait for Foo {}

fn main() {
    let x = Foo;
    x.foo(); // Erro: múltiplos itens aplicáveis no escopo
}
```

Observe que essa ambiguidade *não* existe para colisões de nomes em [implementações
inerentes][inherent implementations], pois elas têm prioridade sobre itens de *trait*.

Veja [trait-object-safety](#trait-object-safety) para um caso especial a ser considerado
ao adicionar itens de *trait*.

Estratégias de mitigação:
* Alguns projetos podem considerar essa quebra aceitável, especialmente se o novo
  nome do item dificilmente colidir com algum código existente. Escolha nomes com
  cuidado para ajudar a evitar essas colisões. Além disso, pode ser aceitável
  exigir que usuários *downstream* adicionem [sintaxe de desambiguação][disambiguation syntax] para selecionar a
  função correta ao atualizar a dependência.

### Major: adicionar um item de *trait* que torna a *trait* não *object-safe* {#trait-object-safety}

É uma mudança incompatível (*breaking change*) adicionar um item de *trait* que faz com que a *trait* deixe de ser
[*object-safe*][object safe].

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub trait Trait {}

///////////////////////////////////////////////////////////
// Depois
pub trait Trait {
    // Uma constante associada torna a trait não object-safe.
    const CONST: i32 = 123;
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Trait;
struct Foo;

impl Trait for Foo {}

fn main() {
    let obj: Box<dyn Trait> = Box::new(Foo); // Erro: a trait `updated_crate::Trait` não é compatível com dyn
}
```

É seguro fazer o inverso (tornar uma *trait* não *object-safe* em uma
*object-safe*).

### Major: adicionar um parâmetro de tipo sem um padrão {#trait-new-parameter-no-default}

É uma mudança incompatível (*breaking change*) adicionar um parâmetro de tipo sem um padrão a uma *trait*.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub trait Trait {}

///////////////////////////////////////////////////////////
// Depois
pub trait Trait<T> {}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Trait;
struct Foo;

impl Trait for Foo {}  // Erro: genéricos ausentes
```

Estratégias de mitigação:
* Veja [adicionar um parâmetro de tipo com valor padrão em *trait*](#trait-new-parameter-default).

### Minor: adicionar um parâmetro de tipo com valor padrão em *trait* {#trait-new-parameter-default}

É seguro adicionar um parâmetro de tipo a uma *trait*, desde que ele tenha um valor padrão.
Implementadores externos usarão o padrão sem precisar especificar o
parâmetro.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
pub trait Trait {}

///////////////////////////////////////////////////////////
// Depois
pub trait Trait<T = i32> {}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
use updated_crate::Trait;
struct Foo;

impl Trait for Foo {}
```

### Mudança possivelmente incompatível: adicionar quaisquer itens inerentes {#impl-item-new}

Normalmente, adicionar itens inerentes a uma implementação deve ser seguro porque
itens inerentes têm prioridade sobre itens de *trait*. No entanto, em alguns casos, a
colisão pode causar problemas se o nome for o mesmo de um item de *trait* implementado
com uma assinatura diferente.

```rust,ignore
// Exemplo de mudança incompatível

///////////////////////////////////////////////////////////
// Antes
pub struct Foo;

///////////////////////////////////////////////////////////
// Depois
pub struct Foo;

impl Foo {
    pub fn foo(&self) {}
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Foo;

trait Trait {
    fn foo(&self, x: i32) {}
}

impl Trait for Foo {}

fn main() {
    let x = Foo;
    x.foo(1); // Erro: este método recebe 0 argumentos, mas 1 argumento foi fornecido
}
```

Observe que, se as assinaturas coincidirem, não haverá um erro em tempo de compilação,
mas possivelmente uma mudança silenciosa no comportamento em tempo de execução (porque agora está executando
uma função diferente).

Estratégias de mitigação:
* Alguns projetos podem considerar essa quebra aceitável, especialmente se o novo
  nome do item dificilmente colidir com algum código existente. Escolha nomes com
  cuidado para ajudar a evitar essas colisões. Além disso, pode ser aceitável
  exigir que usuários *downstream* adicionem [sintaxe de desambiguação][disambiguation syntax] para selecionar a
  função correta ao atualizar a dependência.

### Major: restringir limites genéricos (*generic bounds*) {#generic-bounds-tighten}

É uma mudança incompatível (*breaking change*) restringir limites genéricos (*generic bounds*) em um tipo, pois isso pode
quebrar usuários que esperam os limites mais flexíveis.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub struct Foo<A> {
    pub f1: A,
}

///////////////////////////////////////////////////////////
// Depois
pub struct Foo<A: Eq> {
    pub f1: A,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Foo;

fn main() {
    let s = Foo { f1: 1.23 }; // Erro: o trait bound `{float}: Eq` não é satisfeito
}
```

### Minor: afrouxar limites genéricos (*generic bounds*) {#generic-bounds-loosen}

É seguro afrouxar os limites genéricos (*generic bounds*) em um tipo, pois isso apenas amplia o que é
permitido.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
pub struct Foo<A: Clone> {
    pub f1: A,
}

///////////////////////////////////////////////////////////
// Depois
pub struct Foo<A> {
    pub f1: A,
}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
use updated_crate::Foo;

fn main() {
    let s = Foo { f1: 123 };
}
```

### Minor: adicionar parâmetros de tipo com valor padrão {#generic-new-default}

É seguro adicionar um parâmetro de tipo a um tipo, desde que ele tenha um valor padrão. Todas
as referências existentes usarão o padrão sem precisar especificar o
parâmetro.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
#[derive(Default)]
pub struct Foo {}

///////////////////////////////////////////////////////////
// Depois
#[derive(Default)]
pub struct Foo<A = i32> {
    f1: A,
}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
use updated_crate::Foo;

fn main() {
    let s: Foo = Default::default();
}
```

### Minor: generalizar um tipo para usar genéricos (com tipos idênticos) {#generic-generalize-identical}

Um campo de *struct* ou *enum* pode mudar de um tipo concreto para um parâmetro de tipo
genérico, desde que a alteração resulte em um tipo idêntico para todos os
casos de uso existentes. Por exemplo, a seguinte mudança é permitida:

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
pub struct Foo(pub u8);

///////////////////////////////////////////////////////////
// Depois
pub struct Foo<T = u8>(pub T);

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
use updated_crate::Foo;

fn main() {
    let s: Foo = Foo(123);
}
```

porque usos existentes de `Foo` são uma abreviação para `Foo<u8>`, o que resulta no
tipo de campo idêntico.

### Major: generalizar um tipo para usar genéricos (com tipos possivelmente diferentes) {#generic-generalize-different}

Alterar um campo de *struct* ou *enum* de um tipo concreto para um parâmetro de tipo
genérico pode causar quebra se o tipo puder mudar.

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub struct Foo<T = u8>(pub T, pub u8);

///////////////////////////////////////////////////////////
// Depois
pub struct Foo<T = u8>(pub T, pub T);

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::Foo;

fn main() {
    let s: Foo<f32> = Foo(3.14, 123); // Erro: tipos incompatíveis
}
```

### Minor: alterar um tipo genérico para um tipo mais genérico {#generic-more-generic}

É seguro alterar um tipo genérico para outro mais genérico. Por exemplo, o caso a
seguir adiciona um parâmetro genérico que tem como padrão o tipo original, o que
é seguro porque todos os usuários existentes estarão usando o mesmo tipo para ambos
os campos e o parâmetro com valor padrão não precisa ser especificado.

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
pub struct Foo<T>(pub T, pub T);

///////////////////////////////////////////////////////////
// Depois
pub struct Foo<T, U = T>(pub T, pub U);

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
use updated_crate::Foo;

fn main() {
    let s: Foo<f32> = Foo(1.0, 2.0);
}
```

### Major: capturar mais parâmetros genéricos em RPIT {#generic-rpit-capture}

É uma mudança incompatível (*breaking change*) capturar parâmetros genéricos adicionais em um [RPIT] (*impl trait* em posição de retorno).

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub fn f<'a, 'b>(x: &'a str, y: &'b str) -> impl Iterator<Item = char> + use<'a> {
    x.chars()
}

///////////////////////////////////////////////////////////
// Depois
pub fn f<'a, 'b>(x: &'a str, y: &'b str) -> impl Iterator<Item = char> + use<'a, 'b> {
    x.chars().chain(y.chars())
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
fn main() {
    let a = String::new();
    let b = String::new();
    let iter = updated_crate::f(&a, &b);
    drop(b); // Erro: não é possível mover `b` para fora porque ele está emprestado
}
```

Adicionar parâmetros genéricos a um RPIT impõe restrições adicionais sobre como o tipo resultante pode ser usado.

Observe que existem capturas implícitas quando a sintaxe `use<>` não é especificada. Na edição Rust 2021 e em edições anteriores, os parâmetros de *lifetime* só são capturados se aparecerem sintaticamente dentro de um limite (*bound*) na assinatura de tipo do RPIT. A partir do Rust 2024, todos os parâmetros de *lifetime* são capturados incondicionalmente. Isso significa que, a partir do Rust 2024, o padrão é maximamente compatível, exigindo que você seja explícito quando quiser capturar menos, o que é um compromisso de SemVer.

Consulte o [guia da edição][rpit-capture-guide] e a [referência][rpit-reference] para mais informações sobre captura em RPIT.

É uma mudança *minor* capturar menos parâmetros genéricos em um RPIT.

> **Nota:**
> Todos os parâmetros genéricos de tipo e de constante no escopo devem ser capturados implicitamente (sem `+ use<…>` especificado) ou capturados explicitamente (devem ser listados em `+ use<…>`), e, portanto, atualmente não é permitido alterar o que é capturado desses tipos de genéricos.

[RPIT]: https://doc.rust-lang.org/reference/types/impl-trait.html#abstract-return-types
[rpit-capture-guide]: https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html
[rpit-reference]: https://doc.rust-lang.org/reference/types/impl-trait.html#capturing

### Major: adicionar/remover parâmetros de função {#fn-change-arity}

Alterar a aridade de uma função é uma mudança incompatível (*breaking change*).

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub fn foo() {}

///////////////////////////////////////////////////////////
// Depois
pub fn foo(x: i32) {}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
fn main() {
    updated_crate::foo(); // Erro: esta função recebe 1 argumento
}
```

Estratégias de mitigação:
* Introduza uma nova função com a nova assinatura e, possivelmente,
  [torne obsoleta][deprecated] a antiga.
* Introduza funções que recebam uma *struct* como argumento, na qual a *struct* é construída
  com o padrão *builder*. Isso permite que novos campos sejam adicionados à *struct*
  no futuro.

### Possivelmente incompatível: introduzir um novo parâmetro de tipo em função {#fn-generic-new}

Geralmente, adicionar um parâmetro de tipo sem valor padrão é seguro, mas em alguns
casos isso pode ser uma mudança incompatível (*breaking change*):

```rust,ignore
// Exemplo de mudança incompatível

///////////////////////////////////////////////////////////
// Antes
pub fn foo<T>() {}

///////////////////////////////////////////////////////////
// Depois
pub fn foo<T, U>() {}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::foo;

fn main() {
    foo::<u8>(); // Erro: a função recebe 2 argumentos genéricos, mas 1 argumento genérico foi fornecido
}
```

No entanto, essas chamadas explícitas são raras o suficiente (e geralmente podem ser escritas de
outras maneiras) que essa quebra normalmente é aceitável. Deve-se levar em
conta qual é a probabilidade de a função em questão estar sendo chamada com
argumentos de tipo explícitos.

### Minor: generalizar uma função para usar genéricos (suportando o tipo original) {#fn-generalize-compatible}

O tipo de um parâmetro de uma função, ou seu valor de retorno, pode ser
*generalizado* para usar genéricos, inclusive introduzindo um novo parâmetro de tipo,
desde que possa ser instanciado para o tipo original. Por exemplo, as
seguintes alterações são permitidas:

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
pub fn foo(x: u8) -> u8 {
    x
}
pub fn bar<T: Iterator<Item = u8>>(t: T) {}

///////////////////////////////////////////////////////////
// Depois
use std::ops::Add;
pub fn foo<T: Add>(x: T) -> T {
    x
}
pub fn bar<T: IntoIterator<Item = u8>>(t: T) {}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
use updated_crate::{bar, foo};

fn main() {
    foo(1);
    bar(vec![1, 2, 3].into_iter());
}
```

porque todos os usos existentes são instanciações da nova assinatura.

Talvez de forma um pouco surpreendente, a generalização também se aplica a *trait objects*,
dado que toda *trait* implementa a si mesma:

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
pub trait Trait {}
pub fn foo(t: &dyn Trait) {}

///////////////////////////////////////////////////////////
// Depois
pub trait Trait {}
pub fn foo<T: Trait + ?Sized>(t: &T) {}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.
use updated_crate::{foo, Trait};

struct Foo;
impl Trait for Foo {}

fn main() {
    let obj = Foo;
    foo(&obj);
}
```

(O uso de `?Sized` é essencial; caso contrário, não seria possível recuperar a assinatura
original.)

Introduzir genéricos dessa maneira pode potencialmente criar falhas de inferência
de tipos. Elas geralmente são raras e podem ser uma quebra aceitável para alguns
projetos, pois isso pode ser corrigido com anotações de tipo adicionais.

```rust,ignore
// Exemplo de mudança incompatível

///////////////////////////////////////////////////////////
// Antes
pub fn foo() -> i32 {
    0
}

///////////////////////////////////////////////////////////
// Depois
pub fn foo<T: Default>() -> T {
    Default::default()
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::foo;

fn main() {
    let x = foo(); // Erro: anotações de tipo necessárias
}
```

### Major: generalizar uma função para usar genéricos com incompatibilidade de tipos {#fn-generalize-mismatch}

É uma mudança incompatível (*breaking change*) alterar o parâmetro ou o tipo de retorno de uma função se o
tipo genérico restringir ou alterar os tipos anteriormente permitidos. Por exemplo,
o código a seguir adiciona uma restrição genérica que pode não ser satisfeita por código
existente:

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub fn foo(x: Vec<u8>) {}

///////////////////////////////////////////////////////////
// Depois
pub fn foo<T: Copy + IntoIterator<Item = u8>>(x: T) {}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::foo;

fn main() {
    foo(vec![1, 2, 3]); // Erro: `Copy` não está implementado para `Vec<u8>`
}
```

### Minor: tornar segura uma função `unsafe` {#fn-unsafe-safe}

Uma função anteriormente `unsafe` pode ser tornada segura sem quebrar código.

Observe, no entanto, que isso pode fazer com que o *lint* [`unused_unsafe`][unused_unsafe] seja
disparado, como no exemplo abaixo, o que fará com que *crates* locais que tenham
especificado `#![deny(warnings)]` parem de compilar. De acordo com [introduzir novos
*lints*](#new-lints), é permitido que atualizações introduzam novos avisos.

Ir na direção oposta (tornar `unsafe` uma função segura) é uma mudança incompatível (*breaking change*).

```rust,ignore
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
pub unsafe fn foo() {}

///////////////////////////////////////////////////////////
// Depois
pub fn foo() {}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que disparará um lint.
use updated_crate::foo;

unsafe fn bar(f: unsafe fn()) {
    f()
}

fn main() {
    unsafe { foo() }; // O lint `unused_unsafe` será disparado aqui
    unsafe { bar(foo) };
}
```

Tornar segura uma função associada ou um método anteriormente `unsafe` em *structs* / *enums*
também é uma mudança *minor*, embora o mesmo não seja verdadeiro para função
associada em *traits* (veja [qualquer alteração nas assinaturas de itens de *trait*](#trait-item-signature)).

### Major: mudar do suporte a `no_std` para exigir `std` {#attr-no-std-to-std}

Se sua biblioteca suporta especificamente um ambiente [`no_std`], é uma
mudança incompatível (*breaking change*) publicar um novo lançamento que exija `std`.

```rust,ignore,skip
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
#![no_std]
pub fn foo() {}

///////////////////////////////////////////////////////////
// Depois
pub fn foo() {
    std::time::SystemTime::now();
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
// Isso falhará ao vincular (link) para alvos no_std porque eles não possuem um crate `std`.
#![no_std]
use updated_crate::foo;

fn example() {
    foo();
}
```

Estratégias de mitigação:
* Uma prática idiomática comum para evitar isso é incluir uma [*feature* do Cargo][Cargo feature] `std` que
  habilita opcionalmente o suporte a `std` e, quando a *feature* está desativada, a biblioteca
  pode ser usada em um ambiente `no_std`.

### Major: adicionar `non_exhaustive` a um *enum*, uma variante ou uma *struct* existente sem campos privados {#attr-adding-non-exhaustive}

Tornar itens [`#[non_exhaustive]`][non_exhaustive] altera a forma como eles podem
ser usados fora do *crate* onde são definidos:

- *Structs* e variantes de *enum* não exaustivas não podem ser construídas
  usando sintaxe de [literal de *struct*][struct literal], incluindo [sintaxe de atualização funcional][functional update syntax].
- A correspondência de padrões (*pattern matching*) em *structs* não exaustivas exige `..` e
  a correspondência em *enums* não conta para a exaustividade.
- Converter variantes de *enum* para seu discriminante com `as` não é permitido.

*Structs* com campos privados não podem ser construídas usando sintaxe de [literal de *struct*][struct literal],
independentemente de [`#[non_exhaustive]`][non_exhaustive] ser usado ou não.
Adicionar [`#[non_exhaustive]`][non_exhaustive] a uma *struct* assim não é
uma mudança incompatível (*breaking change*).

```rust,ignore
// MUDANÇA MAJOR

///////////////////////////////////////////////////////////
// Antes
pub struct Foo {
    pub bar: usize,
}

pub enum Bar {
    X,
    Y(usize),
    Z { a: usize },
}

pub enum Quux {
    Var,
}

///////////////////////////////////////////////////////////
// Depois
#[non_exhaustive]
pub struct Foo {
    pub bar: usize,
}

pub enum Bar {
    #[non_exhaustive]
    X,

    #[non_exhaustive]
    Y(usize),

    #[non_exhaustive]
    Z { a: usize },
}

#[non_exhaustive]
pub enum Quux {
    Var,
}

///////////////////////////////////////////////////////////
// Exemplo de uso que irá quebrar.
use updated_crate::{Bar, Foo, Quux};

fn main() {
    let foo = Foo { bar: 0 }; // Erro: não é possível criar struct não exaustiva usando expressão de struct

    let bar_x = Bar::X; // Erro: variante unitária `X` é privada
    let bar_y = Bar::Y(0); // Erro: variante de tupla `Y` é privada
    let bar_z = Bar::Z { a: 0 }; // Erro: não é possível criar variante não exaustiva usando expressão de struct

    let q = Quux::Var;
    match q {
        Quux::Var => 0,
        // Erro: padrões não exaustivos: `_` não coberto
    };
}
```

Estratégias de mitigação:
* Marque *structs*, *enums* e variantes de *enum* como
  [`#[non_exhaustive]`][non_exhaustive] ao introduzi-los pela primeira vez,
  em vez de adicionar [`#[non_exhaustive]`][non_exhaustive] mais tarde.

<a id="tooling-and-environment-compatibility"></a>
## Compatibilidade de ferramentas e ambiente

### Possivelmente incompatível: alterar a versão mínima exigida do Rust {#env-new-rust}

Introduzir o uso de novos recursos em um novo lançamento do Rust pode quebrar
projetos que estejam usando versões mais antigas do Rust. Isso também inclui usar novos
recursos em um novo lançamento do Cargo e exigir o uso de uma *feature* exclusiva do *nightly*
em um *crate* que anteriormente funcionava na versão estável (*stable*).

Geralmente recomenda-se tratar isso como uma mudança *minor*, e não como
uma mudança *major*, por [vários motivos][msrv-is-minor]. Costuma
ser relativamente fácil atualizar para uma versão mais recente do Rust. O Rust também possui
um ciclo de lançamento rápido de 6 semanas, e alguns projetos oferecem compatibilidade
dentro de uma janela de lançamentos (como a versão estável atual mais N
lançamentos anteriores). Apenas tenha em mente que alguns projetos grandes podem não conseguir
atualizar seu *toolchain* Rust rapidamente.

Estratégias de mitigação:
* Documente a versão mínima suportada do Rust (*minimum-supported Rust version*) do seu *package* definindo
  [`package.rust-version`], permitindo que a resolução de dependências do Cargo
  tente [selecionar versões mais antigas do seu *package*][select older versions of your package] quando necessário.
  Certifique-se de considerar as [expectativas de suporte][support expectations] ao fazer isso.
* Use [*features* do Cargo][Cargo features] para tornar os novos recursos opcionais (*opt-in*).
* Ofereça uma janela ampla de suporte para lançamentos mais antigos.
* Copie o código-fonte de novos itens da biblioteca padrão, se possível, para que você
  possa continuar usando uma versão mais antiga, mas aproveitando o novo recurso.
* Forneça um *branch* separado para lançamentos *minor* mais antigos que possa receber *backports*
  de correções de bugs importantes.
* Fique atento às funcionalidades [`[cfg(version(..))]`][cfg-version] e
  [`#[cfg(accessible(..))]`][cfg-accessible], que fornecem um mecanismo *opt-in*
  para novos recursos. Atualmente, elas são instáveis e só estão disponíveis
  no canal *nightly*.

[select older versions of your package]: resolver.md#rust-version
[support expectations]: rust-version.md#support-expectations

### Possivelmente incompatível: alterar os requisitos de plataforma e ambiente {#env-change-requirements}

Existe uma gama muito ampla de suposições que uma biblioteca faz sobre o
ambiente em que é executada, como plataforma hospedeira, versão do sistema
operacional, serviços disponíveis, suporte ao sistema de arquivos etc. Pode ser uma mudança incompatível (*breaking change*)
se você publicar um novo lançamento que restrinja o que era suportado anteriormente,
por exemplo, exigindo uma versão mais recente de um sistema operacional. Essas alterações
podem ser difíceis de rastrear, pois nem sempre é possível saber se uma mudança quebra em
um ambiente que não é testado automaticamente.

Alguns projetos podem considerar essa quebra aceitável, especialmente se a quebra
for improvável para a maioria dos usuários, ou se o projeto não tiver recursos para
dar suporte a todos os ambientes. Outra situação notável é quando um fornecedor
descontinua o suporte a algum hardware ou sistema operacional; o projeto pode considerar
razoável também descontinuar esse suporte.

Estratégias de mitigação:
* Documente as plataformas e os ambientes aos quais você oferece suporte específico.
* Teste seu código em uma ampla variedade de ambientes em CI.

### Minor: introduzir novos *lints* {#new-lints}

Algumas alterações em uma biblioteca podem fazer com que novos *lints* sejam disparados nos usuários dessa biblioteca.
Isso geralmente deve ser considerado uma mudança compatível.

```rust,ignore,dont-deny
// MUDANÇA MINOR

///////////////////////////////////////////////////////////
// Antes
pub fn foo() {}

///////////////////////////////////////////////////////////
// Depois
#[deprecated]
pub fn foo() {}

///////////////////////////////////////////////////////////
// Exemplo de uso da biblioteca que funcionará com segurança.

fn main() {
    updated_crate::foo(); // Aviso: uso de função obsoleta
}
```

Esteja ciente de que isso pode tecnicamente fazer um projeto falhar se ele tiver proibido (*denied*) explicitamente o aviso e o *crate* atualizado for uma dependência direta.
Proibir avisos deve ser feito com cuidado e com o entendimento de que novos *lints* podem ser introduzidos ao longo do tempo.
No entanto, autores de bibliotecas devem ser cautelosos ao introduzir novos avisos e podem querer considerar o impacto potencial sobre seus usuários.

Os *lints* a seguir são exemplos daqueles que podem ser introduzidos ao atualizar uma dependência:

* [`deprecated`][deprecated-lint] --- Introduzido quando uma dependência adiciona o [atributo `#[deprecated]`][deprecated] a um item que você está usando.
* [`unused_must_use`] --- Introduzido quando uma dependência adiciona o [atributo `#[must_use]`][must-use-attr] a um item cujo resultado você não está consumindo.
* [`unused_unsafe`] --- Introduzido quando uma dependência *remove* o qualificador `unsafe` de uma função, e essa é a única função *unsafe* chamada dentro de um bloco `unsafe`.

Além disso, atualizar o `rustc` para uma nova versão pode introduzir novos *lints*.

Dependências transitivas que introduzem novos *lints* normalmente não devem causar falhas porque o Cargo usa [`--cap-lints`](https://doc.rust-lang.org/rustc/lints/levels.html#capping-lints) para suprimir todos os *lints* em dependências.

Estratégias de mitigação:
* Se você compila com avisos proibidos, entenda que talvez precise lidar com a resolução de novos avisos sempre que atualizar suas dependências.
  Se estiver usando `RUSTFLAGS` para passar `-Dwarnings`, adicione também a flag `-A` para permitir *lints* que provavelmente causarão problemas, como `-Adeprecated`.
* Introduza marcações de obsolescência atrás de uma [*feature*][Cargo features].
  Por exemplo, `#[cfg_attr(feature = "deprecated", deprecated="use bar instead")]`.
  Assim, quando você planejar remover um item em uma futura mudança incompatível com SemVer, poderá comunicar aos seus usuários que eles devem habilitar a *feature* `deprecated` *antes* de atualizar para remover o uso dos itens obsoletos.
  Isso permite que os usuários escolham quando responder às marcações de obsolescência sem precisar reagir imediatamente a elas.
  Uma desvantagem é que pode ser difícil comunicar aos usuários que eles precisam realizar essas etapas manuais para se preparar para uma atualização *major*.

[`unused_must_use`]: https://doc.rust-lang.org/rustc/lints/listing/warn-by-default.html#unused-must-use
[deprecated-lint]: https://doc.rust-lang.org/rustc/lints/listing/warn-by-default.html#deprecated
[must-use-attr]: https://doc.rust-lang.org/reference/attributes/diagnostics.html#the-must_use-attribute
[`unused_unsafe`]: https://doc.rust-lang.org/rustc/lints/listing/warn-by-default.html#unused-unsafe

### Cargo

#### Minor: adicionar uma nova *feature* do Cargo {#cargo-feature-add}

Normalmente é seguro adicionar novas [*features* do Cargo][Cargo features]. Se a *feature* introduzir novas
alterações que causem uma mudança incompatível (*breaking change*), isso pode gerar dificuldades para projetos
que possuem necessidades mais rigorosas de retrocompatibilidade. Nesse cenário, evite
adicionar a *feature* à lista `"default"` e, possivelmente, documente as
consequências de habilitar a *feature*.

```toml
# MUDANÇA MINOR

###########################################################
# Antes
[features]
# ..vazio

###########################################################
# Depois
[features]
std = []
```

#### Major: remover uma *feature* do Cargo {#cargo-feature-remove}

Normalmente é uma mudança incompatível (*breaking change*) remover [*features* do Cargo][Cargo features]. Isso causará
um erro para qualquer projeto que tenha habilitado a *feature*.

```toml
# MUDANÇA MAJOR

###########################################################
# Antes
[features]
logging = []

###########################################################
# Depois
[dependencies]
# ..logging removida
```

Estratégias de mitigação:
* Documente claramente suas *features*. Se houver uma *feature* interna ou experimental,
  marque-a como tal para que os usuários saibam o status da *feature*.
* Deixe a *feature* antiga em `Cargo.toml`, mas remova sua
  funcionalidade. Documente que a *feature* está obsoleta e remova-a em um
  futuro lançamento *major* de SemVer.

#### Major: remover uma *feature* de uma lista de *features* se isso alterar funcionalidades ou itens públicos {#cargo-feature-remove-another}

Ao remover uma *feature* de outra *feature*, isso pode quebrar usuários existentes se
eles estiverem esperando que essa funcionalidade esteja disponível por meio daquela *feature*.

```toml
# Exemplo de mudança incompatível

###########################################################
# Antes
[features]
default = ["std"]
std = []

###########################################################
# Depois
[features]
default = []  # Isso pode fazer com que packages falhem caso esperem que std esteja habilitada.
std = []
```

#### Possivelmente incompatível: remover uma dependência opcional {#cargo-remove-opt-dep}

Remover uma [dependência opcional][opt-dep] pode quebrar um projeto que usa sua biblioteca porque
outro projeto pode estar habilitando essa dependência por meio de [*features* do Cargo][Cargo features].

Quando há uma dependência opcional, o Cargo define implicitamente uma *feature* com
o mesmo nome para fornecer um mecanismo para habilitar a dependência e verificar
quando ela está habilitada. Esse problema pode ser evitado usando a sintaxe `dep:` na
tabela `[features]`, o que desabilita essa *feature* implícita. Usar `dep:`
torna possível ocultar a existência de dependências opcionais sob nomes mais
relevantes semanticamente, que podem ser modificados com mais segurança.

```toml
# Exemplo de mudança incompatível

###########################################################
# Antes
[dependencies]
curl = { version = "0.4.31", optional = true }

###########################################################
# Depois
[dependencies]
# ..curl removida
```

```toml
# MUDANÇA MINOR
#
# Este exemplo mostra como evitar mudanças incompatíveis com dependências opcionais.

###########################################################
# Antes
[dependencies]
curl = { version = "0.4.31", optional = true }

[features]
networking = ["dep:curl"]

###########################################################
# Depois
[dependencies]
# Aqui, uma dependência opcional foi substituída por outra.
hyper = { version = "0.14.27", optional = true }

[features]
networking = ["dep:hyper"]
```

Estratégias de mitigação:
* Use a sintaxe `dep:` na tabela `[features]` para evitar expor dependências
  opcionais desde o início. Veja [dependências opcionais][opt-dep] para
  mais informações.
* Documente claramente suas *features*. Se a dependência opcional não estiver incluída
  na lista documentada de *features*, então você pode decidir considerar seguro
  alterar entradas não documentadas.
* Mantenha a dependência opcional e simplesmente não a utilize dentro da sua biblioteca.
* Substitua a dependência opcional por uma [*feature* do Cargo][Cargo feature] que não faz nada
  e documente que ela está obsoleta.
* Use *features* de alto nível que habilitem dependências opcionais e documente-as
  como a forma preferida de habilitar a funcionalidade estendida. Por
  exemplo, se sua biblioteca tiver suporte opcional para algo como
  "networking", crie um nome de *feature* genérico "networking" que habilite as
  dependências opcionais necessárias para implementar "networking". Em seguida, documente a
  *feature* "networking".

[opt-dep]: features.md#optional-dependencies

#### Minor: alterar *features* de dependências {#cargo-change-dep-feature}

Normalmente é seguro alterar as *features* de uma dependência, desde que a
*feature* não introduza uma mudança incompatível (*breaking change*).

```toml
# MUDANÇA MINOR

###########################################################
# Antes
[dependencies]
rand = { version = "0.7.3", features = ["small_rng"] }


###########################################################
# Depois
[dependencies]
rand = "0.7.3"
```

#### Minor: adicionar dependências {#cargo-dep-add}

Normalmente é seguro adicionar novas dependências, desde que a nova dependência
não introduza novos requisitos que resultem em uma mudança incompatível (*breaking change*).
Por exemplo, adicionar uma nova dependência que exija *nightly* em um projeto
que anteriormente funcionava na versão estável (*stable*) é uma mudança *major*.

```toml
# MUDANÇA MINOR

###########################################################
# Antes
[dependencies]
# ..vazio

###########################################################
# Depois
[dependencies]
log = "0.4.11"
```

<a id="application-compatibility"></a>
## Compatibilidade de aplicações

Projetos Cargo também podem incluir binários executáveis que têm suas próprias
interfaces (como uma interface de linha de comando — CLI, interação em nível de sistema operacional etc.). Como eles
fazem parte do *package* Cargo, frequentemente usam e compartilham a mesma versão que
o *package*. Você precisará decidir se e como deseja empregar um contrato SemVer
com seus usuários nas alterações feitas na sua aplicação. As
potenciais mudanças incompatíveis e compatíveis em uma aplicação são numerosas demais
para listar, portanto recomenda-se usar o espírito da especificação [SemVer] para orientar
suas decisões sobre como aplicar o versionamento à sua aplicação ou, pelo menos,
documentar quais são os seus compromissos.

[`cfg` attribute]: https://doc.rust-lang.org/reference/conditional-compilation.html#the-cfg-attribute
[`no_std`]: https://doc.rust-lang.org/reference/names/preludes.html#the-no_std-attribute
[`package.rust-version`]: rust-version.md
[`pub use`]: https://doc.rust-lang.org/reference/items/use-declarations.html
[Cargo feature]: features.md
[Cargo features]: features.md
[cfg-accessible]: https://github.com/rust-lang/rust/issues/64797
[cfg-version]: https://github.com/rust-lang/rust/issues/64796
[conditional compilation]: https://doc.rust-lang.org/reference/conditional-compilation.html
[Default]: https://doc.rust-lang.org/std/default/trait.Default.html
[deprecated]: https://doc.rust-lang.org/reference/attributes/diagnostics.html#the-deprecated-attribute
[disambiguation syntax]: https://doc.rust-lang.org/reference/expressions/call-expr.html#disambiguating-function-calls
[functional update syntax]: https://doc.rust-lang.org/reference/expressions/struct-expr.html#functional-update-syntax
[inherent implementations]: https://doc.rust-lang.org/reference/items/implementations.html#inherent-implementations
[items]: https://doc.rust-lang.org/reference/items.html
[non_exhaustive]: https://doc.rust-lang.org/reference/attributes/type_system.html#the-non_exhaustive-attribute
[object safe]: https://doc.rust-lang.org/reference/items/traits.html#object-safety
[rust-feature]: https://doc.rust-lang.org/nightly/unstable-book/
[sealed trait]: https://rust-lang.github.io/api-guidelines/future-proofing.html#sealed-traits-protect-against-downstream-implementations-c-sealed
[SemVer]: https://semver.org/
[struct literal]: https://doc.rust-lang.org/reference/expressions/struct-expr.html
[wildcard patterns]: https://doc.rust-lang.org/reference/patterns.html#wildcard-pattern
[unused_unsafe]: https://doc.rust-lang.org/rustc/lints/listing/warn-by-default.html#unused-unsafe
[msrv-is-minor]: https://github.com/rust-lang/api-guidelines/discussions/231
