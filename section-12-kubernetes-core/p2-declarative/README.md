# Розділ 12. Практичне завдання № 2

## Декларативний підхід (YAML)

Описати deployment і service у файлах і застосувати їх через kubectl apply.

## Кроки

- `02-declarative-approach-basics` — deployment.yaml і service.yaml
- `03-merging-config-files` — все в одному master-deployment.yaml

## Команди

```bash
kubectl delete deployment first-app; kubectl delete service first-app
cd 02-declarative-approach-basics
eval $(minikube docker-env); docker build -t kub-first-app:2 .
kubectl apply -f deployment.yaml -f service.yaml
minikube service backend
kubectl delete -f deployment.yaml -f service.yaml
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s12/`:

- `p2-apply.png` — kubectl apply
- `p2-browser.png` — Застосунок у браузері

## Висновок

Перевага YAML: конфігурацію видно і її можна тримати в git. Зміни роблю у файлі і ще раз kubectl apply.
