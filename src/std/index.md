# Visão Geral da Biblioteca Padrão (std)

> **Sobre este guia:** Esta parte do livro tem como objetivo agrupar, traduzir e explicar de forma acessível, com exemplos práticos em português, o essencial da biblioteca padrão do Rust (`std`) para quem está estudando e ainda não se sente confortável lendo documentação técnica em inglês. Pense nela como um guia de estudo e consulta rápida no dia a dia: ela **não substitui** a referência completa da linguagem, que continua vivendo na [documentação oficial da `std`](https://doc.rust-lang.org/std/index.html) e é linkada diretamente ao final de cada capítulo para quando você quiser investigar algum método em detalhes.

A Biblioteca Padrão do Rust (*The Rust Standard Library*, conhecida simplesmente como `std`) é a base de todo software portátil escrito em Rust. Ela oferece um conjunto enxuto e amplamente testado de abstrações compartilhadas por todo o ecossistema: tipos fundamentais como `Vec<T>` e `Option<T>`, operações definidas pela biblioteca sobre os tipos primitivos da linguagem, macros padrão, entrada e saída (E/S), manipulação de arquivos, rede, concorrência e muito mais.

Como a `std` está disponível por padrão para todo crate Rust, você pode acessar seus módulos diretamente com `use std::...` (por exemplo, `use std::env;`), sem precisar declarar nada no `Cargo.toml`.

## As três camadas: `core`, `alloc` e `std` {#camadas-core-alloc-std}

Um dos grandes diferenciais do Rust é que sua biblioteca padrão não é um bloco monolítico que pressupõe sempre a existência de um sistema operacional. Na verdade, ela é organizada em três camadas empilhadas, cada uma exigindo menos recursos do ambiente onde seu programa vai rodar:

```text
┌──────────────────────────────────────────────────────────┐
│  std   (arquivos, rede, threads, tempo, env, E/S de SO)  │
├──────────────────────────────────────────────────────────┤
│  alloc (alocação dinâmica na heap: Box, Vec, String, Rc) │
├──────────────────────────────────────────────────────────┤
│  core  (primitivos, Option, Result, Iterator, traits)    │
└──────────────────────────────────────────────────────────┘
```

| Camada | O que exige do ambiente | O que oferece | Onde é mais usada |
| --- | --- | --- | --- |
| `core` | Nada além de um compilador Rust (sem SO e sem alocador de heap) | Tipos primitivos, `Option`, `Result`, `Iterator`, `Clone`, `Copy`, `fmt`, `mem`, `ptr`, macros básicas | Microcontroladores, *kernels* de sistema operacional, *firmware*, bibliotecas portáteis |
| `alloc` | Um alocador global de memória (*heap*) | `Box`, `Vec`, `String`, `Rc`, `Arc`, `BTreeMap`, `format!` | Sistemas embarcados com alocador próprio, WebAssembly mínimo |
| `std` | Sistema operacional completo (ou camada compatível) | Tudo de `core` e `alloc` reexportado, mais `fs`, `io`, `net`, `thread`, `sync`, `time`, `env`, `process` | Aplicações CLI, servidores web, programas desktop e a maioria dos crates comuns |

Um detalhe importante que confunde iniciantes: quase tudo que existe em `core` e `alloc` é **reexportado** dentro de `std`. Por isso, em código comum, `std::vec::Vec`, `alloc::vec::Vec` e `std::option::Option`, `core::option::Option` são exatamente os mesmos tipos. Você não perde compatibilidade ao usar o caminho `std::...`.

Quando um projeto adiciona o atributo `#![no_std]` no topo do arquivo raiz (`src/lib.rs` ou `src/main.rs`), ele diz ao compilador: "não vincule automaticamente o crate `std`; vincule apenas o `core`". Se esse mesmo projeto tiver um alocador disponível, ele ainda pode optar por habilitar apenas a camada do meio com `extern crate alloc;` e usar `alloc::vec::Vec` ou `alloc::string::String`. Veremos como isso funciona na prática em [Atributos Essenciais](attributes.md).

> **Dica:** Se você escreve uma biblioteca de algoritmos ou análise de dados que não precisa abrir arquivos, acessar a rede nem criar threads, pode valer a pena suportar `no_std`. Em aplicações comuns (CLIs, APIs, serviços), porém, usar `std` normalmente é a escolha certa e mais simples.

## Como ler a documentação oficial da `std` {#como-ler-a-documentacao}

A documentação oficial da biblioteca padrão é gerada pelo próprio `rustdoc` e foi pensada tanto para consulta rápida quanto para exploração curiosa. Ao abrir `https://doc.rust-lang.org/std/index.html`, vale conhecer três recursos da interface:

1. **Botão *Search* (Busca) no topo:** se você já sabe o nome (ou parte do nome) do que procura, ou até a assinatura de tipo desejada (como `Vec<T> -> usize`), a busca é sempre o caminho mais rápido.
2. **Botão *Summary* (Resumo):** quando você já está familiarizado com os conceitos, pode recolher a prosa introdutória das páginas para enxergar apenas as assinaturas e navegar de forma mais direta.
3. **Link *Source* (Código-fonte):** toda página da API da `std` inclui um link direto para a implementação real em Rust. Ler o código-fonte da biblioteca padrão é uma excelente forma de aprender Rust idiomático, pois o código ali costuma ser muito limpo e bem documentado.

## Os quatro pilares da documentação da `std` {#quatro-pilares}

Ao abrir a página inicial da `std`, você encontra o conteúdo dividido em quatro grandes áreas. Entender essa divisão evita muito tempo perdido procurando um método no lugar errado.

### 1. Módulos (`std::*`)

A biblioteca padrão é organizada em módulos focados, como `std::slice`, `std::cmp`, `std::fs`, `std::collections` e `std::iter`. A documentação de cada módulo geralmente traz uma visão geral, explicações de uso e exemplos executáveis. Quando você quer aprender o que existe para um assunto específico (por exemplo, caminhos de arquivo em `std::path` ou variáveis de ambiente em `std::env`), começar pela página do módulo é sempre um ótimo caminho.

### 2. Tipos primitivos (e por que `char` é diferente de `std::char`)

Esta é uma das maiores fontes de confusão para quem está começando em Rust, por dois motivos bem concretos:

- Embora os tipos primitivos (`i32`, `f64`, `bool`, `char`, `str`, `[T]`, `[T; N]`, entre outros) sejam definidos pelo próprio compilador, **é a biblioteca padrão que implementa métodos diretamente neles** (e somente ela tem permissão para fazer isso). Esses métodos ficam documentados nas páginas de *Primitive Types*, e não dentro de uma struct comum.
- Ao mesmo tempo, a `std` exporta vários **módulos com o mesmo nome** dos tipos primitivos (`std::char`, `std::str`, `std::slice`, e os antigos módulos numéricos depreciados como `std::i32`). Esses módulos contêm tipos auxiliares (como iteradores e erros) e constantes, **não** os métodos que você chama no dia a dia.

Por exemplo: a página do tipo primitivo `char` lista todos os métodos úteis que você chama em um caractere (`'a'.is_alphabetic()`, `'9'.to_digit(10)`). Já a página do módulo `std::char` documenta principalmente iteradores e tipos de erro devolvidos por esses métodos (como `ToLowercase` ou `ParseCharError`), que você consulta com muito menos frequência. O mesmo vale para o tipo primitivo `str` versus o módulo `std::str`.

Além disso, fique atento às páginas dos primitivos `str` e `[T]` (chamado de *slice* ou fatia). Muitas das chamadas de método que você faz em `String` e `Vec<T>` na verdade são métodos definidos em `str` e `[T]`, acessados automaticamente graças às coerções `Deref`:

```rust
fn main() {
    // `String` sofre coerção Deref para `&str`, então `trim()` e `starts_with()`
    // vêm da documentação do tipo primitivo `str`, não apenas de `String`.
    let saudacao = String::from("  Olá, Rust!  ");
    let limpa: &str = saudacao.trim();
    assert!(limpa.starts_with("Olá"));

    // `Vec<i32>` sofre coerção Deref para `&[i32]`, então `first()`, `windows()`
    // e `contains()` estão documentados no tipo primitivo `[T]` (slice).
    let numeros = vec![10, 20, 30, 40];
    assert_eq!(numeros.first(), Some(&10));
    assert!(numeros.contains(&30));
    assert_eq!(numeros.windows(2).count(), 3);
}
```

> **Nota:** Se você procurar `trim` na página da struct `String` e não encontrar, não se assuste: role até a seção *Deref Methods* (métodos acessíveis por coerção `Deref<Target = str>`) ou vá direto para a página do primitivo `str`.

### 3. O Prelude

A `std` define o *Rust Prelude*: uma pequena coleção de itens, principalmente traits, que o compilador importa automaticamente em todo módulo de todo crate. É por causa dele que você escreve `Option`, `Result`, `Vec`, `String`, `Clone` e `Iterator` sem nenhum `use` no topo do arquivo. Você verá todos os detalhes em [O Prelude do Rust](prelude.md).

### 4. Macros padrão

Por fim, a documentação da `std` lista as macros padrão disponíveis por padrão em todo crate, como `println!`, `format!`, `vec!`, `dbg!`, `assert_eq!`, `panic!` e `cfg!`. Tecnicamente, nem todas são definidas em código Rust dentro da `std` (algumas são implementadas diretamente no compilador, como `file!`, `line!` e `include_str!`), mas todas são documentadas juntas para facilitar sua consulta. Exploraremos cada grupo em [Macros Padrão](macros.md).

## Um tour pela biblioteca padrão {#tour-pela-std}

Antes de mergulhar em cada capítulo específico, vale ter uma visão panorâmica do que a `std` entrega pronta para você.

### Contêineres e coleções

Os módulos `std::option` e `std::result` definem os dois tipos mais presentes em qualquer código Rust idiomático: `Option<T>` (um valor opcional, que pode ser `Some(v)` ou `None`) e `Result<T, E>` (uma operação que pode ter sucesso com `Ok(v)` ou falhar com `Err(e)`). Já `std::iter` define o trait `Iterator`, que alimenta os laços `for` e permite compor transformações encadeadas sobre sequências.

Para armazenar dados de forma contígua na memória, a biblioteca padrão trabalha com três abstrações complementares:

- `Vec<T>`: um vetor alocado na *heap* cujo tamanho pode crescer ou diminuir em tempo de execução.
- `[T; N]`: um array embutido (*inline*) com tamanho fixo `N` conhecido em tempo de compilação.
- `[T]`: uma fatia (*slice*) de tamanho dinâmico que aponta para uma região contígua de qualquer origem (array na stack, `Vec` na heap, etc.). Como seu tamanho não é conhecido na compilação, ela é sempre manipulada por meio de algum ponteiro: `&[T]` (compartilhada), `&mut [T]` (mutável) ou `Box<[T]>` (com posse).

Para texto, `str` é o tipo primitivo de fatia UTF-8, normalmente usado como referência imutável `&str`, enquanto `String` é o tipo com posse e alocação na *heap* usado para construir e modificar texto. Para formatar valores em texto usamos a macro `format!`, e para fazer o caminho inverso (converter texto em outro tipo) usamos o trait `FromStr` (acionado pelo método `.parse()`).

Quando você precisa compartilhar dados entre vários donos em uma única thread, `Rc<T>` faz contagem de referências; combinado com `Cell<T>` ou `RefCell<T>`, permite mutabilidade interior segura em tempo de execução. Em cenários concorrentes (várias threads), os equivalentes seguros entre threads são `Arc<T>` combinado com `Mutex<T>` ou `RwLock<T>`.

Por fim, o módulo `std::collections` oferece mapas, conjuntos, filas duplas e outras estruturas clássicas, incluindo o onipresente `HashMap<K, V>`, `HashSet<T>`, `BTreeMap<K, V>`, `VecDeque<T>` e `BinaryHeap<T>`.

Veja várias dessas peças trabalhando juntas em um pequeno exemplo:

```rust
use std::collections::HashMap;

fn main() {
    let texto = "rust é seguro e rust é rápido";
    let mut contagem: HashMap<&str, usize> = HashMap::new();

    for palavra in texto.split_whitespace() {
        *contagem.entry(palavra).or_insert(0) += 1;
    }

    assert_eq!(contagem.get("rust"), Some(&2));
    assert_eq!(contagem.get("lento"), None);

    let numero: Option<i32> = "42".parse().ok();
    assert_eq!(numero, Some(42));
}
```

### Abstrações de plataforma e E/S

Além de estruturas de dados, grande parte da `std` existe para esconder diferenças entre sistemas operacionais (principalmente Windows e sistemas derivados de Unix, como Linux e macOS). É por isso que o mesmo código consegue manipular arquivos, caminhos de diretório, argumentos de linha de comando e conexões de rede sem você precisar chamar APIs específicas do sistema na maior parte do tempo.

Os principais módulos dessa área são `std::io` (traits e buffers de leitura e escrita), `std::fs` e `std::path` (arquivos, diretórios e caminhos), `std::net` (sockets TCP e UDP e endereços IP), `std::env` (argumentos e variáveis de ambiente), `std::process` (execução de processos externos e códigos de saída) e `std::time` (medição de durações e instantes).

### Concorrência e assincronismo

Para executar trabalho em paralelo, `std::thread` oferece threads nativas do sistema operacional. O módulo `std::sync` concentra as primitivas de memória compartilhada e sincronização: `Mutex`, `RwLock`, `Condvar`, `OnceLock`, `LazyLock`, tipos atômicos em `std::sync::atomic` e canais de passagem de mensagens em `std::sync::mpsc` (múltiplos produtores, um consumidor). Nas versões recentes do Rust também existe em estágio experimental o módulo `std::sync::mpmc` (múltiplos produtores, múltiplos consumidores), ainda não estabilizado.

Já a base de programação assíncrona fica nos módulos `std::future` e `std::task`, que definem o trait `Future` e os mecanismos usados por runtimes externos (como Tokio ou async-std) para executar tarefas assíncronas.

### Guia rápido: "preciso de X, em qual módulo eu olho?"

Quando você ainda está memorizando a estrutura da biblioteca padrão, esta tabela evita buscas desnecessárias:

| Tarefa do dia a dia | Onde procurar na `std` |
| --- | --- |
| Representar valor ausente ou erro recuperável | `std::option`, `std::result`, `std::error` |
| Manipular texto UTF-8 e converter para/de texto | primitivo `str`, `std::string`, `std::fmt`, `std::str::FromStr` |
| Listas, filas, mapas, conjuntos e filas de prioridade | `std::vec`, `std::collections` (`HashMap`, `BTreeMap`, `VecDeque`, `BinaryHeap`) |
| Processar sequências com `map`, `filter`, `fold` | `std::iter` e métodos de fatia `[T]` |
| Clonar, comparar, ordenar e converter tipos | `std::clone`, `std::cmp`, `std::convert`, `std::borrow`, `std::default` |
| Medir tamanho/alinhamento ou compartilhar memória | `std::mem`, `std::boxed`, `std::rc`, `std::cell`, `std::sync::Arc` |
| Ler e gravar arquivos, inspecionar pastas e caminhos | `std::io`, `std::fs`, `std::path` |
| Ler argumentos, variáveis de ambiente ou rodar comandos | `std::env`, `std::process` |
| Medir tempo decorrido ou abrir sockets TCP/UDP | `std::time`, `std::net` |
| Criar threads, locks, canais e valores atômicos | `std::thread`, `std::sync`, `std::sync::mpsc`, `std::sync::atomic` |
| Entender `async`/`await` em baixo nível | `std::future`, `std::task`, `std::pin` |

### `std` e `core` são compatíveis entre si

Como a `std` reexporta os itens de `core` e `alloc`, você raramente precisa misturar os três nomes em um projeto comum. Ainda assim, entender essa equivalência ajuda muito quando você lê mensagens de erro do compilador (que frequentemente exibem `core::option::Option` ou `alloc::vec::Vec` em vez de `std::...`)!

```rust
fn main() {
    // `core::option::Option` e `std::option::Option` são literalmente o mesmo tipo.
    let a: core::option::Option<i32> = Some(10);
    let b: std::option::Option<i32> = a;
    assert_eq!(b, Some(10));

    // O mesmo vale para `alloc::vec::Vec` e `std::vec::Vec`...
    let mut v: std::vec::Vec<&str> = Vec::new();
    v.push("reexportado");
    assert_eq!(v.len(), 1);
}
```

> **Nota:** Não se assuste se o compilador citar `core::fmt::Debug` ou `core::convert::From` em uma mensagem de erro mesmo quando você escreveu `use std::fmt::Debug;`. Ele está apenas mostrando o nome canônico da camada onde o trait foi originalmente definido.

## Mapa de navegação desta parte {#mapa-de-navegacao}

Os capítulos a seguir aprofundam os temas mais importantes da biblioteca padrão, organizados em uma sequência progressiva. Você pode lê-los em ordem ou saltar direto para o assunto que precisar agora:

### Fundamentos da biblioteca e da sintaxe

- [O Prelude do Rust (`std::prelude`)](prelude.md): o que entra automaticamente em escopo em cada edição (2015, 2018, 2021 e 2024) e outros *preludes*.
- [Tipos Primitivos e Seus Métodos](primitives.md): inteiros, floats, `bool`, `char`, tuplas, arrays, fatias (`&[T]`), `()` e `!`.
- [Macros Padrão](macros.md): saída, `dbg!`, construção, asserções, pânicos, prototipação e macros de tempo de compilação.
- [Atributos Essenciais (`#[...]`)](attributes.md): `derive`, lints, `cfg`, testes, APIs, desempenho, layout e `#![no_std]`.

### Tipos do dia a dia e texto

- [`Option<T>` em Profundidade](option.md): lidando com valores opcionais sem `null` usando combinadores idiomáticos.
- [`Result<T, E>` e Tratamento de Erros (`std::error`)](result-and-error.md): propagação, conversão e modelagem de erros.
- [Strings em Profundidade (`str` e `String`)](strings.md): UTF-8, fatiamento seguro, construção e busca.
- [Formatação de Texto (`std::fmt`)](fmt.md): especificadores de formato, `Display`, `Debug` e escrita em buffers.

### Coleções, iteração e traits fundamentais

- [Coleções da Biblioteca Padrão (`std::collections`)](collections.md): `HashMap`, `BTreeMap`, conjuntos, filas e escolhendo a estrutura certa.
- [`Vec<T>` em Profundidade](vec.md): capacidade, realocação, inserção, remoção e fatias mutáveis.
- [Iteradores (`std::iter`)](iter.md): adaptadores, consumidores, avaliação preguiçosa e criação de iteradores próprios.
- [Traits Fundamentais e Conversões](traits-and-conversions.md): `Clone`/`Copy`, comparação, `Default`, `From`/`Into`, `AsRef` e `Cow`.
- [Memória e Ponteiros Inteligentes](memory-and-smart-pointers.md): `std::mem`, `Box`, `Rc`, `Arc`, `Cell`, `RefCell` e `PhantomData`.

### Sistema operacional, E/S e rede

- [Entrada e Saída (`std::io`)](io.md): `Read`, `Write`, `BufRead`, buffers, `stdin`/`stdout`/`stderr` e erros de E/S.
- [Arquivos e Caminhos (`std::fs` e `std::path`)](fs-and-path.md): leitura, escrita, metadados, diretórios e caminhos multiplataforma.
- [Ambiente e Processos (`std::env` e `std::process`)](env-and-process.md): argumentos, variáveis de ambiente, `Command` e `ExitCode`.
- [Tempo e Rede (`std::time` e `std::net`)](time-and-net.md): `Duration`, `Instant`, `SystemTime`, TCP, UDP e endereços IP.

### Concorrência e assincronismo

- [Threads e Sincronização (`std::thread` e `std::sync`)](thread-and-sync.md): threads, `scope`, `Mutex`, `RwLock`, `mpsc`, atômicos e `LazyLock`.
- [Futures e Assincronismo (`std::future` e `std::task`)](future-and-async.md): como `Future`, `Poll`, `Waker` e `async`/`await` funcionam por baixo dos panos.

### Referência complementar

- [Referência da Linguagem](language-reference.md): conceitos e detalhes da especificação do Rust úteis no dia a dia.
- [Macros por Exemplo (`macro_rules!`)](macros-by-example.md): criando suas próprias macros declarativas.
- [Ecossistema e Documentação](ecosystem-and-docs.md): `rustdoc`, `docs.rs`, Cargo e como avaliar crates da comunidade.

## Uso antes e depois da `main()` {#uso-antes-e-depois-da-main}

Em programas Rust comuns, seu código começa dentro de `fn main()` e termina quando ela retorna. Ainda assim, em situações específicas (como construtores e destrutores globais em bibliotecas C vinculadas ao seu binário), trechos de código podem executar **antes** de `main()` começar ou **depois** de `main()` terminar.

A documentação oficial deixa um aviso claro sobre esse cenário: muitas partes da `std` podem até funcionar fora de `main()`, mas isso **não é garantido nem testado** em todas as plataformas. O uso da `std` antes ou depois de `main()`, especialmente quando envolve o sistema operacional ou estado global, é oferecido apenas em regime de *melhor esforço*, fora das garantias normais de estabilidade e portabilidade.

Algumas limitações conhecidas incluem:

- **Variáveis locais de thread (`thread_local!`):** podem não funcionar corretamente após `main()`, o que afeta também funções que dependem delas, como `std::thread::current()`.
- **Descritores de arquivo no Unix:** antes de `main()`, os descritores `0` (`stdin`), `1` (`stdout`) e `2` (`stderr`) podem não estar no estado esperado. A `std` só garante que eles estão abertos durante `main()` (redirecionando para `/dev/null` se o processo iniciou com algum deles fechado).
- **Comportamento degradado:** saída padrão pode ficar sem buffer, alguns pânicos podem virar `abort` imediato e *backtraces* podem aparecer sem nomes de símbolos.

Já as camadas `core` e `alloc` tendem a funcionar muito melhor fora de `main()`, com a ressalva de que qualquer comportamento personalizável (como tratamento de pânicos, falha de alocação ou o próprio alocador global) depende de como esses ganchos (*hooks*) foram configurados.

## Para saber mais na documentação oficial

- [Documentação do crate `std`](https://doc.rust-lang.org/std/index.html)
- [Documentação do crate `core`](https://doc.rust-lang.org/core/index.html)
- [Documentação do crate `alloc`](https://doc.rust-lang.org/alloc/index.html)
- [O Prelude do Rust (`std::prelude`)](https://doc.rust-lang.org/std/prelude/index.html)
- [Guia de contribuição para a documentação do Rust](https://rustc-dev-guide.rust-lang.org/contributing.html)
