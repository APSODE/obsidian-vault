---
title: 컴퓨터네트워크 MOC
subject: 컴퓨터네트워크
tags:
  - 컴퓨터네트워크
  - MOC
aliases:
  - 컴퓨터네트워크 목차
---

# 컴퓨터네트워크 목차

홈: [[00 홈]]

## 노트 목록
| 순서  | 노트                                   | 핵심 키워드                       |
| --- | ------------------------------------ | ---------------------------- |
| 01  | [[네트_01_네트워크_모델]]                    | OSI 7계층, TCP/IP, LAN/MAN/WAN |
| 02  | [[네트_02_데이터_흐름]]                     | 캡슐화, 상위 계층 식별 필드, IP vs MAC  |
| 03  | [[네트_03_Chapter1_Introduction]]      | 패킷/회선 교환, 4가지 지연, 프로토콜 스택    |
| 04  | [[네트_04_Chapter2_Application_Layer]] | SMTP, MIME, POP3/IMAP, DNS   |
| 05  | [[네트_05_Chapter3_Transport_Layer]]   | UDP, rdt, GBN/SR, TCP, 혼잡 제어 |
| 06  | [[네트_06_Checksum]]                   | 1의 보수 합, IP/UDP/TCP checksum |

## 학습 흐름
모델 개념 → 데이터 흐름(헤더) → 인터넷 개요 → 응용 계층 → 전송 계층 → 오류 검출

## 헷갈리기 쉬운 비교
- IP 주소는 종단 간 유지, MAC 주소는 홉마다 변경 ([[네트_02_데이터_흐름]])
- 전송 지연(L/R) vs 전파 지연(d/s) ([[네트_03_Chapter1_Introduction]])
- SMTP(push)와 HTTP(pull), POP3 vs IMAP ([[네트_04_Chapter2_Application_Layer]])
- GBN vs SR vs Stop-and-Wait ([[네트_05_Chapter3_Transport_Layer]])
- Timeout 시 cwnd=1 MSS, triple dup ACK 시 cwnd=cwnd/2 ([[네트_05_Chapter3_Transport_Layer]])
- 흐름 제어(rwnd)와 혼잡 제어(cwnd)는 다르다 ([[네트_05_Chapter3_Transport_Layer]])
