---
title: Linux 명령 2
subject: 오픈소스소프트웨어
order: 5
tags: [오픈소스소프트웨어, Linux, 사용자관리, 파일시스템]
aliases: [Linux 명령 2, 리눅스 사용자 및 파일 시스템 관리, 리눅스 부팅과 종료]
source: OpenSW_05_LINUX명령(2).pptx
---

# Linux 명령 2

상위: [[오픈소스소프트웨어 MOC]] | 이전: [[오픈_04_Linux_명령_1]] | 다음: [[오픈_06_Linux_개발환경_1]]

## 한눈에 보기
- 리눅스의 **다중 사용자 시스템(Multi-User System)** 계정·그룹 설정 파일(`/etc/passwd`, `/etc/shadow`, `/etc/group`, `/etc/gshadow`, `/etc/login.defs`)과 권한 전환(`sudo`, `su`) 개념 정리
- 사용자·그룹 생성/수정/삭제, 비밀번호 유효기간, 소유권 변경, **UID**/**EUID** 확인 등 사용자 관리 명령어 정리
- 리눅스 고유 파일 시스템(`ext1`~`4`, `XFS`), 특수 용도 가상 파일 시스템, **마운트(Mount)** 및 디스크 점검·사용량 확인 명령(`mount`, `fdisk`, `df`, `du`, `fsck`) 정리
- PC 부팅부터 리눅스 커널 초기화·`systemd` 서비스·**런 레벨(Run Level)**·종료 명령 및 주요 **데몬(Daemon)** 프로세스 정리

## LINUX 사용자 관리 개요 (p.2~9)

### 사용자 계정 관련 주요 파일
- 리눅스는 **다중 사용자 시스템(Multi-User System)**으로, 사용자 계정은 시스템 접근의 유일한 방법이자 관리자의 접근 권한 통제 수단임

| 파일 경로 | 저장 내용 |
|---|---|
| `/etc/passwd` | 사용자 계정 기본 정보 |
| `/etc/shadow` | 암호화된 사용자 비밀번호 및 만료 정책 |
| `/etc/group` | 시스템 등록 그룹 정보 |
| `/etc/gshadow` | 그룹 암호 및 관리자 정보 (리눅스만 존재) |
| `/etc/login.defs` | 사용자 계정 설정 관련 기본값 정의 |

- **`/etc/passwd` 구조**: `로그인 ID:x:UID:GID:설명:홈 디렉터리:로그인 셸` (7개 필드)
  1. **로그인 ID**: 최대 32자 허용 (8자 이내 추천)
  2. **암호 필드(`x`)**: 초기 유닉스에서 암호 저장, 현재는 `/etc/shadow` 사용
  3. **UID**: 사용자 식별 번호 (`0~999`, `65534`는 시스템 사용자용 — `0`: root, `1`: daemon, `2`: bin / 일반 사용자는 `1000`번부터 할당). 로그인 ID가 달라도 UID가 같으면 동일 사용자로 판단함
  4. **GID**: 그룹 식별 번호 (`/etc/group`에 지정)
  5. **설명**: 사용자 일반 정보
  6. **홈 디렉터리**: 절대 경로
  7. **로그인 셸**: 우분투 기본값 `/bin/bash`
- **`/etc/shadow` 구조**: `로그인 ID:암호:최종 변경일:MIN:MAX:WARNING:INACTIVE:EXPIRE:Flag` (9개 필드)
  - 암호가 `!`로 시작하면 암호 잠김 상태임
  - 최종 변경일은 `1970-01-01` 기준 일수, `MIN`/`MAX`는 암호 최소·최대 사용 기간, `WARNING`은 만료 전 경고 일수, `INACTIVE`는 만료 후 로그인 유예 일수, `EXPIRE`는 계정 만료일, `Flag`는 향후 사용 목적
- **`/etc/group` 구조**: `그룹 이름:x:GID:그룹 멤버` (멤버는 쉼표 `,`로 구분)
- **`/etc/gshadow` 구조**: `그룹 이름:그룹 암호:관리자:그룹 멤버` (관리자는 그룹 암호·멤버 변경 가능, 복수 시 쉼표 구분)
- **`/etc/login.defs` 주요 기본값**

| 항목 | 기본값 | 의미 |
|---|---|---|
| `MAIL_DIR` | `/var/mail` | 기본 메일 디렉터리 |
| `PASS_MAX_DAYS` / `PASS_MIN_DAYS` | `99999` / `0` | 암호 최대 / 최소 사용 기간 |
| `PASS_WARN_AGE` | `7` | 암호 만료 전 경고 표시 일수 |
| `UID_MIN~MAX` / `GID_MIN~MAX` | `1000~60000` | 일반 사용자 UID / GID 범위 |
| `SYS_UID_MIN~MAX` / `SYS_GID_MIN~MAX` | `100~999` / `101~999` | 시스템 계정 UID / GID 범위 |
| `USERGROUPS_ENAB` | `yes` | 계정 삭제 시 그룹 삭제 여부 |
| `ENCRYPT_METHOD` | `YESCRYPT` | 암호화 알고리즘 |

### 다른 사용자 계정으로 명령 실행 (`sudo` vs `su`)

| 명령 | 동작 방식 | 주요 사용 예 |
|---|---|---|
| `sudo [옵션] [명령]` | 현재 계정에서 다른 계정(주로 root)의 권한만 빌려 실행 | `sudo -u root mkdir dir-root2`, `sudo -i -u user1` (특정 계정 로그인) |
| `su [옵션] [-] [계정]` | 로그아웃 없이 다른 계정으로 전환 (`exit`으로 복귀) | `su` (현재 작업 디렉터리 유지), `su -` (대상 계정의 환경·홈 디렉터리로 셸 실행) |

## 사용자 관리 명령 (p.10~24)

### 사용자 계정 관리 명령
- **`useradd [옵션] 로그인ID`**: 사용자 계정 생성
  - `-m` (홈 디렉터리 생성), `-d` (홈 디렉터리 경로), `-u` (UID), `-g` (GID), `-s` (기본 셸)
  - `useradd -D`: 계정 생성 기본값 확인 (`/etc/default/useradd`에 저장 — `GROUP=100`, `HOME=/home`, `INACTIVE=-1`, `SHELL=/bin/sh`, `SKEL=/etc/skel`, `CREATE_MAIL_SPOOL=no`, `LOG_INIT=yes`)
  - `/etc/skel`: 신규 사용자 홈 디렉터리에 복사할 기본 환경 파일 위치 (`ls -a /etc/skel`로 확인)
  - `INACTIVE`가 `-1`이면 계정 잠금 비활성화, `0`이면 암호 만료와 동시에 계정 잠김
- **`adduser [옵션] 로그인ID`**: `--uid`, `--home`, `--gid`, `--shell` 등 옵션으로 사용자 계정 생성
- **`usermod [옵션] 로그인ID`**: 계정 정보 수정 (`-u` UID 변경, `-l` 로그인 계정명 변경, `-d` 홈 디렉터리 변경)
- **`passwd [옵션] [로그인ID]`**: 비밀번호 변경·관리
  - `passwd` (현재 사용자 변경), `sudo passwd user2` (지정 사용자 변경), `sudo passwd -d user2` (비밀번호 삭제), `sudo passwd` (우분투 root 초기 비밀번호 설정)
- **`chage [옵션] 로그인ID`**: 비밀번호 유효기간 확인 및 설정
  - `-l` (설정 확인), `-m` (MIN), `-M` (MAX), `-W` (WARNING), `-I` (INACTIVE), `-E` (EXPIRE, 예: `2026-12-31`)
- **`userdel [옵션] 로그인ID`**: 계정 삭제 (`-r` 옵션으로 홈 디렉터리 함께 삭제)
  - 삭제 후 홈 디렉터리 외에 남은 해당 사용자 소유 파일 제거 권장: `sudo find / -user <UID> -exec rm -r {} \; &`

### 그룹 관리 명령
- **`groupadd`** (`-g GID`) / **`addgroup`** (`--gid GID`): 그룹 생성
- **`groupmod`**: 그룹 정보 수정 (`-g` GID 변경, `-o` GID 중복 허용, `-n` 그룹명 변경)
- **`groupdel 그룹명`**: 그룹 삭제
- **`gpasswd [옵션] 그룹명`**: `/etc/group` 및 `/etc/gshadow` 관리 (`-a` 멤버 추가, `-d` 멤버 삭제, 옵션 없음은 그룹 암호 설정, `-r` 그룹 암호 제거)
- **`newgrp 그룹명`**: 현재 로그인된 사용자의 소속(기본) 그룹 변경

### 사용자 정보 및 소유권 관리 명령
- **로그인·작업 이력 확인**
  - `who`: 현재 로그인 정보 (`-H` 제목 출력, `-q` 사용자 수·계정명, `-b` 마지막 부팅 날짜·시간)
  - `w [사용자명]`: 시스템 사용자 정보 및 현재 작업 정보 출력
  - `last`: 시스템 로그인/로그아웃 이력 출력
- **UID와 EUID**
  - **UID**: 사용자가 처음 로그인할 때 사용한 계정의 UID
  - **EUID**: 현재 명령을 수행하는 주체의 UID

| 상태 | 실제 사용자 | UID | EUID |
|---|---|---|---|
| `user1` 로그인 직후 | `user1` | `1000` | `1000` |
| `su user2` 전환 후 | `user2` | `1000` | **`1001`** |

- **계정·그룹·소유권 확인 및 변경**
  - `whoami`: 현재 EUID 계정명 출력
  - `id`: UID/GID 확인 (`-u` EUID, `-n -u` EUID 이름, `-g` EGID, `-n -g` EGID 이름, `-G` 소속 전체 GID, `-n -G` 소속 전체 GID 이름)
  - `groups [사용자계정]`: 소속 그룹 목록 확인
  - `chown [옵션] 사용자계정 파일/디렉터리`: 소유자 변경
  - `chgrp [옵션] 그룹명 파일/디렉터리`: 소유 그룹 변경

## LINUX 파일 시스템 개요 (p.25~29)

### 파일 시스템 개념 및 지원 종류
- **파일 시스템(File System)**: 파일과 디렉터리의 집합을 구조적으로 관리하는 체계 (`/proc/filesystems`에서 지원 목록 확인)

| 파일 시스템 | 기능 |
|---|---|
| `ext1~4`, `xfs` | 리눅스 고유 디스크 기반 파일 시스템 |
| `msdos` / `vfat` / `ntfs` | MS-DOS / 윈도 95·98·NT / 윈도 NTFS 지원 |
| `iso9660` | CD-ROM, DVD 표준 파일 시스템 (읽기 전용) |
| `nfs` | 원격 서버 디스크 연결 (**Network File System**) |
| `ufs` / `sysv` | 유닉스 표준 / 유닉스 시스템 V 지원 |
| `hpfs` / `hfs` | HPFS / Mac HFS 지원 |

### 리눅스 고유 디스크 기반 파일 시스템

| 종류 | 출시/공개 | 주요 특징 및 최대 크기 |
|---|---|---|
| `ext` (`ext1`) | 1992.4 | Extended File System, 최대 2GB, 파일명 255B. inode update·단편화(fragmentation) 문제로 현재 미사용 |
| `ext2` | 1993.1 | `ext` 문제 대부분 해결, 이론상 최대 32TB |
| `ext3` | 2001.11 | `ext2` 호환, **저널링(Journaling)** 도입으로 복구 기능 강화, 블록 크기에 따라 최대 2~32TB |
| `ext4` | 2008.12 | `ext2`/`ext3` 호환, 4KB 블록 그룹 관리, 최대 1EB(1,024PB) 이상 볼륨·16TB 이상 파일 지원 |
| `XFS` | 1993 개발 / 2000 GPL | 실리콘그래픽스 개발 고성능 저널링(2001 리눅스 이식), 64bit 파일 시스템으로 최대 16EB 지원 |

### 특수 용도 가상 파일 시스템

| 파일 시스템 | 기능 및 특징 | 관련 경로 |
|---|---|---|
| `swap` | 스왑 영역 관리 (우분투 17.04부터 스왑 파일 시스템 대신 스왑 파일 사용) | - |
| `tmpfs` | 임시 파일 시스템(temporary), 메모리에 저장하며 재시작 시 내용 소멸 | `/run` |
| `proc` | 프로세스 파일 시스템(process), 커널의 현재 상태를 나타내는 파일 제공 | `/proc` |
| `ramfs` | RAM 디스크 지원, 고속 처리 목적 | - |
| `rootfs` | 루트 파일 시스템(root), 시스템 초기화 및 관리 내용 관리 | `/` |

### 파일 시스템 마운트
- **마운트(Mount)**: 파일 시스템을 디렉터리 계층 구조의 특정 디렉터리에 연결하는 것
- **마운트 포인트(Mount Point)**: 파일 시스템이 연결되는 디렉터리
- **`/etc/fstab`**: 리눅스 부팅 시 자동으로 마운트할 파일 시스템을 설정하는 파일 (`<file system> <mount point> <type> <options> <dump> <pass>` 형식)

## 파일 시스템 관련 명령 (p.30~33)

### 마운트 및 해제
- **`mount [옵션] [장치명 또는 마운트 포인트]`**: 현재 마운트 정보 출력 또는 마운트 설정
  - 예: `mount /dev/sdb1 /mnt` (`/dev/sda1`의 `/mnt` 아래에 `/dev/sdb1`의 파일 계층 연결), `mount -t iso9660 /dev/cdrom /mnt/cdrom`
- **`umount [옵션] 장치명 또는 마운트 포인트`**: 마운트 해제 (`umount /dev/sdb1` 또는 `umount /mnt`)

### 디스크 파티션·사용량·점검 명령

| 명령 | 용도 | 주요 옵션 및 예시 |
|---|---|---|
| `fdisk` | 디스크 파티션 생성·삭제·조회 | `sudo fdisk -l /dev/sda` |
| `df` | 파일 시스템별 디스크 사용량 확인 | `-a`(전체), `-k`(KB), `-m`(MB), `-h`(읽기 쉬운 단위), `-Th`(파일 시스템 종류 포함) |
| `du` | 디렉터리·사용자별 디스크 사용량 확인 | `-s`(총합), `du -sh ~oss` |
| `fsck` | 파일 시스템 점검 및 자동복구 | `-f`(강제 검사), `-fa`(강제 검사 및 자동복구) |
| `e2fsck` | 확장 파일 시스템(`ext2`, `ext3`, `ext4`) 전용 점검 | `sudo e2fsck -f /dev/sda1` |
| `badblocks` | 디스크 배드 블록 검사 | `-v`(자세히 출력), `-o bad.out`(결과 파일 저장) |

> [!warning] 주의
> 새로운 디스크를 추가하지 않은 상태에서 `fdisk`로 기존 파티션을 변경하면 시스템 오류가 발생함

## LINUX 부팅과 종료 (p.34~40)

### 리눅스 부팅 과정
- 전체 흐름: `[PC booting]` **Power ON** → **ROM BIOS** → `[LINUX booting]` **Boot Loader** → **Kernel Initialization** → **systemd Service** → **login prompt**

1. **ROM-BIOS(Basic Input/Output System) 단계**
   - 하드웨어 검사(메모리·디스크·키보드 등) → CMOS 부팅 순서에 따라 부팅 장치 선택 → 부팅 장치 첫 섹터에서 **MBR** 512B를 읽어 메모리 적재 → MBR에서 OS 위치 식별 후 **Boot Loader** 적재
2. **Boot Loader 단계**
   - 다중 OS 설치 시 선택 메뉴 제공, 리눅스 커널(`/boot/vmlinuz-버전명`)을 메모리에 로딩
   - `/boot/vmlinuz`는 실제 로드될 커널의 링크 파일, `/boot/vmlinuz.old`는 이전 커널 링크 파일
   - 대표 부트 로더: **GRUB(Grand Unified Boot loader)**, **LILO(LInux Loader)**
3. **Kernel Initialization 단계**
   - 연결된 장치(메모리·디스크·키보드·마우스 등) 검사
   - 기본 프로세스와 스레드 생성 (`ps -ef`에서 PID가 낮고 대괄호 `[]`로 표시 — 예: PID `1` `systemd`, PID `2` `[kthreadd]`)
4. **systemd Service 단계**
   - 우분투에서 기존 `init` 스크립트를 대체하여 각종 서비스(**데몬(Daemon)**) 실행 (`/etc/init.d` 스크립트 실행)
   - 실행 과정 확인: `dmesg` 또는 `/var/log/bootstrap.log`, 서비스 목록 확인: `sudo systemctl -a`

### init 프로세스 런 레벨
- **런 레벨(Run Level)**: 시스템 실행 단계를 7개로 구분하여 단계별 셸 스크립트를 실행하는 체계. `/etc/rc<N>.d`의 파일은 `/etc/init.d` 스크립트의 심벌릭 링크임

| 런 레벨 | 의미 | 관련 스크립트 위치 |
|---|---|---|
| `0` | 시스템 종료 | `/etc/rc0.d` |
| `1`, `S` | 응급복구 모드 (단일 사용자 모드) | `/etc/rc1.d`, `/etc/rcS.d` |
| `2`, `3`, `4` | 다중 사용자 모드 | `/etc/rc2.d` ~ `/etc/rc4.d` |
| `5` | 그래피컬 다중 사용자 모드 | `/etc/rc5.d` |
| `6` | 재시작 | `/etc/rc6.d` |

### 리눅스 시스템 종료 방법
- `sudo shutdown now` / `sudo init 0` (런 레벨 0 또는 6 전환) / `systemctl isolate poweroff.target` / `reboot -p` / `halt -p` / `poweroff -p` / 전원 끄기

### 데몬 프로세스
- 모든 데몬의 조상은 **`systemd`**(`pstree`로 구성 확인)와 **커널 스레드 데몬**(`ps -eF`에서 `[]`로 표시)임

| 데몬 | 기능 | 데몬 | 기능 |
|---|---|---|---|
| `atd` | 특정 시간 예약 명령 실행 | `smtpd` | 메일 전송 서비스 |
| `crond` | 주기적 예약 명령 실행 | `popd` | 기본 편지함 서비스 |
| `dhcpd` | 동적 IP 주소 부여 | `routed` | 라우팅 테이블 서비스 |
| `httpd` | 웹 서비스 | `smb` | 삼바(Samba) 서비스 |
| `lpd` | 프린트 서비스 | `syslogd` | 로그 기록 서비스 |
| `nfs` | 네트워크 파일 시스템 | `sshd` | 원격 보안 접속 서비스 |
| `named` | DNS 서비스 | `ftpd` | 파일 송수신 서비스 |
| `sendmail` | 이메일 서비스 | `ntpd` / `in.telnetd` | 시간 동기화 / 원격 접속 |

## 시험 포인트
> [!tip] 시험
> - `/etc/passwd`(7필드)와 `/etc/shadow`(9필드)의 각 필드 의미, 일반 사용자 UID 시작 번호(`1000`), UID가 같으면 로그인 ID가 달라도 동일 사용자로 인식하는 점
> - `su`와 `su -`의 차이(환경 변수·홈 디렉터리 전환 여부), `UID`와 `EUID`의 변화(`su` 전환 시 EUID만 변경)
> - `useradd -D` 기본값 파일(`/etc/default/useradd`)과 `/etc/skel` 역할, `userdel` vs `userdel -r` 차이
> - `ext2` → `ext3`(저널링 도입) → `ext4`(1EB 볼륨) 및 `XFS`(16EB) 비교, 가상 파일 시스템(`tmpfs`, `proc`, `rootfs`, `swap`, `ramfs`) 역할과 경로
> - `df`(파일 시스템별 사용량) vs `du`(디렉터리·사용자별 사용량), `/etc/fstab`의 용도
> - 부팅 6단계 순서(Power ON → ROM BIOS → Boot Loader → Kernel Initialization → systemd Service → login prompt) 및 런 레벨(`0`: 종료, `1/S`: 단일 사용자, `3`: 다중 사용자, `5`: GUI 다중 사용자, `6`: 재시작)
> - 커널 스레드 데몬 식별법(`ps -eF`에서 `[]`로 표시)과 주요 데몬(`atd` vs `crond`, `named`, `sshd`, `syslogd`, `ntpd`) 매칭

## 관련 노트
- [[오픈소스소프트웨어 MOC]]
- [[오픈_03_Linux_개요]] — 리눅스 구조 및 기본 개념
- [[오픈_04_Linux_명령_1]] — 이전 장 기본 명령어 및 권한/파일 조작
- [[운영_03_프로세스_및_스레드]] — 커널 프로세스·스레드(`PID`, 데몬) 개념 연계
- [[운영_10_입출력_및_저장장치]] — 디스크·파티션·파일 시스템 저장장치 구조 연계
