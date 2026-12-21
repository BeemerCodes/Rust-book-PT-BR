# Vetores Dinâmicos (`Vec<T>`)

`Vec<T>` (lê-se *vector*, ou vetor dinâmico) é a estrutura de dados mais usada em Rust. Ele armazena uma sequência contígua e expansível de valores do mesmo tipo `T` no *heap*, oferecendo indexação em O(1), inserção no final (`push`) em O(1) amortizado e remoção no final (`pop`) em O(1).

Você já viu o básico de vetores no início do livro. Aqui vamos aprofundar como `Vec<T>` funciona por baixo dos panos, quais garantias de memória ele oferece, como modificar seu conteúdo sem pagar custos invisíveis e como aproveitar todo o poder das fatias (`&[T]`) para ordenação, busca e escrita de APIs idiomáticas.

## Layout de memória e capacidade {#layout-de-memoria-e-capacidade}

Conceitualmente, um `Vec<T>` ocupa apenas três valores na *stack* (em uma plataforma de 64 bits, 24 bytes no total):

1. **`ptr`:** um ponteiro para o início do bloco contíguo alocado no *heap*.
2. **`len`:** a quantidade de elementos **inicializados** atualmente presentes no vetor.
3. **`capacity`:** a quantidade total de elementos que cabem nesse bloco sem precisar realocar memória.

A ordem exata desses três campos não faz parte da ABI estável do Rust, mas a relação entre eles é uma invariante garantida: `len <= capacity` sempre. Os primeiros `len` espaços contêm valores válidos de `T`, pertencentes ao vetor; os demais `capacity - len` espaços contêm memória não inicializada (`uninit`), reservada para crescimento futuro.

```text
Stack:      ptr       len    capacity
         +--------+--------+--------+
         | 0x0123 |   2    |   4    |
         +--------+--------+--------+
              |
              v
Heap:    +--------+--------+--------+--------+
         |  'a'   |  'b'   | uninit | uninit |
         +--------+--------+--------+--------+
```

### Garantias importantes de alocação

A biblioteca padrão assume compromissos claros sobre o comportamento de `Vec<T>`:

- **Sem otimização de vetor pequeno (*small-vector optimization*):** `Vec<T>` nunca guarda elementos diretamente na *stack*. Isso garante endereços estáveis para os dados quando o vetor é movido e evita um desvio condicional (`if`) em cada acesso para descobrir onde os elementos estão.
- **Criação vazia sem alocação:** `Vec::new()` e `vec![]` **não** alocam memória no *heap*. O primeiro `push` é que solicita um bloco ao alocador.
- **Tipos de tamanho zero (ZST):** se `T` ocupa zero bytes (como `()`), `Vec<T>` **nunca aloca**. Sua `capacity()` é sempre `usize::MAX`, e ele apenas incrementa ou decrementa `len`.
- **Limite de tamanho:** um `Vec<T>` garante que sua alocação nunca ultrapassa `isize::MAX` bytes.
- **Nunca encolhe sozinho:** esvaziar um vetor com `pop`, `remove` ou `clear` preserva a `capacity` atual. Isso evita ir e voltar ao alocador em ciclos que limpam e repreenchem o mesmo vetor.

### Realocação e `Vec::with_capacity`

Enquanto `len < capacity`, `push` e `insert` têm garantia absoluta de **não** realocar. No instante em que `len == capacity` e você adiciona mais um elemento, o vetor precisa pedir um bloco maior ao alocador, copiar (mover bit a bit) todos os elementos existentes para lá e liberar o bloco antigo.

O fator exato de crescimento não é garantido pela especificação (na prática, costuma dobrar para manter o custo amortizado em O(1)). Ainda assim, se um vetor cresce de 0 até 10.000 elementos sem dica prévia, ele passa por mais de uma dezena de realocações e cópias intermediárias. Quando você sabe (ou estima bem) quantos itens vai inserir, use `Vec::with_capacity(n)`:

```rust
fn main() {
    // Sem alocação no heap enquanto estiver vazio
    let vazio: Vec<i32> = Vec::new();
    assert_eq!(vazio.len(), 0);
    assert_eq!(vazio.capacity(), 0);

    // Reserva espaço para 4 inteiros de uma só vez
    let mut numeros = Vec::with_capacity(4);
    assert_eq!(numeros.len(), 0);
    assert_eq!(numeros.capacity(), 4);

    // Nenhum destes quatro push dispara realocação
    for i in 0..4 {
        numeros.push(i);
    }
    assert_eq!(numeros.len(), 4);
    assert_eq!(numeros.capacity(), 4);

    // Tipos de tamanho zero nunca alocam
    let unidades: Vec<()> = vec![(), (), ()];
    assert_eq!(unidades.len(), 3);
    assert_eq!(unidades.capacity(), usize::MAX);
}
```

> **Dica:** `Vec::with_capacity` é ótimo quando você conhece o tamanho (por exemplo, ao ler um cabeçalho com a contagem de itens ou ao transformar um iterador). Já se você usa `collect()` em um iterador que conhece seu tamanho (como `(0..100).collect::<Vec<_>>()`), a própria biblioteca padrão já pré-aloca o espaço necessário usando `size_hint`.

## Criando e modificando vetores {#criando-e-modificando-vetores}

Além de `Vec::new()` e `Vec::with_capacity(n)`, a macro `vec!` oferece duas formas diretas de inicialização:

- `vec![1, 2, 3]` cria um vetor com os valores listados.
- `vec![0; 10]` cria um vetor repetindo o valor inicial 10 vezes.

> **Atenção:** a forma `vec![valor; n]` exige que `valor` implemente `Clone` (não precisa ser `Copy`). Ela avalia a expressão **uma única vez** e clona o resultado `n` vezes. Se você escrever `vec![Rc::new(RefCell::new(0)); 3]`, os três elementos apontarão para o **mesmo** `RefCell` compartilhado! Para criar `n` instâncias independentes, use `(0..3).map(|_| Rc::new(RefCell::new(0))).collect()` ou `std::iter::repeat_with(...)`.

### Adicionando elementos

- **`push(valor)`:** adiciona ao final em O(1) amortizado.
- **`insert(indice, valor)`:** insere em qualquer posição `0..=len`, deslocando todos os itens à direita (O(n - i) amortizado). Entra em pânico se `indice > len`.
- **`append(&mut outro)`:** move todos os elementos de `outro` para o final de `self`, deixando `outro` vazio (sem clonar nenhum elemento e reaproveitando os valores já alocados).
- **`extend(iterador)`:** adiciona todos os itens de qualquer tipo que implemente `IntoIterator` (como arrays, fatias ou iteradores).

### Removendo e filtrando elementos

Escolher o método certo de remoção faz grande diferença em legibilidade e desempenho:

- **`pop()`:** remove e devolve o último elemento como `Option<T>` em O(1).
- **`remove(indice)`:** remove o elemento em `indice` e desloca todos os seguintes para a esquerda em O(n - i). **Preserva a ordem**.
- **`swap_remove(indice)`:** remove o elemento em `indice` e coloca o **último elemento** no lugar dele. É **O(1)** porque não desloca ninguém, mas **não preserva a ordem**. Excelente quando a ordem não importa (por exemplo, em listas de entidades de um jogo).
- **`retain(predicado)`:** mantém apenas os elementos para os quais `predicado(&elemento)` retorna `true`, operando *in-place* em uma única passada e preservando a ordem relativa.
- **`dedup()`:** remove elementos duplicados **consecutivos** segundo `PartialEq`. Armadilha clássica: `[1, 2, 1]` permanece `[1, 2, 1]`! Se quiser remover todas as duplicatas do vetor, ordene-o antes (ou use um `HashSet` se quiser preservar a ordem original).
- **`drain(intervalo)`:** remove a subfaixa indicada e devolve um iterador sobre os elementos removidos. Mesmo que você descarte o iterador antes do fim, os itens restantes da faixa são destruídos (`Drop`). A capacidade do vetor não é reduzida.
- **`truncate(novo_len)`:** encurta o vetor mantendo apenas os primeiros `novo_len` elementos e descartando o restante. Se `novo_len >= v.len()`, não faz nada.
- **`clear()`:** remove todos os elementos (equivale a `truncate(0)`), mantendo a `capacity`.

O exemplo abaixo reúne todas essas operações em ação:

```rust
fn main() {
    let mut v = vec![10, 20, 30];
    v.push(40);
    v.insert(1, 15);
    assert_eq!(v, [10, 15, 20, 30, 40]);

    // append move elementos de outro vetor, deixando-o vazio
    let mut extra = vec![50, 60];
    v.append(&mut extra);
    assert!(extra.is_empty());

    // extend aceita qualquer IntoIterator
    v.extend([70, 80]);
    assert_eq!(v, [10, 15, 20, 30, 40, 50, 60, 70, 80]);

    // pop vs remove vs swap_remove
    assert_eq!(v.pop(), Some(80));
    assert_eq!(v.remove(1), 15); // preserva ordem, mas desloca o resto
    assert_eq!(v.swap_remove(0), 10); // O(1): 70 vai para o índice 0
    assert_eq!(v, [70, 20, 30, 40, 50, 60]);

    // retain filtra in-place preservando a ordem
    v.retain(|&x| x >= 30);
    assert_eq!(v, [70, 30, 40, 50, 60]);

    // dedup remove apenas duplicatas CONSECUTIVAS
    let mut com_repetidos = vec![1, 2, 2, 3, 2];
    com_repetidos.dedup();
    assert_eq!(com_repetidos, [1, 2, 3, 2]);

    // Para remover todas as duplicatas, ordene antes
    com_repetidos.sort_unstable();
    com_repetidos.dedup();
    assert_eq!(com_repetidos, [1, 2, 3]);

    // drain remove um intervalo e devolve os itens removidos
    let removidos: Vec<i32> = v.drain(1..3).collect();
    assert_eq!(removidos, [30, 40]);
    assert_eq!(v, [70, 50, 60]);

    // truncate e clear preservam a capacidade alocada
    let cap_antes = v.capacity();
    v.truncate(2);
    assert_eq!(v, [70, 50]);
    v.clear();
    assert!(v.is_empty());
    assert_eq!(v.capacity(), cap_antes);
}
```

## Acesso seguro e fatias (`&[T]`) {#acesso-seguro-e-fatias}

Existem duas formas principais de ler um elemento em uma posição `i`:

- **Indexação `v[i]`:** retorna `&T` (ou `&mut T` em contexto mutável) e **entra em pânico** se `i >= v.len()`. Use quando o índice já é garantidamente válido por uma invariante do seu código (por exemplo, depois de verificar `len()`).
- **Método `v.get(i)` (e `v.get_mut(i)`):** retorna `Option<&T>` (`Some(&valor)` ou `None`), sem nunca entrar em pânico. Use quando o índice vem de entrada externa, de um cálculo dinâmico ou pode legitimamente não existir.

### A armadilha do *borrow checker* ao guardar referências

Um erro clássico de iniciantes é pegar uma referência para um elemento do vetor e, em seguida, tentar inserir outro item:

```rust,compile_fail
fn main() {
    let mut v = vec![1, 2, 3];
    let primeiro = &v[0];
    v.push(4);
    println!("O primeiro elemento é: {primeiro}");
}
```

O compilador rejeita esse código com toda a razão: `v.push(4)` pode encher a capacidade atual e realocar o bloco inteiro em outro endereço do *heap*. Se isso acontecesse, `primeiro` viraria um ponteiro pendente (*dangling pointer*) apontando para memória já liberada. A solução é ler/copiar o valor antes de mutar o vetor, ou terminar de usar a referência antes de chamar `push`.

### Coerção `Deref`: por que funções devem receber `&[T]` e não `&Vec<T>`

`Vec<T>` implementa `Deref<Target = [T]>` (e `DerefMut`). Isso significa que, sempre que uma função espera uma fatia `&[T]`, você pode passar `&Vec<T>` diretamente, e o Rust faz a coerção automática sem copiar nenhum byte.

Essa é uma das regras de ouro do Rust idiomático: **ao escrever funções que apenas leem (ou até modificam elementos sem alterar o tamanho) de uma sequência, receba `&[T]` (ou `&mut [T]`) em vez de `&Vec<T>`**.

Veja por que `&[T]` é estritamente superior:

1. **Mais flexível para quem chama:** aceita `&Vec<T>`, arrays `&[T; N]`, subfatias `&v[1..4]` e literais `&[1, 2, 3]` sem precisar alocar um vetor só para chamar a função.
2. **Sem indireção extra:** `&Vec<T>` é um ponteiro para uma struct na *stack* que aponta para o *heap* (duas indireções). Já `&[T]` é um *fat pointer* contendo diretamente `(ptr, len)` para o início dos dados.
3. **Acesso a dezenas de métodos úteis:** grande parte da API que você usa no dia a dia em vetores (como `len`, `is_empty`, `first`, `last`, `iter`, `sort`, `binary_search`, `windows` e `chunks`) na verdade pertence ao tipo primitivo slice `[T]`.

```rust
// Aceita &Vec<i32>, &[i32; N], subfatias &v[..] e arrays literais!
fn soma(valores: &[i32]) -> i32 {
    valores.iter().sum()
}

fn main() {
    let vetor = vec![1, 2, 3, 4, 5];
    let array = [10, 20, 30];

    assert_eq!(soma(&vetor), 15);        // coerção Deref de &Vec<i32> para &[i32]
    assert_eq!(soma(&vetor[1..4]), 9);   // subfatia sem copiar nada
    assert_eq!(soma(&array), 60);        // array na stack, sem alocação no heap
    assert_eq!(soma(&[7, 8]), 15);       // literal de slice
    assert_eq!(vetor.get(10), None);     // acesso seguro fora dos limites
    assert_eq!(vetor.get(2), Some(&3));
}
```

## Ordenação e busca {#ordenacao-e-busca}

Todos os métodos de ordenação, busca e particionamento abaixo são definidos em `[T]` e funcionam diretamente em `Vec<T>` graças ao `DerefMut`.

### `sort` vs `sort_unstable`

- **`sort()`:** ordenação **estável** (baseada no algoritmo *driftsort*), ou seja, preserva a ordem relativa original entre elementos considerados iguais. Tem pior caso O(n log n), tempo linear em entradas já ordenadas ou invertidas e pode alocar um buffer auxiliar temporário.
- **`sort_unstable()`:** ordenação **instável** (baseada no algoritmo *ipnsort*), que pode reordenar elementos iguais entre si. Executa ***in-place*** (sem alocar memória auxiliar), tem pior caso O(n log n) e costuma ser mais rápida que `sort()`.

Quando os elementos são números simples ou quando a ordem de empate não importa, prefira `sort_unstable()`. Quando você precisa preservar uma ordenação secundária anterior (por exemplo, ordenar por cidade mantendo os nomes já em ordem alfabética), use `sort()`.

### `sort_by` e `sort_by_key`

Para ordenar em ordem decrescente ou por um campo específico de uma `struct`:

- **`sort_by(|a, b| ...)`** recebe um comparador que retorna `std::cmp::Ordering`. Muito útil para inverter a ordem (`b.cmp(a)`), combinar múltiplos critérios (`then_with`) ou ordenar floats.
- **`sort_by_key(|item| ...)`** extrai uma chave que implementa `Ord`. (A variante `sort_unstable_by_key` também existe e evita alocação auxiliar.) Note que `sort_by_key` pode chamar a *closure* várias vezes por item; se calcular a chave for caro, considere `sort_by_cached_key`.

> **Atenção:** tentar chamar `.sort()` em um `Vec<f64>` não compila porque `f64` não implementa `Ord` (já que `NaN` não tem ordenação definida). Em vez de gambiarra com `partial_cmp(...).unwrap()` (que entra em pânico se aparecer um `NaN`), use o método seguro `f64::total_cmp`: `valores.sort_unstable_by(f64::total_cmp)`.

### `contains` vs `binary_search`

- **`contains(&valor)`:** busca linear O(n). Só exige `PartialEq` e funciona em vetores desordenados.
- **`binary_search(&valor)`:** busca binária O(log n). Exige `Ord` e que o vetor **esteja ordenado** (se não estiver, o resultado não tem sentido, embora nunca gere comportamento indefinido em memória). Retorna `Result<usize, usize>`:
  - `Ok(indice)` se o valor foi encontrado (em caso de duplicatas, pode retornar qualquer uma das posições iguais).
  - `Err(pos_insercao)` se não foi encontrado, informando **exatamente o índice onde você pode inserir o valor** para manter o vetor ordenado!

### `windows` e `chunks`

Dois iteradores extremamente práticos para processar sequências em grupos:

- **`windows(tamanho)`:** retorna janelas contíguas e **sobrepostas** de tamanho exato `tamanho`. Se o vetor for menor que `tamanho`, o iterador sai vazio. Ideal para calcular diferenças consecutivas ou médias móveis.
- **`chunks(tamanho)`:** divide o vetor em blocos **não sobrepostos** de até `tamanho` elementos. Se o comprimento não for múltiplo de `tamanho`, o último bloco será menor. Ideal para processar lotes (*batches*).

Ambos entram em pânico se `tamanho == 0`.

```rust
#[derive(Debug, PartialEq, Eq)]
struct Aluno {
    nome: &'static str,
    nota: u8,
}

fn main() {
    let mut turma = vec![
        Aluno { nome: "Caio", nota: 8 },
        Aluno { nome: "Ana", nota: 9 },
        Aluno { nome: "Beto", nota: 8 },
    ];

    // sort preserva a ordem relativa de Caio e Beto (ambos com nota 8)
    turma.sort_by_key(|a| a.nota);
    assert_eq!(turma[0].nome, "Caio");
    assert_eq!(turma[1].nome, "Beto");
    assert_eq!(turma[2].nome, "Ana");

    // Ordenação de floats usando f64::total_cmp (seguro mesmo com NaN)
    let mut tempos = vec![3.2_f64, 1.5, 4.0, 2.1];
    tempos.sort_unstable_by(f64::total_cmp);
    assert_eq!(tempos, [1.5, 2.1, 3.2, 4.0]);

    // Busca binária e inserção mantendo a ordenação
    let mut ids = vec![10, 20, 40, 50];
    assert!(ids.contains(&20));
    assert_eq!(ids.binary_search(&40), Ok(2));

    if let Err(pos) = ids.binary_search(&30) {
        ids.insert(pos, 30);
    }
    assert_eq!(ids, [10, 20, 30, 40, 50]);

    // windows: diferenças entre elementos vizinhos
    let diferencas: Vec<i32> = ids.windows(2).map(|w| w[1] - w[0]).collect();
    assert_eq!(diferencas, [10, 10, 10, 10]);

    // chunks: processamento em lotes sem sobreposição
    let lotes: Vec<&[i32]> = ids.chunks(2).collect();
    assert_eq!(lotes, vec![&[10, 20][..], &[30, 40][..], &[50][..]]);
}
```

## Para saber mais na documentação oficial

- [Módulo `std::vec`](https://doc.rust-lang.org/std/vec/index.html)
- [Struct `std::vec::Vec`](https://doc.rust-lang.org/std/vec/struct.Vec.html)
- [Tipo primitivo `slice` (`[T]`)](https://doc.rust-lang.org/std/primitive.slice.html)
- [Macro `std::vec!`](https://doc.rust-lang.org/std/macro.vec.html)
