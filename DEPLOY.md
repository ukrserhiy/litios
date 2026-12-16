# Deploying LITI

<p><b>English</b> · <a href="#деплой-liti">Українською</a></p>

Detailed instructions for running LITI on different platforms.

> ⚠️ **Read before deploying.** LITI has no login. Every option below except a local run makes LITI reachable by anyone who knows its address, and they can read the analysis history and the saved API key. Do not deploy a LITI with real texts or a real key on the internet. For real use, run LITI on your own computer: [INSTALL_GUIDE.md](INSTALL_GUIDE.md). Details: [PRIVACY.md](PRIVACY.md).

## Contents

- [Google Cloud Run](#google-cloud-run)
- [Railway](#railway)
- [Heroku](#heroku)
- [DigitalOcean App Platform](#digitalocean-app-platform)
- [Your own server (VPS)](#your-own-server-vps)
- [Local Docker](#local-docker)
- [Environment variables](#environment-variables)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)

---

## Google Cloud Run

**Cost**: about $0 for light use (free tier).

### Prerequisites

1. A Google Cloud account: [console.cloud.google.com](https://console.cloud.google.com)
2. The `gcloud` CLI: [cloud.google.com/sdk](https://cloud.google.com/sdk/docs/install)

### Steps

```bash
# 1. Sign in
gcloud auth login

# 2. Create a project (or use an existing one)
gcloud projects create liti-app --name="LITI App"
gcloud config set project liti-app

# 3. Enable the required APIs
gcloud services enable run.googleapis.com
gcloud services enable cloudbuild.googleapis.com

# 4. Deploy
gcloud run deploy liti \
  --source . \
  --platform managed \
  --region europe-west1 \
  --allow-unauthenticated

# 5. Get the address
# Service URL: https://liti-xxx.europe-west1.run.app
```

`--allow-unauthenticated` makes the service public. To restrict it, leave the flag out and grant access with Cloud Run IAM.

### Updating

Run the deploy command again.

---

## Railway

**Cost**: $5/month (free trial).

1. Go to [railway.app](https://railway.app).
2. Click **Start a New Project**.
3. Choose **Deploy from GitHub repo**.
4. Select your fork of `litios`.
5. Railway detects the Dockerfile automatically.
6. Click **Deploy**.

Optionally add `PORT=8080` under Railway Dashboard → Variables.

---

## Heroku

**Cost**: from $7/month (Basic Dyno).

### Prerequisites

1. A Heroku account: [heroku.com](https://heroku.com)
2. The Heroku CLI: [devcenter.heroku.com/articles/heroku-cli](https://devcenter.heroku.com/articles/heroku-cli)

### Steps

```bash
heroku login
heroku create liti-app
git push heroku main
heroku open
```

The `Procfile` is already in the repository:
```
web: gunicorn --bind :$PORT --workers 1 --threads 8 --timeout 0 server:app
```

---

## DigitalOcean App Platform

**Cost**: from $5/month.

1. Go to [cloud.digitalocean.com/apps](https://cloud.digitalocean.com/apps).
2. Click **Create App** and choose **GitHub** as the source.
3. Select the `litios` repository.
4. Settings: **Type** Web Service; **Build Command** empty (the Dockerfile is used); **Port** 8080.
5. Click **Create Resources**.

---

## Your own server (VPS)

### Prerequisites

- Ubuntu 20.04+ or Debian 11+
- Docker and Docker Compose

### Install Docker

```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
sudo apt install docker-compose -y
# Log out and back in to apply the group change
exit
```

### Deploy

```bash
git clone https://github.com/ukrserhiy/litios.git
cd litios
docker-compose up -d
docker-compose ps
# LITI is available at http://your-server-ip:8080
```

### Nginx as a reverse proxy (optional)

```nginx
# /etc/nginx/sites-available/liti
server {
    listen 80;
    server_name liti.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/liti /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Because LITI has no login, put access control in front of it, for example HTTP basic authentication in Nginx (`auth_basic`).

### SSL with Let's Encrypt

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d liti.yourdomain.com
```

---

## Local Docker

For testing or local development.

```bash
# A single container, reachable only from this computer
docker build -t liti .
docker run -p 127.0.0.1:8080:8080 liti

# Or with Docker Compose
docker-compose up -d
```

Stop it with `docker-compose down`.

---

## Environment variables

| Variable | Description | Default |
|--------|------|---------------------------|
| `PORT` | Server port | `8080` |
| `HOST` | Address `python server.py` listens on. `0.0.0.0` opens LITI to the whole network | `127.0.0.1` |

In Docker, Gunicorn listens on all interfaces of the container (`--bind :$PORT`).

**Note**: the OpenRouter API key is entered in the app's Settings and stored as plain text in the SQLite file `data/liti.db` on the server. Anyone who can open the instance can read it. See [PRIVACY.md](PRIVACY.md).

---

## Updating

- **Google Cloud Run:** `gcloud run deploy liti --source . --platform managed --region europe-west1 --allow-unauthenticated`
- **Railway / Heroku / DigitalOcean:** automatic on push to GitHub (if auto-deploy is on).
- **VPS:**
```bash
cd litios
git pull
docker-compose down
docker-compose up -d --build
```

---

## Troubleshooting

### "Port already in use"

```bash
lsof -i :8080      # find the process
kill -9 <PID>      # stop it
```

### Docker does not start

```bash
docker-compose logs
sudo systemctl restart docker
```

### Build error on Cloud Run

Check that the repository contains `Dockerfile`, `requirements.txt` and `server.py`.

---

## Support

Problems? Open an [issue on GitHub](https://github.com/ukrserhiy/litios/issues).

---
---

# Деплой LITI

Детальні інструкції для розгортання LITI на різних платформах.

> ⚠️ **Прочитайте перед деплоєм.** У LITI нема входу з паролем. Кожен варіант нижче, крім локального запуску, робить LITI доступним для будь-кого, хто знає адресу, і той зможе прочитати історію аналізів і збережений ключ API. Не розгортайте в інтернеті LITI зі справжніми текстами чи справжнім ключем. Для справжнього використання запускайте LITI на своєму комп'ютері: [INSTALL_GUIDE.md](INSTALL_GUIDE.md). Докладно: [PRIVACY.md](PRIVACY.md).

## Зміст

- [Google Cloud Run](#google-cloud-run-1)
- [Railway](#railway-1)
- [Heroku](#heroku-1)
- [DigitalOcean App Platform](#digitalocean-app-platform-1)
- [Власний сервер (VPS)](#власний-сервер-vps)
- [Локальний Docker](#локальний-docker)

---

## Google Cloud Run

**Вартість**: ~$0 для невеликого навантаження (є безкоштовний рівень)

### Передумови

1. Акаунт Google Cloud: [console.cloud.google.com](https://console.cloud.google.com)
2. Встановлений `gcloud` CLI: [cloud.google.com/sdk](https://cloud.google.com/sdk/docs/install)

### Кроки

```bash
# 1. Авторизація
gcloud auth login

# 2. Створіть проект (або використайте існуючий)
gcloud projects create liti-app --name="LITI App"
gcloud config set project liti-app

# 3. Увімкніть необхідні API
gcloud services enable run.googleapis.com
gcloud services enable cloudbuild.googleapis.com

# 4. Деплой
gcloud run deploy liti \
  --source . \
  --platform managed \
  --region europe-west1 \
  --allow-unauthenticated

# 5. Отримайте URL
# Service URL: https://liti-xxx.europe-west1.run.app
```

`--allow-unauthenticated` робить сервіс публічним. Щоб обмежити доступ, приберіть цей прапорець і видайте доступ через IAM у Cloud Run.

### Оновлення

```bash
# Просто повторіть команду деплою
gcloud run deploy liti \
  --source . \
  --platform managed \
  --region europe-west1 \
  --allow-unauthenticated
```

---

## Railway

**Вартість**: $5/місяць (є безкоштовний trial)

### Кроки

1. Перейдіть на [railway.app](https://railway.app)
2. Натисніть **"Start a New Project"**
3. Виберіть **"Deploy from GitHub repo"**
4. Оберіть ваш форк `litios`
5. Railway автоматично визначить Dockerfile
6. Натисніть **Deploy**

### Змінні середовища

Опціонально додайте в Railway Dashboard → Variables:
```
PORT=8080
```

---

## Heroku

**Вартість**: від $7/місяць (Basic Dyno)

### Передумови

1. Акаунт Heroku: [heroku.com](https://heroku.com)
2. Встановлений Heroku CLI: [devcenter.heroku.com/articles/heroku-cli](https://devcenter.heroku.com/articles/heroku-cli)

### Кроки

```bash
# 1. Авторизація
heroku login

# 2. Створіть додаток
heroku create liti-app

# 3. Деплой
git push heroku main

# 4. Відкрийте додаток
heroku open
```

### Procfile

Вже включено в репозиторій:
```
web: gunicorn --bind :$PORT --workers 1 --threads 8 --timeout 0 server:app
```

---

## DigitalOcean App Platform

**Вартість**: від $5/місяць

### Кроки

1. Перейдіть на [cloud.digitalocean.com/apps](https://cloud.digitalocean.com/apps)
2. Натисніть **"Create App"**
3. Виберіть **"GitHub"** як джерело
4. Оберіть репозиторій `litios`
5. Налаштування:
   - **Type**: Web Service
   - **Build Command**: (залиште порожнім, буде використано Dockerfile)
   - **Port**: 8080
6. Натисніть **"Create Resources"**

---

## Власний сервер (VPS)

### Передумови

- Ubuntu 20.04+ або Debian 11+
- Docker та Docker Compose

### Встановлення Docker

```bash
# Оновіть систему
sudo apt update && sudo apt upgrade -y

# Встановіть Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# Встановіть Docker Compose
sudo apt install docker-compose -y

# Перезайдіть для застосування груп
exit
```

### Деплой

```bash
# 1. Клонуйте репозиторій
git clone https://github.com/ukrserhiy/litios.git
cd litios

# 2. Запустіть
docker-compose up -d

# 3. Перевірте статус
docker-compose ps

# LITI доступний на http://your-server-ip:8080
```

### Nginx як reverse proxy (опціонально)

```nginx
# /etc/nginx/sites-available/liti
server {
    listen 80;
    server_name liti.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
# Активуйте конфіг
sudo ln -s /etc/nginx/sites-available/liti /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Оскільки в LITI нема входу з паролем, поставте перед ним обмеження доступу, наприклад базову HTTP-автентифікацію в Nginx (`auth_basic`).

### SSL з Let's Encrypt

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d liti.yourdomain.com
```

---

## Локальний Docker

Для тестування або локальної розробки.

### Запуск

```bash
# Один контейнер, доступний лише з цього комп'ютера
docker build -t liti .
docker run -p 127.0.0.1:8080:8080 liti

# Або через Docker Compose
docker-compose up -d
```

### Зупинка

```bash
docker-compose down
```

---

## Змінні середовища

| Змінна | Опис | Значення за замовчуванням |
|--------|------|---------------------------|
| `PORT` | Порт сервера | `8080` |
| `HOST` | Адреса, яку слухає `python server.py`. `0.0.0.0` відкриває LITI всій мережі | `127.0.0.1` |

У Docker Gunicorn слухає всі інтерфейси контейнера (`--bind :$PORT`).

**Примітка**: API ключ OpenRouter вводиться в Налаштуваннях додатку і зберігається відкритим текстом у файлі SQLite `data/liti.db` на сервері. Будь-хто, хто може відкрити LITI, може його прочитати. Див. [PRIVACY.md](PRIVACY.md).

---

## Оновлення

### Google Cloud Run

```bash
gcloud run deploy liti --source . --platform managed --region europe-west1 --allow-unauthenticated
```

### Railway / Heroku / DigitalOcean

Автоматично при push в GitHub (якщо налаштовано auto-deploy).

### VPS

```bash
cd litios
git pull
docker-compose down
docker-compose up -d --build
```

---

## Troubleshooting

### Помилка "Port already in use"

```bash
# Знайдіть процес
lsof -i :8080
# Завершіть його
kill -9 <PID>
```

### Docker не запускається

```bash
# Перевірте логи
docker-compose logs

# Перезапустіть Docker
sudo systemctl restart docker
```

### Помилка при build на Cloud Run

Перевірте що в репозиторії є:
- `Dockerfile`
- `requirements.txt`
- `server.py`

---

## Підтримка

Проблеми? Створіть [Issue на GitHub](https://github.com/ukrserhiy/litios/issues).
