# Розділ 5. Практичне завдання № 1

## Мультиконтейнерний застосунок: MongoDB + Node + React

Запустити три контейнери (база, backend, frontend) вручну через docker run, з мережею, томами і паролем для бази.

## Кроки

- `01-starting-setup` — код без Docker
- `02-finished` — Dockerfile для backend і frontend, .dockerignore

## Команди

```bash
docker network create goals-net
docker run --name mongodb -v data:/data/db --rm -d --network goals-net \
  -e MONGO_INITDB_ROOT_USERNAME=root -e MONGO_INITDB_ROOT_PASSWORD=secret mongo

cd 02-finished/backend
docker build -t goals-node .
docker run --name goals-backend -v "$(pwd):/app" -v logs:/app/logs -v /app/node_modules \
  -e MONGODB_USERNAME=root -d --rm -p 80:80 --network goals-net goals-node

cd ../frontend
docker build -t goals-react .
docker run -v "$(pwd)/src:/app/src" --name goals-frontend --rm -p 3000:3000 -it goals-react
# http://localhost:3000
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s05/`:

- `p1-browser.png` — Застосунок Goals у браузері (додані цілі)
- `p1-ps.png` — docker ps: три контейнери

## Висновок

Frontend працює в браузері, тому звертається до backend через localhost:80 (опублікований порт), а backend до бази — за іменем контейнера в мережі. Дані бази зберігаються в named volume data.
