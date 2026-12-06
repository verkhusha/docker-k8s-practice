# Розділ 2. Практичне завдання № 3

## Завдання курсу: Dockerize BOTH apps

Створити образи для Node і Python застосунків, запустити контейнери, дати їм імена, зупинити і перезапустити, очистити все, перезібрати образи з тегами і запустити з --rm.

## Кроки

- `node-app` — Node застосунок + Dockerfile + .dockerignore
- `python-app` — Python застосунок (BMI) + Dockerfile
- `instructions.txt` — текст завдання

## Команди

```bash
# 1-2
docker build .            # у node-app і в python-app
docker images -a
docker run -p 3000:3000 <NODE_IMAGE>
docker run -it <PY_IMAGE>
# 3
docker run -d -p 3000:3000 --name node-app <NODE_IMAGE>
docker run -it --name bmi-app <PY_IMAGE>
docker stop node-app
docker start node-app
docker start -ai bmi-app
# 4
docker container prune
docker image prune -a
# 5
docker build -t node-hello:1.0 .
docker build -t python-bmi:1.0 .
# 6
docker run -d --rm -p 3000:3000 --name node-app node-hello:1.0
docker run -it --rm --name bmi-app python-bmi:1.0
docker stop node-app
docker ps -a
```

## Скріншоти для звіту

Зберегти в `docker-k8s-report/img/s02/`:

- `p3-node-browser.png` — Крок 2: Node застосунок у браузері (http://localhost:3000)
- `p3-bmi-terminal.png` — Крок 3: контейнер bmi-app (Python, режим -it)
- `p3-ps.png` — Крок 3: docker ps -a, зупинка і перезапуск контейнерів за іменами
- `p3-rm-browser.png` — Крок 6: контейнер з образу node-hello:1.0 (--rm) у браузері

## Висновок

Node застосунку потрібен проброс порту (-p 3000:3000), Python — режим -it, бо він читає дані через input(). На Docker 29 образи без імені не видно в docker images, треба -a. Node в контейнері не реагує на Ctrl+C, зупиняв через docker stop. Прапорець --rm видаляє контейнер одразу після зупинки.
