# Розділ 12. Практичне завдання № 3

## Labels, selectors і liveness probe

Видаляти ресурси за мітками і налаштувати перевірку живучості контейнера.

## Кроки

- `04-more-on-labels-and-selectors` — мітка group: example, matchLabels
- `05-finished` — livenessProbe, imagePullPolicy

## Команди

```bash
cd 05-finished
kubectl apply -f deployment.yaml -f service.yaml
kubectl get pods
kubectl delete deployments,services -l group=example
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s12/`:

- `p3-pods.png` — kubectl get pods / describe: liveness probe

## Висновок

Selector у deployment і service визначає, які поди їм належать. Liveness probe кожні 10 с робить GET / і перезапускає контейнер, якщо він не відповідає.
