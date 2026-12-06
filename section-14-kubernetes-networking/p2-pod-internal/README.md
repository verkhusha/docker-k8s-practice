# Розділ 14. Практичне завдання № 2

## Два контейнери в одному поді

Auth і users в одному поді спілкуються через localhost.

## Кроки

- `03-pod-internal` — AUTH_ADDRESS=localhost

## Команди

```bash
cd 03-pod-internal
eval $(minikube docker-env)
docker build -t kub-demo-auth:latest auth-api
docker build -t kub-demo-users:latest users-api
kubectl apply -f kubernetes/users-deployment.yaml
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s14/`:

- `p2-pod.png` — kubectl get pods: под 2/2 контейнери

## Висновок

Контейнери одного поду ділять мережу, тому адреса — localhost.
