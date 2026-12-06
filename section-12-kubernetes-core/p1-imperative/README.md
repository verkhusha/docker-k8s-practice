# Розділ 12. Практичне завдання № 1

## Імперативний підхід

Створити deployment і service командами kubectl, масштабувати, оновити образ і відкотити.

## Кроки

- `01-starting-setup` — застосунок і Dockerfile

## Команди

```bash
cd 01-starting-setup
eval $(minikube docker-env)          # образи збираю прямо в minikube
docker build -t kub-first-app:1 .
kubectl create deployment first-app --image=kub-first-app:1
kubectl get deployments,pods
kubectl expose deployment first-app --type=LoadBalancer --port=8080
minikube service first-app
kubectl scale deployment/first-app --replicas=3
docker build -t kub-first-app:2 .
kubectl set image deployment/first-app kub-first-app=kub-first-app:2
kubectl rollout status deployment/first-app
kubectl rollout undo deployment/first-app
kubectl rollout history deployment/first-app
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s12/`:

- `p1-get.png` — kubectl get deployments, pods
- `p1-browser.png` — Застосунок через minikube service
- `p1-scale.png` — 3 репліки після scale

## Висновок

Deployment стежить за подами: якщо под впаде (/error), Kubernetes його перезапустить. Service дає постійну адресу, бо IP подів міняються.
