# Розділ 14. Практичне завдання № 3

## Зв'язок між подами через Service і DNS

Кожен API в окремому поді, звертання за доменним іменем сервісу.

## Кроки

- `04-automatic-domain-names` — auth-service.default
- `05-all-services-connected` — підключено tasks

## Команди

```bash
cd 05-all-services-connected
eval $(minikube docker-env)
docker build -t kub-demo-auth:latest auth-api
docker build -t kub-demo-users:latest users-api
docker build -t kub-demo-tasks:latest tasks-api
kubectl apply -f kubernetes/
minikube service tasks-service
# GET /tasks з заголовком Authorization: Bearer abc
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s14/`:

- `p3-services.png` — kubectl get services
- `p3-tasks.png` — GET /tasks

## Висновок

Kubernetes створює змінні типу AUTH_SERVICE_SERVICE_HOST, але зручніше DNS: auth-service.default (ім'я сервісу.namespace). auth-service має тип ClusterIP — ззовні недоступний.
