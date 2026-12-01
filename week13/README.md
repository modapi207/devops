# week13: 깃옵스 (Argo CD)

## 1. Argo CD로 Git과 클러스터 연결하기

`argocd-application.yaml`로 Argo CD에 guestbook 앱을 등록했다. 감시 대상은 이 저장소의 `guestbook/k8s` 폴더이고, `automated`(prune + selfHeal) 자동 동기화를 켰다.

    kubectl apply -f argocd-application.yaml
    kubectl get application -n argocd

화면에서 `Synced / Healthy`를 확인했다. (클러스터 = Git, Pod 정상)

![Argo CD Synced Healthy](images/week13_02_argocd_synced_healthy.png)

## 2. Git만 고쳐서 배포하기 (replicas 2 → 4)

`deployment.yaml`의 `replicas`를 2에서 4로 바꾸고 PR(#26)로 머지했다. 클러스터에 직접 명령하지 않았는데도 Argo CD가 변경을 감지해서 Pod가 4개로 늘어났다.

![replicas 2에서 4](images/week13_01_replicas_2to4_argocd.png)

## 3. 롤백 (git revert)

replicas 4로 바꾼 커밋(#26)을 `git revert`로 되돌리고 PR(#35)로 머지했다.

    git switch -c ops/revert-scale
    git revert f11dc1b --no-edit
    git push -u origin ops/revert-scale
    gh pr create --fill

머지 후 Argo CD가 Git의 `replicas: 2`에 맞춰 Pod를 4개에서 2개로 줄였고, `kubectl get deploy guestbook`에서 `2/2`, Argo CD는 `Synced / Healthy`로 돌아왔다.

![롤백 후 터미널](images/week13_03_revert_terminal.png)
![롤백 후 Argo CD](images/week13_04_revert_argocd.png)

## 4. 이해한 것

- Git이 배포의 기준이 되면 좋은 점: 수정을 했을 때 기록이 남고, CI와 PR 확인에 용이해서. 그리고 필요할 경우 커밋만 취소하면 되기 때문에 편리하다.
- `git reset`이 아니라 `git revert`를 쓰는 이유: 취소했다는 기록이 남기 때문이다. reset은 기록을 지우고 돌아가기 때문에 기록이 꼬일 위험이 높다.
- 클러스터를 `kubectl`로 직접 고쳐도 Argo CD가 되돌리는 이유(selfHeal): Git과 클러스터를 비교해서 다른 부분은 알아서 Git 값으로 바꾸기 때문이다.
