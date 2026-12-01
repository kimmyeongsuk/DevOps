# DevOps 12주차: 깃허브 액션 (GitHub Actions)

> **핵심 목표**: CI와 CD의 차이를 이해하고, 코드 푸시나 PR(Pull Request) 시 린트(Lint)·테스트·도커 이미지 빌드·GHCR 게시를 자동화하는 GitHub Actions 워크플로 구조를 익힙니다. 또한 브랜치 보호 규칙을 결합하여 오류가 있는 코드가 `main` 브랜치에 병합되는 것을 원천 차단합니다.

---

## 1. CI/CD 개요 및 파이프라인 구조

### CI와 CD의 차이
| 구분 | 풀네임 | 핵심 역할 및 목적 |
| :--- | :--- | :--- |
| **CI** | **Continuous Integration**<br>(지속적 통합) | 코드를 합칠 때마다 자동으로 검사·테스트·빌드하여 오류를 조기 발견 *(※ CI 자체는 검사만 수행하며, 머지 차단은 브랜치 보호 규칙이 담당)* |
| **CD** | **Continuous Delivery**<br>(지속적 제공) | 검증을 통과한 결과물을 언제든 배포 가능한 상태로 유지 *(운영 반영 시 수동 승인 포함 가능)* |
| **CD** | **Continuous Deployment**<br>(지속적 배포) | 검증을 통과한 변경 사항을 운영 환경(쿠버네티스 등)까지 자동으로 배포 반영 |

### 전체 파이프라인 흐름
```text
[코드 푸시 / PR] ──▶ [1. 소스 체크아웃] ──▶ [2. 검사(Lint) & 테스트] ──▶ [3. 이미지 빌드] ──▶ [4. GHCR 푸시] ──▶ [5. K8s 배포(CD)]
                       └────────────────────────────── CI 영역 ──────────────────────────────┘     └─── 다음 주(ArgoCD) ───┘
```
* **중단 원칙**: 위 단계 중 하나라도 실패하면 즉시 실행을 멈추며, 오류가 포함된 이미지가 레지스트리에 게시되지 않음

---

## 2. GitHub Actions 핵심 구성 요소

워크플로(`.github/workflows/*.yml`)는 **언제(`on`) → 어디서(`runs-on`) → 무엇을(`steps`)** 순서로 읽습니다.

* **Workflow**: `.github/workflows/` 디렉터리 아래에 작성하는 YAML 자동화 지시서 파일
* **Trigger (`on`)**: 워크플로를 실행할 조건 (`push`, `pull_request`, `workflow_dispatch` 수동 실행 등)
* **Job**: 독립된 새 가상 서버에서 실행되는 작업 단위 (여러 Job은 기본 병렬 실행되며 `needs`로 순서 지정 가능)
* **Runner (`runs-on`)**: 워크플로가 실제로 실행되는 서버 환경 (예: `ubuntu-latest`, Public 저장소는 무료 제공)
* **Step**: Job 내부에서 순차적으로 실행되는 개별 단계
  * **`uses`**: 미리 만들어진 외부 액션(부품) 재사용 (예: `actions/checkout@v7`, `docker/build-push-action@v7`)
  * **`run`**: 셸 명령어를 직접 실행
* **성공/실패 판정 기준 (Exit Code)**: 화면 출력 내용이 아니라 명령어의 **종료 코드(`$?`)**로만 판단
  * `0`: 성공 (**초록 ✓**) → 다음 단계 진행
  * `0` 이외의 값 (`1`, `22` 등): 실패 (**빨간 X**) → 즉시 중단

### 주요 표현식 (`${{ }}`) 및 인증
* `${{ github.actor }}`: 워크플로 실행을 트리거한 사용자 아이디
* `${{ github.repository_owner }}`: 저장소 소유자 아이디
* `${{ github.event_name }}`: 실행 이벤트 종류 (`push`, `pull_request` 등)
* `${{ github.ref }}`: 실행된 브랜치 참조 경로 (`main` 푸시 시 `refs/heads/main`)
* `${{ secrets.GITHUB_TOKEN }}`: 깃허브가 워크플로 실행마다 자동 발급하고 종료 시 만료시키는 임시 토큰 *(Docker Hub와 달리 `ghcr.io`는 별도 시크릿 생성 없이 이 토큰으로 바로 로그인 가능)*

---

## 3. 코드 검증 3단계 & 이미지 태깅 전략

### 문법 검사 vs 린트 vs 테스트
| 구분 | 문법 검사 (`compileall`) | 린트 (`ruff`) | 단위 테스트 (`unittest`) |
| :--- | :--- | :--- | :--- |
| **확인 질문** | *"파이썬이 코드를 읽을 수 있는가?"* | *"읽히지만 실행 시 버그 가능성이 있는가?"* | *"코드가 의도한 기능대로 동작하는가?"* |
| **코드 실행 여부** | 실행 안 함 (정적 분석) | 실행 안 함 (정적 분석) | **실제 함수 호출 및 실행** |
| **잡아내는 오류 예시** | `def broken(:` (괄호 누락) | `print(APP_TITL)` (정의되지 않은 변수 오타) | `/healthz`가 `200` 대신 `500` 반환 |
| **실행 속도** | 매우 빠름 | 빠름 | 상대적으로 느림 |

* **배치 원칙**: 비용이 적고 속도가 빠른 검사(Lint)를 먼저 배치하고, 통과 시 테스트(Unit Test)와 이미지 빌드를 수행하여 실패를 조기에 발견함
* **로그 읽는 법**: 에러 발생 시 로그의 **맨 아래에서부터 위로** 올라가며 첫 번째 오류 줄(`파일명:줄번호:칸`)과 원인을 확인

### 도커 이미지 태깅 전략 (`docker/metadata-action`)
* **`latest` 태그만 쓰면 안 되는 이유**: 새 빌드마다 계속 덮어써지므로 장애 발생 시 어제 버전의 이미지를 식별하거나 `rollout undo`로 롤백하기 어려움
* **권장 전략**: `type=sha, format=short`를 사용해 **7자리 커밋 해시(예: `fe9db50`)**로 태그를 부여하여 특정 커밋과 이미지를 1:1로 추적 가능하게 유지 (`latest`는 기본 브랜치일 때만 보조로 생성)
* **PR 조건 처리**: PR 단계에서는 코드 검증과 빌드만 수행하고 레지스트리 푸시(`push:`)는 생략하며, `main` 브랜치에 머지(push)되었을 때만 `ghcr.io`에 이미지를 게시함

---

## 4. 브랜치 보호 규칙 (Branch Protection)

> CI가 오류를 찾아내더라도 보호 규칙이 없으면 깨진 코드를 `main`에 그대로 머지할 수 있습니다. CI와 브랜치 보호 규칙이 결합되어야 비로소 `main` 브랜치를 안전하게 지킬 수 있습니다.

* **설정 경로**: 저장소 `Settings` → `Rules` → `Rulesets` (또는 `Branches` → Classic rule)
* **핵심 규칙 2가지**:
  1. **Require a pull request before merging**: `main` 브랜치에 직접 `git push`하는 것을 차단하고 반드시 PR을 거치도록 강제
  2. **Require status checks to pass (`build`)**: GitHub Actions의 `build` 작업이 초록 ✓(성공) 상태가 되기 전까지 PR의 **Merge 버튼을 비활성화**
* **보호 규칙 적용 후 작업 및 과제 제출 흐름**:
  ```bash
  git switch -c <작업브랜치>            # 1. 새 브랜치 생성 및 작업
  git push -u origin <작업브랜치>       # 2. 원격 브랜치 푸시
  gh pr create --fill                  # 3. PR 생성 (자동으로 CI 검사 실행)
  gh pr checks --watch                 # 4. 모든 검사 통과(초록 ✓) 확인
  gh pr merge --squash --delete-branch # 5. 스쿼시 머지 및 브랜치 삭제
  git switch main && git pull --ff-only # 6. 로컬 main 동기화 (태그는 머지된 main에 생성)
  ```

---

## 5. 주요 트러블슈팅 FAQ

| 증상 | 주요 원인 | 해결 및 확인 방법 |
| :--- | :--- | :--- |
| **`Actions` 탭에 워크플로가 안 보임** | 파일 경로가 `.github/workflows/`가 아니거나 확장자 오류 | 루트 경로의 `.github/workflows/*.yml` 위치 확인 |
| **`No module named 'app'`** | `defaults.run.working-directory: guestbook` 누락 | 워크플로 상단 `defaults` 설정 확인 |
| **`NO TESTS RAN` 실패** | 테스트 파일명이 `test_`로 시작하지 않거나 경로 불일치 | `guestbook/tests/test_app.py` 파일명 및 위치 확인 |
| **빌드/푸시 단계 `403 denied`** | GHCR 패키지에 해당 저장소의 쓰기 권한이 연결되지 않음 | GitHub `Packages` → `Package settings` → `Manage Actions access`에서 저장소 `Write` 권한 추가 |
| **PR 머지 후에도 이미지가 안 올라감** | `on.push.paths` 조건에 해당하지 않는 파일만 수정됨 | `gh run list`로 실행 여부 및 `paths` 설정 확인 |
| **Settings에서 `build` 체크가 안 보임** | 해당 워크플로가 저장소에서 한 번도 실행된 적이 없음 | 먼저 PR을 생성해 워크플로를 1회 실행한 뒤 규칙 설정 |
