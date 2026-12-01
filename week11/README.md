# week11: ConfigMap, Secret, probe

## 1. Secret을 base64 -d로 읽기
`kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d`
(보안을 위해 앞 두 글자만 남기고 나머지는 `*`로 가렸다.)

![Secret 디코딩](images/01_secret_decode_masked.png)

왜 안전하지 않은가: 인코딩은 암호화가 아니기 때문에 안전하지 않다. base64 -d 한 줄로 누구나 원래 값으로 되돌릴 수 있다.

비밀번호 파일은 Git에 올리지 않는다. `guestbook/k8s/secret.yaml`은 `.gitignore`에 넣었고, 대신 비밀번호를 `CHANGE_ME`로 바꾼 `secret.yaml.example`만 올렸다.

## 2. ConfigMap만 바꿔서 화면 바꾸기
`configmap.yaml`의 `APP_TITLE`을 "수아의 방명록", `THEME_COLOR`를 `#b5835a`(카라멜)로 바꿨다. 이미지는 그대로이고 설정만 바꿨다. 환경변수는 Pod가 시작할 때만 읽으므로 `kubectl rollout restart deployment guestbook`으로 Pod를 새로 띄워야 반영됐다.

![ConfigMap만 변경](images/06_configmap_cozy.png)

## 3. probe 추가
`deployment.yaml`의 `resources:` 아래에 추가했다.
- livenessProbe: `/healthz`, delay 5, period 10, failureThreshold 3
- readinessProbe: `/readyz`, delay 3, period 5

적용 후 Pod가 `0/1 Running`에서 약 10초 뒤 `1/1 Running`이 되며 하나씩 교체됐다.

![probe 적용 후 롤링 교체](images/02_rolling_update_ready.png)

## 4. readiness 실패 (READY 0/1)
readiness 경로를 일부러 `/nope`로 바꿨다. 새 Pod가 `0/1 Running`으로 남고, 옛 Pod는 `1/1`로 요청을 계속 받았다. 이벤트에는 `Readiness probe failed: HTTP probe failed with statuscode: 404`가 찍혔다.

![readiness 실패](images/03_readiness_fail.png)

## 5. liveness 실패 (RESTARTS 증가)
liveness 경로를 일부러 `/devops`로 바꿨다. 모든 새 Pod의 `RESTARTS`가 올랐다.

![liveness 실패](images/04_liveness_restarts.png)

실험 중에는 `kubectl patch`가 Argo CD selfHeal에 되돌려지지 않도록 Argo 자동 동기화를 잠시 꺼 두었다. 실험 후 `kubectl apply -f argocd-application.yaml`로 다시 켜자 Argo가 Git 기준의 정상 설정으로 자동으로 되돌렸다.

![Argo 복구 후 Synced/Healthy](images/05_argo_restore_synced.png)

## 6. 디자인 적용
템플릿(`templates/index.html`)을 고쳐 코지 테마로 만들고, 빌드된 이미지(`1a0747c`)를 Deployment에 지정했다.

![코지 테마](images/07_cozy_template.png)

## 7. 트러블슈팅 3단 루틴 (내 말로)
get → describe(Events) → logs
READY, STATUS, RESTARTS를 보고 판단하고, 쿠버네티스가 이 Pod에 한 작업을 보고, log로 앱의 상태를 확인한다.
