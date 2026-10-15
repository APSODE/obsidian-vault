---
title: Chapter 1 Introduction
subject: 컴퓨터네트워크
order: 3
tags: [컴퓨터네트워크, 패킷교환, 지연]
aliases: [Chapter 1, 인터넷 개요, 캡슐화]
source: Chapter 1 Introduction PPT (50장, Kurose·Ross 7th) — 03_Chapter1_Introduction.md
---

# Chapter 1 Introduction

상위: [[컴퓨터네트워크 MOC]] | 이전: [[네트_02_데이터_흐름]] | 다음: [[네트_04_Chapter2_Application_Layer]]

> 교재: Computer Networking: A Top Down Approach 7th (Kurose, Ross)

## 한눈에 보기
- 인터넷 = **host(end system)** + **통신 링크** + **패킷 스위치(라우터·스위치)**, network of networks
- **edge**(데이터 생산·이용) vs **core**(데이터 전달, 라우터)
- **패킷 교환**(store-and-forward, FIFO 큐, 공유) vs **회선 교환**(전용 경로, FDM/TDM)
- 노드 지연 = **처리 + 큐잉 + 전송(L/R) + 전파(d/s)**, 트래픽 강도 **La/R**
- 인터넷 5계층 스택, 캡슐화: Message → **Segment** → **Datagram** → **Frame**

## 인터넷이란 (s.4~5)
- 수십억 개 연결된 장치: **host = end system**, 네트워크 앱 실행
- **통신 링크**: 광섬유(fiber), 구리(copper), 무선(radio), 위성. 전송률 = **bandwidth**
- **패킷 스위치**: 패킷(데이터 조각) forward — 라우터, 스위치
- **프로토콜**: 네트워크 개체 간 송수신 메시지의 **형식(format)·순서(order)**와, 송수신 시 취하는 **동작(actions)**을 정의. 인터넷의 모든 통신은 프로토콜이 관장

## 네트워크 edge (s.7~11)
- **network edge**: 호스트(클라이언트·서버, 서버는 주로 데이터센터) / **접속망·물리 매체**: 유·무선 링크 / **network core**: 상호 연결된 라우터
- 접속망 종류: 가정(residential), 기관(학교·회사), 모바일 — 체크: **대역폭**, **공유 vs 전용**

| 접속망 | 속도·범위 |
|---|---|
| 기업 Ethernet | 10M / 100M / 1G / 10Gbps, end system은 **Ethernet 스위치**에 연결 |
| 무선 LAN(WiFi 802.11b/g/n) | 건물 내(100ft), 11 / 54 / 450 Mbps, **base station = access point** |
| 광역 무선(셀룰러) | 통신사, 수십 km, 1~10 Mbps, 3G·4G LTE |

- 호스트 송신: 응용 메시지를 **L비트 패킷**으로 분할 → 전송률 **R**로 전송
  - **패킷 전송 지연 = L / R** (R = link transmission rate = link capacity = link bandwidth)

## 네트워크 core (s.13~33)
- 상호 연결된 라우터의 메시(mesh)
- Edge = 데이터 생산·보유·이용(PC, 노트북, 서버, 스마트폰) / Core = 데이터 전달(라우터) (s.14)

### 패킷 교환 (Packet switching)
- 메시지 → 패킷 분할, 헤더에 **출발지·목적지 주소 + 제어 정보**, 패킷마다 **독립적으로 라우팅**
- **forwarding**: 라우터 입력 → 적절한 **출력 링크**로 이동 (local forwarding table 조회, 헤더값 0111 → 링크 2)
- **routing**: 출발지–목적지 **경로 결정** (routing algorithm)
- **store-and-forward**: 패킷 **전체가 도착**해야 다음 링크로 전송
- 큐잉·손실: 링크 도착률 > 전송률이면 **FIFO 큐**에 대기, 버퍼가 차면 **drop(손실)**

### 회선 교환 (Circuit switching)
- 송수신 간 **전용 경로**, 자원 **공유 없음**
- 3단계: **연결 설정 → 데이터 전송 → 연결 해제**
- store-and-forward 없음, 큐 없음, **FDM**(주파수 분할) / **TDM**(시간 분할)으로 전달

| 비교 | 패킷 교환 | 회선 교환 |
|---|---|---|
| 자원 | 공유 | 전용 |
| 라우터 동작 | store-and-forward, 라우팅·포워딩(도로 표지판 설정·검색·방향 결정) | 입력 → 출력 바로 전달 |
| 링크 동작 | 출력 링크 **FIFO 큐**, 최고 전송 속도로 전달 | 큐 없음, FDM/TDM |
| 강의실 비유 | 요청 순서대로 100명 강의실 배정 | 25명 강의실로 쪼개 독점 배정 |
| 사용자 수 | **더 많음** | 적음 |

> [!example] 예제 (s.25): 1 Mb/s 링크, 사용자 active 시 100 kb/s, active 10%
> - 회선 교환: 1M / 100k = **10명**
> - 패킷 교환: **35명**일 때 동시에 10명 넘게 active일 확률 < **0.0004** → 더 많은 사용자 수용

### 인터넷 구조 (s.26~33)
- end system → **access ISP**(가정·회사·대학) → access ISP끼리 상호 연결 필요
- 모두 직접 연결 → **O(N²)**, 확장 불가
- 글로벌 transit ISP 하나에 연결(customer–provider **경제적 계약**) → 경쟁 ISP 등장 → **IXP**(Internet eXchange Point)·**peering link**로 상호 연결 → **regional network** 등장
- AS 예: 금오공대 17603, 경북대 10052, KT 4766, LG 3786, SK 9318

## 지연·손실·처리율 (s.35~39)
- 원인: 링크 도착률이 출력 링크 용량을 (일시적으로) 초과 → 라우터 버퍼에 큐잉

$$d_{nodal} = d_{proc} + d_{queue} + d_{trans} + d_{prop}$$

| 지연 | 내용 | 식 |
|---|---|---|
| **처리** d_proc | 비트 오류 검사, 출력 링크 결정, 보통 < msec | |
| **큐잉** d_queue | 출력 링크 전송 대기, 라우터 **혼잡도**에 의존 | |
| **전송** d_trans | 패킷을 링크에 내보내는 시간 | **L / R** |
| **전파** d_prop | 링크를 따라 이동하는 시간 | **d / s** (s ≈ 2×10⁸ m/s) |

- **트래픽 강도 = La / R** (a: 평균 패킷 도착률)
  - ≈ 0: 큐잉 지연 작음 / → 1: 커짐 / **> 1: 평균 지연 무한대**
- 패킷 손실: 버퍼 용량 유한 → 가득 찬 큐에 도착하면 drop. 이전 노드·출발지가 재전송하거나 재전송 없음

> [!example] 예제 (보충 — 원본에 없는 숫자 예)
> L = 1,000 bit, R = 1 Mbps → d_trans = 1 ms / d = 200 km → d_prop = 2×10⁵ / 2×10⁸ = 1 ms

## 프로토콜 계층 (s.41~44)
- 계층화 이유: 복잡한 시스템의 구성요소 **식별·관계** 명확화(참조 모델), **모듈화 → 유지보수·갱신 용이**(계층 구현 변경이 나머지에 투명)

| 계층 | 역할 | 프로토콜 |
|---|---|---|
| application | 네트워크 응용 지원 | FTP, SMTP, HTTP |
| transport | **프로세스–프로세스** 전송 | TCP, UDP |
| network | 출발지→목적지 **datagram 라우팅** | IP, 라우팅 프로토콜 |
| link | **이웃** 네트워크 요소 간 전송 | Ethernet, 802.11(WiFi), PPP |
| physical | 선 위의 비트 | |

- OSI 추가 계층: **presentation**(암호화·압축·기계별 규약 해석), **session**(동기화·체크포인트·복구)
- 인터넷 스택엔 두 계층이 없음 → 필요하면 **응용에서 구현**

## 캡슐화 (s.45~50)
- 각 계층: Header + Payload(상위 계층의 헤더+데이터)

| 계층 | 데이터 단위 | 붙는 헤더 |
|---|---|---|
| 응용 | **Message** | — |
| 전송 | **Segment** | Ht |
| 네트워크 | **Datagram** | Hn |
| 링크 | **Frame** | Hl |

- **라우터**: network·link·physical까지 처리 / **스위치**: link·physical까지 처리

## 시험 포인트
> [!tip] 시험
> - 프로토콜 정의 3요소: 형식·순서·동작
> - forwarding(입력→출력) vs routing(경로 결정)
> - store-and-forward 의미
> - 회선 교환 3단계, FDM/TDM
> - 4가지 지연 이름·식, 트래픽 강도 해석
> - 계층별 데이터 단위 이름

> [!warning] 주의
> - 전송 지연(L/R) ≠ 전파 지연(d/s): 전송은 **패킷 크기·대역폭**, 전파는 **거리·속도**
> - 큐잉 지연만 혼잡도에 따라 변동이 큼
> - Segment = 전송, Datagram = 네트워크 (헷갈림 주의)
> - 패킷 교환이 사용자는 더 많이 받지만 **지연·손실 보장 없음**

## 관련 노트
- OSI·TCP/IP 대응: [[네트_01_네트워크_모델]]
- 헤더의 주소·식별 필드: [[네트_02_데이터_흐름]]
- 응용 계층: [[네트_04_Chapter2_Application_Layer]]
- 전송 계층·혼잡: [[네트_05_Chapter3_Transport_Layer]]
- OS의 FIFO·큐 개념: [[운영_04_프로세스_스케줄링]]
