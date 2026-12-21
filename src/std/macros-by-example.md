# Guia Prático de `macro_rules!`

Você já usa macros declarativas desde o primeiro capítulo do livro: `println!`, `vec!`, `assert_eq!` e `matches!`. No Capítulo 20 (`../ch20-05-macros.md`), você teve uma primeira visão de como macros funcionam por cima. Agora vamos mergulhar em `macro_rules!` (chamadas oficialmente de *macros by example*) com foco prático: como ler macros complexas em crates reais e como escrever as suas próprias com segurança e legibilidade.

Antes de escrever qualquer macro, vale uma regra de ouro: **se uma função normal, genérica ou trait resolver o problema, prefira a função**. Funções têm verificação de tipos mais clara, mensagens de erro amigáveis e não aumentam o tempo de compilação. Macros brilham quando você precisa de algo que funções não fazem: número variável de argumentos, aceitar trechos sintáticos (como nomes de campos ou padrões), gerar `impl` repetitivos ou reduzir *boilerplate* estrutural sem perda de desempenho.

## Anatomia de uma Macro {#anatomia-de-uma-macro}

Uma macro declarativa funciona como um grande `match`, mas em vez de casar valores em tempo de execução, ela casa **árvores de *tokens*** em tempo de compilação e as substitui pelo código expandido.

Cada regra (chamada de *braço*) tem o formato:

```text
($padrao) => { $expansao };
```

- O lado esquerdo (`Matcher`) define a sintaxe aceita, cercada por `()`, `[]` ou `{}`.
- O lado direito (`Transcriber`) define o código Rust gerado no lugar da chamada, também cercado por `()`, `[]` ou `{}`.
- Quando a macro é invocada, o compilador testa os braços **de cima para baixo** e usa o **primeiro braço que casar**. Se o código gerado por esse braço causar um erro de compilação depois, o compilador **não** volta para tentar os braços seguintes.
- Outro detalhe importante: não existe *lookahead* arbitrário ao casar regras. Se dois padrões forem ambíguos token a token (como `$($i:ident)* $j:ident`), o compilador recusa imediatamente com erro de ambiguidade local.

### Múltiplos braços e recursão

Como uma macro pode chamar a si mesma, múltiplos braços permitem oferecer atalhos (valores padrão), aceitar formatos diferentes ou processar listas recursivamente (o famoso padrão *TT muncher*). Lembre-se de que macros podem ser chamadas com `()`, `[]` ou `{}` independentemente do delimitador usado na definição: por convenção, usamos `vec![...]` para estruturas tipo lista, `println!(...)` para chamadas parecidas com funções e `thread_local! { ... }` para blocos de declaração.

```rust
macro_rules! criar_saudacao {
    // Braço 1: sem argumentos, usa um texto padrão.
    () => {
        String::from("Olá, mundo!")
    };
    // Braço 2: apenas o nome, usa a saudação padrão.
    ($nome:expr) => {
        criar_saudacao!("Olá", $nome)
    };
    // Braço 3: saudação personalizada + nome.
    ($prefixo:expr, $nome:expr) => {
        format!("{}, {}!", $prefixo, $nome)
    };
}

fn main() {
    assert_eq!(criar_saudacao!(), "Olá, mundo!");
    assert_eq!(criar_saudacao!("Rust"), "Olá, Rust!");
    assert_eq!(criar_saudacao!("Bom dia", "Brasil"), "Bom dia, Brasil!");
}
```

Note que, no lado direito (expansão), escrevemos apenas `$nome`, sem repetir `:expr`. O tipo de fragmento é especificado somente no padrão.

## Especificadores de Fragmento {#especificadores-de-fragmento}

As variáveis precedidas por `$` no padrão são chamadas de *metavariáveis*. O que vem depois dos dois-pontos é o **especificador de fragmento** (*fragment specifier*), que indica qual elemento sintático do Rust aquela metavariável aceita.

| Especificador | O que casa | Exemplo de entrada válida | Uso típico |
| --- | --- | --- | --- |
| `expr` | Uma expressão Rust | `1 + 2`, `x.len()`, `if c { 1 } else { 2 }` | Argumentos computáveis (`assert!`, `vec!`). |
| `ident` | Um identificador (nome) | `contador`, `MeuTipo`, `r#type` | Gerar nomes de funções, campos ou variáveis. |
| `ty` | Um tipo | `i32`, `Vec<String>`, `&'static str` | Gerar structs ou implementações de *traits*. |
| `pat` | Um padrão (*pattern*), incluindo `\|` | `Some(x)`, `1 \| 2`, `Ok(v)` | Macros parecidas com `matches!`. |
| `stmt` | Uma instrução sem `;` final | `let x = 5`, `println!("oi")` | Envolver sequências de código. |
| `block` | Um bloco `{ ... }` | `{ let a = 1; a + 2 }` | Delimitar escopos ou blocos executáveis. |
| `literal` | Um literal (com sinal `-` opcional) | `42`, `-3.14`, `"abc"`, `true` | Constantes, strings de formato, validação estática. |
| `item` | Um item de módulo/bloco | `fn foo() {}`, `struct A;` | Decorar ou encapsular definições completas. |
| `path` | Um caminho de tipo (`TypePath`) | `std::io::Error`, `Vec::<i32>` | Importações, nomes qualificados e *enums*. |
| `tt` | Uma única *token tree* | `x`, `+`, `(a, b)`, `{ ... }` | Encaminhar sintaxe livre ou criar DSLs. |

Além dos dez principais acima, a referência também inclui `lifetime` (`'a`), `meta` (conteúdo de atributo como `derive(Debug)`), `vis` (qualificador de visibilidade como `pub` ou vazio), `pat_param` (padrão sem `|` no topo) e `expr_2021`.

> **Nota (Edição 2024):** na Edição 2024, o especificador `$x:expr` passou a aceitar também expressões `_` e blocos inline `const { ... }` no nível raiz. Se uma macro antiga depender do comportamento anterior (por exemplo, para não entrar em conflito com um braço que casa literalmente `_`), existe `expr_2021` para compatibilidade retroativa.

### Restrição de *follow-set* e cuidado com precedência

Por segurança sintática, depois de certos fragmentos (`expr`, `stmt`, `pat`, `ty`, `path`) a macro só permite determinados tokens imediatamente seguintes. Por exemplo, `$e:expr` pode ser seguido por `,`, `;` ou `=>`, mas **não** por um identificador solto (como `$e:expr foo`), porque versões futuras da linguagem poderiam tornar a análise ambígua. Já `$t:tt` não sofre essa restrição, motivo pelo qual macros complexas que implementam DSLs costumam casar `tt`.

Outro cuidado clássico com `$e:expr`: ao combinar expressões dentro da expansão com operadores (`$a * $b`), envolva o fragmento entre parênteses (`($a) * ($b)`) quando necessário ou tenha em mente que o Rust já preserva agrupamento sintático em fragmentos `expr` em quase todos os contextos, mas parênteses extras em aritmética evitam surpresas caso o usuário leia o código mentalmente como substituição textual.

```rust
macro_rules! definir_medida {
    // Combina `ident` (nome da struct) e `ty` (tipo interno).
    ($nome:ident, $tipo:ty) => {
        #[derive(Debug, PartialEq, Clone, Copy)]
        struct $nome($tipo);

        impl $nome {
            fn valor(self) -> $tipo {
                self.0
            }
        }
    };
}

macro_rules! checar_padrao {
    // Combina `expr` e `pat` (na Edição 2021+ `pat` aceita `|` no topo).
    ($valor:expr, $padrao:pat) => {
        match $valor {
            $padrao => true,
            _ => false,
        }
    };
}

definir_medida!(Metros, f64);

fn main() {
    let distancia = Metros(12.5);
    assert_eq!(distancia.valor(), 12.5);

    let codigo = Some(200);
    assert!(checar_padrao!(codigo, Some(200 | 201)));
    assert!(!checar_padrao!(codigo, None));
}
```

## Repetições {#repeticoes}

Sem repetições, macros só aceitariam quantidades fixas de argumentos. A sintaxe de repetição envolve o trecho repetido em `$( ... )`, seguido de um **separador opcional** (qualquer token que não seja delimitador nem operador de repetição, como `,` ou `;`) e um **operador de repetição**:

- **`*`**: zero ou mais repetições (como em `vec![]` e `vec![1, 2, 3]`).
- **`+`**: uma ou mais repetições (falha se nenhum item for passado).
- **`?`**: zero ou uma repetição (útil para um token opcional; nesse caso não aceita separador).

### O truque da vírgula final opcional: `$(,)?`

Em Rust, usuários adoram deixar uma vírgula sobrando no final de listas multilinha (*trailing comma*). Se você escrever apenas `$($elem:expr),*`, chamar `minha_macro!(1, 2,)` falha! Adicionar `$(,)?` logo após a repetição aceita tanto com quanto sem a vírgula final:

```text
( $( $elem:expr ),* $(,)? )
```

Repare também que, quando você usa `$( ... )+` ou `$( ... )*` na expansão, precisa garantir que **todas as metavariáveis repetidas** no mesmo bloco tenham o mesmo número de elementos. Caso contrário, o compilador gera erro na expansão.

```rust
use std::collections::HashMap;

macro_rules! mapa {
    // Caso especial para mapa vazio com inferência de tipo.
    () => {
        HashMap::new()
    };
    // Uma ou mais duplas chave => valor, com vírgula final opcional.
    ( $( $chave:expr => $valor:expr ),+ $(,)? ) => {{
        // Bloco interno `{ ... }` permite múltiplas instruções e retorna o HashMap.
        let mut m = HashMap::new();
        $(
            m.insert($chave, $valor);
        )+
        m
    }};
}

// Exemplo com `$( ... )?` para tornar uma opção opcional (o prefixo `@max` evita ambiguidade com `expr`).
macro_rules! somar_com_limite {
    ( $( @max $limite:expr ; )? $( $num:expr ),* $(,)? ) => {{
        let mut soma = 0;
        $(
            soma += $num;
        )*
        $(
            if soma > $limite {
                soma = $limite;
            }
        )?
        soma
    }};
}

fn main() {
    let vazio: HashMap<&str, i32> = mapa!();
    assert!(vazio.is_empty());

    let portas = mapa! {
        "http" => 80,
        "https" => 443,
    }; // note a vírgula final opcional!
    assert_eq!(portas.get("https"), Some(&443));

    assert_eq!(somar_com_limite!(10, 20, 30), 60);
    assert_eq!(somar_com_limite!(@max 45; 10, 20, 30), 45);
}
```

> **Dica:** quando uma macro precisa avaliar uma expressão `$e` mais de uma vez (por exemplo, para verificar e depois retornar o valor), vincule-a antes a uma variável local (`let val = $e;`). Caso contrário, se alguém passar uma expressão com efeito colateral (como `pop()` ou `contador += 1`), ela seria executada várias vezes!

## Higiene e Escopo {#higiene-e-escopo}

Se você já usou macros `#define` em C, conhece o pesadelo clássico: uma variável temporária `tmp` criada dentro da macro colide silenciosamente com uma variável `tmp` de quem chamou a macro. Em Rust, macros declarativas têm **higiene de sítio misto** (*mixed-site hygiene*):

- **Variáveis locais e rótulos de laço/bloco** (`let`, `'loop_label`) definidos dentro da macro pertencem ao mundo interno da expansão e **não colidem** com variáveis homônimas no código de quem chamou a macro! E vice-versa: a macro também não enxerga uma variável local do chamador a menos que ela seja passada explicitamente como argumento (`$x`).
- **Itens** como funções, tipos, constantes e métodos são resolvidos no **local de invocação** (o que explica por que você não precisa importar `HashMap` se o usuário tiver outro `HashMap` ou por que precisa usar caminhos absolutos como `::std::collections::HashMap` ou `$crate::...` em bibliotecas públicas!).

### Ordem de definição (escopo textual)

Por padrão, `macro_rules!` segue **escopo textual**: dentro do mesmo módulo ou crate, uma macro só pode ser chamada **depois** da linha onde foi definida. Além disso, se um módulo `filho` quiser usar uma macro definida em `pai`, a declaração da macro precisa aparecer antes de `mod filho;`.

Quando você quer que a macro funcione em qualquer lugar do crate (ou para outros crates que dependem do seu) por meio de `use`, há duas ferramentas:

1. **`#[macro_export]`**: exporta a macro na raiz do crate (`meu_crate::minha_macro!`), mesmo que ela tenha sido escrita dentro de um submódulo. Ela passa a participar do escopo baseado em caminhos (`use meu_crate::minha_macro;`).
2. **`$crate`**: uma metavariável especial que sempre se expande para o caminho do **crate onde a macro foi definida**, não importa em qual crate ou módulo ela seja chamada! Se sua macro chama uma função auxiliar `ajuda()` ou outra macro do próprio crate, escrever `$crate::ajuda()` evita erros caso o usuário não tenha importado `ajuda`.

> **Atenção:** `$crate` resolve o problema de caminho, mas **não** ignora privacidade! Qualquer função, struct ou módulo referenciado por `$crate::modulo::item` ainda precisa ser `pub` (ou `#[macro_export]` no caso de macros auxiliares), pois será acessado a partir do código do chamador.

```rust
fn main() {
    // Demonstração de higiene: `temp` fora e `temp` dentro da macro são distintas.
    macro_rules! dobrar_via_temp {
        ($x:expr) => {{
            let temp = $x;
            temp + temp
        }};
    }

    let temp = 100;
    let resultado = dobrar_via_temp!(temp + 5);

    // O `temp` externo não foi sobrescrito pela variável interna da macro!
    assert_eq!(temp, 100);
    assert_eq!(resultado, 210);
}
```

E, para ilustrar um caso real de biblioteca pública com `#[macro_export]` e `$crate`:

```rust,no_run
pub mod util {
    pub fn formatar_tag(msg: &str) -> String {
        format!("[TAG] {msg}")
    }
}

#[macro_export]
macro_rules! tag {
    ($msg:expr) => {
        // Funciona em qualquer crate consumidor sem exigir `use meu_crate::util;`
        $crate::util::formatar_tag($msg)
    };
}

fn main() {
    assert_eq!(tag!("pronto"), "[TAG] pronto");
}
```

> **Nota:** quando o exemplo acima é compilado em um crate de biblioteca real, qualquer consumidor pode fazer `use meu_crate::tag;` e chamar `tag!("pronto")` sem importar `util`. Em um arquivo de exemplo da `std`, `::std::...` cumpre papel semelhante para apontar diretamente para a biblioteca padrão.

## Para saber mais na documentação oficial

- [The Rust Reference: Macros by Example](https://doc.rust-lang.org/reference/macros-by-example.html)
- [The Rust Reference: Macros (Visão Geral)](https://doc.rust-lang.org/reference/macros.html)
- [The Rust Programming Language: Cap. 20.5 - Macros](https://doc.rust-lang.org/book/ch20-05-macros.html)
- [`std::matches!`](https://doc.rust-lang.org/std/macro.matches.html) e [`std::vec!`](https://doc.rust-lang.org/std/macro.vec.html) (ótimos exemplos de macros da `std` para inspecionar via botão *Source*)
