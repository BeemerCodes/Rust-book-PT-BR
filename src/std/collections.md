# Coleções e Estruturas de Dados (`std::collections`)

A biblioteca padrão do Rust traz implementações eficientes e testadas das estruturas de dados mais comuns da programação de propósito geral. Como todas usam os mesmos tipos do módulo `std::collections` (além de `Vec<T>`, que já vem no *prelude*), bibliotecas diferentes conseguem trocar dados diretamente sem conversões desnecessárias.

Antes de mergulhar em cada tipo, vale destacar o conselho da própria documentação oficial: **na maioria dos casos, você provavelmente só precisa de `Vec` ou `HashMap`**. Essas duas coleções cobrem cerca de 90% dos cenários do dia a dia com desempenho excelente. As demais existem para casos específicos em que oferecem garantias melhores de ordem, acesso nas duas pontas ou prioridade.

As coleções padrão dividem-se em quatro grandes categorias:

- **Sequências:** `Vec`, `VecDeque`, `LinkedList`
- **Mapas (chave e valor):** `HashMap`, `BTreeMap`
- **Conjuntos (apenas chaves únicas):** `HashSet`, `BTreeSet`
- **Outras (fila de prioridade):** `BinaryHeap`

> **Nota:** `Vec<T>` mora em `std::vec`, mas é importado automaticamente pelo *prelude*. As outras sete coleções precisam ser trazidas ao escopo com `use std::collections::...`.

## Qual coleção escolher? {#qual-colecao-escolher}

Escolher a estrutura certa logo de início evita retrabalho e gargalos invisíveis. Mesmo quando `Vec` ou `HashMap` não são teoricamente ótimos, costumam ser um excelente ponto de partida até que você tenha um motivo concreto (ou uma medição de desempenho) para trocar.

Use este guia prático para decidir entre as oito coleções:

- **Use `Vec<T>`** quando quiser guardar elementos em uma ordem específica e inserir ou remover apenas no final (ou perto dele), montar uma pilha (*stack* LIFO), manter um array redimensionável no *heap* ou simplesmente acumular itens para processar depois.
- **Use `VecDeque<T>`** quando precisar de um vetor que suporte inserção e remoção rápidas **nas duas pontas**, como em uma fila (*queue* FIFO) ou fila dupla (*deque*).
- **Use `LinkedList<T>`** apenas se precisar dividir e unir listas gigantes em tempo constante ou se tiver uma restrição real que impeça picos de realocação amortizada. Na prática, quase sempre `Vec` ou `VecDeque` são mais rápidos por causa da localidade de cache.
- **Use `HashMap<K, V>`** quando quiser associar chaves arbitrárias a valores sem precisar mantê-las ordenadas, como em caches, índices em memória, tabelas de frequência e agrupamentos.
- **Use `BTreeMap<K, V>`** quando quiser um mapa sempre ordenado pelas chaves, precisar consultar intervalos (`range`), buscar a menor ou a maior chave ou precisar encontrar a chave mais próxima acima ou abaixo de um valor.
- **Use `HashSet<T>` ou `BTreeSet<T>`** quando quiser apenas registrar quais valores já foram vistos, sem nenhum valor associado, garantindo unicidade e operações de conjuntos. A escolha entre os dois segue a mesma regra dos mapas: `HashSet` para velocidade média máxima sem ordem; `BTreeSet` para ordem garantida e consultas por intervalo.
- **Use `BinaryHeap<T>`** quando inserir vários elementos ao longo do tempo, mas precisar sempre acessar ou retirar apenas o **maior** (ou o **mais prioritário**) deles.

Na dúvida entre estruturas da mesma família, o resumo rápido é: comece com `Vec` para sequências e `HashMap` (ou `HashSet`) para buscas por chave. Só migre para `VecDeque`, `BTreeMap`, `BinaryHeap` ou `LinkedList` quando os requisitos do problema pedirem exatamente o que elas fazem melhor.

## Desempenho e complexidade {#desempenho-e-complexidade}

Conhecer o custo assintótico (notação Big-O) das operações ajuda a evitar surpresas quando uma entrada de dez itens passa a ter dez milhões. A documentação oficial usa as seguintes convenções:

- `n` é o tamanho atual da coleção.
- `m` é o tamanho de uma segunda coleção envolvida na operação.
- `i` é o índice de um elemento.
- `*` indica custo **amortizado**.
- `~` indica custo **esperado** (médio probabilístico).

### Tabela oficial de operações

| Coleção | `get(i)` | `insert(i)` | `remove(i)` | `append(Vec(m))` | `split_off(i)` | `range` | `append` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `Vec` | O(1) | O(n - i)\* | O(n - i) | O(m)\* | O(n - i) | N/A | N/A |
| `VecDeque` | O(1) | O(min(i, n - i))\* | O(min(i, n - i)) | O(m)\* | O(min(i, n - i)) | N/A | N/A |
| `LinkedList` | O(min(i, n - i)) | O(min(i, n - i)) | O(min(i, n - i)) | O(1) | O(min(i, n - i)) | N/A | N/A |
| `HashMap` | O(1)~ | O(1)~\* | O(1)~ | N/A | N/A | N/A | N/A |
| `BTreeMap` | O(log n) | O(log n) | O(log n) | N/A | N/A | O(log n) | O(n + m) |

Em caso de empate na tabela, `Vec` costuma ser mais rápido que `VecDeque`, e `VecDeque` costuma ser mais rápido que `LinkedList`, graças ao acesso sequencial à memória. Para `HashSet` e `BTreeSet`, todas as operações têm o mesmo custo do mapa equivalente (`HashMap` e `BTreeMap`). Já na `BinaryHeap`, `push` tem custo esperado O(1)~ (no pior caso, O(log n)), `pop` tem custo O(log n) e `peek`/`peek_mut` são O(1).

> **Nota:** os nomes exatos dos métodos variam conforme a coleção. Em `HashMap` e `BTreeMap`, por exemplo, você busca por chave (`get(&chave)`), e não por índice numérico.

### O que significam `*` (amortizado) e `~` (esperado)?

- **Custo amortizado (`*`):** inserir um elemento em um `Vec` normalmente grava o valor no espaço livre e soma 1 ao comprimento, o que leva tempo constante. De vez em quando, porém, o buffer interno enche: a coleção precisa alocar um bloco maior no *heap* e copiar todos os `n` elementos para lá, o que custa O(n). Como o buffer cresce de forma proporcional, esse evento raro se dilui ao longo de muitas inserções. Uma única inserção pode ser lenta, mas o custo médio por operação converge para O(1).
- **Custo esperado (`~`):** `HashMap` depende de uma função de *hash*. Na prática, quase todas as operações levam tempo constante. Em teoria, porém, chaves diferentes podem colidir no mesmo *hash* e exigir trabalho extra de resolução. Por isso, o custo é chamado de *esperado* e não de *pior caso garantido*.

### Por que as coleções em Rust nunca encolhem sozinhas?

Se você reparar na tabela, as operações de remoção (`remove`) não têm asterisco `*`. Isso acontece porque **as coleções padrão em Rust nunca liberam memória automaticamente ao remover itens**, nem mesmo quando ficam completamente vazias com `clear()`.

Essa decisão evita realocações caras em laços que esvaziam e preenchem a mesma coleção repetidamente, como um buffer de rede ou uma lista temporária reutilizada a cada quadro de um jogo. Quando você realmente quiser devolver memória excedente ao sistema operacional, precisa pedir explicitamente com `shrink_to_fit` (veja a seção [Gerenciamento de capacidade](#capacidade)).

## `HashMap<K, V>` {#hashmap}

Um `HashMap<K, V>` é uma tabela hash implementada com sondagem quadrática (*quadratic probing*) e busca vetorizada (SIMD). Por padrão, ele utiliza o algoritmo **SipHash 1-3** com uma semente aleatória obtida do sistema operacional. O objetivo dessa escolha é proteger seu programa contra ataques *HashDoS*, nos quais um atacante envia chaves escolhidas de propósito para colidir e degradar buscas para O(n).

Se você tiver medições reais provando que o *hash* é o gargalo em chaves muito pequenas (como inteiros) ou strings longas vindas de fonte confiável, pode trocar o *hasher* usando `HashMap::with_hasher` ou `HashMap::default` com crates externos.

Para servir como chave, `K` precisa implementar os traits `Eq` e `Hash` (geralmente com `#[derive(PartialEq, Eq, Hash)]`). A invariante fundamental é: se `k1 == k2`, então `hash(k1) == hash(k2)`. É por isso que `f64` e `f32` não implementam `Eq` nem `Hash`: o valor `NaN` não é igual a si mesmo (`NaN != NaN`), quebrando a igualdade de equivalência.

```rust
use std::collections::HashMap;

fn main() {
    // A partir de Rust 1.56, podemos inicializar diretamente de um array
    let mut estoque: HashMap<String, u32> = HashMap::from([
        (String::from("teclado"), 12),
        (String::from("mouse"), 25),
        (String::from("monitor"), 4),
    ]);

    // Inserção e atualização retornam Option<V> com o valor anterior, se existia
    assert_eq!(estoque.insert(String::from("mouse"), 20), Some(25));
    assert_eq!(estoque.insert(String::from("cabo"), 50), None);

    // Busca com &str funciona mesmo com chave String graças ao trait Borrow
    // Não há alocação de String apenas para consultar o mapa!
    assert_eq!(estoque.get("teclado"), Some(&12));
    assert_eq!(estoque.get("webcam"), None);

    // Remoção devolve o valor removido
    assert_eq!(estoque.remove("monitor"), Some(4));
    assert!(!estoque.contains_key("monitor"));
    assert_eq!(estoque.len(), 3);
}
```

> **Atenção:** duas armadilhas confundem quem está começando com `HashMap`. Primeiro, **a ordem de iteração não é determinística** e muda entre execuções por causa da semente aleatória; nunca escreva testes ou lógica que dependam da ordem de saída de um `HashMap`. Segundo, ao chamar `insert(k, v)` com uma chave considerada igual a uma já existente, o mapa **atualiza apenas o valor e mantém a chave antiga** (comportamento relevante quando a igualdade olha só parte dos campos de uma `struct`). Também é um erro lógico alterar, via mutabilidade interior (`Cell`/`RefCell`), qualquer campo que afete `Eq` ou `Hash` de uma chave enquanto ela estiver dentro do mapa.

## A API `entry` {#entry-api}

Um padrão muito comum em mapas é atualizar uma chave de forma condicional: se ela já existe, altere o valor; se não existe, insira um valor inicial. Fazer isso com `contains_key` ou `get` seguido de `insert` desperdiça trabalho, porque o mapa precisa calcular o *hash* e procurar a chave **duas vezes**.

A API `entry` resolve isso com uma única busca. Ao chamar `mapa.entry(chave)`, você recebe o enum `Entry<K, V>`, que tem duas variantes:

- `Entry::Occupied(entry)`: a chave foi encontrada. Você pode ler, substituir ou remover o valor, ou obter uma referência mutável para ele.
- `Entry::Vacant(entry)`: a chave não existe. Você pode inserir um valor e receber de volta uma referência mutável `&mut V` para o item recém-inserido.

Os quatro métodos mais úteis encadeados sobre `Entry` são:

- **`or_insert(valor)`**: insere `valor` se a chave estiver ausente e devolve `&mut V`. Avalia `valor` sempre, mesmo que a chave já exista.
- **`or_insert_with(closure)`**: só executa a *closure* se a chave estiver ausente. Ideal quando criar o valor padrão envolve alocação ou cálculo caro.
- **`or_default()`**: insere `V::default()` se a chave estiver ausente (por exemplo, `0` para inteiros ou `Vec::new()` para vetores).
- **`and_modify(closure)`**: executa a *closure* sobre `&mut V` apenas se a chave **já existir**, antes de um eventual `or_insert`.

Veja como contagem, agrupamento e modificação condicional ficam limpos e sem buscas duplicadas:

```rust
use std::collections::HashMap;

fn main() {
    // 1. Contagem de palavras com or_insert
    let frase = "rust é seguro e rust é rápido";
    let mut contagem: HashMap<&str, usize> = HashMap::new();

    for palavra in frase.split_whitespace() {
        *contagem.entry(palavra).or_insert(0) += 1;
    }

    assert_eq!(contagem.get("rust"), Some(&2));
    assert_eq!(contagem.get("seguro"), Some(&1));

    // 2. Agrupamento com or_default (cria Vec vazio sob demanda)
    let registros = [("backend", "Ana"), ("frontend", "Beto"), ("backend", "Caio")];
    let mut equipes: HashMap<&str, Vec<&str>> = HashMap::new();

    for (area, pessoa) in registros {
        equipes.entry(area).or_default().push(pessoa);
    }

    assert_eq!(equipes["backend"], vec!["Ana", "Caio"]);
    assert_eq!(equipes["frontend"], vec!["Beto"]);

    // 3. Atualização diferenciada com and_modify + or_insert_with
    // Primeira ocorrência começa com 10 pontos; cada repetição soma 5
    let mut pontos: HashMap<String, i32> = HashMap::new();
    for nome in ["lia", "otávio", "lia"] {
        pontos
            .entry(nome.to_string())
            .and_modify(|p| *p += 5)
            .or_insert_with(|| 10);
    }

    assert_eq!(pontos.get("lia"), Some(&15));
    assert_eq!(pontos.get("otávio"), Some(&10));
}
```

Repare no uso de `or_insert_with`: se o valor padrão fosse um `String` formatado ou um `Vec` carregado de algum lugar, evitaríamos construí-lo à toa toda vez que a chave já estivesse presente.

## `BTreeMap<K, V>` {#btreemap}

O `BTreeMap<K, V>` é um mapa ordenado baseado em uma árvore B (*B-Tree*). Diferente de uma árvore binária clássica, cada nó de uma árvore B armazena vários pares chave-valor lado a lado na memória, aproveitando muito melhor o cache do processador e reduzindo a altura da árvore.

Para usar `BTreeMap`, as chaves precisam implementar o trait `Ord`, que define uma **ordem total**: quaisquer duas chaves devem sempre poder ser comparadas entre si com segurança. Assim como no `HashMap`, `f64` não implementa `Ord` por causa de `NaN`, e é um erro lógico modificar uma chave já inserida de forma que sua ordenação relativa mude.

Em troca de inserções e buscas em O(log n) no pior caso (em vez de O(1)~ esperado), você ganha:

- Iteração sempre em **ordem crescente das chaves**, de forma determinística.
- Acesso eficiente ao menor e ao maior par com `first_key_value()` e `last_key_value()` (e remoção com `pop_first()` e `pop_last()`).
- Consultas preguiçosas por intervalo com `range(...)`, aceitando qualquer sintaxe de intervalo (`..`, `..=`, `a..b` ou `std::ops::Bound`).

```rust
use std::collections::BTreeMap;

fn main() {
    let mut eventos = BTreeMap::from([
        (900, "abertura"),
        (1030, "palestra principal"),
        (1200, "almoço"),
        (1400, "oficina de Rust"),
        (1630, "encerramento"),
    ]);

    // Menor e maior chave sem percorrer o mapa inteiro
    assert_eq!(eventos.first_key_value(), Some((&900, &"abertura")));
    assert_eq!(eventos.last_key_value(), Some((&1630, &"encerramento")));

    // Consulta de intervalo: horários das 10:00 até 14:00 (inclusivo)
    let meio_do_dia: Vec<&str> = eventos
        .range(1000..=1400)
        .map(|(_, titulo)| *titulo)
        .collect();

    assert_eq!(
        meio_do_dia,
        vec!["palestra principal", "almoço", "oficina de Rust"]
    );

    // Removendo o primeiro evento do cronograma
    assert_eq!(eventos.pop_first(), Some((900, "abertura")));
    assert_eq!(eventos.first_key_value(), Some((&1030, &"palestra principal")));
}
```

Use `BTreeMap` sempre que precisar da ordem natural das chaves, de paginação/recortes por intervalo ou de latência previsível no pior caso (sem risco de *hash* ruim). Caso contrário, `HashMap` costuma ser mais rápido para buscas pontuais.

## `HashSet<T>` e `BTreeSet<T>` {#hashset-e-btreeset}

Um conjunto (*set*) armazena apenas valores únicos, sem associar um valor secundário a cada chave. Na biblioteca padrão do Rust, `HashSet<T>` é literalmente um `HashMap<T, ()>` e `BTreeSet<T>` é um `BTreeMap<T, ()>`. Como o tipo unitário `()` ocupa **zero bytes**, não há desperdício de memória.

Por essa razão, os requisitos são idênticos aos dos mapas correspondentes: `HashSet<T>` exige `Eq + Hash` e não garante ordem; `BTreeSet<T>` exige `Ord`, mantém os elementos ordenados e também oferece `range`, `first` e `last`.

> **Importante:** nenhum dos dois conjuntos oferece `iter_mut()`. Se você pudesse modificar um elemento diretamente dentro do conjunto, seu *hash* ou sua posição na árvore B mudaria sem que a estrutura soubesse, corrompendo buscas futuras. Para alterar um item, remova-o e insira o novo valor.

Além de `insert` (que retorna `bool` indicando se o item era novo), `contains` e `remove`, ambos oferecem operações matemáticas de conjunto que retornam **iteradores preguiçosos**, sem alocar um novo conjunto a menos que você chame `collect`:

- `union`: elementos presentes em A **ou** em B (sem duplicatas).
- `intersection`: elementos presentes em A **e** em B.
- `difference`: elementos presentes em A, mas **não** em B.
- `symmetric_difference`: elementos presentes em apenas um dos dois conjuntos (A ou B, mas não ambos).

```rust
use std::collections::{BTreeSet, HashSet};

fn main() {
    let turma_a = HashSet::from(["Ana", "Beto", "Caio"]);
    let turma_b = HashSet::from(["Beto", "Duda", "Eva"]);

    // insert retorna false quando o valor já está presente
    let mut vistos = HashSet::new();
    assert!(vistos.insert("rust"));
    assert!(!vistos.insert("rust"));

    // Coletando em BTreeSet para comparar os resultados em ordem determinística
    let uniao: BTreeSet<&str> = turma_a.union(&turma_b).copied().collect();
    let intersecao: BTreeSet<&str> = turma_a.intersection(&turma_b).copied().collect();
    let diferenca: BTreeSet<&str> = turma_a.difference(&turma_b).copied().collect();
    let simetrica: BTreeSet<&str> = turma_a.symmetric_difference(&turma_b).copied().collect();

    assert_eq!(uniao, BTreeSet::from(["Ana", "Beto", "Caio", "Duda", "Eva"]));
    assert_eq!(intersecao, BTreeSet::from(["Beto"]));
    assert_eq!(diferenca, BTreeSet::from(["Ana", "Caio"]));
    assert_eq!(simetrica, BTreeSet::from(["Ana", "Caio", "Duda", "Eva"]));
}
```

## `VecDeque<T>` {#vecdeque}

Em um `Vec<T>`, inserir ou remover no final é O(1), mas remover o primeiro elemento (`v.remove(0)`) custa O(n), porque todos os elementos seguintes precisam ser deslocados uma casa para a esquerda. Quando você precisa de uma **fila FIFO** (*first-in, first-out*), esse deslocamento se transforma rapidamente em um gargalo quadrático.

`VecDeque<T>` resolve o problema com um **buffer circular expansível** (*ring buffer*) no *heap*. Ele mantém um deslocamento interno indicando onde a fila começa e dá a volta do final do buffer para o início automaticamente:

```text
Buffer interno com capacidade 6 (fila lógica: [A, B, C, D]):

Índices:   0     1     2     3     4     5
        +-----+-----+-----+-----+-----+-----+
Dados:  |  C  |  D  |  -  |  -  |  A  |  B  |
        +-----+-----+-----+-----+-----+-----+
              fim                 início
```

Por causa desse desenho, `push_back`, `push_front`, `pop_back` e `pop_front` são todos **O(1) amortizado** (sem deslocar os outros elementos), e a indexação `deque[i]` continua O(1). A convenção recomendada para filas FIFO é usar `push_back` na entrada e `pop_front` na saída.

Como os dados podem estar "quebrados" em duas metades quando o buffer dá a volta, `VecDeque` não implementa `Deref<Target = [T]>`. Em vez disso, ele oferece `as_slices()` (que retorna um par `(&[T], &[T])`) e `make_contiguous(&mut self)`, que rotaciona os elementos sem alocar para devolvê-los em uma única fatia `&mut [T]`, útil quando você quer chamar `.sort()` ou passar os dados para uma função que espera slice.

```rust
use std::collections::VecDeque;

fn main() {
    let mut fila = VecDeque::from(["tarefa-1", "tarefa-2"]);

    // Entrada no fim e saída no início (FIFO)
    fila.push_back("tarefa-3");
    assert_eq!(fila.pop_front(), Some("tarefa-1"));

    // Também suporta prioridade rápida na frente
    fila.push_front("urgente");
    assert_eq!(fila.front(), Some(&"urgente"));
    assert_eq!(fila.pop_front(), Some("urgente"));

    // Reorganiza em fatia contígua (sem alocar) se precisar ordenar ou fatiar
    let fatia = fila.make_contiguous();
    assert_eq!(fatia, &["tarefa-2", "tarefa-3"]);
}
```

## `BinaryHeap<T>` {#binaryheap}

`BinaryHeap<T>` é uma fila de prioridade implementada como uma árvore binária completa armazenada dentro de um `Vec<T>` contíguo. Por padrão, ela é uma ***max-heap***: o maior elemento segundo o trait `Ord` fica sempre no topo, acessível em O(1) via `peek()` e removível em O(log n) via `pop()`.

O uso típico inclui agendadores de tarefas, algoritmos de grafos (como Dijkstra) e seleção dos `k` maiores elementos de um fluxo sem precisar ordenar tudo o tempo todo.

E se você precisar de uma ***min-heap*** (sempre retirar o **menor** elemento primeiro)? A biblioteca padrão traz o *wrapper* `std::cmp::Reverse<T>`, que inverte a implementação de `Ord` de qualquer tipo `T` sem nenhum custo em tempo de execução.

```rust
use std::cmp::Reverse;
use std::collections::BinaryHeap;

fn main() {
    // Max-heap (padrão): sempre retira o maior valor
    let mut notas = BinaryHeap::new();
    notas.push(7);
    notas.push(10);
    notas.push(4);

    assert_eq!(notas.peek(), Some(&10));
    assert_eq!(notas.pop(), Some(10));
    assert_eq!(notas.pop(), Some(7));
    assert_eq!(notas.pop(), Some(4));
    assert_eq!(notas.pop(), None);

    // Min-heap usando std::cmp::Reverse
    let mut proximos_prazos = BinaryHeap::new();
    proximos_prazos.push(Reverse((3, "revisar PR")));
    proximos_prazos.push(Reverse((1, "corrigir bug crítico")));
    proximos_prazos.push(Reverse((2, "atualizar documentação")));

    assert_eq!(
        proximos_prazos.pop(),
        Some(Reverse((1, "corrigir bug crítico")))
    );
    assert_eq!(
        proximos_prazos.into_sorted_vec(),
        vec![
            Reverse((3, "revisar PR")),
            Reverse((2, "atualizar documentação")),
        ]
    );
}
```

> **Atenção:** uma armadilha frequente é iterar sobre uma `BinaryHeap` usando `for item in &heap` esperando ordem decrescente. A iteração percorre o vetor interno na ordem arbitrária do *heap*, **não** em ordem classificada. Para consumir os elementos em ordem, faça um `while let Some(x) = heap.pop()` ou chame `heap.into_sorted_vec()` (que devolve os itens em ordem crescente para *max-heap*, pois esvazia o *heap* de trás para frente).

## `LinkedList<T>` {#linkedlist}

`LinkedList<T>` é uma lista duplamente encadeada em que cada elemento mora em um nó alocado individualmente no *heap*, guardando o valor e dois ponteiros (anterior e próximo).

Apesar da fama clássica nos livros de estruturas de dados, **a própria documentação do Rust alerta: quase sempre é melhor usar `Vec` ou `VecDeque`**. Os motivos são físicos e diretos:

- **Localidade de cache:** CPUs modernas buscam memória em linhas de cache contíguas (geralmente 64 bytes). Em um `Vec`, dezenas de inteiros vêm juntos em uma única ida à RAM; em uma `LinkedList`, cada nó pode estar espalhado em um endereço aleatório, causando *cache misses* constantes.
- **Overhead de memória:** cada nó carrega dois ponteiros extras (16 bytes em sistemas 64 bits), além dos metadados do alocador. Para uma lista de `u32`, isso gasta muitas vezes mais memória do que o dado em si.
- **Custo de alocação:** inserir `n` elementos requer `n` chamadas ao alocador do sistema (e `n` liberações ao descartar).

Quando `LinkedList` faz sentido? Em cenários bem restritos: quando você precisa fundir (`append`) ou fatiar (`split_off`) duas listas muito grandes em **O(1)** (ajustando apenas ponteiros, sem copiar nenhum elemento), ou quando um sistema de tempo real estrito não pode tolerar o pico eventual de uma realocação amortizada de `Vec` ou `VecDeque`. Note que, para o caso clássico de fila ou inserção nas pontas, `VecDeque` ainda costuma vencer com folga.

```rust
use std::collections::LinkedList;

fn main() {
    let mut parte_a = LinkedList::from([1, 2, 3]);
    let mut parte_b = LinkedList::from([4, 5, 6]);

    // União em O(1): apenas religa os ponteiros das extremidades
    parte_a.append(&mut parte_b);
    assert!(parte_b.is_empty());

    let resultado: Vec<i32> = parte_a.into_iter().collect();
    assert_eq!(resultado, vec![1, 2, 3, 4, 5, 6]);
}
```

## Gerenciamento de capacidade {#capacidade}

A maioria das coleções padrão (como `Vec`, `VecDeque`, `HashMap`, `HashSet` e `BinaryHeap`) guarda seus dados em um array interno alocado no *heap*. Se esse array tivesse sempre o tamanho exato dos elementos inseridos, cada nova inserção exigiria alocar um bloco maior e copiar tudo para lá, transformando `n` inserções em um algoritmo O(n²).

Por isso, essas coleções mantêm uma folga chamada **capacidade** (`capacity`), separada da quantidade atual de itens (`len`). Quando o espaço enche, elas alocam um bloco substancialmente maior para que várias inserções futuras não precisem tocar o alocador.

O problema é que a coleção não consegue adivinhar quantos itens você vai inserir. Se você já sabe esse número (ou tem uma boa estimativa superior), pode dar uma dica ao alocador:

- **`with_capacity(n)`:** cria a coleção já com espaço reservado para pelo menos `n` elementos (em `HashMap` e `VecDeque`, detalhes internos podem ajustar a capacidade real para um valor igual ou maior que `n`).
- **`reserve(adicional)`:** em uma coleção já existente, garante espaço para pelo menos `adicional` novos elementos antes de uma grande leva de inserções.
- **`capacity()`:** informa quantos elementos cabem na alocação atual sem realocar (útil para depuração e testes de desempenho).
- **`shrink_to_fit()`:** pede à coleção para reduzir a capacidade ao mínimo possível para os elementos atuais. Lembre-se de que isso depende do alocador: a capacidade final pode continuar ligeiramente maior que `len`, e chamar esse método cedo demais pode causar uma nova realocação logo em seguida.

```rust
use std::collections::HashMap;

fn main() {
    let mut mapa: HashMap<usize, usize> = HashMap::with_capacity(100);
    let cap_inicial = mapa.capacity();
    assert!(cap_inicial >= 100);

    for i in 0..100 {
        mapa.insert(i, i * 2);
    }
    // Nenhuma realocação foi necessária durante o preenchimento
    assert_eq!(mapa.capacity(), cap_inicial);

    // Esvaziar com clear() não libera a alocação existente
    mapa.clear();
    assert_eq!(mapa.len(), 0);
    assert_eq!(mapa.capacity(), cap_inicial);

    // Inserimos apenas 5 itens e pedimos explicitamente para encolher
    for i in 0..5 {
        mapa.insert(i, i * 2);
    }
    mapa.shrink_to_fit();
    assert!(mapa.capacity() >= mapa.len());
    assert!(mapa.capacity() < cap_inicial);
}
```

> **Nota:** em `HashMap`, `capacity()` retorna um **limite inferior** do que cabe sem realocar. Ao remover itens parcialmente (com `remove` ou `retain`), o valor relatado pode cair um pouco por causa de marcadores internos (*tombstones*) usados na sondagem quadrática, mesmo sem liberar o buffer no *heap*. Com `clear()`, todos os marcadores são limpos e a capacidade original permanece intacta.

## Para saber mais na documentação oficial

- [Módulo `std::collections`](https://doc.rust-lang.org/std/collections/index.html)
- [Struct `std::collections::HashMap`](https://doc.rust-lang.org/std/collections/struct.HashMap.html)
- [Enum `std::collections::hash_map::Entry`](https://doc.rust-lang.org/std/collections/hash_map/enum.Entry.html)
- [Struct `std::collections::BTreeMap`](https://doc.rust-lang.org/std/collections/struct.BTreeMap.html)
- [Struct `std::collections::HashSet`](https://doc.rust-lang.org/std/collections/struct.HashSet.html)
- [Struct `std::collections::BTreeSet`](https://doc.rust-lang.org/std/collections/struct.BTreeSet.html)
- [Struct `std::collections::VecDeque`](https://doc.rust-lang.org/std/collections/struct.VecDeque.html)
- [Struct `std::collections::BinaryHeap`](https://doc.rust-lang.org/std/collections/struct.BinaryHeap.html)
- [Struct `std::collections::LinkedList`](https://doc.rust-lang.org/std/collections/struct.LinkedList.html)
