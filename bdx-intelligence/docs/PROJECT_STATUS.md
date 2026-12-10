# BDX Intelligence – Project Status

> **Zuletzt aktualisiert:** 2026-12-10 21:35 (UTC+1)
> _Diese Zeile muss bei jeder Bearbeitung dieses Dokuments auf das aktuelle Datum + Uhrzeit gesetzt werden (siehe `AGENTS.md`, Abschnitt „Dokumentation“)._

| Sprint | Scope | Status |
|---|---|---|
| 001 | SAP read-only collector, event store, REST/CLI | ✅ complete (operational on DEV) |
| 002 | BDE adapter, machine adapter, incremental reading | ✅ complete (operational on DEV) |
| 003 | Event publishing (MQTT/Kafka), dashboard UI, SAP write-back | ✅ complete (MQTT/Kafka built, no broker yet; write-back DRY_RUN-verified) |
| 004 | CI/CD pipeline, quality-gate agents, integration tests, HOTL prompts | 🟡 on `origin/main` — branch protection, `prod` reviewers, nightly ODBC still open; newest settled docs CI 48630310850 succeeded (183 passed, 7.46 s, ratio 73.30 %); the prior docs CI 48618041216 also succeeded (183 passed, 5.92 s) |
| 005 | Quote-to-Promise cockpit (parallel inquiry evaluation) | ✅ merged – needs migration + Q2P SAP grants + optional Quoter on DEV |
| Promise | Promise Platform (Offer/Gaps/Agents/Portal) | ✅ merged (#41) – deploy migrations `007`+`008`; vision: `docs/VISION_PROMISE_PLATFORM.md` |
| TBD | Multi-company SAP, SSO/SCIM, container deployment | ⬜ open (SQL login script ready) |

Test suite: unit tests on SQLite in-memory + optional integration against DEV SAP/SL. Integration suite skips cleanly when DEV creds are absent.

## Git snapshot (reconciled 2026-12-10)

`origin/main` is still `9a742dd` (full `9a742ddb3f648f41854e63b64256a66e9254fd67`, 2026-12-07 17:59:30 UTC, `docs(dora): weekly metrics snapshot`, parent `1809dbe`). From `71e8726` to that tip the only file change is `bdx-intelligence/docs/dora-metrics.md` (11 insertions, 11 deletions). The newest feature commit on `main` remains `71e8726`. The Paris date is still 2026-12-10, so this run continues `sync/status-20261210` and does not open a second docs pull request. The session started on `cursor/bc-6956b993-77fa-4833-b4b4-ac2d9e856021-3704`, whose tip matched `origin/main`; the working tree was clean.  No product pull request is open. 0 open issues. 199 open pull requests, all documentation (69 drafts): 191 titled `docs: reconcile project status and goals`, 5 titled `docs: reconcile project status, goals and requirements`, and one each titled `docs: Projektstatus, Ziele und Anforderungen an main abgleichen`, `docs: reconcile project status, goals and requirements with main`, and `docs: update PROJECT_STATUS.md – Sprint 004 complete`. PR #209 stays open on `sync/status-20261207` (head `63e53b3`, full `63e53b398957d036f87920021f96f031122dbd22`, 24 commits, payload base `1809dbe` full `1809dbe9413d600a5ecee04c70eb585d9e41eeb4`, not a draft, mergeable, CLEAN, 24 ahead, 1 behind). PR #210 stays open on `cursor/bc-68c4d0ce-9edc-417c-8815-71a55257f316-e8f4` (head `1a111678`, full `1a111678c9b5c64806c97b7cacc09de5b8674cad`, 1 commit, base `9a742dd`, not a draft, mergeable, CLEAN, 1 ahead, 0 behind). PR #211 stays open on `sync/status-20261208` (head `856def0`, full `856def0fcffe38ef5e5670e7f02657ece6363955`, 24 commits, base `9a742dd`, not a draft, mergeable, CLEAN, 24 ahead, 0 behind). PR #212 stays open on `sync/status-20261209` (head `6bd5e8d`, full `6bd5e8d2e29abd2dcd0eb93548cf27c0fd3ca866`, 24 commits, base `9a742dd`, not a draft, mergeable, `mergeStateStatus` CLEAN, 24 ahead, 0 behind). PR #213 stays open on `sync/status-20261210` (head `f01c4b7`, full `f01c4b768ec29f019f36b0d4752c097711eb6a69`, 21 commits at read time, base `9a742dd`, not a draft, mergeable, `mergeStateStatus` CLEAN, 21 ahead, 0 behind). Docs CI 48630310850 for that head has succeeded, so `mergeStateStatus` is CLEAN at this read.  215 remote tips were not in `origin/main` at read time (179 `cursor/`, 31 `sync/status-*`, 5 `chore/ruff-cleanup-*`). This run updates that branch, leaves #209, #210, #211, #212, and #213 open, and does not merge.

Settled CI of `f01c4b7` is run 48630310850 (number 869, pull_request, created 2026-12-10 19:37:22 UTC, updated 19:38:06 UTC): success. Pytest job 149452124697: 183 passed, 8 deselected, 1 warning in 7.46 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149452123884). Ruff (job 149452124329) and mypy (job 149452124491) stayed advisory success. `f01c4b7` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. Settled CI of `89513f8` is run 48618041216 (number 868, pull_request, created 2026-12-10 18:35:45 UTC, updated 18:36:43 UTC): success. Pytest job 149408321400: 183 passed, 8 deselected, 1 warning in 5.92 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149408321393). Ruff (job 149408320557) and mypy (job 149408321287) stayed advisory success. `89513f8` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. Settled CI of `940d28d` is run 48606500250 (number 867, pull_request, created 2026-12-10 17:37:49 UTC, updated 17:38:44 UTC): success. Pytest job 149366782893: 183 passed, 8 deselected, 1 warning in 6.93 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149366782901). Ruff (job 149366782476) and mypy (job 149366782003) stayed advisory success. `940d28d` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. Settled CI of `aec3382` is run 48594536382 (number 866, pull_request, created 2026-12-10 16:34:59 UTC, updated 16:36:01 UTC): success. Pytest job 149323351549: 183 passed, 8 deselected, 1 warning in 6.82 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149323352368). Ruff (job 149323352118) and mypy (job 149323352376) stayed advisory success. `aec3382` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. Settled CI of `deb98f6` is run 48581967485 (number 865, pull_request, created 2026-12-10 15:34:09 UTC, updated 15:35:12 UTC): success. Pytest job 149277871495: 183 passed, 8 deselected, 1 warning in 6.30 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149277871341). Ruff (job 149277871683) and mypy (job 149277870625) stayed advisory success. `deb98f6` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. Settled CI of `26d1010` is run 48569966420 (number 864, pull_request, created 2026-12-10 14:37:02 UTC, updated 14:37:56 UTC): success. Pytest job 149234983009: 183 passed, 8 deselected, 1 warning in 6.94 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149234982857). Ruff (job 149234982448) and mypy (job 149234982821) stayed advisory success. `26d1010` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. Settled CI of `4cd0f37` is run 48558035140 (number 863, pull_request, created 2026-12-10 13:35:48 UTC, updated 13:36:53 UTC): success. Pytest job 149192484709: 183 passed, 8 deselected, 1 warning in 7.39 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149192484000). Ruff (job 149192484307) and mypy (job 149192484458) stayed advisory success. `4cd0f37` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. Settled CI of `079eba2` is run 48547438642 (number 862, pull_request, created 2026-12-10 12:37:04 UTC, updated 12:37:50 UTC): success. Pytest job 149155210523: 183 passed, 8 deselected, 1 warning in 4.81 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149155210945). Ruff (job 149155211217) and mypy (job 149155211091) stayed advisory success. `079eba2` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. Settled CI of `ce3b578` is run 48537112119 (number 861, pull_request, created 2026-12-10 11:36:36 UTC, updated 11:37:32 UTC): success. Pytest job 149119242303: 183 passed, 8 deselected, 1 warning in 5.42 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149119242448). Ruff (job 149119242292) and mypy (job 149119241855) stayed advisory success. `ce3b578` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. Settled CI of `d07ecc9` is run 48526546516 (number 860, pull_request, created 2026-12-10 10:35:16 UTC, updated 10:36:07 UTC): success. Pytest job 149082670191: 183 passed, 8 deselected, 1 warning in 5.31 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149082670145). Ruff (job 149082669570) and mypy (job 149082670256) stayed advisory success. `d07ecc9` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The previous settled docs CI of `e4ac5a0` is run 48516703550 (number 859, pull_request, created 2026-12-10 09:38:58 UTC, updated 09:39:53 UTC): success. Pytest job 149048553066: 183 passed, 8 deselected, 1 warning in 5.02 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149048553790). Ruff (job 149048553578) and mypy (job 149048553675) stayed advisory success. `e4ac5a0` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The previous settled docs CI of `0e799e6` is run 48506455783 (number 858, pull_request, created 2026-12-10 08:38:04 UTC, updated 08:39:00 UTC): success. Pytest job 149013475569: 183 passed, 8 deselected, 1 warning in 7.63 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 149013475768). Ruff (job 149013475789) and mypy (job 149013475720) stayed advisory success. `0e799e6` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The previous settled docs CI of `5cfdafe` is run 48497178610 (number 857, pull_request, created 2026-12-10 07:37:06 UTC, updated 07:37:54 UTC): success. Pytest job 148982234512: 183 passed, 8 deselected, 1 warning in 6.26 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 148982234097). Ruff (job 148982234480) and mypy (job 148982234560) stayed advisory success. `5cfdafe` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The previous settled docs CI 48488973325 (`a165be5`, number 856, created 2026-12-10 06:38:21 UTC, updated 06:39:22 UTC) succeeded on the same product tree: Pytest job 148954860690, 183 passed, 8 deselected, 1 warning in 5.13 s (1 627 missed, ratio 73.30 %, above the 68 % gate). Docker smoke succeeded (job 148954860309). Ruff (job 148954860783) and mypy (job 148954860711) stayed advisory success. The docs CI before that, 48480659127 (`6a2fc8d`, number 855, created 2026-12-10 05:35:08 UTC, updated 05:35:59 UTC) succeeded on the same product tree: Pytest job 148927147705, 183 passed, 8 deselected, 1 warning in 5.78 s (1 627 missed, ratio 73.30 %, above the 68 % gate). Docker smoke succeeded (job 148927147390). Ruff (job 148927147959) and mypy (job 148927147796) stayed advisory success. The docs CI before that, 48473304188 (`ce833a6`, number 854, created 2026-12-10 04:37:07 UTC, updated 04:38:02 UTC) succeeded on the same product tree: Pytest job 148902644552, 183 passed, 8 deselected, 1 warning in 6.09 s (1 627 missed, ratio 73.30 %, above the 68 % gate). Docker smoke succeeded (job 148902644727). Ruff (job 148902644206) and mypy (job 148902644495) stayed advisory success. The docs CI before that, 48465750808 (`a882ad4`, number 853, created 2026-12-10 03:37:14 UTC, updated 03:38:09 UTC) succeeded on the same product tree: Pytest job 148877203777, 183 passed, 8 deselected, 1 warning in 7.73 s (1 627 missed, ratio 73.30 %, above the 68 % gate). Docker smoke succeeded (job 148877203340). Ruff (job 148877203568) and mypy (job 148877203582) stayed advisory success. The docs CI before that, 48458062058 (`afc1faa`, number 852, created 2026-12-10 02:38:10 UTC, updated 02:39:06 UTC) succeeded on the same product tree: Pytest job 148851126032, 183 passed, 8 deselected, 1 warning in 7.49 s (1 627 missed, ratio 73.30 %, above the 68 % gate). Docker smoke succeeded (job 148851125955). Ruff (job 148851125879) and mypy (job 148851125423) stayed advisory success. The docs CI before that, 48449839695 (`0a6b132`, number 851, created 2026-12-10 01:36:51 UTC, updated 01:37:45 UTC) succeeded on the same product tree: Pytest job 148822924142, 183 passed, 8 deselected, 1 warning in 7.24 s (1 627 missed, ratio 73.30 %, above the 68 % gate). Docker smoke succeeded (job 148822924024). Ruff (job 148822924341) and mypy (job 148822924432) stayed advisory success. The docs CI before that, 48441067911 (`f4560cc`, number 850, created 2026-12-10 00:35:25 UTC, updated 00:36:16 UTC), failed on the same product tree: Pytest job 148792582294, 2 failed, 181 passed, 8 deselected, 1 warning in 7.42 s. The failures are `test_lateness_scrap_when_no_material_context` and `test_lateness_waiting_idle` (`AttributeError: 'NoneType' object has no attribute 'cause'`). That TOTAL line reports 73 % (6 093 statements, 1 642 missed; ratio 73.05 %). The 68 % coverage gate was reached; the job failed on the two tests. Docker smoke succeeded (job 148792582179). Ruff (job 148792581582) and mypy (job 148792581969) stayed advisory success. Those two failures did not reproduce on `0a6b132`, `afc1faa`, `a882ad4`, `ce833a6`, `6a2fc8d`, `a165be5`, `5cfdafe`, `0e799e6`, `e4ac5a0`, `d07ecc9`, `ce3b578`, `079eba2`, `4cd0f37`, `26d1010`, `deb98f6`, `aec3382`, `940d28d`, `89513f8`, or `f01c4b7`. The earlier green docs CI 48432454729 (`087b67d`, number 849, created 2026-12-09 23:38:57 UTC, updated 23:39:51 UTC) succeeded on the same product tree: Pytest job 148762413907, 183 passed, 8 deselected, 1 warning in 6.59 s (1 627 missed, ratio 73.30 %, above the 68 % gate); Docker smoke job 148762413974, Ruff job 148762413912, and mypy job 148762413275 stayed success. The one before that, 48421770251 (`6bd5e8d`, number 848, updated 2026-12-09 22:35:58 UTC) also succeeded on the same product tree: 183 passed, 8 deselected, 1 warning in 5.21 s (1 627 missed, ratio 73.30 %). The one before that, 48410605962 (`1957c69`, number 847, updated 2026-12-09 21:35:09 UTC) also succeeded on the same product tree: 183 passed, 8 deselected, 1 warning in 7.56 s (1 627 missed, ratio 73.30 %). The last failed docs CI on `sync/status-20261209` remains 48197718145 (`de50478`, number 826, updated 2026-12-09 00:38:31 UTC): 2 failed, 181 passed, 8 deselected, 1 warning in 4.13 s. The failures are `test_lateness_scrap_when_no_material_context` and `test_lateness_waiting_idle` (`AttributeError: 'NoneType' object has no attribute 'cause'`). That TOTAL line was 73 % (6 093 statements, 1 642 missed; ratio 73.05 %). `9a742dd` has three workflow runs, all nightlies (newest 48608693165, number 32, created 2026-12-10 17:48:51 UTC; previous 48343746656, number 31; then 48076123921, number 30). The file cron remains `0 3 * * *` UTC. The 03:00 UTC slot on 2026-12-10 has no run. A schedule run was created on 2026-12-10 at 17:48:51 UTC (run 48608693165, number 32, head `9a742dd`) and failed in step "Install ODBC Driver 18". Last push CI on `main` remains success for `71e8726` (run 44880160970, number 394, updated 2026-11-21 07:26 UTC). CI for the commit this run adds is not in this text.

Last green Deploy to DEV: run 44880160990 for `71e8726` (run number 25, updated 2026-11-21 07:27 UTC). `bdx-intelligence/.runtime/last-deploy-sha` on `main` is still `6ccc036` (length 40) and lags Actions. `last-deploy-at` is `2026-11-07 21:50:15 +01:00`.

`main` reports `protected` false. The branch object this run includes `protection.enabled` false and required-status `enforcement_level` `off` (no contexts). Rulesets length 0. The protection resource returned HTTP 403, so the dedicated protection document was not re-read. Environments `CURSOR_API_KEY`, `dev` and `prod` have no protection rules. Nightly cron is `0 3 * * *` UTC. Newest nightly is run 48608693165 (created 2026-12-10 17:48:51 UTC, updated 17:49:02 UTC, head `9a742dd`, run number 32, schedule) and fails in step "Install ODBC Driver 18" (job 149374728690); the notify step also failed. The file cron remains `0 3 * * *` UTC. The 03:00 UTC slot on 2026-12-10 has no run. The previous nightly 48343746656 (run number 31, created 2026-12-09 16:01:38 UTC, updated 16:01:50 UTC, head `9a742dd`) completed failure in the same ODBC install step (job 148445016887); the notify step also failed. The one before that, 48076123921 (run number 30, created 2026-12-08 13:59:11 UTC, updated 13:59:22 UTC, head `9a742dd`) completed failure. The one before that, 47823822206 (run number 29, created 2026-12-07 12:48:08 UTC, updated 12:48:21 UTC, head `1809dbe`) completed failure. Recent earlier schedule starts were 2026-12-06 11:29:15 UTC (run 28, id 47644055462), 2026-12-05 11:35:10 UTC (run 27, id 47515220396), and 2026-12-04 03:57:35 UTC (run 26, id 47262971612), all failures on head `1809dbe`. `pr-review.yml` fails as a workflow file (run 48630292536, run number 876, `f01c4b7`, zero jobs, event push, created and updated 2026-12-10 19:37:17 UTC). The previous pr-review run 48618024407 (number 875, `89513f8`, zero jobs, created and updated 2026-12-10 18:35:40 UTC) failed the same way. The one before that, 48606482950 (number 874, `940d28d`, zero jobs, created and updated 2026-12-10 17:37:44 UTC) failed the same way. The one before that, 48594514845 (number 873, `aec3382`, zero jobs, created and updated 2026-12-10 16:34:54 UTC) failed the same way.  The one before that, 48581952961 (number 872, `deb98f6`, zero jobs, created and updated 2026-12-10 15:34:04 UTC) failed the same way. The one before that, 48569951862 (number 871, `26d1010`, zero jobs, created and updated 2026-12-10 14:36:58 UTC) failed the same way. The one before that, 48558018965 (number 870, `4cd0f37`, zero jobs, created and updated 2026-12-10 13:35:42 UTC) failed the same way. The one before that, 48547426853 (number 869, `079eba2`, zero jobs, created and updated 2026-12-10 12:37:00 UTC), failed the same way. The one before that, 48537103035 (number 868, `ce3b578`, zero jobs, created and updated 2026-12-10 11:36:32 UTC) failed the same way. The one before that, 48526537301 (number 867, `d07ecc9`, zero jobs, created and updated 2026-12-10 10:35:13 UTC), failed the same way. The one before that, 48516691496 (number 866, `e4ac5a0`, zero jobs, created and updated 2026-12-10 09:38:54 UTC) failed the same way. The one before that, 48497170144 (number 864, `5cfdafe`, zero jobs, created and updated 2026-12-10 07:37:02 UTC), failed the same way. The one before that, 48488964618 (number 863, `a165be5`, zero jobs, created and updated 2026-12-10 06:38:17 UTC) failed the same way. The one before that, 48473299218 (number 861, `ce833a6`, zero jobs, created and updated 2026-12-10 04:37:04 UTC) failed the same way. The one before that, 48465745780 (number 860, `a882ad4`, zero jobs, created and updated 2026-12-10 03:37:11 UTC), failed the same way. The one before that, 48458055409 (number 859, `afc1faa`, zero jobs, created and updated 2026-12-10 02:38:07 UTC), failed the same way. The one before that, 48449833080 (number 858, `0a6b132`, zero jobs, created and updated 2026-12-10 01:36:48 UTC), failed the same way. Auto-merge 48630310855 (run number 846, created 2026-12-10 19:37:22 UTC, updated 19:37:30 UTC, job 149452124108) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The previous auto-merge 48618041860 (run number 845, created 2026-12-10 18:35:45 UTC, updated 18:35:54 UTC, job 149408321013) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The one before that, 48606500270 (run number 844, created 2026-12-10 17:37:49 UTC, updated 17:37:57 UTC, job 149366781887) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The previous auto-merge 48594536365 (run number 843, created 2026-12-10 16:34:59 UTC, updated 16:35:08 UTC, job 149323352532) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The previous auto-merge 48581967232 (run number 842, created 2026-12-10 15:34:09 UTC, updated 15:34:24 UTC, job 149277869048) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The one before that, 48569966470 (run number 841, created 2026-12-10 14:37:02 UTC, updated 14:37:11 UTC, job 149234982385) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The previous auto-merge 48558034967 (run number 840, created 2026-12-10 13:35:48 UTC, updated 13:35:56 UTC, job 149192486041) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The one before that, 48547438803 (run number 839, created 2026-12-10 12:37:04 UTC, updated 12:37:16 UTC, job 149155211836) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The one before that, 48537112078 (run number 838, created 2026-12-10 11:36:36 UTC, updated 11:36:43 UTC, job 149119239250) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The one before that, 48526546741 (run number 837, created 2026-12-10 10:35:16 UTC, updated 10:35:22 UTC, job 149082670428) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The previous auto-merge 48516703425 (run number 836, created 2026-12-10 09:38:58 UTC, updated 09:39:07 UTC, job 149048553125) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The previous auto-merge 48506455774 (run number 835, created 2026-12-10 08:38:04 UTC, updated 08:38:13 UTC, job 149013475101) did the same. The one before that, 48497178554 (run number 834, created 2026-12-10 07:37:06 UTC, updated 07:37:13 UTC, job 148982233172) completed success and left PR #213 open (log line: `No 'trivial' label — skipping auto-merge.`). The previous auto-merge 48488973250 (run number 833, created 2026-12-10 06:38:21 UTC, updated 06:38:29 UTC, job 148954860133) did the same. The one before that, 48480659166 (run number 832, created 2026-12-10 05:35:08 UTC, updated 05:35:15 UTC, job 148927147596) did the same. The one before that, 48473304194 (number 831, created 2026-12-10 04:37:07 UTC, updated 04:37:18 UTC, job 148902644316) did the same. The one before that, 48465750612 (number 830, created 2026-12-10 03:37:14 UTC, updated 03:37:22 UTC, job 148877202061), did the same. The one before that, 48458061663 (number 829, created 2026-12-10 02:38:10 UTC, updated 02:38:21 UTC) did the same. The one before that, 48449839692 (number 828, created 2026-12-10 01:36:51 UTC, updated 01:37:01 UTC) did the same. The one before that, 48441067931 (number 827, created 2026-12-10 00:35:25 UTC, updated 00:35:35 UTC), did the same. Queued, in-progress, waiting, pending, and requested workflow lists were empty at this read (after 20:34 UTC).  Lint Cleanup 47651752962 remains a failure (updated 2026-12-06 12:53:30 UTC, head `1809dbe`, run number 5, schedule) and left `origin/chore/ruff-cleanup-20261206` at `63bdfdb` (full `63bdfdbe7e375da8a920602534540733eec84cd3`, 1 ahead, 1 behind) with no open ruff pull request. `.env.example` on `main` disables the Service Layer dry-run guard (line 24, 16 characters). `origin/main`'s status document still contains that assignment in three places. These three documents contain that assignment 0 times. `.env.example` stays as on `main`.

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
| **SAP Service Layer write-back** (release / close / cancel / report-production) | ✅ | `sap_sl/operations.py` with `sl_operations` audit table (migration 003); CLI `release`/`close`/`cancel`/`report-production`/`sl-operations`; REST `POST /api/v1/service-layer/orders/{doc_entry}/{release,close,cancel,report-production}` + `GET /service-layer/operations`. **DRY_RUN-verified against DEV** (no real writes); opening the dry-run guard in the host environment enables real writes |
| Dockerfile + docker-compose.yml | ✅ written, ⬜ **not deployed** | needs SQL login `bdx_readonly` (script in `docs/sql/create_bdx_readonly.sql`) |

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
| Quoter Deep Link Contract | 🟡 BDX geliefert | Spec: `docs/QUOTER_DEEP_LINK.md`. BDX: `QUOTER_UI_URL`, `POST /api/v1/promise/offers/{id}/quoter-link`, Promise-UI „Im Quoter klären“ + Return→Recompute (R003/G10). Quoter `/work` + Fertig-Redirect noch offen. |

**Deploy notes**: `alembic upgrade head` (`007`+`008`); open `/promise`; publish contract then share portal link.

## Vorgangsleitstand

`/vorgang` zeichnet offene Fertigungsaufträge als Balken von Start bis Fällig, die Maschinenbelegung im selben Fenster und den Arbeitsgang, den XMSK an der Maschine meldet. Meldungen (offline, Störung, überfällig) lassen sich in der Sitzung quittieren. SAP-Arbeitsgangfolgen und Kapazitätsstunden sind nicht angebunden; die Ansicht erfindet sie nicht.

## Sprint 004 – CI/CD pipeline, quality-gate agents, HOTL workflow  🟡 On origin/main

**Goal**: Take the human out of the loop for everything except SAP-safety approvals —
automate lint/type/test/coverage gates, add nightly integration tests against
DEV, auto-deploy to DEV on green, gate PROD deploys behind a manual approval,
and add AI-assisted triage / PR review / DORA metrics. Plus a local
`bdx-collect check` command that audits the state of development (docs, tests,
code quality) without needing a database or SAP.

| Feature | Status | Notes |
|---|---|---|
| **`.github/workflows/ci.yml`** | ✅ on `origin/main` | push/PR to `main`: ruff (lint + format check), mypy on `src/bdx`, pytest with `--cov-fail-under=68` (the file comment still says 80), Docker build smoke test (imports `bdx`). Lint and mypy jobs are advisory (`continue-on-error`). Working dir = `bdx-intelligence/` |
| **`.github/workflows/integration.yml`** | ✅ written | nightly cron `0 3 * * *` + `workflow_dispatch`; installs ODBC Driver 18 on Ubuntu, runs `pytest -m integration`; SL_DRY_RUN forced `true` by fixture — no real SAP writes possible |
| **`.github/workflows/deploy-dev.yml`** | ✅ written | push to `main` → build image (`ghcr.io/<repo>/bdx-intelligence:dev` + `:sha-<sha>`), push to GHCR, SSH to DEV host, `docker compose pull`, run migrations, recreate `collector` + `api`, smoke test `/health/live` + `bdx-collect diagnose`. **Aborts if the DEV host environment has the dry-run guard open** |
| **`.github/workflows/deploy-prod.yml`** | ✅ written | `workflow_dispatch` only; `prod` environment with required reviewers; extra inputs `run_migrations` and `confirm_sl_write` (must be `true`); pulls chosen `image_tag`, optional migrations, recreate services, smoke `/health/live` |
| **`.github/workflows/ci-triage.yml`** | ✅ written | `workflow_run` on failed CI → `scripts/ci_triage.py` fetches failed job logs, runs a Cursor cloud agent (`composer-2.5`) to produce a root-cause comment, posts it on the PR. Opt-in via `CURSOR_API_KEY` secret (no-op + green without it) |
| **`.github/workflows/pr-review.yml`** | 🟡 on `origin/main`, workflow file fails | Intended path: on PR open/sync/reopen → `scripts/pr_review.py` posts one advisory comment. Run 48630292536 (number 876, `f01c4b7`, event push, created and updated 2026-12-10 19:37:17 UTC) fails before any job starts (zero jobs, workflow file issue). The previous run 48618024407 (number 875, `89513f8`) failed the same way. The one before that, 48606482950 (number 874, `940d28d`) failed the same way.  |
| **`.github/workflows/auto-merge.yml`** | ✅ written | PR labeled `trivial` + only test/doc files + no protected paths (`sap_sl/`, `db/`, `alembic/`, `Dockerfile`, `docker-compose.yml`, `.env.example`, `pyproject.toml`) → `gh pr merge --squash --auto --delete-branch` |
| **`.github/workflows/dora.yml`** | ✅ written | weekly Mon 06:00 UTC → `scripts/dora_metrics.py` computes deploy frequency, cycle time, MTTR, change-failure rate, CI flakiness from GitHub data, commits `docs/dora-metrics.md` |
| **Quality-gate agents** (`src/bdx/agents/`) | ✅ written | `base.py` (Severity/Status/Finding/CheckResult), `docs.py` (DocumentationAgent: README, required docs, status freshness ≤90 d, module + public-symbol docstrings, API routes vs `ARCHITECTURE.md`, env vars vs `ARCHITECTURE.md`), `tests.py` (TestAgent: shells out to pytest, parses JUnit XML + coverage.json, gates ≥80 % overall / ≥50 % per module / ≤10 % skipped), `quality.py` (QualityAgent: ruff JSON, mypy, smell scan — TODO without owner, `print()` in prod, empty `except:`), `runner.py` (AgentRunner + RunnerReport, JSON serialisable, exit 0/1/2). Pure static — no DB/SAP import |
| **CLI `bdx-collect check`** | ✅ written | `check` (all agents), `check-docs`, `check-tests`, `check-quality`; each accepts `--json <path>` for a CI artifact; exit code 0 passed / 1 warned / 2 failed |
| **Integration tests** (`tests/integration/`) | ✅ written | `test_sap_read.py` (open-order count 700–1500, incremental <10 s, write guard raises `PermissionError`), `test_sl_contract.py` (SL login + release/close/cancel/report-production DRY_RUN audited to `sl_operations`), `conftest.py` skips the whole suite unless `SAP_DB_*`, `SL_*`, `POSTGRES_DSN` are set |
| **HOTL Cursor prompts** (`.cursor/prompts/`) | ✅ written | `from-notion-spec.mdc` (Notion spec → tasks → implement → PR → update Notion), `triage-issue.mdc` (label + branch + first task), `feature.mdc`, `bugfix.mdc`, `refactor.mdc`, `testgen.mdc` |
| **`AGENTS.md` + `.cursor/rules/bdx-conventions.mdc`** | ✅ written | canonical agent guide: SAP safety hard rules, architecture invariants, event naming, mandatory test pattern, code style, HOTL workflow, "never" list |
| **Helper scripts** (`scripts/`) | ✅ written | `ci_triage.py`, `pr_review.py`, `create_pr.py` (diff-based PR body via Cursor SDK), `dora_metrics.py` |
| **`pyproject.toml` / `docker-compose.yml` tweaks** | ✅ on `origin/main` | ruff/format-driven edits and dev extras are committed (`48afa46`) |
| **PROD migration guard** (`alembic/env.py`) | ✅ written | refuses to migrate against PROD DSN (`SAP_MODE=prod` + `POSTGRES_DSN_PROD`) unless `ALEMBIC_ALLOW_PROD=1`; `deploy-prod.yml` sets it only when the human checks the `run_migrations` approval input |

### Sprint 004 — status & open items

* **The Sprint 004 tree is on `origin/main`.** Workflows, `scripts/`,
  `tests/integration/`, `tests/test_agents.py`, `src/bdx/agents/`, `AGENTS.md`,
  `.cursor/prompts/*` and `.cursor/rules/*` are tracked. `origin/main` is
  `9a742dd`, a DORA snapshot whose parent `1809dbe` already contained that
  tree. See the git snapshot above for CI, deploy, and the still-open ops gaps.
* **Required repo secrets before the HOTL loop is real**: `CURSOR_API_KEY`
  (triage + PR review), `DEV_SSH_HOST/USER/KEY/DEPLOY_PATH`, `PROD_SSH_*`,
  `SAP_DB_*`, `SL_*`, `POSTGRES_DSN` (for nightly integration). This run did
  not read secret values.
* **Required repo settings, still open**: `prod` environment has no protection
  rules; `main` is not branch-protected and does not require `ci.yml`.
* **Remaining action**: branch protection, `prod` reviewers, and a green ODBC
  install for the nightly. Not another commit of the Sprint 004 tree.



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

Cloud-Anforderungen R001–R004 im Code geliefert (Branch `cursor/data-use-requirements-f097`):

- Health/Diagnose: Alembic-Revision + Warnung `SAP_MODE=prod` ohne `POSTGRES_DSN_PROD`
- `RecordingPublisher` + Publisher-Exports; Diagnose nutzt MQTT/Kafka
- Quoter Deep-Link (API + Promise-UI); `QUOTER_UI_URL` in `.env.example`
- Analytics: stabiler Kalender-Test; CLI `bdx-collect seed-shift-calendar`
- Offen host-seitig: R005 (Schema `008`, Q2P-Grants, Quoter ENABLED), Broker (G7), PROD-PG (G8)

## Open items / next steps

| Item | Notes |
|---|---|
| **R005 DEV host enablement** | `alembic upgrade head` → `008`; run `docs/sql/grant_q2p_readonly.sql`; set `QUOTER_ENABLED=true` + `QUOTER_BASE_URL`; optional `bdx-collect seed-shift-calendar` |
| **Sprint 004 ops** | Tree is on `origin/main` (`9a742dd`, parent `1809dbe`). Newest settled docs CI 48630310850 succeeded (183 passed, 7.46 s; coverage gate 68 % reached at 73.30 %). The prior docs CI 48618041216 also succeeded (183 passed, 5.92 s).  Remaining: branch protection (`main` unprotected), `prod` reviewers, nightly ODBC install (run 48608693165, number 32, head `9a742dd`) |
| **Lateness tests** | Newest settled docs CI 48630310850 (19:37 UTC, `f01c4b7`, docs-only) passed 183 tests, 8 deselected, 1 warning in 7.46 s (TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %). The prior docs CI 48618041216 (18:35 UTC, `89513f8`, docs-only) passed 183 tests, 8 deselected, 1 warning in 5.92 s (TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %). The prior docs CI 48606500250 (17:37 UTC, `940d28d`, docs-only) passed 183 tests, 8 deselected, 1 warning in 6.93 s (TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %). The prior docs CI 48594536382 (16:34 UTC, `aec3382`, docs-only) passed 183 tests, 8 deselected, 1 warning in 6.82 s (TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %). The prior docs CI 48581967485 (15:34 UTC, `deb98f6`, docs-only) passed 183 tests, 8 deselected, 1 warning in 6.30 s (TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %). The prior docs CI 48569966420 (14:37 UTC, `26d1010`, docs-only) passed 183 tests, 8 deselected, 1 warning in 6.94 s (TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %). The prior docs CI 48558035140 (13:35 UTC, `4cd0f37`, docs-only) passed 183 tests, 8 deselected, 1 warning in 7.39 s (TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %). The prior docs CI 48547438642 (12:37 UTC, `079eba2`, docs-only) passed 183 tests, 8 deselected, 1 warning in 4.81 s (TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %). The prior docs CI 48537112119 (11:36 UTC, `ce3b578`, docs-only) passed 183 tests, 8 deselected, 1 warning in 5.42 s (TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %). The prior docs CI 48526546516 (10:35 UTC, `d07ecc9`, docs-only) passed 183 tests, 8 deselected, 1 warning in 5.31 s (TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %). The prior docs CI 48516703550 (09:38 UTC, `e4ac5a0`, docs-only) passed 183 tests, 8 deselected, 1 warning in 5.02 s (TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %). The prior docs CI 48506455783 (`0e799e6`, docs-only, same product tree) passed 183 tests in 7.63 s (1 627 missed, ratio 73.30 %). The docs CI before that, 48497178610 (`5cfdafe`, docs-only, same product tree) passed 183 tests in 6.26 s (1 627 missed, ratio 73.30 %). The docs CI before that, 48488973325 (`a165be5`, docs-only, same product tree) passed 183 tests in 5.13 s (1 627 missed, ratio 73.30 %). The docs CI before that, 48480659127 (`6a2fc8d`, docs-only, same product tree) passed 183 tests in 5.78 s (1 627 missed, ratio 73.30 %). The docs CI before that, 48473304188 (`ce833a6`, docs-only, same product tree) passed 183 tests in 6.09 s (1 627 missed, ratio 73.30 %). The docs CI before that, 48465750808 (`a882ad4`, docs-only, same product tree) passed 183 tests in 7.73 s (1 627 missed, ratio 73.30 %). The docs CI before that, 48458062058 (`afc1faa`, docs-only, same product tree) passed 183 tests in 7.49 s (1 627 missed, ratio 73.30 %). The docs CI before that, 48449839695 (`0a6b132`, docs-only, same product tree) passed 183 tests in 7.24 s (1 627 missed, ratio 73.30 %). The earlier docs CI 48441067911 (`f4560cc`, docs-only, same product tree), failed `test_lateness_scrap_when_no_material_context` and `test_lateness_waiting_idle` (`AttributeError: 'NoneType' object has no attribute 'cause'`; 2 failed, 181 passed, 8 deselected, 1 warning in 7.42 s; 1 642 missed, ratio 73.05 %). Those two failures did not reproduce on `0a6b132`, `afc1faa`, `a882ad4`, `ce833a6`, `6a2fc8d`, `a165be5`, `5cfdafe`, `0e799e6`, `e4ac5a0`, `d07ecc9`, `ce3b578`, `079eba2`, `4cd0f37`, `26d1010`, `deb98f6`, `aec3382`, `940d28d`, `89513f8`, or `f01c4b7`. The same two tests failed earlier on `sync/status-20261209` in 48197718145 (`de50478`, 2 failed, 181 passed, 4.13 s). |
| **Configure repo secrets + environments** | `CURSOR_API_KEY`, `DEV_SSH_*`, `PROD_SSH_*`, `SAP_DB_*`, `SL_*`, `POSTGRES_DSN`; `prod` env with required reviewers; branch protection requiring `ci.yml` |
| SQL login `bdx_readonly` on LDSAP | Reset/collect via `scripts/Fix-DevSapAccess.ps1` (Windows admin + Docker context `remote-prod`). Template: `docs/sql/reset_bdx_readonly.sql` (no password in git). Host-only collect: `scripts/fix-dev-sap-access.sh`. |
| Deploy `docker-compose.yml` on 192.168.82.33 | after the SQL login exists; PG is already there |
| MQTT / Kafka broker | set `MQTT_ENABLED=true`+`MQTT_HOST` or `KAFKA_ENABLED=true`+`KAFKA_BOOTSTRAP_SERVERS`; `pip install -e .[mqtt]` / `.[kafka]` |
| Run collector against PROD | read-only; but **needs a separate PG database** (or mode-prefixed `source_key`) to avoid mixing DEV/PROD data in `order_state`. Currently only single-order probes done |
| SAP write-back real use | Real Service Layer writes on the host stay off until an operator opens the dry-run guard in the host environment. `.env.example` on `main` already disables that guard (line 24). These three documents do not repeat the assignment, and this run does not edit `.env.example`. Operations: release/close/cancel/report-production |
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
├── tests/                 # unit tests + tests/integration/ (CI deselects the 8 integration tests)
├── scripts/               # ci_triage.py, pr_review.py, create_pr.py, dora_metrics.py
├── Dockerfile, docker-compose.yml
├── AGENTS.md              # canonical agent guide (SAP safety, invariants, workflow)
└── docs/                  # ARCHITECTURE, SAP_MAPPING, PROJECT_STATUS, PROJECT_GOALS, REQUIREMENTS (+ dora-metrics.md weekly)
```

Repo-root (sibling of `bdx-intelligence/`):

```
├── .github/workflows/     # ci, integration, deploy-dev, deploy-prod, ci-triage,
│                          #   pr-review, auto-merge, dora
└── .cursor/
    ├── prompts/           # from-notion-spec, triage-issue, feature, bugfix, refactor, testgen, sync-coordinator
    ├── rules/             # bdx-conventions.mdc, dev-sync.mdc (alwaysApply)
    └── skills/dev-sync/   # sync coordinator procedure
```
