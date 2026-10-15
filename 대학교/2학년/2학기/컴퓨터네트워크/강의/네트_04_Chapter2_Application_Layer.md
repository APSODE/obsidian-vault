---
title: Chapter 2 Application Layer
subject: 컴퓨터네트워크
order: 4
tags: [컴퓨터네트워크, 응용계층, 이메일, DNS]
aliases: [Chapter 2, 응용 계층, SMTP, DNS]
source: Chapter 2 Application Layer PPT (47장, 일부) — 04_Chapter2_Application_Layer.md
---

# Chapter 2 Application Layer

상위: [[컴퓨터네트워크 MOC]] | 이전: [[네트_03_Chapter1_Introduction]] | 다음: [[네트_05_Chapter3_Transport_Layer]]

> [!info] 범위: 2.1 원리, 2.3 전자 메일, 2.4 DNS (2.2 Web/HTTP는 자료에 없음)

## 한눈에 보기
- 구조: **Client-Server**(always-on 서버) vs **P2P**(self scalability)
- 프로세스 식별 = **IP 주소 + 포트 번호**
- TCP(신뢰·흐름·혼잡 제어·연결형) vs UDP(아무것도 보장 안 함)
- 메일: **UA + 메일 서버 + SMTP(TCP 25, push, 7-bit ASCII)**, 가져오기는 **POP3 / IMAP / HTTP**
- **MIME** + **Base64**(24비트 → 6비트 × 4)
- **DNS**: 계층적 분산 DB — Root(13) → TLD → Authoritative, Local DNS가 프록시·캐시. 레코드 **A, NS, CNAME, MX**

## 2.1 네트워크 응용 원리 (s.4~12)
### 응용 구조
| 항목 | Client-Server | P2P |
|---|---|---|
| 서버 | **always-on**, **영구 IP**, 확장 위해 데이터 센터 | always-on 서버 **없음** |
| 상대 | 클라이언트: 간헐 연결, **동적 IP**, 클라이언트끼리 **직접 통신 안 함** | 임의 end system끼리 직접 통신, 서비스 요청·제공 |
| 특징 | | **self scalability**: 새 피어 = 새 서비스 용량 + 새 수요 / 간헐 연결·IP 변경 → **관리 복잡** |

### 프로세스 주소 지정 (s.8)
- 호스트는 고유한 **32비트 IP**. 하지만 한 호스트에 프로세스가 여러 개 → **IP만으로 부족**
- 식별자 = **IP 주소 + 포트 번호** (HTTP 서버 80, 메일 서버 25)
- 예: gaia.cs.umass.edu 웹 서버 = 128.119.245.12 : 80

### 응용이 요구하는 전송 서비스 (s.9~10)
| 요구 | 내용 |
|---|---|
| **data integrity** | 파일 전송·웹 = 100% 신뢰 / 오디오 = 일부 손실 허용 |
| **timing** | 인터넷 전화·게임 = 낮은 지연 |
| **throughput** | 멀티미디어 = 최소 처리량 / **elastic apps** = 얻는 만큼 사용 |
| **security** | 암호화, 무결성 |

| 응용 | 손실 | 처리량 | 시간 민감 |
|---|---|---|---|
| 파일 전송, 이메일, 웹 문서 | no loss | elastic | no |
| 실시간 오디오/비디오 | loss-tolerant | audio 5k~1Mbps, video 10k~5Mbps | yes, 100's ms |
| 저장 오디오/비디오 | loss-tolerant | 위와 같음 | yes, few secs |
| 대화형 게임 | loss-tolerant | few kbps 이상 | yes, 100's ms |
| 텍스트 메시징 | no loss | elastic | yes and no |

### 인터넷 전송 프로토콜 (s.11~12)
| | TCP | UDP |
|---|---|---|
| 신뢰성 | **신뢰성 있는 전송** | 비신뢰 |
| 흐름 제어 | O (수신자 압도 방지) | X |
| 혼잡 제어 | O (네트워크 과부하 시 송신 억제) | X |
| 연결 | **연결 지향**(설정 필요) | 연결 설정 없음 |
| 미제공 | 타이밍, 최소 처리량, 보안 | 신뢰성, 흐름·혼잡 제어, 타이밍, 처리량, 보안, 연결 설정 전부 |

| 응용 | 응용 프로토콜 | 전송 |
|---|---|---|
| 이메일 | SMTP [RFC 2821] | TCP |
| 원격 터미널 | Telnet | TCP |
| 웹 | HTTP | TCP |
| 파일 전송 | FTP | TCP |
| 스트리밍 | HTTP(YouTube), RTP | TCP or UDP |
| 인터넷 전화 | SIP, RTP, 독점(Skype) | TCP or UDP |

## 2.3 전자 메일 (s.14~33)
### 구성요소
- **User Agent**(mail reader): 작성·편집·읽기 (Outlook, Thunderbird). 송수신 메시지는 서버에 저장
- **Mail Server**: **mailbox**(받은 메시지) + **message queue**(보낼 메시지). 서버 간 SMTP — 보내는 서버 = client, 받는 서버 = server
- **SMTP**

### SMTP [RFC 2821]
- **TCP, 포트 25**, 송신 서버 → 수신 서버 **직접 전송**
- 3단계: **handshaking(greeting) → 메시지 전송 → closure**
- command/response: 명령 = ASCII 텍스트, 응답 = 상태 코드 + 구문
- 메시지(헤더·본문) **7-bit ASCII** 필수, **persistent connection**, 끝 = **`CRLF.CRLF`**

| 명령 | 역할 |
|---|---|
| `HELO` | SMTP 클라이언트 식별 |
| `MAIL FROM` | 송신자 메일박스 |
| `RCPT TO` | 수신자(여러 명이면 반복) |
| `DATA` | 이후 줄 = 메일 데이터, **마침표만 있는 줄**로 끝 |
| `QUIT` | 종료 |

- 응답 코드: **220** 준비, **250** OK, **354** 메일 입력 시작, **550** 사용자 없음, **221** 연결 종료
- `telnet servername 25`로 클라이언트 없이 직접 보낼 수 있음

> [!example] 시나리오 (s.17): Alice → Bob
> ① Alice UA로 작성 → ② Alice 메일 서버의 **message queue** → ③ SMTP 클라이언트가 Bob 메일 서버와 **TCP 연결** → ④ 메시지 전송 → ⑤ Bob 서버가 Bob **mailbox**에 저장 → ⑥ Bob이 UA로 읽음

| 비교 | HTTP | SMTP |
|---|---|---|
| 방향 | **pull** | **push** |
| 객체 | 객체마다 별도 응답 메시지 | 여러 객체를 **multipart** 메시지로 |
| 공통 | ASCII command/response, 상태 코드 | |

### 메일 메시지 형식 (s.23~28)
- 응용 데이터 = **헤더(제어 정보) + 본문(payload)**. 헤더 구조는 송수신자가 미리 앎, 헤더 없는 경우도 있음(TXT)
- 헤더 존재: TXT ✗(인코딩 정보 외부 필요) / JPEG·HTTP·SMTP ✓
- **RFC 822**: 헤더 줄(`To:`, `From:`, `Subject:`) + **빈 줄** + 본문(ASCII). SMTP 명령 `MAIL FROM`, `RCPT TO`와 **다름**
- **MIME**(Multipurpose Internet Mail Extension, RFC 2045/2056): 헤더에 `MIME-Version`, `Content-Transfer-Encoding`(base64 등), `Content-Type: type/subtype; parameters`

| MIME type | subtype 예 |
|---|---|
| text | plain, html |
| image | jpeg, gif |
| audio | basic, 32kadpcm |
| video | mpeg, quicktime |
| application | msword, octet-stream |

- multipart: `Content-Type: multipart/mixed; boundary=98766789` → `--98766789`로 파트 구분, 끝은 `--98766789--`

### Base64 (s.29~30)
- **3 × 8비트 = 24비트** → **6비트 × 4그룹** → 각 그룹을 base64 문자 1개로
- 24비트 미만이면 **오른쪽에 0 비트** 채움, 끝은 **`=`**로 패딩
- 표: 0~25 `A~Z`, 26~51 `a~z`, 52~61 `0~9`, 62 `+`, 63 `/`

> [!example] 예제 (보충 — 원본에 없는 숫자 예)
> `Man` = 01001101 01100001 01101110 → 010011 010110 000101 101110 = 19, 22, 5, 46 → **`TWFu`**
> `M` 한 글자 = 01001101 → 010011 01**0000** → 19, 16 → `TQ` + `==` → **`TQ==`**

### 메일 접근 프로토콜 (s.31~33)
- SMTP = 수신자 **서버까지** 전달·저장 / mail access protocol = 서버에서 **가져오기**

| | POP3 [RFC 1939] | IMAP [RFC 1730] |
|---|---|---|
| 단계 | authorization(`user`, `pass` → `+OK`/`-ERR`) → transaction(`list`, `retr`, `dele`, `quit`) | |
| 보관 | download-and-delete(클라이언트 바꾸면 재열람 불가) / download-and-keep | **모든 메시지를 서버에** |
| 상태 | 세션 간 **stateless** | 세션 간 **상태 유지**(폴더명, 메시지 ID↔폴더 매핑) |
| 기능 | 인증·다운로드 | 폴더 정리 등 더 많은 기능 |

- 웹메일(gmail, Hotmail, Yahoo!)은 **HTTP**로 접근

## 2.4 DNS (s.35~47)
- 호스트·라우터: **IP 주소(32비트, 데이터그램 주소 지정)** + **이름(사람용)** → 매핑 필요
- DNS = **계층적으로 구성된 많은 name server의 분산 데이터베이스** + 이름 해석용 **응용 계층 프로토콜**
  - 핵심 인터넷 기능을 응용 계층으로 구현 → **복잡성을 edge에**
- 중앙 집중 안 하는 이유: **single point of failure**, 트래픽 양, 먼 중앙 DB, 유지보수 → **확장 불가**
- 서비스: hostname→IP 변환, **host aliasing**(canonical·alias), **mail server aliasing**, **load distribution**(복제 웹 서버: 한 이름에 여러 IP)

### 서버 계층
| 서버 | 역할 |
|---|---|
| **Root** | 로컬이 해결 못 하면 접촉, authoritative에 물어 매핑 반환. **논리적 13개**, 각각 다수 복제 |
| **TLD** | com, org, net, edu, aero, jobs, museums, 국가 도메인(uk, fr, ca, jp). .com = Network Solutions, .edu = Educause |
| **Authoritative** | 조직 자체 DNS, 조직 호스트의 권한 있는 매핑. 조직·서비스 제공자가 관리 |
| **Local**(default name server) | **계층에 엄밀히 속하지 않음**. ISP마다 1개. 호스트 질의를 받아 **프록시**로 계층에 전달, 최근 매핑 **캐시**(오래될 수 있음) |

- www.amazon.com: root → .com TLD → amazon.com authoritative

### 질의 방식 (s.43~44): cis.poly.edu → gaia.cs.umass.edu
| | iterated query | recursive query |
|---|---|---|
| 동작 | 접촉한 서버가 "모르지만 **이 서버에 물어봐**"라고 다음 서버 이름 응답 | 이름 해석 **부담을 접촉한 서버에** 넘김 |
| 흐름 | 로컬이 root·TLD·authoritative에 차례로 질의 | root → TLD → authoritative로 연쇄 |
| 단점 | | **상위 계층 부하 큼** |

### 캐싱 (s.45)
- 매핑을 알게 된 서버는 캐시, **TTL** 후 만료
- TLD 서버 정보가 로컬에 캐시 → **root는 자주 방문 안 함**
- 캐시는 오래될 수 있음(best effort) → IP가 바뀌어도 모든 TTL이 만료될 때까지 전파 안 됨. 갱신·통지: RFC 2136

### DNS 레코드 RR = (name, value, type, ttl) (s.46~47)
| type | name | value |
|---|---|---|
| **A** | hostname | **IP 주소** |
| **NS** | 도메인(foo.com) | 그 도메인 **authoritative 서버의 hostname** |
| **CNAME** | 별칭(www.ibm.com) | **정식 이름**(servereast.backup2.ibm.com) |
| **MX** | 이름 | 연관된 **메일 서버 이름** |

> [!example] 예제 (s.47): 스타트업 networkutopia.com 등록
> registrar(Network Solutions)에 authoritative 서버(1차·2차) 이름·IP 제공 → .com TLD에 RR 2개 삽입
> `(networkutopia.com, dns1.networkutopia.com, NS)` / `(dns1.networkutopia.com, 212.212.212.1, A)`
> → authoritative 서버에 www용 **A**, 도메인용 **MX** 레코드 생성

## 시험 포인트
> [!tip] 시험
> - C/S vs P2P 특징, self scalability
> - TCP 제공/미제공 서비스, UDP는 전부 미제공
> - SMTP: TCP 25, 3단계, 7-bit ASCII, CRLF.CRLF, persistent, push
> - SMTP 명령 순서 HELO → MAIL FROM → RCPT TO → DATA → QUIT, 응답 코드
> - POP3 stateless vs IMAP 상태 유지
> - Base64 변환 원리와 패딩
> - DNS 서버 4종 역할, iterated vs recursive, RR 타입 4종

> [!warning] 주의
> - RFC 822 헤더 `From:`/`To:` ≠ SMTP 명령 `MAIL FROM`/`RCPT TO`
> - SMTP는 메일을 **수신자 서버까지만**. 사용자가 가져오는 건 POP3/IMAP/HTTP
> - Local DNS는 **계층에 속하지 않음**
> - NS의 value는 IP가 아니라 **hostname** (IP는 A 레코드)
> - DNS는 핵심 기능이지만 **응용 계층** 프로토콜

## 관련 노트
- 포트·식별 필드: [[네트_02_데이터_흐름]]
- TCP/UDP 상세: [[네트_05_Chapter3_Transport_Layer]]
- 표현 계층(MIME·Base64): [[네트_01_네트워크_모델]]
- HTML 폼 전송(웹): [[웹_03_HTML_form태그]]
