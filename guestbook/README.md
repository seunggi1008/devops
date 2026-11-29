# 방명록 (Guestbook)

이름과 메시지를 남기면 목록에 쌓이고, 방문자 수를 세는 간단한 웹 앱입니다.

---

## 이 앱이 하는 일

- 이름과 메시지를 남기는 방명록
- 방문자 수 카운트
- 화면에 hostname 표시

## 이 앱의 두 가지 모드

| 모드 | 조건 | 저장 위치 |
|---|---|---|
| **메모리 모드** | `REDIS_HOST` 환경변수 없음 | 프로세스 메모리 (재시작하면 사라짐) |
| **Redis 모드** | `REDIS_HOST` 환경변수 있음 | Redis (영구 저장) |

---

## Docker로 실행하기

```bash
# 이미지 빌드
docker build -t guestbook:v1 .

# 실행 (메모리 모드)
docker run -d -p 8080:5000 --name guestbook guestbook:v1

# 접속
# → http://localhost:8080

# 로그 보기 / 내부 들어가기 / 정리
docker logs guestbook
docker exec -it guestbook sh
docker stop guestbook && docker rm guestbook
```

**환경변수로 커스터마이징**
```bash
docker run -d -p 8080:5000 \
  -e APP_TITLE="홍길동의 방명록" \
  -e THEME_COLOR="#e11d48" \
  guestbook:v1
```

**ghcr.io에 올리기**
```bash
echo $GITHUB_TOKEN | docker login ghcr.io -u 내아이디 --password-stdin
# 또는: gh auth token | docker login ghcr.io -u 내아이디 --password-stdin

docker tag guestbook:v1 ghcr.io/내아이디/guestbook:v1
docker push ghcr.io/내아이디/guestbook:v1
```

**Mac(Apple Silicon)은 멀티 아키텍처로**
```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t ghcr.io/내아이디/guestbook:v1 --push .
```

**[심화] 이미지 용량 줄이기**
```bash
docker build -t guestbook:fat .
docker build -f Dockerfile.multistage -t guestbook:slim .
docker images | grep guestbook      # 용량 비교!
```

## docker compose로 실행하기 (웹 + Redis)

```bash
docker compose up -d        # 두 컨테이너가 함께 뜬다
docker compose ps
docker compose logs -f web
# → http://localhost:8080

docker compose down         # 종료 (볼륨은 유지)
docker compose down -v      # 볼륨까지 삭제
```

---

## 파일 구조

```
.
├── app.py
├── requirements.txt
├── templates/index.html
├── Dockerfile
├── Dockerfile.multistage     # [심화] 용량 줄이기
└── .dockerignore
```

## 엔드포인트

| 경로 | 설명 |
|---|---|
| `/` | 방명록 화면 |
| `/add` | 글 등록 (POST) |
| `/api/entries` | JSON 목록 |
| `/healthz` | 헬스체크 (항상 200) |
| `/readyz` | 준비 상태 확인 (Redis 연결 안 되면 503) |

## 설정 (환경변수)

| 변수 | 기본값 | 설명 |
|---|---|---|
| `APP_TITLE` | DevOps 방명록 | 화면 제목 |
| `THEME_COLOR` | #DC143C (크림슨) | 테마 색상 |
| `PORT` | 5000 | 리스닝 포트 |
| `REDIS_HOST` | (없음) | 있으면 Redis 모드 |
| `REDIS_PORT` | 6379 | |
| `REDIS_PASSWORD` | (없음) | |

## 프로젝트 구성

Python/Flask로 만든 방명록을 Docker 이미지로 빌드하고, Kubernetes에서 방명록 Pod 두 개와 Redis Pod 한 개를 실행한다. 브라우저 요청은 방명록 Service로 들어오고, 방명록 Pod들은 같은 Redis에 글을 저장한다.

## Minikube에서 실행하기

Docker Desktop을 켠 상태에서 저장소의 `guestbook` 폴더로 이동한다. 처음 실행하는 환경에서는 `k8s/secret.yaml.example`을 `k8s/secret.yaml`로 복사하고 `CHANGE_ME`를 로컬 실습용 값으로 바꾼다.

```bash
minikube start --driver=docker
kubectl apply -f k8s
kubectl get pods
minikube service guestbook
```

방명록 Pod 두 개와 Redis Pod 한 개가 Running인지 확인하고, 마지막 명령이 보여 주는 주소를 브라우저에서 연다. ConfigMap에는 제목, 색상, Redis 주소와 포트를 넣고, Redis 비밀번호는 Secret에서 읽는다. 로컬 `secret.yaml`은 Git에서 제외한다.

## GitOps로 배포하기

코드를 수정한 PR을 병합하면 GitHub Actions가 검사와 테스트를 하고, 이미지를 GHCR에 커밋 해시 태그로 올린다. 그 태그를 `k8s/deployment.yaml`에 적은 PR을 병합하면, Argo CD가 `main` 변경을 읽고 Minikube에 반영한다.

실습에서는 방명록을 10개로 늘렸더니 Argo CD가 Git에 적힌 2개로 되돌렸다. 제목에 CI/CD를 추가한 뒤 새 이미지 태그를 배포 설정에 넣었고, 새 Pod가 뜬 다음 브라우저에서 바뀐 제목을 확인했다.

## 이미지 푸시에서 막혔던 부분

Actions에서 린트랑 앱 테스트는 통과했는데 빌드 & 푸시 단계가 실패했다. 로그를 열어 보니 `permission_denied: write_package`가 찍혀 있었다. 워크플로 로그에는 `Packages: write`가 있었지만, `guestbook` 패키지 설정에서 `devops` 저장소의 Actions 권한은 `Read`였다.

패키지에서 `devops` 권한을 `Write`로 바꾼 뒤 같은 작업을 다시 돌리니까 이미지 푸시까지 성공했다. 토큰에 쓰기 권한이 있어도 패키지에서 그 저장소에 준 권한을 같이 확인해야 한다는 걸 알았다.
