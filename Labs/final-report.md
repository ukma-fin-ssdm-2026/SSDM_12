# Фінальний звіт — UniSlot (SSDM_12)

**Дата:** 11.12.2026 · **Реліз на момент здачі:** [`v0.2.0`](https://github.com/ukma-fin-ssdm-2026/SSDM_12/releases/tag/v0.2.0) · **Гілка:** `main`

## 1. Що зроблено і що не встигли

Повний перелік користувацьких історій, критеріїв приймання та функціональних/нефункціональних
вимог — у [`docs/requirements/user-stories.md`](../docs/requirements/user-stories.md),
[`docs/requirements/requirements.md`](../docs/requirements/requirements.md) і матриці
простежуваності [`docs/requirements/rtm.md`](../docs/requirements/rtm.md) (історій без
запланованого тестового випадку — 0).

Реалізовано весь основний цикл продукту, усі **44 з 44 функціональних вимог** без частково
реалізованих (локальна звірка — [`docs/implementation/fr-readiness-audit.md`](../docs/implementation/fr-readiness-audit.md)):
пошук і фільтрація ресурсів, бронювання й скасування слотів із захистом від подвійного
бронювання (частковий унікальний індекс і обмеження `EXCLUDE` у PostgreSQL), **парольна
автентифікація** (Argon2id, cookie-сесії з захистом від CSRF, обмеження спроб входу —
[`docs/implementation/password-auth.md`](../docs/implementation/password-auth.md)) з
інтерфейсами трьох ролей (студент, провайдер, адміністратор), календар провайдера й журнал
аудиту адміністративних дій. Демо-токени (`demo-*`) лишаються лише другорядним швидким шляхом
для локальної перевірки без входу — основний шлях саме парольний. API задокументовано в
[`docs/api/api-design.md`](../docs/api/api-design.md) та `openapi-generated.yaml`.

Реалізовано й нагадування про бронювання (US-005: `src/unislot/notifications/domain/reminders.py`,
Worker, доставка через чергу outbox з повторними спробами) — критерії приймання в
`user-stories.md` візуально непозначені `[ ]`, але так само непозначені в усіх 14 історіях без
винятку: це конвенція документа (шаблон критеріїв ніколи не «галочили»), а не ознака
незавершеності саме цієї історії. Підтверджено прогоном `pytest -q tests/unit/test_reminders.py
tests/api/test_booking_reminders.py` → **22 passed**, а `rtm.md` фіксує, що винятки для
FR-050/052/053/067 і REL-002 (вимоги саме US-005) прибрано, бо є тести з реальною БД, Worker
та ін'єкцією збою.

**Не встигли:** OQ-001 (числові межі блокування після невдалих спроб входу) лишається відкритим
питанням — поточні значення в конфігурації тимчасові; три надійнісні ризики лишаються
відкритими (R-03, R-06, R-09 —
[`docs/reliability/reliability-report.md`](../docs/reliability/reliability-report.md)).
Публічне розгортання на Render виконано й перевірено 11.12.2026 (деталі — §3 нижче і
[`docs/deployment/render.md`](../docs/deployment/render.md)).
FR-015/068 (календар провайдера й журнал аудиту) реалізовано й перевірено (деталі —
[`docs/implementation/load-worker-calendar-audit.md`](../docs/implementation/load-worker-calendar-audit.md));
власних user stories на них свідомо немає (беклог-рішення), а питання обсягу OQ-004 закрито
31.10.2026 — так, в обсязі.

## 2. Як запустити і перевірити

**Публічна демонстрація (не потребує локального запуску):**
[`https://unislot-api.onrender.com`](https://unislot-api.onrender.com/) — Web UI на `/`,
Swagger UI на `/api-docs`, health-check на `/health`.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
export UNISLOT_DEMO_AUTH=1
uvicorn api.main:app --app-dir src --reload --port 3000
```

Детальний опис (включно з Windows/PowerShell і постійним режимом із PostgreSQL) —
[`README.md#запуск-на-своєму-комп'ютері`](../README.md).

Далі: `http://localhost:3000/api-docs` → **Authorize** → демо-токен `demo-student`
(або `demo-student-2`, `demo-provider`, `demo-provider-2`, `demo-admin`) → **Try it out**.
Демо-токени — навмисна заглушка автентифікації (Лаб 4) для швидкої перевірки без входу, не
секрети; без `UNISLOT_DEMO_AUTH=1` сервер відповідає на них `401` (V-01,
[`docs/code-quality/static-analysis.md`](../docs/code-quality/static-analysis.md)). Це
найшвидший шлях для смоук-тесту (сховище в пам'яті, без PostgreSQL) — основний продуктовий
шлях системи використовує **парольний вхід і cookie-сесії** з інтерфейсами трьох ролей;
постійний режим із PostgreSQL і парольним входом — у
[`README.md#запуск-на-своєму-комп'ютері`](../README.md).

Автоматичні тести — `pytest` (деталі й відтворення в
[`docs/testing/testing-strategy.md`](../docs/testing/testing-strategy.md) і
[`docs/validation/test-plan.md`](../docs/validation/test-plan.md)).

## 3. Докази якості

- **CI:** конвеєр `CI` на GitHub Actions, останній зелений прогін на `main` —
  [запуск №48111253121](https://github.com/ukma-fin-ssdm-2026/SSDM_12/actions/runs/48111253121)
  (08.12.2026, 16:52 UTC, коміт `665d4bc`). Верифіковано: `gh run view 48111253121 --json
  workflowName,headBranch,event,conclusion` → `CI` / `main` / `push` / `success`.
- **Покриття тестами (актуалізовано 08.12.2026):** повний набір, включно з `tests/integration`
  проти реального PostgreSQL 16 (`python scripts/manage_db.py local-init` →
  `pytest --cov=src --cov-report=term-missing`) — **937 passed, 1 failed, 98.33% сукупного
  покриття** (поріг 90% — `Required test coverage of 90.0% reached`). Офіційний знімок Лаб 6
  (242 тести, 97.53%) — [`docs/testing/coverage-report.md`](../docs/testing/coverage-report.md) —
  був застарілим відносно `main` і замінений цим прогоном; набір тестів зріс (743 на `v0.1.1` →
  938 зараз). Один `FAILED` (`test_password_auth.py::test_cookie_session_works_with_demo_disabled…`)
  — не регресія: локальний `.env.local`, який пише `local-init`, навмисно встановлює
  `UNISLOT_SESSION_COOKIE_SECURE=0` для роботи по HTTP на `localhost` (без цього демо на
  localhost не працювало б узагалі — куки з `Secure` браузер не прийняв би по HTTP); тест
  перевіряє саме прапорець `Secure`, тому очікувано падає тільки в цьому локальному режимі.
  Підтверджено прогоном з `UNISLOT_SESSION_COOKIE_SECURE=1` — тест проходить (`1 passed`). У CI
  змінна не виставляється в `0`, тому там цей тест проходить штатно.
- **SonarQube Cloud:** Security Rating **E → A, 0 issues** (з 16.11.2026); когнітивна
  складність найважчої функції репозиторію 146 → 44 (сама `check_architecture.main` — 146 → 5);
  регресій 0, +38 нових тестів —
  [`docs/refactoring/sonarcloud-report.md`](../docs/refactoring/sonarcloud-report.md).
- **Реліз і CHANGELOG:** тег [`v0.2.0`](https://github.com/ukma-fin-ssdm-2026/SSDM_12/releases/tag/v0.2.0)
  (SemVer, автоматично з Conventional Commits через `scripts/release.py`/`release.yml`;
  попередній тег — `v0.1.1`), повний журнал — [`CHANGELOG.md`](../CHANGELOG.md).
- **Надійність:** Resilience Scavenger Hunt — 9 знахідок, 5 виправлено, 3 лишаються відкритими
  (R-03, R-06, R-09 — одночасність під глобальним блокуванням, вичерпання пулу з'єднань,
  побічний ефект імпорту MCP) — [`docs/reliability/reliability-report.md`](../docs/reliability/reliability-report.md).
- **DORA-метрики:** вікно 19.10–09.11.2026, 104 запуски CI на `main`, частота збоїв 6/104 —
  [`docs/ci-cd/dora-summary.md`](../docs/ci-cd/dora-summary.md).
- **Публічне розгортання (Render, перевірено 11.12.2026):**
  [`https://unislot-api.onrender.com`](https://unislot-api.onrender.com/) — `GET /health` →
  `200 {"status":"ok"}`; `POST /api/v1/auth/login` → `200` з коректним `csrf_token` і
  Secure/HttpOnly cookie-сесією; Web UI та Swagger UI відкриваються; логи `unislot-worker`
  чисті (регулярні цикли обробки черги нагадувань без трейсбеків). Деталі й кроки —
  [`docs/deployment/render.md`](../docs/deployment/render.md).

## 4. Відомі обмеження, дефекти, вразливості, наступні кроки

- **Відкриті надійнісні ризики:** R-03 (пошук під глобальним блокуванням → потенційні 503 під
  паралельним навантаженням), R-06 (синхронних запитів більше, ніж з'єднань у пулі → очікування
  під піком), R-09 (імпорт локального MCP змінює env у спільному процесі) — деталі та ланцюги
  відмов у [`reliability-report.md`](../docs/reliability/reliability-report.md).
- **Знайдена й виправлена вразливість (обов'язкова за курсом):** V-01 — демо-токени
  автентифікації діють лише за явного прапорця `UNISLOT_DEMO_AUTH=1`, інакше будь-хто з
  токеном `demo-admin` з README міг би отримати права адміністратора —
  [`static-analysis.md`](../docs/code-quality/static-analysis.md). Також виправлено вразливу
  залежність `filelock` (коміт від 08.12.2026).
- **Наступні кроки (поза межами семестру):** закрити OQ-001 (числові межі блокування входу),
  зняти три відкриті надійнісні ризики, перегенерувати повний звіт покриття (у
  `coverage-report.md` зараз — актуальні цифри поверх знімка Лаб 6); відкрита дія **З-1** — другий
  self-hosted раннер або перенесення кроків без прив'язки до Windows на `ubuntu-latest`
  (усі шість червоних запусків CI у вікні вимірювання — відмови єдиного раннера, а не коду).

## 5. Внесок кожного учасника

| Учасник | GitHub | Внесок | Ключові PR |
|---|---|---|---|
| Никита Бабаков | [@NykytaBabakov](https://github.com/NykytaBabakov) | Repo Maintainer, Documentation Lead. Вимоги (Лаб 2): `requirements.md` §1, §4 (44 FR), §6, §8, §9; історії US-001–003, US-010–013. Архітектура (Лаб 3): HLD, ADR-001, діаграми компонентів і діяльності, `scripts/check_architecture.py`; за передачею зі статуту §2.2 — ADR-003 (outbox), модель загроз STRIDE і діаграма розгортання. Лаб 4: каркас `src/api/` (помилки RFC 9457, ідентифікатори запитів, пагінація, генерація OpenAPI, Swagger UI на Pages), MCP-сервер. Лаб 5: пакети модулів `src/unislot/`, контракти import-linter, pre-commit. Лаб 6: `request_ids.py`, TDD-цикл `log_paths.py`. Лаб 7: `test-plan.md`, перебір SEC-004. Лаб 8: рефакторинг R-1 `check_architecture.py` (складність 146→5), рішення False Positive для S-1…S-3 (Security Rating A). Лаб 9: Resilience Scavenger Hunt (9 знахідок, 5 правок), окремий job `reliability`. Лаб 10: образ у ghcr.io, `dora-summary.md` р. 2, ворота авторства в CI. Грудень: розгортання на Render, реліз v0.2.0. | [#160](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/160) (межі модулів), [#283](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/283) (рефакторинг), [#253](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/253) (надійність), [#330](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/330) (образ у ghcr.io), [#347](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/347) (ворота авторства) |
| Павло Дзюбак | [@DziubakPavlo](https://github.com/DziubakPavlo) | CI Maintainer; Менеджер релізу (Лаб 8). Лаб 4: роутер і схеми ресурсів із тестами (каталог із фільтрами, адміністративне керування, PATCH розрізняє відсутнє поле й `null`); крок CI «закомічена OpenAPI збігається з кодом». Лаб 5: ворота CI — Ruff, Bandit, detect-secrets, pip-audit, import-linter; Dependabot; виправлення вразливості V-01 разом із регресійним тестом. Лаб 6: `resource_rules.py` (мутаційні й property-тести місткості), поріг покриття 90 % у CI. Лаб 7: ворота простежуваності «тести ↔ `rtm.md`» (бонус 1). Лаб 8: автоматизований реліз із Conventional Commits (`scripts/release.py`, `release.yml`), релізи v0.1.0 і v0.1.1, рефакторинг R-4 `custom_openapi` (складність 25→11). Лаб 9: `reliability-report.md`. Лаб 10: кешоване середовище CI (бонус 2), пошук нестабільних тестів (бонус 4), §3 `dora-summary.md` (першопричини й план покращень). Грудень: оновлення вразливої залежності `filelock`. Власник рішень OQ-001, OQ-003 і ризику R-004. | [#177](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/177) (V-01), [#230](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/230) (ворота простежуваності), [#281](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/281) (автоматизований реліз), [#331](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/331) (кеш CI), [#333](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/333) (flaky hunt) |
| Денис Пацеля | [@dysett](https://github.com/dysett) | Project Brief Lead; Аналітик коду й безпеки (Лаб 8). Архітектура (Лаб 3): `data-model.md` (ER з інваріантами цілісності), ADR-002 (подвійне бронювання забороняє PostgreSQL). Лаб 4: роутер бронювань, `api-design.md`. Лаб 5: доменний шар `Booking` без фреймворку, `progress.md`. Лаб 6: тести пагінації, стану бронювання й правил слотів; виправлення дефекту курсора; `debugging-log.md`. Лаб 7: модуль нагадувань (тести-специфікація → код агента). **Основний цикл продукту — PR #243** (найбільший PR репозиторію: 137 файлів, +20204/-1286 рядків; код згенеровано Codex, це розкрито в PR): PostgreSQL-сховище, парольна автентифікація, Web UI трьох ролей, outbox і Worker, календар провайдера, журнал аудиту, Blueprint `render.yaml`. Лаб 8: рефакторинг R-2 `PostgresStore.flush` (складність 34→0), виправлення S-2 і S-3. Лаб 9: перевірка готовності PostgreSQL з обмеженими повторами. Лаб 10: `metrics-raw.md` р. 2 і докази, швидкий і повільний набори тестів (бонус 3). Тримає self-hosted раннер CI (усі три job CI — `self-hosted, Windows`). | [#91](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/91) (ADR-002), [#243](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/243) (основний цикл продукту), [#284](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/284) (рефакторинг), [#287](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/287) (S-2, S-3), [#336](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/336) (fast/slow tests) |
| Аксенія Козуліна | [@asyakozulina](https://github.com/asyakozulina) | Issue Tracker Lead (issues, мітки, процес завдань). Вимоги (Лаб 2): історії US-004–009, US-014; §5 нефункціональні вимоги за ISO/IEC 25010; реєстр ризиків і відкриті питання §7; матриця простежуваності `rtm.md`. Архітектура (Лаб 3): `traceability-matrix.md` зі сценаріями якості, діаграми послідовності. Лаб 4: роутер слотів (пошук і публікація), `quality-attributes.md` з виміряною базою. Лаб 5: конфігурація Ruff і Bandit, `static-analysis.md`, порівняння ШІ-огляду з оглядом на парі. Лаб 6: тести сервісів слотів і меж київського календаря, доказова база покриття (PR #206: 64 файли, +14915 рядків), TDD-цикл перевірки SHA-256-інвентарю джерел (QA-17). Лаб 7: таблиця рішень SEC-002 (бонус 2), рецензія плану тестування (PR #229) і огляд ШІ-коду модуля нагадувань (PR #232, `review-log.md` §3). Лаб 8: рефакторинг R-3 `template_service._generate` (складність 33→8), `scripts/regression_compare.py` і регресія `v0.1.0` → `v0.1.1`. Лаб 10: `scripts/dora_metrics.py` (бонус 1). | [#63](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/63) (RTM), [#206](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/206) (доказова база покриття), [#234](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/234) (SEC-002), [#286](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/286) (рефакторинг), [#288](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/288) (регресія), [#332](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/332) (DORA-скрипт) |

Внесок у таблиці — за авторством у git (`git log`, `git blame`) і записами статуту
([`TeamCharter.md`](../TeamCharter.md), розділ 2, зокрема передачі артефактів у §2.1–§2.2).
Зони відповідальності за файлами (`.github/CODEOWNERS`) — не те саме, що авторство: попередня
редакція цього розділу частково спиралася на CODEOWNERS і приписувала кілька артефактів
власникам зон, а не авторам; виправлено після оцінки за тегом `final-project-2026-12-09`.
PR-номери звірено з `git log --merges`. Це не вичерпний перелік — кожен учасник може доповнити
власними рядками, яких тут не видно (наприклад, що обговорювалось і вирішувалось усно чи в Teams).

---

*Примітка про використання ШІ: структуру та чернетку цього звіту згенеровано за допомогою
Claude на основі вмісту репозиторію (docs/, CODEOWNERS, CHANGELOG, README, git-історія) і
документів проєкту (внутрішній план Лаб 10, сценарій виступу Никити на Лаб 11); цифри,
посилання на PR і номери перевірені проти `git log` і файлів репозиторію, стан US-005 — проти
реального прогону `pytest` (22 passed), а підсумкове покриття 98.33% — проти реального прогону
повного набору тестів (включно з `tests/integration`) проти локального PostgreSQL 16, піднятого
саме для цієї перевірки (`937 passed, 1 failed`; причина єдиного падіння встановлена й пояснена
в п.3 — вплив локального прапорця cookie, а не дефект коду). Посилання на зелений прогін CI
в п.3 (№48111253121) перевірено командою `gh run list --workflow=CI --branch=main --event=push
--status=success` — підтверджено `push`/`main`/`success`. Таблицю §5 після оцінки за тегом
переписано з Claude: кожен згаданий файл і PR звірено з `git log`/`git blame` і передачами
артефактів у статуті §2.1–§2.2.*
