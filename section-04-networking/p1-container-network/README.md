# Розділ 4. Практичне завдання № 1

## Docker network: Node + MongoDB

Застосунок бере фільми зі swapi.dev (запит в інтернет) і зберігає улюблені в MongoDB, яка працює в окремому контейнері.

## Кроки

- `01-starting-setup` — MongoDB на localhost
- `02-finished` — звертання до бази за іменем контейнера mongodb

## Команди

```bash
docker network create favorites-net
docker run -d --name mongodb --network favorites-net mongo
cd 02-finished
docker build -t favorites-node .
docker run -d --name favorites --network favorites-net --rm -p 3000:3000 favorites-node
# Postman / curl:
curl localhost:3000/movies
curl localhost:3000/favorites
docker network ls
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s04/`:

- `p1-movies.png` — GET /movies — запит з контейнера в інтернет
- `p1-favorites.png` — GET /favorites — дані з MongoDB
- `p1-network.png` — docker network ls і запущені контейнери

## Висновок

В одній docker network контейнери бачать один одного за іменем: у рядку підключення замість localhost пишу mongodb. До хоста можна звертатись через host.docker.internal (на Linux треба --add-host=host.docker.internal:host-gateway).
