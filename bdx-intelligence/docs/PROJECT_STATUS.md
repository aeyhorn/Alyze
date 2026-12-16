# BDX Intelligence – Project Status

> **Zuletzt aktualisiert:** 2026-12-16 06:38 (UTC+1)
> _Diese Zeile muss bei jeder Bearbeitung dieses Dokuments auf das aktuelle Datum + Uhrzeit gesetzt werden (siehe `AGENTS.md`, Abschnitt „Dokumentation“)._

| Sprint | Scope | Status |
|---|---|---|
| 001 | SAP read-only collector, event store, REST/CLI | ✅ complete (operational on DEV) |
| 002 | BDE adapter, machine adapter, incremental reading | ✅ complete (operational on DEV) |
| 003 | Event publishing (MQTT/Kafka), dashboard UI, SAP write-back | ✅ complete (MQTT/Kafka built, no broker yet; write-back DRY_RUN-verified) |
| 004 | CI/CD pipeline, quality-gate agents, integration tests, HOTL prompts | 🟡 on `origin/main` — branch protection, `prod` reviewers, nightly ODBC install, and `pr-review.yml` still open. Latest docs CI on `debcb0d` passed (run 1000, 183 passed in 6.06 s, 73.30 %). Run 999 on `1432dd6` passed (183 passed in 6.93 s, 73.30 %). Run 998 on `a0368f9` passed (183 passed in 5.49 s, 73.30 %). Run 997 on `0f06bcd` passed (183 passed in 4.09 s, 73.30 %). Run 996 on `075a4dc` failed (2 failed and 181 passed in 6.39 s, 73.05 %): `test_lateness_scrap_when_no_material_context` and `test_lateness_waiting_idle`. Run 995 on `abaa451` was green (183 passed in 5.84 s, 73.30 %). Nightly 37 on `b428b07` fails in the ODBC Driver 18 install. The 2026-12-16 03:00 UTC slot still has no run as of 05:38 UTC. PR #220 is open and CLEAN |
| 005 | Quote-to-Promise cockpit (parallel inquiry evaluation) | ✅ merged – needs migration + Q2P SAP grants + optional Quoter on DEV |
| Promise | Promise Platform (Offer/Gaps/Agents/Portal) | ✅ merged (#41) – deploy migrations `007`+`008`; vision: `docs/VISION_PROMISE_PLATFORM.md` |
| Vorgang | Auftragsfenster, Belegung, gemeldeter Arbeitsgang | ✅ merged (#67) |
| TBD | Multi-company SAP, SSO/SCIM, container deployment | ⬜ open (SQL login script ready) |

Test suite: unit tests on SQLite in-memory + optional integration against DEV SAP/SL. Integration suite skips cleanly when DEV creds are absent. CI coverage gate is 68 % (`ci.yml`).

## Git snapshot (reconciled 2026-12-16)

`origin/main` is `b428b07` (full `b428b072da3f0e866b6578ef74959a1669b61756`, 2026-12-15 00:00:22 UTC, `docs(dora): weekly metrics snapshot`). Parent is `9a742dd`. The only file change from that parent is `bdx-intelligence/docs/dora-metrics.md` (11 insertions, 27 deletions). The file header says the window is the last 30 days since 2026-11-14, generated 2026-12-14 23:59 UTC. The newest product commit is still `71e8726` (#190, 2026-11-21). `b428b07` has one workflow run, nightly 49666331286. The 2026-12-16 03:00 UTC schedule slot still has no run as of 05:38 UTC. Queued, waiting, pending, requested, and in_progress lists were empty. This session started on `cursor/bc-29e6d56b-8e2a-4c8e-a81a-aa64e16c8e6a-9ed3` at `b428b07` with a clean tree, equal to `origin/main`. Paris date is 2026-12-16, so this run continues `sync/status-20261216` and does not push the cursor branch. `origin/sync/status-20261216` is `debcb0d` (full `debcb0ddc2cb60263c67d2abef99264b9a87ab15`, 2026-12-16 04:33:49 UTC), 6 ahead and 0 behind `origin/main`. At this read PR #220 is open, not a draft. GitHub reports base `b428b07`, head `debcb0d`, mergeable, CLEAN, 6 commits, 50 additions, 45 deletions, 2 files. Search `head:sync/status-20261216` returned only PR #220. Docs CI 49719256298 (number 1000, pull_request, created 2026-12-16 04:33:55 UTC, updated 04:34:55 UTC) succeeded. Pytest job 153158526163: 183 passed, 8 deselected, 1 warning in 6.06 s. TOTAL 73 % (6 093 statements, 1 627 missed). Log line: "Required test coverage of 68% reached. Total coverage: 73.30%." Docker smoke job 153158526540 succeeded. Ruff job 153158526511 and mypy job 153158526640 stayed advisory success. Auto-merge 49719256290 succeeded (number 977, job 153158524884, created 2026-12-16 04:33:55 UTC, updated 04:34:03 UTC). Log line: "No 'trivial' label — skipping auto-merge." pr-review 49719249467 failed (number 1007, head `debcb0d`, zero jobs, event push, created and updated 2026-12-16 04:33:52 UTC). No product file changed between `1432dd6` and `debcb0d`. The previous docs CI on this branch, 49711803210 (number 999, pull_request, created 2026-12-16 03:39:21 UTC, updated 03:40:10 UTC) succeeded. Pytest job 153133892342: 183 passed, 8 deselected, 1 warning in 6.93 s. TOTAL 73 % (6 093 statements, 1 627 missed). Log line: "Required test coverage of 68% reached. Total coverage: 73.30%." Docker smoke job 153133891824 succeeded. Ruff job 153133892099 and mypy job 153133892196 stayed advisory success. Auto-merge 49711803140 succeeded (number 976, job 153133891273, created 2026-12-16 03:39:21 UTC, updated 03:39:30 UTC). Log line: "No 'trivial' label — skipping auto-merge." pr-review 49711797625 failed (number 1006, head `1432dd6`, zero jobs, event push, created and updated 2026-12-16 03:39:18 UTC). No product file changed between `a0368f9` and `1432dd6`. The previous docs CI on this branch, 49702921099 (number 998, pull_request, created 2026-12-16 02:35:57 UTC, updated 02:36:52 UTC) succeeded. Pytest job 153104399158: 183 passed, 8 deselected, 1 warning in 5.49 s. TOTAL 73 % (6 093 statements, 1 627 missed). Log line: "Required test coverage of 68% reached. Total coverage: 73.30%." Docker smoke job 153104399263 succeeded. Ruff job 153104399130 and mypy job 153104398656 stayed advisory success. Auto-merge 49702920997 succeeded (number 975, job 153104398163, created 2026-12-16 02:35:57 UTC, updated 02:36:04 UTC). Log line: "No 'trivial' label — skipping auto-merge." pr-review 49702909464 failed (number 1005, head `a0368f9`, zero jobs, event push, created and updated 2026-12-16 02:35:52 UTC). No product file changed between `0f06bcd` and `a0368f9`. The previous docs CI on this branch, 49694246457 (number 997, pull_request, created 2026-12-16 01:36:39 UTC, updated 01:37:31 UTC) succeeded. Pytest job 153075381819: 183 passed, 8 deselected, 1 warning in 4.09 s. TOTAL 73 % (6 093 statements, 1 627 missed). Log line: "Required test coverage of 68% reached. Total coverage: 73.30%." Docker smoke job 153075381424 succeeded. Ruff job 153075381875 and mypy job 153075381716 stayed advisory success. Auto-merge 49694246278 succeeded (number 974, job 153075380810, created 2026-12-16 01:36:38 UTC, updated 01:36:49 UTC). Log line: "No 'trivial' label — skipping auto-merge." pr-review 49694236553 failed (number 1004, head `0f06bcd`, zero jobs, event push, created and updated 2026-12-16 01:36:34 UTC). No product file changed between `075a4dc` and `0f06bcd`. The previous docs CI on this branch, 49685042775 (number 996, pull_request, created 2026-12-16 00:36:51 UTC, updated 00:37:43 UTC) failed. Pytest job 153044060869: 2 failed, 181 passed, 8 deselected, 1 warning in 6.39 s. Failures: `tests/test_diagnosis.py::test_lateness_scrap_when_no_material_context` and `tests/test_diagnosis.py::test_lateness_waiting_idle` (`AttributeError: 'NoneType' object has no attribute 'cause'`). TOTAL 73 % (6 093 statements, 1 642 missed). Log line: "Required test coverage of 68% reached. Total coverage: 73.05%." Docker smoke job 153044061369 succeeded. Ruff job 153044061409 and mypy job 153044061307 stayed advisory success. Auto-merge 49685042623 succeeded (number 973, job 153044061211, created 2026-12-16 00:36:50 UTC, updated 00:37:06 UTC). Log line: "No 'trivial' label — skipping auto-merge." pr-review 49685032090 failed (number 1003, head `075a4dc`, zero jobs, event push, created and updated 2026-12-16 00:36:46 UTC). No product file changed between `abaa451` and `075a4dc`. The previous docs CI on this branch, 49675789490 (number 995, pull_request, created 2026-12-15 23:38:49 UTC, updated 23:39:47 UTC) succeeded. Pytest job 153011699881: 183 passed, 8 deselected, 1 warning in 5.84 s. TOTAL 73 % (6 093 statements, 1 627 missed). Log line: "Required test coverage of 68% reached. Total coverage: 73.30%." Docker smoke job 153011700137 succeeded. Ruff job 153011699148 and mypy job 153011699836 stayed advisory success. Auto-merge 49675789439 succeeded (number 972, job 153011697818, created 2026-12-15 23:38:49 UTC, updated 23:38:56 UTC). Log line: "No 'trivial' label — skipping auto-merge." pr-review 49675771068 failed (number 1002, head `abaa451`, zero jobs, event push, created and updated 2026-12-15 23:38:42 UTC). `origin/main` is already merged into `sync/status-20261215` (`e8e31ba`, full `e8e31ba21b8d17049c79f8e23426df13b50df88c`). No product pull request is open. 206 open pull requests (69 drafts) and 0 open issues. Title split: 198 `docs: reconcile project status and goals`, 5 `docs: reconcile project status, goals and requirements`, plus one each of `docs: Projektstatus, Ziele und Anforderungen an main abgleichen`, `docs: reconcile project status, goals and requirements with main`, and `docs: update PROJECT_STATUS.md – Sprint 004 complete`. The highest number at this read is #220. This run does not open a second pull request and does not merge #220. The CI of the commit this run adds is not in this text.

At this read, `origin/sync/status-20261215` is `d9727d1` (full `d9727d15af14a1ce70e75bc1b27b3027ac04af58`, 2026-12-15 22:34:36 UTC), 25 ahead and 0 behind `origin/main`. Search `head:sync/status-20261215` returned only PR #218. It is open, not a draft. GitHub reports base `b428b07`, head `d9727d1`, mergeable, CLEAN, 25 commits, 50 additions, 45 deletions, 2 files. Docs CI 49664612022 (number 994, pull_request, created 2026-12-15 22:34:45 UTC, updated 22:35:38 UTC) succeeded. Pytest job 152972165368: 183 passed, 8 deselected, 1 warning in 5.17 s. TOTAL 73 % (6 093 statements, 1 627 missed). Log line: "Required test coverage of 68% reached. Total coverage: 73.30%." Docker smoke job 152972165343 succeeded. Ruff job 152972165014 and mypy job 152972165362 stayed advisory success. Auto-merge 49664611991 succeeded (number 971, job 152972164489, created 2026-12-15 22:34:45 UTC, updated 22:34:58 UTC). Log line: "No 'trivial' label — skipping auto-merge." pr-review 49664601680 failed (number 1001, head `d9727d1`, zero jobs, event push, created and updated 2026-12-15 22:34:42 UTC). The previous docs CI 49653791446 (number 993, pull_request, created 2026-12-15 21:38:31 UTC, updated 21:39:26 UTC) succeeded. Pytest job 152933468570: 183 passed, 8 deselected, 1 warning in 5.42 s. TOTAL 73 % (6 093 statements, 1 627 missed). Log line: "Required test coverage of 68% reached. Total coverage: 73.30%." Docker smoke job 152933468503 succeeded. Ruff job 152933468482 and mypy job 152933468079 stayed advisory success. Auto-merge 49653791409 succeeded (number 970, job 152933467531, created 2026-12-15 21:38:31 UTC, updated 21:38:39 UTC). Log line: "No 'trivial' label — skipping auto-merge." pr-review 49653775134 failed (number 1000, head `dbf62a5`, zero jobs, event push, created and updated 2026-12-15 21:38:26 UTC). The previous docs CI on this branch, 49641444228 (number 992, head `b197953`), also succeeded: 183 passed, 8 deselected, 1 warning in 6.39 s, coverage 73.30 %. The docs CI before that, 49628854697 (number 991, head `a7d6094`), also succeeded: 183 passed, 8 deselected, 1 warning in 7.31 s, coverage 73.30 %. The docs CI before that, 49617323599 (number 990, head `86858c4`), also succeeded: 183 passed, 8 deselected, 1 warning in 7.29 s, coverage 73.30 %. Docs CI 49604503232 (number 989, head `2486f7d`), also succeeded: 183 passed, 8 deselected, 1 warning in 5.27 s, coverage 73.30 %. Docs CI 49591162433 (number 988, head `2447ee6`) also succeeded: 183 passed, 8 deselected, 1 warning in 7.17 s, coverage 73.30 %. Docs CI 49578095838 (number 987, head `46fa05b`) also succeeded: 183 passed, 8 deselected, 1 warning in 5.65 s, coverage 73.30 %. Docs CI 49565545013 (number 986, head `05420e9`) also succeeded: 183 passed, 8 deselected, 1 warning in 4.49 s, coverage 73.30 %. Docs CI 49430665275 (number 972, head `6ec4b66`, created 2026-12-15 00:36:53 UTC, updated 00:37:38 UTC) failed in pytest job 152154657145: 2 failed, 181 passed, 8 deselected, 1 warning in 5.14 s. Failures: `tests/test_diagnosis.py::test_lateness_scrap_when_no_material_context` and `tests/test_diagnosis.py::test_lateness_waiting_idle` (`AttributeError: 'NoneType' object has no attribute 'cause'`). TOTAL 73 % (6 093 statements, 1 642 missed). Log line: "Required test coverage of 68% reached. Total coverage: 73.05%." No product file changed between `6ec4b66` and `d9727d1`. This run does not push to `sync/status-20261215` and leaves PR #218 open.

PR #219 on `cursor/sync-agent-usage-08c7` is open, not a draft, head `cc428f1` (full `cc428f1c87cf115c1d08d178b6da4fedbc724a3b`, parent `b428b07`, 2026-12-15 00:04:25 UTC), 1 ahead and 0 behind `origin/main`. Its diff against `origin/main` is the two status documents (45 insertions, 39 deletions). Docs CI 49425596891 (number 971, pull_request, created 2026-12-15 00:04:38 UTC, updated 00:05:33 UTC) failed in pytest job 152137019408: 2 failed, 181 passed, 8 deselected, 1 warning in 6.37 s. Failures: `tests/test_diagnosis.py::test_lateness_scrap_when_no_material_context` and `tests/test_diagnosis.py::test_lateness_waiting_idle` (`AttributeError: 'NoneType' object has no attribute 'cause'`). TOTAL 73 % (6 093 statements, 1 642 missed). Log line: "Required test coverage of 68% reached. Total coverage: 73.05%." Docker smoke, ruff, and mypy on that run succeeded. Auto-merge 49425596691 succeeded (number 948, created 2026-12-15 00:04:38 UTC, updated 00:04:47 UTC). pr-review 49425576528 failed (number 978, head `cc428f1`, zero jobs, event push, created and updated 2026-12-15 00:04:31 UTC). This read still reports #219 mergeable and UNSTABLE. The pytest check on `cc428f1` is still failure. This run does not push to that branch and does not merge #219.

`origin/sync/status-20261214` stays `0228e80` (full `0228e802da2af8eba954cc4314ead2fa17d545bc`), 24 ahead and 1 behind `origin/main`. PR #217 is open, not a draft, mergeable, CLEAN, base `9a742dd`. `origin/sync/status-20261213` stays `eb89003` (full `eb890037b755e63b579138146a6795ff71423072`), 24 ahead and 1 behind. PR #216 is open, not a draft, mergeable, CLEAN. Settled docs CI for `0228e80` remains run 49410892869 (number 969): 183 passed, 8 deselected, 1 warning in 5.19 s, total coverage 73.30 %.

DORA Metrics schedule run 49424805387 (number 6, head `9a742dd`, event schedule, created 2026-12-14 23:59:48 UTC, updated 2026-12-15 00:00:26 UTC) succeeded and produced `b428b07`. The cron in `dora.yml` remains `0 6 * * 1` UTC. The newest schedule run is nightly 49666331286 (number 37, head `b428b07`, event schedule, created 2026-12-15 22:44:12 UTC, updated 22:44:33 UTC). Job 152978275782 fails in "Install ODBC Driver 18" (`gpg` cannot open `/dev/tty`, exit 2) and "Notify on failure". The cron in `integration.yml` remains `0 3 * * *` UTC. Nightly 37 was created at 22:44 UTC, 19 hours 44 minutes after that cron minute, on the current `main` tip. The previous nightly 49363203739 (number 36, head `9a742dd`, created 2026-12-14 18:41:09 UTC, updated 18:41:18 UTC) failed in the same two steps. Nightly 49138344370 (number 35, created 2026-12-13 17:07:00 UTC) failed in the same install step. The cron in `lint-cleanup.yml` remains `0 4 * * 0` UTC. Lint Cleanup 49149386999 (number 6, head `9a742dd`, created 2026-12-13 18:50:47 UTC) is still the latest of that workflow and still fails in "Create trivial PR" after a green suite. `origin/chore/ruff-cleanup-20261213` stays `6a55ff0` (1 ahead, 1 behind, no open pull request). `origin/chore/ruff-cleanup-20261206` stays `63bdfdb` (1 ahead, 2 behind). 223 remote tips are not in `origin/main` (180 `cursor/`, 37 `sync/status-*`, 6 `chore/ruff-cleanup-*`). Queued, waiting, pending, requested, and in-progress workflow lists were empty. `main` is not protected (`protected` false, ruleset list length 0). This read returned `enabled` false and `enforcement_level` off, with empty required-status contexts and checks. The `prod` environment has no protection rules (`protection_rules` length 0).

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
| Dockerfile + docker-compose.yml | ✅ on `origin/main` | DEV deploy last succeeded 2026-11-21 for `#190` (`71e8726`). `.runtime/last-deploy-sha` on `main` is still `6ccc036` and lags Actions. Container SQL login (G5) and host steps (R005) remain. |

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
| **`.github/workflows/integration.yml`** | 🟡 on `origin/main`, nightly red | nightly cron `0 3 * * *` + `workflow_dispatch`; installs ODBC Driver 18 on Ubuntu, runs `pytest -m integration`; dry-run guard forced on by fixture — no real SAP writes possible. Latest run 2026-12-15 on `b428b07` (49666331286, number 37, created 22:44:12 UTC, updated 22:44:33 UTC) fails in the ODBC install (`gpg` cannot open `/dev/tty`, exit 2) before pytest starts. The cron minute is 03:00 UTC; the run was created at 22:44 UTC. The 2026-12-16 03:00 UTC slot still has no run as of 05:38 UTC. The previous nightly 49363203739 (number 36, head `9a742dd`, 2026-12-14 18:41 UTC) and 49138344370 (number 35, 2026-12-13 17:07 UTC) failed in the same install step. |
| **`.github/workflows/deploy-dev.yml`** | ✅ on `origin/main` | push to `main` → build image (`ghcr.io/<repo>/bdx-intelligence:dev` + `:sha-<sha>`), push to GHCR, SSH to DEV host, `docker compose pull`, run migrations, recreate `collector` + `api`, smoke test `/health/live` + `bdx-collect diagnose`. Aborts if the DEV host `.env` has the dry-run guard turned off. Last green run: 2026-11-21 for `#190`. |
| **`.github/workflows/deploy-prod.yml`** | ✅ written | `workflow_dispatch` only; `prod` environment with required reviewers; extra inputs `run_migrations` and `confirm_sl_write` (must be `true`); pulls chosen `image_tag`, optional migrations, recreate services, smoke `/health/live` |
| **`.github/workflows/ci-triage.yml`** | ✅ written | `workflow_run` on failed CI → `scripts/ci_triage.py` fetches failed job logs, runs a Cursor cloud agent (`composer-2.5`) to produce a root-cause comment, posts it on the PR. Opt-in via `CURSOR_API_KEY` secret (no-op + green without it) |
| **`.github/workflows/pr-review.yml`** | 🟡 file does not load | Intended path: on PR open/sync/reopen → `scripts/pr_review.py` posts one advisory comment. The "Fetch PR diff" step contains two `env` blocks, so GitHub rejects the workflow file before any job starts. Latest failure on `sync/status-20261216`: run 49719249467 (number 1007, head `debcb0d`, zero jobs, 2026-12-16 04:33:52 UTC). The previous failure is run 49711797625 (number 1006, head `1432dd6`, zero jobs). |
| **`.github/workflows/auto-merge.yml`** | ✅ written | PR labeled `trivial` + only test/doc files + no protected paths (`sap_sl/`, `db/`, `alembic/`, `Dockerfile`, `docker-compose.yml`, `.env.example`, `pyproject.toml`) → `gh pr merge --squash --auto --delete-branch` |
| **`.github/workflows/dora.yml`** | ✅ on `origin/main` | weekly Mon 06:00 UTC → `scripts/dora_metrics.py` computes deploy frequency, cycle time, MTTR, change-failure rate, CI flakiness from GitHub data, commits `docs/dora-metrics.md`. Latest snapshot on `main`: `b428b07` (2026-12-15 00:00 UTC), from schedule run 49424805387 (number 6, created 2026-12-14 23:59:48 UTC, success). |
| **Quality-gate agents** (`src/bdx/agents/`) | ✅ on `origin/main` | `base.py` (Severity/Status/Finding/CheckResult), `docs.py` (DocumentationAgent: README, required docs, status freshness ≤90 d, module + public-symbol docstrings, API routes vs `ARCHITECTURE.md`, env vars vs `ARCHITECTURE.md`), `tests.py` (TestAgent: shells out to pytest, parses JUnit XML + coverage.json, gates ≥80 % overall / ≥50 % per module / ≤10 % skipped), `quality.py` (QualityAgent: ruff JSON, mypy, smell scan — TODO without owner, `print()` in prod, empty `except:`), `runner.py` (AgentRunner + RunnerReport, JSON serialisable, exit 0/1/2). Pure static — no DB/SAP import |
| **CLI `bdx-collect check`** | ✅ written | `check` (all agents), `check-docs`, `check-tests`, `check-quality`; each accepts `--json <path>` for a CI artifact; exit code 0 passed / 1 warned / 2 failed |
| **Integration tests** (`tests/integration/`) | ✅ written | `test_sap_read.py` (open-order count 700–1500, incremental <10 s, write guard raises `PermissionError`), `test_sl_contract.py` (SL login + release/close/cancel/report-production DRY_RUN audited to `sl_operations`), `conftest.py` skips the whole suite unless `SAP_DB_*`, `SL_*`, `POSTGRES_DSN` are set |
| **HOTL Cursor prompts** (`.cursor/prompts/`) | ✅ written | `from-notion-spec.mdc` (Notion spec → tasks → implement → PR → update Notion), `triage-issue.mdc` (label + branch + first task), `feature.mdc`, `bugfix.mdc`, `refactor.mdc`, `testgen.mdc` |
| **`AGENTS.md` + `.cursor/rules/bdx-conventions.mdc`** | ✅ written | canonical agent guide: SAP safety hard rules, architecture invariants, event naming, mandatory test pattern, code style, HOTL workflow, "never" list |
| **Helper scripts** (`scripts/`) | ✅ written | `ci_triage.py`, `pr_review.py`, `create_pr.py` (diff-based PR body via Cursor SDK), `dora_metrics.py` |
| **`pyproject.toml` / `docker-compose.yml` tweaks** | ✅ on `origin/main` | ruff/format-driven edits and dev extras are committed (`48afa46`) |
| **PROD migration guard** (`alembic/env.py`) | ✅ written | refuses to migrate against PROD DSN (`SAP_MODE=prod` + `POSTGRES_DSN_PROD`) unless `ALEMBIC_ALLOW_PROD=1`; `deploy-prod.yml` sets it only when the human checks the `run_migrations` approval input |

### Sprint 004 — status & open items

* The Sprint 004 tree is on `origin/main` (`b428b07`). Nothing from this tree is still uncommitted. Product `HEAD` is not ahead of `origin/main`. The newest product commit remains `71e8726` (#190).
* `main` is not protected (`protected` false, ruleset list length 0). This read returned `enabled` false and `enforcement_level` off, with empty required-status contexts and checks. The `prod` environment still needs required reviewers. Repo secrets for triage, deploy, and nightly integration remain an operator step.
* Nightly integration last ran on `b428b07`. Run 49666331286 (number 37, created 2026-12-15 22:44:12 UTC, updated 22:44:33 UTC) fails while installing ODBC Driver 18, before pytest. The previous nightly 49363203739 (number 36, head `9a742dd`, 2026-12-14 18:41 UTC) and 49138344370 (number 35, 2026-12-13 17:07 UTC) failed in the same install step. `b428b07` has this one workflow run. The 2026-12-16 03:00 UTC schedule slot still has no run as of 05:38 UTC.
* Docs CI on `debcb0d` (run 49719256298, number 1000) passed: 183 passed, 8 deselected, 1 warning in 6.06 s, total coverage 73.30 %. Docs CI on `1432dd6` (run 49711803210, number 999) passed: 183 passed, 8 deselected, 1 warning in 6.93 s, total coverage 73.30 %. Docs CI on `a0368f9` (run 49702921099, number 998) passed: 183 passed, 8 deselected, 1 warning in 5.49 s, total coverage 73.30 %. Docs CI on `0f06bcd` (run 49694246457, number 997) passed: 183 passed, 8 deselected, 1 warning in 4.09 s, total coverage 73.30 %. Docs CI on `075a4dc` (run 49685042775, number 996) failed: 2 failed, 181 passed, 8 deselected, 1 warning in 6.39 s, total coverage 73.05 %. Failures: `test_lateness_scrap_when_no_material_context` and `test_lateness_waiting_idle` (`AttributeError: 'NoneType' object has no attribute 'cause'`). Docs CI on `abaa451` (run 49675789490, number 995) passed: 183 passed, 8 deselected, 1 warning in 5.84 s, total coverage 73.30 %. Docs CI on `d9727d1` (run 49664612022, number 994) passed: 183 passed, 8 deselected, 1 warning in 5.17 s, total coverage 73.30 %. Docs CI on `6ec4b66` (run 49430665275, number 972) and PR #219 (run 49425596891, number 971) failed the same two diagnosis tests. No product file changed between `1432dd6` and `debcb0d`, between `a0368f9` and `1432dd6`, between `0f06bcd` and `a0368f9`, or between `075a4dc` and `0f06bcd`. Those heads contain the same product commit `b428b07`. This reconcile leaves those tests unchanged.
* `pr-review.yml` stays unloaded while the duplicate `env` block remains. The latest failure on `sync/status-20261216` is run 49719249467 (number 1007, head `debcb0d`, zero jobs). This reconcile leaves that workflow unchanged.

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
| **Sprint 004 ops** | Tree is on `origin/main`. Remaining: branch protection on `main`, `prod` reviewers, nightly ODBC install, and `pr-review.yml` duplicate `env`. Latest docs CI on `debcb0d` (run 49719256298) passed 183 tests in 6.06 s at 73.30 %. Run 999 (`1432dd6`) passed 183 tests in 6.93 s at 73.30 %. Run 998 (`a0368f9`) passed 183 tests in 5.49 s at 73.30 %. Run 997 (`0f06bcd`) passed 183 tests in 4.09 s at 73.30 %. Run 996 (`075a4dc`) failed 2 diagnosis tests in 6.39 s at 73.05 %. Run 995 (`abaa451`) passed 183 tests in 5.84 s at 73.30 %. Nightly 37 on `b428b07` fails in the ODBC install. The 2026-12-16 03:00 UTC slot still has no run as of 05:38 UTC. PR #220 is CLEAN. Runs 972 (`6ec4b66`) and 971 (#219) failed the same two diagnosis tests on the same product commit. |
| **Configure repo secrets + environments** | `CURSOR_API_KEY`, `DEV_SSH_*`, `PROD_SSH_*`, `SAP_DB_*`, `SL_*`, `POSTGRES_DSN`; `prod` env with required reviewers; branch protection requiring `ci.yml` |
| SQL login `bdx_readonly` on LDSAP | Reset/collect via `scripts/Fix-DevSapAccess.ps1` (Windows admin + Docker context `remote-prod`). Template: `docs/sql/reset_bdx_readonly.sql` (no password in git). Host-only collect: `scripts/fix-dev-sap-access.sh`. |
| Deploy on 192.168.82.33 | Last green DEV deploy is 2026-11-21 for `#190`. `.runtime/last-deploy-sha` on `main` is `6ccc036` and lags Actions. R005 is still open on the host. |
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
├── tests/                 # unit tests + tests/integration/ (8 DEV SAP/SL tests, skipped without creds)
├── scripts/               # ci_triage.py, pr_review.py, create_pr.py, dora_metrics.py, Fix-DevSapAccess.ps1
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
