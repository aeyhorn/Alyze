# BDX Intelligence – Project Status

> **Zuletzt aktualisiert:** 2026-12-12 16:37 (UTC+1)
> _Diese Zeile muss bei jeder Bearbeitung dieses Dokuments auf das aktuelle Datum + Uhrzeit gesetzt werden (siehe `AGENTS.md`, Abschnitt „Dokumentation“)._

| Sprint | Scope | Status |
|---|---|---|
| 001 | SAP read-only collector, event store, REST/CLI | ✅ complete (operational on DEV) |
| 002 | BDE adapter, machine adapter, incremental reading | ✅ complete (operational on DEV) |
| 003 | Event publishing (MQTT/Kafka), dashboard UI, SAP write-back | ✅ complete (MQTT/Kafka built, no broker yet; write-back DRY_RUN-verified) |
| 004 | CI/CD pipeline, quality-gate agents, integration tests, HOTL prompts | 🟡 on `origin/main` — branch protection, `prod` reviewers, nightly ODBC still open; newest settled docs CI 48986265016 succeeded (pytest 183 passed in 6.03 s, ratio 73.30 %; Docker smoke succeeded) |
| 005 | Quote-to-Promise cockpit (parallel inquiry evaluation) | ✅ merged – needs migration + Q2P SAP grants + optional Quoter on DEV |
| Promise | Promise Platform (Offer/Gaps/Agents/Portal) | ✅ merged (#41) – deploy migrations `007`+`008`; vision: `docs/VISION_PROMISE_PLATFORM.md` |
| TBD | Multi-company SAP, SSO/SCIM, container deployment | ⬜ open (SQL login script ready) |

Test suite: unit tests on SQLite in-memory + optional integration against DEV SAP/SL. Integration suite skips cleanly when DEV creds are absent.

## Git snapshot (reconciled 2026-12-12)

`origin/main` is still `9a742dd` (full `9a742ddb3f648f41854e63b64256a66e9254fd67`, 2026-12-07 17:59:30 UTC, `docs(dora): weekly metrics snapshot`, parent `1809dbe` full `1809dbe9413d600a5ecee04c70eb585d9e41eeb4`). From `71e8726` to that tip the only file change is `bdx-intelligence/docs/dora-metrics.md` (11 insertions, 11 deletions). The newest feature commit on `main` remains `71e8726`. The Paris date is still 2026-12-12, so this run continues `sync/status-20261212` and does not open a second pull request. It does not merge. The session started on `cursor/bc-ee98c5ba-7e43-42c3-94b7-c6c60c5a96ac-678a` at `9a742dd`, whose tip matched `origin/main`; the working tree was clean. No product pull request is open. 0 open issues. 201 open pull requests, all documentation (69 drafts): 193 titled `docs: reconcile project status and goals`, 5 titled `docs: reconcile project status, goals and requirements`, and one each titled `docs: reconcile project status, goals and requirements with main`, `docs: Projektstatus, Ziele und Anforderungen an main abgleichen`, and `docs: update PROJECT_STATUS.md – Sprint 004 complete`. PR #209 stays open on `sync/status-20261207` (head `63e53b3`, full `63e53b398957d036f87920021f96f031122dbd22`, 24 commits, base `1809dbe`, not a draft, mergeable, CLEAN, 24 ahead, 1 behind). PR #210 stays open on `cursor/bc-68c4d0ce-9edc-417c-8815-71a55257f316-e8f4` (head `1a111678`, full `1a111678c9b5c64806c97b7cacc09de5b8674cad`, 1 commit, base `9a742dd`, not a draft, mergeable, CLEAN, 1 ahead, 0 behind). PR #211 stays open on `sync/status-20261208` (head `856def0`, full `856def0fcffe38ef5e5670e7f02657ece6363955`, 24 commits, base `9a742dd`, not a draft, mergeable, CLEAN, 24 ahead, 0 behind). PR #212 stays open on `sync/status-20261209` (head `6bd5e8d`, full `6bd5e8d2e29abd2dcd0eb93548cf27c0fd3ca866`, 24 commits, base `9a742dd`, not a draft, mergeable, CLEAN, 24 ahead, 0 behind). PR #213 stays open on `sync/status-20261210` (head `e6d2205`, full `e6d220507a2f780af211474b256ff59e899bfef1`, 26 commits, base `9a742dd`, not a draft, mergeable, CLEAN, 26 ahead, 0 behind). PR #214 stays open on `sync/status-20261211` (head `01a70b0`, full `01a70b002023a3133f390c346b5396bb6bf6f7af`, 24 commits, base `9a742dd`, not a draft, mergeable, CLEAN, 24 ahead, 0 behind). PR #215 stays open on `sync/status-20261212` (head `710ff1e`, full `710ff1ed030d1b23a61a3d71ce3783dfd6933a59`, 16 commits, base `9a742dd`, not a draft, mergeable, CLEAN, 16 ahead, 0 behind). Settled docs CI 48986265016 for that head succeeded (pytest 183 passed, 6.03 s, ratio 73.30 %; Docker smoke succeeded), so `mergeStateStatus` is CLEAN at this read. 217 remote tips were not in `origin/main` at read time (179 `cursor/`, 33 `sync/status-*`, 5 `chore/ruff-cleanup-*`). This run leaves #209, #210, #211, #212, #213, #214, and #215 open, and does not merge.

Settled CI of `01a70b0` is run 48890455199 (number 897, pull_request, created 2026-12-11 22:35:51 UTC, updated 22:36:49 UTC): success. Pytest job 150355301173: 183 passed, 8 deselected, 1 warning in 6.16 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150355301773). Ruff (job 150355301573) and mypy (job 150355301757) stayed advisory success. `01a70b0` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. Auto-merge 48890455175 (number 874, created 2026-12-11 22:35:51 UTC, updated 22:36:00 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` The same product tree has an intermittent docs-CI failure of `test_lateness_scrap_when_no_material_context` and `test_lateness_waiting_idle` (`AttributeError` on `cause`). The latest such failure on `sync/status-20261211` is run 48683227106 (number 875, created 2026-12-11 00:37:38 UTC, updated 00:38:42 UTC, head `dbfebd2`): 2 failed, 181 passed, 8 deselected, 1 warning in 5.38 s (1 642 missed, ratio 73.05 %). The 68 % gate was reached; the job failed on the two tests. Those two failures did not reproduce on `01a70b0`. Prior settled docs CI 48881251771 on `99e8e30` also succeeded (183 passed, 6.50 s, ratio 73.30 %). `9a742dd` has four workflow runs, all nightlies (newest 48854507379, number 33, created 2026-12-11 19:05:54 UTC). The file cron remains `0 3 * * *` UTC. No schedule run has a created time on or after 2026-12-12. One schedule run has a created time on or after 2026-12-11: nightly 48854507379 (created 19:05:54 UTC, updated 19:06:15 UTC). Last push CI on `main` remains success for `71e8726` (run 44880160970, number 394, updated 2026-11-21 07:26 UTC). Settled CI of `6ea5f2c` is run 48899159938 (number 898, pull_request, created 2026-12-11 23:35:47 UTC, updated 23:36:44 UTC): success. Pytest job 150385400526: 183 passed, 8 deselected, 1 warning in 5.01 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150385400467). Ruff (job 150385400381) and mypy (job 150385399959) stayed advisory success. `6ea5f2c` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. Auto-merge 48899159947 (number 875, created 2026-12-11 23:35:47 UTC, updated 23:35:55 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` The two lateness failures did not reproduce on `6ea5f2c`. Settled CI of `36bb01e` is run 48907414748 (number 899, pull_request, created 2026-12-12 00:39:56 UTC, updated 00:40:46 UTC): failure. Pytest job 150413822181: 2 failed, 181 passed, 8 deselected, 1 warning in 4.94 s. The TOTAL line reports 73 % (6 093 statements, 1 642 missed; ratio 73.05 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.05%`. Docker smoke succeeded (job 150413821969). Ruff (job 150413822174) and mypy (job 150413822140) stayed advisory success. `36bb01e` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The same two tests failed again: `test_lateness_scrap_when_no_material_context` and `test_lateness_waiting_idle` (`AttributeError` on `cause`). The 68 % gate was reached; the job failed on the two tests. Auto-merge 48907414805 (number 876, created 2026-12-12 00:39:56 UTC, updated 00:40:05 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `beb525f` is run 48914043591 (number 900, pull_request, created 2026-12-12 01:37:39 UTC, updated 01:38:18 UTC): failure. Pytest job 150436407330: 183 passed, 8 deselected, 1 warning in 7.33 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke failed (job 150436407674) in step Build image: `curl` to `https://packages.microsoft.com/keys/microsoft.asc` returned HTTP 403 (exit code 2); the entrypoint step was skipped. Ruff (job 150436407736) and mypy (job 150436407656) stayed advisory success. `beb525f` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48914043478 (number 877, created 2026-12-12 01:37:39 UTC, updated 01:37:49 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `d2fb3be` is run 48920260532 (number 901, pull_request, created 2026-12-12 02:37:06 UTC, updated 02:38:11 UTC): success. Pytest job 150457419680: 183 passed, 8 deselected, 1 warning in 4.69 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150457419597). Ruff (job 150457419376) and mypy (job 150457419591) stayed advisory success. `d2fb3be` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48920260535 (number 878, created 2026-12-12 02:37:06 UTC, updated 02:37:14 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `e7ce9ec` is run 48926145193 (number 902, pull_request, created 2026-12-12 03:37:24 UTC, updated 03:38:15 UTC): success. Pytest job 150476999288: 183 passed, 8 deselected, 1 warning in 6.96 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150476999173). Ruff (job 150476998945) and mypy (job 150476999120) stayed advisory success. `e7ce9ec` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48926145250 (number 879, created 2026-12-12 03:37:24 UTC, updated 03:37:33 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `f416278` is run 48931659223 (number 903, pull_request, created 2026-12-12 04:36:33 UTC, updated 04:37:24 UTC): success. Pytest job 150495143176: 183 passed, 8 deselected, 1 warning in 7.67 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150495143082). Ruff (job 150495142754) and mypy (job 150495143094) stayed advisory success. `f416278` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48931659253 (number 880, created 2026-12-12 04:36:33 UTC, updated 04:36:48 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `8653f85` is run 48937278475 (number 904, pull_request, created 2026-12-12 05:38:24 UTC, updated 05:39:13 UTC): success. Pytest job 150513542771: 183 passed, 8 deselected, 1 warning in 5.27 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150513542691). Ruff (job 150513542820) and mypy (job 150513542855) stayed advisory success. `8653f85` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48937278465 (number 881, created 2026-12-12 05:38:24 UTC, updated 05:38:31 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `362c3f8` is run 48942551108 (number 905, pull_request, created 2026-12-12 06:37:33 UTC, updated 06:38:28 UTC): success. Pytest job 150530723725: 183 passed, 8 deselected, 1 warning in 7.37 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150530723721). Ruff (job 150530723740) and mypy (job 150530723452) stayed advisory success. `362c3f8` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48942551063 (number 882, created 2026-12-12 06:37:33 UTC, updated 06:37:45 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `5c0458c` is run 48947916768 (number 906, pull_request, created 2026-12-12 07:37:27 UTC, updated 07:38:15 UTC): success. Pytest job 150548025328: 183 passed, 8 deselected, 1 warning in 7.32 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150548025075). Ruff (job 150548025305) and mypy (job 150548025274) stayed advisory success. `5c0458c` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48947916770 (number 883, created 2026-12-12 07:37:27 UTC, updated 07:37:36 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `953d2af` is run 48953059106 (number 907, pull_request, created 2026-12-12 08:35:29 UTC, updated 08:36:24 UTC): success. Pytest job 150564582145: 183 passed, 8 deselected, 1 warning in 5.22 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150564582310). Ruff (job 150564582399) and mypy (job 150564582340) stayed advisory success. `953d2af` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48953059098 (number 884, created 2026-12-12 08:35:29 UTC, updated 08:35:37 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `3d61545` is run 48958639970 (number 908, pull_request, created 2026-12-12 09:36:56 UTC, updated 09:37:46 UTC): success. Pytest job 150582435238: 183 passed, 8 deselected, 1 warning in 4.73 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150582435273). Ruff (job 150582435254) and mypy (job 150582434961) stayed advisory success. `3d61545` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48958639961 (number 885, created 2026-12-12 09:36:56 UTC, updated 09:37:06 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `3467e2b` is run 48964250212 (number 909, pull_request, created 2026-12-12 10:38:40 UTC, updated 10:39:38 UTC): success. Pytest job 150600292292: 183 passed, 8 deselected, 1 warning in 5.85 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150600292085). Ruff (job 150600292336) and mypy (job 150600292337) stayed advisory success. `3467e2b` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48964250203 (number 886, created 2026-12-12 10:38:40 UTC, updated 10:38:48 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `87cf95c` is run 48969443641 (number 910, pull_request, created 2026-12-12 11:35:44 UTC, updated 11:36:36 UTC): success. Pytest job 150616647711: 183 passed, 8 deselected, 1 warning in 4.11 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150616647957). Ruff (job 150616647970) and mypy (job 150616647942) stayed advisory success. `87cf95c` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48969443646 (number 887, created 2026-12-12 11:35:44 UTC, updated 11:35:53 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `b5a604c` is run 48975831140 (number 911, pull_request, created 2026-12-12 12:45:27 UTC, updated 12:46:17 UTC): success. Pytest job 150636944426: 183 passed, 8 deselected, 1 warning in 5.26 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150636944381). Ruff (job 150636944116) and mypy (job 150636944384) stayed advisory success. `b5a604c` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48975831116 (number 888, created 2026-12-12 12:45:27 UTC, updated 12:45:43 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `ba86273` is run 48980536264 (number 912, pull_request, created 2026-12-12 13:35:31 UTC, updated 13:36:25 UTC): success. Pytest job 150652099380: 183 passed, 8 deselected, 1 warning in 7.48 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150652099273). Ruff (job 150652099394) and mypy (job 150652099176) stayed advisory success. `ba86273` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48980536263 (number 889, created 2026-12-12 13:35:31 UTC, updated 13:35:37 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` Settled CI of `710ff1e` is run 48986265016 (number 913, pull_request, created 2026-12-12 14:35:08 UTC, updated 14:35:59 UTC): success. Pytest job 150670343250: 183 passed, 8 deselected, 1 warning in 6.03 s. The TOTAL line reports 73 % (6 093 statements, 1 627 missed; ratio 73.30 %). The log line is `Required test coverage of 68% reached. Total coverage: 73.30%`. Docker smoke succeeded (job 150670343113). Ruff (job 150670342890) and mypy (job 150670343090) stayed advisory success. `710ff1e` differs from `origin/main` only in `PROJECT_STATUS.md` and `PROJECT_GOALS.md`. The two lateness tests did not fail on this run. Auto-merge 48986265267 (number 890, created 2026-12-12 14:35:08 UTC, updated 14:35:16 UTC) succeeded and logged `No 'trivial' label — skipping auto-merge.` CI for the commit this run adds is not in this text.

Last green Deploy to DEV: run 44880160990 for `71e8726` (run number 25, updated 2026-11-21 07:27 UTC). `bdx-intelligence/.runtime/last-deploy-sha` on `main` is still `6ccc036` (length 40) and lags Actions. `last-deploy-at` is `2026-11-07 21:50:15 +01:00`.

`main` reports `protected` false. The branch object this run includes `protection.enabled` false and required-status `enforcement_level` `off` (no contexts). Rulesets length 0. The protection resource returned HTTP 403, so the dedicated protection document was not re-read. Environments `CURSOR_API_KEY`, `dev` and `prod` have no protection rules. Nightly cron is `0 3 * * *` UTC. Newest nightly is run 48854507379 (created 2026-12-11 19:05:54 UTC, updated 19:06:15 UTC, head `9a742dd`, run number 33, schedule) and fails in step "Install ODBC Driver 18" (job 150228500370); the notify step also failed. `pr-review.yml` fails as a workflow file (run 48986255574, run number 920, `710ff1e`, zero jobs, event push, created and updated 2026-12-12 14:35:02 UTC). The prior push of `ba86273` failed the same way (run 48980526007, run number 919, zero jobs, 2026-12-12 13:35:25 UTC). The prior push of `b5a604c` failed the same way (run 48975234554, run number 918, zero jobs, 2026-12-12 12:39:13 UTC). The prior push of `87cf95c` failed the same way (run 48969439819, run number 917, zero jobs, 2026-12-12 11:35:41 UTC). The prior push of `3467e2b` failed the same way (run 48964245952, run number 916, zero jobs, 2026-12-12 10:38:37 UTC). The prior push of `3d61545` failed the same way (run 48958635975, run number 915, zero jobs, 2026-12-12 09:36:53 UTC). The prior push of `953d2af` failed the same way (run 48953053371, run number 914, zero jobs, 2026-12-12 08:35:26 UTC). The prior push of `5c0458c` failed the same way (run 48947910814, run number 913, zero jobs, 2026-12-12 07:37:23 UTC). The prior push of `362c3f8` failed the same way (run 48942546226, run number 912, zero jobs, 2026-12-12 06:37:29 UTC). The prior push of `8653f85` failed the same way (run 48937272545, run number 911, zero jobs, 2026-12-12 05:38:19 UTC). The prior push of `f416278` failed the same way (run 48931654633, run number 910, zero jobs, 2026-12-12 04:36:30 UTC). The prior push of `e7ce9ec` failed the same way (run 48926140253, run number 909, zero jobs, 2026-12-12 03:37:21 UTC). The prior push of `d2fb3be` failed the same way (run 48920254611, run number 908, zero jobs, 2026-12-12 02:37:03 UTC). The prior push of `beb525f` failed the same way (run 48914036094, run number 907, zero jobs, 2026-12-12 01:37:35 UTC). The prior push of `36bb01e` failed the same way (run 48907408807, run number 906, zero jobs, 2026-12-12 00:39:53 UTC). The prior push of `6ea5f2c` failed the same way (run 48899140495, run number 905, zero jobs, 2026-12-11 23:35:38 UTC). The prior push of `01a70b0` failed the same way (run 48890446186, run number 904, zero jobs, 2026-12-11 22:35:47 UTC). Auto-merge 48986265267 (run number 890, created 2026-12-12 14:35:08 UTC, updated 14:35:16 UTC) completed success and left PR #215 open (log line: `No 'trivial' label — skipping auto-merge.`). Auto-merge 48980536263 (run number 889, created 2026-12-12 13:35:31 UTC, updated 13:35:37 UTC) completed success and left PR #215 open (log line: `No 'trivial' label — skipping auto-merge.`). Auto-merge 48975831116 (run number 888, created 2026-12-12 12:45:27 UTC, updated 12:45:43 UTC) completed success and left PR #215 open (log line: `No 'trivial' label — skipping auto-merge.`). Auto-merge 48969443646 (run number 887, created 2026-12-12 11:35:44 UTC, updated 11:35:53 UTC) completed success and left PR #215 open (log line: `No 'trivial' label — skipping auto-merge.`). Auto-merge 48964250203 (run number 886, created 2026-12-12 10:38:40 UTC, updated 10:38:48 UTC) completed success and left PR #215 open (log line: `No 'trivial' label — skipping auto-merge.`). Auto-merge 48958639961 (run number 885, created 2026-12-12 09:36:56 UTC, updated 09:37:06 UTC) completed success and left PR #215 open (log line: `No 'trivial' label — skipping auto-merge.`). Auto-merge 48953059098 (run number 884, created 2026-12-12 08:35:29 UTC, updated 08:35:37 UTC) did the same. Auto-merge 48947916770 (run number 883, created 2026-12-12 07:37:27 UTC, updated 07:37:36 UTC) did the same. Queued, in-progress, waiting, pending, and requested workflow lists were empty at this read (2026-12-12 15:36 UTC). `origin/chore/ruff-cleanup-20261206` remains at `63bdfdb` (full `63bdfdbe7e375da8a920602534540733eec84cd3`, 1 ahead, 1 behind) with no open ruff pull request. Lint Cleanup 47651752962 remains a failure (updated 2026-12-06 12:53:30 UTC, head `1809dbe`, run number 5, schedule). `.env.example` on `main` disables the Service Layer dry-run guard (line 24, 16 characters). `origin/main`'s status document still contains that assignment in three places. These three documents contain that assignment 0 times. `.env.example` stays as on `main`.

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
| **`.github/workflows/pr-review.yml`** | 🟡 on `origin/main`, workflow file fails | Intended path: on PR open/sync/reopen → `scripts/pr_review.py` posts one advisory comment. Run 48986255574 (number 920, `710ff1e`, event push, created and updated 2026-12-12 14:35:02 UTC) fails before any job starts (zero jobs, workflow file issue). The prior push of `ba86273` failed the same way (run 48980526007, number 919, 2026-12-12 13:35:25 UTC). The prior push of `b5a604c` failed the same way (run 48975234554, number 918, 2026-12-12 12:39:13 UTC). The prior push of `87cf95c` failed the same way (run 48969439819, number 917, 2026-12-12 11:35:41 UTC). The prior push of `3467e2b` failed the same way (run 48964245952, number 916, 2026-12-12 10:38:37 UTC). The prior push of `3d61545` failed the same way (run 48958635975, number 915, 2026-12-12 09:36:53 UTC). The prior push of `953d2af` failed the same way (run 48953053371, number 914, 2026-12-12 08:35:26 UTC). The prior push of `5c0458c` failed the same way (run 48947910814, number 913, 2026-12-12 07:37:23 UTC). The prior push of `362c3f8` failed the same way (run 48942546226, number 912, 2026-12-12 06:37:29 UTC). The prior push of `8653f85` failed the same way (run 48937272545, number 911, 2026-12-12 05:38:19 UTC). The prior push of `f416278` failed the same way (run 48931654633, number 910, 2026-12-12 04:36:30 UTC). The prior push of `e7ce9ec` failed the same way (run 48926140253, number 909, 2026-12-12 03:37:21 UTC). The prior push of `d2fb3be` failed the same way (run 48920254611, number 908, 2026-12-12 02:37:03 UTC). The prior push of `beb525f` failed the same way (run 48914036094, number 907, 2026-12-12 01:37:35 UTC). The prior push of `36bb01e` failed the same way (run 48907408807, number 906, 2026-12-12 00:39:53 UTC). The prior push of `6ea5f2c` failed the same way (run 48899140495, number 905, 2026-12-11 23:35:38 UTC). The prior push of `01a70b0` failed the same way (run 48890446186, number 904, 2026-12-11 22:35:47 UTC). |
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
| **Sprint 004 ops** | Tree is on `origin/main` (`9a742dd`, parent `1809dbe`). Newest settled docs CI 48986265016 succeeded (pytest 183 passed, 6.03 s, ratio 73.30 %; Docker smoke succeeded). Prior settled docs CI 48980536264 also succeeded (pytest 183 passed, 7.48 s, ratio 73.30 %). Earlier settled docs CI 48975831140 also succeeded (pytest 183 passed, 5.26 s, ratio 73.30 %). Earlier settled docs CI 48969443641 also succeeded (pytest 183 passed, 4.11 s, ratio 73.30 %). Earlier settled docs CI 48964250212 also succeeded (pytest 183 passed, 5.85 s, ratio 73.30 %). Earlier settled docs CI 48958639970 also succeeded (pytest 183 passed, 4.73 s, ratio 73.30 %). Earlier settled docs CI 48953059106 also succeeded (pytest 183 passed, 5.22 s, ratio 73.30 %). Earlier settled docs CI 48947916768 also succeeded (pytest 183 passed, 7.32 s, ratio 73.30 %). Earlier docs CI 48914043591 failed on Docker smoke HTTP 403 while pytest passed (183 passed, 7.33 s, ratio 73.30 %). Remaining: branch protection (`main` unprotected), `prod` reviewers, nightly ODBC install (run 48854507379, number 33, head `9a742dd`) |
| **Lateness tests** | Newest settled docs CI 48986265016 (14:35 UTC, `710ff1e`, docs-only) did not fail those tests: 183 passed, 8 deselected, 1 warning in 6.03 s; TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %. The 68 % gate was reached. Docker smoke job 150670343113 succeeded. The prior docs CI 48980536264 (13:36 UTC, `ba86273`, docs-only) did not fail those tests: 183 passed, 8 deselected, 1 warning in 7.48 s; TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %. The 68 % gate was reached. Docker smoke job 150652099273 succeeded. The prior docs CI 48975831140 (12:46 UTC, `b5a604c`) also passed those tests: 183 passed, 8 deselected, 1 warning in 5.26 s; TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %. The 68 % gate was reached. Docker smoke job 150636944381 succeeded. The prior docs CI 48969443641 (11:36 UTC, `87cf95c`) also passed those tests: 183 passed, 8 deselected, 1 warning in 4.11 s; TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %. The 68 % gate was reached. Docker smoke job 150616647957 succeeded. The prior docs CI 48964250212 (10:39 UTC, `3467e2b`) also passed those tests: 183 passed, 8 deselected, 1 warning in 5.85 s; TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %. The 68 % gate was reached. Docker smoke job 150600292085 succeeded. The prior docs CI 48958639970 (09:37 UTC, `3d61545`) also passed those tests: 183 passed, 8 deselected, 1 warning in 4.73 s; TOTAL 73 %, 6 093 statements, 1 627 missed, ratio 73.30 %. The 68 % gate was reached. Docker smoke job 150582435273 succeeded. The prior docs CI 48953059106 (08:36 UTC, `953d2af`) also passed those tests (183 passed, 5.22 s, ratio 73.30 %; Docker smoke job 150564582310 succeeded). The prior docs CI 48947916768 (07:38 UTC, `5c0458c`) also passed those tests (183 passed, 7.32 s, ratio 73.30 %; Docker smoke job 150548025075 succeeded). The prior docs CI 48942551108 (06:38 UTC, `362c3f8`) also passed those tests (183 passed, 7.37 s, ratio 73.30 %; Docker smoke job 150530723721 succeeded). The prior docs CI 48937278475 (05:39 UTC, `8653f85`) also passed those tests (183 passed, 5.27 s, ratio 73.30 %; Docker smoke job 150513542691 succeeded). The prior docs CI 48931659223 (04:37 UTC, `f416278`) also passed those tests (183 passed, 7.67 s, ratio 73.30 %; Docker smoke job 150495143082 succeeded). The prior docs CI 48926145193 (03:38 UTC, `e7ce9ec`) also passed those tests (183 passed, 6.96 s, ratio 73.30 %; Docker smoke job 150476999173 succeeded). The earlier docs CI 48920260532 (02:38 UTC, `d2fb3be`) also passed those tests (183 passed, 4.69 s, ratio 73.30 %; Docker smoke job 150457419597 succeeded). The earlier docs CI 48914043591 (01:38 UTC, `beb525f`) also passed those tests (183 passed, 7.33 s, ratio 73.30 %) and still failed because Docker smoke job 150436407674 got HTTP 403 from `https://packages.microsoft.com/keys/microsoft.asc`. The two tests failed on docs CI 48907414748 (00:40 UTC, `36bb01e`: 2 failed, 181 passed, 4.94 s, ratio 73.05 %) and on 48683227106 (00:38 UTC, `dbfebd2`: 2 failed, 181 passed, 5.38 s, ratio 73.05 %) and did not reproduce on `6ea5f2c` (48899159938, 183 passed, 5.01 s, ratio 73.30 %) or on `01a70b0` (48890455199, 183 passed, 6.16 s, ratio 73.30 %). |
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
