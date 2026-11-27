---
title: UDP
subject: 융합프로젝트
order: 6
tags: [융합프로젝트, UDP, 소켓프로그래밍, ConnectedUDP]
aliases: [UDP 소켓 프로그래밍, DatagramSocket, 자바 UDP]
source: 6-UDP.ppt
---

# UDP

상위: [[융합프로젝트 MOC]] | 이전: [[융프_05_TCP_서버]] | 다음: [[융프_07_프로그램_구현_개선]]

## 한눈에 보기
- **UDP(User Datagram Protocol)**는 서버-클라이언트 간 연결 과정을 수행하지 않는 비연결형 통신으로, TCP와 달리 `listen()`, `accept()`, `connect()`를 사용하지 않음.
- 자바에서는 `DatagramSocket`과 `DatagramPacket` 클래스를 이용해 입·출력 스트림 개설 없이 패킷 단위로 데이터를 송·수신함.
- 서버와 클라이언트 모두 동일한 `DatagramSocket` 클래스를 사용하며, 서버는 특정 포트 번호를 지정해 대기하고 클라이언트는 포트를 생략해 임의 포트를 할당받음.
- **Connected UDP**는 `connect()`로 소켓 구조체에 원격 IP 주소와 포트 번호를 미리 설정하여, 매 전송마다 주소 설정·삭제에 드는 오버헤드(약 1/3)를 줄여 처리 속도를 높이는 기법임.

## 1. 소켓 프로그래밍 절차 (p.3~9)

### C/C++ 언어 절차 및 TCP와의 비교
- **UDP 서버 절차**: `socket()`(소켓 생성) → `bind()`(자신의 IP·포트 설정) → `recvfrom()` / `sendto()` 반복(데이터 송·수신) → `close()`(소켓 종료)
- **UDP 클라이언트 절차**: `socket()`(소켓 생성) → `sendto()` / `recvfrom()` 반복(데이터 송·수신) → `close()`(소켓 종료)
- 데이터 전송 시마다 상대방 IP 주소와 포트 번호 제공 필요, 수신 시마다 상대방 IP 주소와 포트 번호 확인 필요

| 구분 | TCP | UDP |
|---|---|---|
| 연결 과정 | 수행함 (서버: `listen()`, `accept()` / 클라이언트: `connect()`) | 수행하지 않음 (연결 관련 함수 미사용) |
| 송·수신 함수 | `send()`, `recv()` | `sendto()`, `recvfrom()` |
| 소켓 구조체 원격 정보 | 연결 후 통신 소켓에 지역·원격 IP 및 포트 계속 저장 | 원격 IP·포트 저장하지 않음 (매 전송 시 별도 제공) |
| 정보 설정 시점 | 연결 과정 완료 후 저장 | 서버: `bind()` 시 지역 정보 저장<br>클라이언트: `sendto()` 시 OS가 지역 정보 자동 저장(1회), 원격 정보는 임시 저장 후 전송 완료 시 삭제 |

### 자바(Java) 언어 절차 및 소켓 구조체
- **UDP 서버 절차**: `DatagramSocket()`(소켓 생성 및 IP·포트 설정, C/C++의 `socket()`+`bind()` 역할) → `DatagramPacket()`(패킷 생성) → `receive()` / `send()` 반복 → `close()`
- **UDP 클라이언트 절차**: `DatagramSocket()`(소켓 생성) → `DatagramPacket()`(패킷 생성) → `send()` / `receive()` 반복 → `close()`
- `DatagramPacket` 객체에 데이터 버퍼 및 원격 IP 주소·포트 번호 포함
- TCP와 달리 입·출력 스트림을 개설하지 않고 `DatagramSocket`의 `send()`·`receive()` 메소드로 패킷 전달
- **UDP 소켓 구조체**: 운영체제 내에 지역 IP 주소, 지역 포트 번호, 수신 버퍼, 송신 버퍼를 관리하며, 원격 IP 주소와 원격 포트 번호는 관리하지 않음

## 2. 클라이언트 프로그래밍 (p.10~29)

### `java.net` 패키지 주요 클래스

| 클래스 | TCP/UDP | 비고 |
|---|---|---|
| `InetAddress` | TCP/UDP | IP 주소 저장·관리 (포트 번호 미관리), DNS 관련 메소드 제공 |
| `SocketAddress` | TCP/UDP | IP 주소(호스트 이름) + 포트 번호 관리 (`InetAddress` + 포트 번호) |
| `Socket` | TCP | 클라이언트 소켓 구현 |
| `ServerSocket` | TCP | 서버 소켓 구현 |
| `DatagramPacket` | UDP | 송·수신 데이터 패킷 |
| `DatagramSocket` | UDP | 클라이언트/서버 소켓 구현 |

### `DatagramPacket` 클래스
- **송신용 생성자**: 목적지 주소가 지정되어 있어 송신용으로 사용
  - `DatagramPacket(byte[] buffer, int length, InetAddress remoteAddr, int remotePort)`
  - `DatagramPacket(byte[] buffer, int offset, int length, InetAddress remoteAddr, int remotePort)`
  - `DatagramPacket(byte[] buffer, int length, SocketAddress remoteSocAddr)`
  - `DatagramPacket(byte[] buffer, int offset, int length, SocketAddress remoteSocAddr)`
- **수신용 생성자**: 목적지 주소가 지정되지 않아 수신용으로 사용
  - `DatagramPacket(byte[] buffer, int length)`
  - `DatagramPacket(byte[] buffer, int offset, int length)`
- **매개변수**: `buffer`(바이트 배열), `offset`(시작 위치, 생략 시 `0`), `length`(송·수신 바이트 수), `remoteAddr`/`remotePort`/`remoteSocAddr`(원격 목적지 정보)
- **`length` 필드 제약 및 크기 기준**
  - `length <= (buffer.length - offset)`이어야 하며, 초과 시 `IllegalArgumentException` 발생
  - UDP 길이 정보는 16비트로 최대 65,535바이트, UDP 헤더(8바이트)와 IP 헤더(20바이트, 옵션 제외) 제외 시 이론적 최대 **65,507바이트**
  - 많은 플랫폼에서 **8,192(8K)바이트**로 제한 (초과 시 분할 전송)
  - 실제 구현에서는 보통 데이터+헤더 포함 **576바이트**를 초과하지 않으며, 안정적 송·수신을 위해 데이터 부분을 **512바이트 이하**로 유지 필요

| 메소드 | 기능 |
|---|---|
| `InetAddress getAddress()` / `void setAddress(InetAddress remote)` | 상대방(수신: 송신자, 송신: 목적지) IP 주소 반환 / 설정 |
| `int getPort()` / `void setPort(int port)` | 상대방 포트 번호 반환 / 설정 |
| `SocketAddress getSocketAddress()` / `void setSocketAddress(SocketAddress address)` | 상대방 IP 주소와 포트 번호 반환 / 설정 |
| `byte[] getData()` | 데이터그램에 포함된 데이터를 바이트 배열로 반환 |
| `void setData(byte[] buffer)` / `void setData(byte[] buffer, int offset, int length)` | 버퍼 내용 전체 변경 / `offset`부터 `length`만큼 일부 변경 |
| `int getOffset()` | 송·수신 데이터의 시작 위치 반환 (미지정 시 `0`) |
| `int getLength()` / `void setLength(int length)` | 데이터 길이 반환 / 설정 |

### `DatagramSocket` 클래스 및 데이터 송·수신
- **생성자**
  - `DatagramSocket()`: 포트 생략 시 OS가 사용 가능한 임의 포트 자동 할당 (보통 클라이언트)
  - `DatagramSocket(int localPort)`: 특정 지역 포트 번호 설정 (보통 서버)
  - `DatagramSocket(int localPort, InetAddress localAddr)` / `DatagramSocket(SocketAddress bindaddr)`: 지역 IP 주소와 포트 번호 설정
- **주요 메소드**
  - `void send(DatagramPacket packet)` / `void receive(DatagramPacket packet)`: 데이터그램 송·수신
  - `void connect(InetAddress remoteAddr, int remotePort)` / `void disconnect()`: 원격 주소·포트 설정 및 해제 (설정 후 다른 주소 패킷 송·수신 시 예외 발생)
  - `void close()`: 소켓 종료 (이후 송·수신 불가)
- **클라이언트 소켓 구조체**: `new DatagramSocket()` 호출 시 지역 IP 주소는 `0.0.0.0`(미제공), 지역 포트 번호는 OS 임의 선택(예: `4521`), 원격 IP/포트는 `*`로 설정됨
- **데이터 송신 과정**: 응용프로그램이 `txPacket`에 데이터와 상대방 정보를 담아 `send()` 호출 → 소켓 송신 버퍼로 복사 → 전송 계층 UDP가 송신 버퍼 데이터를 인터넷으로 전송 (`send()`와 UDP 동작은 독립적이므로 `send()` 완료가 상대방 도착 완료를 의미하지 않음)
- **데이터 수신 과정**: UDP가 인터넷에서 수신한 데이터를 소켓 수신 버퍼에 저장 → 응용프로그램이 `receive()` 호출해 수신 버퍼 데이터를 `rxPacket`으로 복사
- **에코 클라이언트 예제 (`EchoClient_UDP.java`)**: `EchoServer_UDP.java` 먼저 실행 후 키보드 입력 메시지를 서버로 전송하고 반환받아 출력 (`quit` 입력 시 종료)

## 3. 서버 프로그래밍 (p.30~38)

### 서버와 클라이언트의 차이점 및 통신 구조
- UDP는 서버와 클라이언트 모두 동일한 `DatagramSocket` 클래스를 사용함

| 구분 | UDP 서버 | UDP 클라이언트 |
|---|---|---|
| 소켓 생성 | 특정 포트 번호 입력·설정 (`new DatagramSocket(3333)`) | 특정 포트 번호 미입력 (`new DatagramSocket()`) |
| 송·수신 순서 | `receive()`로 데이터 수신 대기 후 `send()` | `send()`로 먼저 데이터 전송 후 `receive()` |
| 소켓 구조체 | 지역 IP `0.0.0.0`, 지정 포트(예: `3333`), 원격 `*` | 지역 IP `0.0.0.0`, 임의 포트, 원격 `*` |

- **다자간 통신**: TCP와 달리 하나의 UDP 소켓으로 여러 클라이언트(클라이언트 1, 2, 3, 4 등) 및 여러 UDP 프로그램 간 자유로운 다자간 데이터 통신이 가능함
- **에코 서버 예제 (`EchoServer_UDP.java`)**: 서버 소켓 생성 시 `Local: 0:0:0:0:0:0:0:0, 5000`, `Remote: null, -1` 상태로 대기하며, 서로 다른 포트의 클라이언트 요청을 하나의 소켓으로 모두 수신해 그대로 반환함

## 4. Connected UDP (p.39~49)

### 개념 및 사용 이유
- 일반 UDP에서 `send()` 호출 시 매번 3단계 과정이 반복 수행됨
  1. UDP 소켓 구조체에 원격 IP 주소와 포트 번호 설정
  2. 데이터 전송
  3. UDP 소켓 구조체에 설정된 원격 IP 주소와 포트 번호 삭제
- 운영체제에서 패킷을 처리하는 시간의 약 **1/3**이 1단계(설정)와 3단계(삭제)에 소요됨
- **Connected UDP**는 `connect()`를 호출해 소켓 구조체에 원격 IP 주소와 포트 번호를 미리 고정해 둠으로써 1·3단계를 생략하고 처리 속도를 향상시킴 (특정 목적지로 연속 전송 시 유용)

| 구분 | Unconnected UDP 소켓 | Connected UDP 소켓 |
|---|---|---|
| 생성·전환 | `DatagramSocket` 생성자로 생성 | Unconnected 소켓에 `connect()` 호출하여 전환 |
| 소켓 구조체 원격 정보 | 미설정 (`null, -1`) | 설정됨 (예: `223.130.195.200`, `12345`) |
| 전송 효율 | 매 `send()`마다 원격 정보 설정·삭제 반복 | 설정·삭제 과정 생략으로 처리 속도 향상 |

### 사용 방법 및 유의사항
- **절차 (클라이언트 기준)**: `DatagramSocket()` → `DatagramPacket()` → `connect(remoteIP, remotePort)` → `send()` / `receive()` 반복 → `disconnect()`(원격 정보 삭제) → `close()`
- **에코 클라이언트 예제 (`EchoClient_ConnectedUDP.java`)**: `connect()` 전 원격 정보는 `null, -1` → `connect()` 후 `localhost/127.0.0.1, 5000` → `disconnect()` 후 다시 `null, -1`로 복귀함

> [!warning] 주의
> **Connected UDP는 TCP처럼 서버와 클라이언트 간 연결 과정을 수행하지 않음.** 따라서 `connect()` 호출 시 잘못된 IP 주소나 포트 번호를 입력해도 에러가 발생하지 않으며, 단순히 로컬 소켓 구조체에 원격 주소와 포트만 기록하는 동작임.

## 시험 포인트
> [!tip] 시험
> - **TCP vs UDP 소켓 비교**: UDP는 `listen()`, `accept()`, `connect()`를 쓰지 않으며, 자바에서 입·출력 스트림을 개설하지 않고 `DatagramSocket`·`DatagramPacket`만 사용함.
> - **DatagramPacket 생성자 구분**: 목적지 주소(`InetAddress`/`SocketAddress`)가 있으면 **송신용**, 없으면 **수신용**임. `length > (buffer.length - offset)`이면 `IllegalArgumentException` 발생.
> - **UDP 데이터 최대 크기**: 이론적 최대 **65,507바이트**(65,535 - UDP 8 - IP 20), 플랫폼 제한 8K, 안정적 전송 권장 데이터 크기 **512바이트 이하**.
> - **`send()` 동작의 의미**: `txPacket` 데이터를 소켓 송신 버퍼로 복사하는 것이며, `send()` 완료가 상대방에게 전송 완료됨을 의미하지 않음.
> - **Connected UDP 핵심**: `send()` 처리 시간의 **1/3**을 차지하는 원격 주소 설정·삭제 단계를 줄여 속도를 높이는 기법이며, 실제 연결 과정이 없어 잘못된 주소로 `connect()`해도 에러가 나지 않음.

## 관련 노트
- [[융프_03_소켓_기초]] — `InetAddress` 클래스 및 인터넷 주소 개념
- [[융프_04_TCP_클라이언트]] — TCP 소켓 절차 비교 및 `SocketAddress` 클래스
- [[융프_05_TCP_서버]] — TCP 서버 구조와 UDP 서버의 다자간 통신 비교
- [[네트_05_Chapter3_Transport_Layer]] — 전송 계층 UDP 프로토콜 이론 배경
- [[융합프로젝트 MOC]]
