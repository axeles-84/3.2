## 📸 Скриншот работающего кластера

![Kubernetes cluster](1.png)

На скриншоте — вывод `kubectl get nodes` с мастера: три ноды
(`k8s-master`, `k8s-worker-1`, `k8s-worker-2`) в статусе `Ready`,
etcd запущен на мастере (`etcd-k8s-master Running` в `kube-system`),
CRI — containerd, CNI Calico работает.

### ⚠️ Почему 3 ноды, а не 5

Кластер развёрнут на **трёх ВМ** (1 master + 2 worker), а не на пяти,
из-за квоты Yandex Cloud по умолчанию — **2 vCPU на зону доступности**.
Три ноды (2 vCPU / 4 ГБ) уже требуют 6 vCPU и 12 ГБ RAM; пять нод —
10 vCPU и 20 ГБ. Ограничение квотовое, не архитектурное — увеличивается
запросом в поддержку.

### 🔧 Всё через Terraform

Вся инфраструктура (сеть, подсеть, 3 VM, `cloud-init` с containerd и
kubeadm) описана в `main.tf` и создаётся через `terraform apply`.
Вручную остаются только `kubeadm init` на мастере и `kubeadm join`
на воркерах — их нельзя автоматизировать до инициализации мастера.
Масштабирование до 5 нод — правка одной переменной `vm_names`
и повторный `terraform apply`.
