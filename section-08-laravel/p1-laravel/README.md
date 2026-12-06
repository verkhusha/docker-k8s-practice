# Розділ 8. Практичне завдання № 1

## Laravel: Nginx + PHP + MySQL + Composer

Підняти середовище для Laravel без встановлення PHP, Composer і MySQL на комп'ютер.

## Кроки

- `01-added-nginx` — сервіс nginx
- `02-composer-and-main-app-containers` — php, mysql, composer
- `03-finished` — artisan, npm, nginx.dockerfile
- `04-fixed` — виправлені права (користувач laravel)

## Команди

```bash
cd 04-fixed
# Laravel 9, бо в php:8.0 новіші версії не підуть
docker compose run --rm composer create-project --prefer-dist laravel/laravel:^9.0 .
# у src/.env: DB_HOST=mysql DB_DATABASE=homestead DB_USERNAME=homestead DB_PASSWORD=secret
docker compose up -d --build server
docker compose run --rm artisan migrate
# http://localhost:8000
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s08/`:

- `p1-laravel.png` — Стартова сторінка Laravel: http://localhost:8000
- `p1-ps.png` — docker compose ps

## Висновок

Тут два типи контейнерів: застосунок (server, php, mysql) і утиліти (composer, artisan, npm), які запускаються через docker compose run. Код Laravel у папці src підключений bind mount-ом.
