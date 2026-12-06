# Розділ 9. Практичне завдання № 4

## Локальний запуск замість AWS

Зібрати все з кроку 09 і запустити у себе: MongoDB в контейнері замість Atlas, frontend production-збірка в nginx замість ECS.

## Кроки

- копія 09-finished з моїми змінами: mongodb:// замість mongodb+srv, localhost замість адреси load balancer, сервіс mongodb у compose

## Команди

```bash
cd p4-local-run
docker compose up -d --build
docker compose ps
# frontend: http://localhost:3000  backend: http://localhost/goals
docker compose logs backend
docker compose down
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s09/`:

- `p4-browser.png` — Production frontend (nginx) у браузері
- `p4-ps.png` — docker compose ps: mongodb, backend, frontend

## Висновок

Так перевірив, що образи для продакшну працюють. Різниця з курсом тільки в тому, де вони запущені: замість ECS — мій комп'ютер, замість Atlas — контейнер mongo.
