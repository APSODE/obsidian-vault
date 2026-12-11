---
title: GIT 개요
subject: 오픈소스소프트웨어
order: 9
tags: [오픈소스소프트웨어, Git, 버전관리, DVCS]
aliases: [Git 개요, GIT 개요, 버전 관리 시스템]
source: OpenSW_09_GIT개요.pptx
---

# GIT 개요

상위: [[오픈소스소프트웨어 MOC]] | 이전: [[오픈_08_Linux_개발환경_3]]

## 한눈에 보기
- **버전 관리 시스템(VCS, Version Control System)**의 개념과 3가지 형태(Local, Centralized, Distributed) 및 SVN과 Git의 차이를 다룸.
- **Git**의 탄생 배경, 스냅샷 기반 데이터 관리, SHA-1 해시 무결성, 파일의 3가지 상태(Committed·Modified·Staged) 및 생명주기를 정리함.
- `git config`, `git init`, `git clone`, `git status`, `git add`, `git diff`, `git commit`, `git rm`, `git mv` 등 핵심 CLI 명령어 사용법을 다룸.
- `git log`의 다양한 출력 포맷(`--pretty`, `--graph`)과 조건 검색 옵션을 정리함.

## 소스코드 버전 관리 (p.3~9)
- **버전 관리(Version Control, Revision Control, Source Control)**: 동일한 정보에 대한 여러 버전을 관리하며, 시간적으로 변경 사항과 작업자를 추적하고 숫자·문자로 '버전'을 부여해 구분함.
- **소프트웨어 버전 관리(Software Version Management)**: 주로 소스 코드만을 대상으로 특정 시점 및 변경 추적, 협업용 코드 공유, 접근 통제 등을 수행함.
- **소프트웨어 버전 관리 시스템(SVM) 종류**: Git, SVN(Subversion), Mercurial, Bazaar 등이 있으며, Git이 가장 많이 사용됨.
  - Google Trends(전 세계, 지난 5년 평균 관심도): Git `77` vs SVN·Mercurial·Bazaar 각 `1`.
  - 네이버 월간 검색수(2026년 11월 기준): 깃허브 `37,200`, github `28,700`, git `3,600`, 깃 `2,330`, 깃허브 사용법 `2,300`, gitlab `890`, 깃랩 `470`, bitbucket `90`.

### VCS 형태 비교
| 형태 | 구조 및 동작 방식 | 특징 및 한계 | 예시 |
|---|---|---|---|
| **Local VCS** | 로컬 컴퓨터 내 디렉터리 기반 파일 시스템이나 DB에 변경분(patch-set) 저장 | 오직 로컬에서만 버전 관리 가능, **협업 불가** | - |
| **Centralized VCS(중앙 집중형, CVCS)** | 중앙 서버에 저장소(CVCS DB)를 두고 클라이언트 요청으로 patch-set 관리 | 중앙 서버 장애 시 협업 불가 | SVN |
| **Distributed VCS(분산형, DVCS)** | 클라이언트와 서버 모두에 저장소(VCS DB)를 두고 동기화(sync)로 관리 | 원격 저장소 접근 불가 시에도 **오프라인 작업 가능** | Git |

### SVN vs. Git
| 구분 | SVN (Subversion) | Git |
|---|---|---|
| 모델 | 중앙 집중 모델 | 분산 개발 모델 |
| 적합 규모 | 소규모 시스템 개발에 적합 | 대규모 시스템 개발에 적합 |
| 기능 및 조작 | 간단한 기능과 간편한 조작 | 높은 오픈 소스 활용과 다양한 기능 |
| 작업 흐름 | 파일 → `commit` → 원격 저장소 | 파일 → `commit` → 로컬 저장소 → `push` → 원격 저장소 |
| 단점 및 주의점 | 브랜치 병합 작업 부담 큼, 서버 지속 관리 필요, 안정된 네트워크 환경 필요 | 커밋 시 메시지 필수, 사설 저장소 이용 비용 발생, 사용법 학습 필요 |

## Git 기초 (p.10~19)
- **Git 역사**: 2002년부터 리눅스 커널 관리에 무료로 쓰던 상용 DVCS **BitKeeper**가 2005년 유료화를 요청하며 관계가 틀어지자, 리누스 토발즈(Linus Torvalds)가 직접 개발함.
- **Git 개발 목표**: 빠른 속도, 단순한 구조, 비선형적 개발(수천 개의 동시 다발적 브랜치), 완벽한 분산, Linux 커널 같은 대형 프로젝트에 유용할 것(속도·데이터 크기 측면).
- **GitHub(깃허브)**: 자체 구축이 아닌 빌려 쓰는 클라우드 방식의 VCS. 오픈 소스는 일정 부분 무료 저장 가능하며, 아닐 경우 유료 사용.

### 데이터 관리 및 무결성
- **스냅샷(Snapshot) 방식 데이터 관리**:
  - 기존 VCS: 각 파일의 변화를 시간순으로 **차이($\Delta$)**만 저장함.
  - Git: 파일 시스템의 **스냅샷**으로 취급하여 매 버전마다 전체 상태를 기록(변경되지 않은 파일은 이전 상태를 그대로 참조).
- **로컬 중심 실행**: 프로젝트의 모든 히스토리가 로컬 디스크에 존재해 거의 모든 명령을 로컬에서 실행함 → 히스토리 조회 및 명령 실행 속도가 빠르고 오프라인 커밋 가능.
  - 기본 흐름: `파일` —(`commit`)→ `로컬 저장소` —(`push`)→ `원격 저장소` / `원격 저장소` —(`fetch`)→ `로컬 저장소` —(`merge`)→ `파일` / `원격 저장소` —(`pull`)→ `파일`.
- **데이터 무결성**: 저장 데이터에 **SHA-1 해시값**으로 40자 길이의 16진수 문자열 체크섬 생성(예: `24b9da6552252987aa493b52f8696cd6d3b00373`). Git은 파일 이름이 아닌 해시로 저장하며, 명령 실행 시 앞 **6자리**만 사용해도 식별 가능.

### 파일의 세 가지 상태와 영역
| 영역 | 설명 | 주요 동작 |
|---|---|---|
| **Working Directory** | 프로젝트의 특정 버전을 가져와 워킹 트리 생성 | `checkout`으로 가져오고 파일 수정(`modify`) |
| **Staging Area (Index)** | 곧 커밋할 파일에 대한 정보 저장 | `stage fixes` (`git add`)로 등록 |
| **.git directory (Repository)** | 프로젝트의 메타데이터와 객체 데이터베이스 저장 | `commit`으로 영구 스냅샷 저장 |

- **파일의 3가지 상태**: **Committed**(로컬 DB에 안전하게 저장됨), **Modified**(수정했으나 아직 커밋하지 않음), **Staged**(수정 파일을 곧 커밋할 것이라고 표시함).
- **스냅샷 생성 단계**: 원본 파일 → `Modified` → `Staged` → `Committed`.
- **Git File Lifecycle**:
  - **Untracked**(관리 대상 아님) —(`Add the file`)→ **Staged**
  - **Unmodified**(수정하지 않음) —(`Edit the file`)→ **Modified** —(`Stage the file`)→ **Staged** —(`commit`)→ **Committed** (및 **Unmodified**로 복귀)
  - **Unmodified** —(`Remove the file`)→ **Untracked**
  - *Tracked Files*(관리 대상 파일): `Unmodified`, `Modified`, `Staged` 상태의 파일.

### Git 핵심 용어
| 용어 | 설명 |
|---|---|
| **storage(저장소)** | 변경 이력 관리 대상 파일·디렉터리 저장소 (Local Storage / Remote Storage) |
| **branch** | 병렬로 진행되는 여러 버전 관리를 위한 분기점 (독립 버전 관리 가능) |
| **checkout** | 현재 작업 중인 워킹 트리의 일부 혹은 전체를 업데이트하는 것 (`clone`과 동일) |
| **commit** | 파일 추가·변경 내용을 storage에 저장하는 작업 |
| **push** | 파일 추가·변경 내용을 remote storage에 업로드 |
| **fetch** | remote storage에서 branch의 head ref를 가져오는 것 |
| **merge** | 현재 작업 중인 branch에 다른 branch를 합치는 것 |
| **fast-forward** | `master` branch의 내용을 다른 branch의 최신 내용으로 업데이트하는 작업 |
| **pull** | branch의 내용을 `fetch`한 후 `merge`하는 것 |
| **head / HEAD** | `head`: branch의 제일 앞 commit을 가리키는 레퍼런스 / `HEAD`: 현재 branch를 지칭 |
| **index** | 변경 내역이 포함된 파일들의 모음 (`stage area`로 명칭 변경 추세) |
| **rebase** | 현재 branch를 다른 branch의 head로 이동시키는 것 |

## Git 설치·설정 및 저장소 생성 (p.20~26)
- **설치 환경**:
  - **CLI**: Git의 모든 기능 지원 (Terminal, cmd, PowerShell 등).
  - **GUI**: 편리성을 고려해 CLI 일부 기능만 제공 (`gitk`, Sourcetree 등).
  - Linux(Ubuntu) 설치: `sudo apt install git`.

### Git 최초 설정 (`git config`)
| 설정 파일 위치 | 옵션 | 적용 범위 |
|---|---|---|
| `/etc/gitconfig` | `git config --system` | 시스템의 모든 사용자와 모든 저장소 |
| `~/.gitconfig`, `~/.config/git/config` | `git config --global` | 특정 사용자 |
| `.git/config` | (옵션 없음) | 특정 저장소에만 적용 |

- **필수 설정 및 확인 명령어**:
  - 사용자 정보: `git config --global user.name "<영문이름>"`, `git config --global user.email "<개인 이메일>"`
  - 기본 편집기: `git config --global core.editor vi`
  - 설정 확인: `git config --list`, `git config user.name`
  - 도움말: `git help <명령>`, `git <명령> --help`, `man git-<명령>`.

### 저장소 생성 및 `.git` 디렉터리 구조
- **기존 디렉터리를 저장소로 초기화**: `git init` 실행 시 `.git/` 디렉터리 생성 → `git add *.c` 후 `git commit -m 'initial project version'`으로 초기 커밋.
- **기존 저장소 복제**: `git clone <URL> [로컬 디렉터리명]`으로 다른 프로젝트의 소스 코드와 히스토리를 모두 받아옴.
- **`.git` 디렉터리 구성**:
  - `HEAD`: 체크아웃된 브랜치(스냅샷의 시작 포인트 역할)
  - `branches/`: 브랜치 정보 저장
  - `config`: 해당 저장소 전용 환경 설정 파일
  - `description`: GitWeb 프로그램에서만 사용
  - `index`: Staging Area 정보 저장 (초기에는 존재하지 않음)
  - `hooks/`: 클라이언트·서버 훅 저장 (초기에는 `.sample` 존재)
  - `objects/`: Git 객체(object)가 저장되는 데이터베이스 디렉터리
  - `refs/`: commit object의 포인터 저장
  - `logs/`: `commit` 명령 시 생성되며 `git log`로 조회.

## Git 파일 관리 및 변경 이력 추적 (p.27~39)
- **상태 확인**: `git status` (저장소 외부에서 실행 시 `fatal` 오류), 짧은 요약 출력은 `git status -s` (`M`: 수정됨, `A`: 새로 추가됨).
- **추적 및 스테이징**: `git add <파일>`로 Untracked 파일을 추적하거나 Modified 파일을 Staging Area에 등록함.
  - 이미 Staged 상태인 파일을 다시 수정하면 Staged와 Modified 두 상태에 동시에 표시되며, 최신 수정본을 반영하려면 `git add`를 다시 실행해야 함.
  - 스테이지 제외: `git restore --staged <file>` / 작업 디렉터리 변경 무시: `git restore <file>`.
- **관리 대상 제외 (`.gitignore`)**: 로그 파일이나 빌드 임시 파일 패턴을 기술함.
  - `/build/`: `build` 디렉터리 모두 제외
  - `*~`: `~`로 끝나는 모든 파일 제외
  - `*.[oa]`: 확장자가 `.o` 또는 `.a`인 파일 제외
  - `!lib.a`: 확장자 `.a` 중 `lib.a` 파일은 예외적으로 포함.
- **변경 내용 상세 비교 (`git diff`)**:
  - `git diff`: Working Directory와 Staging Area 비교.
  - `git diff --staged`: 저장소(커밋된 내용)와 Staging Area 비교.
- **커밋 (`git commit`)**:
  - `git commit`: 기본 편집기가 열리며 메시지 입력 (`#` 시작 줄은 무시, 메시지 미입력 시 커밋 중지).
  - `git commit -m "메시지"`: 인라인으로 메시지 입력.
  - `git commit -a -m "메시지"`: Tracked 파일의 `git add` 과정을 생략하고 자동 커밋.

> [!warning] 주의
> `git commit -a` 옵션은 커밋할 필요 없는 파일까지 함께 커밋될 수 있어 주의해야 함(슬라이드 기준: `.gitignore`도 무시하고 전체 커밋되므로 권장하지 않음).

- **파일 삭제 (`git rm`)**:
  - `git rm <파일>`: Staging Area와 **실제 작업 디렉터리에서 모두 삭제**됨.
  - `git rm -f <파일>`: 스테이징된 변경 사항이 있을 때 강제 삭제.
  - `git rm --cached <파일>`: 실제 파일은 유지하고 Staging Area에서만 삭제(추적 해제).
- **파일 이름 변경 (`git mv`)**:
  - `git mv README README.md`는 아래 3개 명령을 한 번에 수행하는 단축 명령임:
    ```bash
    mv README README.md
    git rm --cached README
    git add README.md
    ```

## 커밋 히스토리 조회 (`git log`) (p.40~45)
- `git log`: 저장소의 커밋 히스토리를 시간순(최신순)으로 출력. 기본 출력 항목은 **SHA-1 checksum**, **Author**, **Commit date**, **Commit message**임.

### 주요 출력 옵션
| 옵션 | 설명 |
|---|---|
| `-p` | 각 커밋의 `diff` 결과를 함께 출력 |
| `-<개수>` (또는 `-n`) | 최근 지정한 개수만큼의 커밋만 조회 (예: `git log -p -2`) |
| `--stat` | 각 커밋의 파일별 변경 통계(추가/삭제 줄 수) 출력 |
| `--pretty=oneline` | 각 커밋을 한 줄로 출력 |
| `--pretty=short` / `full` / `fuller` | 표시할 항목의 상세도를 선택해 출력 |
| `--pretty=format:"..."` | 지정 포맷으로 커스터마이징 출력 (파싱에 유용) |
| `--graph` | 브랜치와 머지 히스토리를 ASCII 그래프로 출력 |

### `--pretty=format` 주요 지정자
| 지정자 | 설명 | 지정자 | 설명 |
|---|---|---|---|
| `%H` / `%h` | 커밋 해시 / 짧은 커밋 해시 | `%ad` / `%ar` | 저자 시간 / 저자 상대적 시간 |
| `%T` / `%t` | 트리 해시 / 짧은 트리 해시 | `%cn` / `%ce` | 커미터 이름 / 커미터 이메일 |
| `%P` / `%p` | 부모 해시 / 짧은 부모 해시 | `%cd` / `%cr` | 커미터 시간 / 커미터 상대적 시간 |
| `%an` / `%ae` | 저자 이름 / 저자 메일 | `%s` | 커밋 요약(메시지) |

### 조회 범위 제한 (조건 검색)
| 옵션 | 설명 |
|---|---|
| `-n` | 최근 `n`개의 커밋만 조회 |
| `--since`, `--after` | 명시한 날짜 이후의 커밋만 조회 |
| `--until`, `--before` | 명시한 날짜 이전의 커밋만 조회 |
| `--author` | 입력한 저자의 커밋만 조회 |
| `--committer` | 입력한 커미터의 커밋만 조회 |
| `--grep` | 커밋 메시지 안의 텍스트 검색 |
| `-S[검색어]` | 커밋 변경 내용(코드) 안의 텍스트 검색 |
| `--no-merges` | 머지 커밋을 제외하고 조회 |

## 시험 포인트
> [!tip] 시험
> - **CVCS(SVN) vs DVCS(Git)**: 중앙 서버 장애 시 오프라인 작업 가능 여부, 스냅샷 vs 차이($\Delta$) 저장 방식 비교.
> - **파일의 3가지 상태 및 3가지 영역**: `Working Directory` ↔ `Staging Area(Index)` ↔ `.git directory(Repository)`와 `Modified` → `Staged` → `Committed` 흐름.
> - **`git diff` vs `git diff --staged`**: 무엇과 무엇을 비교하는지 정확히 구분.
> - **`git rm` vs `git rm --cached`**: 실제 작업 디렉터리 파일 삭제 여부 차이.
> - **`git mv`의 내부 동작**: `mv` + `git rm --cached` + `git add` 3단계와 동일함.
> - **`git log` 조건 검색 옵션**: `--grep`(커밋 메시지 검색) vs `-S`(변경 내용 검색) 구분, `pull` = `fetch` + `merge` 관계.

## 관련 노트
- [[오픈소스소프트웨어 MOC]]
- [[오픈_01_OSS_개요]]
- [[오픈_03_Linux_개요]]
- [[오픈_08_Linux_개발환경_3]]
