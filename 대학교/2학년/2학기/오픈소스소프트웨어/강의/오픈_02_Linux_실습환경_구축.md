---
title: Linux 실습환경 구축
subject: 오픈소스소프트웨어
order: 2
tags: [오픈소스소프트웨어, VirtualBox, Ubuntu, 가상머신]
aliases: [리눅스 실습환경 구축, VirtualBox Ubuntu 설치, Linux 환경 구축]
source: OpenSW_02_LINUX실습환경구축.pptx
---

# Linux 실습환경 구축

상위: [[오픈소스소프트웨어 MOC]] | 이전: [[오픈_01_OSS_개요]] | 다음: [[오픈_03_Linux_개요]]

## 한눈에 보기
- Windows 환경에 **VirtualBox**를 설치하고 **Ubuntu 26.04 LTS** 가상머신을 구축하는 전 과정을 다룸
- 설치 전 **Hyper-V** 비활성화 및 BIOS의 **CPU 가상화(VT-x / AMD-V)** 활성화가 필수임
- 가상머신 생성 시 **VDI** 디스크(동적할당, 25GB 이상), 멀티코어(2 CPU), 클립보드·드래그 앤 드롭 양방향 공유 등을 설정함
- Ubuntu 설치 후 **게스트 확장(Guest Additions)**, 한글 패키지·입력기, **공유 폴더(`vboxsf`)** 설정으로 실습 환경을 완성함

## 가상머신 관리자 설치: VirtualBox (p.2~6)

### 사전 준비 및 설치 절차
1. **VirtualBox 7.2.14 다운로드**: 공식 사이트에서 `Windows hosts` 플랫폼 패키지(`VirtualBox-7.2.14-174565-Win.exe`) 선택 (기본 패키지는 GPL v3, **Extension Pack**은 PUEL 라이선스이며 다운로드하지 않음)
2. **Hyper-V 비활성화**: Windows 10 Pro/Enterprise/Education 64-bit 내장 가상머신 기능과의 충돌 방지
   - `[찾기]` → `[Windows 기능 켜기/끄기]` → `Hyper-V` 체크 해제 후 `[확인]`
3. **BIOS CPU 가상화 활성화**: VM에서 멀티코어 CPU 기능을 사용하기 위해 필수
   - 부팅 시 BIOS 진입 키(`F2`, `DEL`, `ESC`, `F1`, `F10`, `F11`, `F12` 등) 입력
   - **Intel VT-x** 또는 **AMD-V** 항목을 `Enabled`로 변경
4. **설치 진행**: 내려받은 설치 파일 실행 후 모든 단계에서 `[Next]`, 관련 디바이스 드라이버 설치 팝업은 모두 `[설치]` 클릭

### VirtualBox 핵심 용어
| 용어 | 설명 |
|---|---|
| **호스트 컴퓨터(Host Computer)** | VirtualBox가 설치되는 물리적인 하드웨어 |
| **호스트 운영체제(Host OS)** | VirtualBox가 설치된 컴퓨터에서 사용 중인 운영체제 |
| **가상머신(Virtual Machine, VM)** | VirtualBox가 게스트 운영체제를 위해 생성한 가상의 컴퓨터 |
| **게스트 운영체제(Guest OS)** | VirtualBox로 생성한 가상머신 안에서 동작하는 운영체제 |

## VirtualBox 환경설정 (p.7)
- **가상 머신 기본 폴더 설정**: `[파일]` → `[환경설정]` → `[Expert]` → `[일반]`에서 `Default Machine Folder` 지정
  - 시스템 드라이브(C:)에는 두지 않는 것이 바람직함
  - HDD보다 **SSD**에 저장해야 더 빠르게 동작함
- **호스트 키 조합 설정**: `[파일]` → `[환경설정]` → `[Expert]` → `[입력]` → `[가상 머신(M)]` 탭
  - `Host Key Combo`를 `Shift + Ctrl`로 설정
- **언어 설정**: `[언어]` 항목에서 `한국어` 선택 가능

## 가상머신 생성 및 설정 (p.8~13)

### 리눅스 배포판 ISO 다운로드
- 배포판: **Ubuntu 26.04 LTS** (`ubuntu-26.04-desktop-amd64.iso`, Intel/AMD 64-bit)
- **LTS(Long Term Support)**: 장기 지원 버전으로 5년간 무료 보안·유지보수 업데이트 제공 (Ubuntu Pro 적용 시 최대 15년)

### 가상머신 생성 (`[머신]` → `[새로 만들기(N)]`)
- **기본 정보**: 이름 `Ubuntu 26.04`, 종류 `Linux`, 버전 `Ubuntu (64-bit)`
- **메모리 크기**: `6144 MB` (6GB) 권장
- **가상 하드 디스크**: 파일 종류 **VDI(VirtualBox Disk Image)**, 크기 `25GB` 이상

| 디스크 할당 방식 | 특징 |
|---|---|
| **동적할당** | 향후 디스크 크기 변동 가능 (실습 권장) |
| **고정크기** | 속도 우선 |

> [!warning] 주의
> 무인 설치(Unattended Installation) 설정 시 `User Name`은 **반드시 본인 닉네임**으로 설정해야 함 (`oss`로 설정하면 과제 감점)

### 가상머신 세부 설정
| 설정 메뉴 | 하위 탭 | 주요 설정값 |
|---|---|---|
| **일반** | Features | 스냅샷 폴더 위치 확인, 클립보드 공유: `양방향`, 드래그 앤 드롭: `양방향` |
| **시스템** | 프로세서 | 프로세서 개수: `2개`, 실행제한: `100%`, 확장된 기능: `PAE/NX 사용하기` 체크 |
| **디스플레이** | 화면 | 비디오 메모리: `128MB`, 그래픽 컨트롤러: `VMSVGA`, `3차원 가속 사용하기` 체크(필요시) |
| **저장소** | 장치 | 필요시 광학 드라이브에 다운로드한 ISO 파일 추가 후 `[시작]` 클릭 |

## LINUX(Ubuntu) 설치 및 후속 설정 (p.14~27)

### 게스트 OS 설치 및 게스트 확장(Guest Additions)
1. VM 시작 후 GRUB 메뉴에서 `Try or Install Ubuntu`로 설치 진행 및 초기 설정(위치 서비스, 보고서, 외관 등) 완료
2. 상단 메뉴 `[장치]` → `[게스트 확장 CD 이미지 삽입]` 클릭
3. 터미널(`Ctrl+Alt+T`)에서 필수 패키지 및 게스트 확장 설치 후 재부팅 → **화면 크기 자동 조정** 가능해짐
```bash
sudo apt-get update
sudo apt-get install build-essential gcc make perl dkms
cd /run/media/<본인 닉네임>/VBox_GAs_7.2.14
sudo ./autorun.sh
```

### 한글 패키지 및 입력기 설정
- **한글 패키지 설치**: `[Show Apps]` → `[Settings]` → `[System]` → `[Region & Language]` → `[Manage Installed Languages]` → `[Install/Remove Languages]`에서 `Korean` 설치 후 언어 변경 (재로그인 시 적용)
- **한글 입력 설정**: `[설정]` → `[키보드]` → `[입력 소스 추가]`에서 `한국어 (Hangul)` 추가
  - IBus 한글 설정에서 한영전환키(`Shift+Space` 등) 확인 후 터미널에서 전환 테스트

### 공유 폴더 설정
- 호스트 OS의 폴더를 게스트 OS에서 네트워크를 통해 접근하는 기능
- `[장치]` → `[공유 폴더]` → `[공유 폴더 설정]` → 우측 `새 공유 폴더 추가` 클릭
  - 폴더 경로 선택, `자동 마운트` 체크, 마운트 지점 입력(예: `/media/mydoc`), `항상 사용하기(Make Machine-permanent)` 체크
- 터미널에서 현재 사용자를 `vboxsf` 그룹에 추가 후 **게스트 OS 재부팅**해야 접근 가능
```bash
sudo adduser <사용자이름> vboxsf
```

### 가상머신 닫기 및 바로가기
- **가상머신 닫기**: 창 우측 상단 `X` 클릭 후 선택
  - `현재 시스템 상태 저장하기(S)` / `컴퓨터 끄기 신호 보내기(E)` / `시스템 전원 끄기(P)`
- **단축 아이콘 생성**: VirtualBox 관리자에서 `[머신]` → `[바탕 화면에 바로 가기 만들기]`

### 과제 #1: LINUX 설치 확인
- 터미널에서 아래 4개 명령어를 실행한 결과 화면을 캡처하여 `학번_01.png`로 제출
```bash
uname -a   # 커널 및 시스템 정보
pwd        # 현재 작업 디렉터리
date       # 현재 날짜 및 시간
who        # 현재 로그인된 사용자
```

## 시험 포인트
> [!tip] 시험
> - **Host OS vs Guest OS**: 호스트는 물리 PC에 설치된 OS, 게스트는 VM 내부에서 동작하는 OS임
> - **가상화 사전 조건**: Windows의 **Hyper-V 비활성화** + BIOS의 **Intel VT-x / AMD-V 활성화**
> - **디스크 할당 방식 비교**: **동적할당**(크기 유동적) vs **고정크기**(속도 우선), VirtualBox 기본 포맷은 **VDI**
> - **공유 폴더 권한 명령어**: `sudo adduser <사용자> vboxsf` (그룹 추가 후 재부팅 필수)
> - **게스트 확장(Guest Additions) 역할**: 화면 크기 자동 조정, 양방향 클립보드/드래그 앤 드롭 지원

## 관련 노트
- [[오픈_01_OSS_개요]]
- [[오픈소스소프트웨어 MOC]]
- [[운영_01_운영체제_개요]]
- [[운영_02_컴퓨터_하드웨어_및_동작]]
