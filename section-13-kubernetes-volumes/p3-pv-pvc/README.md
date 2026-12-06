# Розділ 13. Практичне завдання № 3

## Persistent Volume і Persistent Volume Claim

Винести том з поду в окремий ресурс кластера.

## Кроки

- `05-pv-and-pvc` — host-pv.yaml, host-pvc.yaml

## Команди

```bash
cd 05-pv-and-pvc
kubectl get sc
kubectl apply -f host-pv.yaml -f host-pvc.yaml -f deployment.yaml
kubectl get pv,pvc
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s13/`:

- `p3-pv.png` — kubectl get pv,pvc: статус Bound

## Висновок

PV — це сам том (тут hostPath в minikube), PVC — запит поду на том. Под не залежить від того, де фізично лежать дані.
