# BDX Intelligence – Projektziele

> **Zuletzt abgeglichen:** 2027-01-01 00:37 (UTC+1)
> Operativer Stand: `docs/PROJECT_STATUS.md`. Neue Wünsche: `docs/REQUIREMENTS.md`.
> Dieser erste Abgleich übernimmt den Stand aus `PROJECT_STATUS.md` (Stand 2026-11-07 19:51 UTC+1). IDs bleiben stabil.

## Aktiv

### G4 – Sprint 004 landen

- **Status:** in Arbeit
- **Ziel:** CI/CD, Quality-Gates, Integrationstests und den HOTL-Workflow auf `main` haben, mit Secrets, `prod`-Environment und Branch Protection.
- **Stand:** Sprint-004-Code liegt auf `origin/main` (`e913cd2`, 2026-12-28 15:13 UTC, nur DORA-Snapshot). Neuester Produkt-Commit ist `71e8726` (#190, 2026-11-21). Diese Sitzung startet mit HEAD `e913cd2` (sauber); der Worktree-Branch davor war `cursor/projektstatus-und-dokumentationsabgleich-f21e`. Das Paris-Datum ist 2027-01-01, deshalb startet dieser Lauf `sync/status-20270101` von `origin/main` und lässt den Cursor-Branch ungepusht (`git ls-remote` für diesen Ref war leer). Die Dokumente wurden zuerst von `origin/sync/status-20261231` gelesen (`1a889a1`, 2026-12-31 22:34 UTC, 25 voraus und 0 zurück). PR #237 ist der offene PR für `sync/status-20261231`, nicht Entwurf, mergeable und CLEAN (Basis-SHA `e913cd2`, Kopf `1a889a1`, 25 Commits). Der Pytest-Check auf diesem Kopf ist bestanden (abgeschlossen 2026-12-31 22:35:07 UTC). Dieser Lauf lässt PR #237 offen und mergt ihn nicht. PR #236 (`b34ce76`, 24 voraus, 0 zurück, Basis `e913cd2`) bleibt CLEAN. PR #235 (`da84e4e`, 24 voraus, 0 zurück, Basis `e913cd2`) bleibt CLEAN. PR #233 (`067a6e4`, 25 voraus, 0 zurück, Basis `e913cd2`) bleibt CLEAN. PR #234 (`b091a94`, 1 voraus, 0 zurück, Basis `e913cd2`) bleibt CLEAN. PR #219 (`cc428f1`) bleibt UNSTABLE. PRs #216–#237 bleiben offen. Die Docs-CI auf `1a889a1` (Lauf 1381, Run 53049280149, erstellt 2026-12-31 22:34 UTC, aktualisiert 22:35 UTC) ist bestanden: Pytest 183 bestanden, 8 abgewählt, 1 Warnung, 4,66 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 offen). Die Logzeile ist `Required test coverage of 68% reached. Total coverage: 73.30%`. Die vorherige Docs-CI auf `9064331` (Lauf 1380) ist bestanden: 183 bestanden, 6,20 s, Abdeckung 73,30 %. Die Docs-CI auf `b7451f2` (Lauf 1379) ist bestanden: 183 bestanden, 6,60 s, Abdeckung 73,30 %. Die Docs-CI auf `402a46b` (Lauf 1378) ist bestanden: 183 bestanden, 6,76 s, Abdeckung 73,30 %. Die Docs-CI auf `c4dc261` (Lauf 1377) ist bestanden: 183 bestanden, 6,02 s, Abdeckung 73,30 %. Die Docs-CI auf `b266bca` (Lauf 1376) ist bestanden: 183 bestanden, 6,40 s, Abdeckung 73,30 %. Die Docs-CI auf `ec123dc` (Lauf 1375) ist bestanden: 183 bestanden, 3,88 s, Abdeckung 73,30 %. Die Docs-CI auf `9911e11` (Lauf 1374) ist bestanden: 183 bestanden, 4,57 s, Abdeckung 73,30 %. Die Docs-CI auf `4da65ed` (Lauf 1373) ist bestanden: 183 bestanden, 7,23 s, Abdeckung 73,30 %. Die Docs-CI auf `c39415d` (Lauf 1372) ist bestanden: 183 bestanden, 4,85 s, Abdeckung 73,30 %. Die Docs-CI auf `106d48d` (Lauf 1371) ist bestanden: 183 bestanden, 6,35 s, Abdeckung 73,30 %. Die Docs-CI auf `37612dd` (Lauf 1370) ist bestanden: 183 bestanden, 6,76 s, Abdeckung 73,30 %. Die Docs-CI auf `5513de6` (Lauf 1360) ist fehlgeschlagen: 2 fehlgeschlagen, 181 bestanden, Abdeckung 73,05 %. `tests/test_diagnosis.py::test_lateness_scrap_when_no_material_context` und `tests/test_diagnosis.py::test_lateness_waiting_idle` sind mit `AttributeError: 'NoneType' object has no attribute 'cause'` fehlgeschlagen. Die Docs-CI auf `3d12a91` (Lauf 1359) ist auf dieselbe Weise fehlgeschlagen. CI `total_count` ist 1381. Docker-Smoke hat `import ok` gedruckt. Auto-merge 53049280170 (Laufnummer 1358) hat geloggt `No 'trivial' label — skipping auto-merge.` Auto-merge 53042248202 (Laufnummer 1357, Kopf `9064331`) ist bestanden und hat geloggt `No 'trivial' label — skipping auto-merge.` Auto-merge `total_count` ist 1358. Die Ruleset-Liste hat Länge 0. Das Branch-Objekt von `main` meldet `protected` false, `protection.enabled` ist vorhanden und false, und Required-Status-Checks haben Enforcement `off` (Contexts 0, Checks 0). Der Branch-Protection-Endpunkt antwortete HTTP 403 (`Resource not accessible by integration`). `prod` hat keine Protection-Rules und es gibt keinen `prod`-Branch (HTTP 404). Die Nightly 52946747298 (Nummer 53, 2026-12-31 10:18 UTC, Kopf `e913cd2`) scheitert beim Installieren von ODBC Driver 18. Der Cron bleibt `0 3 * * *` UTC. Integration `total_count` ist 53. Der Slot 2026-12-31 03:00 UTC war bei diesem Lesezugriff (2026-12-31 23:37 UTC) erreicht. Für diesen Slot wurde kein Schedule-Lauf um 03:00 UTC angelegt. Nummer 53 wurde um 10:18 UTC angelegt. Der Slot 2027-01-01 03:00 UTC war bei diesem Lesezugriff noch nicht erreicht. Lint Cleanup Nummer 8 hat `chore/ruff-cleanup-20261227` auf `0c14ace` gepusht; für diesen Kopf gibt es keinen Pull Request. Der vorherige Lauf 7 hat `chore/ruff-cleanup-20261220` auf `4c25413` gepusht; auch für diesen Kopf gibt es keinen Pull Request. Lint Cleanup `total_count` ist 8. Der DORA-Cron ist `0 6 * * 1` UTC. Der neueste DORA-Lauf ist Nummer 8 und hat `e913cd2` committet. DORA `total_count` ist 8. `pr-review.yml` lädt nicht (Lauf 1388, Kopf `1a889a1`, keine Jobs, erstellt und aktualisiert 2026-12-31 22:34:34 UTC). Der vorherige Sync-Branch-Fehlschlag ist Lauf 1387 (Kopf `9064331`). pr-review `total_count` ist 1388. Die CI des Commits, den dieser Lauf hinzufügt, steht in diesem Text nicht. Secrets, Reviewer und Branch Protection bleiben offen. Details: Git-Snapshot in `PROJECT_STATUS.md`.
- **Akzeptanz:** Sprint-004-Baum ist committet und gemergt. `CURSOR_API_KEY`, Deploy-Secrets und die nächtlichen Integrations-Secrets sind gesetzt. `prod` hat erforderliche Reviewer. `main` verlangt den Check aus `ci.yml`.

### G5 – SQL-Login `bdx_readonly`

- **Status:** offen
- **Ziel:** Read-only SQL-Login auf LDSAP, damit der Collector ohne Windows-Integrated-Auth im Container läuft.
- **Stand:** Skripte `create_bdx_readonly.sql` / `reset_bdx_readonly.sql` + Automatisierung `scripts/Fix-DevSapAccess.ps1` (R006, auf `origin/main` via #190). Login/CONNECT auf LDSAP war zuletzt fehlgeschlagen (Dashboard-Stand eingefroren); Reset muss einmal als Windows-Admin gegen LDSAP laufen.
- **Akzeptanz:** Login angelegt, Collector verbindet sich damit read-only. Kein Schreibrecht auf dem SAP-SQL-Server.

### G6 – Container-Deploy auf dem Docker-Host

- **Status:** in Arbeit
- **Ziel:** `docker-compose.yml` auf 192.168.82.33 betreiben. Postgres läuft dort bereits.
- **Abhängigkeit:** G5 ist nicht mehr Voraussetzung für den laufenden DEV-Deploy.
- **Stand:** Letzter grüner Deploy to DEV bleibt 2026-11-21 für `71e8726` (#190, Lauf 44880160990, aktualisiert 07:27:01 UTC). Der DORA-Snapshot auf `main` (erzeugt 2026-12-28 15:13 UTC) deckt die letzten 30 Tage seit 2026-11-28 ab und listet 0 Deploys. `.runtime/last-deploy-sha` auf `main` bleibt `6ccc036` (2026-11-07) und hinkt Actions hinterher. R005 (Schema head `008`, Q2P-Grants, Quoter ENABLED) ist host-seitig offen.
- **Akzeptanz:** `collector` und `api` laufen im Compose-Stack, `/health/live` ist grün, `SL_DRY_RUN` bleibt auf dem DEV-Host `true`, bis ein Operator es bewusst umstellt.

### G7 – MQTT- oder Kafka-Broker

- **Status:** offen
- **Ziel:** Gebaute Publisher gegen einen echten Broker laufen lassen.
- **Stand:** `MqttPublisher` / `KafkaPublisher` / `RecordingPublisher` und Diagnose über `build_all_publishers` (R002, auf `origin/main`). `MQTT_ENABLED=false`, kein Broker konfiguriert.
- **Akzeptanz:** Entweder `MQTT_ENABLED=true` plus `MQTT_HOST`, oder `KAFKA_ENABLED=true` plus `KAFKA_BOOTSTRAP_SERVERS`. Events verlassen den Collector, Fehler im Broker brechen den Collector nicht.

### G8 – PROD-Lesebetrieb

- **Status:** offen
- **Ziel:** Collector read-only gegen `SBO_LEISINGER`, ohne DEV- und PROD-Daten in `order_state` zu mischen.
- **Stand:** Einzelaufträge probeweise gelesen. R001: Health/Diagnose warnen bei `SAP_MODE=prod` ohne `POSTGRES_DSN_PROD` und melden Alembic-Revision. Host-seitig eigene PG-DB bzw. Mode-Prefix noch offen.
- **Akzeptanz:** Eigene Postgres-Datenbank oder mode-prefixed `source_key`. Keine Schreibzugriffe auf SAP MSSQL. `SL_DRY_RUN` bleibt unberührt.

### G10 – Quoter Deep-Link in Promise

- **Status:** in Arbeit (BDX-Seite geliefert)
- **Ziel:** Aus der Promise-Akte fehlende Technik/Kalkulation im Quoter klären und mit `return_url` zurückkehren → Recompute.
- **Stand:** R003 liegt auf `origin/main` (#188): `QUOTER_UI_URL`, `build_quoter_work_url`, API `POST …/quoter-link`, Promise-UI Buttons + Return-Handling. Quoter-Repo muss `/work` und Fertig-Redirect noch liefern (siehe `docs/QUOTER_DEEP_LINK.md`).
- **Akzeptanz:** Gap „Im Quoter klären“ öffnet Deep Link; nach Save kehrt der Browser zur Akte zurück und Gaps/Evidence aktualisieren sich.

## Erledigt

### G1 – SAP Read-only Collector

- **Status:** erledigt (Sprint 001, auf DEV in Betrieb)
- **Ziel:** Read-only-Verbindung zu SAP Business One, idempotente Änderungserkennung, REST und CLI.
- **Akzeptanz:** erfüllt. MSSQL-Kanal bleibt read-only.

### G2 – BDE, Maschinen, inkrementelles Lesen

- **Status:** erledigt (Sprint 002, auf DEV in Betrieb)
- **Ziel:** Inkrementeller SAP-Lesen, Maschinenzustand aus XMSK, BDE aus SCADA-Telemetrie.
- **Akzeptanz:** erfüllt. Statuscodes `P`/`R`/`L`/`C` bleiben wie gegen OWOR geprüft.

### G3 – Publishing, Dashboard, Write-back

- **Status:** erledigt als Code (Sprint 003). Broker und Deploy sind G6 und G7.
- **Ziel:** Events publizieren, Dashboard, Service-Layer-Write-back mit Audit.
- **Akzeptanz:** Code und DRY_RUN-Prüfung auf DEV sind da. Echte SL-Schreibvorgänge auf dem Host bleiben aus, bis ein Operator die Dry-Run-Sperre in der echten `.env` öffnet. `.env.example` auf `main` schaltet die Sperre aus (Zeile 24). Dieser Lauf ändert die Beispieldatei nicht.

## Geparkt

### G9 – Mehrere SAP-Firmen, SSO/SCIM

- **Status:** geparkt
- **Ziel:** Mehrere Company-DBs und SSO/SCIM. In `PROJECT_STATUS` als TBD geführt.
- **Akzeptanz:** noch nicht festgelegt. Neue Anforderungen dazu kommen nach `REQUIREMENTS.md`.
