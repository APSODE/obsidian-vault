---
title: Chapter 1 Introduction
subject: 컴퓨터네트워크
order: 3
tags:
  - 컴퓨터네트워크
  - 패킷스위칭
  - 지연
  - 캡슐화
aliases:
  - Chapter 1
  - 인터넷 개요
source: 03_Chapter1_Introduction.md
---

# Chapter 1 Introduction

상위: [[컴퓨터네트워크 MOC]] | 이전: [[네트_02_데이터_흐름]] | 다음: [[네트_04_Chapter2_Application_Layer]]

> 교재: Computer Networking: A Top Down Approach (Kurose, Ross) 7th Edition

## 인터넷의 구성 ("nuts and bolts")
- 수십억 개의 연결된 컴퓨팅 장치: **host = end system**, 네트워크 앱 실행
- 통신 링크: 광섬유, 구리, 무선, 위성. 전송 속도 = **bandwidth**
- **패킷 스위치**: 패킷을 forward (라우터, 스위치)
- **프로토콜**: 네트워크 개체 간 송수신 **메시지의 형식, 순서**, 그리고 메시지 송수신 시 취하는 **동작**을 정의

## 네트워크 구조
- **network edge**: 호스트(클라이언트, 서버), 데이터 생산/보유/이용 (PC, 노트북, 서버, 스마트폰)
- **access networks / physical media**: 유선/무선 링크
- **network core**: 상호 연결된 라우터, 데이터 전달, network of networks

### 접속망
- 기업(Ethernet): 10Mbps, 100Mbps, 1Gbps, 10Gbps, 보통 Ethernet 스위치 연결
- 무선 LAN: 건물 내(약 100ft), 802.11b/g/n(WiFi) 11, 54, 450 Mbps
- 광역 무선: 통신사(cellular), 수십 km, 1~10 Mbps, 3G/4G LTE

### 호스트의 송신 기능
- 응용 메시지를 길이 **L비트**의 작은 조각(패킷)으로 나눔 → 전송률 **R**로 링크에 전송
- **패킷 전송 지연 = L / R**

## 네트워크 코어
### 패킷 교환 (Packet switching)
- 메시지를 패킷으로 나눔. 각 패킷은 헤더(출발/목적지 주소, 제어 정보)를 포함하고 **각각 독립적으로 라우팅**
- **forwarding**: 패킷을 라우터의 입력에서 적절한 출력 링크로 이동
- **routing**: 출발지-목적지 경로를 결정 (라우팅 알고리즘, forwarding table)
- **store-and-forward**: 패킷 **전체가 도착해야** 다음 링크로 전송 가능
- 출력 링크에 **FIFO 큐** 사용. 도착률이 링크 전송률을 넘으면 큐잉, 버퍼가 차면 **패킷 손실(drop)**

### 회선 교환 (Circuit switching)
- 송수신 장치 간 **전용 경로** 설정. 자원 전용(공유 안 함)
- 3단계: **연결 설정 → 데이터 전송 → 연결 해제**
- store-and-forward 없음, 큐 없음. **FDM(주파수 분할) / TDM(시간 분할)** 사용

### 패킷 교환 vs 회선 교환
| | 패킷 교환 | 회선 교환 |
|---|---|---|
| 자원 | 공유 | 전용 |
| 라우터 | store and forward, FIFO 큐 | 입력에서 출력으로 바로 전달 |
| 장점 | **더 많은 사용자 수용** (통계적 다중화) | 성능 보장 |

> [!example] 1 Mb/s 링크 예제
> 사용자 한 명은 active일 때 100 kb/s, active 시간 비율 10%.
> - 회선 교환: **10명**
> - 패킷 교환: 35명일 때 11명 이상이 동시에 active일 확률이 0.0004 미만 → 더 많은 사용자 가능

### 인터넷 구조 (network of networks)
- 접속 ISP끼리 직접 연결하면 **O(N²)** 연결로 확장 불가
- 글로벌 transit ISP 하나에 연결(고객-제공자 경제적 계약) → 경쟁 ISP 등장 → **IXP(Internet Exchange Point), peering link**로 상호 연결 → 지역 네트워크가 생김
- AS 번호 예: 금오공대 AS 17603, 경북대 AS 10052, KT AS 4766

## 지연, 손실, 처리율
### 패킷 지연의 4요소
$$d_{nodal} = d_{proc} + d_{queue} + d_{trans} + d_{prop}$$

| 지연 | 의미 | 식 |
|---|---|---|
| $d_{proc}$ | 노드 처리 지연: 비트 오류 검사, 출력 링크 결정 (보통 msec 미만) | |
| $d_{queue}$ | 큐잉 지연: 출력 링크에서 전송 대기 시간, 혼잡도에 의존 | |
| $d_{trans}$ | 전송 지연 | **L / R** (L 패킷 길이 비트, R 링크 대역폭 bps) |
| $d_{prop}$ | 전파 지연 | **d / s** (d 링크 길이, s 전파 속도 약 2×10⁸ m/s) |

- $d_{trans}$와 $d_{prop}$는 매우 다른 개념

### 트래픽 강도 (traffic intensity) = La / R
(a: 평균 패킷 도착률)
- La/R ≈ 0: 평균 큐잉 지연 작음
- La/R → 1: 평균 큐잉 지연 커짐
- **La/R > 1**: 도착하는 작업이 처리량을 초과 → 평균 지연 **무한대**

### 패킷 손실
- 큐(버퍼)의 용량은 유한 → **가득 찬 큐에 도착한 패킷은 버려짐(loss)**
- 손실 패킷은 이전 노드, 출발지 end system이 재전송하거나 아예 재전송되지 않을 수도 있음

## 프로토콜 계층
- 계층화의 이유: 복잡한 시스템을 명시적 구조로 식별·관계 파악, **모듈화로 유지보수/갱신 용이**(한 계층 구현 변경이 나머지에 투명)

### 인터넷 프로토콜 스택 (5계층)
| 계층 | 역할 | 프로토콜 |
|---|---|---|
| application | 네트워크 애플리케이션 지원 | FTP, SMTP, HTTP |
| transport | **프로세스 간** 데이터 전송 | TCP, UDP |
| network | 출발지→목적지 **datagram 라우팅** | IP, 라우팅 프로토콜 |
| link | 이웃한 네트워크 요소 간 데이터 전송 | Ethernet, 802.11, PPP |
| physical | 선 위의 비트 | |

- ISO/OSI는 여기에 **presentation**(암호화, 압축, 기계별 규약)과 **session**(동기화, 체크포인트, 복구)을 추가
- 인터넷 스택은 두 계층이 "없음" → 필요하면 **응용 계층에서 구현**

### 캡슐화 (Encapsulation)
- 데이터 단위 이름: 응용 **Message** → 전송 **Segment** → 네트워크 **Datagram** → 링크 **Frame** → 물리
- 헤더: Ht(transport), Hn(network), Hl(link)
- 라우터는 network 이하, 스위치는 link 이하 계층만 처리

## 연결
- 모델 개념: [[네트_01_네트워크_모델]]
- 헤더·주소: [[네트_02_데이터_흐름]]
- 전송 계층 상세: [[네트_05_Chapter3_Transport_Layer]]
