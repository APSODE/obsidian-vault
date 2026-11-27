---
title: TCP 서버
subject: 융합프로젝트
order: 5
tags: [융합프로젝트, TCP, 서버, 소켓]
aliases: [TCP 서버 프로그래밍, ServerSocket]
source: 5-TCP 서버.ppt
---

# TCP 서버

상위: [[융합프로젝트 MOC]] | 이전: [[융프_04_TCP_클라이언트]] | 다음: [[융프_06_UDP]]

## 한눈에 보기
- 자바 TCP 서버는 **대기 소켓**(`ServerSocket`)으로 클라이언트 접속을 대기하고, `accept()`를 통해 반환된 **통신 소켓**(`Socket`)과 입·출력 스트림으로 데이터를 송·수신함.
- 자바에는 C/C++의 `listen()` 메소드가 없으며, `bind()`가 내부적으로 수동 연결 대기 상태 전환 기능을 수행함.
- 운영체제는 TCP 연결 과정에서 **SYN Queue**와 **Accept Queue**를 별도 관리하며, 서버는 4가지 주소 정보(지역/원격 IP·포트)로 통신 소켓을 구분함.
- 서버 구현 방식은 순차 처리하는 **반복 서버(Iterative Server)**와 다중 처리하는 **동시 서버(Concurrent Server)**로 나뉘며, 에코·채팅·계산기 예제로 동작을 확인함.

## 서버 프로그래밍 개요 및 절차 (p.3~6)
### C/C++ vs 자바 서버 작성 절차
| 단계 | C/C++ 절차 | 자바 절차 |
|---|---|---|
| 1. 소켓 개설·바인딩·대기 | `socket()` → `bind()` → `listen()` | `ServerSocket()` 객체 생성 (바인딩 및 대기 포함) |
| 2. 연결 허용 | `accept()` | `accept()` 호출 및 통신용 `Socket` 생성 |
| 3. 스트림 개설 | (별도 스트림 단계 없음) | `InputStream`, `OutputStream` 개설 |
| 4. 데이터 송·수신 | `recv()` → 요청 처리 → `send()` | `read()`, `write()` |
| 5. 종료 | `close()` | `close()` |

### `java.net` 패키지 주요 클래스
| 클래스 | TCP/UDP | 역할 |
|---|---|---|
| `InetAddress` | TCP/UDP | IP 주소 저장·관리(포트 미관리), DNS 변환 메소드 제공 |
| `SocketAddress` | TCP/UDP | IP 주소(호스트 이름) + 포트 번호 관리 (`InetAddress` + 포트) |
| `Socket` | TCP | 통신용 소켓 구현 |
| `ServerSocket` | TCP | 서버 대기 소켓 구현 |
| `DatagramPacket` | UDP | 송·수신 데이터 패킷 |
| `DatagramSocket` | UDP | 클라이언트/서버 소켓 구현 |

## 1. 서버소켓 객체 생성 (p.7~16)
### `ServerSocket` 생성자
- `ServerSocket()`: 특정 포트에 바인딩되지 않은 서버소켓 생성
- `ServerSocket(int localPort)`: 지정 포트에 바인딩 (`0` 입력 시 사용 가능한 임의 포트 할당)
- `ServerSocket(int localPort, int queueLimit)`: 대기 큐 최대 크기(`queueLimit`) 지정
- `ServerSocket(int localPort, int queueLimit, InetAddress localAddr)`: 특정 지역 인터페이스 IP(`localAddr`) 지정. 미지정 시 호스트의 모든 인터페이스에 연결

### `ServerSocket` 주요 메소드
| 메소드 | 설명 |
|---|---|
| `Socket accept()` | 클라이언트 접속 대기 후 수락하여 새로운 `Socket` 객체 반환 |
| `void bind(SocketAddress bindpoint)` | 지역(서버) IP 주소와 포트 번호 설정 (`queueLimit` 오버로딩 지원) |
| `void close()` | 서버소켓 종료 |
| `InetAddress getInetAddress()` | 서버소켓의 로컬 IP 주소 반환 |
| `int getLocalPort()` | 서버가 listening하는 지역 포트 번호 반환 |
| `SocketAddress getLocalSocketAddress()` | 서버소켓의 지역 IP 주소와 포트 번호 반환 (원본 표기: `InetAddress`) |
| `boolean isBound()` / `isClosed()` | 로컬 주소 바인딩 여부 / 닫힘 여부 반환 |

- 자바에는 C/C++의 `listen()` 메소드가 없으며 `bind()`가 내부적으로 `listen()` 기능을 수행함.

### 서버소켓 생성 예시 및 다중 홈 호스트
- **다중 홈 호스트(Multihomed Host)**: 여러 네트워크 인터페이스(NIC #1, #2, #3)를 갖는 호스트.
- **IP 주소 미제공** (`new ServerSocket(3333)` 또는 `new InetSocketAddress(3333)` 후 `bind()`):
  - 소켓 구조체의 지역 IP가 `0.0.0.0`, 지역 포트가 `3333`, 원격 IP/포트가 `*`로 설정됨.
  - 호스트의 모든 인터페이스로 들어오는 연결 요청을 수용하며, 서버 IP 변경 시 재설정이 불필요해 일반적으로 사용함.
- **특정 IP 주소 제공** (`new InetSocketAddress("223.130.195.200", 3333)` 후 `bind()`):
  - 소켓 구조체의 지역 IP가 `223.130.195.200`으로 고정됨.
  - 다중 홈 호스트 환경에서 지정된 IP 주소(특정 NIC)로 들어오는 접속만 허용함.

## 2. 접속 요청 받기 및 소켓 생성 (p.17~28)
### 대기 소켓과 통신 소켓
- **대기 소켓**(`ServerSocket` 객체): 클라이언트 접속 대기 및 수락 기능만 수행하며, 입·출력 스트림 메소드가 없음.
- **통신 소켓**(`Socket` 객체): `accept()`가 반환하는 객체로, 서버와 클라이언트 간 실제 데이터 송·수신을 담당함. (본 강의에서 용어를 명확히 구분하기 위해 정의한 표현)

### 연결 대기 및 허용 과정 (대기 큐)
1. **클라이언트 연결 요청(SYN)** 수신 및 **SYN Queue** 등록: 3-way handshake가 진행 중인 요청 대기.
2. **3-way handshake 완료**: 운영체제가 통신용 소켓 생성 및 TCP 연결 설정.
3. **Accept Queue** 등록: TCP 연결은 완료되었으나 아직 `accept()`되지 않은 연결 대기.
4. **서버의 `accept()` 호출**: Accept Queue에서 꺼내 응용 프로그램에 통신용 `Socket` 객체 반환 후 데이터 송·수신 진행.

- `ServerSocket` 생성자의 `queueLimit`은 **Accept Queue** 길이를 지정하며, 운영체제 최대값 이하로 설정됨. 큐가 가득 차면 새 연결 요청이 지연되거나 실패할 수 있음.

| 구분 | 대기하는 대상 | 관리 주체 |
|---|---|---|
| **SYN Queue** | TCP 연결 요청 후 3-way handshake 진행 중인 클라이언트 | 운영체제 |
| **Accept Queue** | TCP 연결 완료 후 아직 `accept()`되지 않은 클라이언트 | 운영체제 |
| **예매 대기열** | 사이트 접속 후 예매 서비스 이용 차례를 기다리는 사용자 | 예매 사이트 서버 |

### 통신 소켓 구조체 및 구분 기준
- `accept()`로 생성된 통신 소켓의 지역 포트 번호는 대기 소켓의 포트 번호(예: `3333`)와 동일함.
- 원격 IP·포트는 클라이언트가 보낸 접속 요청 패킷을 기반으로 채워짐 (예: 클라이언트 1 `202.31.100.10:50000`, 클라이언트 2 `200.10.1.35:40000`).
- 서버는 다음 4가지 정보의 조합으로 다수의 통신 소켓을 구분함: **지역 IP 주소**, **지역 포트 번호**, **원격 IP 주소**, **원격 포트 번호**.

## 3. 입·출력 스트림 개설, 데이터 송·수신, 소켓 종료 (p.29~35)
### 입·출력 스트림 개설 및 데이터 송·수신
- 통신 소켓 객체만으로는 통신 불가하며, 응용 프로그램과 소켓(수신/송신 버퍼)을 연결하는 스트림 개설이 필요함.
```java
InputStream is = commSocket.getInputStream();   // 수신 버퍼 -> readBuf (read())
OutputStream os = commSocket.getOutputStream(); // writeBuf -> 송신 버퍼 (write())
```
- 데이터 종류에 따라 바이트 스트림 또는 문자 스트림(채팅 등 문자열 송·수신)을 선택하며, 효율적 입·출력을 위해 **버퍼 스트림(Buffered Stream)**을 사용함.

### 소켓 종료
- 클라이언트와 연결 종료 시: 통신 소켓 종료 (`commSocket.close()`)
- 서버 프로그램 종료 시: 대기 소켓 종료 (`listenSocket.close()`)

### 에코 서버 예제 (`EchoServer_TCP.java`)
- 클라이언트가 키보드로 입력해 보낸 데이터를 서버가 그대로 반환하는 과정을 `"quit"` 입력 시까지 반복함.
- IP 미제공 실행 시 `Listen: 0.0.0.0/0.0.0.0, 5000`, IP 제공 실행 시 `Listen: /127.0.0.1, 5000`으로 대기하며, 통신 소켓의 지역 포트도 `5000`으로 동일함.

## 4. 반복(Iterative) 서버 구현 (p.36~40)
### 반복 서버 vs 동시 서버
| 항목 | 반복(Iterative) 서버 | 동시(Concurrent) 서버 |
|---|---|---|
| 처리 방식 | 클라이언트 요청을 순서대로 하나씩 서비스 | 여러 클라이언트 요청에 동시에 서비스 |
| 적합 환경 | 서비스 처리 시간이 짧은 경우 | 서비스 처리 시간이 불규칙적인 경우 |
| 구현 난이도 | 서버 프로그램 구현 단순 | 서버의 다중처리 기술 필요 |

### 반복 서버 동작 흐름 및 예제 (`EchoServerIterative_TCP.java`)
1. `ServerSocket()` 생성 (1회)
2. 외부 루프: `accept()`로 클라이언트 접속 대기 및 통신 소켓 생성 → 입·출력 스트림 개설
3. 내부 루프: `read()` / `write()` 반복 수행 (`"quit"` 수신 시 종료)
4. `commSocket.close()`로 현재 클라이언트와 통신 소켓 종료 후, 다음 클라이언트 접속을 위해 2단계로 복귀
5. 서버 종료 시 `listenSocket.close()` 호출

## 5. 서버-클라이언트 프로그램 예제 (p.41~46)
### 채팅 프로그램 (`ChattingClient_TCP.java`, `ChattingServer_TCP.java`)
- 반복 서버 구조로 한 번에 하나의 클라이언트와 연결하여 교대로 한 번씩 문자열 전송 (`클라이언트 → 서버 → 클라이언트 → 서버`).
- 서버 또는 클라이언트가 `"quit"` 입력 시 통신 소켓 종료 후 다음 클라이언트 서비스.

### 계산기 프로그램 (`CalculatorClient_TCP.java`, `CalculatorServer_TCP.java`)
- 클라이언트가 `숫자 연산자 숫자` 형식(사칙연산 `+`, `-`, `*`, `/`, 연산자 앞뒤 공백 필수)으로 수식 전송.
- 서버는 `StringTokenizer` 클래스로 공백을 구분자 삼아 숫자와 연산자를 분리해 계산 후 결과 반환 (예: `10+3`처럼 공백이 없으면 `error` 반환, `10 / 3`은 정수 나눗셈 결과 `3` 반환).

## 시험 포인트
> [!tip] 시험
> - **자바 `listen()` 부재**: 자바에는 C/C++의 `listen()` 메소드가 없으며 `bind()`가 내부적으로 수동 연결 대기 상태 전환을 수행함.
> - **대기 소켓 vs 통신 소켓**: `ServerSocket`은 입·출력 스트림 메소드가 없으며, 실제 통신은 `accept()`가 반환한 `Socket` 객체로 수행함.
> - **통신 소켓의 포트 번호와 구분**: `accept()`로 생성된 통신 소켓의 지역 포트는 대기 소켓의 포트와 동일하며, 서버는 **(지역 IP, 지역 포트, 원격 IP, 원격 포트)** 4가지로 소켓을 구분함.
> - **SYN Queue vs Accept Queue**: `queueLimit`은 3-way handshake 완료 후 `accept()`를 기다리는 **Accept Queue**의 크기임.
> - **반복 서버 종료 대상**: 클라이언트 하나와 통신이 끝나면 **통신 소켓**만 닫고, **대기 소켓**은 유지하여 다음 클라이언트를 받음.

> [!warning] 주의
> - 서버소켓 생성 시 IP를 미제공하면 `0.0.0.0`으로 바인딩되어 다중 홈 호스트의 모든 NIC 요청을 받지만, 특정 IP를 지정하면 해당 인터페이스로만 접속을 허용함.

## 관련 노트
- [[융프_02_자바_IO_스트림]] — 소켓 통신에 사용하는 `InputStream`, `OutputStream`, 버퍼 스트림
- [[융프_03_소켓_기초]] — `InetAddress` 클래스 및 소켓 기본 개념
- [[융프_04_TCP_클라이언트]] — `SocketAddress` 클래스 및 클라이언트 측 TCP 소켓 구현
- [[네트_05_Chapter3_Transport_Layer]] — TCP 3-way handshake 및 전송 계층 동작 원리
