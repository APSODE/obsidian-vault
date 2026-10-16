---
title: Chapter 3 Transport Layer
subject: 컴퓨터네트워크
order: 5
tags:
  - 컴퓨터네트워크
  - 전송계층
  - TCP
  - UDP
  - 혼잡제어
aliases:
  - Chapter 3
  - 전송 계층
  - TCP
  - UDP
source: 05_Chapter3_Transport_Layer.md
---

# Chapter 3 Transport Layer

상위: [[컴퓨터네트워크 MOC]] | 이전: [[네트_04_Chapter2_Application_Layer]] | 다음: [[네트_06_Checksum]]

## 전송 계층 서비스
- **서로 다른 호스트의 응용 프로세스 간 논리적 통신** 제공. 전송 프로토콜은 end system에서 실행
  - 송신: 메시지를 segment로 나눠 네트워크 계층에 전달 / 수신: segment를 재조립해 응용 계층에 전달
- 네트워크 계층 = 호스트 간 논리 통신, 전송 계층 = **프로세스 간** 논리 통신
- 비유: 집=호스트, 아이들=프로세스, 편지=메시지, Ann과 Bill=전송 프로토콜, 우편 서비스=네트워크 계층
- TCP: 신뢰성, 순서 보장, 혼잡 제어, 흐름 제어, 연결 설정
- UDP: 비신뢰, 비순서, best-effort IP의 "군더더기 없는" 확장
- 제공 불가: **지연 보장, 대역폭 보장**

## 다중화 / 역다중화
- **Multiplexing (송신)**: 여러 소켓의 데이터를 받아 transport 헤더(포트)를 붙여 네트워크 계층에 전달
- **Demultiplexing (수신)**: 헤더 정보(포트)를 보고 올바른 소켓/프로세스에 전달
- TCP/UDP 세그먼트 헤더에는 source port #, dest port #가 있음

| | UDP (connectionless) | TCP (connection-oriented) |
|---|---|---|
| 소켓 식별 | **목적지 포트 번호 (2-tuple)** — 같은 dest port면 출발 IP/포트가 달라도 같은 소켓 | **4-tuple**: 출발 IP, 출발 포트, 목적 IP, 목적 포트 |
| 서버 | | 클라이언트마다 별도 소켓, non-persistent HTTP는 요청마다 소켓 |

## UDP [RFC 768]
- "no frills", best-effort. 세그먼트가 **손실**되거나 **순서가 바뀌어** 전달될 수 있음
- **connectionless**: handshaking 없음, 각 세그먼트를 독립 처리
- 용도: 스트리밍 멀티미디어(손실 허용, 속도 민감), **DNS**, SNMP
- UDP 위에서 신뢰성이 필요하면 **응용 계층에서** 추가
- 헤더: source port, dest port, **length**(헤더 포함 바이트), **checksum**
- UDP를 쓰는 이유: 연결 설정 지연 없음, 단순(연결 상태 없음), **작은 헤더**, **혼잡 제어 없음**(원하는 속도로 전송)
- **UDP checksum**: 헤더 포함 세그먼트 내용을 16비트 정수 열로 보고 **1의 보수 합**. 수신자가 다시 계산해 비교 → 오류 검출 (검출 못 한 오류가 있을 수 있음)
- 캐리가 최상위 비트에서 나오면 결과의 하위 비트에 더함 (wraparound) → [[네트_06_Checksum]]

## 신뢰적 데이터 전송 원리 (rdt)
| 버전 | 채널 가정 | 추가 메커니즘 |
|---|---|---|
| rdt1.0 | 완전 신뢰 채널 | 없음 |
| rdt2.0 | **비트 오류** | 오류 검출(checksum), **ACK/NAK** 피드백, NAK 시 재전송. **치명적 결함: ACK/NAK이 손상되면?** |
| rdt2.1 | ACK/NAK 손상 | **순서 번호**, 수신자는 중복 패킷 폐기, 손상 시 현재 패킷 재전송 |
| rdt2.2 | **NAK-free** | NAK 대신 마지막으로 잘 받은 패킷의 ACK(번호 명시). **중복 ACK = NAK과 동일하게 재전송** |
| rdt3.0 | **오류 + 손실** | **카운트다운 타이머**, 합리적 시간 대기 후 재전송. 지연된 경우 중복이 되지만 순서 번호로 처리 |

- 시나리오: 정상, 패킷 손실(타임아웃 → 재전송), **ACK 손실**, **premature timeout(조기 타임아웃)/지연된 ACK**
- rdt3.0은 **stop-and-wait**: 정확하지만 **성능이 매우 나쁨**
  - 예: 1 Gbps, 8000비트 패킷 → $D_{trans}$ = L/R = 8μs. RTT 30ms면 처리율은 33kB/sec 수준
  - 송신자 이용률 $U_{sender}$ = (L/R) / (RTT + L/R)

### 파이프라이닝 (pipelining)
- 응답 전의 여러 패킷("in-flight")을 허용 → 순서 번호 범위 확대, 송/수신자 버퍼링 필요
- 3개 파이프라이닝 → 이용률 **3배**
- 두 가지 형태: **Go-Back-N**, **Selective Repeat**

### GBN vs SR vs Stop-and-Wait
| | Stop & Wait | **GBN** | **SR** |
|---|---|---|---|
| ACK | 개별 | **누적** (순서적으로 잘 받은 마지막 번호) | **개별** |
| 타이머 | 1개 (현재 전송 데이터) | 1개 (ACK 못 받은 **가장 오래된** 데이터) | **N개** (ACK 못 받은 각 데이터) |
| 타임아웃 시 재전송 | 타이머가 설정된 데이터 | 타이머가 설정된 데이터 **및 이후 전송된 모든 데이터** | 타이머가 설정된 데이터만 |
| 수신 버퍼 | 없음 | **없음** (순서 어긋난 데이터는 폐기) | **있음** |

- **GBN 송신자**: window N 이내 연속 unACKed 허용. `ACK(n)`는 n까지 모두 ACK(cumulative). 중복 ACK은 무시. 타임아웃(n)이면 n 및 window 내 더 높은 번호 모두 재전송
- **GBN 수신자**: 순서대로 받은 가장 높은 번호에 대해 항상 ACK. out-of-order는 폐기하고 **마지막 in-order ACK을 재전송**. `expectedseqnum`만 기억
- **SR 수신자**: 각 패킷을 개별 ACK, 순서가 어긋나면 **버퍼링**, in-order가 되면 버퍼된 것까지 상위로 전달하고 window 이동
- SR 딜레마: 시퀀스 번호 크기와 window 크기 관계. 같은 window일 때 **seq # 크기 ≥ 2 × window 크기**. 서로 다른 크기일 때 **seq # 크기 ≥ SN + RN** (SN 송신 window, RN 수신 window)

## TCP 개요 [RFC 793 등]
- **full duplex**(양방향), **MSS**(maximum segment size)
- **connection-oriented**(handshaking), **flow controlled**, **point-to-point**(송신자 1, 수신자 1), **reliable in-order byte stream**(메시지 경계 없음), **pipelined**(혼잡/흐름 제어가 window 크기 설정)

### 세그먼트 구조
- source/dest port, **sequence number**, **acknowledgement number**, head len, 플래그(**URG, ACK, PSH, RST, SYN, FIN**), **receive window**, urg pointer, checksum(UDP와 같은 인터넷 checksum), options
- URG, PSH는 일반적으로 사용하지 않음. RST/SYN/FIN은 연결 설정·해제 명령
- sequence number는 **바이트** 단위(세그먼트 단위가 아님)

### seq / ACK
- **sequence number**: 세그먼트 데이터의 **첫 번째 바이트의 바이트 스트림 번호**
- **ACK number**: 상대로부터 **기대하는 다음 바이트**의 seq # (**누적 ACK**)
- 순서 어긋난 세그먼트 처리는 TCP 규격에 없음(구현자에게 맡김)
- 초기 seq #는 **임의 값** (무조건 0이나 1부터가 아님)
- 예) seq=1000(100B), 1100(200B), 1300(100B) 수신 → **ACK=1400**
- 예) telnet: Seq=42, ACK=79, data='C' → Seq=79, ACK=43, data='C' → Seq=43, ACK=80

### RTT와 타임아웃
- 타임아웃은 RTT보다 길어야 하나 RTT는 변동. 너무 짧으면 **불필요한 재전송**, 너무 길면 **손실에 늦게 반응**
- **SampleRTT**: 세그먼트 전송~ACK 수신 시간. **재전송된 세그먼트는 무시**
- **Karn's Algorithm**: 재전송 세그먼트의 ACK는 원본/재전송 중 어느 것의 ACK인지 모호 → 재전송 세그먼트에 대해서는 RTT를 갱신하지 않고, 재전송이 아닌 세그먼트의 ACK를 받은 후에 측정 재개

$$EstimatedRTT = (1-\alpha) \cdot EstimatedRTT + \alpha \cdot SampleRTT \quad (\alpha = 0.125)$$
$$DevRTT = (1-\beta) \cdot DevRTT + \beta \cdot |SampleRTT - EstimatedRTT| \quad (\beta = 0.25)$$
$$TimeoutInterval = EstimatedRTT + 4 \cdot DevRTT$$

- 지수 가중 이동 평균(EWMA): 과거 샘플의 영향이 지수적으로 감소
- 초기값(RFC 2988): EstimatedRTT = SampleRTT, DevRTT = SampleRTT/2
- **RTO** = TimeoutInterval

### TCP 신뢰적 전송
- IP의 비신뢰 서비스 위에서 rdt 구현: **pipelined segments, cumulative ACK, single retransmission timer** (가장 오래된 unACKed 세그먼트용)
- 재전송 트리거: **타임아웃**, **중복 ACK**
- 송신자 이벤트
  - 앱 데이터: seq #로 세그먼트 생성, 타이머 시작(미동작 시)
  - timeout: 타임아웃 세그먼트(가장 작은 seq # 미ACK 세그먼트) 재전송, 타이머 재시작
  - ACK(y): `y > SendBase`이면 `SendBase = y`, 미ACK 세그먼트가 남아 있으면 타이머 시작
  - SendBase-1: 마지막으로 누적 ACK된 바이트

### ACK 생성 규칙 (수신자)
| 이벤트 | 동작 |
|---|---|
| 기대 seq #의 in-order 세그먼트, 이전 데이터 모두 ACK 완료 | **delayed ACK**: 최대 500ms 대기, 다음 세그먼트가 없으면 ACK |
| in-order 세그먼트, 다른 세그먼트 ACK 대기 중 | 즉시 하나의 **누적 ACK**로 둘 다 ACK |
| 기대보다 높은 seq # (gap 감지) | 즉시 **중복 ACK** (다음 기대 바이트 번호) |
| gap을 (부분적으로) 메우는 세그먼트 | gap의 하단에서 시작하면 즉시 ACK |

- Delayed ACK: `TcpAckFrequency`가 n이면 n번째마다 ACK. 대부분 OS 기본값 **2**(두 번째마다). 타임아웃은 표준 500ms, Windows 200ms

### Fast Retransmit
- 타임아웃이 길어서 손실 재전송이 늦음 → **중복 ACK**으로 손실 감지
- 같은 데이터에 대한 **ACK 3개(triple duplicate ACKs)**를 받으면 가장 작은 seq #의 미ACK 세그먼트를 타임아웃을 기다리지 않고 재전송

### 흐름 제어 (Flow control)
- 수신자가 송신자를 제어: 송신자가 수신자 버퍼를 넘치게 하지 않도록
- 수신자가 TCP 헤더의 **rwnd**(free buffer space)로 광고. 송신자는 in-flight 데이터를 rwnd 이하로 제한
- RcvBuffer 기본값은 보통 4096바이트, 많은 OS가 자동 조정
- 송신 window = **min(RWND, CWND)**
- **Persistence timer**: rwnd가 0 등으로 막혔을 때 주기적으로 1바이트 데이터를 보내 window 확인

### 연결 관리
- 데이터 교환 전 **handshake**로 연결 의사 합의, 연결 파라미터(seq #, rcvBuffer 크기) 합의
- **2-way handshake는 항상 동작하지 않음**: 가변 지연, 재전송된 메시지, 메시지 순서 뒤바뀜 → half open connection, 중복 데이터 수락 등

#### 3-way handshake
1. 클라이언트 → 서버: **SYN** (SYNbit=1, seq=x, 데이터 없음)
2. 서버 → 클라이언트: **SYNACK** (SYNbit=1, seq=y, ACKbit=1, **ACKnum=x+1**), 서버가 버퍼 할당
3. 클라이언트 → 서버: **ACK** (ACKnum=**y+1**), 데이터를 실을 수 있음
- 상태: 클라이언트 SYNSENT → ESTAB / 서버 LISTEN → SYN RCVD → ESTAB

#### 연결 종료 (4 steps)
1. 클라이언트 **FIN**
2. 서버 **ACK** (이후 자신의 FIN을 보냄)
3. 클라이언트 FIN에 ACK, **TIMED_WAIT**
4. 서버 ACK 수신 → 종료
- 클라이언트 상태: FIN_WAIT_1 → FIN_WAIT_2 → TIMED_WAIT → CLOSED / 서버: CLOSE_WAIT → LAST_ACK → CLOSED
- TIMED_WAIT: **2 × MSL** 동안 대기

> [!important] seq 번호 소비 규칙
> - **SYN**: 데이터를 못 싣지만 **seq 1 소비**
> - **SYN+ACK**: 데이터를 못 싣지만 seq 1 소비
> - **ACK**(데이터 없음): seq 소비 **안 함**
> - **FIN**(데이터 없음): seq 1 소비. FIN+ACK도 동일

- RST: 연결 거부(Denying) / 중단(Aborting)
- Windows에서 확인: `netstat -a -n` (`-p tcp`, `-p udp`)

### TCP 타이머 4종
| 타이머 | 설명 |
|---|---|
| **재전송(Retransmission)** | 세그먼트 전송마다 동작, 시간 내 ACK 없으면 재전송. RTO는 RTT 측정으로 계산 |
| **영속(Persistence)** | 윈도우 크기 결정. window 내 모든 데이터를 전송하고 ACK가 없으면 추가 전송 불가 → 주기적으로 1바이트 전송 |
| **시간대기(Time-Waited)** | FIN 이후 일정 시간 연결 유지. 이전 연결의 지연/중복 패킷을 폐기. 값 = 2 × MSL(MSL: Maximum Segment Lifetime, 보통 2분) |
| **연결유지(Keep-alive)** | 7200초(2시간) 통신 없으면 확인. 이후 Probe를 **75초 간격으로 9번** 송신. 응답이 한 번이라도 오면 유지, 모두 없으면 종료 |

## 혼잡 제어 원리
- **혼잡(congestion)**: "너무 많은 소스가 너무 많은 데이터를 너무 빨리 보내서 네트워크가 감당하지 못함". **흐름 제어와 다름**
- 증상: 패킷 손실(라우터 버퍼 오버플로우), 긴 지연(큐잉)

### 혼잡의 원인과 비용
| 시나리오 | 내용 |
|---|---|
| 1 | 송신자 2, 라우터 1, **무한 버퍼**. 연결당 최대 처리율 **R/2**. 도착률이 용량에 접근하면 **지연이 매우 커짐** |
| 2 | **유한 버퍼** + 재전송. 비용: 주어진 goodput에 **더 많은 작업(재전송)**, 불필요한 재전송으로 링크가 **중복 패킷 복사본**을 운반 → goodput 감소 |
| 3 | 송신자 4, 다중 홉. 패킷이 drop되면 그 패킷에 쓰인 **상류 전송 용량이 낭비**됨 |

## TCP 혼잡 제어
- 혼잡 감지: **loss event = timeout 또는 3 duplicate ACKs**
- 세 메커니즘: **AIMD**, **slow start**, timeout 후 보수적 동작
- **cwnd**: 혼잡 윈도우. 송신 제한 `LastByteSent - LastByteAcked < cwnd`, 전송률 ≈ cwnd / RTT bytes/sec

### AIMD
- **Additive Increase**: 손실이 감지될 때까지 RTT마다 cwnd를 **1 MSS씩** 증가
- **Multiplicative Decrease**: 손실 후 cwnd를 **절반**으로 감소
- 톱니(saw tooth) 모양: 대역폭을 탐색(probing)

### Slow Start
- 연결 시작 시 cwnd = **1 MSS**, **RTT마다 2배**(ACK 하나당 cwnd += MSS) → 초기에는 느리지만 지수적으로 증가

### 손실 반응
| 손실 유형 | TCP RENO | TCP Tahoe |
|---|---|---|
| **3 duplicate ACKs** | `ssthresh = cwnd/2`, `cwnd = cwnd/2`(= ssthresh) → **선형 증가(CA)** | cwnd = 1 |
| **Timeout** | `ssthresh = cwnd/2`, **`cwnd = 1 MSS`** → slow start | cwnd = 1 |

- 중복 ACK은 네트워크가 일부 세그먼트를 전달할 능력이 있음을 의미 → 더 약한 반응
- **ssthresh**: 손실 직전 cwnd의 1/2. cwnd ≥ ssthresh이면 **Congestion Avoidance**(선형)로 전환

### Congestion Avoidance
- ACK마다 `cwnd = cwnd + MSS × (MSS / cwnd)` → RTT마다 **cwnd + MSS** (선형 증가)
- 현재 cwnd에서 보낼 수 있는 패킷 수 N = cwnd / MSS, ACK당 증가량 = MSS / N

### 상태 요약
| 상태 | 이벤트 | 동작 |
|---|---|---|
| Slow Start | 새 ACK | `cwnd += MSS`, `cwnd > ssthresh`면 CA로 |
| Congestion Avoidance | 새 ACK | `cwnd += MSS×(MSS/cwnd)` |
| SS 또는 CA | **triple dup ACK** | `ssthresh = cwnd/2`, `cwnd = ssthresh`, CA 상태 (fast recovery) |
| SS 또는 CA | **timeout** | `ssthresh = cwnd/2`, `cwnd = 1 MSS`, **Slow Start** 상태 |
| SS 또는 CA | duplicate ACK | 중복 ACK 카운트 증가, cwnd/ssthresh 변화 없음 |

- 초기값: cwnd = 1 MSS, ssthresh = 64 KB

### TCP 처리율
- 평균 window = 3/4 W → **평균 처리율 = (3/4) × W / RTT** bytes/sec (W: 손실이 발생하는 window 크기)
- 긴 fat pipe: 1500바이트 세그먼트, RTT 100ms, 10Gbps → W = 83,333 세그먼트, 필요한 손실률 L = 2×10⁻¹⁰
- 처리율 = 1.22 × MSS / (RTT × √L) [Mathis]

### 공정성 (Fairness)
- 목표: K개 TCP 세션이 병목 링크 R을 공유하면 각각 **R/K**
- TCP가 공정한 이유: AIMD(덧셈 증가 + 절반 감소)로 두 세션이 **같은 대역폭 점유 쪽으로 수렴**
- UDP: 멀티미디어 앱은 혼잡 제어로 속도가 제한되는 것을 원치 않아 UDP 사용 → TCP와 공정하지 않을 수 있음
- **병렬 TCP 연결**: 연결 9개가 있는 링크에서 새 앱이 1개 연결이면 R/10, 11개 연결이면 R/2
- **ECN** (Explicit Congestion Notification): IP 헤더의 두 비트(ToS)를 라우터가 표시 → 수신자가 ACK의 **ECE 비트**를 설정해 송신자에게 통지 (네트워크 보조 혼잡 제어)

## 연결
- 이전: [[네트_04_Chapter2_Application_Layer]]
- checksum 계산: [[네트_06_Checksum]]
- 헤더·포트: [[네트_02_데이터_흐름]]
- 프로세스·스레드 개념(포트로 구분되는 통신 주체): [[운영_03_프로세스_및_스레드]]
