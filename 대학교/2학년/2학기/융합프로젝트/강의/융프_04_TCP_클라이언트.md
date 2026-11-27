---
title: TCP 클라이언트
subject: 융합프로젝트
order: 4
tags: [융합프로젝트, TCP클라이언트, 소켓프로그래밍, java.net]
aliases: [TCP 클라이언트 프로그래밍, 자바 TCP 클라이언트]
source: 4-TCP 클라이언트.ppt
---

# TCP 클라이언트

상위: [[융합프로젝트 MOC]] | 이전: [[융프_03_소켓_기초]] | 다음: [[융프_05_TCP_서버]]

## 한눈에 보기
- **자바 네트워크 패키지(`java.net`)**의 주소·소켓·URL 관련 클래스 구조와 TCP·UDP 통신 방식의 차이를 정리함.
- C/C++과 자바의 **TCP 소켓 프로그래밍 절차**를 비교하고, 운영체제 내부의 **TCP 소켓 구조체** 구성을 파악함.
- 자바 TCP 클라이언트 작성 4단계(**소켓 객체 생성 → 입·출력 스트림 개설 → 데이터 송·수신 → 소켓 종료**)와 주요 API(`InetSocketAddress`, `Socket`, `InputStream`, `OutputStream`)를 다룸.
- 데이터 송·수신 시 응용프로그램 버퍼와 소켓 버퍼 간 복사 동작(`write()`, `read()` 리턴의 의미) 및 **에코 클라이언트(Echo Client)** 동작을 확인함.

## 1. 자바 네트워크 패키지 (p.3~7)

### 주요 패키지 구분 (p.3)
- `java.io`: 데이터 입·출력 관련 클래스 모음
- `java.net`: 네트워크 프로그래밍 관련 클래스 모음 (전송 계층)
- `java.rmi`: 네트워크 프로그래밍 관련 클래스 모음 (응용 계층, **RMI(Remote Method Invocation)**)

### `java.net` 패키지 주요 클래스 및 예외 (p.4~6)
- 주요 예외(`java.io.IOException` 하위): `MalformedURLException`, `ProtocolException`, `SocketException`(`BindException`, `ConnectException`, `NoRouteToHostException`, `PortUnreachableException`), `UnknownHostException`, `UnknownServiceException`

| 분류 | 클래스 명 | TCP/UDP | 기능 설명 |
|---|---|---|---|
| 주소 | `InetAddress` | TCP/UDP | IP 주소 저장 및 관리(포트 번호 미관리), DNS 관련 메소드 제공(호스트 이름 → IP 주소 변환) |
| 주소 | `SocketAddress` | TCP/UDP | IP 주소(호스트 이름) + 포트 번호 관리(`InetAddress` + 포트 번호) |
| 소켓 | `Socket` | TCP | TCP 클라이언트 소켓 구현 |
| 소켓 | `ServerSocket` | TCP | TCP 서버 소켓 구현 |
| 소켓 | `DatagramPacket` | UDP | UDP 송·수신 데이터 패킷 생성 및 보관 |
| 소켓 | `DatagramSocket` | UDP | UDP 클라이언트/서버 소켓 구현 |
| URL | `URL` | - | URL 표현 |
| URL | `URLConnection` | - | URL 객체와 응용프로그램 간 통신 담당 |
| URL | `URLEncoder` / `URLDecoder` | - | URL 포맷 인코딩 / 디코딩 담당 |

### TCP와 UDP 비교 (p.7)
| 구분 | TCP | UDP |
|---|---|---|
| 자바 클래스 | `Socket`, `ServerSocket` | `DatagramSocket` |
| 연결 | 필요 | 불필요 |
| 서버의 기본 역할 | 연결 요청 수락 후 클라이언트별 별도 소켓 사용 | 하나의 소켓으로 여러 클라이언트의 데이터그램 처리 가능 |
| 송신자 식별 | 연결된 소켓으로 구분 | 패킷의 IP 주소와 포트로 구분 |
| 데이터 전송 | 바이트 스트림 | 독립적인 데이터그램 |

## 2. 소켓 프로그래밍 절차 (p.8~15)

### C/C++과 자바의 TCP 소켓 절차 비교 (p.9~13)
| 단계 | C/C++ (서버 / 클라이언트) | 자바 (서버 / 클라이언트) | 핵심 동작 |
|---|---|---|---|
| 소켓 생성·주소 설정 | 서버: `socket()` → `bind()` → `listen()` | 서버: `new ServerSocket(포트)` | C/C++의 `socket()` + `bind()` 구현 |
| 연결 요청 | 클라: `socket()` → `connect()` | 클라: `new Socket(서버 IP, 서버 포트)` | C/C++의 `socket()` + `connect()` 구현(서버 IP·포트 제공 필요) |
| 연결 수락 | 서버: `accept()` | 서버: `listener.accept()` | C/C++의 `listen()` + `accept()` 구현, 통신용 `Socket` 객체 반환 |
| 스트림 개설 | (별도 개설 없음) | `getInputStream()`, `getOutputStream()` | 반환된 소켓 객체로 입·출력 스트림 개설 필요 |
| 데이터 송·수신 | `send()` / `recv()` 반복 | `OutputStream.write()` / `InputStream.read()` 반복 | 양방향 데이터 교환 |
| 연결 종료 | `close()` | `close()` | TCP 연결 종료 |

### TCP 소켓 구조체 (p.14~15)
응용 프로그램(서버·클라이언트)은 운영체제 내부의 소켓 구조체를 통해 네트워크로 통신함.

| 구성 요소 | 설명 |
|---|---|
| **지역(Local) IP 주소** | 통신 당사자(자신)의 IP 주소(서버·클라이언트 구분 없이 현재 컴퓨터의 IP 주소) |
| **지역(Local) 포트 번호** | 통신 당사자(자신)의 포트 번호 |
| **원격(Remote) IP 주소** | 통신 상대방(원격)의 IP 주소 |
| **원격(Remote) 포트 번호** | 통신 상대방(원격)의 포트 번호 |
| **송신 버퍼** | 상대방에게 송신할 데이터를 임시 저장하는 버퍼 |
| **수신 버퍼** | 상대방으로부터 수신한 데이터를 임시 저장하는 버퍼 |

## 3. 클라이언트 프로그래밍 (p.16~42)

### 클라이언트 프로그램 작성 절차 (p.17~18)
1. **소켓 객체 생성**(`Socket()`) — C/C++의 `socket()` + `sockaddr_in` 구성 + `connect()`에 해당
2. **입·출력 스트림 개설**(`I/O Stream`)
3. **데이터 송·수신**(`OutputStream.write()`, `InputStream.read()` 반복)
4. **소켓 종료**(`close()`)

### 주소 객체 생성 (p.20~23)
- `SocketAddress`: `Socket`의 `bind()`, `connect()`에서 사용함. **추상 클래스**이므로 `new`로 직접 생성 불가하며, 서브 클래스인 `InetSocketAddress` 생성자를 사용해 객체를 생성 후 전달함.
- `InetSocketAddress` 생성자
  - `InetSocketAddress(int port)`: **와일드카드(Wildcard) IP 주소**(컴퓨터의 여러 IP 중 임의 선택, 루프백 `127.0.0.1` 포함 가능)와 지정된 포트(`0~65535`, `0`이면 OS가 임의 포트 할당)로 주소 생성
  - `InetSocketAddress(InetAddress addr, int port)`: 지정된 IP 주소와 포트 번호로 생성
  - `InetSocketAddress(String hostname, int port)`: DNS로 호스트 이름의 IP 주소를 획득해 포트 번호와 함께 생성

```java
SocketAddress sa1 = new InetSocketAddress("www.naver.com", 3333);
SocketAddress sa2 = new InetSocketAddress("223.130.195.200", 3333);
```

### 1단계: 소켓 객체 생성 (p.24~30)
- `Socket` 생성자
  - `Socket()`: 연결되지 않은 소켓 생성(내부 소켓 동작 제어 제공)
  - `Socket(InetAddress remoteAddr, int remotePort)` / `Socket(String remoteHost, int remotePort)`
  - `Socket(InetAddress remoteAddr, int remotePort, InetAddress localAddr, int localPort)` / `Socket(String remoteHost, int remotePort, InetAddress localAddr, int localPort)`
  - 파라미터: `localAddr`에 `null` 입력 시 디폴트 주소 사용, `localPort`에 `0` 입력 시 사용 가능한 임의의 번호 할당
  - 예외: `UnknownHostException`(호스트 이름이 알려지지 않았거나 서버 미작동), `IOException`(소켓 생성 실패)
- `Socket` 주요 메소드
  | 메소드 | 설명 |
  |---|---|
  | `void close()` | 소켓 닫음 |
  | `void bind(SocketAddress endpoint)` | 지역 IP 주소와 포트 번호 설정 |
  | `void connect(SocketAddress endpoint)` | 소켓을 서버에 연결 |
  | `InetAddress getInetAddress()` / `int getPort()` | 연결된 서버의 주소 / 포트 번호 반환 |
  | `InetAddress getLocalAddress()` / `int getLocalPort()` | 연결된 지역 주소 / 포트 번호 반환 |
  | `InputStream getInputStream()` / `OutputStream getOutputStream()` | 소켓의 입력 / 출력 스트림 반환 |
  | `boolean isBound()` / `isConnected()` / `isClosed()` | 로컬 주소 바인딩 / 서버 연결 / 소켓 닫힘 여부 반환 |
- 소켓 생성 및 연결 방식 3가지
  - 생성자에서 바로 연결: `Socket cliSocket = new Socket("[www.naver.com](https://www.naver.com)", 3333);`
  - 빈 소켓 생성 후 지역·원격 주소 모두 지정: `cliSocket.bind(cAddr);` → `cliSocket.connect(sAddr);`
  - 빈 소켓 생성 후 원격 주소만 연결: `cliSocket.connect(sAddr);`

### 2단계: 입·출력 스트림 개설 (p.31~32)
- 소켓 객체 생성만으로 통신 불가하며, 응용프로그램의 버퍼(`readBuf`, `writeBuf`)와 소켓의 수신·송신 버퍼를 연결하는 스트림 개설 필요.

```java
Socket cliSocket = new Socket("www.naver.com", 80);
InputStream is = cliSocket.getInputStream();
OutputStream os = cliSocket.getOutputStream();
```

### 3단계: 데이터 송·수신 (p.33~39)
- 스트림 선택: 데이터 종류에 따라 바이트 스트림(`InputStream`/`OutputStream`) 또는 문자 스트림(채팅 등 문자열 송·수신) 사용, 효율적인 입·출력을 위해 **버퍼 스트림(Buffered Stream)** 활용.

```java
BufferedReader br = new BufferedReader(new InputStreamReader(cliSocket.getInputStream()));
BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(cliSocket.getOutputStream()));

bw.write("hello" + "\n");
bw.flush();                // 스트림 내 모든 데이터를 즉시 전송
String line = br.readLine(); // 서버로부터 한 행의 문자열 수신
```

- 데이터 송·수신 동작 흐름 (5단계)
  1. 응용 계층 데이터 준비 후 `write()` 호출
  2. 응용프로그램 버퍼(`writeBuf`)의 데이터를 소켓 **송신 버퍼**로 복사한 후 `write()` 리턴
  3. TCP가 원격으로 데이터 송신
  4. TCP가 원격으로부터 데이터 수신하여 소켓 **수신 버퍼**에 저장
  5. `read()` 호출 시 소켓 수신 버퍼의 데이터를 응용프로그램 버퍼(`readBuf`)로 복사
- `OutputStream` / `InputStream` 주요 메소드
  - `OutputStream`: `write(int data)`(단일 바이트), `write(byte[] data)`, `write(byte[] data, int offset, int length)`, `flush()`(버퍼 데이터를 출력 스트림 바깥으로 전송), `close()`
  - `InputStream`: `read()`(단일 바이트 수신, **TCP 연결 종료 시 `-1` 반환**), `read(byte[] data)`, `read(byte[] data, int offset, int length)`, `available()`(수신 가능 바이트 수 반환), `close()`

### 4단계: 소켓 종료 및 에코 클라이언트 예제 (p.40~42)
- 송·수신 완료 후 `cliSocket.close();`로 소켓 종료.
- **에코 클라이언트(Echo Client)** (`EchoClient_TCP.java`): 서버(`EchoServer_TCP.java`)를 먼저 실행한 뒤 클라이언트 실행. 키보드로 입력한 메시지를 서버에 전송하면 서버가 그대로 반환하며, `"quit"` 입력 시 종료됨.

## 시험 포인트
> [!tip] 시험
> - **C/C++과 자바 소켓 메소드 대응**: `ServerSocket()` = `socket()`+`bind()`, `Socket()` = `socket()`+`connect()`, `accept()` = `listen()`+`accept()`.
> - **TCP vs UDP 비교**: 클래스(`Socket`/`ServerSocket` vs `DatagramSocket`), 서버 소켓 구조(클라이언트별 별도 소켓 vs 단일 소켓), 데이터 단위(바이트 스트림 vs 독립 데이터그램).
> - **`SocketAddress` 객체 생성**: 추상 클래스이므로 `new SocketAddress()` 불가 → `new InetSocketAddress(...)`로 생성.
> - **`read()` 반환값**: TCP 연결 종료 시 `-1` 반환.

> [!warning] 주의
> - **`write()` 리턴의 의미**: 응용프로그램 버퍼에서 **소켓 송신 버퍼로 복사 완료**를 의미하며, **수신자에게 데이터 전송 완료를 보장하지 않음**.
> - **`BufferedWriter` 사용 시 `flush()` 필수**: `write()`만 호출하면 버퍼에 머물 수 있으므로 `flush()`를 호출해야 스트림 내 데이터를 즉시 전송함.

## 관련 노트
- [[융프_01_네트워크_프로그래밍_개요]]
- [[융프_02_자바_IO_스트림]]
- [[융프_03_소켓_기초]]
- [[네트_05_Chapter3_Transport_Layer]]
- [[융합프로젝트 MOC]]
