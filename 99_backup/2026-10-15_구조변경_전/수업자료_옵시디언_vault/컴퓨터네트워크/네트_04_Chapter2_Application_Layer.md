---
title: Chapter 2 Application Layer
subject: 컴퓨터네트워크
order: 4
tags:
  - 컴퓨터네트워크
  - 응용계층
  - SMTP
  - DNS
aliases:
  - Chapter 2
  - 응용 계층
  - 이메일
  - DNS
source: 04_Chapter2_Application_Layer.md
---

# Chapter 2 Application Layer (일부)

상위: [[컴퓨터네트워크 MOC]] | 이전: [[네트_03_Chapter1_Introduction]] | 다음: [[네트_05_Chapter3_Transport_Layer]]

> 수업자료에 포함된 범위: 2.1 원리, 2.3 이메일, 2.4 DNS (2.2 Web/HTTP는 자료에 없음)

## 애플리케이션 구조
| | Client-Server | P2P |
|---|---|---|
| 서버 | **always-on**, 영구 IP, 확장을 위해 데이터 센터 | **always-on 서버 없음** |
| 클라이언트/피어 | 간헐적 연결, 동적 IP, 클라이언트끼리 직접 통신 안 함 | 임의 end system끼리 직접 통신, 서비스를 받고 제공 |
| 특징 | | **self scalability**(새 피어가 새 서비스 용량도 가져옴), 관리 복잡 |

### 프로세스 주소 지정
- 프로세스 식별자 = **IP 주소 + 포트 번호** (호스트에는 여러 프로세스가 있어 IP만으로 부족)
- 예: HTTP 서버 80, 메일 서버 25

### 응용이 필요로 하는 전송 서비스
- data integrity (파일 전송, 웹 트랜잭션은 100% 신뢰 필요 / 오디오는 일부 손실 허용)
- timing (인터넷 전화, 게임은 낮은 지연)
- throughput (멀티미디어는 최소 처리량 / elastic apps는 얻는 만큼 사용)
- security

### 인터넷 전송 프로토콜
| TCP | UDP |
|---|---|
| 신뢰성 있는 전송, **흐름 제어**, **혼잡 제어**, 연결 지향(설정 필요) | 비신뢰, 흐름·혼잡 제어, 연결 설정, 타이밍·처리량 보장, 보안 **모두 제공 안 함** |
| 타이밍, 최소 처리량, 보안은 제공 안 함 | |

| 응용 | 응용 프로토콜 | 전송 |
|---|---|---|
| 이메일 | SMTP | TCP |
| 원격 접속 | Telnet | TCP |
| 웹 | HTTP | TCP |
| 파일 전송 | FTP | TCP |
| 스트리밍 | HTTP, RTP | TCP or UDP |
| 인터넷 전화 | SIP, RTP, 독점 | TCP or UDP |

## 전자 메일
세 가지 주요 구성요소: **User Agent**, **Mail Server**, **SMTP**
- User Agent(mail reader): 메일 작성/편집/읽기 (Outlook, Thunderbird)
- Mail Server: **mailbox**(수신 메시지), **message queue**(발송 대기 메시지)

### SMTP [RFC 2821]
- **TCP, 포트 25** 사용, 서버에서 서버로 **직접 전송**
- 세 단계: handshaking(greeting) → 메시지 전송 → closure
- command/response 상호작용: 명령은 ASCII 텍스트, 응답은 상태 코드와 구문
- 메시지는 **7-bit ASCII**여야 함
- **persistent connection** 사용
- 메시지 끝: **`CRLF.CRLF`** (마침표만 있는 줄)

#### 기본 명령
| 명령 | 역할 |
|---|---|
| `HELO` | SMTP 클라이언트 식별 |
| `MAIL FROM` | 송신자 메일박스 |
| `RCPT TO` | 개별 수신자 (여러 수신자는 반복 사용) |
| `DATA` | 이어지는 줄을 메일 데이터로 취급, 마침표 줄로 종료 |
| `QUIT` | 종료 |

- 응답 코드 예: 220(서비스 준비), 250(OK), 354(Enter mail), 550(No such user), 221(closing)

> [!example] Alice → Bob 시나리오
> 1) Alice UA로 메시지 작성 → 2) Alice 메일 서버 큐에 저장 → 3) SMTP 클라이언트가 Bob 메일 서버와 TCP 연결 → 4) 메시지 전송 → 5) Bob 서버가 Bob의 mailbox에 저장 → 6) Bob이 UA로 읽음

#### HTTP와 비교
| | HTTP | SMTP |
|---|---|---|
| 방식 | **pull** | **push** |
| 객체 | 각 객체가 자기 응답 메시지에 캡슐화 | 여러 객체를 **multipart** 메시지로 전송 |
- 공통점: ASCII 명령/응답, 상태 코드

### 메일 메시지 형식
- 데이터 = 헤더(제어 정보) + 본문(Payload). 헤더 구조는 송수신자가 사전에 알고 있음
- **RFC 822**: 텍스트 메시지 형식. 헤더(To, From, Subject) + 빈 줄 + 본문(ASCII). **SMTP 명령(MAIL FROM, RCPT TO)과는 별개**
- **MIME** (Multipurpose Internet Mail Extension): 멀티미디어 확장. 헤더에 `MIME-Version`, `Content-Transfer-Encoding`, `Content-Type: type/subtype` 선언
- MIME 타입: text(plain, html), image(jpeg, gif), audio, video(mpeg, quicktime), application(msword, octet-stream)
- multipart 타입: `Content-Type: multipart/mixed; boundary=...`

### Base64 인코딩
- **3개의 8비트 입력(24비트)을 4개의 6비트 그룹**으로 나눠 각 그룹을 base64 알파벳 한 글자로 변환
- 24비트에 못 미치면 오른쪽에 0 비트를 채움. 끝에서 **`=`** 문자로 패딩
- 값 0~25: A~Z, 26~51: a~z, 52~61: 0~9, 62: `+`, 63: `/`

### 메일 접근 프로토콜
- SMTP: **수신자 서버로의 전달/저장** / mail access protocol: 서버에서 가져오기
- POP3, IMAP, HTTP(Gmail 등 웹메일)

| POP3 | IMAP |
|---|---|
| authorization → transaction 단계 | 모든 메시지를 **서버에 보관** |
| authorization: `user`, `pass`, 응답 `+OK`/`-ERR` | 폴더로 메시지 정리 가능 |
| transaction: `list`, `retr`, `dele`, `quit` | 세션 간 **사용자 상태 유지**(폴더명, 메시지 ID↔폴더 매핑) |
| "download and delete" 모드: 클라이언트를 바꾸면 다시 못 읽음 / "download-and-keep"도 가능 | |
| 세션 간 **stateless** | |

## DNS (Domain Name System)
- IP 주소(32비트, 데이터그램 주소 지정용) ↔ 이름(사람용, 예: www.yahoo.com) 매핑
- **계층적으로 구성된 여러 name server의 분산 데이터베이스**
- 응용 계층 프로토콜. 핵심 인터넷 기능을 응용 계층 프로토콜로 구현 (복잡성을 network의 "edge"에)

### DNS 서비스
- hostname → IP 변환
- host aliasing (canonical, alias 이름)
- mail server aliasing
- load distribution (복제 웹 서버: 여러 IP가 하나의 이름에 대응)

> [!question] 왜 중앙집중식이 아닌가
> single point of failure, traffic volume, 먼 거리의 중앙 DB, 유지보수 → **확장(scale)되지 않음**

### 서버 계층
- **Root name server**: 로컬 네임 서버가 해결 못 할 때 접촉. **논리적으로 13개**, 각 서버는 여러 곳에 복제
- **TLD(top-level domain) 서버**: com, org, net, edu 및 국가 도메인(uk, fr, ca, jp). .com은 Network Solutions, .edu는 Educause
- **Authoritative DNS 서버**: 조직 자체 서버. 호스트명↔IP의 권한 있는 매핑 제공
- **Local DNS name server**: 엄밀히는 계층에 속하지 않음. 각 ISP(가정, 회사, 대학)가 하나씩 보유 (default name server). 질의를 받으면 **프록시로서 계층에 전달**, 최근 매핑을 **캐시**(오래된 정보일 수 있음)

### 이름 해석 (www.amazon.com 예)
root → .com TLD → amazon.com authoritative 순서로 질의.
- **iterated query**: 접촉한 서버가 "모르지만 이 서버에 물어보라"고 **다음 서버 이름을 응답**
- **recursive query**: 이름 해석 **부담을 접촉한 서버에 맡김** (상위 계층의 부하가 큼)

### 캐싱
- name server가 매핑을 알게 되면 캐시, **TTL** 후 만료
- TLD 서버는 로컬 네임 서버에 캐시되어 root는 자주 방문하지 않음
- 캐시는 오래된 정보일 수 있음 (best-effort)

### DNS 레코드 RR (name, value, type, ttl)
| type | name | value |
|---|---|---|
| **A** | hostname | IP 주소 |
| **NS** | 도메인 (foo.com) | 해당 도메인 authoritative name server의 hostname |
| **CNAME** | 별칭 | 정식(canonical) 이름 (예: www.ibm.com → servereast.backup2.ibm.com) |
| **MX** | 메일서버 이름과 연관 | 메일 서버 이름 |

- 새 도메인 등록: registrar가 .com TLD 서버에 NS 레코드와 A 레코드 2개를 삽입 (예: `(networkutopia.com, dns1.networkutopia.com, NS)`, `(dns1.networkutopia.com, 212.212.212.1, A)`)

## 연결
- 전송 계층(TCP/UDP): [[네트_05_Chapter3_Transport_Layer]]
- 포트 번호와 프로토콜: [[네트_02_데이터_흐름]]
- 웹/폼 전송: [[웹_03_HTML_form태그]]
