# DevOps 11주차: 쿠버네티스 설정과 상태 점검

> **핵심 목표**: 설정을 컨테이너 이미지에서 분리하여 재사용성을 높이고, `ConfigMap`과 `Secret`의 차이점 및 보안 한계를 이해합니다. 또한 `Liveness`/`Readiness Probe`를 통한 헬스체크 동작을 파악하고, 쿠버네티스 트러블슈팅 3단 루틴(`get → describe → logs`)을 익힙니다.

---

## 1. 설정 분리 (Configuration Separation)

### 왜 설정을 분리해야 하는가?
* **Build once, run anywhere**: 개발, 테스트, 운영 환경마다 DB 주소·로그 수준·앱 제목이 다르더라도 **이미지는 하나만 빌드하고 실행 시점의 설정만 변경**하여 재사용하기 위함 (12-Factor App의 3원칙 *Config* — *"설정은 환경 변수에 저장하라"*)
* **무상태(Stateless) 설계**:
  * Pod는 언제든 종료되고 새로 생성될 수 있으므로, 영구 데이터나 공유 상태를 Pod 내부에 저장하지 않음
  * **설정**은 `ConfigMap`/`Secret`에서 주입받고, **데이터**는 외부 DB(Redis)에 저장하며, **로그**는 표준 출력으로 내보냄으로써 Pod를 여러 개로 복제(`replicas`)해도 일관된 서비스를 제공함

### ConfigMap vs Secret
| 구분 | ConfigMap | Secret |
| :--- | :--- | :--- |
| **용도** | 일반 설정값 (`APP_TITLE`, `REDIS_HOST` 등) | 비밀번호, API 키, 토큰 등 민감 정보 |
| **데이터 작성 필드** | `data:` (모든 값은 **문자열**이어야 함) | `stringData:` (평문 입력 시 `data:`에 base64로 자동 변환) |
| **주의사항** | 숫자(`"6379"`)나 `#` 포함 문자열(`"#16a34a"`)은 반드시 **큰따옴표**로 감싸기 | `base64`는 **암호화가 아닌 인코딩**이므로 누구나 디코딩(`base64 -d`) 가능 |

#### 인코딩 vs 암호화 vs 해시
* **인코딩 (Encoding)**: 표기 방식만 변환, 누구나 원래 값으로 복원 가능 (예: `base64`, URL 인코딩) → **Secret의 기본 동작**
* **암호화 (Encryption)**: 키(Key)로 잠그며 올바른 키가 있어야 복호화 가능 (예: HTTPS)
* **해시 (Hash)**: 고정 길이의 지문으로 변환하며 역연산(복원) 불가 (예: Git 커밋 ID, 비밀번호 저장)
* **보안 팁**: Git 저장소에 실제 비밀값이 담긴 `secret.yaml`을 올리지 않도록 `.gitignore`에 추가하고, 대신 더미 값을 넣은 `secret.yaml.example`을 공유함

### Pod에 설정 주입하기 및 갱신
* **`envFrom` (통째로 주입)**: `configMapRef`, `secretRef`를 지정해 `data`의 모든 키-값을 환경 변수로 한 번에 등록
* **`env` + `valueFrom` (개별 선택 주입)**: `secretKeyRef` 등을 이용해 특정 키 하나만 골라 원하는 환경 변수 이름으로 주입
* **설정 변경 후 재시작이 필요한 이유**:
  * 환경 변수는 컨테이너 프로세스가 시작될 때 확정되므로 `ConfigMap`을 수정해도 실행 중인 Pod에는 반영되지 않음
  * `$ kubectl rollout restart deployment <이름>`을 실행하여 새 설정을 읽은 Pod로 점진적 교체를 진행해야 함

### 자원 제한 (Resources / cgroup)
* **`requests`**: 컨테이너가 필요로 하는 최소 요청 자원량 (쿠버네티스 스케줄러가 Pod를 배치할 노드를 결정하는 기준)
* **`limits`**: 컨테이너가 사용할 수 있는 최대 자원 한도
  * **Memory limits 초과**: **OOM(Out-Of-Memory) Killed** 발생하여 컨테이너가 강제 종료됨
  * **CPU limits 초과**: 컨테이너가 죽지는 않고 실행 속도만 느려짐(**Throttling**)

---

## 2. 상태 점검 (Health Check & Probes)

> 프로세스가 살아있는 것(`Running`)과 실제로 사용자 요청을 정상 처리할 수 있는 상태는 다릅니다. 쿠버네티스는 주기적인 **Probe(탐침)**를 통해 컨테이너 상태를 점검합니다.

### Liveness Probe vs Readiness Probe
| 구분 | Liveness Probe | Readiness Probe |
| :--- | :--- | :--- |
| **핵심 질문** | *"컨테이너가 살아있는가?"* (심장 박동 확인) | *"요청을 받을 준비가 되었는가?"* (영업 준비 확인) |
| **실습 엔드포인트** | `GET /healthz` (항상 200 응답) | `GET /readyz` (Redis 연결 정상 시 200, 실패 시 503) |
| **실패 시 동작** | **컨테이너를 종료하고 재시작** (`RESTARTS` 증가) | **Service의 트래픽 전달 대상에서 제외** (`READY 0/1`, 재시작 안 함) |
| **주요 활용** | 무한 루프, 데드락 등 응답 불능 상태 복구 | 앱 부팅 중이거나 외부 DB(Redis) 연결이 끊겼을 때 트래픽 차단 |

### 주요 Probe 설정 옵션
* `httpGet`: 지정한 `path`와 `port`로 HTTP GET 요청 전송 (응답 코드 `200~399`면 성공, 그 외 `404`, `503` 등은 실패)
* `initialDelaySeconds`: 컨테이너 시작 후 첫 검사를 시작하기 전까지 대기할 시간(초)
* `periodSeconds`: 상태 검사를 반복 실행할 주기(초)
* `failureThreshold`: 연속으로 몇 번 실패해야 최종 실패로 판정할지 결정 (기본값: `3`)
* `timeoutSeconds`: 응답을 기다리는 제한 시간(초) (기본값: `1`)
* **롤링 업데이트 시 효과**: `readinessProbe`가 있으면 새 Pod가 `Running`이 된 직후가 아니라 `/readyz`를 통과해 `READY 1/1`이 된 이후에 트래픽을 넘겨주므로 무중단 배포의 안정성이 높아짐

---

## 3. 쿠버네티스 트러블슈팅 루틴

### 3단 점검 루틴 (`get → describe → logs`)
1. **상태 확인**: `$ kubectl get pods` (`STATUS`, `READY`, `RESTARTS` 확인)
2. **이벤트 확인**: `$ kubectl describe pod <pod이름>` (하단 `Events:` 섹션에서 설정/이미지/Probe 오류 원인 파악)
3. **애플리케이션 로그 확인**:
   * 현재 컨테이너 로그: `$ kubectl logs <pod이름>`
   * 재시작되기 직전 컨테이너 로그(`CrashLoopBackOff` 시 필수): `$ kubectl logs <pod이름> --previous`

### 증상별 주요 원인 및 해결 FAQ
| 증상 (`STATUS` / `Events`) | 주요 원인 | 확인 및 해결 방법 |
| :--- | :--- | :--- |
| **`Pending`** | 클러스터 자원(CPU/메모리) 부족 또는 `requests` 과다 | `describe pod`의 `Events` 확인 및 자원 조정 |
| **`ImagePullBackOff`** | 이미지 이름·태그 오타, Private 저장소 인증 실패 | `describe pod`로 이미지 경로 및 권한 확인 |
| **`CreateContainerConfigError`** | `ConfigMap`/`Secret` 이름 오타 또는 미생성 | `describe pod` 및 `kubectl get cm,secret` 확인 |
| **`CrashLoopBackOff`** | 컨테이너 시작 직후 앱 코드 에러, 환경 변수 타입 오류 등 | `kubectl logs <pod이름> --previous`로 에러 추적 |
| **`Running`인데 `READY 0/1`** | `readinessProbe` 실패 (예: Redis 연결 실패로 503 반환) | `describe pod`, `kubectl get svc`, Redis 상태 확인 |
| **`RESTARTS` 계속 증가** | `livenessProbe` 실패(경로/포트 오타) 또는 앱 오류 | `describe pod`의 `Events`에서 실패 상태 코드 확인 |
| **`OOMKilled`** | 메모리 사용량이 설정된 `limits.memory` 초과 | `describe pod` 확인 후 메모리 한도 상향 |
| **Ready인데 접속 실패** | Service의 `selector`와 Pod의 `labels` 불일치 | `kubectl get endpointslices`로 연결 대상 확인 |

---

## 4. 핵심 점검 포인트 (기말 대비 요약)
* **YAML 타입 오류 주의**: `ConfigMap`의 `data`에 포트 번호(`5432`) 등을 따옴표 없이 숫자로 적으면 `apply` 시 문자열 타입 에러 발생
* **환경 변수 미반영**: `ConfigMap`/`Secret` 수정 후에는 반드시 `kubectl rollout restart deployment <이름>` 실행
* **명령형 수정(`edit`, `patch`)의 한계**: 클러스터 리소스만 즉시 바뀌고 로컬 YAML 및 Git 이력에는 남지 않으므로, 실제 프로젝트에서는 YAML 파일 수정 후 `kubectl apply -f`와 Git 커밋을 병행할 것
```[cite: 21, 23, 24, 26, 27, 28, 29, 30, 32, 33, 34, 37, 43, 44, 46, 47, 49, 50, 51, 52, 54, 55, 57, 58, 59, 61, 63, 64, 65, 66, 68, 76, 77, 78, 79, 80, 82]
