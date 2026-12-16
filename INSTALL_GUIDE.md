# Installing LITI from scratch

<p><b>English</b> · <a href="#повний-гайд-як-встановити-liti-з-нуля">Українською</a></p>

This guide is for people with no technical background. If you have never worked with servers or code, it is written for you.

> **Privacy first.** LITI has no login. Anyone who can open its address can read the analysis history and the saved API key. The safest option is to run it on your own computer (Option A) with a local model. Do not put a LITI with real texts or a real key on the internet. Details: [PRIVACY.md](PRIVACY.md).

---

## Contents

1. [What you need](#what-you-need)
2. [Step 1: Get the code](#step-1-get-the-code)
3. [Step 2: Choose a language model](#step-2-choose-a-language-model)
4. [Step 3: Choose where to run LITI](#step-3-choose-where-to-run-liti)
5. [Option A: On your own computer (Windows/Mac)](#option-a-on-your-own-computer-windowsmac--15-minutes)
6. [Option B: Railway (cloud)](#option-b-railway-cloud--10-minutes)
7. [Option C: Google Cloud Run (cloud)](#option-c-google-cloud-run-cloud--20-minutes)
8. [Option D: Render (cloud)](#option-d-render-cloud--10-minutes)
9. [First run](#first-run)
10. [Costs](#costs)
11. [FAQ](#faq)

---

## What you need

| What | Why | Cost |
|----|--------|----------|
| A computer with Windows or macOS | To run LITI | — |
| 30–40 minutes | For the whole setup | — |
| An email address | Only for the cloud options or OpenRouter | Free |
| A bank card | Only for the cloud options or OpenRouter (verification) | — |

**Total cost:** $0 on your own computer with a local model. From $0 to $5/month for cloud hosting, plus model costs if you use OpenRouter.

---

## Step 1: Get the code

For Option A you can simply download the code (see Option A). For the cloud options you need your own copy (a "fork") on GitHub:

1. Create an account at [github.com](https://github.com) (**Sign up**, then confirm your email).
2. Open [github.com/ukrserhiy/litios](https://github.com/ukrserhiy/litios).
3. Click **Fork** (top right), then **Create fork**.

✅ You now have your own copy at `github.com/your-username/litios`.

---

## Step 2: Choose a language model

LITI sends your text to a language model to score it. You choose where that model runs.

### Recommended: a local model (free, the text stays on your computer)

1. Install [Ollama](https://ollama.com/download).
2. In a terminal, download an open model: `ollama pull gemma3`
3. Later, in LITI's **Settings**, choose **Ollama** under «Де працює модель» (where the model runs).

[LM Studio](https://lmstudio.ai) and [Jan](https://jan.ai) work the same way. See [Run with a local model](README.md#run-with-a-local-model).

### Alternative: OpenRouter (cloud, paid per analysis)

With OpenRouter **your text leaves your computer**: OpenRouter and the model provider you choose receive it.

1. Go to [openrouter.ai](https://openrouter.ai) and sign up.
2. Open [openrouter.ai/keys](https://openrouter.ai/keys), click **Create Key**, name it `LITI`, click **Create**.
3. **Important:** copy the key (it starts with `sk-or-...`). It is shown only once.
4. To top up, open [openrouter.ai/credits](https://openrouter.ai/credits) → **Add Credits**. $5 is enough to start.

> 💡 One analysis costs $0.01–0.30 depending on the model; some models are free.

---

## Step 3: Choose where to run LITI

| Where | Difficulty | Cost | Privacy |
|-----------|------------|----------|-----------|
| **Your own computer** | ⭐⭐ Medium | $0 | Best: data stays on your computer |
| **Railway** | ⭐ Very easy | $5/month | Anyone with the address can open it |
| **Render** | ⭐ Very easy | $0 (with limits) | Anyone with the address can open it |
| **Google Cloud Run** | ⭐⭐ Medium | $0–2/month | Anyone with the address can open it |

> ⚠️ The cloud options make LITI reachable by anyone who knows its address, and LITI has no login. Use them only for testing without real texts or a real key.

---

## Option A: On your own computer (Windows/Mac) — 15 minutes

Advantages:
- **Full privacy**: with a local model, nothing leaves your computer.
- **Free**: no hosting needed.
- **Works offline** with a local model.

Limitations:
- Works only while your computer is on.
- Available only on this computer. LITI listens on `127.0.0.1` by default.

### Windows

#### A1: Install Python (5 minutes)

1. Go to [python.org/downloads](https://www.python.org/downloads/).
2. Click **Download Python 3.x.x** and run the installer.
3. **Important:** tick ✅ **Add Python to PATH** at the bottom of the installer window.
4. Click **Install Now** and wait.

Check: open the **Command Prompt** (Win+R → `cmd` → Enter) and type:
```
python --version
```
It should show `Python 3.x.x`.

#### A2: Download LITI (3 minutes)

**With Git (recommended):**
```
git clone https://github.com/ukrserhiy/litios.git
cd litios
```

**Or as a ZIP:**
1. Open [github.com/ukrserhiy/litios](https://github.com/ukrserhiy/litios).
2. Click the green **Code** button → **Download ZIP**.
3. Unpack it, for example into `C:\LITI`.
4. In the Command Prompt go to the folder:
```
cd C:\LITI\litios-main
```

#### A3: Install the dependencies (2 minutes)

```
pip install -r requirements.txt
```

#### A4: Start LITI

```
python server.py
```

You will see:
```
 * Running on http://127.0.0.1:8080
```

Open **http://localhost:8080** in your browser.

✅ LITI is running on your computer.

> 💡 To stop it, press `Ctrl+C` in the Command Prompt.

#### Optional: a shortcut to start LITI

1. Create a file `start_liti.bat` in the LITI folder:
```batch
@echo off
cd /d C:\LITI\litios-main
python server.py
pause
```
2. Double-click it to start LITI.

---

### Mac

#### A1: Install Python (5 minutes)

Open **Terminal** (Cmd+Space → "Terminal") and type:

```bash
python3 --version
```

If it shows `Python 3.x.x`, you are ready. If not:

1. Install Homebrew (if you don't have it):
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
2. Install Python:
```bash
brew install python
```

#### A2: Download LITI (3 minutes)

```bash
git clone https://github.com/ukrserhiy/litios.git
cd litios
```

Or download the ZIP from GitHub and unpack it.

#### A3: Install the dependencies (2 minutes)

Install them into a virtual environment inside the LITI folder. Without it, recent Python versions on macOS refuse to install with the error `externally-managed-environment`.

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

#### A4: Start LITI

```bash
python server.py
```

Next time, open Terminal, go to the LITI folder and turn the environment on again before starting:

```bash
cd litios
source venv/bin/activate
python server.py
```

Open **http://localhost:8080** in your browser.

✅ LITI is running on your Mac.

> 💡 To stop it, press `Ctrl+C` in Terminal.

---

### Docker (for experienced users)

If you have Docker Desktop:

```bash
git clone https://github.com/ukrserhiy/litios.git
cd litios
docker-compose up -d
```

Open **http://localhost:8080**. Stop it with `docker-compose down`.

> ⚠️ Inside Docker, LITI listens on all network interfaces of the container. On your own computer that is fine; on a server it is reachable by anyone who knows the address.

---

## Option B: Railway (cloud) — 10 minutes

> ⚠️ Anyone with the address can open this LITI. Test only, without real texts or a real key.

**Cost:** $5/month (free $5 trial).

1. Go to [railway.app](https://railway.app) → **Login** → **Login with GitHub** and allow access.
2. Click **New Project** → **Deploy from GitHub repo**.
3. Choose `litios` (your fork). Railway starts the deployment automatically.
4. Open the `litios` service → **Settings** → **Networking** → **Generate Domain**.
5. Railway creates an address like `litios-production-xxxx.up.railway.app`.

---

## Option C: Google Cloud Run (cloud) — 20 minutes

> ⚠️ With `--allow-unauthenticated`, anyone with the address can open this LITI. Test only, without real texts or a real key.

**Cost:** $0 under 2 million requests per month.

### C1: Sign up for Google Cloud (10 minutes)

1. Go to [console.cloud.google.com](https://console.cloud.google.com) and sign in with a Google account.
2. Accept the terms. Google asks for a card for verification; it does not charge you without notice.

### C2: Create a project

1. Click the project list at the top → **New Project**.
2. Name: `liti-app` → **Create**. Make sure the project is selected.

### C3: Install the Google Cloud CLI (5 minutes)

- **Windows:** download the installer from [cloud.google.com/sdk/docs/install](https://cloud.google.com/sdk/docs/install), run it with the defaults, then open **Google Cloud SDK Shell**.
- **Mac:** `brew install google-cloud-sdk`

### C4: Sign in

```bash
gcloud auth login
```

### C5: Deploy

```bash
# Replace YOUR-USERNAME with your GitHub username
git clone https://github.com/YOUR-USERNAME/litios.git
cd litios
gcloud run deploy liti --source . --platform managed --region europe-west1 --allow-unauthenticated
```

If it asks to enable an API, type `y` and press Enter. After 3–5 minutes you will see:
```
Service URL: https://liti-xxxxx-ew.a.run.app
```

---

## Option D: Render (cloud) — 10 minutes

> ⚠️ Anyone with the address can open this LITI. Test only, without real texts or a real key.

**Cost:** $0 (free plan). The server sleeps after 15 minutes without use and takes about 30 seconds to wake up.

1. Go to [render.com](https://render.com) → **Get Started for Free** → sign up with **GitHub**.
2. **New +** → **Web Service** → **Build and deploy from a Git repository** → **Next**.
3. Find `litios` → **Connect**.
4. Settings: **Name** `liti`, **Region** the closest one, **Branch** `main`, **Runtime** `Docker`, **Instance Type** `Free`.
5. Click **Create Web Service** and wait 5–10 minutes. Your address will look like `liti.onrender.com`.

---

## First run

1. Open LITI in your browser.
2. Click the ⚙️ icon (Settings).
3. Under «Де працює модель» (where the model runs) choose:
   - **Ollama**, **LM Studio** or **Jan** for a local model: press the refresh button next to the model list and pick a model; or
   - **OpenRouter**: paste your key (`sk-or-...`) and choose a model, for example `Gemma 4 31B (FREE)` (free) or `Claude Haiku 4.5` (better results).
4. Turn on the scales you want.
5. Go back to the main page, type a name, paste your text and click «Запустити аналіз» (start analysis).

To try LITI without any model, use the «Велика п'ятірка без ШІ» (Big Five without AI) button under the text box. It reads only Ukrainian.

---

## Costs

| Component | Own computer | Railway | Cloud Run | Render |
|-----------|---------|---------|-----------|--------|
| Hosting | $0 | $5/month | $0–2/month | $0 |
| Local model | $0 | — | — | — |
| OpenRouter (optional) | $0–20/month* | $0–20/month* | $0–20/month* | $0–20/month* |

*Depends on the number of analyses and the model.

### Approximate cost of one OpenRouter analysis (20 scales)

| Model | Price | Quality |
|--------|------|--------|
| Gemma 4 31B (FREE) | $0.00 | ⭐⭐⭐ |
| DeepSeek V4 Flash | $0.01 | ⭐⭐⭐ |
| Claude Haiku 4.5 | $0.10 | ⭐⭐⭐⭐ |
| GPT-5.2 | $0.20 | ⭐⭐⭐⭐ |
| Claude Sonnet 5 | $0.30 | ⭐⭐⭐⭐⭐ |

Prices change; check [openrouter.ai/models](https://openrouter.ai/models).

---

## FAQ

### Is it safe to enter an API key?

The key is stored as plain text in the SQLite file `data/liti.db` on the machine where LITI runs and is sent only to OpenRouter. Anyone who can open your LITI can read it, so keep LITI on your own computer. With a local model you need no key at all.

### Can other people see my analyses?

On your own computer, no: LITI listens only on `127.0.0.1` by default. If LITI is reachable over a network or the internet, **yes**: there is no login, and anyone who can open the address can read the whole history. See [PRIVACY.md](PRIVACY.md).

### How do I delete my data?

One analysis: the delete button on its card in History. Everything: Settings → «Скинути налаштування» (reset settings). Or stop LITI and delete `data/liti.db`.

### I lost my OpenRouter key

Create a new one at [openrouter.ai/keys](https://openrouter.ai/keys) and delete the old one.

### Does it work on a phone?

The interface adapts to small screens, but a phone can reach LITI only if it runs on a network address, which exposes it to others. We do not recommend it for real texts.

### How do I update LITI?

- **Own computer:** `git pull` in the LITI folder, then start it again.
- **Railway/Render:** automatically when your fork is updated.
- **Cloud Run:** run `git pull` and the deploy command again.

### How long does an analysis take?

With OpenRouter, 30–60 seconds for 20 scales. With a local model it depends on your hardware: from seconds with a graphics card to several minutes without one.

### Is there a text size limit?

We recommend up to 8,000 words (about 30 pages). For longer texts, choose the key parts.

### Which languages does it work with?

LITI is built for Ukrainian first: the interface and the «Велика п'ятірка без ШІ» (Big Five without AI) mode are Ukrainian. The model-based scales can read texts in other languages that the chosen model understands, but they have not been checked on them.

---

## Need help?

Open an issue on [GitHub Issues](https://github.com/ukrserhiy/litios/issues), describe the problem in as much detail as you can and add screenshots if possible.

---
---

# Повний гайд: Як встановити LITI з нуля

Цей гайд написаний для людей без технічного досвіду. Якщо ви ніколи не працювали з серверами чи програмуванням — цей гайд для вас.

> **Спершу про приватність.** У LITI нема входу з паролем. Будь-хто, хто може відкрити його адресу, бачить історію аналізів і збережений ключ API. Найбезпечніше — запускати LITI на своєму комп'ютері (Варіант A) з локальною моделлю. Не викладайте в інтернет LITI зі справжніми текстами чи справжнім ключем. Докладно: [PRIVACY.md](PRIVACY.md).

---

## Зміст

1. [Що вам знадобиться](#що-вам-знадобиться)
2. [Крок 1: Реєстрація на GitHub](#крок-1-реєстрація-на-github-5-хвилин)
3. [Крок 2: Отримання API ключа OpenRouter](#крок-2-отримання-api-ключа-openrouter-5-хвилин)
4. [Крок 3: Вибір платформи для хостингу](#крок-3-вибір-платформи-для-хостингу)
5. [Варіант A: Локально на вашому комп'ютері (Windows/Mac)](#варіант-a-локально-на-вашому-компютері-windowsmac--15-хвилин)
6. [Варіант B: Railway (найпростіший хмарний)](#варіант-b-railway-найпростіший-хмарний--10-хвилин)
7. [Варіант C: Google Cloud Run (безкоштовний)](#варіант-c-google-cloud-run-безкоштовний--20-хвилин)
8. [Варіант D: Render (простий + безкоштовний)](#варіант-d-render-простий--безкоштовний--10-хвилин)
9. [Після встановлення: Перший запуск](#після-встановлення-перший-запуск)
10. [Вартість використання](#вартість-використання)
11. [Часті питання](#часті-питання)

---

## Що вам знадобиться

| Що | Навіщо | Вартість |
|----|--------|----------|
| Email | Для реєстрацій (лише хмара або OpenRouter) | Безкоштовно |
| Банківська картка | Для верифікації в хмарі або OpenRouter (гроші не знімуть одразу) | — |
| 30-40 хвилин часу | На все налаштування | — |

**Загальна вартість:** $0 на своєму комп'ютері з локальною моделлю; від $0 до $5/місяць за хмарний хостинг, плюс оплата моделі, якщо користуєтесь OpenRouter.

---

## Крок 1: Реєстрація на GitHub (5 хвилин)

GitHub — це сайт де зберігається код програми LITI. Для Варіанту A акаунт не потрібен (можна завантажити ZIP). Для хмарних варіантів потрібна власна копія коду.

### Інструкція:

1. Перейдіть на [github.com](https://github.com)
2. Натисніть **"Sign up"** (зелена кнопка вгорі праворуч)
3. Введіть:
   - Email
   - Придумайте пароль
   - Придумайте username (ім'я користувача, латиницею)
4. Пройдіть капчу (puzzle)
5. Підтвердіть email (перейдіть за посиланням у листі)

✅ **Готово!** Тепер у вас є GitHub акаунт.

### Форк репозиторію (копіювання коду собі):

1. Перейдіть на [github.com/ukrserhiy/litios](https://github.com/ukrserhiy/litios)
2. Натисніть кнопку **"Fork"** (вгорі праворуч)
3. На новій сторінці натисніть **"Create fork"**
4. Зачекайте кілька секунд

✅ **Готово!** Тепер у вас є власна копія LITI за адресою `github.com/ваш-username/litios`

---

## Крок 2: Отримання API ключа OpenRouter (5 хвилин)

> 💡 **Можна без ключа.** Локальна модель (Ollama, LM Studio, Jan) безкоштовна, і текст не залишає ваш комп'ютер. Як налаштувати: [Запуск із локальною моделлю](README.md#запуск-із-локальною-моделлю). Тоді цей крок можна пропустити.

OpenRouter — це сервіс який надає доступ до AI моделей (Claude, GPT, Gemini). З OpenRouter **ваш текст залишає комп'ютер**: його отримують OpenRouter і компанія, чию модель ви обрали.

### Інструкція:

1. Перейдіть на [openrouter.ai](https://openrouter.ai)
2. Натисніть **"Sign In"** → **"Sign up"**
3. Зареєструйтесь через Google або Email
4. Після входу перейдіть в [openrouter.ai/keys](https://openrouter.ai/keys)
5. Натисніть **"Create Key"**
6. Назва: `LITI` (або будь-яка інша)
7. Натисніть **"Create"**
8. **ВАЖЛИВО:** Скопіюйте ключ (починається з `sk-or-...`) і збережіть його в надійному місці. Він показується лише один раз!

### Поповнення балансу:

1. Перейдіть в [openrouter.ai/credits](https://openrouter.ai/credits)
2. Натисніть **"Add Credits"**
3. Введіть суму ($5-10 вистачить надовго)
4. Оплатіть карткою

> 💡 **Порада:** Почніть з $5. Один аналіз коштує $0.01-0.30 залежно від моделі. $5 вистачить на 50-500 аналізів.

✅ **Готово!** У вас є API ключ для AI.

---

## Крок 3: Вибір платформи для хостингу

"Хостинг" — це сервер де буде працювати LITI. Є чотири варіанти:

| Платформа | Складність | Вартість | Приватність | Рекомендація |
|-----------|------------|----------|-----------|--------------|
| **Локально (ваш комп'ютер)** | ⭐⭐ Середньо | $0 | Дані лишаються у вас | Рекомендовано |
| **Railway** | ⭐ Дуже просто | $5/міс | Відкрити може будь-хто з адресою | Лише для тестування |
| **Render** | ⭐ Дуже просто | $0 (з обмеженнями) | Відкрити може будь-хто з адресою | Лише для тестування |
| **Google Cloud Run** | ⭐⭐ Середньо | $0-2/міс | Відкрити може будь-хто з адресою | Лише для тестування |

> ⚠️ У хмарі LITI доступний кожному, хто знає адресу, а входу з паролем нема. Використовуйте хмару лише для тестування, без справжніх текстів і справжнього ключа.

---

## Варіант A: Локально на вашому комп'ютері (Windows/Mac) — 15 хвилин

Цей варіант дозволяє запустити LITI прямо на вашому комп'ютері. Переваги:
- **Повна приватність** — з локальною моделлю дані не покидають ваш комп'ютер
- **Безкоштовно** — не потрібен хостинг
- **Працює офлайн** — з локальною моделлю інтернет не потрібен

Недоліки:
- Працює тільки коли комп'ютер увімкнений
- Доступний тільки з вашого комп'ютера (LITI за замовчуванням слухає лише `127.0.0.1`)

### Для Windows

#### Крок A1: Встановлення Python (5 хвилин)

1. Перейдіть на [python.org/downloads](https://www.python.org/downloads/)
2. Натисніть жовту кнопку **"Download Python 3.x.x"**
3. Запустіть завантажений файл
4. **ВАЖЛИВО:** Поставте галочку ✅ **"Add Python to PATH"** внизу вікна інсталятора
5. Натисніть **"Install Now"**
6. Дочекайтесь завершення

Перевірка: відкрийте **Командний рядок** (Win+R → `cmd` → Enter) і введіть:
```
python --version
```
Має показати `Python 3.x.x`

#### Крок A2: Завантаження LITI (3 хвилини)

**Варіант 1: Через Git (рекомендовано)**

Якщо у вас є Git:
```
git clone https://github.com/ukrserhiy/litios.git
cd litios
```

**Варіант 2: Завантаження ZIP**

1. Перейдіть на [github.com/ukrserhiy/litios](https://github.com/ukrserhiy/litios)
2. Натисніть зелену кнопку **"Code"** → **"Download ZIP"**
3. Розпакуйте архів у зручну папку (наприклад, `C:\LITI`)
4. Відкрийте Командний рядок і перейдіть в папку:
```
cd C:\LITI\litios-main
```

#### Крок A3: Встановлення залежностей (2 хвилини)

В командному рядку виконайте:
```
pip install -r requirements.txt
```

#### Крок A4: Запуск LITI

```
python server.py
```

Ви побачите:
```
 * Running on http://127.0.0.1:8080
```

Відкрийте браузер і перейдіть на **http://localhost:8080**

✅ **Готово!** LITI працює на вашому комп'ютері.

> 💡 **Порада:** Щоб зупинити сервер, натисніть `Ctrl+C` в командному рядку.

#### Створення ярлика для швидкого запуску (опціонально)

1. Створіть файл `start_liti.bat` в папці LITI:
```batch
@echo off
cd /d C:\LITI\litios-main
python server.py
pause
```
2. Двічі клікніть на файл щоб запустити LITI

---

### Для Mac

#### Крок A1: Встановлення Python (5 хвилин)

Mac зазвичай має Python, але перевіримо. Відкрийте **Terminal** (Cmd+Space → "Terminal") і введіть:

```bash
python3 --version
```

Якщо показує `Python 3.x.x` — все готово. Якщо ні:

1. Встановіть Homebrew (якщо ще не встановлений):
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

2. Встановіть Python:
```bash
brew install python
```

#### Крок A2: Завантаження LITI (3 хвилини)

```bash
git clone https://github.com/ukrserhiy/litios.git
cd litios
```

Або завантажте ZIP з GitHub і розпакуйте.

#### Крок A3: Встановлення залежностей (2 хвилини)

Залежності ставимо у віртуальне середовище в папці LITI. Без нього нові версії Python на Mac відхиляють встановлення з помилкою `externally-managed-environment`.

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

#### Крок A4: Запуск LITI

```bash
python server.py
```

Наступного разу відкрийте Terminal, перейдіть у папку LITI і перед запуском знову увімкніть середовище:

```bash
cd litios
source venv/bin/activate
python server.py
```

Відкрийте браузер: **http://localhost:8080**

✅ **Готово!** LITI працює на вашому Mac.

> 💡 **Порада:** Щоб зупинити сервер, натисніть `Ctrl+C` в терміналі.

---

### Запуск через Docker (для досвідчених)

Якщо у вас встановлений Docker Desktop:

```bash
git clone https://github.com/ukrserhiy/litios.git
cd litios
docker-compose up -d
```

Відкрийте: **http://localhost:8080**

Зупинка: `docker-compose down`

> ⚠️ У Docker LITI слухає всі мережеві інтерфейси контейнера. На своєму комп'ютері це нормально; на сервері його зможе відкрити будь-хто, хто знає адресу.

---

## Варіант B: Railway (найпростіший хмарний) — 10 хвилин

> ⚠️ Такий LITI може відкрити будь-хто з адресою. Лише для тестування, без справжніх текстів і ключа.

Railway — найпростіший спосіб запустити LITI в хмарі. Буквально кілька кліків.

**Вартість:** $5/місяць (є безкоштовний trial на $5)

### Інструкція:

1. Перейдіть на [railway.app](https://railway.app)
2. Натисніть **"Login"** → **"Login with GitHub"**
3. Дозвольте Railway доступ до вашого GitHub
4. На головній сторінці натисніть **"New Project"**
5. Виберіть **"Deploy from GitHub repo"**
6. Знайдіть і виберіть `litios` (ваш форк)
7. Railway автоматично почне деплой

### Налаштування домену:

1. Після деплою натисніть на сервіс `litios`
2. Перейдіть у вкладку **"Settings"**
3. Знайдіть секцію **"Networking"** → **"Generate Domain"**
4. Railway створить URL типу `litios-production-xxxx.up.railway.app`

✅ **Готово!** LITI працює за вашим URL.

---

## Варіант C: Google Cloud Run (безкоштовний) — 20 хвилин

> ⚠️ З `--allow-unauthenticated` такий LITI може відкрити будь-хто з адресою. Лише для тестування, без справжніх текстів і ключа.

Google Cloud Run — безкоштовний для невеликого навантаження, але потребує трохи більше налаштувань.

**Вартість:** $0 при <2 млн запитів/місяць (вам вистачить)

### Крок C1: Реєстрація в Google Cloud (10 хвилин)

1. Перейдіть на [console.cloud.google.com](https://console.cloud.google.com)
2. Увійдіть через Google акаунт
3. Погодьтесь з умовами використання
4. **Важливо:** Google попросить додати картку — це для верифікації. Гроші не спишуть без вашого відома.

### Крок C2: Створення проекту

1. Натисніть на випадаючий список проектів вгорі (біля "Google Cloud")
2. Натисніть **"New Project"**
3. Назва: `liti-app`
4. Натисніть **"Create"**
5. Переконайтесь що проект вибраний (назва показується вгорі)

### Крок C3: Встановлення Google Cloud CLI (5 хвилин)

Це програма для керування Google Cloud з вашого комп'ютера.

**Windows:**
1. Завантажте інсталятор: [cloud.google.com/sdk/docs/install](https://cloud.google.com/sdk/docs/install)
2. Запустіть завантажений файл
3. Дотримуйтесь інструкцій (все за замовчуванням)
4. Після встановлення відкрийте **"Google Cloud SDK Shell"** (з'явиться в меню Пуск)

**Mac:**
```bash
# Відкрийте Terminal і виконайте:
brew install google-cloud-sdk
```

### Крок C4: Авторизація

Відкрийте термінал (Google Cloud SDK Shell на Windows або Terminal на Mac) і виконайте:

```bash
gcloud auth login
```

Відкриється браузер — увійдіть у ваш Google акаунт і дозвольте доступ.

### Крок C5: Клонування та деплой

```bash
# Клонувати ваш форк (замініть YOUR-USERNAME на ваш GitHub username)
git clone https://github.com/YOUR-USERNAME/litios.git

# Перейти в папку
cd litios

# Деплой на Cloud Run
gcloud run deploy liti --source . --platform managed --region europe-west1 --allow-unauthenticated
```

Якщо запитає увімкнути API — введіть `y` і натисніть Enter.

Зачекайте 3-5 хвилин. В кінці ви побачите:
```
Service URL: https://liti-xxxxx-ew.a.run.app
```

✅ **Готово!** LITI працює за цим URL.

---

## Варіант D: Render (простий + безкоштовний) — 10 хвилин

> ⚠️ Такий LITI може відкрити будь-хто з адресою. Лише для тестування, без справжніх текстів і ключа.

Render — безкоштовний, але сервер "засинає" після 15 хвилин неактивності і потребує ~30 секунд на "прокидання".

**Вартість:** $0 (безкоштовний план)

### Інструкція:

1. Перейдіть на [render.com](https://render.com)
2. Натисніть **"Get Started for Free"**
3. Виберіть **"GitHub"** для реєстрації
4. Дозвольте доступ до GitHub
5. На Dashboard натисніть **"New +"** → **"Web Service"**
6. Виберіть **"Build and deploy from a Git repository"** → **"Next"**
7. Знайдіть `litios` і натисніть **"Connect"**
8. Налаштування:
   - **Name:** `liti`
   - **Region:** `Frankfurt (EU Central)` або найближчий
   - **Branch:** `main`
   - **Runtime:** `Docker`
   - **Instance Type:** `Free`
9. Натисніть **"Create Web Service"**

Зачекайте 5-10 хвилин на деплой. Ваш URL буде типу `liti.onrender.com`.

✅ **Готово!** LITI працює за вашим URL.

---

## Після встановлення: Перший запуск

1. Відкрийте LITI в браузері
2. Натисніть іконку ⚙️ (налаштування)
3. У розділі «Де працює модель» оберіть:
   - **Ollama**, **LM Studio** або **Jan** для локальної моделі: натисніть кнопку оновлення біля списку моделей і виберіть модель; або
   - **OpenRouter**: вставте ключ (`sk-or-...`) і виберіть модель, наприклад `Gemma 4 31B (FREE)` (безкоштовно) або `Claude Haiku 4.5` (кращі результати)
4. Увімкніть потрібні шкали
5. Поверніться на головну сторінку, введіть ім'я, вставте текст і натисніть **«Запустити аналіз»**

Спробувати LITI без жодної моделі можна кнопкою **«Велика п'ятірка без ШІ»** під полем тексту. Вона читає лише українську.

🎉 **Вітаємо!** LITI працює!

---

## Вартість використання

### Щомісячні витрати

| Компонент | Свій комп'ютер | Railway | Cloud Run | Render |
|-----------|---------|---------|-----------|--------|
| Хостинг | $0 | $5/міс | $0-2/міс | $0 |
| Локальна модель | $0 | — | — | — |
| OpenRouter (за бажанням) | $0-20/міс* | $0-20/міс* | $0-20/міс* | $0-20/міс* |

*Залежить від кількості аналізів та обраної моделі

### Приблизна вартість одного аналізу через OpenRouter (20 шкал)

| Модель | Ціна | Якість |
|--------|------|--------|
| Gemma 4 31B (FREE) | $0.00 | ⭐⭐⭐ |
| DeepSeek V4 Flash | $0.01 | ⭐⭐⭐ |
| Claude Haiku 4.5 | $0.10 | ⭐⭐⭐⭐ |
| GPT-5.2 | $0.20 | ⭐⭐⭐⭐ |
| Claude Sonnet 5 | $0.30 | ⭐⭐⭐⭐⭐ |

Ціни змінюються; актуальні — на [openrouter.ai/models](https://openrouter.ai/models).

---

## Часті питання

### Чи безпечно вводити API ключ?

Ключ зберігається відкритим текстом у файлі SQLite `data/liti.db` на комп'ютері, де працює LITI, і надсилається лише до OpenRouter. Будь-хто, хто може відкрити ваш LITI, може його прочитати, тому тримайте LITI на своєму комп'ютері. З локальною моделлю ключ не потрібен.

### Чи можуть інші бачити мої аналізи?

На вашому комп'ютері — ні: LITI за замовчуванням слухає лише `127.0.0.1`. Якщо LITI доступний через мережу чи інтернет — **так**: входу з паролем нема, і будь-хто з адресою бачить усю історію. Див. [PRIVACY.md](PRIVACY.md).

### Як видалити свої дані?

Один аналіз — кнопка видалення на його картці в Історії. Усе — Налаштування → «Скинути налаштування». Або зупиніть LITI і видаліть файл `data/liti.db`.

### Що робити якщо забув API ключ?

Створіть новий на [openrouter.ai/keys](https://openrouter.ai/keys). Старий ключ можна видалити.

### Чи можна використовувати з телефону?

Інтерфейс пристосований до малих екранів, але телефон дістанеться до LITI, лише якщо той працює на мережевій адресі, а тоді його можуть відкрити й інші. Для справжніх текстів не радимо.

### Як оновити LITI до нової версії?

**Свій комп'ютер:** `git pull` у папці LITI і запустіть знову.

**Railway/Render:** Автоматично при оновленні GitHub репозиторію.

**Cloud Run:** Виконайте команду деплою ще раз:
```bash
cd litios
git pull
gcloud run deploy liti --source . --platform managed --region europe-west1 --allow-unauthenticated
```

### Скільки часу займає один аналіз?

Через OpenRouter — 30-60 секунд для 20 шкал. З локальною моделлю — залежить від комп'ютера: від секунд з відеокартою до кількох хвилин без неї.

### Чи є обмеження на розмір тексту?

Рекомендовано до 8000 слів (~30 сторінок). Для довших текстів краще виділити ключові частини.

### З якими мовами працює LITI?

LITI створено насамперед для української: інтерфейс і режим «Велика п'ятірка без ШІ» українські. Шкали через модель можуть читати тексти іншими мовами, які розуміє обрана модель, але на них не перевірялися.

---

## Потрібна допомога?

- Створіть питання на [GitHub Issues](https://github.com/ukrserhiy/litios/issues)
- Опишіть проблему максимально детально
- Додайте скріншоти якщо можливо

---

**Загальний час налаштування:** 30-40 хвилин
**Складність:** ⭐⭐ (для нетехнічних користувачів)

**Код і оновлення:** [github.com/ukrserhiy/litios](https://github.com/ukrserhiy/litios)
