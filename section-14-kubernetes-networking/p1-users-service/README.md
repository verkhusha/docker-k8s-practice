# Розділ 14. Практичне завдання № 1

## Users API у кластері

Три сервіси: auth, users, tasks. Спочатку запускаю users з заглушкою замість auth.

## Кроки

- `01-starting-setup` — три API, docker-compose.yaml
- `02-dummy-user-service` — users-deployment і users-service

## Команди

```bash
cd 01-starting-setup && docker compose up -d --build && docker compose down
cd ../02-dummy-user-service/users-api
eval $(minikube docker-env); docker build -t kub-demo-users:latest .
cd ../kubernetes
kubectl apply -f users-service.yaml -f users-deployment.yaml
minikube service users-service
# POST /signup, POST /login
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s14/`:

- `p1-login.png` — POST /login до users-service

## Висновок

Спочатку перевірив все через docker compose, потім переніс users у кластер.
