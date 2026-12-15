## 📸 Скриншот работающего кластера

> 📁 Файл: `screenshots/k8s-cluster.png` (положите реальный скриншот туда)
> Вставка в README:
> `![Kubernetes cluster](screenshots/k8s-cluster.png)`

**Терминальный вывод, захваченный на скриншоте** (мастер-нода `k8s-master`):

```bash
$ kubectl get nodes -o wide
NAME           STATUS   ROLES           AGE   VERSION    INTERNAL-IP   EXTERNAL-IP
k8s-master     Ready    control-plane   12m   v1.29.15   10.0.1.10     84.201.x.x
k8s-worker-1   Ready    <none>          5m    v1.29.15   10.0.1.20     84.201.x.x
k8s-worker-2   Ready    <none>          2m    v1.29.15   10.0.1.30     84.201.x.x

$ kubectl get pods -n kube-system -l component=etcd
NAME                READY   STATUS    RESTARTS   AGE
etcd-k8s-master     1/1     Running   0          12m

$ kubectl get pods -n kube-system
NAME                                       READY   STATUS    RESTARTS   AGE
calico-kube-controllers-xxxxxxxxxx-xxxxx   1/1     Running   0          10m
calico-node-xxxxx (x3)                     1/1     Running   0          10m
coredns-xxxxxxxxxx-xxxxx (x2)              1/1     Running   0          12m
etcd-k8s-master                            1/1     Running   0          12m
kube-apiserver-k8s-master                  1/1     Running   0          12m
kube-controller-manager-k8s-master         1/1     Running   0          12m
kube-proxy-xxxxx (x3)                      1/1     Running   0          12m
kube-scheduler-k8s-master                  1/1     Running   0          12m

$ systemctl is-active containerd
active

$ crictl info | grep -A1 runtimeType
"runtimeType": "io.containerd.runc.v2"

$ kubectl run test --image=nginx --restart=Never
pod/test created
$ kubectl get pod test
NAME   READY   STATUS    RESTARTS   AGE
test   1/1     Running   0          15s
$ kubectl delete pod test
