# DevOps 개인 프로젝트: Guestbook CI/CD & GitOps 파이프라인 구축

---

## 1. 전체 아키텍처 (CI/CD & GitOps)

```text
[개발자 로컬] ──(PR 생성)──> [GitHub Repository (main 보호 규칙)]
                                   │
                    ┌──────────────┴──────────────┐
                    v                             v
        [GitHub Actions (CI)]             [Argo CD (GitOps CD)]
      (ruff / unittest / Build)           (Manifest 변경 감지/Sync)
                    │                             │
                    v                             v
          [GHCR 이미지 저장소] <───(Pull)─── [Minikube K8s 클러스터]
        (7자리 커밋 해시 태그)            ├─ Deployment (replicas: 3)
                                            ├─ Service (NodePort: 30090)
                                            ├─ ConfigMap / Secret
                                            └─ Redis Pod
```

1. **GitHub PR:** `main` 브랜치 보호 규칙 적용 및 기능 브랜치(`feat/*`, `fix/*`) 기반 Pull Request 병합
2. **GitHub Actions (CI):** PR 및 병합 시 `ruff` 코드 린트, `unittest` 단위 테스트, Docker 이미지 자동 빌드
3. **GHCR 레지스트리:** 빌드된 컨테이너 이미지를 7자리 커밋 해시 태그(`fb6ffda`)로 버전 관리
4. **Argo CD (GitOps):** Git 저장소의 선언적 매니페스트 변경을 감지하여 클러스터와 자동 동기화(Sync & Self-Heal)
5. **Kubernetes (Minikube):** 3개의 `guestbook` 파드 무중단 롤링 배포 및 `NodePort 30090` 외부 서비스 노출

---

## 2. 기술 스택 및 커스터마이징 검증 내역

- **Application:** Python (Flask), Redis
- **Container & Registry:** Docker, GitHub Container Registry (`ghcr.io/kimmyeongsuk/guestbook`)
- **CI / CD & Orchestration:** GitHub Actions, Kubernetes (Minikube), Argo CD

### 6가지 핵심 설정 직접 변경 및 검증
| 변경 항목 | 변경 전 | 변경 후 (적용값) | 검증 결과 |
| :--- | :--- | :--- | :--- |
| **APP_TITLE** (`ConfigMap`) | 기본 제목 (`방명록`) | `202344042 방명록 v2` | 웹 브라우저 상단 타이틀 반영 |
| **THEME_COLOR** (`ConfigMap`) | 기본 색상 (`#16a34a`) | `#0d9488` (청록색) | 타이틀, 뱃지, 버튼 색상 변경 |
| **replicas** (`Deployment`) | `1`~`2`개 파드 | `3`개 파드 확장 | 다중 파드 로드밸런싱 및 고가용성 확인 |
| **Service Port** (`Service`) | `80:30080/TCP` | `80:30090/TCP` | 외부 노출 `NodePort` 변경 접속 확인 |
| **livenessProbe** (`Deployment`) | 미설정 / `/wrong-health` | `/healthz` (Port 5000) | 404 장애 감지 후 자가 치유(Self-Heal) 복구 |
| **이미지 태그 & UI 코드** | 기존 이미지 태그 | `fb6ffda` (7자리 해시) & `CI/CD` 문구 추가 | 코드 수정 후 CI 빌드·푸시 및 롤링 배포 |

---

## 3. 실행 및 배포 절차

### 로컬 클러스터 기동 및 상태 조회
```bash
# 1. Minikube 클러스터 시작 및 K8s 매니페스트 적용
minikube start --driver=docker
kubectl apply -f guestbook/k8s

# 2. 파드(3개 Running) 및 서비스(NodePort 30090) 확인
kubectl get pods
kubectl get svc guestbook
kubectl get configmap guestbook-config -o yaml

# 3. 웹 서비스 접속
minikube service guestbook
```

### CI/CD 및 GitOps 배포 워크플로우
1. 기능 브랜치 생성 후 애플리케이션 코드(`index.html`) 또는 K8s 매니페스트(`deployment.yaml`, `service.yaml`, `configmap.yaml`) 수정
2. Pull Request 생성 후 GitHub Actions CI 자동 검증 통과 확인 및 `main` 브랜치 병합
3. GHCR에 푸시된 7자리 커밋 해시 이미지 태그를 `deployment.yaml`에 반영 후 병합
4. Argo CD 동기화를 통해 무중단 롤링 업데이트 실행

---

## 4. 실패 극복기 및 트러블슈팅 기록
> **기록 포맷:** `(1) 증상 ➔ (2) 확인 (명령어) ➔ (3) 원인 ➔ (4) 조치 ➔ (5) 결과 및 배운 점`

### 실패 사례 1: `ImagePullBackOff` (이미지 태그 길이 불일치)
- **(1) 증상:** 새 이미지 태그 반영 후 롤링 업데이트 시 새 파드가 기동되지 못하고 `ImagePullBackOff` 상태에 정지
- **(2) 확인:** `kubectl get pods`로 상태 조회 후 `kubectl describe pod <pod-name>`의 `Events`에서 `ghcr.io/kimmyeongsuk/guestbook:ca6a80: not found` 메시지 확인
- **(3) 원인:** GitHub Actions는 **7자리 커밋 해시(`fb6ffda`)**로 이미지를 빌드해 푸시했으나, 로컬에서 6자리(`ca6a80`)만 기입하여 레지스트리 조회 실패
- **(4) 조치:** 실제 GHCR에 푸시된 7자리 해시(`fb6ffda`)로 `guestbook/k8s/deployment.yaml`을 수정하여 PR 병합 및 재배포
- **(5) 결과 및 배운 점:** 이미지 Pull 정상화 완료. `ImagePullBackOff` 발생 시 `describe pod`의 `Events` 로그로 태그명 및 패키지 공개 권한부터 점검해야 함을 체득

### 실패 사례 2: `CrashLoopBackOff` (K8s 자동 주입 `REDIS_PORT` 환경변수 충돌)
- **(1) 증상:** 이미지 Pull 성공 후 컨테이너가 실행 직후 `Error` 및 `CrashLoopBackOff` 상태로 반복 종료
- **(2) 확인:** `kubectl logs <pod-name>`으로 애플리케이션 표준 에러 트레이스백 조회 시 `ValueError: invalid literal for int() with base 10: 'tcp://10.110.104.92:6379'` 확인
- **(3) 원인:** 클러스터 내부에 `redis`라는 이름의 Service가 존재하여 쿠버네티스가 모든 파드에 `REDIS_PORT="tcp://10.110.104.92:6379"` 환경변수를 자동 주입했고, 앱의 `int(os.environ.get("REDIS_PORT", 6379))` 코드와 타입 충돌 발생
- **(4) 조치:** `guestbook/k8s/deployment.yaml`의 `env` 항목에 `REDIS_PORT: "6379"`를 명시적으로 선언하여 자동 주입 변수를 덮어씀
- **(5) 결과 및 배운 점:** 런타임 환경변수 충돌 해소. 쿠버네티스 서비스 디스커버리가 자동으로 주입하는 환경변수 명명 규칙을 이해하게 됨

### 실패 사례 3: YAML 들여쓰기 오류로 인한 배포 미반영
- **(1) 증상:** `REDIS_PORT` 환경변수를 추가해 PR(#17)을 병합했음에도 기존 `Error` 파드가 교체되지 않음
- **(2) 확인:** `kubectl apply -f guestbook/k8s/deployment.yaml` 실행 시 `error converting YAML to JSON: yaml: line 22: did not find expected '-' indicator` 에러 확인
- **(3) 원인:** `env`와 `- name: REDIS_PORT`의 들여쓰기 칸수가 어긋나 YAML 파싱 거부 발생
- **(4) 조치:** 들여쓰기 칸수를 정확히 교정하고 `kubectl apply --dry-run=client`로 문법 사전 검증 후 PR(#18) 병합 및 Argo CD 동기화 실행
- **(5) 결과 및 배운 점:** 3개 파드 모두 `1/1 Running` 정상 복구. 원격 푸시 전 `--dry-run=client`로 매니페스트 문법을 검증하는 습관의 중요성 체감

### 실패 사례 4: `Liveness Probe` 경로 오류(404) 유발 및 자가 치유(Self-Heal) 검증
- **(1) 증상:** `livenessProbe` 경로를 `/wrong-health`로 변경 배포 후 파드의 `RESTARTS` 횟수가 지속적으로 증가
- **(2) 확인:** `kubectl get pods` 및 `kubectl describe pod <pod-name>`의 `Events`에서 `Warning Unhealthy ... Liveness probe failed: HTTP probe failed with statuscode: 404` 확인
- **(3) 원인:** 존재하지 않는 헬스체크 경로 지정으로 `kubelet`이 컨테이너를 비정상 상태로 판단해 주기적으로 강제 재시작
- **(4) 조치:** `deployment.yaml`의 `livenessProbe` 경로를 정상 엔드포인트(`/healthz`)로 원복 후 PR 병합 및 Argo CD 동기화 실행
- **(5) 결과 및 배운 점:** `RESTARTS 0` 상태로 새 파드 3개 안정화. 쿠버네티스가 `Probe`를 통해 장애를 스스로 감지하고 복구하는 Self-Healing 원리 검증

---

## 5. 회고 및 느낀 점

### 도구별 체감 인사이트
- **Docker / Compose:** 로컬 개발 환경과 클러스터 실행 환경 간의 차이를 없애고, 애플리케이션을 불변(Immutable) 이미지 단위로 패키징·배포하는 효율성을 체감했습니다.
- **Kubernetes:** `replicas` 확장을 통한 부하 분산과 `livenessProbe`를 통한 장애 자동 복구(Self-Healing) 등 선언적 인프라 관리의 강점을 직접 확인했습니다.
- **GitHub Actions (CI):** `main` 브랜치 보호 규칙과 PR 체크를 연동해 코드 린트(`ruff`), 단위 테스트, 이미지 빌드가 자동화되면서 휴먼 에러를 차단할 수 있었습니다.
- **Argo CD (GitOps):** 수동으로 `kubectl apply`를 반복하지 않고 Git 저장소의 `main` 브랜치를 단일 진실 공급원(SSOT)으로 삼아 클러스터 상태를 자동 동기화하는 워크플로우를 구축했습니다.

### Q. 다시 프로젝트를 진행한다면, 무엇을 먼저 하겠는가?
1. **01. YAML 사전 검증 및 이미지 태그 자동화 구축:** 수동으로 이미지 커밋 해시를 복사하거나 YAML 들여쓰기를 실수해 발생한 장애를 원천 차단하기 위해, CI 단계에 `kubectl --dry-run=client` 문법 검증과 이미지 태그 자동 갱신 로직을 가장 먼저 세팅하겠습니다.
2. **02. 환경변수 및 서비스 디스커버리 규격 선작성:** 쿠버네티스 Service 이름(`redis`)에 의해 자동 주입되는 `REDIS_PORT` 같은 충돌 변수를 사전에 파악하고, `ConfigMap`/`Secret` 키 규격을 코드 작성 전에 먼저 정의하겠습니다.
3. **03. 3단 디버깅 루틴(`get` ➔ `describe` ➔ `logs`) 기록 습관화:** 장애 발생 시 파드 상태 조회 ➔ `Events` 분석 ➔ 컨테이너 로그 추적 순서를 표준화하여 모든 변경과 문제 해결 과정을 처음부터 문서화하겠습니다.
