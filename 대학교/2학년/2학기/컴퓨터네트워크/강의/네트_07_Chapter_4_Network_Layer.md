---
title: Chapter 4 Network Layer
subject: 컴퓨터네트워크
order: 7
tags: [컴퓨터네트워크, 네트워크계층, NAT, DHCP]
aliases: [Network Layer, NAT와 DHCP, IP 프로토콜]
source: 4_NAT_DHCP.ppt, Chapter_4_-_part.ppt
---

# Chapter 4 Network Layer

상위: [[컴퓨터네트워크 MOC]] | 이전: [[네트_06_Checksum]] | 다음: [[네트_08_IP_주소]] | 예제: [[네트_07_IP단편화_예제]]

## 한눈에 보기
- **IPv4** 주소 고갈 문제를 해결하기 위한 단기 대책인 **NAT**·**DHCP**와 근본 대책인 **IPv6**의 원리 및 동작 방식을 다룸.
- **NAT**는 사설 IP를 공인 IP로 변환(정적·동적·PAT)하여 주소 절약과 보안성을 제공하며, **DHCP**는 IP 및 네트워크 설정 정보를 동적 임대(Discover–Offer–Request–ACK)함.
- **IPv4 데이터그램**의 헤더 구조와 링크별 **MTU** 차이에 따른 **IP 단편화(Fragmentation)**·재조합 메커니즘을 학습함.
- **IPv6**의 128비트 주소 체계·40바이트 고정 헤더 등 주요 변경점과 IPv4 망을 통과하기 위한 **터널링(Tunneling)** 전환 기술을 다룸.

## IPv4 주소 부족 문제와 대책 (NAT&DHCP p.2~4)
- **고갈 현황**: 전 세계 할당 기관(IANA 2011.02 할당 중지, ARIN 2015.09 고갈, RIPE NCC 2019.11 고갈, APNIC 2020.05 매우 제한적 할당).
- **원인**: 사용 가능 IPv4 주소는 약 42억 7천만 개에 불과하나, 스마트폰·태블릿·**IoT(Internet of Things)** 등 연결 기기가 폭증함.
- **대책**:
  - **NAT(Network Address Translation)**: 사설 IP 사용을 가능하게 하여 공인 IP 소비 절감.
  - **DHCP(Dynamic Host Configuration Protocol)**: IP 주소 자동 할당·회수로 주소 낭비 최소화.
  - **IPv6**: 128비트 주소 체계(약 $3.4 \times 10^{38}$개)로 주소 부족 문제를 근본적으로 해결.

## NAT (Network Address Translation) (NAT&DHCP p.6~22)
### 공인주소 vs 사설주소 (p.6~7)
| 구분 | 공인주소 (Public IP) | 사설주소 (Private IP) |
|---|---|---|
| 사용 범위 | 인터넷 등 공중 네트워크 | 사설 네트워크 내부 전용 (인터넷 직접 불가) |
| 중복 여부 | 중복 불가 (허가된 주소 사용) | 다른 사설망이면 동일 주소 사용 가능 |
| 비용 | 발생 | 무료 |

- **사설주소 대역**:
  - Class A: `10.0.0.0 ~ 10.255.255.255` (`10.0.0.0/8`)
  - Class B: `172.16.0.0 ~ 172.31.255.255` (`172.16.0.0/12`)
  - Class C: `192.168.0.0 ~ 192.168.255.255` (`192.168.0.0/16`)

### NAT 개념, 장단점 및 주소 용어 (p.8~11)
- **개념**: 사설 IP 장치가 인터넷과 통신할 때 사설 IP ↔ 공인 IP를 상호 변환하는 기술.
- **장점**: 공인 IP 비용 절감, 내부 사설 IP 은닉으로 네트워크 보안성 향상.
- **단점**: 패킷 변환 처리 지연 발생, 패킷 추적 어려움, 외부에서 내부 사설망으로 직접 접근 어려움.
- **NAT 주소 구분**:
  | 용어 | 설명 |
  |---|---|
  | **Inside Local** | 내부 출발지 장치가 실제 사용하는 사설 IP (변환 전) |
  | **Inside Global** | 내부 장치가 외부로 나갈 때 변환되는 공인 IP (변환 후) |
  | **Outside Global** | 목적지 장치가 사용하는 공인 IP (목적지 NAT 외부 주소) |
  | **Outside Local** | 목적지 장치의 실제 사설 IP (목적지 장치 자체가 공인 IP면 Outside Global과 동일) |

### NAT 유형 및 서버 트래픽 분산 (p.12~22)
| 유형 | 매핑 방식 | 특징 및 용도 |
|---|---|---|
| **정적(Static) NAT** | 사설 IP : 공인 IP = 1:1 고정 매핑 | 내부 컴퓨터 수만큼 공인 IP 필요. 외부에서 내부 서버(DNS, 이메일 서버 등)로 먼저 접속해야 할 때 사용 |
| **동적(Dynamic) NAT** | 사설 IP : 공인 IP 풀(Pool) = 1:1 동적 매핑 | 인터넷 통신 시 풀에서 동적 할당. 풀의 공인 IP 수만큼만 동시 접속 가능(초과 시 `no IP available`) |
| **NAT 오버로딩(Overloading) = PAT(Port Address Translation)** | 다수 사설 IP : 1개 공인 IP (1:N) | IP 주소 + **TCP/UDP 포트 번호**로 변환·구분. 하나의 공인 IP로 약 64,000개의 사설 IP 수용 가능 |

- **서버 트래픽 분산 (p.21~22)**: 동일 서비스를 제공하는 여러 내부 서버에 사설 IP를 부여하고, 외부에서 하나의 공인 IP로 들어온 요청을 NAT 장치가 랜덤·순차 등의 방식으로 각 서버 사설 IP로 변환해 분산 전달함.

## DHCP (Dynamic Host Configuration Protocol) (NAT&DHCP p.24~47)
### DHCP 개요 및 4단계 절차 (p.24~34)
- **개요**: 호스트에 IP 주소, 서브넷 마스크, 기본 게이트웨이(Router), DNS 서버 정보를 동적 할당·**임대(Lease)**하는 프로토콜.
- **전송 계층 포트**: **UDP 67번(서버)**, **UDP 68번(클라이언트)**.
- **4단계 메시지 교환 절차**:
  | 단계 | 메시지 | 방향 | 전송 방식 | 주요 내용 및 파라미터 |
  |---|---|---|---|---|
  | 1 | **DHCP Discover** | Client → Server | 브로드캐스트 (`FF:FF:FF:FF:FF:FF`, `255.255.255.255`) | 동일 서브넷 내 DHCP 서버 탐색. SIP=`0.0.0.0`, `Client MAC` 포함 |
  | 2 | **DHCP Offer** | Server → Client | 브로드캐스트(Flag=1) 또는 유니캐스트(Flag=0) | 임대할 IP(`Your IP`), `Subnet Mask`, `Router`, `DNS`, `IP Lease Time`, `DHCP Server Identifier` 전달 |
  | 3 | **DHCP Request** | Client → Server | 브로드캐스트 | 여러 Offer 중 하나의 서버를 선택해 요청. **다른 DHCP 서버들이 제안한 IP 할당을 유보하도록 브로드캐스트 전송**. `Requested IP Address`, `DHCP Server Identifier` 포함 |
  | 4 | **DHCP ACK** | Server → Client | 브로드캐스트(Flag=1) 또는 유니캐스트(Flag=0) | 최종 네트워크 정보 전달 및 임대 확정 (Offer와 동일 파라미터) |

### DHCP Relay Agent vs DHCP Proxy Agent (p.35~47)
- **필요성**: 라우터는 브로드캐스트 패킷을 폐기하므로, DHCP 서버가 다른 서브넷에 있으면 단말이 IP를 획득할 수 없음.
- **DHCP Relay Agent (p.35~42)**:
  - 단말의 브로드캐스트(Discover, Request)를 수신해 다른 서브넷의 DHCP 서버로 **유니캐스트** 중계(SIP=Relay Uplink IP, DIP=DHCP Server IP).
  - 서버가 어느 서브넷의 IP를 할당해야 할지 알 수 있도록 DHCP 페이로드의 `giaddr(Gateway IP Address)`에 **Relay Agent의 Downlink IP**를 기록함.
  - 서버의 유니캐스트 응답(Offer, ACK)을 받아 단말 측 서브넷으로 브로드캐스트(또는 유니캐스트) 전달함.
- **DHCP Proxy Agent (p.43~47)**:
  - **Proxy Server**: 클라이언트와 서버 사이에서 대리·중계 및 캐싱을 수행하는 서버.
  - **Relay vs Proxy 차이점**:
    | 구분 | DHCP Relay Agent | DHCP Proxy Agent |
    |---|---|---|
    | 동작 범위 | **IP 주소 할당 절차**에서만 중간 중계 | **IP 할당 + 임대기간 연장(Renewal) + 주소 반납(Release)** 전 절차에 개입 |
    | 역할 | 단순 패킷 중계(브로드캐스트 ↔ 유니캐스트) | 단말 쪽에는 DHCP 서버 역할, 실제 DHCP 서버 쪽에는 DHCP 클라이언트 역할 수행 (`DHCP Server ID`를 Proxy IP로 변경) |

## 네트워크 계층 개요 및 IPv4 데이터그램 (Ch.4 p.4-1~4-7)
- **인터넷 네트워크 계층 구성 요소 (p.4-3)**:
  - **라우팅 프로토콜(Routing Protocols)**: 경로 선택(RIP, OSPF, BGP) → **포워딩 테이블(Forwarding Table)** 생성.
  - **IP 프로토콜**: 주소 체계, 데이터그램 포맷, 패킷 처리 규칙.
  - **ICMP 프로토콜**: 오류 보고 및 라우터 시그널링.
- **IPv4 데이터그램 헤더 주요 필드 (p.4-4~4-5)** (기본 20바이트, TCP 20B + IP 20B = 40B 오버헤드):
  - `Ver`: IP 버전(4) / `Head. Len`: 헤더 길이 / `Type of Service`: 데이터 유형 / `Total Length`: 전체 데이터그램 길이(바이트).
  - `Identification`, `Flags`, `Fragment Offset`: 단편화 및 재조합 제어.
  - `TTL(Time To Live)`: 남은 최대 홉 수(라우터 통과 시마다 1 감소).
  - `Protocol`: 페이로드를 전달할 상위 계층 프로토콜 식별 (`1`: ICMP, `2`: IGMP, `6`: TCP, `17`: UDP, `89`: OSPF).
  - `Header Checksum`: 헤더 오류 검출 / `Source IP`, `Destination IP`: 32비트 주소 / `Options`: 타임스탬프, 경로 기록 등.
- **MTU와 TCP MSS / UDP Payload (p.4-6~4-7)**:
  - **TCP MSS**: 링크의 **MTU(Maximum Transmission Unit)** 영향을 받음. 이더넷(MTU 1500B) 기준 $\text{MSS} = 1500 - (20\text{B IP} + 20\text{B TCP}) = 1460\text{B}$.
  - **UDP Payload**: 이론상 최대 $65,535 - 8 = 65,527\text{B}$이나, 실제 전송 시 IP 단편화를 피하기 위해 이더넷 기준 $1500 - (20\text{B IP} + 8\text{B UDP}) = 1472\text{B}$ 이하 권장.
  - **UDP 단편화 비추천 이유**: 조각 1개만 손실되어도 전체 UDP 데이터그램 폐기(손실 취약성), 재조합 비용 증가(성능 저하), 일부 방화벽/라우터의 단편화 패킷 차단.

## IP 단편화(Fragmentation)와 재조합(Reassembly) (Ch.4 p.4-8~4-11)
- **원리**: 링크마다 MTU가 다르므로 큰 IP 데이터그램은 네트워크 내부 라우터에서 여러 개의 작은 데이터그램으로 분할되며, **재조합은 오직 최종 목적지(Final Destination)에서만 수행**함.
- **관련 헤더 필드 (p.4-9)**:
  - **Identification (16 bits)**: 같은 원본 데이터그램에서 나온 조각들을 식별.
  - **Flags (3 bits)**:
    - `X`: 예약 비트(항상 `0`).
    - `DF(Don't Fragment)`: `0`이면 필요시 단편화, `1`이면 단편화 금지(단편화 필요 시 패킷 폐기).
    - `MF(More Fragment)`: `1`이면 뒤에 추가 조각 존재, `0`이면 마지막 조각.
  - **Fragment Offset (13 bits)**: 원본 데이터 내 해당 조각의 시작 위치 (**8바이트 단위**로 표기).

## IPv6 및 전환 기술 (Ch.4 p.4-12~4-21)
### IPv6 도입 동기 및 IPv4 대비 주요 변경점 (p.4-13~4-17)
- **동기**: 32비트 주소 공간 고갈, 헤더 단순화를 통한 빠른 처리·포워딩, QoS 지원.
- **IPv4 대비 주요 변경점**:
  | 항목 | IPv4 | IPv6 |
  |---|---|---|
  | 주소 길이 | 32비트 (4바이트) | **128비트 (16바이트)** |
  | 헤더 크기 | 가변 (20~60바이트) | **고정 40바이트** (64비트 정렬) |
  | 단편화 | 중간 라우터에서 허용 | **라우터 단편화 불가** (송신 호스트에서만 처리) |
  | 헤더 체크섬 | 존재 | **완전 제거** (각 홉 처리 시간 단축) |
  | 옵션 처리 | 기본 헤더 내 포함 | 기본 헤더 외부의 **확장 헤더(Extension Header)**로 데이지 체인 연결 (`Next Header`로 지시) |
  | 브로드캐스트 | 지원 | **제거** (멀티캐스트로 대체) |
  | 보안 | 선택 | **IPsec 의무화** (인증 및 프라이버시) |
  | ICMP | ICMPv4 | **ICMPv6** ("Packet Too Big" 등 메시지 추가, 멀티캐스트 그룹 관리) |

- **IPv6 기본 헤더 필드 (p.4-15)**: `Ver`, `Priority`(흐름 내 우선순위), `Flow Label`(동일 흐름 식별), `Payload Len`, `Next Header`(상위 프로토콜 또는 확장 헤더 지시), `Hop Limit`(IPv4의 TTL 역할), `Source Address`(128bit), `Destination Address`(128bit).

### IPv4 → IPv6 전환: 터널링 (Tunneling) (p.4-18~4-21)
- **배경**: 모든 라우터를 동시에 IPv6로 업그레이드할 수 없음(No "flag days").
- **터널링 원리**: IPv6 라우터들 사이에 IPv4 라우터 구간이 있을 때, **IPv6 데이터그램 전체를 IPv4 데이터그램의 페이로드(Payload)로 캡슐화**하여 IPv4 망을 통과시킴.
- **동작 예 (A→B→C→D→E→F, C·D만 IPv4 라우터)**:
  1. `A → B`: 일반 IPv6 패킷 전송 (`src: A`, `dest: F`).
  2. `B → C → D → E`: B가 IPv6 패킷을 IPv4 헤더(`src: B`, `dest: E`)로 감싸서 IPv4 터널을 통해 전송.
  3. `E → F`: E가 IPv4 헤더를 제거(역캡슐화)하고 원래 IPv6 패킷을 F로 전달.

## 시험 포인트
> [!tip] 시험
> - **NAT 3가지 유형 구분**: 정적(1:1 고정, 외부→내부 서버 접속), 동적(1:1 풀 동적 할당), PAT/오버로딩(1:N, IP+포트 번호 변환).
> - **DHCP Request가 브로드캐스트인 이유**: 선택되지 않은 다른 DHCP 서버들에게 제안했던 IP 할당을 유보(취소)하도록 알리기 위함.
> - **DHCP Relay vs Proxy**: Relay는 **할당 절차**에서만 중계(`giaddr`에 Downlink IP 기록), Proxy는 **할당·연장·반납** 전 절차에서 서버/클라이언트 역할 수행.
> - **IP 단편화 계산**: `Fragment Offset`은 **8바이트 단위**이며, 각 조각의 데이터 크기는 반드시 8의 배수여야 함. 마지막 조각만 `MF=0`, 나머지는 `MF=1`. 재조합은 **최종 목적지**에서만 수행.
> - **IPv6 변경점**: 40B 고정 헤더, 체크섬 제거, 라우터 단편화 불가, 브로드캐스트 제거(멀티캐스트 대체), 확장 헤더(`Next Header`).

> [!warning] 주의
> - **IPv4 단편화 시 길이 계산**: MTU 1500B에서 IP 헤더 20B를 뺀 1480B가 8의 배수이므로 데이터 1480B씩 분할됨. 만약 MTU가 1500B가 아니라 8의 배수가 아닌 값이라면, `(MTU - 20)` 이하의 **가장 큰 8의 배수**로 데이터 크기를 맞춰야 함.
> - **IPv4 Protocol 번호**: `1`(ICMP), `6`(TCP), `17`(UDP), `89`(OSPF) 암기 필요.

## 관련 노트
- 상위 목차: [[컴퓨터네트워크 MOC]]
- 이전 장(전송 계층·체크섬): [[네트_05_Chapter3_Transport_Layer]], [[네트_06_Checksum]]
- 계층 구조 및 데이터 흐름: [[네트_01_네트워크_모델]], [[네트_02_데이터_흐름]]
