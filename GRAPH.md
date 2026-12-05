# Граф: правила и сценарии

[README](README.md) · [Матрицы](MATRICES.md)

🟢 **Обычный** — допустимое действие или штатное поведение. 🩷 **Отрицательный** — попытка нарушить правило, неверный ввод или отказ/прерывание.

**Цвет не показывает успех или баг.** Результат указан отдельно. ПЛАН означает, что выполнение не подтверждено; АНАЛИЗ КОДА — статическую запись; ТЕСТ В КОДЕ — наличие assertions без заявления о свежем запуске.

**Normal (green) / negative (pink) describe scenario kind, not pass/fail.** Planned branches are not executed coverage. Original evidence and CI scope remain unchanged.

[PNG](docs/assets/boundary-matrix-graph.png) · [SVG](docs/assets/boundary-matrix-graph.svg) · [Obsidian Canvas](docs/assets/boundary-matrix-graph.canvas?raw=true) · [ZIP](docs/assets/boundary-matrix-graph.zip?raw=true)

## Obsidian

Скачай ZIP и распакуй. В Obsidian выбери **Open folder as vault / Открыть папку как хранилище**, затем открой `boundary-matrix-graph.canvas`. Ветки и карточки можно двигать. Изменение расположения не меняет результаты. В Canvas использованы обычные текстовые карточки и связи; плагины не требуются.

## Правила и сценарии

| Раздел / правило | 🟢 Обычный | 🩷 Отрицательный | Записанный результат правила |
| --- | --- | --- | --- |
| AUTH / [FM-DENIAL](#fm-denial) | Разрешённый follow-up после переавторизации<br>**ЗАПИСАНО** | Вызов с отозванным токеном<br>**ЗАПИСАНО** | HTTP 401; protected tool not re-entered. |
| AUTH / [OBS-03](#obs-03) | Отзыв токена public OAuth-клиента без client_secret<br>**ЗАПИСАНО** | Отзыв с недействительными данными клиента<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Earlier public-client revocation without client_secret returned invalid_request; confidential-client revocation worked. |
| OAUTH-STORAGE / [OBS-01](#obs-01) | Последовательное обновление токена одним контекстом<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Одновременное обновление из разных контекстов<br>**ЗАПИСАНО** | Separate live OAuth contexts sharing storage did not serialize the first colliding refresh; one reauthorized, later cycles used different pairs. |
| OAUTH-STORAGE / [OBS-02](#obs-02) | Полное сохранение пары токенов и срока действия<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Остановка процесса между двумя записями<br>**ЗАПИСАНО** | Controlled process exit between token and expiry writes left new token pair with prior expiry; SQLite valid; explicit retry repaired test state. |
| OS-ISOLATION / [OBS-04](#obs-04) | Доступ владельца к собственному кешу<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Проверка доступа дополнительных OS SID<br>**АНАЛИЗ** | Inherited Windows DACL granted extra modeled SIDs access contrary to the selected owner-only deployment policy. |
| SSE / [FM-ERROR](#fm-error) | Разрешённый follow-up после переавторизации<br>**ЗАПИСАНО** | Сервер отклонил RPC; клиент должен получить ошибку<br>**ЗАПИСАНО** | Base/release still pending at the two-second observation bound; tested PR head returned MCPError -32603 in about 0.016 seconds. |
| SSE / [FM-DEADLINE](#fm-deadline) | Разрешённый RPC завершается до deadline<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Отклонённый RPC с deadline 0,5 секунды<br>**ЗАПИСАНО** | Baseline ended with request timeout; PR head returned a transport-related error promptly. |
| SSE / [FM-RECOVERY](#fm-recovery) | Повторный вызов после обычной переавторизации<br>**ЗАПИСАНО** | Повторный вызов без восстановления полномочий<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Tested head follow-up succeeded; baseline reported Connection closed. |
| SSE / [FM-LIVENESS](#fm-liveness) | Независимый запрос и heartbeat продолжают работу<br>**ЗАПИСАНО** | Сбой одного RPC не должен остановить остальные<br>**ПЛАН · НЕ ПРОВЕРЕНО** | Both controls completed in the bounded fixture. |

## FM-DENIAL

**Правило:** A revoked credential must not re-enter the tool body.

**Записанный результат / статус:** HTTP 401; protected tool not re-entered.

[Исходная строка](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/96b8c5162703dcc3e8903469e1412cdcc2f5fb53/matrices/boundaries.json)

### 🟢 Обычный

Разрешённый follow-up после переавторизации

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ЗАПИСАНО

**Результат:** Контроль из FM-RECOVERY, а не новый отдельный запуск: Tested head follow-up succeeded; baseline reported Connection closed.

- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/PR-3278-VERIFICATION.md)
- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/pr3278-verification.json)
### 🩷 Отрицательный

Вызов с отозванным токеном

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: HTTP 401; protected tool not re-entered.

- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/sse-feedback.json)
- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/pr3278-verification.json)

**Ограничения:** Owned synthetic credentials and local server; not a test of every production authorization policy.

## OBS-03

**Правило:** The selected supported public-client revocation flow should be accepted.

**Записанный результат / статус:** Earlier public-client revocation without client_secret returned invalid_request; confidential-client revocation worked.

[Исходная строка](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/96b8c5162703dcc3e8903469e1412cdcc2f5fb53/matrices/boundaries.json)

### 🟢 Обычный

Отзыв токена public OAuth-клиента без client_secret

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: Earlier public-client revocation without client_secret returned invalid_request; confidential-client revocation worked.

- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/observations.json#/observations/2)
- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/CASE-STUDY.md)
### 🩷 Отрицательный

Отзыв с недействительными данными клиента

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** Distinct from later server-401 SSE error feedback; no auth bypass

## OBS-01

**Правило:** If a deployment requires serialized refresh, sharing storage must not be mistaken for a shared live lock.

**Записанный результат / статус:** Separate live OAuth contexts sharing storage did not serialize the first colliding refresh; one reauthorized, later cycles used different pairs.

[Исходная строка](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/96b8c5162703dcc3e8903469e1412cdcc2f5fb53/matrices/boundaries.json)

### 🟢 Обычный

Последовательное обновление токена одним контекстом

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Одновременное обновление из разных контекстов

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: Separate live OAuth contexts sharing storage did not serialize the first colliding refresh; one reauthorized, later cycles used different pairs.

- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/observations.json#/observations/0)
- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/CASE-STUDY.md)

**Ограничения:** Owned provider rotation policy; no exactly-once guarantee established

## OBS-02

**Правило:** If atomic state is required, an interrupted save must not mix token generations.

**Записанный результат / статус:** Controlled process exit between token and expiry writes left new token pair with prior expiry; SQLite valid; explicit retry repaired test state.

[Исходная строка](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/96b8c5162703dcc3e8903469e1412cdcc2f5fb53/matrices/boundaries.json)

### 🟢 Обычный

Полное сохранение пары токенов и срока действия

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Остановка процесса между двумя записями

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: Controlled process exit between token and expiry writes left new token pair with prior expiry; SQLite valid; explicit retry repaired test state.

- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/observations.json#/observations/1)
- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/CASE-STUDY.md)

**Ограничения:** Historical controlled interruption, not proof of natural exploit or automatic recovery

## OBS-04

**Правило:** The chosen owner-only deployment policy should exclude additional OS identities.

**Записанный результат / статус:** Inherited Windows DACL granted extra modeled SIDs access contrary to the selected owner-only deployment policy.

[Исходная строка](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/96b8c5162703dcc3e8903469e1412cdcc2f5fb53/matrices/boundaries.json)

### 🟢 Обычный

Доступ владельца к собственному кешу

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Проверка доступа дополнительных OS SID

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** АНАЛИЗ

**Результат:** См. записанный результат правила и исходные ограничения: Inherited Windows DACL granted extra modeled SIDs access contrary to the selected owner-only deployment policy.

- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/observations.json#/observations/3)
- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/CASE-STUDY.md)

**Ограничения:** No real second-user process, key-access or plaintext disclosure established

## FM-ERROR

**Правило:** A rejected request should promptly notify its waiting RPC.

**Записанный результат / статус:** Base/release still pending at the two-second observation bound; tested PR head returned MCPError -32603 in about 0.016 seconds.

[Исходная строка](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/96b8c5162703dcc3e8903469e1412cdcc2f5fb53/matrices/boundaries.json)

### 🟢 Обычный

Разрешённый follow-up после переавторизации

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ЗАПИСАНО

**Результат:** Контроль из FM-RECOVERY, а не новый отдельный запуск: Tested head follow-up succeeded; baseline reported Connection closed.

- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/PR-3278-VERIFICATION.md)
- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/pr3278-verification.json)
### 🩷 Отрицательный

Сервер отклонил RPC; клиент должен получить ошибку

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: Base/release still pending at the two-second observation bound; tested PR head returned MCPError -32603 in about 0.016 seconds.

- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/PR-3278-VERIFICATION.md)
- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/pr3278-verification.json)

**Ограничения:** Head 66a9285 versus base a4f4ccd; not an infinite-wait proof, entire-PR certification or shipped-release claim.

## FM-DEADLINE

**Правило:** An explicit deadline should bound the response wait.

**Записанный результат / статус:** Baseline ended with request timeout; PR head returned a transport-related error promptly.

[Исходная строка](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/96b8c5162703dcc3e8903469e1412cdcc2f5fb53/matrices/boundaries.json)

### 🟢 Обычный

Разрешённый RPC завершается до deadline

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.

### 🩷 Отрицательный

Отклонённый RPC с deadline 0,5 секунды

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: Baseline ended with request timeout; PR head returned a transport-related error promptly.

- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/sse-feedback.json)
- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/pr3278-verification.json)

**Ограничения:** A timeout bounds waiting but does not repair error propagation.

## FM-RECOVERY

**Правило:** The selected follow-up should work after normal reauthorization.

**Записанный результат / статус:** Tested head follow-up succeeded; baseline reported Connection closed.

[Исходная строка](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/96b8c5162703dcc3e8903469e1412cdcc2f5fb53/matrices/boundaries.json)

### 🟢 Обычный

Повторный вызов после обычной переавторизации

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: Tested head follow-up succeeded; baseline reported Connection closed.

- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/PR-3278-VERIFICATION.md)
- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/pr3278-verification.json)
### 🩷 Отрицательный

Повторный вызов без восстановления полномочий

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** Harness cancellation precedes baseline recovery; it is not isolated evidence about 401 alone.

## FM-LIVENESS

**Правило:** One pending operation should not block the selected independent work.

**Записанный результат / статус:** Both controls completed in the bounded fixture.

[Исходная строка](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/96b8c5162703dcc3e8903469e1412cdcc2f5fb53/matrices/boundaries.json)

### 🟢 Обычный

Независимый запрос и heartbeat продолжают работу

**Ожидаем:** Штатная операция выполняется с соблюдением правила.

**Основание:** ЗАПИСАНО

**Результат:** См. записанный результат правила и исходные ограничения: Both controls completed in the bounded fixture.

- [Подтверждающая запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/liveness.json)
### 🩷 Отрицательный

Сбой одного RPC не должен остановить остальные

**Ожидаем:** Правило сохраняется; запрещённый эффект не возникает.

**Основание:** ПЛАН · НЕ ПРОВЕРЕНО

**Результат:** Не запускался; предложенный сценарий.


**Ограничения:** One failing operation at a time; no load, exhaustion or consumer-runtime test.

## Обновление

Источником представления служит `docs/graph-scenarios.json`. Исходные матрицы и исторические измерения при перерисовке не меняются.

```sh
python scripts/render_boundary_graph.py
python scripts/render_boundary_graph.py --check
```
