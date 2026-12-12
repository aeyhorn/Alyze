# BDX Intelligence – Projektziele

> **Zuletzt abgeglichen:** 2026-12-12 12:35 (UTC+1)
> Operativer Stand: `docs/PROJECT_STATUS.md`. Neue Wünsche: `docs/REQUIREMENTS.md`.
> Dieser erste Abgleich übernimmt den Stand aus `PROJECT_STATUS.md` (Stand 2026-11-07 19:51 UTC+1). IDs bleiben stabil.

## Aktiv

### G4 – Sprint 004 landen

- **Status:** in Arbeit
- **Ziel:** CI/CD, Quality-Gates, Integrationstests und den HOTL-Workflow auf `main` haben, mit Secrets, `prod`-Environment und Branch Protection.
- **Stand:** Sprint-004-Code liegt auf `origin/main`. Die Spitze ist `9a742dd` (voll `9a742ddb3f648f41854e63b64256a66e9254fd67`, 2026-12-07 17:59 UTC, DORA-Snapshot, Eltern `1809dbe`). Von `71e8726` bis zu dieser Spitze ändert sich nur `bdx-intelligence/docs/dora-metrics.md` (11 Zeilen hin, 11 weg). Der neueste Feature-Commit bleibt `71e8726`. Der CI-Gate ist 68 %. Die vorherige abgerechnete Docs-CI 48899159938 (Nummer 898, erstellt 2026-12-11 23:35:47 UTC, aktualisiert 23:36:44 UTC, `6ea5f2c`, nur Doku-Delta auf `sync/status-20261212`) ist grün: Pytest-Job 150385400526, 183 passed, 8 deselected, 1 warning in 5,01 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 150385400467) sowie Ruff (Job 150385400381) und mypy (Job 150385399959, advisory) sind grün. Auto-merge 48899159947 (Nummer 875, erstellt 2026-12-11 23:35:47 UTC, aktualisiert 23:35:55 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ Dieselben zwei Lateness-Tests sind auf der Docs-CI 48683227106 (00:38 UTC, `dbfebd2`, 2 failed, 181 passed, Verhältnis 73,05 %) fehlgeschlagen und auf `6ea5f2c` nicht. Die vorherige abgerechnete Docs-CI 48890455199 auf `01a70b0` war grün (183 passed, 6,16 s, Verhältnis 73,30 %). Die Docs-CI 48907414748 (Nummer 899, erstellt 2026-12-12 00:39:56 UTC, aktualisiert 00:40:46 UTC, `36bb01e`, nur Doku-Delta auf `sync/status-20261212`) ist rot: Pytest-Job 150413822181, 2 failed, 181 passed, 8 deselected, 1 warning in 4,94 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 642 missed; Verhältnis 73,05 %). Das 68-%-Gate ist erreicht; der Job scheitert an `test_lateness_scrap_when_no_material_context` und `test_lateness_waiting_idle` (`AttributeError` auf `cause`). Docker-Smoke (Job 150413821969) sowie Ruff (Job 150413822174) und mypy (Job 150413822140, advisory) sind grün. Auto-merge 48907414805 (Nummer 876, erstellt 2026-12-12 00:39:56 UTC, aktualisiert 00:40:05 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ Offen: Branch Protection (`main` meldet `protected` false; `protection.enabled` false, `enforcement_level` `off`; Protection-Ressource HTTP 403), `prod` ohne Protection Rules, Nightly-ODBC (Run 48854507379, Nummer 33, erstellt 2026-12-11 19:05:54 UTC, aktualisiert 19:06:15 UTC, Head `9a742dd`, Schritt „Install ODBC Driver 18“; Notify fehlgeschlagen) und `pr-review.yml` (Run 48964245952, Nummer 916, `3467e2b`, keine Jobs, 2026-12-12 10:38:37 UTC; davor 48958635975, Nummer 915, `3d61545`; davor 48953053371, Nummer 914, `953d2af`). Der Cron bleibt `0 3 * * *` UTC. Kein Schedule-Lauf hat eine Erstellzeit am oder nach 2026-12-12. Ein Schedule-Lauf hat eine Erstellzeit am oder nach 2026-12-11 (Nightly 33). Die vorherige abgerechnete Docs-CI 48914043591 (Nummer 900, erstellt 2026-12-12 01:37:39 UTC, aktualisiert 01:38:18 UTC, `beb525f`, nur Doku-Delta auf `sync/status-20261212`) ist rot, weil der Docker-Smoke (Job 150436407674) beim Holen von `https://packages.microsoft.com/keys/microsoft.asc` HTTP 403 bekam. Pytest-Job 150436407330 ist grün: 183 passed, 8 deselected, 1 warning in 7,33 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Die zwei Lateness-Tests sind auf diesem Lauf nicht fehlgeschlagen. Ruff (Job 150436407736) und mypy (Job 150436407656, advisory) sind grün. Auto-merge 48914043478 (Nummer 877, erstellt 2026-12-12 01:37:39 UTC, aktualisiert 01:37:49 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ Die vorherige abgerechnete Docs-CI 48920260532 (Nummer 901, erstellt 2026-12-12 02:37:06 UTC, aktualisiert 02:38:11 UTC, `d2fb3be`, nur Doku-Delta auf `sync/status-20261212`) ist grün: Pytest-Job 150457419680, 183 passed, 8 deselected, 1 warning in 4,69 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 150457419597) sowie Ruff (Job 150457419376) und mypy (Job 150457419591, advisory) sind grün. Die zwei Lateness-Tests sind auf diesem Lauf nicht fehlgeschlagen. Auto-merge 48920260535 (Nummer 878, erstellt 2026-12-12 02:37:06 UTC, aktualisiert 02:37:14 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ Die vorherige abgerechnete Docs-CI 48926145193 (Nummer 902, erstellt 2026-12-12 03:37:24 UTC, aktualisiert 03:38:15 UTC, `e7ce9ec`, nur Doku-Delta auf `sync/status-20261212`) ist grün: Pytest-Job 150476999288, 183 passed, 8 deselected, 1 warning in 6,96 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 150476999173) sowie Ruff (Job 150476998945) und mypy (Job 150476999120, advisory) sind grün. Die zwei Lateness-Tests sind auf diesem Lauf nicht fehlgeschlagen. Auto-merge 48926145250 (Nummer 879, erstellt 2026-12-12 03:37:24 UTC, aktualisiert 03:37:33 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ Die vorherige abgerechnete Docs-CI 48931659223 (Nummer 903, erstellt 2026-12-12 04:36:33 UTC, aktualisiert 04:37:24 UTC, `f416278`, nur Doku-Delta auf `sync/status-20261212`) ist grün: Pytest-Job 150495143176, 183 passed, 8 deselected, 1 warning in 7,67 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 150495143082) sowie Ruff (Job 150495142754) und mypy (Job 150495143094, advisory) sind grün. Die zwei Lateness-Tests sind auf diesem Lauf nicht fehlgeschlagen. Auto-merge 48931659253 (Nummer 880, erstellt 2026-12-12 04:36:33 UTC, aktualisiert 04:36:48 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ Die vorherige abgerechnete Docs-CI 48937278475 (Nummer 904, erstellt 2026-12-12 05:38:24 UTC, aktualisiert 05:39:13 UTC, `8653f85`, nur Doku-Delta auf `sync/status-20261212`) ist grün: Pytest-Job 150513542771, 183 passed, 8 deselected, 1 warning in 5,27 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 150513542691) sowie Ruff (Job 150513542820) und mypy (Job 150513542855, advisory) sind grün. Die zwei Lateness-Tests sind auf diesem Lauf nicht fehlgeschlagen. Auto-merge 48937278465 (Nummer 881, erstellt 2026-12-12 05:38:24 UTC, aktualisiert 05:38:31 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ Die vorherige abgerechnete Docs-CI 48942551108 (Nummer 905, erstellt 2026-12-12 06:37:33 UTC, aktualisiert 06:38:28 UTC, `362c3f8`, nur Doku-Delta auf `sync/status-20261212`) ist grün: Pytest-Job 150530723725, 183 passed, 8 deselected, 1 warning in 7,37 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 150530723721) sowie Ruff (Job 150530723740) und mypy (Job 150530723452, advisory) sind grün. Die zwei Lateness-Tests sind auf diesem Lauf nicht fehlgeschlagen. Auto-merge 48942551063 (Nummer 882, erstellt 2026-12-12 06:37:33 UTC, aktualisiert 06:37:45 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ Die vorherige abgerechnete Docs-CI 48947916768 (Nummer 906, erstellt 2026-12-12 07:37:27 UTC, aktualisiert 07:38:15 UTC, `5c0458c`, nur Doku-Delta auf `sync/status-20261212`) ist grün: Pytest-Job 150548025328, 183 passed, 8 deselected, 1 warning in 7,32 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 150548025075) sowie Ruff (Job 150548025305) und mypy (Job 150548025274, advisory) sind grün. Die zwei Lateness-Tests sind auf diesem Lauf nicht fehlgeschlagen. Auto-merge 48947916770 (Nummer 883, erstellt 2026-12-12 07:37:27 UTC, aktualisiert 07:37:36 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ Die vorherige abgerechnete Docs-CI 48953059106 (Nummer 907, erstellt 2026-12-12 08:35:29 UTC, aktualisiert 08:36:24 UTC, `953d2af`, nur Doku-Delta auf `sync/status-20261212`) ist grün: Pytest-Job 150564582145, 183 passed, 8 deselected, 1 warning in 5,22 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 150564582310) sowie Ruff (Job 150564582399) und mypy (Job 150564582340, advisory) sind grün. Die zwei Lateness-Tests sind auf diesem Lauf nicht fehlgeschlagen. Auto-merge 48953059098 (Nummer 884, erstellt 2026-12-12 08:35:29 UTC, aktualisiert 08:35:37 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ Die vorherige abgerechnete Docs-CI 48958639970 (Nummer 908, erstellt 2026-12-12 09:36:56 UTC, aktualisiert 09:37:46 UTC, `3d61545`, nur Doku-Delta auf `sync/status-20261212`) ist grün: Pytest-Job 150582435238, 183 passed, 8 deselected, 1 warning in 4,73 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 150582435273) sowie Ruff (Job 150582435254) und mypy (Job 150582434961, advisory) sind grün. Die zwei Lateness-Tests sind auf diesem Lauf nicht fehlgeschlagen. Auto-merge 48958639961 (Nummer 885, erstellt 2026-12-12 09:36:56 UTC, aktualisiert 09:37:06 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ Die neueste abgerechnete Docs-CI 48964250212 (Nummer 909, erstellt 2026-12-12 10:38:40 UTC, aktualisiert 10:39:38 UTC, `3467e2b`, nur Doku-Delta auf `sync/status-20261212`) ist grün: Pytest-Job 150600292292, 183 passed, 8 deselected, 1 warning in 5,85 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 150600292085) sowie Ruff (Job 150600292336) und mypy (Job 150600292337, advisory) sind grün. Die zwei Lateness-Tests sind auf diesem Lauf nicht fehlgeschlagen. Auto-merge 48964250203 (Nummer 886, erstellt 2026-12-12 10:38:40 UTC, aktualisiert 10:38:48 UTC) ist grün; die Logzeile lautet „No 'trivial' label — skipping auto-merge.“ PR #215 (Head `3467e2b`, 12 Commits, Base `9a742dd`, Branch `sync/status-20261212`) ist bei diesem Lesen mergeable und CLEAN. PR #214 (Head `01a70b0`, 24 Commits, Base `9a742dd`, Branch `sync/status-20261211`) bleibt mergeable und CLEAN. Die Sitzung startete auf `cursor/bc-eadc0a5c-6589-4876-8760-dbd95c6375bf-29b4` bei `9a742dd`. Das Pariser Datum ist 2026-12-12, deshalb führt dieser Lauf `sync/status-20261212` weiter, öffnet keinen zweiten Pull Request und lässt #209, #210, #211, #212, #213, #214 und #215 offen. Die CI des Commits, den dieser Lauf hinzufügt, steht hier noch nicht.
- **Akzeptanz:** Sprint-004-Baum ist committet und gemergt. `CURSOR_API_KEY`, Deploy-Secrets und die nächtlichen Integrations-Secrets sind gesetzt. `prod` hat erforderliche Reviewer. `main` verlangt den Check aus `ci.yml`.

### G5 – SQL-Login `bdx_readonly`

- **Status:** offen
- **Ziel:** Read-only SQL-Login auf LDSAP, damit der Collector ohne Windows-Integrated-Auth im Container läuft.
- **Stand:** Skripte `create_bdx_readonly.sql` / `reset_bdx_readonly.sql` + Automatisierung `scripts/Fix-DevSapAccess.ps1` (R006). Login/CONNECT auf LDSAP war zuletzt fehlgeschlagen (Dashboard-Stand eingefroren); Reset muss einmal als Windows-Admin gegen LDSAP laufen.
- **Akzeptanz:** Login angelegt, Collector verbindet sich damit read-only. Kein Schreibrecht auf dem SAP-SQL-Server.

### G6 – Container-Deploy auf dem Docker-Host

- **Status:** in Arbeit
- **Ziel:** `docker-compose.yml` auf 192.168.82.33 betreiben. Postgres läuft dort bereits.
- **Abhängigkeit:** G5 ist nicht mehr Voraussetzung für den laufenden DEV-Deploy.
- **Stand:** Letzter grüner Deploy to DEV ist Run 44880160990 für `71e8726` (2026-11-21 07:27 UTC). `.runtime/last-deploy-sha` auf `main` bleibt `6ccc036` und hinkt Actions hinterher. R005 (Schema head, Q2P-Grants, Quoter ENABLED) ist host-seitig nicht bestätigt. Dieser Lauf hat den Host nicht gelesen.
- **Akzeptanz:** `collector` und `api` laufen im Compose-Stack, `/health/live` ist grün, `SL_DRY_RUN` bleibt auf dem DEV-Host `true`, bis ein Operator es bewusst umstellt.

### G7 – MQTT- oder Kafka-Broker

- **Status:** offen
- **Ziel:** Gebaute Publisher gegen einen echten Broker laufen lassen.
- **Stand:** `MqttPublisher` / `KafkaPublisher` / `RecordingPublisher` und Diagnose über `build_all_publishers` (R002). `MQTT_ENABLED=false`, kein Broker konfiguriert.
- **Akzeptanz:** Entweder `MQTT_ENABLED=true` plus `MQTT_HOST`, oder `KAFKA_ENABLED=true` plus `KAFKA_BOOTSTRAP_SERVERS`. Events verlassen den Collector, Fehler im Broker brechen den Collector nicht.

### G8 – PROD-Lesebetrieb

- **Status:** offen
- **Ziel:** Collector read-only gegen `SBO_LEISINGER`, ohne DEV- und PROD-Daten in `order_state` zu mischen.
- **Stand:** Einzelaufträge probeweise gelesen. R001: Health/Diagnose warnen bei `SAP_MODE=prod` ohne `POSTGRES_DSN_PROD` und melden Alembic-Revision. Host-seitig eigene PG-DB bzw. Mode-Prefix noch offen.
- **Akzeptanz:** Eigene Postgres-Datenbank oder mode-prefixed `source_key`. Keine Schreibzugriffe auf SAP MSSQL. `SL_DRY_RUN` bleibt unberührt.

### G10 – Quoter Deep-Link in Promise

- **Status:** in Arbeit (BDX-Seite geliefert)
- **Ziel:** Aus der Promise-Akte fehlende Technik/Kalkulation im Quoter klären und mit `return_url` zurückkehren → Recompute.
- **Stand:** R003: `QUOTER_UI_URL`, `build_quoter_work_url`, API `POST …/quoter-link`, Promise-UI Buttons + Return-Handling. Quoter-Repo muss `/work` und Fertig-Redirect noch liefern (siehe `docs/QUOTER_DEEP_LINK.md`).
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
- **Akzeptanz:** Code und DRY_RUN-Prüfung auf DEV sind da. Echte SL-Schreibvorgänge auf dem Host bleiben aus, bis ein Operator die Dry-Run-Sperre in der echten `.env` öffnet. `.env.example` auf `main` lässt die Sperre aus (Zeile 24). Dieser Lauf ändert die Beispieldatei nicht.

## Geparkt

### G9 – Mehrere SAP-Firmen, SSO/SCIM

- **Status:** geparkt
- **Ziel:** Mehrere Company-DBs und SSO/SCIM. In `PROJECT_STATUS` als TBD geführt.
- **Akzeptanz:** noch nicht festgelegt. Neue Anforderungen dazu kommen nach `REQUIREMENTS.md`.
