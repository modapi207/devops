# week12: 깃허브 액션

## 1. CI 워크플로
`.github/workflows/build.yml`의 워크플로 "Build and Push Image"는 PR과 main 푸시 때 실행된다. PR에서는 검사와 이미지 빌드까지만 하고, main에 합쳐진 푸시일 때만 ghcr.io에 이미지를 올린다.

## 2. PR 검사 통과 후 머지
PR #27의 검사(`build`)가 초록 ✓가 된 뒤 squash 머지했다.

![PR #27 검사와 머지](images/week12_01_pr27_checks_merge.png)

## 3. main 푸시로 이미지 자동 생성
머지 직후 main에서 푸시 워크플로가 돌았다.

![main 푸시 실행](images/week12_02_main_push_run.png)

ghcr.io에는 커밋 해시 태그(`61e958f`)와 `latest`가 함께 올라갔다.

![ghcr 이미지 태그](images/week12_03_ghcr_tags.png)

태그를 커밋 해시로 다는 이유: latest는 계속 덮어써져서 어제 버전을 알 수 없지만, 해시를 달 경우 그 해시를 통해 그 시점으로 되돌릴 수 있어서이다.

## 4. 브랜치 보호
main에 직접 푸시하지 못하게 하고, 검사 `build`가 통과해야 머지되도록 규칙을 걸었다. 검사가 끝나기 전에 머지를 시도하자 `the base branch policy prohibits the merge`로 막혔고, 검사가 끝난 뒤에 머지가 됐다.

브랜치를 보호하는 이유: 검사를 통과했을 때만 머지를 허용해야, 원본이 훼손되는 걸 막을 수 있다.
