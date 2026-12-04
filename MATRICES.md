# Матрицы: короткое представление

[README](README.md) · [Маршрут по кейсу](GUIDE.md) · [Общий словарь MatrixBound](https://github.com/Keedz1Off/MatrixBound/blob/main/docs/READING-GUIDE.md)

Эта страница генерируется из файлов данного репозитория. Она не запускает исходный эксперимент и не добавляет новый результат. Дата, версия, классификация и режим CI описаны в GUIDE.md.

В индексе **9 строк**. Строка матрицы не равна отдельной новой уязвимости.

| ID | Правило | Записанное наблюдение | Статус / тип записи |
| --- | --- | --- | --- |
| [FM-DENIAL](#fm-denial) | A revoked credential must not re-enter the tool body. | HTTP 401; protected tool not re-entered. | scoped_access_control_passed |
| [OBS-03](#obs-03) | The selected supported public-client revocation flow should be accepted. | Earlier public-client revocation without client_secret returned invalid_request; confidential-client revocation worked. | interoperability defect in tested combination |
| [OBS-01](#obs-01) | If a deployment requires serialized refresh, sharing storage must not be mistaken for a shared live lock. | Separate live OAuth contexts sharing storage did not serialize the first colliding refresh; one reauthorized, later cycles used different pairs. | coordination/reliability limitation |
| [OBS-02](#obs-02) | If atomic state is required, an interrupted save must not mix token generations. | Controlled process exit between token and expiry writes left new token pair with prior expiry; SQLite valid; explicit retry repaired test state. | crash-consistency limitation |
| [OBS-04](#obs-04) | The chosen owner-only deployment policy should exclude additional OS identities. | Inherited Windows DACL granted extra modeled SIDs access contrary to the selected owner-only deployment policy. | deployment-policy failure |
| [FM-ERROR](#fm-error) | A rejected request should promptly notify its waiting RPC. | Base/release still pending at the two-second observation bound; tested PR head returned MCPError -32603 in about 0.016 seconds. | baseline_defect_selected_fix_verified |
| [FM-DEADLINE](#fm-deadline) | An explicit deadline should bound the response wait. | Baseline ended with request timeout; PR head returned a transport-related error promptly. | deadline_mitigation_observed |
| [FM-RECOVERY](#fm-recovery) | The selected follow-up should work after normal reauthorization. | Tested head follow-up succeeded; baseline reported Connection closed. | selected_fix_recovery_verified |
| [FM-LIVENESS](#fm-liveness) | One pending operation should not block the selected independent work. | Both controls completed in the bounded fixture. | scoped_liveness_controls_passed |

## FM-DENIAL

**Правило:** A revoked credential must not re-enter the tool body.

**Граница:** Revoked client -&gt; protected tool

**Сценарий:** Reject a protected call on an existing SSE connection.

**Oracle:** Server HTTP response and tool-execution counter.

**Ограничения:** Owned synthetic credentials and local server; not a test of every production authorization policy.

[Исходная матрица](matrices/AUTH.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/sse-feedback.json)
- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/pr3278-verification.json)

<details>
<summary>Полное записанное наблюдение</summary>

```text
HTTP 401; protected tool not re-entered.
```

</details>

## OBS-03

**Правило:** The selected supported public-client revocation flow should be accepted.

**Граница:** Public OAuth client -&gt; revocation endpoint

**Сценарий:** Revocation without client_secret; confidential-client control.

**Oracle:** Retained observation summary and source analysis.

**Ограничения:** Distinct from later server-401 SSE error feedback; no auth bypass

[Исходная матрица](matrices/AUTH.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/observations.json) — JSON pointer `/observations/2`
- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/CASE-STUDY.md)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Earlier public-client revocation without client_secret returned invalid_request; confidential-client revocation worked.
```

</details>

## OBS-01

**Правило:** If a deployment requires serialized refresh, sharing storage must not be mistaken for a shared live lock.

**Граница:** Shared OAuth contexts -&gt; token storage

**Сценарий:** Colliding refresh from separate contexts.

**Oracle:** Retained observation summary and source analysis.

**Ограничения:** Owned provider rotation policy; no exactly-once guarantee established

[Исходная матрица](matrices/OAUTH-STORAGE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/observations.json) — JSON pointer `/observations/0`
- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/CASE-STUDY.md)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Separate live OAuth contexts sharing storage did not serialize the first colliding refresh; one reauthorized, later cycles used different pairs.
```

</details>

## OBS-02

**Правило:** If atomic state is required, an interrupted save must not mix token generations.

**Граница:** Token pair -&gt; expiry persistence

**Сценарий:** Controlled exit between token-pair and expiry writes.

**Oracle:** Retained observation summary and source analysis.

**Ограничения:** Historical controlled interruption, not proof of natural exploit or automatic recovery

[Исходная матрица](matrices/OAUTH-STORAGE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/observations.json) — JSON pointer `/observations/1`
- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/CASE-STUDY.md)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Controlled process exit between token and expiry writes left new token pair with prior expiry; SQLite valid; explicit retry repaired test state.
```

</details>

## OBS-04

**Правило:** The chosen owner-only deployment policy should exclude additional OS identities.

**Граница:** OS identity -&gt; token cache

**Сценарий:** Inspect inherited Windows DACL with modeled SIDs.

**Oracle:** Retained observation summary and source analysis.

**Ограничения:** No real second-user process, key-access or plaintext disclosure established

[Исходная матрица](matrices/OS-ISOLATION.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/observations.json) — JSON pointer `/observations/3`
- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/CASE-STUDY.md)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Inherited Windows DACL granted extra modeled SIDs access contrary to the selected owner-only deployment policy.
```

</details>

## FM-ERROR

**Правило:** A rejected request should promptly notify its waiting RPC.

**Граница:** HTTP POST writer -&gt; waiting RPC

**Сценарий:** Rejected call without an RPC deadline; compare release control, PR base and PR head.

**Oracle:** RPC completion/error and elapsed time, independently of server denial.

**Ограничения:** Head 66a9285 versus base a4f4ccd; not an infinite-wait proof, entire-PR certification or shipped-release claim.

[Исходная матрица](matrices/SSE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/PR-3278-VERIFICATION.md)
- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/pr3278-verification.json)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Base/release still pending at the two-second observation bound; tested PR head returned MCPError -32603 in about 0.016 seconds.
```

</details>

## FM-DEADLINE

**Правило:** An explicit deadline should bound the response wait.

**Граница:** Request lifetime -&gt; explicit RPC deadline

**Сценарий:** Same rejected call with a 0.5-second RPC deadline.

**Oracle:** Returned error and measured duration.

**Ограничения:** A timeout bounds waiting but does not repair error propagation.

[Исходная матрица](matrices/SSE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/sse-feedback.json)
- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/pr3278-verification.json)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Baseline ended with request timeout; PR head returned a transport-related error promptly.
```

</details>

## FM-RECOVERY

**Правило:** The selected follow-up should work after normal reauthorization.

**Граница:** Reauthorized client -&gt; existing connection

**Сценарий:** New valid token for the same registered client after the rejected call.

**Oracle:** Follow-up success on the existing connection.

**Ограничения:** Harness cancellation precedes baseline recovery; it is not isolated evidence about 401 alone.

[Исходная матрица](matrices/SSE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/PR-3278-VERIFICATION.md)
- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/pr3278-verification.json)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Tested head follow-up succeeded; baseline reported Connection closed.
```

</details>

## FM-LIVENESS

**Правило:** One pending operation should not block the selected independent work.

**Граница:** One pending call -&gt; unrelated client / event loop

**Сценарий:** Run a healthy independent call and heartbeat while one rejected RPC is pending.

**Oracle:** Independent call completion and heartbeat.

**Ограничения:** One failing operation at a time; no load, exhaustion or consumer-runtime test.

[Исходная матрица](matrices/SSE.json) · [Индекс](matrices/boundaries.json)

**Подтверждающие записи:**

- [Открыть запись](https://github.com/Keedz1Off/fastmcp-auth-state-sse-case-study/blob/291534dd73ebc992db23b9e1834dc9ed151c3246/evidence/liveness.json)

<details>
<summary>Полное записанное наблюдение</summary>

```text
Both controls completed in the bounded fixture.
```

</details>

## Обновление представления

```sh
python scripts/render_matrix_view.py
python scripts/render_matrix_view.py --check
```

Изменение этой страницы не меняет историческое evidence. Результат конкретного нового запуска ищи в его логе и артефактах.
