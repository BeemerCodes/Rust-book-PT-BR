# Base Assíncrona na `std` (`Future`, `Pin` e `task`)

Ao escrever funções com `async fn` e usar `.await`, a sensação é de que o Rust possui um sistema assíncrono completo embutido na biblioteca padrão. Na verdade, a `std` faz algo muito mais focado: ela define apenas o **contrato mínimo** para que bibliotecas diferentes consigam conversar entre si sem ficar presas a um único motor de execução.

Esse contrato mora em três módulos pequenos e intimamente conectados: `std::future`, `std::task` e `std::pin`. Entender como essas peças se encaixam transforma `async`/`await` de "mágica do compilador" em um mecanismo transparente e previsível. Se você ainda não leu o Capítulo 17 (`../ch17-00-async-await.md`), este capítulo funciona tanto como aprofundamento técnico quanto como guia de referência das APIs da `std`.

## `Future`, `Poll`, `Context`, `Waker` e `IntoFuture` {#future-e-poll}

O coração da programação assíncrona em Rust é o *trait* `std::future::Future`, que faz parte do *prelude* da Edição 2024:

```rust,no_run
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Diferentemente de `Promise` em JavaScript ou `Task` em C#, que geralmente começam a executar assim que são criadas (*eager*), uma `Future` em Rust é **preguiçosa** (*lazy*) e baseada em *pull* (puxar progresso). Criar um bloco `async { ... }` apenas constrói uma máquina de estados inerte na memória; nenhum código dentro dele roda até que alguém chame `poll`.

### `Poll::Ready` e `Poll::Pending`

O método `poll` nunca deve bloquear a *thread* esperando E/S ou temporizadores. Em vez disso, ele tenta avançar o trabalho o máximo possível e devolve um valor do enum `std::task::Poll<T>`:

- **`Poll::Ready(valor)`**: a computação terminou e produziu o resultado `valor`. Uma vez que `poll` devolve `Ready`, o chamador **não deve** chamar `poll` novamente naquela *future* (em muitos casos, isso pode causar pânico ou comportamento lógico incorreto).
- **`Poll::Pending`**: o resultado ainda não está disponível. Nesse momento, a *future* tem uma obrigação fundamental: **registrar o `Waker`** obtido de `cx.waker()` em algum lugar para que alguém acorde a tarefa quando houver chance de progresso.

> **Importante:** se uma *future* retornar `Poll::Pending` sem guardar o `Waker` e ninguém chamar `wake()` depois, a tarefa ficará adormecida para sempre no executor.

### `Context`, `Waker` e o trait `Wake`

Por que `poll` recebe `cx: &mut Context<'_>` em vez de receber diretamente um `&Waker`? Para permitir evolução futura da biblioteca padrão (por exemplo, adicionar novos metadados de contexto de execução) sem quebrar todas as implementações de `Future` existentes.

Hoje, o principal método estável de `Context` é `cx.waker() -> &Waker`. Um `Waker` é um *handle* leve, `Clone`, `Send` e `Sync`, que avisa ao executor: "esta tarefa pode avançar agora, coloque-a de volta na fila de *poll*". Ele pode ser chamado até mesmo de outra *thread* (por exemplo, quando uma operação de disco termina ou um temporizador expira).

- Para quem implementa uma `Future` manual e precisa armazenar o `Waker`, a documentação oficial recomenda `waker.clone_from(cx.waker())` em vez de `*waker = cx.waker().clone()`, pois `clone_from` evita alocações ou incrementos atômicos desnecessários quando ambos já apontam para a mesma tarefa.
- Para quem constrói um executor simples, criar um `Waker` a partir de `RawWaker` e `RawWakerVTable` exige `unsafe`. A alternativa segura da `std` é implementar o *trait* `std::task::Wake` para um tipo guardado em `Arc<T>` e convertê-lo com `Waker::from(arc)`.

### `IntoFuture` e o desaçucaramento de `.await`

Quando você escreve `expressao.await`, o compilador não exige diretamente que `expressao` implemente `Future`. Na verdade, `.await` desaçucara primeiro para `IntoFuture::into_future(expressao)` e só então realiza o *polling* da `Future` resultante.

Existe uma implementação genérica (*blanket implementation*) de `IntoFuture` para todo `T: Future`, então toda *future* funciona diretamente com `.await`. A vantagem de `IntoFuture` aparece em *builders* assíncronos: um tipo pode oferecer métodos encadeáveis (`.timeout(...)`, `.header(...)`) antes de ser finalmente passado para `.await`, sem precisar chamar `.enviar().await`.

### Construindo um executor mínimo e uma `Future` manual

Para desmistificar como `Future`, `Poll`, `Context`, `Waker` e `IntoFuture` colaboram na prática, o exemplo abaixo implementa, usando **apenas a `std`**, uma `Future` manual que conta passos (`ContagemRegressiva`), um *builder* `IntoFuture` e um executor `block_on` funcional com `std::task::Wake` e `thread::park`.

```rust
use std::future::{Future, IntoFuture, Ready, ready};
use std::pin::Pin;
use std::sync::Arc;
use std::task::{Context, Poll, Wake, Waker};
use std::thread::{self, Thread};

// Um Waker seguro usando std::task::Wake: ao acordar, desestaciona a thread.
struct ThreadWaker {
    thread: Thread,
}

impl Wake for ThreadWaker {
    fn wake(self: Arc<Self>) {
        self.thread.unpark();
    }
}

// Executor mínimo de thread única usando apenas a std.
fn block_on<F: IntoFuture>(fut: F) -> F::Output {
    let mut future = std::pin::pin!(fut.into_future());
    let waker = Waker::from(Arc::new(ThreadWaker {
        thread: thread::current(),
    }));
    let mut cx = Context::from_waker(&waker);

    loop {
        match future.as_mut().poll(&mut cx) {
            Poll::Ready(valor) => return valor,
            Poll::Pending => thread::park(),
        }
    }
}

// Future manual que só fica pronta na terceira chamada a poll().
struct ContagemRegressiva {
    restante: u8,
}

impl Future for ContagemRegressiva {
    type Output = &'static str;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        if self.restante == 0 {
            Poll::Ready("decolar!")
        } else {
            self.restante -= 1;
            // Agenda nova execução imediatamente; sem isso, block_on dormiria para sempre.
            cx.waker().wake_by_ref();
            Poll::Pending
        }
    }
}

// Exemplo de builder com IntoFuture (permite dar `.await` diretamente no builder).
struct Multiplicador {
    valor: u32,
    fator: u32,
}

impl Multiplicador {
    fn new(valor: u32) -> Self {
        Self { valor, fator: 1 }
    }
    fn por(mut self, fator: u32) -> Self {
        self.fator = fator;
        self
    }
}

impl IntoFuture for Multiplicador {
    type Output = u32;
    type IntoFuture = Ready<u32>;

    fn into_future(self) -> Self::IntoFuture {
        ready(self.valor * self.fator)
    }
}

fn main() {
    let msg = block_on(ContagemRegressiva { restante: 2 });
    assert_eq!(msg, "decolar!");

    // O bloco async usa o builder diretamente no `.await` via IntoFuture.
    let resultado = block_on(async {
        let produto = Multiplicador::new(6).por(7).await;
        produto
    });
    assert_eq!(resultado, 42);
}
```

> **Nota:** o `block_on` acima serve perfeitamente para entender o protocolo da `std`, mas em aplicações reais você não deve bloquear uma *thread* inteira em cada *future* nem reativar imediatamente com `wake_by_ref()`. Executores de produção gerenciam filas de tarefas prontas e reagem a eventos reais de E/S (`epoll`, `kqueue`, `IOCP`).

## `Pin` e `Unpin` {#pin-e-unpin}

Se você já olhou para a assinatura `fn poll(self: Pin<&mut Self>, ...)` e pensou "por que não basta `&mut Self`?", você esbarrou em um dos conceitos mais famosos do Rust. Ele fica simples quando separamos dois fatos: o que significa **mover** em memória e por que blocos `async` geram estruturas sensíveis ao próprio endereço.

### O que significa "mover" em memória?

Em Rust, do ponto de vista mecânico, mover um valor significa copiar seus bytes de um endereço de memória para outro (um `memcpy`), invalidando a localização antiga. Por padrão, **todos os tipos em Rust são trivialmente móveis**: `std::mem::swap`, `std::mem::replace`, `Vec::push` (quando realoca) ou retornar um valor de uma função podem copiar esses bytes para um novo endereço a qualquer momento em que houver acesso por valor ou por `&mut T`.

Na maioria dos tipos (`i32`, `String`, `Vec<T>`), mudar o endereço da struct na *stack* não causa problema nenhum. Mesmo um `Vec<T>` apenas guarda um ponteiro para um buffer separado na *heap*: quando a struct `Vec` muda de lugar na *stack*, o buffer na *heap* continua no mesmo endereço e o ponteiro permanece válido.

### Por que blocos `async` precisam de `Pin`?

Considere este bloco `async`:

```rust,no_run
async fn exemplo() {
    let texto = String::from("olá");
    let referencia = &texto;
    // Um ponto de .await aqui!
    std::future::ready(()).await;
    println!("{referencia}");
}
```

O compilador transforma esse bloco `async` em um `enum` que funciona como máquina de estados, guardando as variáveis locais que precisam sobreviver entre um `.await` e outro. Quando a *future* pausa no `.await`, **ambos `texto` e `referencia` precisam ficar armazenados dentro da mesma struct de estado**. Ou seja: o campo `referencia` aponta para o campo `texto` **dentro do mesmo objeto**!

Essa estrutura é chamada de **autorreferencial** (*self-referential*). Se alguém pudesse obter um `&mut` comum dessa *future* após o primeiro `poll` e usasse `std::mem::swap` para trocá-la de lugar na memória, o campo `texto` iria para o novo endereço, mas o ponteiro interno `referencia` continuaria apontando para o endereço antigo! Isso criaria um ponteiro pendente (*dangling pointer*) e comportamento indefinido em código Rust seguro.

É exatamente isso que `Pin<Ptr>` (como `Pin<&mut T>` ou `Pin<Box<T>>`) evita: ele envolve um ponteiro e promete, pelo sistema de tipos, que o valor apontado **não será movido nem invalidado no seu endereço atual até que `Drop` seja executado** (a menos que o tipo implemente `Unpin`). Sem `unsafe`, código seguro simplesmente não consegue extrair `&mut T` de um `Pin<&mut T>` quando `T` não é `Unpin`, impedindo `mem::swap`, `mem::replace` ou mover o valor para fora.

### O que `Unpin` realmente significa

À primeira vista, `Unpin` confunde pelo nome. Não significa "este tipo não pode ser fixado": significa exatamente o oposto em termos de restrição: **"este tipo é indiferente a fixação; movê-lo depois de fixado é totalmente seguro"**.

`Unpin` é um *auto trait* (assim como `Send` e `Sync`): o compilador o implementa automaticamente para quase todos os tipos do Rust (`i32`, `String`, `Vec<T>`, `struct` comuns e até *futures* sem referências internas, como `std::future::Ready<T>`). A exceção são os tipos que explícitamente desabilitam `Unpin` (via `PhantomPinned` em código `unsafe`) e as máquinas de estado geradas pelo compilador para blocos `async` que possam conter referências internas.

Resumo prático do contrato de `Pin<&mut T>`:

- **Se `T: Unpin`**: `Pin<&mut T>` não restringe nada! Você pode chamar `pin.get_mut()` para obter `&mut T` livremente, ou usar `Pin::new(&mut valor)` em código totalmente seguro.
- **Se `T: !Unpin`** (como blocos `async`): você **não** pode chamar `Pin::new` nem `get_mut()` em código seguro. Para fixar o valor, use:
  - **`Box::pin(fut)`**, que aloca a *future* na *heap* (retornando `Pin<Box<F>>`, útil para retornar ou armazenar em coleções); ou
  - **`std::pin::pin!(fut)`**, macro da `std` (estabilizada no Rust 1.68) que fixa a *future* diretamente na *stack* sem alocação na *heap*, sombreando o nome original para que você nunca mais mova a variável.

```rust
use std::future::{Future, ready};
use std::marker::PhantomPinned;
use std::pin::{Pin, pin};
use std::task::{Context, Poll};

// Um tipo !Unpin não pode ser movido depois de fixado na memória.
struct Travado {
    valor: i32,
    _marcador: PhantomPinned,
}

fn avancar_future<F: Future + Unpin>(mut fut: F) -> F::Output {
    // Como F: Unpin, Pin::new é totalmente seguro e não exige unsafe nem Box::pin.
    let waker = std::task::Waker::noop();
    let mut cx = Context::from_waker(waker);
    match Pin::new(&mut fut).poll(&mut cx) {
        Poll::Ready(saida) => saida,
        Poll::Pending => panic!("esperava future imediatamente pronta"),
    }
}

fn main() {
    // std::future::Ready<T> implementa Unpin, então funciona com Pin::new direto.
    assert_eq!(avancar_future(ready(123)), 123);

    // Um bloco async pode ser fixado na stack com pin!() sem alocar na heap.
    let mut fut_async = pin!(async {
        let a = String::from("pinado na stack");
        let b = &a;
        ready(()).await;
        b.len()
    });
    let waker = std::task::Waker::noop();
    let mut cx = Context::from_waker(waker);
    assert_eq!(fut_async.as_mut().poll(&mut cx), Poll::Ready(15));

    // PhantomPinned torna o tipo !Unpin, mas `pin!` ainda permite fixá-lo com segurança.
    let travado = pin!(Travado {
        valor: 99,
        _marcador: PhantomPinned,
    });
    // Podemos ler campos por referência imutável normalmente com `.get_ref()`.
    assert_eq!(travado.as_ref().get_ref().valor, 99);
}
```

> **Dica:** você percebeu `Waker::noop()` no exemplo acima? Estabilizado no Rust 1.85, ele retorna um `&'static Waker` que não faz nada, útil em testes unitários de *futures* que já nascem prontas (`Poll::Ready`). Em código de produção, nunca use `noop()` se a *future* puder retornar `Pending` esperando um evento real!

## `std` vs. *runtimes* assíncronos {#std-vs-runtimes-async}

Uma dúvida muito comum de quem vem de Go, Node.js ou Python é: "Por que eu consigo escrever `async fn main()` em JavaScript ou `go func()` em Go sem instalar nada, mas em Rust preciso adicionar `tokio`, `smol` ou `async-std` no `Cargo.toml`?"

A resposta está no compromisso do Rust com **ausência de *runtime* obrigatório e portabilidade extrema**:

- Um mesmo compilador Rust gera código para servidores web de alta escala, ferramentas de CLI, bibliotecas embarcadas sem sistema operacional (`no_std`), drivers de *kernel* e módulos WebAssembly.
- Embutir um escalonador assíncrono com *thread pool* e laço de eventos (`epoll`/`kqueue`/`IOCP`) na `std` obrigaria todo projeto a carregar uma decisão opinada de design (single-threaded vs work-stealing, modelo de cancelamento, compatibilidade com `no_std`, política de atualização semântica).

Por isso, a divisão de responsabilidades no ecossistema Rust é deliberada:

| Camada | Quem fornece | O que inclui |
| --- | --- | --- |
| Sintaxe e máquina de estados | Compilador (`rustc`) | Palavras-chave `async`, `.await`, closures assíncronas (`AsyncFn*` na Edição 2024). |
| Contratos básicos | Biblioteca padrão (`std`/`core`) | `Future`, `IntoFuture`, `Poll`, `Context`, `Waker`, `Wake`, `Pin`, `Unpin`, `ready`, `pending`, `poll_fn`. |
| Executor, E/S e temporizadores | Crates da comunidade | `tokio`, `smol`, `embassy` (embarcados), além de utilitários como `futures`. |

Isso traz duas consequências práticas enormes para você no dia a dia:

1. **Não existe `std::net::TcpStream` assíncrono nem `std::time::sleep` assíncrono.** As versões da `std` bloqueiam a *thread* do sistema operacional. Dentro de funções `async`, use as versões não bloqueantes do seu *runtime* (como `tokio::net::TcpStream` e `tokio::time::sleep`).
2. **Interoperabilidade de APIs:** bibliotecas que apenas retornam `impl Future` ou recebem tipos genéricos `F: Future` funcionam em qualquer executor. Já bibliotecas que precisam abrir *sockets* ou criar tarefas em segundo plano (*spawn*) geralmente dependem de um *runtime* específico (mais frequentemente `tokio`).

No Capítulo 17 (`../ch17-00-async-await.md`), você praticou esses conceitos usando o crate didático `trpl` (que encapsula `tokio` e `futures`). Quando partir para projetos reais, você usará diretamente o *runtime* adequado ao seu caso: `tokio` domina aplicações web e serviços de rede; `smol` é mais leve e minimalista para quem prefere menos dependências; `embassy` leva `async`/`await` para microcontroladores sem *heap* nem sistema operacional.

> **Atenção:** misturar chamadas bloqueantes (como `std::thread::sleep` ou leituras grandes de disco síncronas) diretamente dentro de uma tarefa assíncrona trava a *thread* trabalhadora do executor, impedindo dezenas ou milhares de outras tarefas de avançarem. Quando precisar executar algo bloqueante em um código assíncrono, delegue para um *pool* dedicado (como `spawn_blocking` no `tokio`).

## Para saber mais na documentação oficial

- [`std::future`](https://doc.rust-lang.org/std/future/index.html)
- [`std::future::Future`](https://doc.rust-lang.org/std/future/trait.Future.html)
- [`std::future::IntoFuture`](https://doc.rust-lang.org/std/future/trait.IntoFuture.html)
- [`std::future::poll_fn`](https://doc.rust-lang.org/std/future/fn.poll_fn.html)
- [`std::task`](https://doc.rust-lang.org/std/task/index.html)
- [`std::task::Poll`](https://doc.rust-lang.org/std/task/enum.Poll.html)
- [`std::task::Context`](https://doc.rust-lang.org/std/task/struct.Context.html)
- [`std::task::Waker`](https://doc.rust-lang.org/std/task/struct.Waker.html) e [`Wake`](https://doc.rust-lang.org/std/task/trait.Wake.html)
- [`std::pin`](https://doc.rust-lang.org/std/pin/index.html)
- [`std::pin::Pin`](https://doc.rust-lang.org/std/pin/struct.Pin.html) e [`std::pin::pin!`](https://doc.rust-lang.org/std/pin/macro.pin.html)
- [`std::marker::Unpin`](https://doc.rust-lang.org/std/marker/trait.Unpin.html)
