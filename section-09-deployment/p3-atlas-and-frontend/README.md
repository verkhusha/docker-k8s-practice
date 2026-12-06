# Розділ 9. Практичне завдання № 3

## MongoDB Atlas і frontend (код курсу)

Оригінальні кроки курсу: перехід на MongoDB Atlas, frontend з multi-stage build, деплой у кілька ECS tasks. Паролі викладача від бази прибрав (<USER>, <PASSWORD>, <CLUSTER>). Без AWS і Atlas цей варіант не запускається, локальна версія — завдання № 4.

## Кроки

- `06-switched-to-mongodb-atlas` — рядок підключення mongodb+srv
- `07-added-frontend-project` — frontend
- `08-deployed-to-multiple-tasks` — адреса load balancer у frontend
- `09-finished` — Dockerfile.prod (multi-stage)

## Висновок

Multi-stage build: на першому етапі node збирає React (npm run build), на другому в образ nginx копіюється тільки папка build. Образ виходить маленький і без node.
