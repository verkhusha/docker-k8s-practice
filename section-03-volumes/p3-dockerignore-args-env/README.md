# Розділ 3. Практичне завдання № 3

## .dockerignore, ARG і ENV

Не копіювати зайве в образ і зробити порт налаштовуваним через змінні.

## Кроки

- `07-added-dockerignore` — .dockerignore
- `08-args-and-env` — ARG DEFAULT_PORT, ENV PORT, файл .env

## Команди

```bash
cd 08-args-and-env
docker build -t feedback-node:web-app .
docker build -t feedback-node:dev --build-arg DEFAULT_PORT=8000 .
docker run -d --rm -p 3000:8000 --env-file ./.env --name feedback-app feedback-node:web-app
# або: --env PORT=8000
docker image inspect feedback-node:dev
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s03/`:

- `p3-terminal.png` — Збірка з --build-arg і запуск з --env-file
- `p3-browser.png` — Застосунок на порту з .env

## Висновок

ARG доступний тільки під час збірки образу, ENV — і в Dockerfile, і в запущеному застосунку. .dockerignore прибирає node_modules і т.д. з контексту збірки.
