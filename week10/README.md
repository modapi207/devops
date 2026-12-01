# week10: Deployment와 Service

## 1. replicas 5로 늘리기
`kubectl scale deployment guestbook --replicas=5` 후 `kubectl get pods`

![replicas 5](images/01_replicas5.png)

## 2. 서비스를 통과한 요청의 Pod hostname
같은 주소(Service)로 새로고침할 때마다 Host가 바뀌었다.
`minikube service guestbook --url`로 접속, Host 예: `guestbook-c4699565d-xm7rp`, `guestbook-c4699565d-dxftd`

![Redis, xm7rp](images/04_host_redis.png)
![Memory, dxftd](images/03_host_memory.png)

## 3. Pod 강제 삭제 → 자동 부활
`kubectl delete pod guestbook-c4699565d-4q2cr` 실행 후 `kubectl get pods -w`로 관찰했다.
삭제된 Pod는 Terminating, 몇 초 뒤 새 Pod `c47ht`가 Pending → ContainerCreating → Running이 되어 4개로 복구됐다.

관찰 기록: [pod-delete-watch.txt](pod-delete-watch.txt)

Pod를 지웠더니 replica 수에 맞게 다시 만들어졌다. Deployment가 정해진 개수를 맞추기 위해 새로 만들기 때문이다.

## 4. 롤링 업데이트와 롤백
v1 → v2(제목 변경) 업데이트 후 롤백을 했다. `kubectl rollout history deployment/guestbook` 결과:

## 5. 막혔던 것
같은 Service인데 화면의 저장소가 Redis와 Memory로 번갈아 보였다. Pod별 로그를 보니 `dxftd`만 시작 때 DNS 조회에 실패해 메모리 모드로 굳어 있었다. 그 Pod만 삭제하자 새 Pod는 Redis에 연결됐다.

![dxftd 로그](images/05_logs_dxftd_memory.png)

Running으로 잘 돌아가고 있다고 해도, 이게 잘 작동되고 있는 지는 로그로 꼭 확인해봐야 한다.
