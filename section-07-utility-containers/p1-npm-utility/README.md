# Розділ 7. Практичне завдання № 1

## Utility container для npm

Створити package.json і встановити пакет, не встановлюючи Node.js на свій комп'ютер — тільки через контейнер.

## Кроки

- `01-docker-exec` — docker exec і перевизначення CMD
- `02-node-util` — образ з ENTRYPOINT ["npm"]
- `03-compose` — те саме через docker compose run

## Команди

```bash
cd 02-node-util
docker build -t mynpm .
docker run -it -v "$(pwd)":/app mynpm init
docker run -it -v "$(pwd)":/app mynpm install express --save

cd ../03-compose
docker compose run --rm npm init
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s07/`:

- `p1-exec.png` — docker exec у запущеному контейнері
- `p1-init.png` — npm init через utility container, створений package.json

## Висновок

ENTRYPOINT задає команду, а все що після імені образу додається до неї. CMD навпаки замінюється повністю. На Linux файли з контейнера створюються від root — довелось робити chown.
