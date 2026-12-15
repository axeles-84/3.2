## Скриншот работающего кластера

![Kubernetes cluster](https://github.com/axeles-84/3.2/blob/main/1.PNG)

На скриншоте — вывод `kubectl get nodes` с мастера: три ноды (`k8s-master`, `k8s-worker-1`, `k8s-worker-2`) в статусе `Ready`, etcd запущен на мастере (`etcd-k8s-master Running` в `kube-system`), CRI — containerd, CNI Calico работает.

Кластер развёрнут на **трёх ВМ** (1 master + 2 worker), а не на пяти, из-за квоты Yandex Cloud.

Вся инфраструктура (сеть, подсеть, 3 VM, `cloud-init` с containerd и kubeadm) описана в `main.tf` и создаётся через `terraform apply`. Вручную остаются только `kubeadm init` на мастере и `kubeadm join` на воркерах — их нельзя автоматизировать до инициализации мастера. Масштабирование до 5 нод — правка одной переменной `vm_names` и повторный `terraform apply`.
