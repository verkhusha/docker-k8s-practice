# Розділ 14. Практичне завдання № 4

## Frontend і reverse proxy

React frontend у кластері, nginx перенаправляє /api на tasks-service.

## Кроки

- `06-added-frontend` — frontend
- `07-finished` — frontend-deployment, frontend-service, nginx.conf з proxy_pass

## Команди

```bash
cd 07-finished
eval $(minikube docker-env)
docker build -t kub-demo-frontend:latest frontend
kubectl apply -f kubernetes/
minikube service frontend-service
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s14/`:

- `p4-browser.png` — Frontend з задачами в браузері
- `p4-pods.png` — kubectl get pods,services

## Висновок

Код frontend виконується в браузері, тому він не знає імен сервісів кластера. Тому запити йдуть на /api того ж nginx, а nginx уже всередині кластера передає їх на tasks-service.default.
