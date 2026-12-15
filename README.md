
Подтверждает: 3 ноды (1 master + 2 worker), все `Ready`, etcd на мастере
(`kubectl get pods -n kube-system -l component=etcd` → `etcd-k8s-master Running`),
CRI — containerd, CNI Calico работает.

## ⚠️ Почему 3, а не 5

Квота Yandex Cloud по умолчанию — **2 vCPU на зону**. Три ноды (2 vCPU / 4 ГБ)
уже требуют 6 vCPU и 12 ГБ RAM. Пять нод — 10 vCPU и 20 ГБ, квоту пришлось бы
увеличивать в 5 раз. Ограничение квотовое, не архитектурное — увеличивается
запросом в поддержку.

## 🔧 Всё через Terraform

Сеть, подсеть, 3 VM, `cloud-init` (containerd, kubeadm, sysctl) — всё описано
в `main.tf` и создаётся `terraform apply`. Вручную остаются только `kubeadm init`
(на мастере) и `kubeadm join` (на воркерах) — их нельзя автоматизировать до
инициализации мастера. Масштабирование до 5 нод — правка одной переменной
`vm_names` + `terraform apply`.
