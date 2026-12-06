# Розділ 13. Практичне завдання № 4

## Змінні оточення і ConfigMap

Папку для файлу задати через змінну оточення з ConfigMap.

## Кроки

- `06-env` — змінна STORY_FOLDER
- `07-finished` — ConfigMap data-store-env

## Команди

```bash
cd 07-finished
eval $(minikube docker-env); docker build -t kub-data-demo:2 .
kubectl apply -f environment.yaml -f deployment.yaml
kubectl get configmap
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s13/`:

- `p4-configmap.png` — kubectl get configmap і робота застосунку

## Висновок

ConfigMap дозволяє міняти налаштування без перезбірки образу.
