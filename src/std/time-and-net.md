# Tempo e Rede (`std::time` e `std::net`)

Medir durações, definir *timeouts* e trocar dados pela rede são tarefas que frequentemente andam lado a lado. Na biblioteca padrão do Rust, `std::time` oferece as primitivas essenciais para quantificação temporal, enquanto `std::net` entrega os blocos básicos de comunicação TCP e UDP sem dependências externas.

## Tempo: `Duration`, `Instant` e `SystemTime` {#duration-instant-e-systemtime}

Um erro comum em outras linguagens é usar um único tipo de "data/hora" tanto para cronometrar código quanto para registrar quando um evento ocorreu no relógio de parede. O módulo `std::time` evita essa confusão separando o tempo em três tipos com garantias bem diferentes:

| Tipo | O que representa | Monotônico? | Uso principal |
| :--- | :--- | :--- | :--- |
| `Duration` | Um intervalo de tempo (sem ponto de início) | Não se aplica | *Timeouts*, pausas (`thread::sleep`), diferenças entre instantes |
| `Instant` | Um ponto opaco no relógio monotônico do SO | **Sim** (nunca anda para trás) | Medir duração de operações, *benchmarks*, controle de *deadlines* |
| `SystemTime` | Um ponto no relógio de parede do sistema | **Não** (pode voltar no tempo) | Timestamps externos, metadados de arquivos, comunicação entre processos |

### `Duration`: representando intervalos de tempo

Uma `Duration` armazena segundos (`u64`) e nanossegundos fracionários (`u32`). Ela oferece vários construtores e extratores convenientes (`from_secs`, `from_millis`, `from_micros`, `from_nanos`, `from_secs_f64`, além de `as_secs`, `as_millis`, `as_secs_f64` e `subsec_nanos`).

Um cuidado importante é que os operadores `+` e `-` em `Duration` entram em **pânico** em caso de *overflow* ou *underflow* (como subtrair 5 segundos de 2 segundos, pois `Duration` nunca é negativa). Quando trabalhar com valores vindos de fora ou calcular *timeouts* restantes, prefira `checked_sub`, `saturating_sub` e `checked_add`.

```rust
use std::time::Duration;

fn main() {
    let cinco_segundos = Duration::from_secs(5);
    assert_eq!(cinco_segundos, Duration::from_millis(5_000));
    assert_eq!(cinco_segundos, Duration::from_micros(5_000_000));
    assert_eq!(cinco_segundos, Duration::from_nanos(5_000_000_000));

    let soma = Duration::from_secs(1) + Duration::from_millis(250);
    assert_eq!(soma, Duration::new(1, 250_000_000));
    assert_eq!(soma.as_millis(), 1_250);

    // Subtração segura sem risco de pânico.
    let menor = Duration::from_secs(2);
    assert_eq!(menor.checked_sub(cinco_segundos), None);
    assert_eq!(menor.saturating_sub(cinco_segundos), Duration::ZERO);
}
```

### `Instant`: cronômetro confiável que nunca volta

Para medir quanto tempo uma função demorou, use sempre `Instant::now()` e depois `.elapsed()` (ou `fim.duration_since(inicio)`). Por ser **monotônico não decrescente**, um `Instant` obtido depois nunca será menor que um anterior, mesmo que o relógio do computador seja ajustado pelo NTP no meio da execução.

`Instant` é intencionalmente **opaco**: não há método para extrair "horas" ou "segundos desde 1970" a partir dele. Ele só faz sentido quando comparado com outro `Instant` do mesmo processo. A documentação oficial também observa dois detalhes: embora nunca recue, a duração de cada *tick* pode variar levemente (não é garantido ser estritamente uniforme), e a contagem durante a suspensão/hibernação do sistema varia conforme a plataforma.

```rust
use std::time::Instant;

fn main() {
    let inicio = Instant::now();

    let mut soma: u64 = 0;
    for i in 1..=10_000 {
        soma += i;
    }

    let decorrido = inicio.elapsed();
    assert_eq!(soma, 50_005_000);
    // Mesmo em máquinas muito rápidas, elapsed() é sempre >= Duration::ZERO.
    assert!(decorrido >= std::time::Duration::ZERO);
}
```

### `SystemTime` e `UNIX_EPOCH`

Quando você precisa de uma marca de tempo que faça sentido fora do processo atual (por exemplo, registrar no disco quando um evento ocorreu ou inspecionar `Metadata::modified()`), use `SystemTime`. Diferente de `Instant`, o relógio de parede **pode** andar para trás (ajuste manual, sincronização NTP, mudança em máquinas virtuais).

É exatamente por isso que `SystemTime::duration_since` retorna **`Result<Duration, SystemTimeError>`** enquanto `Instant::duration_since` retorna `Duration` diretamente: a assinatura do tipo força você a lidar com a possibilidade de o segundo instante estar "antes" do primeiro.

Para converter um `SystemTime` em um número enviável pela rede ou gravável em JSON, usa-se a constante âncora `UNIX_EPOCH` (1º de janeiro de 1970, 00:00:00 UTC). Note também que `SystemTime` segue o comportamento do relógio do sistema operacional e não contabiliza segundos intercalares (*leap seconds*).

```rust
use std::time::{Duration, SystemTime, UNIX_EPOCH};

fn main() {
    let marco_a = UNIX_EPOCH + Duration::from_secs(1_700_000_000);
    let marco_b = UNIX_EPOCH + Duration::from_secs(1_700_000_120);

    // Ordem normal: retorna Ok com a diferença.
    assert_eq!(marco_b.duration_since(marco_a).ok(), Some(Duration::from_secs(120)));

    // Se o segundo horário for anterior (ex.: relógio voltou), retorna Err.
    assert!(marco_a.duration_since(marco_b).is_err());

    // Obtendo o timestamp Unix atual em segundos.
    let agora = SystemTime::now();
    let desde_epoch = agora
        .duration_since(UNIX_EPOCH)
        .expect("relógio do sistema está antes de 1970");
    assert!(desde_epoch.as_secs() > 0);
}
```

> **Nota:** `std::time` **não** inclui calendários, anos bissextos, meses, dias da semana, fusos horários nem formatação ISO 8601. Essas regras dependem de leis e bases de dados de fusos (como IANA tzdb) que mudam com mais frequência que o compilador. Para trabalhar com datas civis e fusos horários, use crates do ecossistema como `jiff` ou `chrono`.

## Endereços IP e sockets (`IpAddr` e `SocketAddr`) {#enderecos-ip-e-sockets}

Antes de abrir uma conexão, você precisa endereçar corretamente os dois lados. Um **endereço IP** identifica uma interface de rede (o computador na rede); um **endereço de socket** combina um endereço IP com uma **porta** de 16 bits (`u16`), identificando qual processo ou serviço naquele computador deve receber os dados.

Em `std::net`, esses conceitos são modelados por tipos específicos e por enums que unem IPv4 e IPv6:

- **`Ipv4Addr`:** endereço IPv4 de 32 bits (quatro octetos), com constantes úteis como `Ipv4Addr::LOCALHOST` (`127.0.0.1`), `Ipv4Addr::UNSPECIFIED` (`0.0.0.0`, usado em servidores para escutar em todas as interfaces locais) e `Ipv4Addr::BROADCAST`.
- **`Ipv6Addr`:** endereço IPv6 de 128 bits (oito segmentos de 16 bits), com constantes como `Ipv6Addr::LOCALHOST` (`::1`) e `Ipv6Addr::UNSPECIFIED` (`::`). Atenção a um detalhe sutil da especificação: endereços IPv4 mapeados em IPv6 como `::ffff:127.0.0.1` **não** retornam `true` em `is_loopback()`; apenas `::1` é loopback em `Ipv6Addr`.
- **`IpAddr`:** enum com variantes `V4(Ipv4Addr)` e `V6(Ipv6Addr)` para código que aceita ambas as versões.
- **`SocketAddr`:** enum com `V4(SocketAddrV4)` e `V6(SocketAddrV6)`.

Todos esses tipos implementam `FromStr`, permitindo usar `.parse()`. Fique atento a duas regras rigorosas de parsing:

1. Em IPv4, zeros à esquerda (notação octal, como `"012.004.002.000"`) e valores hexadecimais (`"0xcb.0x0.0x71.0x00"`) são **rejeitados** conforme a RFC 6943.
2. Em `SocketAddr` com IPv6, o endereço **precisa** estar entre colchetes para separar os dois-pontos do IP da porta: `"[::1]:8080"`.

```rust
use std::net::{IpAddr, Ipv4Addr, Ipv6Addr, SocketAddr};

fn main() {
    let v4 = Ipv4Addr::new(127, 0, 0, 1);
    assert_eq!(v4, Ipv4Addr::LOCALHOST);
    assert!(v4.is_loopback());
    assert_eq!("127.0.0.1".parse::<Ipv4Addr>(), Ok(v4));

    // Octal e hexadecimal são rejeitados no parsing de IPv4.
    assert!("012.004.002.000".parse::<Ipv4Addr>().is_err());
    assert!("0xcb.0x0.0x71.0x00".parse::<Ipv4Addr>().is_err());

    let v6 = Ipv6Addr::LOCALHOST;
    assert_eq!("::1".parse::<Ipv6Addr>(), Ok(v6));
    assert!(v6.is_loopback());
    assert!(!"::ffff:127.0.0.1".parse::<Ipv6Addr>().unwrap().is_loopback());

    let ip: IpAddr = IpAddr::V4(v4);
    assert!(ip.is_ipv4());

    let sock_v4 = SocketAddr::new(ip, 8080);
    assert_eq!("127.0.0.1:8080".parse::<SocketAddr>(), Ok(sock_v4));
    assert_eq!(sock_v4.port(), 8080);

    // IPv6 em SocketAddr exige colchetes.
    let sock_v6: SocketAddr = "[::1]:8080".parse().expect("socket IPv6 válido");
    assert_eq!(sock_v6.ip(), IpAddr::V6(v6));
    assert!("1::1:8080".parse::<SocketAddr>().is_err());
}
```

Você também verá com frequência o *trait* `ToSocketAddrs` nas assinaturas de `TcpListener::bind`, `TcpStream::connect` e `UdpSocket::bind`. É ele que permite passar um `SocketAddr`, uma string literal `"127.0.0.1:8080"` ou uma tupla `("exemplo.com", 80)`. Se você passar um nome de domínio em vez de um IP literal, a biblioteca padrão realiza uma consulta DNS **síncrona** (bloqueando a *thread* atual) que pode devolver um ou mais endereços.

> **Dica:** Ao chamar `bind` passando a porta `0` (por exemplo, `"127.0.0.1:0"`), o sistema operacional escolhe automaticamente uma porta efêmera livre. Você descobre qual foi a porta escolhida com `listener.local_addr()?.port()`, truque muito útil para testes automatizados.

## Comunicação orientada a conexão com TCP {#tcp}

O protocolo **TCP** (*Transmission Control Protocol*) fornece um fluxo contínuo, bidirecional e confiável de bytes entre duas pontas. Ele garante que os bytes cheguem na mesma ordem em que foram enviados e retransmite pacotes perdidos automaticamente.

Há uma armadilha mental que confunde quase todo iniciante em programação de redes: **TCP não preserva fronteiras de mensagens**. Se o cliente chama `write_all(b"ola")` e logo depois `write_all(b"mundo")`, o servidor pode receber `b"olamundo"` em um único `read`, ou até `b"ol"` em uma chamada e `b"amundo"` na seguinte. Por isso, todo protocolo sobre TCP precisa definir como separar mensagens: os dois padrões mais comuns são um **delimitador** (como `\n`, muito fácil de ler com `BufReader::read_line`) ou um **prefixo de tamanho** (por exemplo, 4 bytes indicando quantos bytes vêm a seguir).

Em `std::net`, o lado servidor usa `TcpListener` e cada conexão aceita (ou iniciada pelo cliente) é um `TcpStream`. Como `TcpStream` implementa `Read` e `Write`, tudo que você já aprendeu em `std::io` (`BufReader`, `BufWriter`, `read_line`, `write_all`, `flush`) funciona diretamente sobre a rede.

O exemplo abaixo implementa um servidor TCP de eco (*echo*) linha a linha. Note que `listener.incoming()` é um iterador infinito que bloqueia esperando cada nova conexão:

```rust,no_run
use std::io::{self, BufRead, BufReader, Write};
use std::net::{TcpListener, TcpStream};
use std::thread;

fn atender_cliente(mut stream: TcpStream) -> io::Result<()> {
    // Clona o handle para que o BufReader possua a leitura enquanto stream escreve.
    let leitor = BufReader::new(stream.try_clone()?);

    for linha in leitor.lines() {
        let linha = linha?;
        writeln!(stream, "eco: {linha}")?;
        stream.flush()?;
    }

    Ok(())
}

fn main() -> io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:7878")?;
    println!("Servidor TCP escutando em {}", listener.local_addr()?);

    for conexao in listener.incoming() {
        let stream = conexao?;
        // Uma thread por conexão para não bloquear outros clientes.
        thread::spawn(move || {
            if let Err(e) = atender_cliente(stream) {
                eprintln!("Erro ao atender cliente: {e}");
            }
        });
    }

    Ok(())
}
```

Do lado do cliente, `TcpStream::connect` estabelece a conexão. Aqui combinamos `std::time::Duration` com `set_read_timeout` e `set_write_timeout` para impedir que o cliente fique bloqueado indefinidamente se o servidor travar, e fechamos apenas a metade de escrita com `shutdown(Shutdown::Write)` quando quiser sinalizar EOF sem derrubar a leitura:

```rust,no_run
use std::io::{self, BufRead, BufReader, Write};
use std::net::{Shutdown, TcpStream};
use std::time::Duration;

fn main() -> io::Result<()> {
    let mut stream = TcpStream::connect("127.0.0.1:7878")?;
    stream.set_read_timeout(Some(Duration::from_secs(5)))?;
    stream.set_write_timeout(Some(Duration::from_secs(5)))?;

    stream.write_all(b"ola servidor\n")?;
    stream.flush()?;

    let mut resposta = String::new();
    let mut leitor = BufReader::new(&stream);
    leitor.read_line(&mut resposta)?;
    print!("Resposta recebida: {resposta}");

    stream.shutdown(Shutdown::Write)?;
    Ok(())
}
```

> **Nota:** Criar uma *thread* do SO por conexão funciona bem para ferramentas simples ou dezenas de clientes. Se precisar escalar para milhares ou dezenas de milhares de conexões simultâneas, o ecossistema Rust costuma adotar I/O assíncrono com runtimes como `tokio`.

Além disso, vale saber que a biblioteca padrão desabilita por padrão a herança de sockets para processos filhos (via `CLOEXEC` no Unix e `HANDLE_FLAG_INHERIT` no Windows), evitando vazamento acidental de portas abertas ao executar um `Command`.

## Datagramas leves com UDP {#udp}

O protocolo **UDP** (*User Datagram Protocol*) funciona de forma bem diferente: não há conexão prévia, nem handshake, nem garantia de entrega ou ordem. Pacotes (chamados **datagramas**) podem chegar fora de ordem, duplicados ou simplesmente desaparecer no caminho. Em compensação, cada envio tem latência e overhead mínimos e **preserva os limites da mensagem**: um `send_to` corresponde a um datagrama independente.

Com `UdpSocket`, os métodos centrais são `bind`, `send_to(&dados, destino)` e `recv_from(&mut buf)`, este último retornando `io::Result<(usize, SocketAddr)>` com o tamanho recebido e o endereço do remetente.

Uma armadilha importante: se o buffer passado para `recv_from` for **menor** que o datagrama recebido, os bytes excedentes são descartados silenciosamente. Dimensione o buffer de acordo com o protocolo esperado (até 1.472 bytes costuma caber sem fragmentação em uma Ethernet típica de 1.500 bytes de MTU; o teto teórico de carga UDP em IPv4 é 65.507 bytes).

```rust,no_run
use std::io;
use std::net::UdpSocket;
use std::time::Duration;

fn main() -> io::Result<()> {
    let socket = UdpSocket::bind("127.0.0.1:9000")?;
    socket.set_read_timeout(Some(Duration::from_secs(10)))?;

    let mut buffer = [0u8; 1_500];
    loop {
        let (qtd, origem) = socket.recv_from(&mut buffer)?;
        // Fatie sempre até `qtd` para ignorar lixo antigo no restante do buffer.
        let mensagem = &buffer[..qtd];
        println!("Recebidos {qtd} bytes de {origem}");

        // Ecoa o mesmo datagrama de volta ao remetente.
        socket.send_to(mensagem, origem)?;
    }
}
```

Se um cliente UDP só vai conversar com um único servidor remoto, você pode chamar `socket.connect("127.0.0.1:9000")?`. Diferente do TCP, isso não troca nenhum pacote na rede: apenas registra o destino padrão no sistema operacional, permitindo usar `send`/`recv` e filtrando automaticamente datagramas vindos de outros endereços.

### Comparando TCP e UDP na prática

| Característica | TCP (`TcpListener` / `TcpStream`) | UDP (`UdpSocket`) |
| :--- | :--- | :--- |
| Conexão | Orientado a conexão (*handshake* antes de enviar) | Sem conexão (envia datagramas direto) |
| Confiabilidade | Entrega garantida com retransmissão | Sem garantia (pacotes podem sumir ou duplicar) |
| Ordem | Preservada | Não garantida |
| Fronteira de mensagem | Fluxo contínuo de bytes (exige delimitador ou tamanho) | Preservada por datagrama |
| Overhead e latência | Maiores (cabeçalho maior, controle de fluxo e congestionamento) | Mínimos |
| Casos típicos | HTTP, SSH, bancos de dados, transferência de arquivos | DNS, jogos em tempo real, áudio/vídeo ao vivo, telemetria |

Na dúvida, comece com TCP quando perder ou reordenar um único byte quebrar a lógica do seu programa (a grande maioria das aplicações). Escolha UDP quando velocidade imediata valer mais do que retransmissão de um pacote atrasado ou quando o próprio protocolo da aplicação cuidar da confiabilidade (como ocorre com QUIC/HTTP/3).

## Para saber mais na documentação oficial

- [Módulo `std::time`](https://doc.rust-lang.org/std/time/index.html)
- [Struct `std::time::Duration`](https://doc.rust-lang.org/std/time/struct.Duration.html)
- [Struct `std::time::Instant`](https://doc.rust-lang.org/std/time/struct.Instant.html)
- [Struct `std::time::SystemTime`](https://doc.rust-lang.org/std/time/struct.SystemTime.html), [`SystemTimeError`](https://doc.rust-lang.org/std/time/struct.SystemTimeError.html) e [Constante `UNIX_EPOCH`](https://doc.rust-lang.org/std/time/constant.UNIX_EPOCH.html)
- [Módulo `std::net`](https://doc.rust-lang.org/std/net/index.html)
- [Enum `std::net::IpAddr`](https://doc.rust-lang.org/std/net/enum.IpAddr.html), [`Ipv4Addr`](https://doc.rust-lang.org/std/net/struct.Ipv4Addr.html) e [`Ipv6Addr`](https://doc.rust-lang.org/std/net/struct.Ipv6Addr.html)
- [Enum `std::net::SocketAddr`](https://doc.rust-lang.org/std/net/enum.SocketAddr.html), [`SocketAddrV4`](https://doc.rust-lang.org/std/net/struct.SocketAddrV4.html) e [`SocketAddrV6`](https://doc.rust-lang.org/std/net/struct.SocketAddrV6.html)
- [Trait `std::net::ToSocketAddrs`](https://doc.rust-lang.org/std/net/trait.ToSocketAddrs.html)
- [Struct `std::net::TcpListener`](https://doc.rust-lang.org/std/net/struct.TcpListener.html), [`TcpStream`](https://doc.rust-lang.org/std/net/struct.TcpStream.html) e [Enum `Shutdown`](https://doc.rust-lang.org/std/net/enum.Shutdown.html)
- [Struct `std::net::UdpSocket`](https://doc.rust-lang.org/std/net/struct.UdpSocket.html)
