# Iteradores (`std::iter`)

Se existe um recurso que define o estilo idiomático do Rust moderno, esse recurso é o sistema de iteradores. Em vez de escrever laços manuais cheios de índices temporários e vetores intermediários, você compõe pipelines declarativos de transformações que o compilador otimiza até ficar tão rápido quanto (ou até mais rápido que) um laço escrito à mão.

O coração do módulo `std::iter` é o trait `Iterator`. Na sua essência, ele precisa apenas de um tipo associado e de um método obrigatório:

```rust,no_run
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
}
```

A cada chamada a `next(&mut self)`, o iterador devolve `Some(item)` enquanto houver elementos e `None` quando a sequência acabar. Todos os outros dezenas de métodos (como `map`, `filter`, `fold` e `collect`) têm implementações padrão construídas sobre `next`, então você os ganha automaticamente.

> **Nota:** o módulo `std::iter` se organiza em três blocos: *traits* (como `Iterator`, `IntoIterator`, `FromIterator`, `DoubleEndedIterator`), *funções* geradoras (como `once`, `repeat`, `from_fn` e `successors`) e *structs* que representam o retorno de cada adaptador (`Map`, `Filter`, `Zip` e assim por diante).

## As três formas de iterar {#as-tres-formas-de-iterar}

Quase todas as coleções da biblioteca padrão oferecem três métodos para criar iteradores, correspondendo diretamente às três formas de *ownership* em Rust:

1. **`iter()`:** itera sobre referências imutáveis (`&T`). A coleção continua intacta e disponível depois.
2. **`iter_mut()`:** itera sobre referências mutáveis (`&mut T`). Permite alterar os elementos diretamente dentro da coleção.
3. **`into_iter()`:** consome a coleção e itera sobre os valores por posse (`T`). Depois disso, a coleção original não pode mais ser usada.

Nem toda coleção oferece os três métodos. `HashSet` e `BTreeSet`, por exemplo, não fornecem `iter_mut()`, porque alterar o valor de um elemento no local poderia mudar seu *hash* ou sua ordenação e deixar o conjunto inconsistente.

### Como o laço `for` usa `IntoIterator` nos bastidores

Quando você escreve `for x in valores`, o Rust não tem mágica especial para `Vec` ou arrays: `for` é apenas açúcar sintático para o trait `IntoIterator`. O compilador expande o laço:

```rust
fn main() {
    let valores = vec![1, 2, 3];
    for x in valores {
        assert!((1..=3).contains(&x));
    }
}
```

para algo equivalente a:

```rust
fn main() {
    let valores = vec![1, 2, 3];
    let mut iter = IntoIterator::into_iter(valores);
    loop {
        let x = match iter.next() {
            Some(val) => val,
            None => break,
        };
        assert!((1..=3).contains(&x));
    }
}
```

Dois detalhes tornam isso extremamente ergonômico:

- **Todo `Iterator` implementa `IntoIterator` retornando a si mesmo** (`impl<I: Iterator> IntoIterator for I`), por isso qualquer adaptador (como `v.iter().filter(...)`) funciona direto em um `for`.
- **Referências a coleções também implementam `IntoIterator`**: para uma coleção `C`, `&C` costuma delegar para `iter()`, e `&mut C` delega para `iter_mut()`.

```rust
fn main() {
    let mut valores = vec![10, 20, 30];

    // Equivale a `valores.iter_mut()`: empresta mutavelmente
    for x in &mut valores {
        *x += 1;
    }

    // Equivale a `valores.iter()`: empresta imutavelmente
    let mut soma = 0;
    for x in &valores {
        soma += *x;
    }
    assert_eq!(soma, 63);
    // `valores` continua vivo e intacto!
    assert_eq!(valores, vec![11, 21, 31]);

    // `for x in valores` chama `into_iter()` e move o vetor
    let mut total = 0;
    for x in valores {
        total += x;
    }
    assert_eq!(total, 63);
    // A partir daqui, usar `valores` seria erro de compilação!
}
```

## Preguiça (*laziness*) e o aviso `#[must_use]` {#preguica-laziness}

Em Rust, iteradores e adaptadores são **preguiçosos** (*lazy*). Criar uma cadeia de `map`, `filter` e `take` não executa absolutamente nada e não aloca nenhuma coleção intermediária: apenas monta uma estrutura leve descrevendo a receita de transformação. Os elementos só começam a ser processados um por um quando algum **consumidor** (como `for`, `collect`, `sum` ou `next`) puxa o primeiro item.

É por isso que o código abaixo é uma armadilha clássica para quem tenta usar `map` apenas por efeitos colaterais:

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    let mut executado = false;

    // Nada acontece! O iterador nunca é consumido.
    let _ = v.iter().map(|_| {
        executado = true;
    });

    assert!(!executado);
}
```

Se você omitir o `let _ =`, o compilador ajuda imediatamente graças ao atributo `#[must_use]` presente nos adaptadores e no trait `Iterator`, emitindo o aviso:

```text
warning: unused result that must be used: iterators are lazy and do nothing unless consumed
```

Quando a sua intenção for executar um efeito colateral em cada item (como imprimir ou enviar para um canal), use um laço `for` ou o consumidor `for_each`:

```rust
fn main() {
    let v = vec![1, 2, 3];
    let mut vistos = Vec::new();

    v.iter().for_each(|&x| vistos.push(x * 10));
    assert_eq!(vistos, vec![10, 20, 30]);
}
```

A grande vantagem da preguiça é a eficiência: cada elemento atravessa todos os estágios do pipeline em sequência, direto nos registradores da CPU, e estágios como `take(3)` fazem o iterador parar assim que três itens saem, sem nunca desperdiçar trabalho no restante dos dados.

## Adaptadores essenciais {#adaptadores-essenciais}

Adaptadores são métodos que recebem um `Iterator` e devolvem **outro `Iterator`**. Eles permitem compor transformações complexas como blocos de montar. (Como nota de segurança da documentação oficial: se a *closure* de um adaptador entrar em pânico, o iterador permanece seguro em memória, mas seu estado interno passa a ser não especificado.)

A tabela abaixo resume os adaptadores que você mais vai usar no dia a dia:

- **`map(f)`**: transforma cada item `A` em `B`.
- **`filter(pred)`**: mantém apenas os itens para os quais `pred(&item)` retorna `true`.
- **`filter_map(f)`**: combina `filter` e `map` em um passo só; a *closure* retorna `Option<B>`, descartando `None` e desembrulhando `Some(b)`. Muito mais limpo e seguro que `filter(...).map(...unwrap())`.
- **`flat_map(f)`**: transforma cada item em algo iterável (`IntoIterator`) e achata o resultado em uma única sequência.
- **`flatten()`**: remove um nível de aninhamento. Funciona tanto para `Vec<Vec<T>>` quanto para iteradores de `Option<T>` ou `Result<T, E>` (descartando `None`/`Err`).
- **`enumerate()`**: transforma `item` em `(indice, item)`, começando em `0`.
- **`zip(outro)`**: percorre dois iteradores ao mesmo tempo, produzindo pares `(a, b)`. **Armadilha:** `zip` termina assim que o **mais curto** dos dois acabar, descartando silenciosamente o excesso do mais longo.
- **`chain(outro)`**: concatena dois iteradores do mesmo tipo de item em sequência.
- **`take(n)`** e **`skip(n)`**: mantêm apenas os primeiros `n` itens, ou pulam os primeiros `n`.
- **`take_while(pred)`**: mantém itens **enquanto** `pred` retornar `true`. **Armadilha:** ao contrário de `filter`, ele encerra a iteração para sempre no primeiro `false`, mesmo que existam itens válidos depois.
- **`peekable()`**: adiciona o método `.peek()`, que retorna `Option<&Item>` do próximo elemento **sem consumi-lo** (essencial para *parsers* e agrupamentos).
- **`rev()`**: inverte a direção da iteração. Exige que o iterador implemente `DoubleEndedIterator` (o que vale para fatias, `Vec`, intervalos `0..n`, `BTreeMap`, mas não para `HashMap`).
- **`copied()`** e **`cloned()`**: convertem um iterador de referências `&T` em valores `T`. Prefira `copied()` para tipos `Copy` (inteiros, `bool`, `char`) e `cloned()` para tipos `Clone` (como `String`).
- **`inspect(f)`**: chama `f(&item)` para observar cada valor antes de repassá-lo ao próximo estágio. Ótimo para depuração de pipelines (lembrando que continua preguiçoso!).

Vamos ver todos eles em exemplos práticos:

```rust
fn main() {
    // filter_map: converte apenas strings numéricas válidas
    let entradas = ["10", "invalido", "25", "-5", "42"];
    let positivos: Vec<i32> = entradas
        .iter()
        .filter_map(|s| s.parse::<i32>().ok())
        .filter(|&n| n > 0)
        .collect();
    assert_eq!(positivos, vec![10, 25, 42]);

    // flat_map e flatten: achatando estruturas aninhadas e Options
    let frases = ["ola mundo", "rust rapido"];
    let palavras: Vec<&str> = frases.iter().flat_map(|f| f.split_whitespace()).collect();
    assert_eq!(palavras, vec!["ola", "mundo", "rust", "rapido"]);

    let opcionais = [Some(1), None, Some(2), Some(3)];
    let presentes: Vec<i32> = opcionais.into_iter().flatten().collect();
    assert_eq!(presentes, vec![1, 2, 3]);

    // enumerate, zip e chain
    let letras = ["a", "b", "c"];
    let enumeradas: Vec<(usize, &str)> = letras.iter().copied().enumerate().collect();
    assert_eq!(enumeradas, vec![(0, "a"), (1, "b"), (2, "c")]);

    // zip para no iterador mais curto (o 4 é ignorado)
    let pares: Vec<(&str, i32)> = letras.iter().copied().zip([1, 2, 3, 4]).collect();
    assert_eq!(pares, vec![("a", 1), ("b", 2), ("c", 3)]);

    let unido: Vec<i32> = [1, 2].into_iter().chain([3, 4]).collect();
    assert_eq!(unido, vec![1, 2, 3, 4]);

    // take, skip e take_while (note que o 2 final é ignorado!)
    let nums = [1, 2, 3, 10, 2];
    let recorte: Vec<i32> = nums.iter().copied().skip(1).take(2).collect();
    assert_eq!(recorte, vec![2, 3]);

    let enquanto_menor: Vec<i32> = nums.iter().copied().take_while(|&n| n < 5).collect();
    assert_eq!(enquanto_menor, vec![1, 2, 3]);

    // peekable: espia o próximo elemento sem consumir
    let mut it = [10, 20].into_iter().peekable();
    assert_eq!(it.peek(), Some(&10));
    assert_eq!(it.next(), Some(10));
    assert_eq!(it.peek(), Some(&20));

    // rev, cloned e inspect
    let nomes = [String::from("ana"), String::from("beto")];
    let mut log = Vec::new();
    let invertidos: Vec<String> = nomes
        .iter()
        .rev()
        .inspect(|n| log.push(n.len()))
        .cloned()
        .collect();
    assert_eq!(invertidos, vec!["beto", "ana"]);
    assert_eq!(log, vec![4, 3]);
}
```

## Consumidores essenciais {#consumidores-essenciais}

Consumidores são métodos que **consomem** o iterador (chamando `next()` repetidamente) e produzem um valor final ou coleção. Sem um consumidor, nada roda.

### `collect`: muito além de `Vec`

O método `collect()` funciona para qualquer tipo que implemente `FromIterator`. Como o tipo de destino pode variar, você costuma informá-lo na variável (`let x: Vec<_> = ...`) ou com a sintaxe *turbofish* (`collect::<Vec<_>>()`).

Além de `Vec`, `HashSet` e `String`, dois truques tornam `collect()` extraordinário em Rust:

- **`collect::<HashMap<_, _>>()`** constrói um mapa diretamente de um iterador de tuplas `(chave, valor)`.
- **`collect::<Result<Vec<_>, _>>()`** e **`collect::<Option<Vec<_>>>()`** fazem curto-circuito automático: se todos os itens forem `Ok`/`Some`, devolvem `Ok(vec)`/`Some(vec)`; no primeiro `Err`/`None`, param imediatamente e retornam esse erro ou `None`!

### Outros consumidores fundamentais

- **`fold(inicial, f)`:** acumula todos os elementos a partir de um valor inicial. O acumulador pode ter um tipo diferente dos itens do iterador.
- **`reduce(f)`:** parecido com `fold`, mas usa o **primeiro item** como acumulador inicial e retorna `Option<Self::Item>` (`None` se o iterador estiver vazio).
- **`sum()` e `product()`:** somam ou multiplicam todos os itens. Costumam exigir anotação de tipo no resultado.
- **`count()`:** conta quantos itens o iterador produz consumindo-o inteiro em O(n). (Quando já tiver um `Vec` ou slice, prefira `.len()`, que é O(1) e não consome nada.)
- **`find(pred)` e `position(pred)`:** procuram o primeiro item que satisfaz `pred` com **curto-circuito**. `find` devolve `Option<Item>`; `position` devolve `Option<usize>` e recebe `&mut self`, permitindo continuar usando o iterador de onde parou.
- **`any(pred)` e `all(pred)`:** testam se algum ou todos os itens satisfazem `pred`, também com curto-circuito. **Atenção:** em um iterador vazio, `any` retorna `false`, mas `all` retorna `true` (verdade por vacuidade).
- **`min_by_key(f)`** (e `max_by_key(f)`): encontra o item com a menor (ou maior) chave derivada.
- **`partition(pred)`:** separa o iterador em duas coleções `(verdadeiros, falsos)` em uma única passada.
- **`unzip()`:** o inverso de `zip`, separando um iterador de tuplas `(A, B)` em duas coleções independentes `(ColecaoA, ColecaoB)`.

```rust
use std::collections::HashMap;

fn main() {
    // collect em String, HashMap e Result com curto-circuito
    let palavra: String = ['r', 'u', 's', 't'].into_iter().collect();
    assert_eq!(palavra, "rust");

    let mapa: HashMap<&str, i32> = [("um", 1), ("dois", 2)].into_iter().collect();
    assert_eq!(mapa.get("dois"), Some(&2));

    let ok: Result<Vec<i32>, _> = ["1", "2", "3"].iter().map(|s| s.parse()).collect();
    assert_eq!(ok, Ok(vec![1, 2, 3]));

    let falha: Result<Vec<i32>, _> = ["1", "ops", "3"].iter().map(|s| s.parse()).collect();
    assert!(falha.is_err());

    // fold vs reduce
    let valores = [2, 3, 4];
    let soma_com_base = valores.into_iter().fold(10, |acc, x| acc + x);
    assert_eq!(soma_com_base, 19);

    let maior = valores.into_iter().reduce(|acc, x| acc.max(x));
    assert_eq!(maior, Some(4));
    assert_eq!([0_i32; 0].into_iter().reduce(|a, b| a + b), None);

    // sum, product e count
    assert_eq!(valores.iter().sum::<i32>(), 9);
    assert_eq!(valores.iter().product::<i32>(), 24);
    assert_eq!(valores.iter().filter(|&&x| x % 2 == 0).count(), 2);

    // find, position, any e all
    let lista = [5, 12, 8, 20];
    assert_eq!(lista.iter().find(|&&x| x > 10), Some(&12));
    assert_eq!(lista.iter().position(|&x| x > 10), Some(1));
    assert!(lista.iter().any(|&x| x == 8));
    assert!(lista.iter().all(|&x| x > 0));
    assert!(std::iter::empty::<i32>().all(|x| x > 0)); // vacuidade: true!

    // min_by_key
    let palavras = ["ferramenta", "oi", "rust"];
    assert_eq!(palavras.iter().min_by_key(|p| p.len()), Some(&"oi"));

    // partition e unzip
    let (pares, impares): (Vec<i32>, Vec<i32>) = (1..=6).partition(|n| n % 2 == 0);
    assert_eq!(pares, vec![2, 4, 6]);
    assert_eq!(impares, vec![1, 3, 5]);

    let (chaves, numeros): (Vec<&str>, Vec<i32>) =
        [("a", 1), ("b", 2), ("c", 3)].into_iter().unzip();
    assert_eq!(chaves, vec!["a", "b", "c"]);
    assert_eq!(numeros, vec![1, 2, 3]);
}
```

## Implementando `Iterator`, geradores e iteradores infinitos {#implementando-iterator}

Criar seu próprio iterador exige apenas dois passos: definir uma `struct` para guardar o estado atual da iteração e implementar o trait `Iterator` com o método `next`. Ao fazer isso, você herda automaticamente todos os adaptadores, consumidores e suporte ao laço `for`.

```rust
struct Contador {
    atual: usize,
    limite: usize,
}

impl Contador {
    fn new(limite: usize) -> Self {
        Self { atual: 0, limite }
    }
}

impl Iterator for Contador {
    type Item = usize;

    fn next(&mut self) -> Option<Self::Item> {
        if self.atual < self.limite {
            self.atual += 1;
            Some(self.atual)
        } else {
            None
        }
    }
}

fn main() {
    let mut c = Contador::new(3);
    assert_eq!(c.next(), Some(1));
    assert_eq!(c.next(), Some(2));
    assert_eq!(c.next(), Some(3));
    assert_eq!(c.next(), None);

    // Ganha todos os adaptadores e consumidores de graça!
    let soma_dobrada: usize = Contador::new(5).map(|n| n * 2).sum();
    assert_eq!(soma_dobrada, 30);
}
```

> **Dica:** métodos como `nth` e `fold` têm implementações padrão que apenas chamam `next` em laço. Se o seu iterador puder pular elementos ou acumular mais rápido diretamente (por exemplo, um intervalo numérico), você também pode sobrescrevê-los, além de `size_hint`, para ajudar `collect` a pré-alocar o tamanho certo.

### Funções geradoras prontas em `std::iter`

Para sequências simples, você nem precisa criar uma `struct` inteira. O módulo `std::iter` oferece geradores diretos:

- **`std::iter::once(valor)`:** produz exatamente um elemento e depois `None` (útil com `chain` para prefixar ou anexar um único item sem alocar um `Vec`).
- **`std::iter::repeat(valor)`:** repete clones de `valor` infinitamente. (Para gerar valores novos com uma *closure*, existe `repeat_with`.)
- **`std::iter::from_fn(closure)`:** usa uma *closure* `FnMut() -> Option<T>` diretamente como método `next`.
- **`std::iter::successors(inicial, passo)`:** começa em um valor `Option<T>` e calcula o próximo a partir de uma referência ao anterior (`FnMut(&T) -> Option<T>`), ótimo para progressões geométricas, potências ou percorrer nós pais.

```rust
use std::iter;

fn main() {
    // once + chain: insere um item sem alocar
    let com_cabecalho: Vec<i32> = iter::once(0).chain([1, 2, 3]).collect();
    assert_eq!(com_cabecalho, vec![0, 1, 2, 3]);

    // repeat limitado com take
    let zeros: Vec<i32> = iter::repeat(0).take(4).collect();
    assert_eq!(zeros, vec![0, 0, 0, 0]);

    // from_fn com estado capturado na closure
    let mut passo = 0;
    let impares: Vec<i32> = iter::from_fn(|| {
        passo += 1;
        if passo <= 3 {
            Some(passo * 2 - 1)
        } else {
            None
        }
    })
    .collect();
    assert_eq!(impares, vec![1, 3, 5]);

    // successors: potências de 2 até 64
    let potencias: Vec<u32> =
        iter::successors(Some(1_u32), |&n| n.checked_mul(2).filter(|&p| p <= 64)).collect();
    assert_eq!(potencias, vec![1, 2, 4, 8, 16, 32, 64]);
}
```

### Iteradores infinitos

Em Rust, um iterador não precisa terminar nunca. Intervalos abertos como `0..`, `std::iter::repeat(1)` e `.cycle()` produzem elementos indefinidamente. Graças à preguiça, eles são completamente seguros desde que você os limite com um adaptador como `take` ou `take_while` (ou use um consumidor de curto-circuito como `find`):

```rust
fn main() {
    let primeiros_cinco: Vec<u32> = (0..).take(5).collect();
    assert_eq!(primeiros_cinco, vec![0, 1, 2, 3, 4]);

    let primeiro_multiplo: Option<u32> = (1..).find(|n| n % 7 == 0 && n % 11 == 0);
    assert_eq!(primeiro_multiplo, Some(77));
}
```

> **Atenção:** consumidores que precisam visitar todos os elementos (como `collect`, `count`, `sum`, `last` ou `min`) **nunca terminam** em um iterador infinito, mesmo quando o resultado parece óbvio matematicamente:

```rust,no_run
fn main() {
    let uns = std::iter::repeat(1);
    // Loop infinito! `min()` precisa olhar todos os elementos para ter certeza.
    let menor = uns.min().unwrap();
    println!("O menor número um é {menor}.");
}
```

## Para saber mais na documentação oficial

- [Módulo `std::iter`](https://doc.rust-lang.org/std/iter/index.html)
- [Trait `std::iter::Iterator`](https://doc.rust-lang.org/std/iter/trait.Iterator.html)
- [Trait `std::iter::IntoIterator`](https://doc.rust-lang.org/std/iter/trait.IntoIterator.html)
- [Trait `std::iter::FromIterator`](https://doc.rust-lang.org/std/iter/trait.FromIterator.html)
- [Função `std::iter::from_fn`](https://doc.rust-lang.org/std/iter/fn.from_fn.html)
- [Função `std::iter::successors`](https://doc.rust-lang.org/std/iter/fn.successors.html)
- [Função `std::iter::repeat`](https://doc.rust-lang.org/std/iter/fn.repeat.html)
- [Função `std::iter::once`](https://doc.rust-lang.org/std/iter/fn.once.html)
