# Threads, Sincronização e Atômicos (`std::thread` e `std::sync`)

Quando um programa Rust executa em paralelo em vários núcleos de CPU, entram em cena duas camadas complementares da biblioteca padrão: o módulo `std::thread`, responsável por criar e coordenar fluxos de execução do sistema operacional, e o módulo `std::sync`, que oferece primitivas seguras para compartilhar dados e sinalizar eventos entre essas *threads*.

No Capítulo 16 (`../ch16-00-concurrency.md`), você conheceu o modelo de concorrência do Rust com `thread::spawn`, canais `mpsc`, `Arc<Mutex<T>>` e os *traits* marcadores `Send` e `Sync`. Aqui, vamos além da introdução: vamos analisar o que acontece por baixo dos panos (incluindo *reordering* de CPU e compilador, *poisoning* e o modelo de memória atômico), conhecer APIs essenciais como `thread::Builder`, `thread::scope`, `RwLock`, `Condvar`, `Barrier`, `OnceLock` e `LazyLock`, e estabelecer critérios práticos para escolher a ferramenta certa em cada cenário.

## Criando Threads {#criando-threads}

Em Rust, a biblioteca padrão implementa *threads* no modelo **1:1**: cada *thread* criada com `std::thread::spawn` corresponde a uma *thread* nativa do sistema operacional. Isso evita o custo de um *runtime* pesado em todo binário Rust, garante previsibilidade de execução e delega o escalonamento ao *kernel*. Em contrapartida, criar dezenas de milhares de *threads* nativas consome bastante memória (cada uma costuma reservar alguns megabytes de *stack*) e sobrecarrega o escalonador; para cargas maciças de E/S concorrente, tarefas assíncronas fazem mais sentido, como veremos no próximo capítulo.

### `thread::spawn`, `JoinHandle` e closures `move`

A assinatura de `thread::spawn` exige que a *closure* passada seja `F: FnOnce() -> T + Send + 'static`. Vale entender cada uma dessas três restrições:

- **`FnOnce() -> T`**: a *thread* executa a função uma única vez e pode devolver um resultado `T`.
- **`Send`**: tudo o que a *closure* captura precisa poder ser transferido com segurança para outra *thread* (por exemplo, `Rc<T>` não é `Send`, então o compilador bloqueia o envio).
- **`'static`**: como a *thread* filha pode viver mais do que a função que a criou, ela não pode guardar referências emprestadas de duração limitada da *stack* atual. É por isso que quase sempre usamos `move || { ... }` para transferir a posse (*ownership*) dos dados para a nova *thread*.

O retorno de `thread::spawn` é um `JoinHandle<T>`. Chamar `handle.join()` bloqueia a *thread* atual até que a *thread* filha termine e devolve `thread::Result<T>` (que é `Result<T, Box<dyn Any + Send + 'static>>`). Se a filha terminou normalmente, você recebe `Ok(valor)`; se entrou em pânico, recebe `Err(payload)` com o valor do pânico, sem derrubar automaticamente o processo inteiro. Se você simplesmente descartar o `JoinHandle` sem chamar `join()`, a *thread* passa a rodar destacada (*detached*): ela continua viva até terminar ou até que a *thread* `main` encerre (o que finaliza abruptamente todas as outras *threads* ainda em execução).

### Consultando paralelismo e pausando com `sleep`

Ao distribuir trabalho intensivo de CPU entre *threads*, criar um número arbitrário (como 100 *threads* em uma máquina de 4 núcleos) apenas aumenta a troca de contexto (*context switch*). Para descobrir uma estimativa portátil da capacidade da máquina (já respeitando limites de contêineres e VMs quando suportado pelo sistema operacional), use `thread::available_parallelism()`, que retorna `io::Result<NonZero<usize>>`. Por se tratar de uma heurística que pode falhar em ambientes restritos, é prática comum aplicar um fallback seguro como `.map(|n| n.get()).unwrap_or(1)`.

Já `thread::sleep(Duration)` suspende a *thread* atual por *pelo menos* o tempo especificado. Ela pode acordar um pouco depois devido à granularidade do escalonador do sistema operacional, portanto nunca dependa de `sleep` para sincronização precisa entre *threads*. Para sincronização real, use canais, `Condvar`, `Barrier` ou *join*.

### Armazenamento local por thread com `thread_local!`

Às vezes você quer um estado que pareça global, mas sem compartilhamento nem disputa de *lock* entre *threads* (um gerador de números aleatórios por *thread*, um buffer reutilizável ou um identificador de rastreamento). A macro `thread_local!` declara uma variável `LocalKey<T>` que cria uma instância independente para cada *thread* na primeira vez que ela é acessada.

Como o acesso dentro da mesma *thread* é exclusivo, é comum combinar `thread_local!` com `Cell<T>` ou `RefCell<T>` para mutabilidade interior sem nenhum custo de sincronização entre núcleos. O acesso é feito pelo método `.with(|valor| ...)` (ou `.with_borrow` / `.with_borrow_mut` quando o tipo interno é `RefCell<T>`).

> **Atenção:** o código de inicialização de `thread_local!` é executado de forma preguiçosa (*lazy*) por *thread*, e os destrutores (`Drop`) são executados quando a *thread* termina. Porém, na *thread* principal ou em `thread::scope`, não assuma uma ordem rígida de destruição entre múltiplas variáveis locais de *thread*.

```rust
use std::cell::Cell;
use std::thread;
use std::time::Duration;

thread_local! {
    // Cada thread recebe seu próprio contador independente, inicializado com 0.
    static PASSOS_LOCAIS: Cell<u32> = const { Cell::new(0) };
}

fn registrar_passo(qtd: u32) -> u32 {
    PASSOS_LOCAIS.with(|contador| {
        let novo = contador.get() + qtd;
        contador.set(novo);
        novo
    })
}

fn main() {
    let nucleos = thread::available_parallelism()
        .map(|n| n.get())
        .unwrap_or(1);
    assert!(nucleos >= 1);

    let mensagem = String::from("processado");
    let h1 = thread::spawn(move || {
        let _ = registrar_passo(1);
        thread::sleep(Duration::from_millis(5));
        let total = registrar_passo(2);
        format!("{mensagem} na thread 1: {total} passos")
    });

    // Na thread principal, PASSOS_LOCAIS começa em 0 e não sofre interferência de h1.
    let passos_main = registrar_passo(10);
    assert_eq!(passos_main, 10);

    let saida = h1.join().expect("a thread 1 não deveria entrar em pânico");
    assert_eq!(saida, "processado na thread 1: 3 passos");
}
```

## Configurando Threads com `Builder` {#configurando-threads-com-builder}

A função `thread::spawn` é um atalho conveniente, mas tem duas limitações em código de produção: ela não dá nome à *thread* e **entra em pânico** se o sistema operacional falhar ao criar a *thread* (por exemplo, ao atingir o limite de processos/threads do sistema ou ficar sem memória).

Para ter controle fino, use `thread::Builder`:

1. **`.name(String)`**: define um nome visível em mensagens de pânico, *debuggers* (`gdb`, `lldb`) e ferramentas de perfilamento. Identificar *threads* como `"worker-http-1"` ou `"gravador-log"` economiza horas durante depuração.
2. **`.stack_size(usize)`**: ajusta o tamanho da *stack* em bytes. O padrão costuma ser suficiente para a maioria dos programas, mas algoritmos profundamente recursivos podem exigir mais espaço, enquanto sistemas com muitas *threads* simples podem economizar memória virtual reduzindo esse valor. O sistema operacional pode arredondar o número para múltiplos de página de memória.
3. **`.spawn(f)`**: retorna `io::Result<JoinHandle<T>>` em vez de `JoinHandle<T>`, permitindo tratar falhas de criação de forma recuperável.

Também vale lembrar que você pode inspecionar o objeto `Thread` (via `thread::current()` dentro da *thread* ou `handle.thread()` a partir de fora) para consultar `name()` e `id()`.

> **Nota:** em alguns sistemas operacionais (como Linux), o nome da *thread* é truncado pelo *kernel* (geralmente em 15 bytes úteis), embora `thread::current().name()` preserve o nome completo armazenado pela biblioteca padrão do Rust.

```rust
use std::io;
use std::thread;

fn executar_com_builder() -> io::Result<u64> {
    let builder = thread::Builder::new()
        .name("calculo-fatorial".into())
        .stack_size(2 * 1024 * 1024); // 2 MiB de stack

    let handle = builder.spawn(|| {
        let atual = thread::current();
        assert_eq!(atual.name(), Some("calculo-fatorial"));
        (1..=10u64).product::<u64>()
    })?;

    Ok(handle.join().expect("pânico na thread nomeada"))
}

fn main() {
    let resultado = executar_com_builder().expect("falha ao criar thread");
    assert_eq!(resultado, 3_628_800);
}
```

## Threads com Escopo (`thread::scope`) {#scoped-threads}

Uma das maiores frustrações de quem começa em Rust concorrente é tentar ler um vetor local em duas *threads* e receber o erro de que o borrow precisa ser `'static`. Antes do Rust 1.63, você precisava envolver dados imutáveis apenas em `Arc<T>` ou cloná-los mesmo sabendo que a função `main` esperaria todas as *threads* terminarem antes de retornar.

`thread::scope` resolve exatamente esse problema com segurança garantida em tempo de compilação. A assinatura simplificada é:

```text
pub fn scope<'env, F, T>(f: F) -> T
where
    F: for<'scope> FnOnce(&'scope std::thread::Scope<'scope, 'env>) -> T,
```

A ideia é direta: todas as *threads* criadas por meio de `s.spawn(...)` dentro do bloco `thread::scope(|s| { ... })` são **automaticamente aguardadas (*joined*)** antes de `thread::scope` retornar. Como o compilador tem a garantia de que nenhuma *thread* do escopo sobreviverá ao lifetime `'env` das variáveis definidas fora da chamada, essas *threads* podem:

- emprestar referências imutáveis (`&T`) de dados na *stack* sem `Arc` e sem cópias;
- emprestar referências mutáveis exclusivas (`&mut T`) para fatias disjuntas (como as geradas por `slice::chunks_mut` ou `split_at_mut`), permitindo paralelismo de dados sem `Mutex`!

A única atenção extra diz respeito a pânicos: se você não chamar `.join()` manualmente em um `ScopedJoinHandle` e alguma *thread* do escopo entrar em pânico, `thread::scope` propagará o pânico ao finalizar o escopo. Se quiser recuperar ou inspecionar pânicos individualmente, guarde os *handles* e chame `join()` antes do fim do bloco.

```rust
use std::thread;

fn main() {
    let constantes = vec![10, 20, 30, 40];
    let mut resultados = vec![0; constantes.len()];
    let mut soma_total = 0;

    // Nenhuma alocação em Arc e nenhuma clonagem: tudo é emprestado da stack!
    thread::scope(|s| {
        let (esquerda, direita) = resultados.split_at_mut(2);
        let dados_esq = &constantes[..2];
        let dados_dir = &constantes[2..];

        // `move` aqui move apenas as referências (fatias), não os vetores originais!
        s.spawn(move || {
            for (destino, origem) in esquerda.iter_mut().zip(dados_esq) {
                *destino = origem * 2;
            }
        });

        s.spawn(move || {
            for (destino, origem) in direita.iter_mut().zip(dados_dir) {
                *destino = origem * 3;
            }
        });

        // Enquanto o escopo não fecha, só podemos ler o que foi emprestado com &
        // ou usar variáveis disjuntas como `soma_total` na própria thread atual.
        soma_total = constantes.iter().sum();
    }); // Aqui ambas as threads já terminaram com garantia absoluta.

    assert_eq!(resultados, vec![20, 40, 90, 120]);
    assert_eq!(soma_total, 100);
}
```

> **Dica:** dentro de `thread::scope`, também existe `thread::Builder::new().name(...).spawn_scoped(s, || ...)` quando você quer combinar nomes ou tamanho de *stack* personalizados com empréstimos não-`'static`.

## `Arc`, `Mutex`, `RwLock`, `Condvar` e `Barrier` {#arc-mutex-e-rwlock}

Por que precisamos de primitivas de sincronização se o acesso à memória parece seguir a ordem em que escrevemos o código? Como explica a documentação de `std::sync`, três fatores quebram a ilusão de execução estritamente sequencial:

1. **Otimizações do compilador**: o compilador pode reordenar leituras e escritas ou manter valores em registradores desde que o efeito visível em uma única *thread* permaneça igual.
2. **Execução fora de ordem na CPU**: processadores modernos executam múltiplas instruções simultaneamente e reordenam acessos em *buffers* de escrita.
3. **Caches por núcleo**: uma escrita feita no núcleo 1 pode não aparecer imediatamente no cache do núcleo 2 sem uma barreira ou operação de sincronização.

Em Rust, tentar compartilhar uma variável global mutável (`static mut`) exige `unsafe` justamente porque leituras e escritas concorrentes sem sincronização constituem *data race* e comportamento indefinido (*undefined behavior*). As primitivas de `std::sync` empacotam essas garantias em APIs seguras.

### `Arc<T>`: posse compartilhada entre threads

`Arc<T>` (*Atomically Reference Counted*) é o equivalente *thread-safe* de `Rc<T>`. Toda vez que você chama `Arc::clone(&x)`, um contador atômico de referências é incrementado; quando um clone sai de escopo, o contador é decrementado, e o valor interno é liberado apenas quando chega a zero.

Cuidados importantes:
- `Arc<T>` só implementa `Send + Sync` se `T: Send + Sync`. Ele fornece compartilhamento, não mutabilidade.
- O custo extra em relação a `Rc<T>` é o uso de instruções atômicas no incremento/decremento, que pode gerar contenção se muitas *threads* clonarem e descartarem o mesmo `Arc` em laços muito apertados. Em contrapartida, ler através de `&T` depois que o `Arc` está em mãos não tem custo atômico.
- Assim como `Rc<T>`, ciclos de `Arc` vazam memória; use `std::sync::Weak<T>` (`Arc::downgrade`) para quebrar referências cíclicas.

### `Mutex<T>` e o conceito de *poisoning*

`Mutex<T>` garante exclusão mútua: apenas uma *thread* por vez consegue obter o `MutexGuard<T>` retornado por `lock()`. Diferentemente de C ou Java, onde o *mutex* fica separado dos dados e você precisa lembrar de travá-lo, no Rust o dado `T` mora **dentro** do `Mutex<T>`, tornando impossível acessá-lo sem adquirir o cadeado. O *guard* implementa `DerefMut` e `Drop`, liberando o cadeado automaticamente ao sair de escopo.

Por que `lock()` retorna `LockResult<MutexGuard<'_, T>>` em vez de apenas `MutexGuard<'_, T>`? Por causa do ***poisoning* (envenenamento)**. Se uma *thread* entrar em pânico enquanto segura o `MutexGuard<T>`, o dado protegido pode ter ficado em um estado inconsistente (por exemplo, um vetor pela metade durante uma atualização de invariante). Para evitar que outras *threads* leiam silenciosamente dados corrompidos, o `Mutex` marca a si mesmo como *poisoned* e passa a retornar `Err(PoisonError)` nas próximas chamadas a `lock()`.

Na prática, você tem duas posturas diante de `PoisonError`:
- Se não houver estratégia segura de recuperação (o caso mais comum em aplicações simples), use `.expect("mutex envenenado")` para propagar a falha rapidamente.
- Se você souber que a invariante não foi quebrada ou puder restaurá-la manualmente, recupere o *guard* com `.unwrap_or_else(|e| e.into_inner())` (e, se apropriado, limpe a marca com `clear_poison()`).

> **Atenção:** `Mutex` não é reentrante! Se a mesma *thread* chamar `lock()` duas vezes seguidas sem soltar o primeiro `MutexGuard`, ela travará em *deadlock* consigo mesma. Use blocos `{ ... }` ou `drop(guard)` para encurtar o tempo de bloqueio.

### `RwLock<T>`: múltiplos leitores ou um escritor

Enquanto o `Mutex<T>` serializa todas as operações, o `RwLock<T>` permite:
- **múltiplas leituras simultâneas** via `read()` (retornando `RwLockReadGuard<T>`, que só implementa `Deref`), ou
- **uma única escrita exclusiva** via `write()` (retornando `RwLockWriteGuard<T>`).

Quando usar `RwLock` em vez de `Mutex`? Quando o dado é lido com muita frequência por várias *threads* e alterado raramente (por exemplo, uma tabela de configuração em memória ou um cache de rotas). Se houver muitas escritas ou se a seção crítica for muito curta (como incrementar um inteiro), `Mutex` costuma ser mais rápido porque o controle de contadores de leitores e escritores do `RwLock` tem mais *overhead* e pode sofrer de *starvation* (leitores ou escritores esperando indefinidamente, dependendo da implementação do sistema operacional).

Assim como `Mutex`, `RwLock` exige `T: Send` e, para compartilhar `&RwLock<T>` entre *threads* (`Sync`), exige `T: Send + Sync` (porque várias *threads* podem obter `&T` ao mesmo tempo via `read()`). Ele também utiliza o mesmo mecanismo de *poisoning*.

### `Condvar`: esperando por uma condição sem desperdício de CPU

Imagine uma *thread* que precisa aguardar até que uma fila deixe de estar vazia. Fazer um `loop` travando e destravando o `Mutex` queima 100% de CPU (*busy waiting*). `Condvar` (variável de condição) resolve isso permitindo que a *thread* durma até ser notificada por outra *thread*, sempre em par com um `Mutex`.

O detalhe mais importante ao usar `Condvar` é **sempre testar a condição dentro de um `while`**, nunca em um `if`. Sistemas operacionais permitem *despertares espúrios* (*spurious wakeups*), ou outra *thread* pode consumir o recurso antes que a *thread* acordada retome o *mutex*. O método `wait_while` da `std` já encapsula esse padrão corretamente.

### `Barrier`: ponto de encontro entre threads

Uma `Barrier::new(n)` cria um ponto de sincronização onde `n` *threads* precisam chamar `wait()` antes que qualquer uma delas prossiga para a próxima fase. É muito útil em algoritmos iterativos divididos em etapas (simulações, processamento em lote por fases). Uma única *thread* dentre as `n` recebe `BarrierWaitResult::is_leader() == true`, o que permite eleger uma coordenadora para consolidar resultados da etapa sem precisar de *lock* extra.

```rust
use std::sync::{Arc, Barrier, Condvar, Mutex, RwLock};
use std::thread;

fn main() {
    // 1. Mutex: estado mutável protegido com escopo curto.
    let contador = Arc::new(Mutex::new(0usize));
    thread::scope(|s| {
        for _ in 0..4 {
            let c = Arc::clone(&contador);
            s.spawn(move || {
                for _ in 0..100 {
                    *c.lock().unwrap() += 1;
                }
            });
        }
    });
    assert_eq!(*contador.lock().unwrap(), 400);

    // 2. RwLock: vários leitores simultâneos e atualização rara.
    let config = Arc::new(RwLock::new(String::from("v1")));
    thread::scope(|s| {
        for _ in 0..3 {
            let cfg = Arc::clone(&config);
            s.spawn(move || {
                let versao = cfg.read().unwrap();
                assert!(versao.starts_with('v'));
            });
        }
    });
    *config.write().unwrap() = String::from("v2");
    assert_eq!(*config.read().unwrap(), "v2");

    // 3. Condvar: espera eficiente por mudança de estado.
    let par = Arc::new((Mutex::new(false), Condvar::new()));
    let par_produtor = Arc::clone(&par);
    let produtor = thread::spawn(move || {
        let (lock, cvar) = &*par_produtor;
        let mut pronto = lock.lock().unwrap();
        *pronto = true;
        cvar.notify_one();
    });
    {
        let (lock, cvar) = &*par;
        let mut pronto = lock.lock().unwrap();
        // wait_while libera o lock enquanto dorme e reavalia a condição ao acordar.
        pronto = cvar.wait_while(pronto, |estado| !*estado).unwrap();
        assert!(*pronto);
    }
    produtor.join().unwrap();

    // 4. Barrier: sincronizando 3 threads em duas fases.
    let barreira = Arc::new(Barrier::new(3));
    let lideres = Arc::new(Mutex::new(0usize));
    thread::scope(|s| {
        for _ in 0..3 {
            let b = Arc::clone(&barreira);
            let l = Arc::clone(&lideres);
            s.spawn(move || {
                let res = b.wait();
                if res.is_leader() {
                    *l.lock().unwrap() += 1;
                }
            });
        }
    });
    // Exatamente uma thread é eleita líder por geração da barreira.
    assert_eq!(*lideres.lock().unwrap(), 1);
}
```

## `OnceLock` e `LazyLock` {#oncelock-e-lazylock}

Por muito tempo, quem precisava de um `static` inicializado dinamicamente em Rust (como um `HashMap` de lookup ou uma configuração carregada do ambiente) recorria a crates externos como `lazy_static` ou `once_cell`. Hoje a biblioteca padrão oferece duas primitivas diretas, seguras entre *threads* e usáveis em `static`: `OnceLock<T>` (estabilizado no Rust 1.70) e `LazyLock<T>` (estabilizado no Rust 1.80).

Ambas garantem que a inicialização aconteça uma única vez, mesmo que múltiplas *threads* acessem o valor ao mesmo tempo (as demais ficam bloqueadas até a vencedora concluir), e depois permitem leituras rápidas via `&T` sem `Mutex`.

| Critério | `LazyLock<T, F>` | `OnceLock<T>` |
| --- | --- | --- |
| Forma de uso | Recebe a *closure* de inicialização na criação (`LazyLock::new(\|\| ...)`). | Nasce vazio (`OnceLock::new()`) e é preenchido depois com `get_or_init` ou `set`. |
| Entradas externas | Não aceita parâmetros extras no momento do acesso. | Aceita parâmetros na chamada a `get_or_init(\|\| construir(arg))` ou `set(valor)`. |
| Ergonomia de leitura | Implementa `Deref<Target = T>`, parecendo uma referência comum. | `get()` retorna `Option<&T>` (permite checar se já foi inicializado sem forçar criação). |
| Se a inicialização entrar em pânico | Fica **envenenado de forma irrecuperável**: todo acesso futuro entra em pânico. | **Nunca fica envenenado**: permanece vazio e outra tentativa pode inicializá-lo. |

> **Nota:** itens `static` em Rust **não executam `Drop`** quando o programa termina. Isso é intencional porque o sistema operacional libera a memória do processo mais rápido no encerramento, mas ferramentas como Valgrind podem apontar esses blocos como vazamentos esperados.

Quando escolher cada um? Use `LazyLock` quando o valor depende apenas de constantes ou do ambiente global (por exemplo, uma tabela pré-calculada). Use `OnceLock` quando o valor chega depois da inicialização do programa (como argumentos da CLI em `main`) ou quando você precisa saber se ele já foi definido sem disparar a inicialização.

```rust
use std::collections::HashMap;
use std::sync::{LazyLock, OnceLock};
use std::thread;

static TABELA_PORTAS: LazyLock<HashMap<&'static str, u16>> = LazyLock::new(|| {
    let mut m = HashMap::new();
    m.insert("http", 80);
    m.insert("https", 443);
    m.insert("ssh", 22);
    m
});

static APP_ID: OnceLock<String> = OnceLock::new();

fn main() {
    // LazyLock inicializa automaticamente no primeiro deref (aqui, via .get).
    assert_eq!(TABELA_PORTAS.get("https"), Some(&443));

    // OnceLock começa vazio.
    assert!(APP_ID.get().is_none());

    // Várias threads podem chamar get_or_init; exatamente uma inicializa o valor.
    thread::scope(|s| {
        for i in 0..4 {
            s.spawn(move || {
                let id = APP_ID.get_or_init(|| format!("app-instancia-{i}"));
                assert!(id.starts_with("app-instancia-"));
            });
        }
    });

    // Tentar gravar novamente com set() falha e devolve o valor rejeitado.
    assert_eq!(APP_ID.set(String::from("outro")), Err(String::from("outro")));
    assert!(APP_ID.get().is_some());
}
```

## Canais `mpsc` {#canais-mpsc}

O módulo `std::sync::mpsc` significa *multiple producer, single consumer* (múltiplos produtores, um único consumidor). Ele permite trocar mensagens transferindo a posse (*ownership*) dos dados em vez de compartilhar memória com *locks*.

A biblioteca padrão oferece dois tipos principais de canal:

1. **`mpsc::channel::<T>()` (assíncrono e ilimitado)**: retorna `(Sender<T>, Receiver<T>)`. O método `tx.send(msg)` nunca bloqueia aguardando espaço porque o *buffer* interno cresce dinamicamente conforme chegam mensagens.
   - **Armadilha comum:** se os produtores geram dados mais rápido do que o consumidor consegue processar, a memória cresce sem limite até esgotar a RAM! Use `channel` quando o volume for controlado ou garantidamente finito.
2. **`mpsc::sync_channel::<T>(bound)` (síncrono e limitado)**: retorna `(SyncSender<T>, Receiver<T>)`. Ele possui um *buffer* com capacidade fixa `bound`. Quando o *buffer* enche, `tx.send(msg)` **bloqueia** o produtor até o consumidor retirar um item, criando contrapressão (*backpressure*) natural para equilibrar produtor e consumidor.
   - **Caso especial `bound = 0`**: forma um canal de encontro (*rendezvous*). Não existe *buffer*: `send` só retorna quando o consumidor executa `recv` exatamente naquele instante.

Tanto `Sender` quanto `SyncSender` implementam `Clone` (para múltiplos produtores), mas `Receiver` não pode ser clonado. Quando você precisa de *feedback* de erro sem bloquear no `sync_channel`, existe `try_send`, que retorna `Err(TrySendError::Full(msg))` se o *buffer* estiver cheio ou `Err(TrySendError::Disconnected(msg))` se o consumidor tiver sido descartado.

> **Dica:** lembre-se de que iterar sobre `for msg in rx` só termina quando **todos** os `Sender` (ou `SyncSender`) forem descartados (`drop`). Se você mantiver uma cópia original de `tx` viva na mesma *thread* que consome `rx`, o programa travará para sempre esperando novas mensagens.

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    // Canal limitado a 2 mensagens por vez (backpressure automático).
    let (tx, rx) = mpsc::sync_channel::<String>(2);

    // O buffer tem 2 vagas, então essas duas chamadas retornam imediatamente.
    tx.send(String::from("tarefa-1")).unwrap();
    tx.send(String::from("tarefa-2")).unwrap();

    // A terceira falharia em try_send porque o buffer está cheio.
    assert!(matches!(
        tx.try_send(String::from("tarefa-3")),
        Err(mpsc::TrySendError::Full(_))
    ));

    let produtor = thread::spawn(move || {
        // Como tx foi movido para cá, esta chamada bloqueia até o consumidor ler.
        tx.send(String::from("tarefa-3")).unwrap();
        // Ao fim da closure, tx é descartado e fecha o canal.
    });

    let recebidas: Vec<String> = rx.iter().collect();
    produtor.join().unwrap();

    assert_eq!(recebidas, vec!["tarefa-1", "tarefa-2", "tarefa-3"]);
}
```

## Operações Atômicas (`std::sync::atomic`) {#operacoes-atomicas-stdsyncatomic}

No nível mais baixo de `std::sync`, o módulo `std::sync::atomic` fornece versões atômicas de tipos primitivos como `AtomicBool`, `AtomicUsize`, `AtomicI64`, `AtomicPtr<T>`, entre outros. Elas são os blocos de construção usados internamente por `Arc`, `Mutex` e `OnceLock`.

Diferentemente de um `Mutex`, operações atômicas não colocam a *thread* para dormir no sistema operacional: elas compilam diretamente para instruções especiais do processador (como `lock xadd` ou `cmpxchg` em x86_64) que garantem que a leitura, escrita ou atualização seja indivisível. Além disso, tipos atômicos implementam `Sync` e têm construtores `const fn`, permitindo armazená-los diretamente em `static` ou dentro de um `Arc`.

### Principais operações

- **`load(ordering)`** e **`store(val, ordering)`**: leitura e escrita atômica simples.
- **`fetch_add` / `fetch_sub` / `fetch_or` / `fetch_and`**: modificações *read-modify-write* que devolvem o valor **anterior** à operação.
- **`swap(val, ordering)`**: grava um novo valor e devolve o antigo.
- **`compare_exchange(current, new, success, failure)`**: o clássico CAS (*compare-and-swap*). Se o valor atual for igual a `current`, grava `new` e retorna `Ok(current)`; caso contrário, não modifica a memória e retorna `Err(valor_encontrado)`. É a base de algoritmos *lock-free*. (Existe também `compare_exchange_weak`, que pode falhar esporadicamente em arquiteturas como ARM, sendo mais rápido quando já está dentro de um `loop`.)

> **Atenção:** `compare_exchange` recebe **dois** `Ordering`: um para sucesso (`success`, que lê e escreve) e outro para falha (`failure`, que apenas lê e portanto não pode ser `Release` nem `AcqRel`).

### Entendendo `Ordering` de forma intuitiva

Em Rust, o modelo de memória atômico segue as regras do C++20 (sem `consume`): acessos não sincronizados onde ao menos um é escrita e não atômico configuram *data race* (comportamento indefinido). O enum `Ordering` diz ao compilador e à CPU quais restrições de reordenação existem *em torno* daquela operação atômica, garantindo visibilidade entre *threads*:

| `Ordering` | Onde pode ser usado | O que garante na prática |
| --- | --- | --- |
| `Relaxed` | Qualquer operação | Garante atomicidade apenas naquela variável isolada. Não impõe ordem em relação a outras leituras ou escritas na memória. |
| `Release` | Escritas (`store`) e RMW | "Publica" alterações: nenhuma escrita ou leitura feita **antes** desta operação pode ser movida para **depois** dela. |
| `Acquire` | Leituras (`load`) e RMW | "Recebe" alterações: quando lê um valor gravado com `Release` (ou mais forte) por outra *thread*, garante que você enxerga todas as escritas feitas **antes** daquele `Release`. |
| `AcqRel` | Apenas operações RMW (`fetch_add`, `compare_exchange`) | Combina `Acquire` na parte de leitura e `Release` na parte de escrita. |
| `SeqCst` | Qualquer operação | Faz tudo o que `Acquire`/`Release`/`AcqRel` fazem, mais uma garantia adicional: **todas** as *threads* concordam sobre uma única ordem global total de todas as operações `SeqCst`. |

Um erro sutil muito comum é usar `Release` em `fetch_add` achando que a leitura também será sincronizada, ou usar `Acquire` em `swap` achando que a escrita publicará dados. Conforme a documentação oficial, nesses casos a metade oposta cai para `Relaxed`. Por isso, operações combinadas de leitura e escrita usam `AcqRel` (ou `SeqCst`).

### Regra prática para escolher `Ordering`

Se você não está escrevendo código *lock-free* crítico onde cada ciclo de CPU foi medido com *benchmarks* e testado em hardware ARM/RISC-V:

1. **Comece com `Mutex` ou canais.** Atômicos são ótimos para *flags* simples, contadores e métricas, mas difíceis de compor quando há duas ou mais variáveis com invariantes entre si.
2. **Para contadores independentes** (ex.: contar requisições atendidas sem depender de outros dados), `Ordering::Relaxed` é correto e rápido.
3. **Para sinalizar "pronto" publicando dados** (produtor grava dados e seta `AtomicBool`; consumidor lê `AtomicBool` e então lê os dados), use o par **`Release`** na escrita da *flag* e **`Acquire`** na leitura.
4. **Na dúvida, use `Ordering::SeqCst`.** Em processadores x86_64 o custo extra em leituras é frequentemente pequeno, e o modelo mental de ordem global total reduz drasticamente bugs invisíveis de reordenação.

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
use std::thread;

fn main() {
    // 1. Contador de estatísticas: apenas atomicidade isolada basta (Relaxed).
    let requisicoes = Arc::new(AtomicUsize::new(0));
    thread::scope(|s| {
        for _ in 0..4 {
            let r = Arc::clone(&requisicoes);
            s.spawn(move || {
                for _ in 0..250 {
                    // fetch_add retorna o valor anterior; o resultado final é 1000.
                    r.fetch_add(1, Ordering::Relaxed);
                }
            });
        }
    });
    assert_eq!(requisicoes.load(Ordering::Relaxed), 1000);

    // 2. compare_exchange: atualização segura sem Mutex (ex.: reservar limite máximo).
    let saldo = AtomicUsize::new(50);
    let atualizacao = saldo.compare_exchange(
        50,
        80,
        Ordering::AcqRel,
        Ordering::Acquire,
    );
    assert_eq!(atualizacao, Ok(50));
    assert_eq!(saldo.load(Ordering::Acquire), 80);

    // Falha porque o valor atual é 80, não 50.
    let falha = saldo.compare_exchange(50, 100, Ordering::AcqRel, Ordering::Acquire);
    assert_eq!(falha, Err(80));

    // 3. Par Release/Acquire: publicando um sinal entre threads.
    let pronto = Arc::new(AtomicBool::new(false));
    let pronto_clone = Arc::clone(&pronto);

    let t = thread::spawn(move || {
        // Quando outra thread ler `true` com Acquire, tudo antes deste Release será visível.
        pronto_clone.store(true, Ordering::Release);
    });

    while !pronto.load(Ordering::Acquire) {
        thread::yield_now();
    }
    t.join().unwrap();
}
```

## Para saber mais na documentação oficial

- [`std::thread`](https://doc.rust-lang.org/std/thread/index.html)
- [`std::thread::Builder`](https://doc.rust-lang.org/std/thread/struct.Builder.html)
- [`std::thread::scope`](https://doc.rust-lang.org/std/thread/fn.scope.html)
- [`std::thread::available_parallelism`](https://doc.rust-lang.org/std/thread/fn.available_parallelism.html)
- [`std::thread_local!`](https://doc.rust-lang.org/std/macro.thread_local.html)
- [`std::sync`](https://doc.rust-lang.org/std/sync/index.html)
- [`std::sync::Arc`](https://doc.rust-lang.org/std/sync/struct.Arc.html)
- [`std::sync::Mutex`](https://doc.rust-lang.org/std/sync/struct.Mutex.html)
- [`std::sync::RwLock`](https://doc.rust-lang.org/std/sync/struct.RwLock.html)
- [`std::sync::Condvar`](https://doc.rust-lang.org/std/sync/struct.Condvar.html)
- [`std::sync::Barrier`](https://doc.rust-lang.org/std/sync/struct.Barrier.html)
- [`std::sync::OnceLock`](https://doc.rust-lang.org/std/sync/struct.OnceLock.html)
- [`std::sync::LazyLock`](https://doc.rust-lang.org/std/sync/struct.LazyLock.html)
- [`std::sync::mpsc::channel`](https://doc.rust-lang.org/std/sync/mpsc/fn.channel.html) e [`sync_channel`](https://doc.rust-lang.org/std/sync/mpsc/fn.sync_channel.html)
- [`std::sync::atomic`](https://doc.rust-lang.org/std/sync/atomic/index.html) e [`Ordering`](https://doc.rust-lang.org/std/sync/atomic/enum.Ordering.html)
