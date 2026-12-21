# Valores Opcionais (`Option<T>`)

Se você já programou em linguagens como C, Java, JavaScript ou Python, provavelmente já enfrentou o famoso erro de referência nula (`NullPointerException`, `TypeError: Cannot read properties of null` ou falhas de segmentação). O problema central do `null` não é a ideia de representar a ausência de um valor, pois valores ausentes existem o tempo todo no mundo real. O problema é que, nessas linguagens, *qualquer* referência pode ser nula silenciosamente, sem que o sistema de tipos avise você.

Rust não possui `null`. Em vez disso, a biblioteca padrão oferece o enum genérico `Option<T>`, já importado automaticamente no *prelude*:

```rust
fn main() {
    let presente: Option<i32> = Some(42);
    let ausente: Option<i32> = None;

    assert_eq!(presente, Some(42));
    assert_eq!(ausente, None);
}
```

Conceitualmente, a definição é minimalista:

```rust
# #[allow(dead_code)]
enum Option<T> {
    None,
    Some(T),
}
```

Essa simplicidade esconde uma grande vantagem de segurança: `i32` e `Option<i32>` são tipos **diferentes**. Se uma função retorna `Option<Usuario>`, o compilador impede que você acesse o nome do usuário antes de lidar explicitamente com o caso `None`. A ausência deixa de ser uma armadilha escondida em tempo de execução e vira parte do contrato da função.

Use `Option<T>` quando a ausência é esperada e não exige explicar o motivo, por exemplo: buscar um item em uma lista (`Vec::pop`, `HashMap::get`), representar campos opcionais em uma `struct` (como o nome do meio), definir funções parciais (como divisão por zero), guardar valores iniciais antes de um laço ou retirar a posse de um campo usando `take`.

Quando você precisa informar *por que* algo falhou, prefira `Result<T, E>`, estudado no próximo capítulo.

## Por baixo dos panos: otimização de ponteiro nulo

Uma dúvida comum de quem vem de C ou C++ é: "Se `Option<T>` é um enum, ele precisa guardar uma etiqueta (*tag*) extra para saber se é `Some` ou `None`, desperdiçando memória?"

Para tipos como `i32`, sim: todos os 2³² padrões de bits possíveis de um `i32` são números válidos, então o compilador não tem onde esconder o estado `None` e precisa de espaço extra (alinhado na memória, `Option<i32>` ocupa 8 bytes em vez de 4).

Porém, quando `T` possui algum padrão de bits **inválido** (chamado de *niche*), Rust aproveita esse padrão para representar `None` sem gastar um único byte adicional. No caso de referências e ponteiros que nunca podem ser nulos, o padrão de bits todo zerado (`0x0`) jamais representa um valor válido, então o compilador usa exatamente zero para `None`. Isso se chama **otimização de ponteiro nulo** (*null-pointer optimization*, ou NPO).

A documentação oficial garante que `Option<T>` tem o mesmo tamanho, alinhamento e convenção de chamada (ABI) que `T` para vários tipos, incluindo:

| Tipo `T` | Por que possui *niche*? | `None` é todo zerado? |
| --- | --- | --- |
| `&U` e `&mut U` (`U: Sized`) | Referências nunca são nulas | Sim |
| `Box<U>` (`U: Sized`, alocador global) | `Box` nunca contém ponteiro nulo | Sim |
| `fn(...) -> ...` e `extern "C" fn(...)` | Ponteiros de função não são nulos | Sim |
| `std::num::NonZero*` (como `NonZeroU32`) | O valor zero é proibido pelo tipo | Sim |
| `std::ptr::NonNull<U>` (`U: Sized`) | Ponteiro bruto garantidamente não nulo | Sim |
| `#[repr(transparent)]` sobre um dos acima | Herda a representação do campo interno | Sim |

Você pode verificar essa garantia diretamente com `std::mem::size_of`:

```rust
use std::mem::size_of;
use std::num::NonZeroU32;

fn main() {
    assert_eq!(size_of::<Option<&i32>>(), size_of::<&i32>());
    assert_eq!(size_of::<Option<&mut i32>>(), size_of::<&mut i32>());
    assert_eq!(size_of::<Option<Box<i32>>>(), size_of::<Box<i32>>());
    assert_eq!(size_of::<Option<NonZeroU32>>(), size_of::<NonZeroU32>());
    assert_eq!(size_of::<Option<fn(i32) -> i32>>(), size_of::<fn(i32) -> i32>());

    // Já para i32 comum, não existe valor proibido: precisa de tag + alinhamento.
    assert_eq!(size_of::<i32>(), 4);
    assert_eq!(size_of::<Option<i32>>(), 8);
}
```

> **Nota:** Para `Option<bool>`, `bool` só usa `0` e `1`, então o compilador também aproveita um byte livre e mantém `size_of::<Option<bool>>() == 1` na prática. A diferença é que a garantia contratual e estável de ABI e transmutação se aplica especificamente à tabela da otimização de ponteiro nulo acima.

Na prática, isso significa que modelar ponteiros opcionais com `Option<&T>` ou `Option<Box<T>>` tem exatamente o mesmo custo de memória de um ponteiro anulável em C, mas com a garantia em tempo de compilação de que você nunca vai desreferenciar `None`.

## Métodos essenciais de Option {#metodos-essenciais-de-option}

Trabalhar com `Option<T>` envolve duas ações básicas: inspecionar qual variante está presente e extrair o valor interno com segurança.

### Inspecionando a variante

Quando você só quer uma resposta booleana (sem consumir o valor interno), use `is_some`, `is_none`, `is_some_and` ou `is_none_or`:

```rust
fn main() {
    let porta: Option<u16> = Some(8080);
    let vazia: Option<u16> = None;

    assert!(porta.is_some());
    assert!(!porta.is_none());
    assert!(vazia.is_none());

    // is_some_and evita abrir um match só para checar uma condição no valor
    assert!(porta.is_some_and(|p| p >= 1024));
    assert!(!vazia.is_some_and(|p| p >= 1024));

    // is_none_or retorna true para None ou quando o predicado for verdadeiro
    assert!(vazia.is_none_or(|p| p < 1024));
    assert!(porta.is_none_or(|p| p == 8080));
}
```

> **Atenção:** Uma armadilha comum de iniciantes é escrever `if opt.is_some() { let v = opt.unwrap(); ... }`. Além de mais verboso, isso separa a verificação do uso e incentiva chamadas a `unwrap()`. Prefira `if let Some(v) = opt` ou `match`.

### Extraindo o valor com segurança

Rust oferece quatro formas idiomáticas de abrir um `Option<T>` sem risco de pânico:

1. `match`: trata explicitamente `Some` e `None`, ideal quando ambos os caminhos têm lógica relevante.
2. `if let`: conciso quando você só se importa com o caso `Some` (ou quer um `else` curto).
3. `let ... else`: extrai o valor no escopo atual e sai cedo (com `return`, `break`, `continue` ou `panic!`) se for `None`, evitando aninhamento profundo.
4. Operador `?`: dentro de uma função que também retorna `Option`, retorna `None` imediatamente se a expressão for `None`, ou desembrulha o `Some`.

O exemplo abaixo compara `let ... else` e `?` em funções do dia a dia:

```rust
fn saudar(nome: Option<&str>) -> String {
    let Some(n) = nome else {
        return String::from("Olá, visitante!");
    };
    // Aqui `n` está disponível diretamente no escopo externo, sem indentação extra.
    format!("Olá, {n}!")
}

fn somar_dois_ultimos(pilha: &mut Vec<i32>) -> Option<i32> {
    // Se qualquer pop() retornar None, a função retorna None imediatamente.
    let a = pilha.pop()?;
    let b = pilha.pop()?;
    Some(a + b)
}

fn main() {
    assert_eq!(saudar(Some("Ana")), "Olá, Ana!");
    assert_eq!(saudar(None), "Olá, visitante!");

    let mut numeros = vec![10, 20, 30];
    assert_eq!(somar_dois_ultimos(&mut numeros), Some(50));
    assert_eq!(somar_dois_ultimos(&mut numeros), None);
}
```

Note que `somar_dois_ultimos` poderia até ser encurtada para `Some(pilha.pop()? + pilha.pop()?)`. Além disso, você não pode usar `?` em um `Option` dentro de uma função que retorna `Result`: antes, precisa converter o `Option` em `Result` com `ok_or` ou `ok_or_else`, que veremos adiante.

### Extraindo com pânico: `expect` e `unwrap`

Os métodos `unwrap()` e `expect("mensagem")` retornam o valor de `Some(v)` ou encerram a *thread* com `panic!` se encontrarem `None`.

- `unwrap()` exibe uma mensagem genérica (`called Option::unwrap() on a None value`).
- `expect("motivo")` exibe a mensagem que você escolheu, deixando clara a premissa violada.

Sempre que um pânico for realmente intencional (por exemplo, em um teste ou quando você provou logicamente que o valor não pode ser `None`), prefira `expect` a `unwrap` para documentar *por que* aquele `Some` deveria existir.

> **Nota:** Também existe o método `unsafe` `unwrap_unchecked()`, que omite a verificação em tempo de execução e causa comportamento indefinido (*undefined behavior*) se for chamado em `None`. Ele só deve ser usado em código `unsafe` muito específico onde o ganho de desempenho foi medido e a invariante é garantida manualmente.

| Situação | Melhor escolha |
| --- | --- |
| Precisa tratar `Some` e `None` com lógicas distintas | `match` |
| Só quer agir quando houver valor | `if let Some(v) = opt` |
| Quer sair cedo da função se for `None` e evitar aninhamento | `let Some(v) = opt else { return ...; }` |
| Função já retorna `Option` e quer propagar `None` | Operador `?` |
| Existe um valor substituto adequado | `unwrap_or`, `unwrap_or_else` ou `unwrap_or_default` |
| Ausência é um bug impossível ou está em teste | `expect("pré-condição")` |

## unwrap_or vs unwrap_or_else {#unwrap_or-vs-unwrap_or_else}

Quando faz sentido usar um valor padrão no lugar de `None`, `Option` oferece três métodos que parecem idênticos, mas diferem em um detalhe crucial de desempenho e efeitos colaterais: o momento em que o valor padrão é avaliado.

- `unwrap_or(padrao)`: **avaliação imediata** (*eager*). A expressão passada como argumento é calculada *antes* mesmo de `unwrap_or` verificar se o `Option` é `Some` ou `None`.
- `unwrap_or_else(|| ...)`: **avaliação preguiçosa** (*lazy*). A closure só é chamada se o `Option` for `None`. Se for `Some`, nenhum cálculo ou alocação de fallback acontece.
- `unwrap_or_default()`: retorna `T::default()` se for `None` (exigindo que `T` implemente a trait `Default`). Para tipos simples como `i32` (`0`), `bool` (`false`) ou `String` (vazia, sem alocar no *heap*), é a opção mais limpa.

Observe na prática a diferença entre avaliação imediata e preguiçosa:

```rust
use std::cell::Cell;

fn main() {
    let chamadas = Cell::new(0);
    let calcular_padrao = || {
        chamadas.set(chamadas.get() + 1);
        String::from("calculado")
    };

    let presente = Some(String::from("existente"));

    // Com unwrap_or, calcular_padrao() é executado MESMO sendo Some!
    let r1 = presente.clone().unwrap_or(calcular_padrao());
    assert_eq!(r1, "existente");
    assert_eq!(chamadas.get(), 1);

    // Com unwrap_or_else, a closure NEM é invocada quando é Some.
    let r2 = presente.unwrap_or_else(calcular_padrao);
    assert_eq!(r2, "existente");
    assert_eq!(chamadas.get(), 1);

    // Já em None, a closure roda normalmente.
    let ausente: Option<String> = None;
    let r3 = ausente.unwrap_or_else(calcular_padrao);
    assert_eq!(r3, "calculado");
    assert_eq!(chamadas.get(), 2);

    // unwrap_or_default usa T::default() sem custo extra para String vazia.
    let vazio: Option<String> = None;
    assert_eq!(vazio.unwrap_or_default(), "");
}
```

A regra de ouro é direta:

- Use `unwrap_or` apenas para constantes baratas, literais ou variáveis já computadas (como `opt.unwrap_or(0)` ou `opt.unwrap_or("anônimo")`).
- Use `unwrap_or_else` sempre que o fallback envolver alocação (como `String::from("...")` ou `vec![...]`), chamada de função, leitura de configuração ou efeitos colaterais.
- Use `unwrap_or_default` quando o valor padrão natural do tipo (`Default::default()`) for exatamente o que você quer.

> **Dica:** A mesma distinção vale para `map_or(padrao, f)` (imediato) versus `map_or_else(fallback, f)` (preguiçoso), que transformam o valor de `Some` e já desembrulham para o tipo final `U` em uma única chamada.

## Combinadores: map e and_then {#combinadores-map-e-and_then}

Em vez de empilhar `match` dentro de `match`, você pode encadear operações sobre um `Option` usando combinadores. Se em qualquer etapa o valor virar `None`, as etapas seguintes são simplesmente ignoradas e `None` atravessa o restante da cadeia.

### `map` vs `and_then`

Essa é provavelmente a dupla que mais confunde quem está começando:

- `map` recebe `FnOnce(T) -> U`: transforma o valor interno e embrulha automaticamente o retorno em `Some`. Se você passar uma função que já retorna `Option<U>`, vai acabar com um tipo aninhado `Option<Option<U>>`.
- `and_then` recebe `FnOnce(T) -> Option<U>`: espera que a sua função *também* possa falhar (retornando `Option<U>`) e evita o aninhamento. Em outras linguagens, essa operação costuma ser chamada de `flat_map` ou `bind`.

```rust
fn primeiro_numero(texto: &str) -> Option<i32> {
    texto.split_whitespace().next()?.parse().ok()
}

fn main() {
    let entrada = Some("42 itens");

    // `map` aplica uma função infalível: &str -> usize
    let tamanho: Option<usize> = entrada.map(|s| s.len());
    assert_eq!(tamanho, Some(8));

    // Armadilha: usar `map` com função que retorna Option gera Option<Option<i32>>
    let aninhado: Option<Option<i32>> = entrada.map(primeiro_numero);
    assert_eq!(aninhado, Some(Some(42)));

    // `and_then` mantém apenas um nível: Option<i32>
    let numero: Option<i32> = entrada.and_then(primeiro_numero);
    assert_eq!(numero, Some(42));
}
```

### `filter`, `flatten`, `zip` e `transpose`

Além de `map` e `and_then`, outros combinadores resolvem situações muito comuns:

- `filter`: mantém `Some(v)` apenas se o predicado `FnOnce(&T) -> bool` retornar `true`; caso contrário, transforma em `None`.
- `flatten`: remove exatamente um nível de `Option<Option<T>>`, transformando `Some(Some(x))` em `Some(x)` e `Some(None)` ou `None` em `None`.
- `zip`: combina dois `Option`s em `Option<(T, U)>`, retornando `Some((a, b))` somente se ambos forem `Some`.
- `transpose`: inverte a ordem de `Option<Result<T, E>>` para `Result<Option<T>, E>` (muito útil quando um campo opcional precisa ser validado ou convertido).
- `inspect`: executa uma função com `&T` (por exemplo, um log de depuração) sem alterar nem consumir o `Option`.

```rust
fn main() {
    let par = Some(8).filter(|n| n % 2 == 0);
    let impar_filtrado = Some(7).filter(|n| n % 2 == 0);
    assert_eq!(par, Some(8));
    assert_eq!(impar_filtrado, None);

    // flatten remove um nível de aninhamento
    assert_eq!(Some(Some(10)).flatten(), Some(10));
    assert_eq!(Some(None::<i32>).flatten(), None);

    // zip só tem sucesso se os dois lados forem Some
    let usuario = Some("Lucas");
    let idade = Some(28);
    assert_eq!(usuario.zip(idade), Some(("Lucas", 28)));
    assert_eq!(usuario.zip(None::<u32>), None);

    // transpose: útil ao validar um Option<&str> com parse()
    let texto: Option<&str> = Some("123");
    let valido: Result<Option<i32>, _> = texto.map(str::parse).transpose();
    assert_eq!(valido, Ok(Some(123)));

    let ausente: Option<&str> = None;
    let nada: Result<Option<i32>, _> = ausente.map(str::parse).transpose();
    assert_eq!(nada, Ok(None));

    let invalido: Option<&str> = Some("abc");
    assert!(invalido.map(str::parse::<i32>).transpose().is_err());
}
```

### Operadores lógicos: `or`, `or_else`, `and` e `xor`

Você também pode combinar `Option` como valores booleanos em que `Some` age como verdadeiro e `None` como falso:

| Método | Recebe | Comportamento |
| --- | --- | --- |
| `a.and(b)` | `Option<U>` (imediato) | Retorna `b` se `a` for `Some`; senão `None` |
| `a.or(b)` | `Option<T>` (imediato) | Retorna `a` se for `Some`; senão `b` |
| `a.or_else(f)` | `FnOnce() -> Option<T>` (preguiçoso) | Retorna `a` se for `Some`; senão chama `f()` |
| `a.xor(b)` | `Option<T>` (imediato) | Retorna `Some` apenas se *exatamente um* dos dois for `Some` |

```rust
fn main() {
    let config_cli: Option<&str> = None;
    let config_env = Some("producao");

    let ambiente = config_cli
        .or(config_env)
        .or_else(|| Some("desenvolvimento"));
    assert_eq!(ambiente, Some("producao"));

    assert_eq!(Some(1).xor(None), Some(1));
    assert_eq!(Some(1).xor(Some(2)), None);
}
```

### Convertendo para `Result`: `ok_or` e `ok_or_else`

Quando um `Option::None` precisa virar um erro com explicação para ser propagado com `?` em uma função que retorna `Result<T, E>`, use `ok_or` (imediato) ou `ok_or_else` (preguiçoso):

```rust
fn buscar_porta(args: &[&str]) -> Result<u16, String> {
    let bruto = args
        .first()
        .ok_or_else(|| String::from("porta não informada"))?;
    bruto
        .parse::<u16>()
        .map_err(|e| format!("porta inválida '{bruto}': {e}"))
}

fn main() {
    assert_eq!(buscar_porta(&["8080"]), Ok(8080));
    assert!(buscar_porta(&[]).is_err());
    assert!(buscar_porta(&["xyz"]).is_err());
}
```

Note que usamos `ok_or_else` em vez de `ok_or(String::from(...))` para não alocar a `String` de erro no caminho feliz em que `args.first()` retorna `Some`.

## Referências e mutação in-place {#referencias-e-mutacao-in-place}

Combinadores como `map` e `and_then` **consomem** `self` por valor. Se você tiver um `Option<String>` e quiser apenas inspecionar o texto sem perder a posse da `String` (ou se estiver dentro de uma função que recebe `&Option<String>`), o compilador impedirá mover o valor de dentro da referência.

É aí que entram os adaptadores de referência:

- `as_ref()`: converte `&Option<T>` em `Option<&T>`.
- `as_mut()`: converte `&mut Option<T>` em `Option<&mut T>`.
- `as_deref()`: converte `&Option<T>` em `Option<&T::Target>` (por exemplo, `&Option<String>` vira `Option<&str>` e `&Option<Vec<i32>>` vira `Option<&[i32]>`).
- `as_deref_mut()`: versão mutável de `as_deref`.
- `copied()` e `cloned()`: convertem `Option<&T>` (ou `Option<&mut T>`) em `Option<T>`. Use `copied` para tipos baratos que implementam `Copy` e `cloned` para tipos que implementam `Clone`.

```rust
fn main() {
    let nome: Option<String> = Some(String::from("Marina"));

    // as_ref evita mover a String para fora de `nome`
    let comprimento: Option<usize> = nome.as_ref().map(|s| s.len());
    assert_eq!(comprimento, Some(6));
    assert_eq!(nome.as_deref(), Some("Marina")); // já vira Option<&str>!

    // A posse de `nome` permanece intacta
    assert!(nome.is_some());

    let numero = Some(10);
    let referencia: Option<&i32> = numero.as_ref();
    let copia: Option<i32> = referencia.copied();
    assert_eq!(copia, Some(10));
}
```

### Modificando um `Option` no próprio lugar

Às vezes você tem `&mut Option<T>` (por exemplo, um campo de uma `struct`) e precisa alterar o conteúdo ou retirar o valor mantendo a `struct` válida:

- `take()`: retira o valor de dentro do `Option`, deixando `None` no lugar, e devolve o `Option<T>` original. É indispensável quando você não pode mover um campo diretamente de `&mut self`.
- `replace(novo)`: troca o conteúdo por `Some(novo)` e devolve o valor anterior (se existia).
- `insert(novo)`: substitui o conteúdo por `Some(novo)`, descartando o antigo, e devolve `&mut T` para o novo valor.
- `get_or_insert(valor)` / `get_or_insert_with(f)` / `get_or_insert_default()`: se já houver `Some(v)`, devolvem `&mut v`; se for `None`, inserem o novo valor (com avaliação imediata, preguiçosa ou `Default`) e devolvem `&mut T`.

```rust
struct Sessao {
    token: Option<String>,
    visitas: Option<u32>,
}

impl Sessao {
    fn encerrar(&mut self) -> Option<String> {
        // Move a String para fora sem violar as regras de empréstimo, deixando None.
        self.token.take()
    }

    fn registrar_visita(&mut self) -> u32 {
        let contador = self.visitas.get_or_insert_default();
        *contador += 1;
        *contador
    }
}

fn main() {
    let mut sessao = Sessao {
        token: Some(String::from("abc123")),
        visitas: None,
    };

    assert_eq!(sessao.registrar_visita(), 1);
    assert_eq!(sessao.registrar_visita(), 2);

    let antigo = sessao.token.replace(String::from("xyz789"));
    assert_eq!(antigo.as_deref(), Some("abc123"));
    assert_eq!(sessao.encerrar().as_deref(), Some("xyz789"));
    assert!(sessao.token.is_none());
}
```

## Iteração e `collect::<Option<Vec<_>>>()`

`Option<T>` implementa `IntoIterator` (além dos métodos `iter`, `iter_mut` e `into_iter`), comportando-se como um iterador de **um** elemento quando é `Some(v)` ou de **zero** elementos quando é `None`.

Isso permite dois truques muito elegantes em Rust idiomático:

1. **Inserção condicional com `chain`:** como todos os ramos de uma função que retorna `impl Iterator` precisam ter o mesmo tipo concreto, você pode encadear um `Option` em vez de alternar entre `std::iter::once` e `std::iter::empty`.
2. **Descartar `None` com `flatten`:** em um iterador de `Option<T>`, `.flatten()` mantém apenas os valores internos de `Some`.

Além disso, `Option` implementa `FromIterator`, permitindo coletar um iterador de `Option<T>` em um `Option<Vec<T>>`. O comportamento é **tudo ou nada** com curto-circuito: se todos os itens forem `Some`, você obtém `Some(vec![...])`; se pelo menos um item for `None`, o resultado inteiro vira `None` (e a iteração para assim que o primeiro `None` aparece). O mesmo vale para `sum()` e `product()`.

```rust
fn sequencia_com_bonus(incluir_bonus: bool) -> impl Iterator<Item = i32> {
    let bonus = if incluir_bonus { Some(99) } else { None };
    (1..=3).chain(bonus).chain(4..=5)
}

fn main() {
    assert_eq!(
        sequencia_com_bonus(true).collect::<Vec<_>>(),
        vec![1, 2, 3, 99, 4, 5]
    );
    assert_eq!(
        sequencia_com_bonus(false).collect::<Vec<_>>(),
        vec![1, 2, 3, 4, 5]
    );

    // flatten ignora os valores None e extrai apenas os Some
    let leituras = [Some(10), None, Some(20), None, Some(30)];
    let validas: Vec<i32> = leituras.into_iter().flatten().collect();
    assert_eq!(validas, vec![10, 20, 30]);

    // collect::<Option<Vec<_>>> exige que todos os itens sejam Some
    let todos_ok = [Some(2), Some(4), Some(6)];
    let com_falha = [Some(2), None, Some(6)];
    assert_eq!(todos_ok.into_iter().collect::<Option<Vec<_>>>(), Some(vec![2, 4, 6]));
    assert_eq!(com_falha.into_iter().collect::<Option<Vec<_>>>(), None);

    // Sum e Product também propagam None
    assert_eq!([Some(10), Some(20)].into_iter().sum::<Option<i32>>(), Some(30));
    assert_eq!([Some(10), None].into_iter().sum::<Option<i32>>(), None);

    // Na ordenação padrão (PartialOrd/Ord), None é menor que qualquer Some
    assert!(None < Some(0));
    assert!(Some(1) < Some(2));
}
```

## Para saber mais na documentação oficial

- [Módulo `std::option`](https://doc.rust-lang.org/std/option/index.html): visão geral, tabela completa da otimização de ponteiro nulo (NPO) e operadores booleanos.
- [Enum `std::option::Option`](https://doc.rust-lang.org/std/option/enum.Option.html): referência completa de todos os métodos e implementações de traits.
- [Módulo `std::num`](https://doc.rust-lang.org/std/num/index.html): tipos `NonZero*` que garantem NPO quando combinados com `Option`.
- [Trait `std::iter::FromIterator`](https://doc.rust-lang.org/std/iter/trait.FromIterator.html): detalhes de como `collect()` produz coleções e tipos como `Option<Vec<T>>`.
