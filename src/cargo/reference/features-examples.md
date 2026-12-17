<a id="features-examples"></a>
# Exemplos de Features

Os itens a seguir ilustram alguns exemplos do mundo real de *features* em ação.

<a id="minimizing-build-times-and-file-sizes"></a>
## Minimizando tempos de compilação e tamanhos de arquivo

Alguns *packages* usam *features* para que, caso as *features* não estejam habilitadas, o
tamanho do *crate* e o tempo de compilação sejam reduzidos. Alguns exemplos são:

* [`syn`] é um *crate* popular para fazer parsing de código Rust. Como é muito popular,
  é útil reduzir o tempo de compilação, já que ele afeta muitos projetos. Ele possui
  uma [lista claramente documentada][syn-features] de *features* que podem ser usadas para
  minimizar a quantidade de código que ele contém.
* [`regex`] possui [várias *features*][regex-features] que são [bem
  documentadas][regex-docs]. Remover o suporte a Unicode pode reduzir o
  tamanho do arquivo resultante, pois elimina algumas tabelas grandes.
* [`winapi`] possui [um grande número][winapi-features] de *features* que
  limitam quais bindings da API do Windows ele suporta.
* [`web-sys`] é outro exemplo semelhante ao `winapi`, fornecendo uma [enorme
  área de superfície][web-sys-features] de bindings de API que são limitados pelo uso de
  *features*.

[`winapi`]: https://crates.io/crates/winapi
[winapi-features]: https://github.com/retep998/winapi-rs/blob/0.3.9/Cargo.toml#L25-L431
[`regex`]: https://crates.io/crates/regex
[`syn`]: https://crates.io/crates/syn
[syn-features]: https://docs.rs/syn/1.0.54/syn/#optional-features
[regex-features]: https://github.com/rust-lang/regex/blob/1.4.2/Cargo.toml#L33-L101
[regex-docs]: https://docs.rs/regex/1.4.2/regex/#crate-features
[`web-sys`]: https://crates.io/crates/web-sys
[web-sys-features]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/crates/web-sys/Cargo.toml#L32-L1395

<a id="extending-behavior"></a>
## Estendendo o comportamento

O *package* [`serde_json`] possui uma [*feature* `preserve_order`][serde_json-preserve_order]
que [altera o comportamento][serde_json-code] dos mapas JSON para preservar a
ordem em que as chaves são inseridas. Observe que ela habilita uma dependência opcional
[`indexmap`] para implementar o novo comportamento.

Ao alterar o comportamento dessa maneira, tenha cuidado para garantir que as alterações sejam
[compatíveis com SemVer][SemVer compatible]. Isto é, habilitar a *feature* não deve quebrar códigos que
normalmente compilam com a *feature* desabilitada.

[`serde_json`]: https://crates.io/crates/serde_json
[serde_json-preserve_order]: https://github.com/serde-rs/json/blob/v1.0.60/Cargo.toml#L53-L56
[SemVer compatible]: features.md#semver-compatibility
[serde_json-code]: https://github.com/serde-rs/json/blob/v1.0.60/src/map.rs#L23-L26
[`indexmap`]: https://crates.io/crates/indexmap

<a id="no_std-support"></a>
## Suporte a `no_std`

Alguns *packages* querem suportar tanto ambientes [`no_std`] quanto `std`. Isso é
útil para suportar plataformas embarcadas e com recursos limitados, mas ainda
permitindo capacidades estendidas para plataformas que suportam a biblioteca padrão
completa.

O *package* [`wasm-bindgen`] define uma [*feature* `std`][wasm-bindgen-std] que
é [habilitada por padrão][wasm-bindgen-default]. No topo da biblioteca, ele
[habilita incondicionalmente o atributo `no_std`][wasm-bindgen-no_std]. Isso
garante que `std` e o [prelúdio de `std`][`std` prelude] não estejam automaticamente no escopo.
Em seguida, em vários pontos do código ([exemplo1][wasm-bindgen-cfg1],
[exemplo2][wasm-bindgen-cfg2]), ele usa atributos `#[cfg(feature = "std")]`
para habilitar condicionalmente funcionalidades extras que exigem `std`.

[`no_std`]: https://doc.rust-lang.org/reference/names/preludes.html#the-no_std-attribute
[`wasm-bindgen`]: https://crates.io/crates/wasm-bindgen
[`std` prelude]: https://doc.rust-lang.org/std/prelude/index.html
[wasm-bindgen-std]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/Cargo.toml#L25
[wasm-bindgen-default]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/Cargo.toml#L23
[wasm-bindgen-no_std]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/src/lib.rs#L8
[wasm-bindgen-cfg1]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/src/lib.rs#L270-L273
[wasm-bindgen-cfg2]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/src/lib.rs#L67-L75

<a id="re-exporting-dependency-features"></a>
## Reexportando *features* de dependências

Pode ser conveniente reexportar as *features* de uma dependência. Isso permite
que o usuário que depende do *crate* controle essas *features* sem precisar
especificar essas dependências diretamente. Por exemplo, [`regex`] [reexporta as
*features*][regex-re-export] do *package* [`regex_syntax`][regex_syntax-features].
Usuários de `regex` não precisam saber sobre o *package* `regex_syntax`,
mas ainda podem acessar as *features* que ele contém.

[regex-re-export]: https://github.com/rust-lang/regex/blob/1.4.2/Cargo.toml#L65-L89
[regex_syntax-features]: https://github.com/rust-lang/regex/blob/1.4.2/regex-syntax/Cargo.toml#L17-L32

<a id="vendoring-of-c-libraries"></a>
## *Vendoring* de bibliotecas C

Alguns *packages* fornecem bindings para bibliotecas C comuns (às vezes chamados de
[*crates* "sys"][sys]). Às vezes, esses *packages* oferecem a escolha entre usar a
biblioteca C instalada no sistema ou compilá-la a partir do código-fonte. Por exemplo,
o *package* [`openssl`] possui uma [*feature* `vendored`][openssl-vendored] que
habilita a *feature* `vendored` correspondente de [`openssl-sys`]. O
script de build (`build.rs`) de `openssl-sys` possui alguma [lógica condicional][openssl-sys-cfg] que
faz com que ele compile a partir de uma cópia local do código-fonte do OpenSSL em vez de
usar a versão do sistema.

O *package* [`curl-sys`] é outro exemplo em que a [*feature* `static-curl`][curl-sys-static]
faz com que ele compile o libcurl a partir do código-fonte. Observe que
ele também possui uma *feature* [`force-system-lib-on-osx`][curl-sys-macos] que o força
[a usar o libcurl do sistema][curl-sys-macos-code], sobrescrevendo a
configuração `static-curl`.

[`openssl`]: https://crates.io/crates/openssl
[`openssl-sys`]: https://crates.io/crates/openssl-sys
[sys]: build-scripts.md#-sys-packages
[openssl-vendored]: https://github.com/sfackler/rust-openssl/blob/openssl-v0.10.31/openssl/Cargo.toml#L19
[build script]: build-scripts.md
[openssl-sys-cfg]: https://github.com/sfackler/rust-openssl/blob/openssl-v0.10.31/openssl-sys/build/main.rs#L47-L54
[`curl-sys`]: https://crates.io/crates/curl-sys
[curl-sys-static]: https://github.com/alexcrichton/curl-rust/blob/0.4.34/curl-sys/Cargo.toml#L49
[curl-sys-macos]: https://github.com/alexcrichton/curl-rust/blob/0.4.34/curl-sys/Cargo.toml#L52
[curl-sys-macos-code]: https://github.com/alexcrichton/curl-rust/blob/0.4.34/curl-sys/build.rs#L15-L20

<a id="feature-precedence"></a>
## Precedência de *features*

Alguns *packages* podem ter *features* mutuamente exclusivas. Uma opção para lidar com isso
é preferir uma *feature* em relação a outra. O *package* [`log`] é um exemplo. Ele
possui [várias *features*][log-features] para escolher o nível máximo de registro de logs em
tempo de compilação, descritas [aqui][log-docs]. Ele usa [`cfg-if`] para [escolher uma
precedência][log-cfg-if]. Se múltiplas *features* forem habilitadas, os níveis "max"
mais altos terão preferência sobre os níveis mais baixos.

[`log`]: https://crates.io/crates/log
[log-features]: https://github.com/rust-lang/log/blob/0.4.11/Cargo.toml#L29-L42
[log-docs]: https://docs.rs/log/0.4.11/log/#compile-time-filters
[log-cfg-if]: https://github.com/rust-lang/log/blob/0.4.11/src/lib.rs#L1422-L1448
[`cfg-if`]: https://crates.io/crates/cfg-if

<a id="proc-macro-companion-package"></a>
## *Package* auxiliar de *proc-macro*

Alguns *packages* possuem uma *proc-macro* intimamente ligada a eles. No entanto, nem
todos os usuários precisarão usar a *proc-macro*. Ao tornar a *proc-macro* uma
dependência opcional, você permite escolher convenientemente se ela é incluída ou
não. Isso é útil porque, às vezes, a versão da *proc-macro* precisa
permanecer sincronizada com o *package* pai, e você não quer forçar os usuários a
terem que especificar ambas as dependências e mantê-las sincronizadas.

Um exemplo é o [`serde`], que possui uma *feature* [`derive`][serde-derive] que
habilita a *proc-macro* [`serde_derive`]. O *crate* `serde_derive` é muito
fortemente acoplado ao `serde`, portanto utiliza um [requisito de versão de
igualdade][serde-equals] para garantir que permaneçam sincronizados.

[`serde`]: https://crates.io/crates/serde
[`serde_derive`]: https://crates.io/crates/serde_derive
[serde-derive]: https://github.com/serde-rs/serde/blob/v1.0.118/serde/Cargo.toml#L34-L35
[serde-equals]: https://github.com/serde-rs/serde/blob/v1.0.118/serde/Cargo.toml#L17

<a id="nightly-only-features"></a>
## *Features* exclusivas do *nightly*

Alguns *packages* desejam experimentar APIs ou recursos da linguagem que estão
disponíveis apenas no [canal *nightly*][nightly channel] do Rust. No entanto, eles podem não querer exigir
que seus usuários também utilizem o canal *nightly*. Um exemplo é o [`wasm-bindgen`],
que possui uma [*feature* `nightly`][wasm-bindgen-nightly] que habilita uma
[API estendida][wasm-bindgen-unsize] que utiliza o *trait* marcador [`Unsize`],
disponível apenas no canal *nightly* no momento em que este texto foi escrito.

Observe que, na raiz do *crate*, ele usa [`cfg_attr` para habilitar a *feature*
*nightly*][wasm-bindgen-cfg_attr]. Tenha em mente que o [atributo `feature`][`feature` attribute]
não tem relação com as *features* do Cargo, e é usado para optar por recursos experimentais da
linguagem.

A [*feature* `simd_support`][rand-simd_support] do *package* [`rand`] é outro exemplo,
pois depende de uma dependência que só compila no canal *nightly*.

[`wasm-bindgen`]: https://crates.io/crates/wasm-bindgen
[nightly channel]: ../../appendix-07-nightly-rust.html
[wasm-bindgen-nightly]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/Cargo.toml#L27
[wasm-bindgen-unsize]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/src/closure.rs#L257-L269
[`Unsize`]: https://doc.rust-lang.org/std/marker/trait.Unsize.html
[wasm-bindgen-cfg_attr]: https://github.com/rustwasm/wasm-bindgen/blob/0.2.69/src/lib.rs#L11
[`feature` attribute]: https://doc.rust-lang.org/unstable-book/index.html
[`rand`]: https://crates.io/crates/rand
[rand-simd_support]: https://github.com/rust-random/rand/blob/0.7.3/Cargo.toml#L40

<a id="experimental-features"></a>
## *Features* experimentais

Alguns *packages* têm novas funcionalidades que desejam experimentar,
sem precisar se comprometer com a estabilidade dessas APIs. Geralmente documenta-se
que essas *features* são experimentais e, portanto, podem mudar ou quebrar no
futuro, mesmo durante um lançamento *minor*. Um exemplo é o *package* [`async-std`],
que possui uma [*feature* `unstable`][async-std-unstable], a qual [protege
novas APIs][async-std-gate] que as pessoas podem optar por usar, mas que podem ainda não estar
completamente prontas para se depender delas.

[`async-std`]: https://crates.io/crates/async-std
[async-std-unstable]: https://github.com/async-rs/async-std/blob/v1.8.0/Cargo.toml#L38-L42
[async-std-gate]: https://github.com/async-rs/async-std/blob/v1.8.0/src/macros.rs#L46
