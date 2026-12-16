# LITI Open

<p align="center">
  <img src="Union.png" alt="LITI logo" width="160">
</p>

<p align="center"><b>English</b> · <a href="#liti-open-українською">Українською</a></p>

**LITI Open** is an open-source psycholinguistic tool for self-knowledge. It reads how a person speaks and writes (word choice, grammar, how they talk about themselves, the future, effort and fatigue) and will show the language markers behind personality traits and emotional state, with an explanation of what each marker means and what research it rests on.

The tool is built for the person being analysed. It is not meant for judging other people.

> **Status.** LITI started as an internal HR tool. In December 2025 we released its code under the MIT license. This repository is now being rebuilt into a self-knowledge tool that runs on the person's own device. The current version still works as described in [How it works today](#how-it-works-today), including the cloud step.

## Why

Language reveals a lot about a person. Employers, ad platforms and "emotion AI" vendors already use this, usually on their own servers, with formulas nobody can check. The person being analysed is the last to see the result, if they see it at all.

We want the opposite:

- the analysis runs where the person is, on their phone or laptop;
- the markers and their scientific basis are public, so anyone can check them;
- the conclusions belong to the person they are about.

## How it works today

1. You paste a text or transcript: your journal, a voice note transcript, a conversation with yourself.
2. You choose which scales to analyse.
3. The text is sent from your browser to a language model. You choose where the model runs. With a local model (Ollama, LM Studio, Jan) the text stays on your computer. With the cloud service [OpenRouter](https://openrouter.ai) and your own API key, **the text leaves your device**: OpenRouter and the model provider you choose will receive it.
4. LITI shows a score from 0 to 10 for each scale. It does not yet show which markers it found in your text.
5. History is stored locally in SQLite on the machine where you run LITI.

There is no account, no analytics and no data collection by us. The cloud model call in step 3 is the part we are replacing (see [Roadmap](#roadmap)). What is stored, where the text goes and how to delete it: [PRIVACY.md](PRIVACY.md).

## Roadmap

| Stage | What changes |
|---|---|
| 1 | **Open marker library.** Every psycholinguistic and voice marker published separately under CC BY, with an explanation and its sources. |
| 2 | **Text analysis in the browser.** No server and no cloud model; works offline as an installable web app (PWA). |
| 3 | **Voice analysis in the browser.** Acoustic features of the voice (tension, tempo, pauses) computed on the device. The recording never leaves it. |
| 4 | **Open validation study.** Markers compared with validated questionnaires on volunteers who chose to share anonymous data. Methods and results published, including markers that did not work. |
| 5 | **Norms for other languages.** A guide to building a corpus and language norms for your own language. Ukrainian goes first. |

The roadmap is shaped together with psychologists, peer-support volunteers and people who use the tool.

## Scales

LITI currently estimates 28 scales from language:

- **Big Five:** Conscientiousness, Extraversion, Agreeableness, Neuroticism, Openness
- **HEXACO:** Honesty-Humility
- **Dark Triad:** Narcissism, Machiavellianism, Psychopathy
- **PsyCap:** Hope, Self-efficacy, Resilience, Optimism
- **IPC:** Agency, Communion
- **Regulatory Focus:** Promotion, Prevention
- **Self-Determination Theory:** Autonomy, Competence, Relatedness
- **MBTI (4 dimensions)** and **DISC (4 styles):** popular typologies with weak scientific support. They are kept only for comparison and should not be read as evidence about a person.

**Important.** The questionnaires behind these scales are validated. Estimating them from language is an active research area, and the markers used here have not yet been validated for this purpose. Treat the results as a mirror for reflection, not as a measurement.

## Ethics and limits

- LITI is a self-reflection tool. It is not a medical or psychological diagnosis and does not replace a specialist.
- Do not use LITI to make decisions about other people (hiring, promotion, admission, scoring) without their informed consent. Under the EU AI Act, emotion recognition in the workplace and in education is prohibited.
- If you analyse someone else's text, tell them and show them the result.

## Quick start

### Docker

```bash
git clone https://github.com/ukrserhiy/litios.git
cd litios
docker-compose up -d
# open http://localhost:8080
```

### Python

```bash
git clone https://github.com/ukrserhiy/litios.git
cd litios
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate
pip install -r requirements.txt
python server.py
# open http://localhost:8080
```

### Setup

1. Create an API key at [openrouter.ai/keys](https://openrouter.ai/keys).
2. Open **Settings** (gear icon) and paste the key.
3. Choose a model. `Gemma 4 31B (FREE)` costs nothing; `Claude Haiku 4.5` gives better results.
4. Turn on the scales you want.

These steps are for OpenRouter. To run without a key and without sending the text anywhere, see [Run with a local model](#run-with-a-local-model).

Step-by-step guide for beginners: [INSTALL_GUIDE.md](INSTALL_GUIDE.md).

### Run with a local model

No API key, no account, and the text never leaves your computer.

1. Install [Ollama](https://ollama.com/download).
2. Download an open model in a terminal: `ollama pull gemma3`
3. In LITI open **Settings**, under «Де працює модель» (where the model runs) choose **Ollama**, press the refresh button next to the model list and pick the model.

[LM Studio](https://lmstudio.ai) and [Jan](https://jan.ai) work the same way: choose them in the same list. In LM Studio, start the server and turn on CORS in its settings. Any other OpenAI-compatible server (llama.cpp, vLLM, your organisation's server) goes under «Інша адреса…» (other address).

We have not yet compared the scores from open models with the cloud ones. Speed depends on the hardware. On a laptop with a 12 GB graphics card, Gemma 4 12B in LM Studio scored 3 scales in 5 seconds and wrote the personality description in 80 seconds. Without a graphics card expect several minutes.

### Big Five without AI

The «Велика п'ятірка без ШІ» (Big Five without AI) button under the text box needs no model and no key. The browser counts Ukrainian word stems, phrases and speech patterns for each of the five traits («I» versus «we», hedges, filler words, politeness, structure words, verb aspect, vocabulary diversity) and turns them into scores from 1 to 10. The text stays on your computer. It needs at least 50 words and reads only Ukrainian.

We checked it on 59 public Ukrainian interviews: the two halves of one conversation rank the same person similarly (rank correlation 0.72 for Extraversion, 0.35–0.49 for the other traits). The scores bunch together: most people get 4–5 for Openness, and Neuroticism rarely goes above 4. The result shows which words a person chooses and puts them on a 1–10 scale. It is not a psychological test.

## Tech stack

- Backend: Python 3.11, Flask, SQLite
- Frontend: vanilla JavaScript and CSS, no frameworks
- Models: any OpenAI-compatible server: a local one (Ollama, LM Studio, Jan, llama.cpp) or the cloud service OpenRouter
- Deployment: Docker, Gunicorn

## Project structure

```
litios/
├── server.py           # Flask server, SQLite, API
├── index.html          # the whole frontend
├── data/
│   ├── prompts.json    # scales, markers and model settings
│   └── liti.db         # SQLite database (created automatically)
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── INSTALL_GUIDE.md
```

## Related open work

- **LITI Pantheon:** 112 psycholinguistic portraits of Ukrainian writers and public figures (Shevchenko, Lesya Ukrainka, Stus and others), built from their letters and diaries: [liti.org.ua](https://liti.org.ua)
- **Ukrainian language corpora:** about 4 million words used to build Ukrainian speech norms.

## Contributing

We especially welcome:

- psychologists and linguists who can review markers and their sources;
- people who want to build norms for their own language;
- developers interested in on-device text and voice analysis.

Open an [issue](https://github.com/ukrserhiy/litios/issues) or send a pull request.

Please follow our [Code of Conduct](CODE_OF_CONDUCT.md). Deployment options: [DEPLOY.md](DEPLOY.md).

## Author

**Serhii Sauta**, PhD in Psychology (psycholinguistics).
[Google Scholar](https://scholar.google.com/citations?user=Q_boWawAAAAJ)

LITI received the 2024 "Technology Solution of the Year" award from the Union of Ukrainian Entrepreneurs (SUP).

## License

Code: [MIT](LICENSE). Marker descriptions and research materials will be published under CC BY 4.0.

---

# LITI Open українською

**LITI Open** — відкритий психолінгвістичний інструмент для самопізнання. Він читає, як людина говорить і пише (вибір слів, граматика, те, як вона говорить про себе, про майбутнє, зусилля і втому), і покаже мовні маркери, що стоять за рисами особистості й емоційним станом. До кожного маркера буде пояснення: що він означає і на які дослідження спирається.

Інструмент зроблено для людини, яку аналізують. Для оцінювання інших людей він не призначений.

> **Стан.** LITI починався як внутрішній HR-інструмент. У грудні 2025 року ми відкрили його код під ліцензією MIT. Зараз цей репозиторій перебудовується в інструмент самопізнання, що працює на пристрої самої людини. Поточна версія працює так, як описано в розділі [Як це працює сьогодні](#як-це-працює-сьогодні), разом із хмарним кроком.

## Навіщо

Мова багато розповідає про людину. Роботодавці, рекламні платформи й постачальники «емоційного ШІ» вже цим користуються, зазвичай на власних серверах і за формулами, які ніхто не може перевірити. Людина, яку аналізують, бачить результат останньою, якщо взагалі бачить.

Ми хочемо навпаки:

- аналіз відбувається там, де людина: на її телефоні чи ноутбуці;
- маркери та їхнє наукове підґрунтя відкриті, тож перевірити їх може будь-хто;
- висновки належать людині, про яку вони.

## Як це працює сьогодні

1. Ви вставляєте текст або транскрипт: свій щоденник, розшифровку голосової нотатки, розмову із собою.
2. Обираєте шкали для аналізу.
3. Текст іде з вашого браузера до мовної моделі. Де працює модель, обираєте ви. З локальною моделлю (Ollama, LM Studio, Jan) текст лишається на вашому комп'ютері. З хмарним сервісом [OpenRouter](https://openrouter.ai) і вашим власним API-ключем **текст залишає ваш пристрій**: його отримають OpenRouter і постачальник моделі, яку ви обрали.
4. LITI показує бал від 0 до 10 за кожною шкалою. Які саме маркери він знайшов у вашому тексті, він поки не показує.
5. Історія зберігається локально в SQLite на машині, де ви запустили LITI.

Облікового запису, аналітики й збору даних з нашого боку немає. Хмарний виклик моделі з кроку 3 ми якраз замінюємо (див. [План](#план)). Що зберігається, куди йде текст і як його видалити: [PRIVACY.md](PRIVACY.md#українська).

## План

| Етап | Що змінюється |
|---|---|
| 1 | **Відкрита бібліотека маркерів.** Кожен психолінгвістичний і голосовий маркер опубліковано окремо під CC BY, з поясненням і джерелами. |
| 2 | **Аналіз тексту в браузері.** Без сервера і без хмарної моделі; працює офлайн як вебзастосунок, який можна встановити (PWA). |
| 3 | **Аналіз голосу в браузері.** Акустичні ознаки голосу (напруга, темп, паузи) обчислюються на пристрої. Запис його не залишає. |
| 4 | **Відкрите валідаційне дослідження.** Маркери порівнюємо з валідованими опитувальниками на добровольцях, які самі погодилися поділитися анонімними даними. Методику й результати публікуємо, разом із маркерами, які не спрацювали. |
| 5 | **Норми для інших мов.** Посібник, як зібрати корпус і побудувати мовні норми для своєї мови. Українська буде першою. |

План ми формуємо разом із психологами, волонтерами взаємопідтримки та людьми, які користуються інструментом.

## Шкали

Зараз LITI оцінює за мовленням 28 шкал.

### Big Five (Велика п'ятірка)

| Шкала | Опис |
|-------|------|
| Сумлінність | Організованість, відповідальність, планування |
| Екстраверсія | Соціальність, енергійність, комунікабельність |
| Приязність | Співпраця, емпатія, доброзичливість |
| Нейротизм | Емоційна нестабільність, тривожність |
| Відкритість | Креативність, допитливість, новаторство |

### HEXACO

| Шкала | Опис |
|-------|------|
| Чесність-Смиренність | Щирість, скромність, етичність |

### Dark Triad (Темна тріада)

| Шкала | Опис |
|-------|------|
| Нарцисизм | Грандіозність, потреба у визнанні |
| Макіавеллізм | Маніпулятивність, цинізм |
| Психопатія | Брак емпатії, імпульсивність |

### PsyCap (Психологічний капітал)

| Шкала | Опис |
|-------|------|
| Надія | Цілеспрямованість, пошук альтернатив |
| Самоефективність | Впевненість у власних здібностях |
| Стійкість | Відновлення після невдач |
| Оптимізм | Позитивні очікування |

### Інші шкали

- **IPC:** Агентність, Комунальність
- **Regulatory Focus:** Фокус просування, Фокус запобігання
- **Теорія самодетермінації (SDT):** Автономія, Компетентність, Зв'язаність

### MBTI і DISC

**MBTI (4 виміри)** і **DISC (4 стилі)** — популярні типології зі слабким науковим підґрунтям. Вони лишаються тільки для порівняння, і доказом чогось про людину їх вважати не можна.

**Важливо.** Опитувальники, на яких засновані ці шкали, валідовані. Оцінювання тих самих шкал за мовленням — активна галузь досліджень, і маркери, використані тут, для цього ще не валідовані. Сприймайте результат як дзеркало для роздумів. Вимірюванням він не є.

## Етика й обмеження

- LITI — інструмент саморефлексії. Це не медичний і не психологічний діагноз, і фахівця він не замінює.
- Не використовуйте LITI для рішень про інших людей (найм, підвищення, вступ, скоринг) без їхньої поінформованої згоди. За Актом ЄС про штучний інтелект розпізнавання емоцій на робочому місці та в освіті заборонене.
- Якщо аналізуєте чужий текст, скажіть про це людині й покажіть їй результат.

## Швидкий старт

### Docker

```bash
git clone https://github.com/ukrserhiy/litios.git
cd litios
docker-compose up -d
# відкрийте http://localhost:8080
```

### Python

```bash
git clone https://github.com/ukrserhiy/litios.git
cd litios
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate
pip install -r requirements.txt
python server.py
# відкрийте http://localhost:8080
```

### Налаштування

1. Створіть API-ключ на [openrouter.ai/keys](https://openrouter.ai/keys).
2. Відкрийте **Налаштування** (іконка шестерні) і вставте ключ.
3. Оберіть модель. `Gemma 4 31B (FREE)` нічого не коштує; `Claude Haiku 4.5` дає кращий результат.
4. Увімкніть потрібні шкали.

Ці кроки для OpenRouter. Щоб працювати без ключа й нікуди не надсилати текст, див. [Запуск із локальною моделлю](#запуск-із-локальною-моделлю).

Покрокова інструкція для початківців: [INSTALL_GUIDE.md](INSTALL_GUIDE.md).

### Запуск із локальною моделлю

Без API-ключа й облікового запису, текст не залишає ваш комп'ютер.

1. Встановіть [Ollama](https://ollama.com/download).
2. Завантажте відкриту модель у терміналі: `ollama pull gemma3`
3. У LITI відкрийте **Налаштування**, у списку «Де працює модель» виберіть **Ollama**, натисніть кнопку оновлення біля списку моделей і оберіть модель.

[LM Studio](https://lmstudio.ai) і [Jan](https://jan.ai) підключаються так само, через той самий список. У LM Studio запустіть сервер і ввімкніть у його налаштуваннях CORS. Будь-який інший OpenAI-сумісний сервер (llama.cpp, vLLM, сервер вашої організації) — пункт «Інша адреса…».

Бали відкритих моделей ми ще не порівнювали з хмарними. Швидкість залежить від заліза. На ноутбуці з відеокартою на 12 ГБ Gemma 4 12B у LM Studio оцінила 3 шкали за 5 секунд, а опис особистості написала за 80 секунд. Без відеокарти розраховуйте на кілька хвилин.

### Велика п'ятірка без ШІ

Кнопка «Велика п'ятірка без ШІ» під полем тексту працює без моделі й ключа. Браузер рахує українські основи слів, фрази й особливості мовлення для кожної з п'яти рис («я» проти «ми», хеджі, слова-паразити, ввічливість, структурні слова, вид дієслів, різноманітність словника) і переводить їх у бали від 1 до 10. Текст не залишає комп'ютер. Потрібно щонайменше 50 слів, і лише українською.

Ми перевірили її на 59 публічних інтерв'ю українською: у двох половинах однієї розмови людина отримує схоже місце серед інших (рангова кореляція 0,72 для Екстраверсії, 0,35–0,49 для решти рис). Бали скупчуються: більшість людей отримує 4–5 за Відкритість, а Нейротизм рідко буває вищим за 4. Результат показує, які слова людина обирає, і ставить їх на шкалу 1–10. Психологічним тестом він не є.

## Технічний стек

- Backend: Python 3.11, Flask, SQLite
- Frontend: чистий JavaScript і CSS, без фреймворків
- Моделі: будь-який OpenAI-сумісний сервер: локальний (Ollama, LM Studio, Jan, llama.cpp) або хмарний сервіс OpenRouter
- Розгортання: Docker, Gunicorn

## Структура проєкту

```
litios/
├── server.py           # сервер Flask, SQLite, API
├── index.html          # увесь фронтенд
├── data/
│   ├── prompts.json    # шкали, маркери й налаштування моделей
│   └── liti.db         # база SQLite (створюється автоматично)
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── INSTALL_GUIDE.md
```

## API

| Метод | Шлях | Опис |
|-------|------|------|
| GET | `/api/prompts` | Отримати промпти, шкали й моделі |
| POST | `/api/prompts` | Зберегти промпти |
| GET/POST | `/api/prompts/scales` | Отримати або зберегти шкали |
| GET/POST | `/api/settings` | Налаштування (API-ключ, модель) |
| GET/POST | `/api/models` | Отримати або зберегти список моделей |
| GET | `/api/history` | Історія аналізів |
| POST | `/api/history/add` | Додати аналіз |
| DELETE | `/api/history/{id}` | Видалити аналіз |
| POST | `/api/reset-to-defaults` | Скинути до початкових налаштувань |

## Вартість

Сам LITI безкоштовний. Платною може бути модель, яку ви обрали в OpenRouter.

| Рівень | Приклади моделей | Ціна за 1 млн токенів (вхід / вихід) |
|-----|-----------------|----------------------------------|
| FREE | Gemma 4 31B, Gemma 4 26B | $0 |
| Budget | GPT-OSS 120B, GPT-5 Nano, Gemini 2.5 Flash Lite, DeepSeek V4 Flash, GPT-4o Mini | $0.04–0.15 / $0.17–0.60 |
| Standard | GPT-5 Mini, GPT-4.1 Mini, Gemini 3.1 Flash Lite, Gemini 3 Flash Preview, Grok 4.3 | $0.25–1.25 / $1.50–3.00 |
| Pro | Claude Haiku 4.5, Gemini 3.1 Pro Preview, Claude Sonnet 5, GPT-5.2 | $1.00–2.00 / $5.00–14.00 |

Ціни й перелік моделей змінюються, актуальні дивіться на [openrouter.ai/models](https://openrouter.ai/models). Кнопка «Оновити моделі з OpenRouter» у налаштуваннях підтягує поточний список.

## Суміжні відкриті роботи

- **Пантеон LITI:** 112 психолінгвістичних портретів українських письменників і публічних діячів (Шевченко, Леся Українка, Стус та інші), побудовані на їхніх листах і щоденниках: [liti.org.ua](https://liti.org.ua)
- **Корпуси української мови:** близько 4 млн слів, на яких будуються норми українського мовлення.

## Як долучитися

Особливо чекаємо на:

- психологів і лінгвістів, які можуть перевірити маркери та їхні джерела;
- людей, які хочуть побудувати норми для своєї мови;
- розробників, яким цікавий аналіз тексту й голосу на пристрої.

Створіть [issue](https://github.com/ukrserhiy/litios/issues) або надішліть pull request.

Дотримуйтесь нашого [Кодексу поведінки](CODE_OF_CONDUCT.md#кодекс-поведінки). Варіанти розгортання: [DEPLOY.md](DEPLOY.md#деплой-liti).

Телеграм-канал про LITI: [t.me/liti_ai](https://t.me/liti_ai). ШІ-бот із відповідями про LITI: [gemini.google.com/gem/e21e0ab8382a](https://gemini.google.com/gem/e21e0ab8382a).

## Автор

**Сергій Саута**, PhD з психології (психолінгвістика).
[Google Scholar](https://scholar.google.com/citations?user=Q_boWawAAAAJ)

LITI отримав відзнаку «Технологічне рішення року» 2024 від Спілки українських підприємців (СУП).

## Ліцензія

Код: [MIT](LICENSE). Описи маркерів і дослідницькі матеріали будуть опубліковані під CC BY 4.0.

## Changelog

### v1.4.7 (2026-12-16)
- `INSTALL_GUIDE.md` і `DEPLOY.md` тепер мають англійську версію вгорі (українська нижче)
- Обидві інструкції узгоджено з [PRIVACY.md](PRIVACY.md): попередження, що в хмарі LITI може відкрити будь-хто з адресою; ключ OpenRouter зберігається в `data/liti.db`, а не в браузері; змінна `HOST`; локальна модель як рекомендований варіант; виправлено назву кнопки «Запустити аналіз»
- Додано [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) (на основі Contributor Covenant 2.1)
- Код застосунку не змінювався

### v1.4.6 (2026-12-16)
- Окремий файл [PRIVACY.md](PRIVACY.md): що зберігається, куди йде текст, як видалити дані
- `python server.py` тепер слухає лише цей комп'ютер (127.0.0.1). Раніше LITI був відкритий для всієї локальної мережі, і будь-хто в тій самій Wi-Fi міг прочитати історію та ключ. Щоб відкрити для мережі: `HOST=0.0.0.0`
- Оновлено flask до 3.1.3 і gunicorn до 27.0.1: у старих версіях були відомі вразливості (CVE-2024-1135, CVE-2024-6827, CVE-2026-27205). Потрібен Python 3.10 або новіший
- Увімкнено Dependabot і автоматичні перевірки (GitHub Actions) на кожну зміну

### v1.4.5 (2026-12-16)
- За замовчуванням увімкнено 5 шкал Big Five замість MBTI і DISC. MBTI і DISC лишаються в Налаштуваннях для порівняння. У вже встановленій програмі зміна з'явиться після «Скинути налаштування» (це видаляє історію аналізів і ключ)

### v1.4.4 (2026-12-16)
- Довга назва шкали більше не налазить на бал у PDF-звіті й на сторінці результатів

### v1.4.3 (2026-12-16)
- Прибрано два пропущені слова «транскрипт»: у підказці шкали Екстраверсії та в інструкції зі встановлення
- Якщо ви встановили LITI раніше, нові промпти з'являться після «Налаштування → Скинути налаштування». Скидання видаляє історію аналізів і збережений ключ OpenRouter, тож спершу збережіть потрібні звіти в PDF

### v1.4.2 (2026-12-16)
- Без слів «кандидат», «вакансія», «інтерв'ю»: в інтерфейсі, PDF, демо-результаті, інструкції зі встановлення й у промптах для моделі (замість них «людина», «текст»). Методику шкал не змінено. Перевірка на Gemma 4 12B (9 шкал × 6 текстів): 78% балів збіглися точно, решта відрізняється на 1 бал

### v1.4.1 (2026-12-16)
- Прибрано поле «Позиція / Посада», блоки «Вакансія» і «Резюме», звірку з вимогами вакансії та її промпт у Налаштуваннях

### v1.4.0 (2026-12-16)
- Кнопка «Велика п'ятірка без ШІ» під блоком «Текст для аналізу»: п'ять рис за словником і будовою мовлення, рахує браузер, модель і ключ не потрібні. Вікно з радаром, копіюванням і PDF. Алгоритм перенесено без змін з LITI SaaS

### v1.3.4 (2026-12-16)
- Форма аналізу: «Інформація про особу, яку аналізуємо» замість «Інформація про кандидата», поля «Ім'я» і «Прізвище», «Текст для аналізу» замість «Транскрипт інтерв'ю». Інструкції для моделі не змінено

### v1.3.3 (2026-12-16)
- Стартовий екран: прибрано хибне «дані не зберігаються» (історія зберігається у data/liti.db); у трьох кроках названо локальні програми, яким ключ не потрібен

### v1.3.2 (2026-12-16)
- Свіжий список моделей OpenRouter: Qwen4 35B A3B, DeepSeek V4.1 Flash, GPT-6 Luna, Claude Haiku 5.5, Gemini 3.8 Flash, Claude Sonnet 5.5, GPT-6.2 Sol та інші; застарілі прибрано. Наявна установка отримає новий список після скидання налаштувань до стандартних
- Прибрано логотипи й посилання компанії з бічної панелі, README і PDF-звітів

### v1.3.1 (2026-12-16)
- Безпека: ключ OpenRouter надсилається лише тоді, коли в списку обрано саме OpenRouter. Раніше його могла отримати своя адреса з «openrouter.ai» в кінці назви, наприклад `evilopenrouter.ai`

### v1.3.0 (2026-12-16)
- **Локальні моделі**: у Налаштуваннях новий список «Де працює модель»: OpenRouter, Ollama, LM Studio, Jan або своя адреса будь-якого OpenAI-сумісного сервера
- API-ключ потрібен лише для OpenRouter; ключ OpenRouter не надсилається ні локальним програмам, ні на свою адресу
- Моделі, що спершу «думають» (Gemma 4, Qwen), більше не отримують бал 5 за замовчуванням: для локальних моделей «думання» на шкалах вимкнено, а якщо модель не дала числа, LITI показує помилку
- Список моделей підтягується з обраного сервера; моделі для ембедингів не показуються
- Якщо сервер не відповідає, LITI пише, що саме перевірити
- Безпека: браузер може звертатися лише до самого LITI, до https-адрес і до програм на цьому комп'ютері

### v1.2.2 (2026-12-15)
- README переписано: англійська версія вгорі, українська нижче; опис відповідає новому напряму (інструмент самопізнання) і прямо каже, чого поточна версія ще не вміє
- Зі списку моделей прибрано 5 безкоштовних, яких більше немає в OpenRouter; лишилось 16, першою у списку тепер стоїть жива `Gemma 4 31B (FREE)`
- `INSTALL_GUIDE.md`: на Mac залежності ставляться у віртуальне середовище; названі моделі збігаються зі списком застосунку
- `LICENSE`: оновлено власника прав
- Код застосунку (`server.py`, `index.html`) не змінювався

### v1.2.1 (2026-08-10)
- **Оновлено список моделей**: 10 із 18 попередніх більше не існували в OpenRouter,
  зокрема всі сім безкоштовних, і застосунок повертав помилку на першому ж запуску
- Замість них 21 актуальна модель, кожен ідентифікатор звірено з живим списком OpenRouter
- Ціни в назвах моделей перераховано за фактичними
- Розділ «Вартість» приведено у відповідність до списку в застосунку

### v1.2.0 (2026-02-25)
- **+8 нових шкал**: MBTI (4 шкали) та DISC (4 шкали) з повними психолінгвістичними маркерами
- **Безпека**: XSS-захист через `escapeHtml()` для всіх полів з користувацьким вводом
- **Безпека**: Whitelist дозволених розширень файлів у сервері (блокує .py, .db, .env)
- **Безпека**: Whitelist дозволених ключів у Settings API
- **Безпека**: Захист ендпоінту скидання налаштувань (X-Confirm header)
- **Виправлено**: Збереження вибраної моделі (`selectedModel`) тепер працює коректно
- **Оновлено**: 18 AI моделей з тір-групами (FREE/Budget/Standard/Pro)
- **Оновлено**: Claude Sonnet 4.6, Grok 4.1 Fast, Llama 4 Scout та інші нові моделі
- **Оновлено**: Кнопка "Оновити моделі з OpenRouter" з ціновою категоризацією

### v1.1.0 (2025-12)
- Початковий open-source реліз з SQLite persistence
- 20 психологічних шкал (Big Five, HEXACO, Dark Triad, PsyCap, IPC, RF, SDT)
- Docker та docker-compose підтримка
- Аналіз відповідності вакансії
