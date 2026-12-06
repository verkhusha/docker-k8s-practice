# Розділ 3. Практичне завдання № 1

## Named volume для збереження відгуків

Застосунок зберігає відгуки у файли в папці feedback. Треба щоб файли не зникали після видалення контейнера.

## Кроки

- `01-starting-setup` — застосунок feedback
- `02-added-dockerfile` — Dockerfile
- `03-adj-node-code` — rename замінено на copyFile + unlink (rename не працює між різними томами)

## Команди

```bash
cd 03-adj-node-code
docker build -t feedback-node:volumes .
docker run -d -p 3000:80 --rm --name feedback-app -v feedback:/app/feedback feedback-node:volumes
# http://localhost:3000 -> додати відгук, відкрити /feedback/<title>.txt
docker stop feedback-app
# запускаю знову з тим самим томом - файл на місці
docker run -d -p 3000:80 --rm --name feedback-app -v feedback:/app/feedback feedback-node:volumes
docker volume ls
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s03/`:

- `p1-browser.png` — Форма відгуку в браузері
- `p1-file.png` — Збережений файл /feedback/... після перезапуску контейнера
- `p1-volume-ls.png` — docker volume ls

## Висновок

Anonymous volume видаляється разом з контейнером (якщо --rm), а named volume лишається і його можна підключити до нового контейнера.
