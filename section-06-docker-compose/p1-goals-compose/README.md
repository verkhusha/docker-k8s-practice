# Розділ 6. Практичне завдання № 1

## Той самий застосунок через Docker Compose

Замінити довгі docker run одним файлом docker-compose.yaml.

## Кроки

- `01-starting-setup` — Dockerfile-и без compose
- `02-finished` — docker-compose.yaml, env файли

## Команди

```bash
cd 02-finished
docker compose up -d --build
docker compose ps
# http://localhost:3000
docker compose down       # -v щоб видалити і томи
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s06/`:

- `p1-up.png` — docker compose up
- `p1-browser.png` — Застосунок у браузері

## Висновок

Compose сам створює мережу для всіх сервісів, імена сервісів працюють як адреси. depends_on задає порядок запуску. stdin_open і tty — те саме що -it.
