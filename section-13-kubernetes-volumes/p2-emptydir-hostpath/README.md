# Розділ 13. Практичне завдання № 2

## emptyDir і hostPath

Підключити том до поду, щоб дані переживали перезапуск контейнера.

## Кроки

- `03-first-volume` — emptyDir
- `04-hostpath` — hostPath

## Команди

```bash
cd 04-hostpath
eval $(minikube docker-env); docker build -t kub-data-demo:1 .
kubectl apply -f deployment.yaml
minikube service story-service
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s13/`:

- `p2-story.png` — Дані після перезапуску контейнера

## Висновок

emptyDir живе стільки, скільки под, і не спільний для кількох реплік. hostPath — папка на вузлі, спільна для подів на цьому вузлі.
