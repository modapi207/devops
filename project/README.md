# 방명록 (DevOps)

Flask 방명록 앱을 도커 이미지로 만들고, GitHub Actions로 검사·빌드하고, Kubernetes에 올려서 Argo CD로 Git과 동기화하는 파이프라인을 끝까지 구성한 개인 프로젝트다.

## 1. 아키텍처

    코드 --git push--> GitHub (저장소)
                         | PR + Branch Protection (검사 통과해야 머지)
                         v
          GitHub Actions --검사/테스트/빌드--> ghcr.io/modapi207/guestbook:커밋해시
                                                   | 이미지 pull
                                                   v
    +------------------- Kubernetes (minikube) ---------------------+
    | [Service: guestbook, NodePort 30080]                           |
    |        | selector: app=guestbook                               |
    | [Deployment: guestbook, replicas 2] -- Pod -- Pod              |
    |        |            <-- ConfigMap(guestbook-config), Secret    |
    | [Service: redis, ClusterIP] -- [Deployment: redis] -- Pod      |
    +----------------------------------------------------------------+
                  ^                              ^
        사용자 --브라우저--+          Argo CD가 guestbook/k8s를 감시하며 Git과 동기화

## 2. 기술 스택

- 앱: Python / Flask, Redis(방명록 저장), 템플릿 HTML
- 컨테이너: Docker, ghcr.io(이미지 저장소)
- CI: GitHub Actions (ruff 린트, unittest, buildx 빌드와 푸시)
- 오케스트레이션: Kubernetes (minikube, docker 드라이버)
- CD: Argo CD (GitOps, 자동 동기화 + selfHeal)
- 협업: Git / GitHub (브랜치, PR, 브랜치 보호, 주차별 태그 week06~week13)

## 3. 실행 방법

처음 받는 사람이 그대로 따라 하면 되도록 적었다. (minikube, kubectl, gh, docker가 설치되어 있어야 한다.)

    minikube start --driver=docker
    gh repo clone modapi207/devops
    cd devops/guestbook
    cp k8s/secret.yaml.example k8s/secret.yaml
    nano k8s/secret.yaml        # REDIS_PASSWORD의 CHANGE_ME를 원하는 비밀번호로 바꾸기
    kubectl apply -f k8s
    kubectl get pods            # 확인: guestbook Pod 2개, redis Pod 1개가 Running
    minikube service guestbook

- `secret.yaml`은 비밀번호가 들어 있어서 `.gitignore`로 Git에서 제외했다. 그래서 저장소에는 `secret.yaml.example`만 있고, 받은 사람이 복사해서 직접 만들어야 한다. 이 단계를 빼면 Pod가 뜨지 않는다.
- `minikube service guestbook`은 브라우저 주소를 열어 준다. 이 명령을 실행한 터미널을 닫으면 접속이 끊긴다.

## 4. 배포 절차

1. 코드를 브랜치에서 수정하고 PR을 만든다.
2. GitHub Actions가 린트(ruff), 테스트(unittest), 이미지 빌드를 검사한다. 통과해야 머지할 수 있다. (브랜치 보호)
3. 머지(squash)하면 main에서 이미지가 `ghcr.io/modapi207/guestbook:<커밋해시 7자리>`와 `latest`로 게시된다.
4. `guestbook/k8s/deployment.yaml`의 `image:` 태그를 새 해시로 바꾸는 PR을 만들어 머지한다. (배포 기록이 Git에 남는다)
5. Argo CD가 Git 변경을 감지해서 롤링 업데이트로 새 Pod를 띄우고 옛 Pod를 내린다.
6. 문제가 생기면 해당 커밋을 `git revert`하는 PR을 머지하면 Argo CD가 이전 상태로 되돌린다.

## 5. 설정

- ConfigMap `guestbook-config`: `APP_TITLE`(제목), `THEME_COLOR`(색), `REDIS_HOST`, `REDIS_PORT`. 환경변수는 Pod가 시작할 때만 읽기 때문에, 값을 바꾼 뒤에는 `kubectl rollout restart deployment guestbook`이 필요하다.
- Secret `guestbook-secret`: `REDIS_PASSWORD`. base64는 암호화가 아니라 인코딩이라 누구나 `base64 -d`로 읽을 수 있다. 그래서 진짜 값은 Git에 올리지 않고 `.example`만 올렸다.
- Argo CD가 보는 `guestbook/k8s`에는 `secret.yaml`이 없어서, Secret은 Git으로 관리되지 않고 `kubectl apply`로 직접 올렸다. 실제 서비스에서는 접근 권한 관리, 암호화, 외부 비밀 관리 도구를 함께 쓴다고 배웠다.
- 상태 점검: liveness는 `/healthz`, readiness는 `/readyz`를 본다. Redis에 연결되지 않은 Pod는 readiness에서 빠져 트래픽을 받지 않는다.

## 6. 트러블슈팅 기록

### 6-1. 방명록 저장소가 Redis와 Memory로 번갈아 보인 문제

- 증상: 새로고침할 때마다 화면의 저장소가 Redis와 Memory로 번갈아 바뀌었고, 글이 어떤 때는 보이고 어떤 때는 사라졌다. 요청마다 호스트(Pod 이름)도 달랐다.
- 확인: `kubectl logs`로 Pod를 하나씩 확인했다. 한 Pod(dxftd)의 시작 로그에만 Redis 연결 경고(WARN)가 있었다.
- 원인: 앱은 시작할 때 Redis에 한 번 연결해 보고 저장소를 정한다. 시작 시점에 Redis에 연결하지 못한 Pod(dxftd)는 메모리 모드로 굳어서, 나중에 Redis가 정상이 되어도 다시 시도하지 않았다. Pod가 2개라서 Redis 모드 Pod와 메모리 모드 Pod가 섞였고, 요청이 번갈아 들어가니 화면도 번갈아 보였다.
- 조치: 문제 Pod를 삭제했더니 새로 뜬 Pod가 Redis에 정상 연결됐다. 구조적으로는 readiness probe(`/readyz`)를 추가해서, Redis에 연결되지 못한 Pod는 트래픽을 받지 않게 했다.
- 결과: 새 Pod는 Redis로 정상 동작했고, readiness 실패 실험에서 `READY 0/1`인 Pod로는 요청이 가지 않는 것을 확인했다. 다만 readiness는 트래픽만 끊을 뿐 Pod를 재시작하지는 않아서, 연결을 못 한 Pod가 스스로 낫지는 않는다. 완전한 해결이 아니라 증상을 줄인 것이다.
- 배운 점: 화면이 이상하면 Pod마다 `get → describe → logs` 순서로 하나씩 확인해야 한다. 그리고 앱이 시작할 때 한 번만 연결하는 구조라면, 의존하는 서비스(Redis)와의 시작 순서가 문제의 원인이 될 수 있다.

## 7. 느낀 점

- 도커: 앱을 이미지로 묶으면 설치 없이 같은 환경에서 실행할 수 있다는 점이 편했다.
- 쿠버네티스: Pod를 지워도 자동으로 되살아나고 replicas만 바꾸면 개수가 늘어났다. 하지만 Redis와 Memory가 번갈아 나온 것처럼, 앱 안의 문제까지 알아서 고쳐 주지는 않았다.
- GitHub Actions: PR에서 검사를 통과해야만 머지할 수 있어서 원본이 망가지는 것을 막아 준다는 걸 체감했다.
- Argo CD: 클러스터를 직접 고쳐도 Git 값으로 되돌아가고, 문제가 생기면 `git revert` 한 번으로 이전 상태로 돌아갔다. Git이 곧 기준이라는 말이 이해됐다.
- 다시 한다면: 수업을 부분적으로 따라가다 보니 10주차에 문제가 생겼다. 다시 한다면 교안 순서를 끝까지 따라가면서, 각 단계마다 확인 화면(`get pods`, 로그)을 바로 남겨 두겠다. probe와 Secret 분리도 처음부터 넣겠다.
