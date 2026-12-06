# Розділ 13. Практичне завдання № 1

## Застосунок story у Kubernetes

Застосунок пише і читає текст з файлу. Спочатку без томів — дані зникають при перезапуску контейнера.

## Кроки

- `01-starting-setup` — застосунок, docker-compose.yaml
- `02-deployment-and-service` — deployment і service

## Команди

```bash
cd 02-deployment-and-service
eval $(minikube docker-env); docker build -t kub-data-demo:latest .
kubectl apply -f service.yaml -f deployment.yaml
minikube service story-service
# POST /story {"text":"..."}  GET /story
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s13/`:

- `p1-postman.png` — POST і GET /story

## Висновок

Без томів після перезапуску контейнера (наприклад через /error) текст пропадає.
