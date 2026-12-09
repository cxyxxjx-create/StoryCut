# CI/CD (GitHub Actions)

기존 Jenkins(GitLab + SSAFY 서버) 파이프라인을 GitHub Actions로 옮겼습니다.
워크플로는 `.github/workflows/` 에 있고, 바뀐 폴더에 해당하는 것만 실행됩니다.

| 워크플로 | 트리거 | 하는 일 |
|---|---|---|
| `backend.yml` | `backend/**` 변경 (PR, push), 수동 실행 | bootJar 빌드 + 단위 테스트 → (master/main push 시) Docker 이미지를 GHCR에 푸시 → (설정 시) 서버 배포 → (설정 시) Discord 알림 |
| `android.yml` | `frontend/**` 변경 | Debug APK 빌드 + 단위 테스트, APK를 아티팩트로 업로드 |
| `ai.yml` | `ai/**` 변경 | 문법 오류·정의되지 않은 이름 검사 (GPU 의존성은 설치하지 않음) |

이미지 주소: `ghcr.io/<owner>/storycut-backend:latest`, `:sha-<커밋7자리>`

## 설정 (Settings → Secrets and variables → Actions)

아무것도 설정하지 않아도 빌드·이미지 푸시까지는 동작합니다. 아래는 필요한 기능만 켜면 됩니다.

### 서버 자동 배포

**Variables**

| 이름 | 값 |
|---|---|
| `DEPLOY_ENABLED` | `true` (배포 켜기) |
| `DEPLOY_PATH` | 서버 배포 폴더 (기본 `/home/ubuntu/storycut`) |

**Secrets**

| 이름 | 값 |
|---|---|
| `DEPLOY_HOST` | 서버 주소 |
| `DEPLOY_USER` | SSH 사용자 (예: `ubuntu`) |
| `DEPLOY_SSH_KEY` | SSH 개인키 전체 (PEM) |
| `DEPLOY_PORT` | (선택) SSH 포트, 기본 22 |
| `SPRING_SECRET_YML_B64` | `application-secret.yml` 을 base64 인코딩한 값 — `base64 -w0 application-secret.yml` |

배포 시 `application-secret.yml` 은 서버의 `$DEPLOY_PATH/config/` 에 올라가고 컨테이너에 읽기 전용으로 마운트됩니다.
**더 이상 Docker 이미지 안에 비밀 설정을 넣지 않습니다.**

- 서버의 `$DEPLOY_PATH` 에 `docker-compose.yml` 이 있으면 `BACKEND_IMAGE` 환경변수로 이미지를 넘겨 `docker compose pull && up -d` 합니다.
  compose 파일에서 `image: ${BACKEND_IMAGE:-ghcr.io/<owner>/storycut-backend:latest}` 와
  `volumes: ["./config:/app/config:ro"]` 를 쓰면 됩니다.
- compose 파일이 없으면 `storycut-backend` 컨테이너를 `docker run` 으로 바로 띄웁니다 (포트 8080).

`production` Environment를 쓰므로, Settings → Environments → production 에서 승인자(Required reviewers)를 지정하면 배포 전에 승인을 받도록 할 수 있습니다.

### Discord 알림

| Secret | 값 |
|---|---|
| `DISCORD_WEBHOOK_URL` | 채널 웹훅 URL |

### Android 빌드 값

| Secret | 값 |
|---|---|
| `ANDROID_BASE_URL` | `local.properties` 의 `BASE_URL` |
| `ANDROID_AI_URL` | `local.properties` 의 `AI_URL` |
| `ANDROID_WEB_CLIENT_ID` | `local.properties` 의 `WEB_CLIENT_ID` |

### 백엔드 테스트

CI에서 서비스 단위 테스트(`*ServiceTest`, Mockito 기반)를 매번 실행합니다.
DB·Redis·비밀 설정이 필요한 `StorycutApplicationTests.contextLoads` 는 제외됩니다.
테스트가 실패하면 Actions 실행 화면에서 `backend-test-report` 를 내려받아 확인할 수 있습니다.
