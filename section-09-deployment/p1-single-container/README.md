# Розділ 9. Практичне завдання № 1

## Один контейнер: підготовка до деплою

У курсі цей застосунок розгортається на AWS EC2. Без AWS запускаю той самий образ локально, як на сервері (без bind mount).

## Кроки

- `01-starting-setup` — застосунок
- `02-deployed-to-ec2` — .dockerignore
- `03-final-single-container-example` — фінальний варіант

## Команди

```bash
cd 03-final-single-container-example
docker build -t node-dep-example .
docker run -d --rm --name node-dep -p 80:80 node-dep-example
# http://localhost
# в курсі далі: docker push на Docker Hub, на EC2 docker run з цього образу
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s09/`:

- `p1-browser.png` — Застосунок у браузері
- `p1-terminal.png` — Збірка і запуск

## Висновок

Для продакшну код копіюється в образ (COPY), bind mount не використовується. На сервер переноситься тільки образ.
