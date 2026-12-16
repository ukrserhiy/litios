# Privacy

[English](#english) · [Українська](#українська)

## English

LITI runs on your own computer. The authors of LITI receive no data from it: there is no account, no analytics and no telemetry.

### What LITI stores

Everything is stored in one file, `data/liti.db`, on the computer where LITI runs:

- your settings: the chosen model, the model address and your prompts;
- your OpenRouter API key, if you entered one. It is stored as plain text;
- the analysis history: the name you typed, the full text you analysed, the scores and the personality description.

"Big Five without AI" is calculated in your browser. Its result is not sent anywhere and is not saved to the history.

### Where your text goes

When you start an analysis, your browser sends the text straight to the model you chose in Settings:

- **Local model** (Ollama, LM Studio, Jan): the text stays on your computer.
- **Your own address**: the text goes to that server.
- **OpenRouter**: the text goes to OpenRouter and to the company behind the model you chose. Their privacy policies apply. Your API key is sent only to OpenRouter.

Files you upload (.txt, .md, .docx, .pdf) are read in your browser. Only the extracted text is analysed.

### What the page loads from other sites

When you open LITI, your browser loads fonts from Google Fonts and two file-reading libraries (pdf.js, mammoth) from cdnjs.cloudflare.com. Google and Cloudflare see your IP address when this happens. Your text is not sent to them.

### Who can open your LITI

LITI has no login. Anyone who can open its address can read the history and the saved API key.

- `python server.py` listens only on this computer (`127.0.0.1`) by default. Setting `HOST=0.0.0.0` opens it to your whole network: anyone on the same Wi-Fi could then read your data.
- Docker and cloud hosting (Railway, Render, Cloud Run) make LITI reachable by anyone who knows the address. Do not put a LITI with real texts or a real key on the internet.

### How to delete your data

- One analysis: the delete button on its card in History.
- Everything: Settings → "Reset settings". This deletes the history, the API key and your settings.
- Or stop LITI and delete the file `data/liti.db`.

To revoke an OpenRouter key, delete it at [openrouter.ai/keys](https://openrouter.ai/keys).

### Analysing someone else's text

Analyse your own texts. If you analyse another person's text, tell them, show them the result, and do not use it to make decisions about them.

Questions: [open an issue](https://github.com/ukrserhiy/litios/issues).

---

## Українська

LITI працює на вашому комп'ютері. Автори LITI не отримують з нього жодних даних: тут нема облікового запису, аналітики й телеметрії.

### Що LITI зберігає

Усе лежить в одному файлі `data/liti.db` на комп'ютері, де запущено LITI:

- налаштування: обрана модель, адреса моделі та ваші промпти;
- ключ OpenRouter, якщо ви його ввели. Він зберігається відкритим текстом;
- історія аналізів: ім'я, яке ви ввели, весь текст, який аналізували, бали й опис особистості.

«Велика п'ятірка без ШІ» рахується у вашому браузері. Її результат нікуди не надсилається і в історію не потрапляє.

### Куди йде ваш текст

Коли ви запускаєте аналіз, браузер надсилає текст просто до моделі, яку ви обрали в Налаштуваннях:

- **Локальна модель** (Ollama, LM Studio, Jan): текст лишається на вашому комп'ютері.
- **Своя адреса**: текст іде на той сервер.
- **OpenRouter**: текст отримують OpenRouter і компанія, чию модель ви обрали. Діють їхні політики приватності. Ключ іде лише до OpenRouter.

Файли, які ви завантажуєте (.txt, .md, .docx, .pdf), читаються в браузері. Аналізується лише витягнутий з них текст.

### Що сторінка завантажує з інших сайтів

Коли ви відкриваєте LITI, браузер завантажує шрифти з Google Fonts і дві бібліотеки для читання файлів (pdf.js, mammoth) з cdnjs.cloudflare.com. Google і Cloudflare при цьому бачать вашу IP-адресу. Ваш текст до них не потрапляє.

### Хто може відкрити ваш LITI

У LITI нема входу за паролем. Будь-хто, хто може відкрити його адресу, побачить історію і збережений ключ.

- `python server.py` за замовчуванням слухає лише цей комп'ютер (`127.0.0.1`). Якщо задати `HOST=0.0.0.0`, LITI стане доступним усій мережі: будь-хто в тій самій Wi-Fi зможе прочитати ваші дані.
- У Docker і на хмарних хостингах (Railway, Render, Cloud Run) LITI доступний кожному, хто знає адресу. Не викладайте в інтернет LITI зі справжніми текстами чи справжнім ключем.

### Як видалити дані

- Один аналіз: кнопка видалення на його картці в Історії.
- Усе: Налаштування → «Скинути налаштування». Це видаляє історію, ключ і налаштування.
- Або зупиніть LITI й видаліть файл `data/liti.db`.

Щоб відкликати ключ OpenRouter, видаліть його на [openrouter.ai/keys](https://openrouter.ai/keys).

### Якщо аналізуєте чужий текст

Аналізуйте власні тексти. Якщо аналізуєте текст іншої людини, скажіть їй про це, покажіть результат і не ухвалюйте за ним рішень про неї.

Запитання: [створіть issue](https://github.com/ukrserhiy/litios/issues).
