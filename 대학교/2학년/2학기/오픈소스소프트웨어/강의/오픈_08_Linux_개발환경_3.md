---
title: Linux 개발환경 3
subject: 오픈소스소프트웨어
order: 8
tags: [오픈소스소프트웨어, 리눅스, 패키지관리, 컴파일]
aliases: [Linux 개발환경 3, 리눅스 패키지 및 컴파일, GCC와 GDB]
source: OpenSW_08_LINUX개발환경(3).pptx
---

# Linux 개발환경 3

상위: [[오픈소스소프트웨어 MOC]] | 이전: [[오픈_07_Linux_개발환경_2]] | 다음: [[오픈_09_GIT_개요]]

## 한눈에 보기
- 리눅스 **패키지 관리(Package Management)**의 개념과 배포판별 저수준·고수준 도구(`dpkg`, `apt`, `rpm`, `yum`/`dnf`)를 정리함
- `tar`를 이용한 **파일 아카이브(File Archives)**와 `gzip`·`bzip2` 기반 **파일 압축(File Compression)** 명령을 다룸
- `gcc`를 활용한 단일·다중 모듈 컴파일과 헤더 중복 호출 방지, 대규모 빌드를 자동화하는 `make`·`makefile` 구조를 학습함
- **GNU 디버거(`gdb`)**를 이용해 중단점 설정, 단계별 실행, 변수 추적 및 세그멘테이션 오류 원인을 파악하는 방법을 다룸

## LINUX 패키지 관리 (p.2~4)

### 패키지 관리 개요 및 우분투 패키지 특징
- **패키지 관리(Package Management)**: 새로운 소프트웨어를 설치·업데이트·삭제하는 작업이며, 핵심 역할은 패키지나 공유 라이브러리 간 **의존성(Dependency)** 문제 해결임
- **배포 형태**
  - **소스코드**: 하나의 아카이브 파일(`tar`)로 묶은 뒤 압축해 배포
  - **바이너리**: 응용프로그램, 라이브러리 파일, 버전 정보, 의존성 등 메타정보 파일을 포함해 배포
- **배포판별 패키지 파일**: Debian 계열(Debian, Ubuntu) `.deb`, RedHat 계열(RedHat, Fedora, CentOS) `.rpm`, Slackware 계열(openSUSE) `.rpm`
- **우분투 패키지의 특징**
  - 바이너리 파일로 배포되어 컴파일 불필요, 관련 디렉터리에 바로 설치됨
  - 삭제 시 관련 파일 일괄 삭제 가능하며, 기존 패키지 삭제 없이 바로 업그레이드 가능
  - 설치 상태 검증, 패키지 정보 제공, 의존성 정보를 통한 사전·일괄 설치 지원

### 패키지 관리 도구 비교
- **저수준 도구(Low-level tools)**: 실제 패키지의 설치, 업데이트, 삭제 수행
- **고수준 도구(High-level tools)**: 의존성 해결, 패키지 검색 등 기능 제공

| 배포판 계열 | 대표 배포판 | 저수준 도구 | 고수준 도구 |
|---|---|---|---|
| Debian 계열 | Ubuntu | `dpkg` | `apt-get`, `apt-cache`, `apt` |
| RedHat 계열 | Fedora, CentOS | `rpm` | `yum`, `dnf` |
| Slackware 계열 | openSUSE | `rpm` | `zypper` |

## 파일 아카이브와 압축 (p.5~8)

### 파일 아카이브 (`tar`)
- **파일 아카이브(File Archives)**: 여러 파일과 디렉터리를 하나의 파일로 묶은 것(최근에는 압축 알고리즘과 연결해 압축도 함께 수행)
- 명령 형식: `tar 기능[옵션] [아카이브 파일] 파일명` (`tar` = tape archive)

| 구분 | 항목 | 설명 |
|---|---|---|
| 기능 | `c` | 새로운 `tar` 파일 생성 |
| 기능 | `t` | `tar` 파일 내용 출력 |
| 기능 | `x` | `tar` 파일에서 원본 파일 추출 |
| 기능 | `r` | 아카이브 마지막에 새로운 파일 추가 |
| 기능 | `u` | 수정된 파일 업데이트 |
| 옵션 | `f` | 파일 지정 |
| 옵션 | `v` | 처리 중인 파일 정보 출력 |
| 옵션 | `p` | 복구 시 원래 접근 권한 유지 |
| 옵션 | `j` | `bzip2`로 압축 또는 해제 |
| 옵션 | `z` | `gzip`으로 압축 또는 해제 |

- 주요 사용 예: 생성 `tar cvf text.tar *.txt`, 확인 `tar tvf text.tar`, 추출 `tar xvf text.tar`(현재 디렉터리 위치 주의), 업데이트 `tar uvf text.tar *.txt`, 추가 `tar rvf text.tar *.dat`

### 파일 압축 (`gzip`, `bzip2`)
- 압축 알고리즘으로 대상 파일을 압축하며, 압축 시 원본 파일 이름이 변경됨
- 디렉터리를 압축하려면 먼저 `tar`로 아카이브를 생성한 뒤 압축함

| 항목 | `gzip` | `bzip2` |
|---|---|---|
| 확장자 | `.gz` | `.bz2` |
| 압축 생성 | `gzip *.txt` | `bzip2 *.txt` |
| 내용 확인 | `zcat list.txt.gz` | `bzcat list.txt.bz2` |
| 압축 해제 | `gunzip *.gz` | `bunzip2 *.bz2` |

## 소프트웨어 컴파일 (p.9~21)

### GNU C 컴파일러 (`gcc`) 및 모듈 빌드
- **GNU C 컴파일러(`gcc`)**: C/C++ 모두 컴파일 가능 (`gcc -v`로 버전 확인, `sudo apt install gcc`로 설치, C++ 전용은 `g++`)
- 기본 컴파일 시 실행 파일은 `a.out`으로 생성되며 `./a.out`으로 실행함
- **컴파일과 링크 단계**
  - 컴파일만 진행(목적 파일 `.o` 생성): `gcc -c long.c` / 다중 모듈 `gcc -c main.c copy.c`
  - 링크만 진행(실행 파일 생성): `gcc -o long long.o` / 다중 모듈 `gcc -o main main.o copy.o`
  - 컴파일·링크 동시 진행(빌드): `gcc -o long long.c` / 다중 모듈 `gcc -o main *.c`

### 헤더 파일 중복 호출 오류와 해결
- 다중 모듈에서 `main.h`와 `copy.h`가 서로 `#include`하면 순환 참조가 발생해 `error: #include nested depth 200 exceeds maximum of 200` 오류 발생
- **해결 방법 3가지**
  1. 전처리기에 중복 방지 요청: `#pragma once`
  2. 조건부 컴파일 방식 활용: `#ifndef __MAIN_H__` ~ `#define __MAIN_H__` ~ `#endif`
  3. 두 가지 방법 모두 함께 사용

### `make` 시스템과 `makefile`
- 대규모 프로그램에서는 모든 소스·헤더·목적 파일의 경로와 관계를 직접 기억해 컴파일하기 어려움
- **`make`**: 실행 파일 생성에 필요한 파일 간 상호 의존 관계를 파악해 빌드를 자동화하고, 불필요한 파일 제거를 돕는 시스템
- 실행: `make [-f 메이크 파일]` (옵션 생략 시 현재 디렉터리의 `Makefile` 또는 `makefile`을 자동 탐색)
- **기본 형식**
  ```makefile
  대상리스트: 의존리스트
      명령리스트
  ```
- **일반적인 `makefile` 구성 요소**
  - 매크로 변수: `CC`(컴파일러), `CFLAGS`(컴파일 옵션), `LDFLAGS`(링크 옵션), `LDLIBS`(링크 라이브러리 목록), `OBJS`(Object 파일 목록), `TARGET`(빌드 대상 이름)
  - 기본 타깃: `all: $(TARGET)`, `clean:`(`rm -f *.o`, `rm -f $(TARGET)`), `$(TARGET): $(OBJS)`에서 `$@`는 현재 타깃 이름을 의미함

## 소스 코드 디버깅 (p.22~29)

### GNU 디버거 (`gdb`) 개요
- **GNU debugger(`gdb`)**: 1988년 리처드 스톨먼이 개발한 GNU 기본 디버거로 C/C++, Assembly, Ada 등 12개 언어 지원
- 주요 기능: 명령 입력 방식 한 줄씩 실행, 변수 접근·수정, 함수 탐색, **중단점(Breakpoint)** 설정, 코드 **추적(Tracing)**
- **디버깅용 컴파일 및 실행**
  - 컴파일 시 반드시 `-g` 옵션 포함: `gcc -g -o long long.c`
  - 실행: `gdb [실행파일]` (예: `gdb long`), 도움말 `(gdb) help`

### 주요 `gdb` 명령어

| 분류 | 명령어 | 기능 |
|---|---|---|
| 소스 보기 | `l [줄번호]` / `l [파일명:][함수명]` | 지정된 줄 주변 또는 함수 코드 출력 (`list`) |
| 소스 보기 | `set listsize n` | `l` 명령 시 출력 줄 수 변경 (기본 `n=10`) |
| 중단점 | `b [파일:]함수명` / `b n` | 함수 시작 부분 또는 `n`번째 줄에 중단점 설정 (`break`) |
| 중단점 | `b +n` / `b -n` | 현재 줄 기준 `n`줄 이후 / 이전에 중단점 설정 |
| 중단점 | `info b` / `clear n` / `d` | 중단점 목록 출력 / `n`번째 줄 중단점 삭제 / 모든 중단점 삭제 |
| 실행·트레이스 | `r [인수]` / `c` | 프로그램 실행 (`run`) / 다음 중단점까지 계속 실행 (`continue`) |
| 실행·트레이스 | `n` / `s` | 다음 줄 실행 (`next`, 함수 건너뜀) / 다음 줄 실행 (`step`, 함수 내부 진입) |
| 실행·트레이스 | `u` / `finish` / `return` | 반복문 탈출 / 현재 함수 끝으로 이동 / 현재 함수 빠져나옴 |
| 종료 | `k` / `quit` | 프로그램 강제 종료 (`kill`) / `gdb` 종료 |
| 변수 확인 | `whatis 변수명` / `p [변수명]` | 변수 자료형 등 정보 출력 / 변수 값 출력 (`print`) |
| 변수 확인 | `p 파일명::변수명` / `p 함수명::변수명` | 해당 파일의 전역 변수 / 해당 함수의 정적 변수 출력 |
| 변수 확인 | `display [변수명]` / `info locals` | 변수 추적 목록 출력·추가 / 현재 상태의 지역 변수 출력 |

### `gdb` 활용 실습 요약
- `char *bug = NULL;` 상태에서 `strcpy(bug, "hi");`를 실행하면 `세그멘테이션 오류 (core dumped)` 발생
- `gcc -g -o test test.c`로 빌드 후 `gdb test`에서 `b 10` → `r` → `info locals` → `n`으로 단계별 추적하면 `test.c:14`의 `strcpy(bug, "hi");`에서 `SIGSEGV, Segmentation fault`가 발생함을 확인 가능함

## 시험 포인트
> [!tip] 시험
> - **배포판별 패키지 관리 도구 구분**: Debian/Ubuntu(`dpkg` vs `apt`), RedHat 계열(`rpm` vs `yum`/`dnf`), Slackware(`rpm` vs `zypper`)의 저수준·고수준 도구 매칭
> - **`tar` 기능·옵션 조합**: `c`(생성), `t`(확인), `x`(추출), `r`(추가), `u`(업데이트)와 압축 옵션 `-z`(`gzip`), `-j`(`bzip2`) 구분
> - **`gcc` 빌드 옵션**: `-c`(컴파일만, `.o` 생성), `-o`(출력 파일명 지정), `-g`(`gdb` 디버깅 정보 포함)
> - **헤더 중복 호출 해결**: `#pragma once`와 `#ifndef`~`#define`~`#endif` 조건부 컴파일
> - **`gdb` `n` vs `s` 차이**: 둘 다 한 줄씩 실행하지만, 함수 호출 시 `s`(`step`)만 함수 내부로 진입함

## 관련 노트
- [[오픈소스소프트웨어 MOC]]
- [[오픈_06_Linux_개발환경_1]]
- [[오픈_07_Linux_개발환경_2]]
- [[오픈_04_Linux_명령_1]]
- [[오픈_05_Linux_명령_2]]
