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
[`docs/implementation/load-worker-calendar-audit.md`](../docs/implementation/load-worker-calendar-audit.md)),
але досі не мають власних user stories — лише запис у відкритих питаннях (OQ-004).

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
  складність найважчої функції 146 → 44; регресій 0, +38 нових тестів —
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
  зняти три відкриті надійнісні ризики, зафіксувати в `coverage-report.md` актуальний знімок
  (938 тестів, 98.33%, див. п.3) замість знімка Лаб 6; відкрита дія **З-1** — другий
  self-hosted раннер або перенесення кроків без прив'язки до Windows на `ubuntu-latest`
  (усі шість червоних запусків CI у вікні вимірювання — відмови єдиного раннера, а не коду).

## 5. Внесок кожного учасника

| Учасник | GitHub | Внесок | Ключові PR |
|---|---|---|---|
| Никита Бабаков | [@NykytaBabakov](https://github.com/NykytaBabakov) | Repo Maintainer, Documentation Lead. Вимоги: US-001–003, US-010–013 (вхід, адмінські ролі), ризики R-001/002/003/006. Lab4: модуль `resources.py`. Lab6: `request_ids.py`, TDD-цикл `log_paths.py`. Lab8: рефакторинг `check_architecture.py` (складність 146→5). Lab10: конвеєр публікації образу в ghcr.io, DORA-метрики р.2, ворота авторства в CI. **292/541** комітів без злиттів, **75** злитих PR (станом на 08.12). | [#283](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/283) (рефакторинг), [#330](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/330) (release-image.yml), [#298](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/298) (ворота авторства) |
| Павло Дзюбак | [@DziubakPavlo](https://github.com/DziubakPavlo) | CI Maintainer. Вимоги: відкриті питання OQ-001/003 (політика блокування входу), ризик R-004. Архітектура: `threat-model.md` (STRIDE), ADR-003 (деплоймент). Lab4: модуль `resources.py` (API). Lab6: `resource_rules.py` і тести. Lab8: рефакторинг `custom_openapi` (складність 25→11). Lab10: кешоване середовище CI (бонус 2), пошук нестабільних тестів (бонус 4), §3 `dora-summary.md` (першопричини й план покращень). | [#290](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/290) (рефакторинг), [#331](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/331) (кеш CI), [#333](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/333) (flaky hunt) |
| Денис Пацеля | [@dysett](https://github.com/dysett) | Project Brief Lead (`Project-Description.md`). Архітектура: `data-model.md`, ADR-002. **Основний цикл продукту** (PR #243, найбільший PR репозиторію: 137 файлів, +20204/-1286 рядків, 10 комітів) — парольна автентифікація, Web UI трьох ролей, PostgreSQL-сховище, календар провайдера. Lab4: модуль `bookings.py` (API). Lab6: `pagination.py`, веде журнал налагодження (`debugging-log.md`). Lab8: рефакторинг `PostgresStore.flush` (складність 34→0), тримає PostgreSQL-частину Лаб 8–9. Lab10: дані й докази `metrics-raw.md` р.2, розділення тестів на швидкий/повільний набір (бонус 3), тримає Windows-раннер онлайн (усі три job CI — `self-hosted, Windows`). | [#243](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/243) (основний цикл продукту), [#284](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/284) (рефакторинг), [#329](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/329) (evidence р.2), [#336](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/336) (fast/slow tests) |
| Аксенія Козуліна | [@asyakozulina](https://github.com/asyakozulina) | Issue Tracker Lead (`CONTRIBUTING.md`, шаблон PR). Вимоги: US-004–009, US-014 (пошук, публікація слотів, сповіщення), власниця `rtm.md`, §5 NFR і §7 реєстру ризиків (R-005). Архітектура: `traceability-matrix.md`, sequence-діаграми. Lab4: модуль `slots.py` (API). Lab6: `slot_rules.py`, `conftest.py`, доказова база покриття Лаб 6 (PR #206, 64 файли `docs/testing`, +14915 рядків). Lab8: рефакторинг `template_service._generate` (складність 33→8). Lab10: `scripts/dora_metrics.py` (бонус 1), веде трекер issues. | [#206](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/206) (доказова база покриття), [#286](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/286) (рефакторинг), [#332](https://github.com/ukma-fin-ssdm-2026/SSDM_12/pull/332) (DORA-скрипт) |

Ролі за статутом — [`TeamCharter.md`](../TeamCharter.md), розділ 2; зони відповідальності за
файлами — `.github/CODEOWNERS`. Внесок вище зведено з CODEOWNERS, нотаток «автор @handle» у
[`docs/requirements/user-stories.md`](../docs/requirements/user-stories.md) і
[`requirements.md`](../docs/requirements/requirements.md), таблиці рефакторингів §5
[`sonarcloud-report.md`](../docs/refactoring/sonarcloud-report.md) і внутрішнього плану Лаб 10;
PR-номери звірено з `git log --all --merges`. Це не вичерпний перелік — кожен учасник може
доповнити власними рядками, яких тут не видно (наприклад, що саме обговорювалось і вирішувалось
усно чи в Teams).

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
--status=success` — підтверджено `push`/`main`/`success`.*
