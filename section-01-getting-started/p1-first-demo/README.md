# Розділ 1. Практичне завдання № 1

## Перший застосунок у Docker

Запустити простий Node.js застосунок (express) у контейнері.

## Кроки

- `01-starting-setup` — код без Docker
- `02-dockerized` — додано Dockerfile

## Команди

```bash
cd 02-dockerized
docker build .
docker run -p 3000:3000 <IMAGE_ID>
# http://localhost:3000
docker ps
docker stop <CONTAINER>
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s01/`:

- `p1-browser.png` — Застосунок у браузері: http://localhost:3000
- `p1-terminal.png` — docker build і docker run

## Висновок

Зібрав перший образ і запустив контейнер. Порт 3000 треба пробросити через -p, інакше застосунок з браузера не відкриється.
