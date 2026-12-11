---
title: Chapter 3 Transport Layer
subject: 컴퓨터네트워크
order: 5
tags: [컴퓨터네트워크, 전송계층, TCP]
aliases: [Chapter 3, 전송 계층, TCP, UDP, 혼잡 제어]
source: Chapter 3 Transport Layer PPT (139장) — 05_Chapter3_Transport_Layer.md
---
	
# Chapter 3 Transport Layer

상위: [[컴퓨터네트워크 MOC]] | 이전: [[네트_04_Chapter2_Application_Layer]] | 다음: [[네트_06_Checksum]]

## 한눈에 보기
- 전송 계층 = **프로세스 간** 논리적 통신 (네트워크 계층 = 호스트 간)
- **다중화/역다중화**: UDP 소켓 = 목적지 (IP, port) / TCP 소켓 = **4-tuple**
- **UDP**: no frills, best effort, 비연결, 헤더 8바이트(포트·length·checksum)
- **rdt**: 1.0 → 2.0(ACK/NAK) → 2.1(seq #) → 2.2(NAK-free) → 3.0(timer) → 파이프라인 **GBN / SR**
- **TCP**: 연결형, 신뢰성, 바이트 스트림, 누적 ACK, 타이머 1개, **fast retransmit(3 dup ACK)**, 흐름 제어(**rwnd**), **3-way handshake**, FIN 4단계
- **혼잡 제어**: AIMD, slow start, ssthresh, Tahoe/Reno, 공정성, ECN

## 3.1 전송 계층 서비스 (s.4~6)
- 서로 다른 호스트의 **응용 프로세스 간 논리적 통신** 제공, **end system에서만** 동작
  - 송신: 메시지 → **segment** 분할 → 네트워크 계층 / 수신: segment 재조립 → 응용
- **네트워크 계층 = 호스트 간**, **전송 계층 = 프로세스 간** 논리적 통신

> [!example] 집 비유 (s.5): Ann 집 아이 12명 ↔ Bill 집 아이 12명 편지
> 호스트 = 집, 프로세스 = 아이, 메시지 = 봉투 속 편지, **전송 프로토콜 = Ann·Bill**(집 안 형제에게 분배), **네트워크 프로토콜 = 우편 서비스**

- TCP: 신뢰·순서 보장, 혼잡·흐름 제어, 연결 설정 / UDP: 비신뢰·순서 없음, best-effort IP의 단순 확장
- 둘 다 제공 안 함: **지연 보장, 대역폭 보장**

## 3.2 다중화·역다중화 (s.8~15)
- **Multiplexing(송신)**: 여러 소켓(포트로 구분)의 데이터에 헤더 붙여 네트워크 계층으로
- **Demultiplexing(수신)**: 헤더 제거, 포트 확인 → 해당 소켓 → 프로세스
- 호스트는 **IP 주소 + 포트 번호**로 소켓 결정 (세그먼트 헤더에 출발지·목적지 포트, 32비트 행)

| | 비연결(UDP) | 연결형(TCP) |
|---|---|---|
| 소켓 식별 | **목적지 IP + 목적지 포트** | **4-tuple**: 출발지 IP·포트, 목적지 IP·포트 |
| 결과 | 출발지가 달라도 목적지 포트 같으면 **같은 소켓** | 4값 모두 사용 → 클라이언트마다 **다른 소켓** |
| 예 | `new DatagramSocket(12534)` | 웹 서버는 클라이언트별 소켓, non-persistent HTTP는 요청마다 소켓 |

> [!example] 연결형 demux (s.14): 서버 B:80으로 오는 세그먼트 3개
> (A,9157→B,80), (C,5775→B,80), (C,9157→B,80) → **모두 다른 소켓**으로 (threaded server면 스레드별)

## 3.3 UDP [RFC 768] (s.17~20)
- "no frills, bare bones", **best effort**: 손실·순서 뒤바뀜 가능
- **비연결**: handshaking 없음, 세그먼트마다 독립 처리
- 용도: 스트리밍 멀티미디어(손실 허용·속도 민감), **DNS**, SNMP. 신뢰성이 필요하면 **응용 계층**에서 추가
- 헤더: 출발지 포트, 목적지 포트, **length**(헤더 포함 바이트 수), **checksum**
- 존재 이유: 연결 설정 없음(지연 ↓), 연결 상태 없음(단순), **작은 헤더**, **혼잡 제어 없음**(원하는 만큼 빠르게 전송)
- **checksum**: 세그먼트를 16비트 정수열로 보고 **1의 보수 합** → 보수. 수신자는 다시 계산해 비교(같아도 오류 가능성 있음)

> [!example] 인터넷 체크섬 (s.20, 교재 예)
> `1110011001100110 + 1101010101010101` = `1 1011101110111011` → 최상위 carry를 더함(**wraparound**) → sum `1011101110111100` → 보수 → checksum **`0100010001000011`**
> 상세 절차: [[네트_06_Checksum]]

## 3.4 신뢰적 데이터 전송 원리 (s.22~53)
- 응용·전송·링크 계층 모두 중요, **채널 특성이 rdt 복잡도를 결정**
- 인터페이스: `rdt_send()`(위에서 호출) → `udt_send()`(비신뢰 채널로) / `rdt_rcv()`(도착) → `deliver_data()`(위로)

| 버전 | 채널 가정 | 추가 메커니즘 |
|---|---|---|
| rdt1.0 | 완전 신뢰(비트 오류·손실 없음) | 그냥 보냄 |
| rdt2.0 | **비트 오류** | checksum, **ACK/NAK** 피드백, NAK이면 재전송 (stop and wait) |
| rdt2.1 | ACK/NAK 자체가 깨짐 | 깨지면 재전송 + **순서 번호(seq #)**로 중복 폐기 |
| rdt2.2 | 〃 | **NAK 없음**: 마지막 정상 수신 패킷의 ACK(seq 포함) 전송, **중복 ACK = NAK** |
| rdt3.0 | 오류 + **손실** | **카운트다운 타이머**: 적당히 기다려 ACK 없으면 재전송, 지연된 중복은 seq #로 처리 |

- rdt2.0의 치명적 결함: ACK/NAK가 깨지면 송신자가 수신 측 상황을 모름 → 그냥 재전송하면 중복
- rdt3.0 시나리오: (a) 손실 없음 (b) 패킷 손실 → timeout 재전송 (c) **ACK 손실** → 재전송, 수신자는 중복 감지 (d) **premature timeout** → 중복 전송·중복 ACK

### rdt3.0 성능 (stop-and-wait, s.34~35)
- 1Gbps, 전파 15ms(RTT 30ms), 8000bit 패킷 → **D_trans = L/R = 8μs**
- $U_{sender} = \dfrac{L/R}{RTT + L/R} = \dfrac{0.008}{30.008} \approx 0.00027$ → 30ms마다 1KB = **33kB/s**
- 프로토콜이 물리 자원 사용을 제한함

### 파이프라인 (s.36~37)
- 확인 안 된 패킷 여러 개를 **"in-flight"**로 허용 → seq 범위 증가, 송·수신 버퍼링
- 3개 파이프라인 → 이용률 **3배**
- 두 형태: **Go-Back-N**, **Selective Repeat**

### GBN vs SR (s.38~53)
| 항목 | Stop & Wait | **GBN** | **SR** |
|---|---|---|---|
| ACK | 개별(현재 데이터 번호) | **누적**(순서대로 잘 받은 마지막 번호) | **개별** |
| 타이머 | 1개 | **1개**(가장 오래된 미확인 패킷) | **N개**(미확인 패킷마다) |
| 타임아웃 재전송 | 해당 데이터 | 해당 데이터 **및 이후 전송된 전부** | **해당 데이터만** |
| 수신 버퍼 | 없음 | **없음**(순서 어긋나면 폐기, 마지막 순서 ACK 재전송) | **있음** |
| 송신 변수 | | SendBase, NextSeqNum, WindowSize, 중복 ACK 무시 | SendBase, NextSeqNum, WindowSize |
| 수신 변수 | | ExpectedSeqNum | RecvBase, WindowSize |

> [!example] GBN in action (s.42, N=4)
> pkt0~3 전송, **pkt2 손실** → 수신자 pkt3·4·5 **폐기**하고 ack1 재전송 → 송신자 중복 ack1 무시 → **pkt2 timeout → pkt2,3,4,5 전부 재전송**

> [!example] SR in action (s.48, N=4)
> pkt2 손실 → 수신자 pkt3·4·5 **버퍼링**하고 ack3·4·5 개별 전송 → **pkt2 timeout → pkt2만 재전송** → 수신자 pkt2~5 한꺼번에 전달, ack2

- SR 수신자: [rcvbase, rcvbase+N−1] → ACK(n), 순서 어긋나면 버퍼 / [rcvbase−N, rcvbase−1] → ACK(n) 재전송 / 그 외 무시
- **SR 딜레마** (s.50~52): seq # 0~3, 윈도우 3 → 수신자는 재전송된 pkt0와 새 pkt0을 구분 못 함 → 중복을 새 데이터로 수락
  - 조건: **seq # 개수 ≥ SN + RN** (송신 윈도우 + 수신 윈도우)

## 3.5 TCP (s.55~105)
### 개요 [RFC 793 등]
- **point-to-point**(1:1), **신뢰·순서 보장 바이트 스트림**(메시지 경계 없음), **pipelined**(혼잡·흐름 제어가 윈도우 결정)
- **full duplex**(한 연결에서 양방향), **MSS**(maximum segment size), **연결 지향**(handshaking으로 상태 초기화), **흐름 제어**

### 세그먼트 구조 (s.56)
| 필드 | 내용 |
|---|---|
| 출발지·목적지 포트 | 16비트씩 |
| **sequence number** | **바이트 단위**로 셈(세그먼트 단위 아님) |
| **acknowledgement number** | 다음에 기대하는 바이트 |
| head len, not used | 헤더 길이 |
| 플래그 | **URG**(긴급, 거의 안 씀), **ACK**(ACK # 유효), **PSH**(즉시 push, 거의 안 씀), **RST·SYN·FIN**(연결 설정·해제) |
| **receive window** | 수신자가 받을 수 있는 바이트 수(흐름 제어) |
| checksum | 인터넷 체크섬(UDP와 같음) |
| Urg data pointer, options | |

### 순서 번호와 ACK (s.58~61)
- **seq #** = 세그먼트 데이터 **첫 바이트의 번호**, 초기값은 **랜덤**(0·1부터 시작 아님)
- **ACK #** = 상대에게서 **다음에 기대하는 바이트 번호**, **누적 ACK**
- 순서 어긋난 세그먼트 처리는 **TCP 명세에 없음**(구현자 재량)

> [!example] 예제 (s.59~61)
> - SEND 200·100·150 byte, 그림의 seq = **300, 500, 650** → 다음 seq = 이전 seq + 이전 데이터 길이 (300+200 = 500, 500+150 = 650이면 두 번째가 150B인 셈 — 텍스트 추출 순서가 그림과 다를 수 있으니 원본 그림 확인)
> - seq 1000(100B), 1100(200B), 1300(100B) 수신 → **ACK = 1400**
> - telnet: A `Seq=42, ACK=79, 'C'` → B `Seq=79, ACK=43, 'C'` → A `Seq=43, ACK=80`

### RTT와 타임아웃 (s.62~69)
- 타임아웃 > RTT. 너무 짧으면 **premature timeout·불필요 재전송**, 너무 길면 손실 대응 느림
- **SampleRTT**: 전송~ACK 수신 시간, **재전송 세그먼트는 측정 제외** (**Karn's Algorithm**: 재전송된 세그먼트의 ACK는 원본·재전송 구분 불가)
- 측정은 한 번에 하나만(겹치지 않음)

$$EstimatedRTT = (1-\alpha)\,EstimatedRTT + \alpha\,SampleRTT \quad (\alpha = 0.125,\ EWMA)$$
$$DevRTT = (1-\beta)\,DevRTT + \beta\,|SampleRTT - EstimatedRTT| \quad (\beta = 0.25)$$
$$TimeoutInterval(RTO) = EstimatedRTT + 4 \cdot DevRTT$$

- 초기값(RFC 2988): EstimatedRTT = 첫 SampleRTT, DevRTT = SampleRTT / 2

> [!example] 예제 (보충 — 원본에 없는 숫자 예)
> 첫 SampleRTT 100ms → Est 100, Dev 50, RTO = 100 + 200 = **300ms**
> 다음 SampleRTT 120ms → Est = 0.875·100 + 0.125·120 = **102.5** (먼저 갱신), Dev = 0.75·50 + 0.25·|120−102.5| = **41.875** (새 Est 사용 — 수업 예제 p.68~69 순서), RTO = 102.5 + 4·41.875 = **270ms**

### TCP 신뢰적 전송 (s.71~81)
- IP의 비신뢰 서비스 위에 rdt: **파이프라인, 누적 ACK, 재전송 타이머 1개**
- 재전송 계기: **timeout**, **중복 ACK**
- 송신자 이벤트
  - 앱 데이터: seq #로 세그먼트 생성, 타이머 없으면 시작(가장 오래된 미확인용, TimeOutInterval)
  - timeout: **timeout을 일으킨 세그먼트(가장 작은 seq)만 재전송**, 타이머 재시작
  - ACK(y) 수신: **y > SendBase**면 SendBase = y, 미확인 남아 있으면 타이머 재시작

| 시나리오 (s.75~76) | 결과 |
|---|---|
| lost ACK | Seq92(8B) 재전송 → ACK100 |
| premature timeout | Seq92 재전송했지만 이미 ACK120 받음 → SendBase 120 |
| cumulative ACK | ACK100 손실, ACK120 도착 → 재전송 없이 둘 다 확인 |

#### ACK 생성 규칙 [RFC 1122, 2581] (s.77~78)
| 수신 이벤트 | 수신자 동작 |
|---|---|
| 기대 seq의 순서 세그먼트, 이전 것 모두 ACK됨 | **delayed ACK**: 최대 500ms 대기, 없으면 ACK |
| 기대 seq의 순서 세그먼트, ACK 대기 중인 세그먼트 1개 있음 | 즉시 **누적 ACK 1개**로 둘 다 확인 |
| 기대보다 큰 seq(**gap 감지**) | 즉시 **중복 ACK**(다음 기대 바이트) |
| gap을 일부·전부 채우는 세그먼트 | gap 하단에서 시작하면 즉시 ACK |

- Delayed ACK: `TcpAckFrequency`로 n 조절, 대부분 OS 기본 **2**(두 번째마다 ACK). timeout 표준 500ms, **Windows 200ms**

#### Fast retransmit (s.79~81)
- timeout 주기가 길어 지연 큼 → **중복 ACK로 손실 감지**
- **같은 데이터에 대한 ACK 3개(triple duplicate ACK)** → timeout 기다리지 않고 가장 작은 seq의 미확인 세그먼트 재전송

### 흐름 제어 (s.83~87)
- 수신 앱이 버퍼에서 읽는 속도 < 도착 속도 → **수신자가 송신자를 제어**해 버퍼 오버플로 방지
- 수신자가 TCP 헤더 **rwnd**(빈 버퍼 공간) 광고. RcvBuffer 기본 4096바이트(소켓 옵션, OS 자동 조정)
- 송신자는 미확인(in-flight) 데이터를 **rwnd 이하**로 제한
- **송신 윈도우 = min(RWND, CWND)**

### 연결 관리 (s.89~105)
- 데이터 교환 전 handshake: 연결 의사 합의 + 파라미터(seq #, rcvBuffer) 합의 → ESTAB
- **2-way handshake 실패**: 가변 지연·재전송·순서 뒤바뀜 → **half open connection**, 중복 데이터 수락

#### 3-way handshake (s.92~94)
| 단계 | 세그먼트 | 상태 |
|---|---|---|
| 1 | Client → **SYN**(SYNbit=1, Seq=x), 데이터 없음 | client **SYN SENT** |
| 2 | Server → **SYNACK**(SYNbit=1, Seq=y, ACKbit=1, ACKnum=x+1), 버퍼 할당 | server **SYN RCVD** |
| 3 | Client → **ACK**(ACKnum=y+1), **데이터 포함 가능** | 둘 다 **ESTAB** |

- 서버 초기 상태 LISTEN, 클라이언트 `new Socket(...)`, 서버 `welcomeSocket.accept()`

#### 연결 종료 (s.95~97)
1. Client **FIN**(seq=x) → **FIN_WAIT_1** (보낼 수 없고 받을 수는 있음)
2. Server **ACK**(x+1) → **CLOSE_WAIT** (서버는 아직 전송 가능) / client **FIN_WAIT_2**
3. Server **FIN**(seq=y) → **LAST_ACK**
4. Client **ACK**(y+1) → **TIMED_WAIT**(**2 × MSL**) → CLOSED / server CLOSED
- FIN 수신 시 ACK와 자기 FIN을 합칠 수 있음, 동시 FIN 처리 가능, **half close** 있음

#### 순서 번호 소비 (s.98)
| 세그먼트 | 데이터 | seq 소비 |
|---|---|---|
| SYN | 못 실음 | **1** |
| SYN+ACK | 못 실음 | **1** |
| ACK(데이터 없음) | | **0** |
| FIN / FIN+ACK(데이터 없음) | | **1** |

- Reset(RST): 연결 거부, 연결 중단 (s.104)
- 확인: `netstat -a -n [-p tcp|udp]`

### TCP 타이머 (s.139)
| 타이머 | 내용 |
|---|---|
| **재전송** | 세그먼트 전송마다 동작, ACK 없으면 재전송. RTO는 RTT 측정으로 계산 |
| **영속(Persistence)** | 윈도우 0으로 전송 불가일 때 주기적으로 **1byte** 전송 |
| **시간대기(Time-Waited)** | FIN 후 연결 유지 **2 × MSL**(MSL 보통 2분), 늦은 지연·중복 패킷 폐기 |
| **연결유지(Keep-alive)** | **7200초(2시간)** 통신 없으면 Probe를 **75초 간격 9번**. 한 번이라도 응답 → 유지, 전부 무응답 → 종료 |

## 3.6 혼잡 제어 원리 (s.107~116)
- 혼잡 = "너무 많은 출발지가 너무 많은 데이터를 너무 빨리 보내 **네트워크**가 처리 못 함" — **흐름 제어와 다름**
- 증상: **패킷 손실**(라우터 버퍼 오버플로), **긴 지연**(버퍼 큐잉)

| 시나리오 | 조건 | 비용 |
|---|---|---|
| 1 | 송신 2·수신 2, 라우터 1, **무한 버퍼**, 재전송 없음 | 연결당 최대 R/2, λin → R/2이면 **지연 급증** |
| 2 | **유한 버퍼**, timeout 재전송 (λ'in ≥ λin) | 재전송으로 같은 goodput에 **더 많은 일**, premature timeout → **불필요한 중복**이 링크 차지 → goodput 감소 |
| 3 | 송신 4, **multihop**, timeout/재전송 | λ'in 증가 시 다른 흐름 throughput → 0. 버려진 패킷에 쓴 **upstream 전송 용량 낭비** |

## 3.7 TCP 혼잡 제어 (s.118~137)
- 혼잡 인식: **loss event = timeout 또는 3 dup ACK** → CongWin 감소
- 3가지 메커니즘: **AIMD**, **slow start**, timeout 후 보수적 동작
- 송신 제한: `LastByteSent − LastByteAcked ≤ cwnd`, 전송률 ≈ **cwnd / RTT** bytes/sec

| 단계                                  | 조건              | cwnd 변화                                                        |
| ----------------------------------- | --------------- | -------------------------------------------------------------- |
| **Slow Start**                      | cwnd < ssthresh | 시작 1 MSS, **ACK마다 +1 MSS → RTT마다 2배**(지수)                      |
| **Congestion Avoidance**            | cwnd ≥ ssthresh | ACK마다 **+MSS × (MSS/cwnd)** → **RTT마다 +1 MSS**(선형)             |
| **3 dup ACK** (Reno, fast recovery) |                 | ssthresh = cwnd/2, **cwnd = ssthresh**(FSM: ssthresh + 3), CA로 |
| **Timeout**                         |                 | ssthresh = cwnd/2, **cwnd = 1 MSS**, SS로                       |
| dup ACK                             |                 | 카운트만 증가                                                        |

- **AIMD**: 손실까지 RTT마다 +1 MSS(additive increase), 손실 시 **절반**(multiplicative decrease) → **톱니(saw tooth)**
- **TCP Tahoe**: timeout·3 dup ACK 모두 cwnd = **1**
- ssthresh = 손실 직전 cwnd의 **1/2** (지수 → 선형 전환점)
- 초기값: cwnd = 1 MSS, ssthresh = 64KB

> [!example] 예제 (보충 — 원본에 없는 숫자 예, 단위 MSS)
> 1→2→4→8→16(ssthresh 16 도달) → 17→18→…→24에서 **3 dup ACK** → ssthresh 12, cwnd 12(Reno)·1(Tahoe) / **timeout**이면 ssthresh 12, cwnd 1

### 처리율·공정성 (s.132~137)
- 평균 처리율 ≈ **(3/4)·W / RTT** (W: 손실 시 윈도우)
- long fat pipe: 1500B, RTT 100ms, 10Gbps → W = **83,333** 세그먼트, $throughput = \dfrac{1.22 \cdot MSS}{RTT\sqrt{L}}$ → 손실률 **L = 2·10⁻¹⁰** 필요
- **공정성**: K개 TCP가 대역폭 R 병목 공유 → 각 **R/K**. AI(기울기 1) + MD(비례 감소)로 균등 분배에 수렴
- UDP 멀티미디어는 혼잡 제어 회피 → 공정성 문제 / 병렬 TCP: 기존 9개 연결 링크에 새 앱이 1개 → R/10, **11개 → R/2**
- **ECN**: 라우터가 IP 헤더 **ToS 2비트** 표시(ECN=11) → 수신자가 ACK의 **ECE 비트** 설정 → 송신자에게 혼잡 통지 (network-assisted)

## 시험 포인트
> [!tip] 시험
> - UDP demux(목적지 IP·포트) vs TCP demux(4-tuple)
> - rdt 버전별 추가 메커니즘
> - GBN vs SR 표 전체, SR 딜레마 조건(seq 수 ≥ SN + RN)
> - stop-and-wait 이용률 계산
> - TCP seq/ACK 계산, 누적 ACK
> - EstimatedRTT·DevRTT·RTO 공식과 α=0.125, β=0.25
> - ACK 생성 규칙 4가지, fast retransmit(3 dup ACK)
> - 3-way handshake 값(x, y, x+1, y+1), 종료 상태 이름, seq 소비 규칙
> - 혼잡 제어 상태 전이(SS·CA·timeout·3 dup ACK), Tahoe vs Reno
> - TCP 타이머 4종

> [!warning] 주의
> - **흐름 제어(rwnd, 수신자 보호) ≠ 혼잡 제어(cwnd, 네트워크 보호)**
> - TCP seq #는 **바이트** 단위, 초기값 랜덤
> - TCP timeout 시 재전송은 **가장 작은 seq 하나**(GBN처럼 전부 아님), 타이머는 하나
> - 재전송된 세그먼트로는 RTT 측정 안 함(Karn)
> - 3 dup ACK = ACK가 **원래 1개 + 중복 3개**
> - SYN은 데이터 없이도 seq 1 소비, 순수 ACK는 0

## 관련 노트
- 체크섬 계산: [[네트_06_Checksum]]
- 포트 번호·Protocol 필드: [[네트_02_데이터_흐름]]
- TCP/UDP를 쓰는 응용: [[네트_04_Chapter2_Application_Layer]]
- 큐잉·손실·지연: [[네트_03_Chapter1_Introduction]]
- OS 타이머 인터럽트·버퍼: [[운영_02_컴퓨터_하드웨어_및_동작]]
