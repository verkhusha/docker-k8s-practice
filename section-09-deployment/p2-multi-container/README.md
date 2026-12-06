# Розділ 9. Практичне завдання № 2

## Node + MongoDB (етап ECS)

Backend і MongoDB. В курсі це два контейнери в одному ECS task. Локально запускаю через docker compose.

## Кроки

- `04-multi-container-starting-setup` — backend + mongodb, compose
- `05-ecs-two-containers-node-mongo` — адреса бази через змінну MONGODB_URL

## Команди

```bash
cd 05-ecs-two-containers-node-mongo
docker compose up -d --build
curl localhost/goals
docker compose down
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s09/`:

- `p2-goals.png` — GET /goals

## Висновок

Адресу бази винесли в змінну MONGODB_URL: в compose це mongodb, а в ECS контейнери одного task бачать один одного через localhost.
