# Розділ 15. Практичне завдання № 4

## Локальний деплой у minikube замість EKS

Запустити фінальний застосунок розділу у minikube: MongoDB в кластері замість Atlas, hostPath PV замість EFS, образи зібрані в minikube.

## Кроки

- копія 06-finished з моїми змінами: kubernetes/mongodb.yaml, users.yaml без EFS, imagePullPolicy: Never, локальна база в docker-compose.yaml

## Команди

```bash
cd p4-local-minikube
eval $(minikube docker-env)
docker build -t kub-dep-auth:1 auth-api
docker build -t kub-dep-users:1 users-api
docker build -t kub-dep-tasks:1 tasks-api
kubectl apply -f kubernetes/
kubectl get pods,svc,pv,pvc
minikube service users-service --url
minikube service tasks-service --url
# POST /signup, POST /login -> token -> GET /tasks з Authorization: Bearer <token>
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s15/`:

- `p4-get.png` — kubectl get pods,svc,pv,pvc
- `p4-signup.png` — POST /signup і /login
- `p4-tasks.png` — POST і GET /tasks з токеном

## Висновок

Конфігурація майже та сама, що для EKS. Змінились тільки те, що залежить від AWS: сховище (EFS -> hostPath), база (Atlas -> mongo в кластері) і звідки беруться образи.
