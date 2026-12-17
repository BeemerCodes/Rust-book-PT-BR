<a id="installation"></a>
# Instalação

<a id="install-rust-and-cargo"></a>
## Instalar o Rust e o Cargo

A maneira mais fácil de obter o Cargo é instalar a versão estável atual do [Rust] usando o [rustup]. Instalar o Rust usando o `rustup` também instalará o `cargo`.

Em sistemas Linux e macOS, isso é feito da seguinte forma:

```console
curl https://sh.rustup.rs -sSf | sh
```

Ele baixará um script e iniciará a instalação. Se tudo correr bem, você verá isto aparecer:

```console
Rust is installed now. Great!
```

No Windows, baixe e execute o [rustup-init.exe]. Ele iniciará a instalação em um console e apresentará a mensagem acima em caso de sucesso.

Depois disso, você pode usar o comando `rustup` para também instalar os canais `beta` ou `nightly` para o Rust e o Cargo.

Para outras opções de instalação e informações, visite a página de [instalação][install-rust] do site do Rust.

<a id="build-and-install-cargo-from-source"></a>
## Compilar e Instalar o Cargo a partir do Código-Fonte

Como alternativa, você pode [compilar o Cargo a partir do código-fonte][compiling-from-source].

[rust]: https://www.rust-lang.org/
[rustup]: https://rustup.rs/
[rustup-init.exe]: https://win.rustup.rs/
[install-rust]: https://www.rust-lang.org/tools/install
[compiling-from-source]: https://github.com/rust-lang/cargo#compiling-from-source
