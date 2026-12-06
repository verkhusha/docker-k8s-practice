# Розділ 3. Практичне завдання № 2

## Bind mount, nodemon і анонімні томи

Зробити так, щоб зміни в коді на моєму диску одразу були видні в контейнері, без перезбірки образу.

## Кроки

- `04-added-nodemon` — додано nodemon (npm start)
- `05-temporary-anonymous-volume` — VOLUME ["/temp"] в Dockerfile
- `06-adjusted-dockerfile` — VOLUME прибрано, том задається в команді

## Команди

```bash
cd 06-adjusted-dockerfile
docker build -t feedback-node:volumes .
docker run -d -p 3000:80 --rm --name feedback-app \
  -v feedback:/app/feedback \
  -v "$(pwd):/app:ro" \
  -v /app/temp \
  -v /app/node_modules \
  feedback-node:volumes
docker logs -f feedback-app
# міняю pages/feedback.html -> оновлюю сторінку, зміни видно одразу
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s03/`:

- `p2-browser.png` — Змінена сторінка без перезбірки образу
- `p2-logs.png` — docker logs: nodemon перезапускає сервер

## Висновок

Bind mount (-v "$(pwd):/app") підміняє папку в контейнері моєю. Щоб не затерти node_modules з образу, додається анонімний том -v /app/node_modules (довший шлях має пріоритет). :ro робить bind mount тільки для читання.
