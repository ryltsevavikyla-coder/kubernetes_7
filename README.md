# Домашнее задание: Установка Kubernetes

## Задание 1. Установить кластер k8s с 1 master node

Кластер установлен с помощью **kubeadm** + **containerd**.  
etcd запущен на мастере. В качестве CNI использован Flannel.

### Результат установки

**Ноды: и Системные поды:**

![nodes](https://github.com/ryltsevavikyla-coder/kubernetes_7/blob/main/Screenshot%202026-12-14%20152031.png)




**Flannel:**

![flannel](https://github.com/ryltsevavikyla-coder/kubernetes_7/blob/main/Screenshot%202026-12-14%20152115.png)


### Подготовленные виртуальные машины

![vms](https://github.com/ryltsevavikyla-coder/kubernetes_7/blob/main/Screenshot%202026-12-14%20154054.png)

- **ubuntu** — master (запущен)
- **k8s-worker-1** — worker
- **k8s-worker-2** — worker
- **k8s-worker-3** — worker
- **k8s-worker-4** — worker
