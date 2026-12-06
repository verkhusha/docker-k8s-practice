# Розділ 2. Практичне завдання № 1

## Власний образ для Node.js застосунку

Написати Dockerfile для застосунку «My Course Goal», запустити контейнер, керувати ним.

## Кроки

- `01-starting-setup` — код застосунку
- `02-first-dockerfile` — перший Dockerfile (COPY . /app)
- `03-finished` — оптимізований Dockerfile: спочатку package.json і npm install, потім код — працює кеш шарів

## Команди

```bash
cd 03-finished
docker build -t goals:latest .
docker run -p 3000:80 -d --rm --name goalsapp goals:latest
# http://localhost:3000
docker ps
docker logs goalsapp
docker stop goalsapp
docker image inspect goals:latest
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s02/`:

- `p1-browser.png` — Застосунок «My Course Goal» у браузері
- `p1-terminal.png` — Збірка образу і запуск контейнера

## Висновок

Порядок інструкцій у Dockerfile важливий: якщо копіювати package.json і робити npm install до копіювання коду, то при зміні коду npm install не виконується повторно (береться з кешу).
