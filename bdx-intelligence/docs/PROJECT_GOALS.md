# BDX Intelligence – Projektziele

> **Zuletzt abgeglichen:** 2026-12-10 20:36 (UTC+1)
> Operativer Stand: `docs/PROJECT_STATUS.md`. Neue Wünsche: `docs/REQUIREMENTS.md`.
> Dieser erste Abgleich übernimmt den Stand aus `PROJECT_STATUS.md` (Stand 2026-11-07 19:51 UTC+1). IDs bleiben stabil.

## Aktiv

### G4 – Sprint 004 landen

- **Status:** in Arbeit
- **Ziel:** CI/CD, Quality-Gates, Integrationstests und den HOTL-Workflow auf `main` haben, mit Secrets, `prod`-Environment und Branch Protection.
- **Stand:** Sprint-004-Code liegt auf `origin/main`. Die Spitze ist `9a742dd` (2026-12-07 17:59 UTC, DORA-Snapshot, Eltern `1809dbe`); der neueste Feature-Commit bleibt `71e8726`. Von `71e8726` bis zu dieser Spitze ändert sich nur `dora-metrics.md`. Der CI-Gate ist 68 %. Abgerechnete Docs-CI 48618041216 (Nummer 868, erstellt 2026-12-10 18:35:45 UTC, aktualisiert 18:36:43 UTC, `89513f8`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 149408321400, 183 passed, 8 deselected, 1 warning in 5,92 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 149408321393) sowie Ruff (Job 149408320557) und mypy (Job 149408321287, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48606500250 (Nummer 867, erstellt 2026-12-10 17:37:49 UTC, aktualisiert 17:38:44 UTC, `940d28d`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 149366782893, 183 passed, 8 deselected, 1 warning in 6,93 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 149366782901) sowie Ruff (Job 149366782476) und mypy (Job 149366782003, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48594536382 (Nummer 866, erstellt 2026-12-10 16:34:59 UTC, aktualisiert 16:36:01 UTC, `aec3382`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 149323351549, 183 passed, 8 deselected, 1 warning in 6,82 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 149323352368) sowie Ruff (Job 149323352118) und mypy (Job 149323352376, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48581967485 (Nummer 865, erstellt 2026-12-10 15:34:09 UTC, aktualisiert 15:35:12 UTC, `deb98f6`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 149277871495, 183 passed, 8 deselected, 1 warning in 6,30 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 149277871341) sowie Ruff (Job 149277871683) und mypy (Job 149277870625, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48569966420 (Nummer 864, erstellt 2026-12-10 14:37:02 UTC, aktualisiert 14:37:56 UTC, `26d1010`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 149234983009, 183 passed, 8 deselected, 1 warning in 6,94 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 149234982857) sowie Ruff (Job 149234982448) und mypy (Job 149234982821, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48558035140 (Nummer 863, erstellt 2026-12-10 13:35:48 UTC, aktualisiert 13:36:53 UTC, `4cd0f37`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 149192484709, 183 passed, 8 deselected, 1 warning in 7,39 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 149192484000) sowie Ruff (Job 149192484307) und mypy (Job 149192484458, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48547438642 (Nummer 862, erstellt 2026-12-10 12:37:04 UTC, aktualisiert 12:37:50 UTC, `079eba2`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 149155210523, 183 passed, 8 deselected, 1 warning in 4,81 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 149155210945) sowie Ruff (Job 149155211217) und mypy (Job 149155211091, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48537112119 (Nummer 861, erstellt 2026-12-10 11:36:36 UTC, aktualisiert 11:37:32 UTC, `ce3b578`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 149119242303, 183 passed, 8 deselected, 1 warning in 5,42 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 149119242448) sowie Ruff (Job 149119242292) und mypy (Job 149119241855, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48526546516 (Nummer 860, erstellt 2026-12-10 10:35:16 UTC, aktualisiert 10:36:07 UTC, `d07ecc9`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 149082670191, 183 passed, 8 deselected, 1 warning in 5,31 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 149082670145) sowie Ruff (Job 149082669570) und mypy (Job 149082670256, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48516703550 (Nummer 859, erstellt 2026-12-10 09:38:58 UTC, aktualisiert 09:39:53 UTC, `e4ac5a0`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 149048553066, 183 passed, 8 deselected, 1 warning in 5,02 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 149048553790) sowie Ruff (Job 149048553578) und mypy (Job 149048553675, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48506455783 (Nummer 858, erstellt 2026-12-10 08:38:04 UTC, aktualisiert 08:39:00 UTC, `0e799e6`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 149013475569, 183 passed, 8 deselected, 1 warning in 7,63 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 149013475768) sowie Ruff (Job 149013475789) und mypy (Job 149013475720, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48497178610 (Nummer 857, erstellt 2026-12-10 07:37:06 UTC, aktualisiert 07:37:54 UTC, `5cfdafe`, nur Doku-Delta auf `sync/status-20261210`) ist grün: Pytest-Job 148982234512, 183 passed, 8 deselected, 1 warning in 6,26 s. Die TOTAL-Zeile meldet 73 % (6 093 Statements, 1 627 missed; Verhältnis 73,30 %). Das 68-%-Gate ist erreicht. Docker-Smoke (Job 148982234097) sowie Ruff (Job 148982234480) und mypy (Job 148982234560, advisory) sind grün. Die vorherige abgerechnete Docs-CI 48488973325 (`a165be5`, Nummer 856, aktualisiert 2026-12-10 06:39:22 UTC, dieselbe Produktfassung) ist grün: Pytest-Job 148954860690, 183 passed in 5,13 s (1 627 missed, Verhältnis 73,30 %). Die davor liegende Docs-CI 48480659127 (`6a2fc8d`, Nummer 855, aktualisiert 2026-12-10 05:35:59 UTC, dieselbe Produktfassung) ist grün: Pytest-Job 148927147705, 183 passed in 5,78 s (1 627 missed, Verhältnis 73,30 %). Die davor liegende Docs-CI 48473304188 (`ce833a6`, Nummer 854, aktualisiert 2026-12-10 04:38:02 UTC, dieselbe Produktfassung) ist grün: Pytest-Job 148902644552, 183 passed in 6,09 s (1 627 missed, Verhältnis 73,30 %). Die davor liegende Docs-CI 48465750808 (`a882ad4`, Nummer 853, aktualisiert 2026-12-10 03:38:09 UTC, dieselbe Produktfassung) ist grün: Pytest-Job 148877203777, 183 passed in 7,73 s (1 627 missed, Verhältnis 73,30 %). Die davor liegende Docs-CI 48458062058 (`afc1faa`, Nummer 852, aktualisiert 2026-12-10 02:39:06 UTC, dieselbe Produktfassung) ist grün: Pytest-Job 148851126032, 183 passed in 7,49 s (1 627 missed, Verhältnis 73,30 %). Die davor liegende Docs-CI 48449839695 (`0a6b132`, Nummer 851, aktualisiert 2026-12-10 01:37:45 UTC, dieselbe Produktfassung) ist grün: Pytest-Job 148822924142, 183 passed in 7,24 s (1 627 missed, Verhältnis 73,30 %). Die davor liegende Docs-CI 48441067911 (`f4560cc`, Nummer 850, aktualisiert 2026-12-10 00:36:16 UTC, dieselbe Produktfassung) ist rot: Pytest-Job 148792582294, 2 failed, 181 passed in 7,42 s (`test_lateness_scrap_when_no_material_context` und `test_lateness_waiting_idle`, `AttributeError` auf `cause`; 1 642 missed, Verhältnis 73,05 %). Die zwei Fehler wiederholen sich auf `0a6b132`, `afc1faa`, `a882ad4`, `ce833a6`, `6a2fc8d`, `a165be5`, `5cfdafe`, `0e799e6`, `e4ac5a0`, `d07ecc9`, `ce3b578`, `079eba2`, `4cd0f37`, `26d1010`, `deb98f6`, `aec3382`, `940d28d` und `89513f8` nicht. Die davor grüne Docs-CI 48432454729 (`087b67d`, Nummer 849, aktualisiert 2026-12-09 23:39:51 UTC, dieselbe Produktfassung) war grün: 183 passed in 6,59 s (1 627 missed, Verhältnis 73,30 %). Die letzte rote Docs-CI auf `sync/status-20261209` bleibt 48197718145 (`de50478`, Nummer 826, aktualisiert 2026-12-09 00:38:31 UTC): dieselben zwei Tests, 2 failed, 181 passed in 4,13 s, 1 642 missed, Verhältnis 73,05 %. Der Analytics-Kalendertest bleibt zeitstabil (R004). `9a742dd` hat drei Workflow-Runs, alle Nightly: 48608693165 (Nummer 32, erstellt 2026-12-10 17:48:51 UTC, aktualisiert 17:49:02 UTC), 48343746656 (Nummer 31, 2026-12-09 16:01 UTC) und 48076123921 (Nummer 30, 2026-12-08 13:59 UTC). Der Cron in der Datei bleibt `0 3 * * *` UTC. Der 03:00-UTC-Slot am 2026-12-10 hat keinen Lauf. Ein Schedule-Lauf entstand am 2026-12-10 um 17:48:51 UTC (Run 48608693165, Nummer 32, Head `9a742dd`) und scheiterte im Schritt „Install ODBC Driver 18“ (Job 149374728690); Notify schlug ebenfalls fehl. Offen: Branch Protection (`main` meldet `protected` false; das Branch-Objekt nennt `protection.enabled` false und `enforcement_level` `off`; die Protection-Ressource antwortete mit HTTP 403), `prod` ohne Protection Rules, Nightly-ODBC (Run 48608693165, Nummer 32, 2026-12-10 17:48 UTC, Head `9a742dd`, Schritt „Install ODBC Driver 18“; Notify schlug ebenfalls fehl) und `pr-review.yml` (Workflow-Datei, Run 48618024407, Nummer 875, `89513f8`, keine Jobs, erstellt und aktualisiert 2026-12-10 18:35:40 UTC; der vorherige Lauf 48606482950, Nummer 874, `940d28d`, ebenfalls ohne Jobs). PR #209 (Head `63e53b3`, 24 Commits) ist mergeable und `mergeStateStatus` CLEAN; der Branch liegt 1 Commit hinter `origin/main` (Payload-Base `1809dbe`). PR #210 (Head `1a111678`, 1 Commit, Base `9a742dd`) ist mergeable und CLEAN. PR #211 (Head `856def0`, 24 Commits, Base `9a742dd`) ist mergeable und CLEAN. PR #212 (Head `6bd5e8d`, 24 Commits, Base `9a742dd`) ist mergeable und `mergeStateStatus` CLEAN. PR #213 (Head `89513f8`, voll `89513f8a5022c42a78b645bd843b38eeb447e32d`, 20 Commits zum Lesezeitpunkt, Base `9a742dd`, Branch `sync/status-20261210`) ist mergeable und `mergeStateStatus` CLEAN. Die Docs-CI 48618041216 für diesen Head ist grün, deshalb ist `mergeStateStatus` zum Lesezeitpunkt CLEAN. Das Pariser Datum ist weiter 2026-12-10, deshalb setzt dieser Lauf `sync/status-20261210` fort und lässt #209, #210, #211, #212 und #213 offen. Die CI des Commits, den dieser Lauf hinzufügt, steht hier noch nicht.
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
