# Розділ 11. Практичне завдання № 1

## Встановлення minikube і kubectl

Підготувати локальний кластер Kubernetes для наступних розділів.

## Кроки

- install.sh і commands.txt

## Команди

```bash
bash install.sh
minikube start --driver=docker
minikube status
kubectl get nodes
minikube dashboard
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s11/`:

- `p1-status.png` — minikube status і kubectl get nodes
- `p1-dashboard.png` — minikube dashboard

## Висновок

minikube створює кластер з одного вузла всередині Docker, для навчання цього досить. kubectl — програма, через яку я керую кластером.
