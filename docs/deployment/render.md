# Публічне розгортання UniSlot на Render

> **Стан на 11.12.2026: розгорнуто й перевірено.** Публічна адреса —
> [`https://unislot-api.onrender.com`](https://unislot-api.onrender.com/) (деталі —
> [README](../../README.md#публічне-розгортання)). Попередній тимчасовий HTTPS-тунель з ПК
> учасника ([інструкція](local-tunnel.md)) більше не потрібен як основний шлях демонстрації.
> Секрети й облікові дані в Git не додавати.

GitHub Pages публікує статичні файли й не виконує Python/FastAPI. Тому на сторінці
`ukma-fin-ssdm-2026.github.io/SSDM_12/` залишається Swagger-документація, а API, база та
Worker мають працювати на окремому хостингу. Для цього підготовлено кореневий
[`render.yaml`](../../render.yaml): нативний Python Web Service, окремий Worker і PostgreSQL 16.

## Передумови й вартість

- Web Service налаштований на Render Free: він засинає після 15 хвилин без запитів і може
  запускатися близько хвилини.
- Worker потребує план `0.5c-512mb`, який у Render є платним. Створення Blueprint створить
  цей сервіс і може спричинити оплату за тарифом акаунта. Не створюй Blueprint, доки не
  перевіриш актуальну вартість у Render Dashboard.
- Free PostgreSQL має 1 GB і стає недоступним через 30 днів після створення. Після
  додаткового 14-денного пільгового періоду Render видаляє базу. Для короткої демонстрації
  цього може вистачити; для постійного використання потрібен тариф зі збереженням даних.
- Render підтримує нативний Python runtime, але не надає безкоштовного плану для Background
  Worker. Документація: [FastAPI](https://render.com/docs/deploy-fastapi),
  [worker plans](https://render.com/docs/compute-plans),
  [free services](https://render.com/docs/free).
- **Відома пастка Blueprint:** якщо `databases.diskSizeGB` заданий у `render.yaml`, а план
  бази — Free, Render відхиляє Blueprint з помилкою `plan Free cannot change disk size`.
  Поле `diskSizeGB` дійсне лише для платних планів PostgreSQL — на Free його не вказувати.

## Порядок налаштування

Конфігурація `render.yaml` уже є в `main`. Перед створенням сервісів перевір актуальну
вартість та підготуй окрему runtime-роль БД за кроками нижче.

### 1. Створи PostgreSQL

У Render Dashboard створи PostgreSQL зі значеннями, що відповідають `render.yaml`:

- Name: `unislot-midterm-db`
- Database: `unislot`
- User: `unislot_owner`
- Version: PostgreSQL 16
- Region: Frankfurt
- Plan: Free для короткої демонстрації або потрібний платний план

Збережи зовнішній URL власника лише локально. Якщо створиш БД перед Blueprint з тими самими
ім'ям і параметрами, Blueprint підхопить наявний ресурс.

### 2. Створи окрему runtime-роль

Відкрий зовнішнє PostgreSQL-з'єднання власника через `psql` із власного комп'ютера. На
сторінці БД Render спочатку обмеж IP allowlist адресою свого комп'ютера, якщо можеш.
У `psql` виконай:

```sql
CREATE ROLE unislot_app LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT;
\password unislot_app
```

`\password` запросить пароль без його показу. Використай випадковий довгий пароль; якщо в
URL він містить зарезервовані символи, URL-кодуй пароль. Якщо Render не дозволяє створити
окрему звичайну роль, не підставляй роль-власника замість неї: код навмисно відхиляє
власника БД при запуску API.

### 3. Застосуй міграції

Використай зовнішній URL власника для одноразових міграцій. Схему секретного файла:

```text
UNISLOT_ADMIN_DATABASE_URL=postgresql+psycopg://unislot_owner:<пароль>@<зовнішній-хост>:5432/unislot?sslmode=require
UNISLOT_APP_ROLE=unislot_app
```

Збережи цей файл у корені локальної копії як `.env.migrations.render`. Шаблон `.gitignore`
вже ігнорує `.env.*`; ніколи не додавай файл у Git. Із кореня репозиторію запусти:

```powershell
.\.venv\Scripts\python.exe -X utf8 scripts/manage_db.py migrate --env-file .env.migrations.render
```

Для подальших релізів із новими міграціями виконуй цю команду до оновлення сервісів.
Owner URL використовується тільки міграціями, не API і не Worker.

### 4. Створи Blueprint та додай runtime URL

У Render Dashboard обери **New → Blueprint**, під'єднай `ukma-fin-ssdm-2026/SSDM_12`
і гілку `main`. На першому створенні введи secret `UNISLOT_DATABASE_URL` для API.
Використай внутрішній URL бази в тому самому регіоні та облікові дані `unislot_app`:

```text
postgresql+psycopg://unislot_app:<пароль>@<внутрішній-хост>:5432/unislot
```

Worker отримає той самий secret з Web Service через посилання в Blueprint. Не передавай
`UNISLOT_ADMIN_DATABASE_URL` сервісам. Render питає `sync: false` secret під час першого
створення Blueprint; нові secrets при наступному оновленні додаються у Dashboard вручну.

У Blueprint передбачено:

- `UNISLOT_DEMO_AUTH=0` — відкриті demo-токени відхиляються;
- `UNISLOT_SESSION_COOKIE_SECURE=1` — Secure cookie для HTTPS;
- `UNISLOT_EXPORT_OPENAPI=0` — процес сервера не змінює файли репозиторію;
- `GET /health` — health check;
- UI на `/`, Swagger UI на `/api-docs`.

### 5. Створи адміністратора й підготуй демо

Після успішного розгортання збережи внутрішній або зовнішній runtime URL окремо в
ігнорованому локальному `.env.render.local`:

```text
UNISLOT_DATABASE_URL=postgresql+psycopg://unislot_app:<пароль>@<хост>:5432/unislot
```

Для локального створення першого адміністратора можна використати зовнішній URL тієї ж
runtime-ролі:

```powershell
.\.venv\Scripts\python.exe -X utf8 scripts/create_admin.py --env-file .env.render.local --email admin@ukma.edu.ua --full-name "Demo Administrator"
```

```bash
# macOS/Linux
python -X utf8 scripts/create_admin.py --env-file .env.render.local --email admin@ukma.edu.ua --full-name "Demo Administrator"
```

Не використовуй псевдо-домени на кшталт `example.invalid`/`example.com` — `email_validator`
відхиляє зарезервовані домени (RFC 2606) одразу, а решту перевіряє реальним DNS/MX-запитом,
тож домен має фактично існувати. Пароль вводиться приховано в терміналі. Увійди в UI, створи
синтетичний акаунт провайдера,
признач йому роль через адміністративний кабінет, додай ресурс та слоти; окремо створи
студента для демонстрації пошуку, бронювання, скасування/перенесення й відмов 401/403/409.
Не використовуй реальні персональні дані.

### 6. Перевір і зафіксуй адресу

Після стану **Live** відкрий:

- [`https://unislot-api.onrender.com/health`](https://unislot-api.onrender.com/health) —
  повертає `{"status":"ok","version":"1.0.0-alpha.1"}` ✓ перевірено 11.12.2026;
- [`https://unislot-api.onrender.com/`](https://unislot-api.onrender.com/) — Web UI ✓;
- [`https://unislot-api.onrender.com/api-docs`](https://unislot-api.onrender.com/api-docs) —
  Swagger UI ✓.

Логін адміністратора перевірено через `POST /api/v1/auth/login` — відповідь `200`,
коректний `csrf_token`, Secure/HttpOnly cookie-сесія. Логи `unislot-worker` чисті —
регулярні цикли `{"claimed": 0, "sent": 0, "failed": 0}` без трейсбеків і без
reconnect-storm. Адреса сервісу внесена до README; TODO в
[`Labs/midterm-presentation.txt`](../../Labs/midterm-presentation.txt) ще потребує
заміни на справжнє посилання на відео 4–5 хвилин. Сам файл конфігурації не є доказом
розгортання — доказ саме ці фактичні перевірки.

## Межі підготовленого

`render.yaml` сам по собі описує цільові сервіси й не створює їх автоматично — Blueprint
у Render Dashboard потрібно створити/синхронізувати вручну, а секрет `UNISLOT_DATABASE_URL`
і обмежену роль `unislot_app` — підготувати окремо (кроки 1–4 вище).

## Використання ШІ

- **Інструмент** — OpenAI Codex. Підготовлено чернетку інструкції та конфігурацію
  `render.yaml` для окремих API, Worker і PostgreSQL.
- **Як верифіковано** — кроки звірено з `render.yaml`, змінні — з `src/api/config.py`,
  команди міграцій, створення адміністратора й Worker — з відповідними CLI та їхнім
  `--help`. Перевірено розділення owner/runtime URL у налаштуваннях та ігнорування
  локальних `.env.*` у Git.
- **Межі перевірки (підготовка, OpenAI Codex)** — початково це була статична звірка
  конфігурації та інструкції без фактичного розгортання.
- **Фактичне розгортання (Claude, 11.12.2026)** — покроково виконано створення Blueprint,
  виправлення помилки `diskSizeGB` на Free-плані бази, створення ролі `unislot_app`,
  застосування міграцій, налаштування `UNISLOT_DATABASE_URL`, створення адміністратора та
  перевірку `/health`, логіну, Web UI, Swagger UI й логів Worker — під контролем і з
  підтвердженням учасника команди на кожному кроці (команди виконувалися на його машині,
  результати звірялися з реальним виводом терміналу й дашборду Render, а не припускалися).
