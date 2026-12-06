# Розділ 15. Практичне завдання № 2

## Томи з AWS EFS (код курсу)

Оригінальний код курсу: StorageClass efs-sc, PV з CSI драйвером EFS, PVC.

## Кроки

- `02-added-efs-volume` — PV/PVC на EFS
- `03-read-write-to-fs` — users-api пише лог у /app/users
- `04-volumes-finished` — фінал

## Висновок

EFS — мережевий диск AWS, доступний з усіх вузлів (ReadWriteMany). Локально його замінює hostPath.
