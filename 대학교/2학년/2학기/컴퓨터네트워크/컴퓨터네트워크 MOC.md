---
title: 컴퓨터네트워크 MOC
subject: 컴퓨터네트워크
abbr: 네트
grade: 2
semester: 2
tags:
  - MOC
  - 컴퓨터네트워크
  - 2026-2
aliases:
  - 컴퓨터네트워크 목차
---

# 컴퓨터네트워크 목차

홈: [[00_홈]] | 2학년 2학기

## 원본 자료
- 슬라이드 텍스트 6개: `~/claude-export/2026-10-15/project-files/시험공부용-문제실행기/claude/컴퓨터네트워크_수업자료/`
- 기존 노트: `99_backup/2026-10-15_구조변경_전/수업자료_옵시디언_vault/컴퓨터네트워크/`
- 중간고사 족보 (2025-10-22) — 문제 실행기 JSX
- 07~10 원본 (교재 Chapter 4 · 시험 단원 4장): `lecture/컴퓨터네트워크/4장/` — 07: Chapter_4_-_part.ppt, 4_NAT_DHCP.ppt · 08: 추가3_IP 주소.ppt · 09: 추가5_라우팅 프로토콜 - 기본 개념.ppt · 10: 추가6_동적 라우팅 프로토콜.ppt
- 11장 원본: `lecture/컴퓨터네트워크/11장/` (Chapter_6 - part.pptx)
- 12장 원본: `lecture/컴퓨터네트워크/12장/` (추가8_무선 MAC 프로토콜.ppt)
- 14장 원본: `lecture/컴퓨터네트워크/14장/` (추가10_신호 인코딩.ppt)
- 13장 원본: `lecture/컴퓨터네트워크/13장/` (추가9_전송매체.ppt)

## 강의
| 순서 | 노트 | 핵심 키워드 |
|---|---|---|
| 1 | [[네트_01_네트워크_모델]] | OSI 7계층, TCP/IP, 계층별 장치, LAN/MAN/WAN |
| 2 | [[네트_02_데이터_흐름]] | EtherType·Protocol·포트, IP vs MAC, 재전송, 캡슐화 |
| 3 | [[네트_03_Chapter1_Introduction]] | edge/core, 패킷·회선 교환, 4가지 지연, 프로토콜 스택 |
| 4 | [[네트_04_Chapter2_Application_Layer]] | C/S·P2P, SMTP·MIME·Base64, POP3/IMAP, DNS |
| 5 | [[네트_05_Chapter3_Transport_Layer]] | 다중화, UDP, rdt·GBN·SR, TCP, 흐름·혼잡 제어 |
| 6 | [[네트_06_Checksum]] | 1의 보수 합, IP/UDP/TCP checksum |
| 7 | [[네트_07_Chapter_4_Network_Layer]] | NAT, PAT, DHCP, Relay Agent, Proxy Agent, IPv4 데이터그램, IP 단편화, MTU, IPv6, 터널링 |
| 8 | [[네트_08_IP_주소]] | IPv4, Subnet Mask, Classful, Subnetting, VLSM, Supernetting, CIDR |
| 9 | [[네트_09_라우팅_프로토콜_기본_개념]] | 라우팅 테이블, 정적/디폴트/동적 라우팅, IGP/EGP, Classful/Classless, AS, 관리 거리(AD), 메트릭(RIP/OSPF) |
| 10 | [[네트_10_동적_라우팅_프로토콜]] | 동적 라우팅, IGP, EGP, RIP, OSPF, Dijkstra, BGP, AS-PATH, NEXT-HOP, Local Preference |
| 11 | [[네트_11_Chapter_6_Link_Layer_and_LANs]] | 링크 계층, CRC, 다중 접속 프로토콜, ALOHA, CSMA/CD, MAC 주소, ARP, 이더넷, 스위치 |
| 12 | [[네트_12_무선_MAC_프로토콜]] | 링크 계층, LLC, MAC, CSMA/CA, 숨은 단말 문제, DCF, PCF, DIFS, 백오프 타이머, BEB, IEEE 802.11 프레임 |
| 13 | [[네트_13_전송매체]] | 전송매체, 유선매체, UTP, 동축케이블, 광섬유, 무선매체, 주파수, 감쇄, 회절, 대역폭, 주파수스펙트럼 |
| 14 | [[네트_14_신호_인코딩]] | 변조·복조, DC 성분·자기 동기화, 맨체스터, ASK·FSK·PSK·QAM, PCM(표본화·양자화·부호화), AM·FM·PM |

## 예제

- [[네트_07_IP단편화_예제]] — MTU에 따른 IPv4 데이터그램 단일·다중 단편화(Length, MF, Offset 계산) 풀이
- [[네트_08_IP주소_계산_예제]] — IP 클래스 판별, 서브넷팅, VLSM, 수퍼넷팅 단계별 풀이 모음
- [[네트_09_OSPF비용계산_예제]] — OSPF 대역폭 기반 비용(Cost) 공식 적용 및 다중 경로 중 최적 경로 비교 계산
- [[네트_10_동적라우팅_예제]] — RIP 테이블 갱신, OSPF Dijkstra 최단 경로 및 대역폭 비용 계산 단계별 풀이
- [[네트_11_CRC계산_예제]] — 송신자 CRC 비트 생성 및 수신자 오류 검증 모듈로-2 나눗셈 풀이
- [[네트_14_신호인코딩_예제]] — PCM 양자화 단위·부호화(n=3 vs n=2) 및 각도 변조 주파수 계산 단계별 풀이

## 시험
- 중간고사: 
- 기말고사: 

## 과제
