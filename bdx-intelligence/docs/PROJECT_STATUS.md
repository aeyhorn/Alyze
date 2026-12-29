# BDX Intelligence – Project Status

> **Zuletzt aktualisiert:** 2026-12-29 16:36 (UTC+1)
> _Diese Zeile muss bei jeder Bearbeitung dieses Dokuments auf das aktuelle Datum + Uhrzeit gesetzt werden (siehe `AGENTS.md`, Abschnitt „Dokumentation“)._

| Sprint | Scope | Status |
|---|---|---|
| 001 | SAP read-only collector, event store, REST/CLI | ✅ complete (operational on DEV) |
| 002 | BDE adapter, machine adapter, incremental reading | ✅ complete (operational on DEV) |
| 003 | Event publishing (MQTT/Kafka), dashboard UI, SAP write-back | ✅ complete (MQTT/Kafka built, no broker yet; write-back DRY_RUN-verified) |
| 004 | CI/CD pipeline, quality-gate agents, integration tests, HOTL prompts | 🟡 on `origin/main` — rulesets 0, `main` protection off, `prod` has no protection rules, nightly ODBC install fails, `pr-review.yml` does not load, lint-cleanup run 8 pushed `chore/ruff-cleanup-20261227` and failed to open a PR, latest docs pytest is run 1324 on `f851129` and succeeded (183 passed, 8 deselected, 1 warning in 7.17 s, coverage 73.30 %) |
| 005 | Quote-to-Promise cockpit (parallel inquiry evaluation) | ✅ merged – needs migration + Q2P SAP grants + optional Quoter on DEV |
| Promise | Promise Platform (Offer/Gaps/Agents/Portal) | ✅ merged (#41) – deploy migrations `007`+`008`; vision: `docs/VISION_PROMISE_PLATFORM.md` |
| Vorgang | Auftragsfenster, Belegung, gemeldeter Arbeitsgang | ✅ merged (#67) |
| TBD | Multi-company SAP, SSO/SCIM, container deployment | ⬜ open (SQL login script ready) |

Test suite: unit tests on SQLite in-memory + optional integration against DEV SAP/SL. Integration suite skips cleanly when DEV creds are absent. CI coverage gate is 68 % (`ci.yml`). Ruff and mypy stay advisory (`continue-on-error`).

## Git snapshot (reconciled 2026-12-29 16:36 (UTC+1))

`origin/main` is `e913cd2` (full `e913cd24f90803a911349c1245a6f09d190df3c0`, 2026-12-28 15:13:40 UTC, `docs(dora): weekly metrics snapshot`). The only change from parent `1f60028` is `bdx-intelligence/docs/dora-metrics.md`. That file covers the last 30 days since 2026-11-28, generated 2026-12-28 15:13 UTC: deploy frequency 0.00/day (0 deploys, 0 ok), cycle time 0.0 h, MTTR 60.6 min, change failure rate 0.0 %, CI flakiness 5.2 % (38/724), merged PRs 0. The recent-deploys and recent-merged-PR tables are empty. DORA schedule run 52323330125 (number 8, head `1f60028`, created 2026-12-28 15:13:05 UTC, updated 15:13:46 UTC) succeeded and produced this commit. Commit `e913cd2` has one workflow run: nightly integration 52501590028 (number 51). Commit `1f60028` has nine workflow runs: nightly integration 51027300089 (number 44), nightly integration 51300040366 (number 45), nightly integration 51560095492 (number 46), nightly integration 51766639901 (number 47), nightly integration 51928368535 (number 48), nightly integration 52090931448 (number 49), nightly integration 52280297642 (number 50), lint cleanup 52098112513 (number 8), and DORA 52323330125 (number 8). The newest product commit remains `71e8726` (#190, 2026-11-21). Last green Deploy to DEV remains run 44880160990 for `71e8726` (updated 2026-11-21 07:27:01 UTC). Deploy to DEV has no run for `e913cd2`. This session's starting HEAD was `e913cd2`, clean. The worktree branch before this reconcile was `cursor/bc-54c78dc0-64c8-4398-ad5e-38c3e05779d2-af5d`. The Paris date is 2026-12-29, so this run continues `sync/status-20261229` and leaves that cursor branch unpushed (`git ls-remote` for that ref was empty). Docs were read from `origin/sync/status-20261229` first. That branch is `f851129` (full `f851129c9a24f785ed1101eb0beea410e9afc264`, 2026-12-29 14:34:40 UTC), 16 ahead and 0 behind `origin/main`. This run leaves `origin/main` unchanged. PR #235 is the open pull request for `sync/status-20261229`. It is open, not a draft, mergeable, and CLEAN (base sha `e913cd2`, head `f851129`, 16 commits). The pytest check on that head is success (completed 2026-12-29 14:35:24 UTC). This run leaves PR #235 open and does not merge it. This run does not open a second pull request for `sync/status-20261229`. `origin/sync/status-20261228` is `067a6e4` (full `067a6e457e9ab8a17973a44f5a545091dc14418f`, 2026-12-28 22:35:39 UTC), 25 ahead and 0 behind. PR #233 is open, not a draft, mergeable, and CLEAN (base sha `e913cd2`, head `067a6e4`, 25 commits). The pytest check on that head is success (completed 2026-12-28 22:36:22 UTC). This run leaves PR #233 open and does not merge it. PR #234 on `cursor/sync-agent-verwendung-dc55` is open (head `b091a94`, full `b091a9449cedb37360434d35d0226edf92817468`, 1 ahead and 0 behind, base `e913cd2`), mergeable and CLEAN. This run leaves that branch unpushed and leaves PR #234 open. `origin/sync/status-20261227` is `25c9449` (full `25c94494e88b065aefa01738c8d1533e6bcf9c25`, 2026-12-27 22:34:28 UTC), 24 ahead and 1 behind. PR #232 is open, not a draft, mergeable, and CLEAN. This run leaves PR #232 open. `origin/sync/status-20261226` is `c6439dd` (full `c6439dd6881728b9cd7ddf6836e6605ec5f549f4`, 2026-12-26 22:36:34 UTC), 24 ahead and 1 behind. PR #231 is open, not a draft, mergeable, and CLEAN. This run leaves PR #231 open. `origin/sync/status-20261225` is `c240070` (full `c24007052b30065e339492d158570bacf20bcb97`, 2026-12-25 22:34:20 UTC), 24 ahead and 1 behind. PR #230 is open, not a draft, mergeable, and CLEAN. This run leaves PR #230 open. `origin/sync/status-20261224` is `684362e` (full `684362ecf7af1a29ecfe22ee19584eeca35a7a7a`, 2026-12-24 22:36:54 UTC), 24 ahead and 1 behind. PR #229 is open, not a draft, mergeable, and CLEAN. This run leaves PR #229 open. `origin/sync/status-20261223` is `e5d6833` (full `e5d68334f771c619e8e580932cf4ba91dcb57bc1`, 2026-12-23 22:35:39 UTC), 24 ahead and 1 behind. PR #228 is open, not a draft, mergeable, and CLEAN. This run leaves PR #228 open. `origin/sync/status-20261222` is `7517908` (full `75179086380299d08989903fadf1672e09906ebb`, 2026-12-22 22:36:00 UTC), 24 ahead and 1 behind. PR #227 is open, not a draft, mergeable, and CLEAN. This run leaves PR #227 open. `origin/sync/status-20261221` is `22db06f` (full `22db06f0b7c0b7beb10a398758a9bf7d325a80bc`, 2026-12-21 22:40:21 UTC), 25 ahead and 1 behind. PR #225 is open, not a draft, mergeable, and CLEAN. This run leaves PR #225 open. `origin/sync/status-20261220` is `0034461` (full `00344616af7fba9180739a1988691732efb671a7`, 2026-12-20 22:35:04 UTC), 24 ahead and 2 behind. PR #224 is open, not a draft, mergeable, and CLEAN (base sha still `b428b07`). This run leaves PR #224 open. PR #223 (`fe54aaf`), PR #222 (`9d9a103`), and PR #221 (`daa16ed`) stay CLEAN, each 24 ahead and 2 behind. PR #226 on `cursor/sync-agent-integration-f8b3` stays open (head `5736d00`, full `5736d000b87188f3a5d018094ee38aa41a4cc3f5`, 1 ahead and 1 behind, base `1f60028`), mergeable and CLEAN. This run leaves that branch unpushed and leaves PR #226 open. PR #220 (`28e5efe`) stays CLEAN. PR #219 on `cursor/sync-agent-usage-08c7` stays open (head `cc428f1`, full `cc428f1c87cf115c1d08d178b6da4fedbc724a3b`, 1 ahead and 2 behind), mergeable and UNSTABLE. The pytest check on that head is still failure (completed 2026-12-15 00:05:20 UTC). This run leaves that branch unpushed. PR #218 (`d9727d1`, 25 ahead and 2 behind), PR #217 (`0228e80`, 24 ahead and 3 behind), and PR #216 (`eb89003`, 24 ahead and 3 behind) stay CLEAN. PRs #216–#235 stay open.

Docs CI on `f851129` (run 52542622725, number 1324, pull_request, created 2026-12-29 14:34:46 UTC, updated 14:35:38 UTC) succeeded. Pytest: 183 passed, 8 deselected, 1 warning in 7.17 s. Coverage stayed above the gate: 73.30 % (6 093 statements, 1 627 missed). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. The previous docs CI on `cf5916c` (run 52532471352, number 1323, created 2026-12-29 13:38:08 UTC, updated 13:39:04 UTC) succeeded (183 passed, 8 deselected, 1 warning in 6.41 s, coverage 73.30 %). The earlier docs CI on `8bd8eea` (run 52522255008, number 1322, created 2026-12-29 12:38:08 UTC, updated 12:39:08 UTC) succeeded (183 passed, 8 deselected, 1 warning in 5.80 s, coverage 73.30 %). The earlier docs CI on `0fc54dc` (run 52511680319, number 1321, created 2026-12-29 11:33:17 UTC, updated 11:34:11 UTC) succeeded (183 passed, 8 deselected, 1 warning in 4.17 s, coverage 73.30 %). The earlier docs CI on `1fa7acb` (run 52502226472, number 1320, created 2026-12-29 10:35:19 UTC, updated 10:36:27 UTC) succeeded (183 passed, 8 deselected, 1 warning in 5.36 s, coverage 73.30 %). The earlier docs CI on `2a9deb3` (run 52492396024, number 1319, created 2026-12-29 09:35:10 UTC, updated 09:36:11 UTC) succeeded (183 passed, 8 deselected, 1 warning in 6.71 s, coverage 73.30 %). The earlier docs CI on `56c482b` (run 52482578849, number 1318, created 2026-12-29 08:33:18 UTC, updated 08:34:16 UTC) succeeded (183 passed, 8 deselected, 1 warning in 4.91 s, coverage 73.30 %). The earlier docs CI on `872e30f` (run 52474054055, number 1317, created 2026-12-29 07:35:23 UTC, updated 07:36:25 UTC) succeeded (183 passed, 8 deselected, 1 warning in 5.31 s, coverage 73.30 %). The earlier docs CI on `2b02a2b` (run 52465418890, number 1316, created 2026-12-29 06:34:13 UTC, updated 06:35:11 UTC) succeeded (183 passed, 8 deselected, 1 warning in 5.20 s, coverage 73.30 %). The earlier docs CI on `b337597` (run 52457682082, number 1315, created 2026-12-29 05:36:07 UTC, updated 05:37:14 UTC) succeeded (183 passed, 8 deselected, 1 warning in 5.18 s, coverage 73.30 %). The earlier docs CI on `acd00f6` (run 52450166933, number 1314, created 2026-12-29 04:37:57 UTC, updated 04:38:52 UTC) succeeded (183 passed, 8 deselected, 1 warning in 6.58 s, coverage 73.30 %). The earlier docs CI on `71eac08` (run 52442332538, number 1313, created 2026-12-29 03:36:57 UTC, updated 03:37:58 UTC) succeeded (183 passed, 8 deselected, 1 warning in 5.66 s, coverage 73.30 %). The earlier docs CI on `4784015` (run 52434221411, number 1312, created 2026-12-29 02:35:16 UTC, updated 02:36:10 UTC) succeeded (183 passed, 8 deselected, 1 warning in 5.25 s, coverage 73.30 %). The earlier docs CI on `75c76d6` (run 52426534833, number 1311, created 2026-12-29 01:37:20 UTC, updated 01:38:31 UTC) succeeded (183 passed, 8 deselected, 1 warning in 5.90 s, coverage 73.30 %). The earlier docs CI on `13b2a2d` (run 52418434712, number 1310, created 2026-12-29 00:37:49 UTC, updated 00:38:45 UTC) failed (2 failed, 181 passed, 8 deselected, 1 warning in 5.37 s, coverage 73.05 %). `tests/test_diagnosis.py::test_lateness_scrap_when_no_material_context` and `tests/test_diagnosis.py::test_lateness_waiting_idle` failed with `AttributeError: 'NoneType' object has no attribute 'cause'`. The earlier docs CI on `a25f0a2` (run 52409749629, number 1309, created 2026-12-28 23:36:41 UTC, updated 23:37:37 UTC) succeeded (183 passed, 8 deselected, 1 warning in 4.58 s, coverage 73.30 %). The earlier docs CI on `573fdfe` (run 52196146713, number 1285, created 2026-12-28 00:36:45 UTC, updated 00:37:42 UTC) failed with the same two diagnosis tests. This read is 2026-12-29 15:36 UTC. CI `total_count` is 1324. Ruff and mypy stayed advisory success. Docker smoke built the image and the Verify entrypoint step printed `import ok`. Auto-merge 52542622606 (workflow run number 1301, created 2026-12-29 14:34:46 UTC, updated 14:35:01 UTC) succeeded on `f851129`. Its log line is `No 'trivial' label — skipping auto-merge.` Auto-merge `total_count` is 1301. `pr-review.yml` did not load (run 52542613567, number 1331, head `f851129`, zero jobs, event push, created and updated 2026-12-29 14:34:43 UTC): the "Fetch PR diff" step has two `env` blocks. The previous sync-branch failure is run 1330 (52532456054, head `cf5916c`, zero jobs). pr-review `total_count` is 1331. The CI of the commit this run adds is absent from this text.

Nightly integration 52501590028 (number 51, head `e913cd2`, event schedule, created 2026-12-29 10:31:21 UTC, updated 10:31:31 UTC) fails in "Install ODBC Driver 18" (`gpg: cannot open '/dev/tty': No such device or address`, exit 2) before pytest. The cron in `integration.yml` is `0 3 * * *` UTC. The previous schedule run is number 50 (2026-12-28 10:56:13 UTC, head `1f60028`). Number 51 is the newest schedule run. Integration `total_count` is 51. This read is 2026-12-29 15:36 UTC. The 2026-12-28 03:00 UTC slot had been reached at this read. No schedule run was created at 2026-12-28 03:00 UTC. Number 50 was created at 2026-12-28 10:56:13 UTC. The 2026-12-29 03:00 UTC slot had been reached at this read. No schedule run was created at 2026-12-29 03:00 UTC. Number 51 was created at 2026-12-29 10:31:21 UTC. Lint Cleanup 52098112513 (number 8, head `1f60028`, event schedule, created 2026-12-27 10:56:46 UTC, updated 10:57:22 UTC) pushed `origin/chore/ruff-cleanup-20261227` at `0c14ace` (1 ahead and 1 behind) and then failed to open a pull request (`GitHub Actions is not permitted to create or approve pull requests`). No pull request exists for that head. The previous lint cleanup run 7 pushed `origin/chore/ruff-cleanup-20261220` at `4c25413` (1 ahead and 2 behind) and also failed to open a pull request. The cron in `lint-cleanup.yml` is `0 4 * * 0` UTC. The 2026-12-27 04:00 UTC slot had been reached at this read. No schedule run was created at 2026-12-27 04:00 UTC. Number 8 was created at 2026-12-27 10:56:46 UTC. Lint Cleanup `total_count` is 8. This run leaves those branches unpushed. Queued and in-progress workflow lists were empty (count 0). The DORA cron in `dora.yml` is `0 6 * * 1` UTC. The latest DORA workflow run is number 8 (52323330125). DORA `total_count` is 8. The 2026-12-28 06:00 UTC slot had been reached. No schedule run was created at 2026-12-28 06:00 UTC. Number 8 was created at 2026-12-28 15:13:05 UTC.

The branch object for `main` reports `protected` false. `protection.enabled` is present and false. `required_status_checks.enforcement_level` is `off`, with contexts length 0 and checks length 0. The ruleset list length is 0. The branch-protection endpoint returned HTTP 403 (`Resource not accessible by integration`), so this run records the branch-object fields only. The `prod` environment has `protection_rules` length 0. There is no `prod` branch (HTTP 404). 221 open pull requests (69 drafts), 0 open issues. Title split: 213 `docs: reconcile project status and goals`, 5 `docs: reconcile project status, goals and requirements`, and one each of `docs: update PROJECT_STATUS.md – Sprint 004 complete`, `docs: reconcile project status, goals and requirements with main`, and `docs: Projektstatus, Ziele und Anforderungen an main abgleichen`. Highest number is #235. 240 remote tips are not in `origin/main` (182 `cursor/`, 50 `sync/status-*`, 8 `chore/ruff-cleanup-*`). This run continues `sync/status-20261229`.

---

## Sprint 001 – SAP Read-only Collector  ✅ Complete

**Goal**: Establish a reliable, read-only connection to SAP Business One SQL Server,
detect production order changes idempotently, and expose results via REST API and CLI.

| Feature | Status | Notes |
|---|---|---|
| SAP SQL Server connection (pyodbc + SQLAlchemy) | ✅ | TLS, timeouts, read-only guard, Windows integrated auth or SQL login |
| Parameterized queries for OWOR + OITM | ✅ | Fixed `text()` queries, no string interpolation |
| PostgreSQL event store (Alembic schema) | ✅ | migrations `001`, `002` |
| Initial full-load of production orders | ✅ | `OWOR_SNAPSHOT_SQL` on first run / `--full` |
| Periodic polling (60 s) | ✅ | `POLL_INTERVAL_SECONDS` |
| Idempotent change detection | ✅ | |
| Domain events: ORDER_CREATED / ORDER_RELEASED / QUANTITY_CHANGED / DUE_DATE_CHANGED / ORDER_CLOSED | ✅ | see status-code note below |
| Retry with exponential backoff (tenacity) | ✅ | |
| FastAPI REST API, healthcheck, CLI, structured logs, secrets from env | ✅ | |
| Service Layer client + Dev/Prod mode registry | ✅ | write-back itself **not** implemented |

## Sprint 002 – BDE, machines, incremental reading  ✅ Complete

| Feature | Status | Notes |
|---|---|---|
| **SAP status codes corrected** | ✅ | `P`=Planned, `R`=Released, `L`=Closed, `C`=Cancelled (verified against OWOR). Sprint 001 treated `L` as open and `C`/`X` as closed → open-order count was 37 368; correct value is **871** |
| Incremental SAP read | ✅ | open orders (P/R) + `UpdateDate`/`CreateDate ≥ max(known UpdateDate) − `INCREMENTAL_LOOKBACK_DAYS`; open orders missing from the result are re-read by DocEntry so closures are never missed. Measured on DEV: **2 s per cycle** (was 47 s) |
| `order_state` table (one row per order, fingerprint upsert) | ✅ | `order_snapshots` is now history-on-change only (was +38 561 rows per cycle) |
| `snapshot_runs` bookkeeping | ✅ | mode, counts, duration, error per cycle → `/api/v1/runs`, `bdx-collect runs` |
| ORDER_PARTIAL_COMPLETE | ✅ | `CmpltQty` increases while order is open |
| Machine adapter `XmskMachineAdapter` | ✅ | reads Mazak XmskSvr `machstates` XML through the SCADA nginx proxy (`MACHINE_XMSK_URL`); read-only; 10 machines on the floor |
| Machine collector + `machine_state` table | ✅ | own interval (`MACHINE_POLL_INTERVAL_SECONDS=15`), offline detection |
| Machine events | ✅ | MACHINE_ONLINE / OFFLINE / STATE_CHANGED / ORDER_STARTED / ORDER_FINISHED / PIECES_REPORTED |
| Machine ↔ SAP link | ✅ | numeric XMSK `Order` = SAP `DocNum` → `order_state` → `doc_entry`, `item_code` on events and `/api/v1/machines` |
| BDE adapter `ScadaTelemetryBDEAdapter` | ✅ | derives BDE records (start/end/pieces per order & machine) from the SCADA telemetry REST API (`BDE_SCADA_BASE_URL`) |
| CLI `machines [--live]`, `runs`, `collect --full/--no-machines`, `serve`; `diagnose` covers PG/SAP/XMSK/SCADA/MQTT | ✅ | |

## Sprint 003 – Publishing, dashboard & write-back  ✅ Complete

| Feature | Status | Notes |
|---|---|---|
| Event publisher interface + `NullPublisher` | ✅ | collector and machine collector publish every new event |
| `MqttPublisher` (paho-mqtt, optional extra `.[mqtt]`) | ✅ | topic `<prefix>/events/<EVENT_TYPE>/<source_key ':'→'/'>`, JSON payload = `DomainEventDTO`; errors never break the collector. **No broker configured yet** (`MQTT_ENABLED=false`) |
| `KafkaPublisher` (confluent-kafka, optional extra `.[kafka]`) | ✅ | alternative to MQTT; key = `source_key` (partition affinity), JSON value; `build_all_publishers()` composes both when both are on |
| Kafka publisher | ✅ | `publish/kafka.py` (confluent-kafka, optional `.[kafka]`); `build_all_publishers()` composes MQTT + Kafka |
| Dashboard UI (`/dashboard`, static HTML/JS) | ✅ | KPIs, machine tiles with linked SAP order, events, open orders, runs, BDE records; auto-refresh |
| REST: `/orders` (state, open-only default, `/summary`, `/{doc_entry}` with history), `/events` (+`/summary`), `/machines` (+`/{id}`, `/{id}/live`), `/bde/records`, `/runs` | ✅ | |
| Optional API key (`API_KEY`, `X-API-Key` header or `?api_key=`) | ✅ | empty = open (LAN only) |
| `/health` reports collector freshness, machine feed, publisher | ✅ | |
| **SAP Service Layer write-back** (release / close / cancel / report-production) | ✅ | `sap_sl/operations.py` with `sl_operations` audit table (migration 003); CLI `release`/`close`/`cancel`/`report-production`/`sl-operations`; REST `POST /api/v1/service-layer/orders/{doc_entry}/{release,close,cancel,report-production}` + `GET /service-layer/operations`. **DRY_RUN-verified against DEV** (no real writes). Real writes stay off while the dry-run guard is on; only an operator turns that guard off in the host `.env`. |
| Dockerfile + docker-compose.yml | ✅ on `origin/main` | Last green Deploy to DEV remains 2026-11-21 for `#190` (`71e8726`, run 44880160990, updated 07:27:01 UTC). The DORA snapshot on `main` (generated 2026-12-28 15:13 UTC) covers the last 30 days since 2026-11-28 and lists 0 deploys. `.runtime/last-deploy-sha` on `main` is still `6ccc036` (2026-11-07) and lags Actions. Container SQL login (G5) and host steps (R005) remain. |

## Sprint 005 – Quote-to-Promise Cockpit  ✅ Merged

**Goal**: Replace serial multi-person clarification on inquiries (material, capacity, price, personnel)
with one inquiry case that answers domains in parallel from SAP + shop floor. Humans only see
`open_questions` where the system has no data.

| Feature | Status | Notes |
|---|---|---|
| Inquiry case store `q2p_inquiries` (Alembic `004`) | ✅ | status draft/ready/blocked/decided; decision audit |
| Parallel evaluator `bdx.q2p.service.evaluate_promise` | ✅ | item / material / BOM / capacity / pricing / personnel |
| SAP reads OITW, OPOR/POR1, OITT/ITT1, ITM1/OPLN | ✅ | graceful degrade on missing SELECT |
| Capacity from `machine_state` + open `order_state` | ✅ | idle vs busy + backlog same item |
| REST `/api/v1/q2p/*` + ad-hoc `/q2p/promise` | ✅ | create, list, evaluate, decide |
| Cockpit UI `/q2p` | ✅ | form + case list + domain cards + human questions + decision |
| `bdx-collect serve` attaches SAP engine | ✅ | without engine → SAP domains become open questions |
| SQL grant script `docs/sql/grant_q2p_readonly.sql` | ✅ | run on DEV/PROD for live material/price |
| bdx-quoter HTTP adapter + pricing domain | ✅ | `QUOTER_*` env; datenraum on inquiry; `offen[]` → open_questions |
| Migration `008` (datenraum/kunde/use_llm on q2p_inquiries) | ✅ | renumbered after analytics `005` / promise `007` |

**Deploy notes**: `alembic upgrade head` (through `008`); run `grant_q2p_readonly.sql` on LDSAP;
set `QUOTER_ENABLED=true` + `QUOTER_BASE_URL=http://<docker-host>:8020`; open `http://<host>:8085/q2p`.

**Still human by design**: personnel/shift qualification (no feed yet). Quoter `offen` stays human until resolved in the datenraum. Confirm `/api/run` paths against real `web/server.py` if aliases miss.

## Promise Platform  ✅ Merged (#41)

**Goal**: Living Offer as system of record; Gaps instead of e-mail chains; fulfillment agents
(quote/purchase/capacity/contract); internal `/promise` cockpit + customer `/portal/{token}`.

| Feature | Status | Notes |
|---|---|---|
| Domain + Alembic `007` (offers/gaps/evidence/jobs/contracts) | ✅ | |
| Offer Engine (create / recompute / decide / resolve / publish) | ✅ | `bdx.promise.engine` |
| Agents: quote, purchase, capacity, contract | ✅ | quote delegates pricing to `evaluate_promise` + quoter |
| API `/api/v1/promise/*` + `/api/v1/portal/{token}` | ✅ | portal is token-scoped, no API key |
| UI `/promise` + `/portal/{token}` | ✅ | |
| Vision doc | ✅ | `docs/VISION_PROMISE_PLATFORM.md` |
| Quoter Deep Link Contract | 🟡 BDX geliefert | Spec: `docs/QUOTER_DEEP_LINK.md`. BDX: `QUOTER_UI_URL`, `POST /api/v1/promise/offers/{id}/quoter-link`, Promise-UI „Im Quoter klären“ + Return→Recompute (R003/G10), on `origin/main` via #188. Quoter `/work` + Fertig-Redirect noch offen. |

**Deploy notes**: `alembic upgrade head` (`007`+`008`); open `/promise`; publish contract then share portal link.

## Vorgangsleitstand

`/vorgang` zeichnet offene Fertigungsaufträge als Balken von Start bis Fällig, die Maschinenbelegung im selben Fenster und den Arbeitsgang, den XMSK an der Maschine meldet. Meldungen (offline, Störung, überfällig) lassen sich in der Sitzung quittieren. SAP-Arbeitsgangfolgen und Kapazitätsstunden sind nicht angebunden; die Ansicht erfindet sie nicht. Merged as #67.

## Sprint 004 – CI/CD pipeline, quality-gate agents, HOTL workflow  🟡 On origin/main

**Goal**: Take the human out of the loop for everything except SAP-safety approvals —
automate lint/type/test/coverage gates, add nightly integration tests against
DEV, auto-deploy to DEV on green, gate PROD deploys behind a manual approval,
and add AI-assisted triage / PR review / DORA metrics. Plus a local
`bdx-collect check` command that audits the state of development (docs, tests,
code quality) without needing a database or SAP.

| Feature | Status | Notes |
|---|---|---|
| **`.github/workflows/ci.yml`** | ✅ on `origin/main` | push/PR to `main`: ruff (lint + format check), mypy on `src/bdx`, pytest with `--cov-fail-under=68`, Docker build smoke test (imports `bdx`). Working dir = `bdx-intelligence/`. Ruff and mypy are advisory (`continue-on-error`). |
| **`.github/workflows/integration.yml`** | 🟡 on `origin/main`, nightly red | nightly cron `0 3 * * *` + `workflow_dispatch`; installs ODBC Driver 18 on Ubuntu, runs `pytest -m integration`; dry-run guard forced on by fixture — no real SAP writes possible. Latest run 52501590028 (number 51, `e913cd2`, event schedule, created 2026-12-29 10:31:21 UTC) fails in the ODBC install (`gpg: cannot open '/dev/tty': No such device or address`, exit 2) before pytest. The previous schedule run is number 50 (2026-12-28 10:56:13 UTC, head `1f60028`). Number 51 is the newest schedule run. This read is 2026-12-29 15:36 UTC. The 2026-12-28 03:00 UTC slot had been reached at this read. No schedule run was created at 2026-12-28 03:00 UTC. Number 50 was created at 2026-12-28 10:56:13 UTC. The 2026-12-29 03:00 UTC slot had been reached at this read. No schedule run was created at 2026-12-29 03:00 UTC. Number 51 was created at 2026-12-29 10:31:21 UTC. |
| **`.github/workflows/deploy-dev.yml`** | ✅ on `origin/main` | push to `main` → build image (`ghcr.io/<repo>/bdx-intelligence:dev` + `:sha-<sha>`), push to GHCR, SSH to DEV host, `docker compose pull`, run migrations, recreate `collector` + `api`, smoke test `/health/live` + `bdx-collect diagnose`. Aborts if the DEV host `.env` has the dry-run guard turned off. Last green run remains 2026-11-21 for `#190` (run 44880160990, updated 07:27:01 UTC). The current DORA snapshot lists 0 deploys in its 30-day window. |
| **`.github/workflows/deploy-prod.yml`** | ✅ written | `workflow_dispatch` only; `prod` environment with required reviewers; extra inputs `run_migrations` and `confirm_sl_write` (must be `true`); pulls chosen `image_tag`, optional migrations, recreate services, smoke `/health/live` |
| **`.github/workflows/ci-triage.yml`** | ✅ written | `workflow_run` on failed CI → `scripts/ci_triage.py` fetches failed job logs, runs a Cursor cloud agent (`composer-2.5`) to produce a root-cause comment, posts it on the PR. Opt-in via `CURSOR_API_KEY` secret (no-op + green without it) |
| **`.github/workflows/pr-review.yml`** | 🟡 file does not load | Intended path: on PR open/sync/reopen → `scripts/pr_review.py` posts one advisory comment. The "Fetch PR diff" step contains two `env` blocks, so GitHub rejects the workflow file before any job starts. Latest failure on the current sync branch: run 52542613567 (number 1331, head `f851129`, zero jobs, event push, created and updated 2026-12-29 14:34:43 UTC). The previous sync-branch failure is run 1330 (52532456054, head `cf5916c`, zero jobs). pr-review 1307 on PR #234 (head `b091a94`) also failed with zero jobs. An earlier failure exists on PR #226 (run 50816088177, pr-review number 1137, head `5736d00`, zero jobs). |
| **`.github/workflows/auto-merge.yml`** | ✅ written | PR labeled `trivial` + only test/doc files + no protected paths (`sap_sl/`, `db/`, `alembic/`, `Dockerfile`, `docker-compose.yml`, `.env.example`, `pyproject.toml`) → `gh pr merge --squash --auto --delete-branch` |
| **`.github/workflows/dora.yml`** | ✅ on `origin/main` | weekly Mon 06:00 UTC → `scripts/dora_metrics.py` computes deploy frequency, cycle time, MTTR, change-failure rate, CI flakiness from GitHub data, commits `docs/dora-metrics.md`. Latest snapshot on `main`: `e913cd2` (2026-12-28 15:13 UTC). Latest workflow run is number 8 (52323330125, 2026-12-28 15:13 UTC, head `1f60028`). The 2026-12-28 06:00 UTC slot had been reached. No schedule run was created at 2026-12-28 06:00 UTC. Number 8 was created at 15:13 UTC. |
| **Quality-gate agents** (`src/bdx/agents/`) | ✅ on `origin/main` | `base.py` (Severity/Status/Finding/CheckResult), `docs.py` (DocumentationAgent: README, required docs, status freshness ≤90 d, module + public-symbol docstrings, API routes vs `ARCHITECTURE.md`, env vars vs `ARCHITECTURE.md`), `tests.py` (TestAgent: shells out to pytest, parses JUnit XML + coverage.json, gates ≥80 % overall / ≥50 % per module / ≤10 % skipped), `quality.py` (QualityAgent: ruff JSON, mypy, smell scan — TODO without owner, `print()` in prod, empty `except:`), `runner.py` (AgentRunner + RunnerReport, JSON serialisable, exit 0/1/2). Pure static — no DB/SAP import |
| **CLI `bdx-collect check`** | ✅ written | `check` (all agents), `check-docs`, `check-tests`, `check-quality`; each accepts `--json <path>` for a CI artifact; exit code 0 passed / 1 warned / 2 failed |
| **Integration tests** (`tests/integration/`) | ✅ written | `test_sap_read.py` (open-order count 700–1500, incremental <10 s, write guard raises `PermissionError`), `test_sl_contract.py` (SL login + release/close/cancel/report-production DRY_RUN audited to `sl_operations`), `conftest.py` skips the whole suite unless `SAP_DB_*`, `SL_*`, `POSTGRES_DSN` are set |
| **HOTL Cursor prompts** (`.cursor/prompts/`) | ✅ written | `from-notion-spec.mdc` (Notion spec → tasks → implement → PR → update Notion), `triage-issue.mdc` (label + branch + first task), `feature.mdc`, `bugfix.mdc`, `refactor.mdc`, `testgen.mdc` |
| **`AGENTS.md` + `.cursor/rules/bdx-conventions.mdc`** | ✅ written | canonical agent guide: SAP safety hard rules, architecture invariants, event naming, mandatory test pattern, code style, HOTL workflow, "never" list |
| **Helper scripts** (`scripts/`) | ✅ written | `ci_triage.py`, `pr_review.py`, `create_pr.py` (diff-based PR body via Cursor SDK), `dora_metrics.py` |
| **`pyproject.toml` / `docker-compose.yml` tweaks** | ✅ on `origin/main` | ruff/format-driven edits and dev extras are committed |
| **PROD migration guard** (`alembic/env.py`) | ✅ written | refuses to migrate against PROD DSN (`SAP_MODE=prod` + `POSTGRES_DSN_PROD`) unless `ALEMBIC_ALLOW_PROD=1`; `deploy-prod.yml` sets it only when the human checks the `run_migrations` approval input |

### Sprint 004 — status & open items

* The Sprint 004 tree is on `origin/main` (`e913cd2`). The Sprint 004 files are committed on that tree. This run continues `sync/status-20261229` and reads the docs from `origin/sync/status-20261229` first. `origin/sync/status-20261229` is `f851129` (PR #235, 16 ahead and 0 behind, CLEAN). `origin/sync/status-20261228` is `067a6e4` (PR #233, 25 ahead and 0 behind, CLEAN). `origin/sync/status-20261227` is `25c9449` (PR #232, 24 ahead and 1 behind, CLEAN). `origin/sync/status-20261226` is `c6439dd` (PR #231, 24 ahead and 1 behind, CLEAN). `origin/sync/status-20261225` is `c240070` (PR #230, 24 ahead and 1 behind, CLEAN). `origin/sync/status-20261224` is `684362e` (PR #229, 24 ahead and 1 behind, CLEAN). `origin/sync/status-20261223` is `e5d6833` (PR #228, 24 ahead and 1 behind, CLEAN). `origin/sync/status-20261222` is `7517908` (PR #227, 24 ahead and 1 behind, CLEAN). `origin/sync/status-20261221` is `22db06f` (PR #225, 25 ahead and 1 behind, CLEAN). PR #235 for `sync/status-20261229` is open, not a draft, mergeable, and CLEAN at head `f851129` (16 ahead and 0 behind). PR #233 for `sync/status-20261228` is open, not a draft, mergeable, and CLEAN at head `067a6e4` (25 ahead and 0 behind). PR #234 on `cursor/sync-agent-verwendung-dc55` is open and CLEAN at head `b091a94`. `origin/sync/status-20261220` is `0034461` (PR #224, 24 ahead and 2 behind, CLEAN). `origin/sync/status-20261219` is `fe54aaf` (PR #223, 24 ahead and 2 behind, CLEAN). `origin/sync/status-20261218` is `9d9a103` (PR #222, 24 ahead and 2 behind, CLEAN). `origin/sync/status-20261217` is `daa16ed` (PR #221, 24 ahead and 2 behind, CLEAN). PR #226 on `cursor/sync-agent-integration-f8b3` stays open and CLEAN. The newest product commit remains `71e8726` (#190).
* Ruleset list length is 0. The `main` branch object reports `protected` false, `protection.enabled` false, and required-status-check enforcement `off` with empty contexts and checks. The branch-protection endpoint returned HTTP 403. The `prod` environment has no protection rules. Repo secrets for triage, deploy, and nightly integration remain an operator step.
* Nightly integration last ran on `e913cd2` (run 51, 2026-12-29 10:31 UTC) and fails while installing ODBC Driver 18, before pytest. The cron is `0 3 * * *` UTC. The previous schedule run is number 50 (2026-12-28 10:56 UTC, head `1f60028`). Number 51 is the newest schedule run. The 2026-12-28 03:00 UTC slot had been reached at this read. No schedule run was created at 2026-12-28 03:00 UTC. Number 50 was created at 2026-12-28 10:56 UTC. The 2026-12-29 03:00 UTC slot had been reached at this read. No schedule run was created at 2026-12-29 03:00 UTC. Number 51 was created at 2026-12-29 10:31 UTC. Lint Cleanup run 8 (2026-12-27 10:56 UTC) pushed `chore/ruff-cleanup-20261227` (`0c14ace`) and failed to open a pull request because GitHub Actions is not permitted to create pull requests. The previous lint cleanup run 7 pushed `chore/ruff-cleanup-20261220` (`4c25413`) and also failed to open a pull request. The 2026-12-27 04:00 UTC slot had been reached at this read. No schedule run was created at 2026-12-27 04:00 UTC. Number 8 was created at 2026-12-27 10:56 UTC. This read is 2026-12-29 15:36 UTC. See the git snapshot for the run ids. DORA run 8 (2026-12-28 15:13 UTC) succeeded and committed `e913cd2`. The 2026-12-28 06:00 UTC DORA slot had been reached. No schedule run was created at that slot. Number 8 was created at 15:13 UTC. This reconcile leaves the workflows unchanged.
* Docs CI on `sync/status-20261229` head `f851129` is run 1324 (52542622725) and succeeded. Pytest: 183 passed, 8 deselected, 1 warning in 7.17 s, coverage 73.30 % (6 093 statements, 1 627 missed). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. The previous docs CI on `cf5916c` is run 1323 and succeeded (183 passed, 8 deselected, 1 warning in 6.41 s, coverage 73.30 %). The earlier docs CI on `8bd8eea` is run 1322 and succeeded (183 passed, 8 deselected, 1 warning in 5.80 s, coverage 73.30 %). The earlier docs CI on `0fc54dc` is run 1321 and succeeded (183 passed, 8 deselected, 1 warning in 4.17 s, coverage 73.30 %). The earlier docs CI on `1fa7acb` is run 1320 and succeeded (183 passed, 8 deselected, 1 warning in 5.36 s, coverage 73.30 %). The earlier docs CI on `2a9deb3` is run 1319 and succeeded (183 passed, 8 deselected, 1 warning in 6.71 s, coverage 73.30 %). The earlier docs CI on `56c482b` is run 1318 and succeeded (183 passed, 8 deselected, 1 warning in 4.91 s, coverage 73.30 %). The earlier docs CI on `872e30f` is run 1317 and succeeded (183 passed, 8 deselected, 1 warning in 5.31 s, coverage 73.30 %). The earlier docs CI on `2b02a2b` is run 1316 and succeeded (183 passed, 8 deselected, 1 warning in 5.20 s, coverage 73.30 %). The earlier docs CI on `b337597` is run 1315 and succeeded (183 passed, 8 deselected, 1 warning in 5.18 s, coverage 73.30 %). The earlier docs CI on `acd00f6` is run 1314 and succeeded (183 passed, 8 deselected, 1 warning in 6.58 s, coverage 73.30 %). The earlier docs CI on `71eac08` is run 1313 and succeeded (183 passed, 8 deselected, 1 warning in 5.66 s, coverage 73.30 %). The earlier docs CI on `4784015` is run 1312 and succeeded (183 passed, 8 deselected, 1 warning in 5.25 s, coverage 73.30 %). The earlier docs CI on `75c76d6` is run 1311 and succeeded (183 passed, 8 deselected, 1 warning in 5.90 s, coverage 73.30 %). The earlier docs CI on `13b2a2d` is run 1310 and failed (2 failed, 181 passed, 8 deselected, 1 warning in 5.37 s, coverage 73.05 %). `tests/test_diagnosis.py::test_lateness_scrap_when_no_material_context` and `tests/test_diagnosis.py::test_lateness_waiting_idle` failed with `AttributeError: 'NoneType' object has no attribute 'cause'`. The earlier docs CI on `a25f0a2` is run 1309 and succeeded (183 passed, 8 deselected, 1 warning in 4.58 s, coverage 73.30 %). The earlier docs CI on `573fdfe` is run 1285 and failed with the same two diagnosis tests. Docker smoke built the image and the Verify entrypoint step printed `import ok`. Auto-merge workflow run 1301 (database 52542622606) on `f851129` succeeded and logged `No 'trivial' label — skipping auto-merge.` `pr-review.yml` stays unloaded (run 1331, head `f851129`, zero jobs) while the "Fetch PR diff" step has two `env` blocks. This reconcile leaves that workflow and the product code unchanged. The CI of the commit this run adds is absent from this text.

## Operational status (DEV, verified 2026-11-07)

| Check | Result |
|---|---|
| Service Layer login DEV / PROD | ✅ `DEV_SBO_LEISINGER`, `SBO_LEISINGER` – read calls OK (`SL_TIMEOUT_MS=120000` for cold start) |
| MSSQL read channel | ✅ Windows integrated auth (`SAP_DB_TRUSTED_CONNECTION=yes`, ODBC Driver 17); SQL login `bdx_readonly` does not exist yet on LDSAP |
| PostgreSQL event store | ✅ container `bdx-intelligence-postgres` on Docker host 192.168.82.33:5437, schema **002** applied |
| `bdx-collect diagnose` | ✅ PG, SAP (871 open orders), XMSK (10 machines), SCADA API; MQTT disabled |
| `bdx-collect collect --once` (incremental) | ✅ 871 orders / **2.2 s**, 0 events on unchanged data (idempotent) |
| `bdx-collect machines --live` | ✅ 10 machines → `machine_state`, 12 events (10× ONLINE, 2× ORDER_STARTED) |
| **PROD read probe** (FA 38574) | ✅ `SBO_LEISINGER`: Status R, Item 10886, 243 planned / 243 completed — matches Integrex i500S feed exactly. DEV lags PROD (FA 38560/38561 are R in PROD, P in DEV) |
| **SAP write-back DRY_RUN** (DEV) | ✅ `release 38559` and `report-production 38559 -q 5 -w W01` → both blocked by DRY_RUN, audited in `sl_operations` |
| API + `/dashboard` on :8085 | ✅ all endpoints return data; dashboard renders machines, orders, runs, BDE |

### Findings from the first real machine cycle

* **DEV database lags production**: machine *Integrex i500S* runs SAP order **38574**, but `DEV_SBO_LEISINGER` ends at DocNum 38561. The SAP link therefore shows no match on DEV – it will resolve as soon as the collector runs against PROD (`SAP_MODE=prod`, `SAP_DB_NAME=SBO_LEISINGER`).
* XMSK `Order` is not always a DocNum: *QT350MY* reports `10886/NEU` (free text = item + variant). Such references are kept raw (`order_ref`) and not linked.
* `MDE='0'` machines (*SQT250 MSY*) have no data acquisition → state `unknown`.

## Data use (2026-11-21)

R001–R004 and R006 are on `origin/main` (#188, #190). They are not waiting on a feature branch.

- Health/Diagnose: Alembic-Revision + Warnung `SAP_MODE=prod` ohne `POSTGRES_DSN_PROD`
- `RecordingPublisher` + Publisher-Exports; Diagnose nutzt MQTT/Kafka
- Quoter Deep-Link (API + Promise-UI); `QUOTER_UI_URL` in `.env.example`
- Analytics: stabiler Kalender-Test; CLI `bdx-collect seed-shift-calendar`
- SAP-Login-Reset: `scripts/Fix-DevSapAccess.ps1` und `scripts/fix-dev-sap-access.sh` (R006)
- Offen host-seitig: R005 (Schema `008`, Q2P-Grants, Quoter ENABLED), Broker (G7), PROD-PG (G8)

## Open items / next steps

| Item | Notes |
|---|---|
| **R005 DEV host enablement** | `alembic upgrade head` → `008`; run `docs/sql/grant_q2p_readonly.sql`; set `QUOTER_ENABLED=true` + `QUOTER_BASE_URL`; optional `bdx-collect seed-shift-calendar` |
| **Sprint 004 ops** | Tree is on `origin/main` (`e913cd2`). Remaining: `main` protection is off (rulesets 0, required checks not enforced), `prod` reviewers (none configured), nightly ODBC install, `pr-review.yml` duplicate `env`, lint-cleanup PR creation (run 8 pushed `chore/ruff-cleanup-20261227`, no pull request). Latest docs pytest run 1324 on `f851129` succeeded (183 passed, 8 deselected, 1 warning in 7.17 s, coverage 73.30 %). Run 1323 on `cf5916c` succeeded. Run 1322 on `8bd8eea` succeeded. Run 1321 on `0fc54dc` succeeded. Run 1320 on `1fa7acb` succeeded. Run 1319 on `2a9deb3` succeeded. Run 1318 on `56c482b` succeeded. Run 1317 on `872e30f` succeeded. Run 1316 on `2b02a2b` succeeded. Run 1315 on `b337597` succeeded. Run 1314 on `acd00f6` succeeded. Run 1313 on `71eac08` succeeded. Run 1312 on `4784015` succeeded. Run 1311 on `75c76d6` succeeded. Run 1310 on `13b2a2d` failed. Run 1309 on `a25f0a2` succeeded. Run 1285 on `573fdfe` failed. Nightly run 51 on `e913cd2` failed in the ODBC install. The 2026-12-28 03:00 UTC slot had been reached; no schedule run was created at that slot. Number 50 was created at 2026-12-28 10:56 UTC. The 2026-12-29 03:00 UTC slot had been reached at this read; no schedule run was created at that slot. Number 51 was created at 2026-12-29 10:31 UTC. The 2026-12-27 04:00 UTC lint-cleanup slot had been reached; no schedule run was created at that slot. Number 8 was created at 2026-12-27 10:56 UTC. DORA run 8 succeeded at 2026-12-28 15:13 UTC and committed `e913cd2`. The 2026-12-28 06:00 UTC DORA slot had been reached. No schedule run was created at that slot. |
| **Configure repo secrets + environments** | `CURSOR_API_KEY`, `DEV_SSH_*`, `PROD_SSH_*`, `SAP_DB_*`, `SL_*`, `POSTGRES_DSN`; `prod` env with required reviewers; branch protection requiring `ci.yml` |
| SQL login `bdx_readonly` on LDSAP | Reset/collect via `scripts/Fix-DevSapAccess.ps1` (Windows admin + Docker context `remote-prod`). Template: `docs/sql/reset_bdx_readonly.sql` (no password in git). Host-only collect: `scripts/fix-dev-sap-access.sh`. |
| Deploy on 192.168.82.33 | Last green Deploy to DEV remains 2026-11-21 for `#190` (run 44880160990, updated 07:27:01 UTC). The current DORA snapshot (generated 2026-12-28 15:13 UTC) lists 0 deploys in its 30-day window. `.runtime/last-deploy-sha` on `main` is `6ccc036` and lags Actions. R005 is still open on the host. |
| MQTT / Kafka broker | set `MQTT_ENABLED=true`+`MQTT_HOST` or `KAFKA_ENABLED=true`+`KAFKA_BOOTSTRAP_SERVERS`; `pip install -e .[mqtt]` / `.[kafka]` |
| Run collector against PROD | read-only; but **needs a separate PG database** (or mode-prefixed `source_key`) to avoid mixing DEV/PROD data in `order_state`. Currently only single-order probes done |
| SAP write-back real use | Real Service Layer writes stay off until an operator turns the dry-run guard off in the host `.env`. `.env.example` on `main` turns that guard off (line 24). This reconcile does not change that file. Operations: release/close/cancel/report-production. |
| Multi-company SAP, SSO/SCIM | TBD |
| Machine `User`/operator and `LastProdEnd` are empty in the feed | needs MDE-side configuration |

## Known Limitations

1. **Custom SAP fields** (`U_Type`, `U_Priority`, `U_BDX_Machine`) do **not** exist in the Leisinger company databases. `queries.py` selects `NULL` placeholders; `u_type`/`u_priority` stay `None`. OWOR has other UDFs (`U_C_BDEInterface`, `U_Start`, `U_Ende`, work-step flags) that may be useful later.
2. **Net delta between cycles**: if two changes happen within one polling interval only the net delta is visible (events are derived from state diffs, not from SAP change logs).
3. **Incremental window**: orders that are closed *and* whose `UpdateDate` is older than the lookback window are only caught because BDX re-reads its known open orders by DocEntry. Orders unknown to BDX (created before the first full load and never open since) are not re-read – run `collect --once --full` after long outages or set `FULL_RELOAD_EVERY_CYCLES`.
4. **BDE is derived, not reported**: there is no BDE terminal system; records are reconstructed from SCADA telemetry (`BDE_GAP_SECONDS` splits segments). Scrap quantities are therefore always 0.
5. **API authentication** is an optional shared key only; do not expose the API outside the LAN without a gateway/mTLS.
6. **Legacy history**: the Sprint 001 migration seeded `order_state` with fingerprint `''`, so the first incremental cycle after upgrading rewrites one history row per open order (observed: 871, 30 s one-off).

## Repository Layout

```
bdx-intelligence/
├── src/bdx/
│   ├── config.py          # Env-var configuration (SAP, PG, collector, machine, BDE, MQTT, app)
│   ├── db/                # SAP/PG engines + parameterised OWOR/OITM queries
│   ├── models/            # Pydantic WorkOrder + ORM (order_state, order_snapshots, snapshot_runs,
│   │                      #   machine_state, domain_events, sl_operations)
│   ├── collector/         # polling (SAP, full/incremental), snapshots (state upsert),
│   │                      #   change_detector (order events), machines (machine events)
│   ├── adapters/          # machine.py (XMSK), bde.py (SCADA telemetry)
│   ├── publish/           # EventPublisher, NullPublisher, MqttPublisher, KafkaPublisher
│   ├── sap_sl/            # Service Layer client + Dev/Prod mode + operations (audited)
│   ├── agents/            # Sprint 004: quality-gate agents (docs, tests, quality, runner)
│   ├── api/               # FastAPI app, routes, static/dashboard.html
│   └── cli/               # bdx-collect (incl. check / check-docs / check-tests / check-quality)
├── alembic/               # migrations 001–008
├── tests/                 # unit tests on SQLite; tests/integration/ skipped without DEV creds
├── scripts/               # ci_triage.py, pr_review.py, create_pr.py, dora_metrics.py,
│                          #   Fix-DevSapAccess.ps1, fix-dev-sap-access.sh
├── Dockerfile, docker-compose.yml
├── AGENTS.md              # canonical agent guide (SAP safety, invariants, workflow)
└── docs/                  # ARCHITECTURE, SAP_MAPPING, PROJECT_STATUS, PROJECT_GOALS, REQUIREMENTS (+ dora-metrics.md weekly)
```

Repo-root (sibling of `bdx-intelligence/`):

```
├── .github/workflows/     # ci, integration, deploy-dev, deploy-prod, ci-triage,
│                          #   pr-review, auto-merge, dora, lint-cleanup
└── .cursor/
    ├── prompts/           # from-notion-spec, triage-issue, feature, bugfix, refactor, testgen, sync-coordinator
    ├── rules/             # bdx-conventions.mdc, dev-sync.mdc (alwaysApply)
    └── skills/dev-sync/   # sync coordinator procedure
```
