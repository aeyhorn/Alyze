# BDX Intelligence – Projektziele

> **Zuletzt abgeglichen:** 2026-12-06 08:37 (UTC+1)
> Operativer Stand: `docs/PROJECT_STATUS.md`. Neue Wünsche: `docs/REQUIREMENTS.md`.
> Dieser erste Abgleich übernimmt den Stand aus `PROJECT_STATUS.md` (Stand 2026-11-07 19:51 UTC+1). IDs bleiben stabil.

## Aktiv

### G4 – Sprint 004 landen

- **Status:** in Arbeit
- **Ziel:** CI/CD, Quality-Gates, Integrationstests und den HOTL-Workflow auf `main` haben, mit Secrets, `prod`-Environment und Branch Protection.
- **Stand:** Sprint-004-Code liegt auf `origin/main` (`71e8726`). Offen bleiben Branch Protection (`main` meldet `protected` false), `prod` ohne Protection Rules, die nächtliche ODBC-Installation (Nightly 47515220396, Laufnummer 27, failure, Schritt „Install ODBC Driver 18“; der vorherige Nightly 47262971612, Laufnummer 26, bleibt failure) und der ungültige PR-Review-Workflow. Docs-PR #208 ist offen, kein Entwurf, MERGEABLE und CLEAN, 8 Commits, Kopf `130afdf`, `baseRefOid` `1809dbe`. CLEAN ist der abgerechnete Check-Stand von `130afdf`, kein Inhaltskonflikt: `git merge-tree --write-tree` schrieb `a999c94c7fead8c07fb40739cf23f1d5718f7e21`, den Baum von `130afdf`. Branch Protection ist aus, deshalb ist CLEAN kein erforderlicher Status-Gate. Docs-CI 47619065267 (Laufnummer 759, pull_request, angelegt 2026-12-06 06:40:19 UTC, aktualisiert 06:41:12 UTC) ist success. Pytest-Job 145985779652 lief 06:40:21–06:40:58 UTC: 183 passed, 8 deselected, 1 Warning in 5,24 s, Coverage 73,30 % (6 093 Statements, 1 627 missed), Gate 68 % erreicht. Pytest installierte fastapi 0.165.2, `opentelemetry-api` 1.46.1, structlog 26.1.0 und sqlalchemy 2.1.10. Der Docs-CI 47614169583 auf `2f1200b` bleibt success (183 passed, 1 Warning, 7,25 s, 73,30 %). Der Docs-CI 47609012260 auf `2bed636` bleibt success (183 passed, 1 Warning, 6,55 s, 73,30 %). Der Docs-CI 47604183884 auf `b3cf37b` bleibt success (183 passed, 1 Warning, 6,87 s, 73,30 %). Der Docs-CI 47599018131 auf `15f04d0` bleibt success (183 passed, 1 Warning, 8,06 s, 73,30 %). Der Docs-CI 47593996196 auf `f95240f` bleibt success (183 passed, 1 Warning, 5,67 s, 73,30 %). Der Docs-CI 47588866090 auf `d7227a3` bleibt failure (2 failed, 181 passed, 6,49 s, 73,05 %). Der Docs-CI 47583369692 auf `bf8d94b` bleibt success (183 passed, 1 Warning, 6,12 s, 73,30 %). Der Docs-CI 47577830984 auf `da1bac4` bleibt success (183 passed, 1 Warning, 5,67 s, 73,30 %). Der Docs-CI 47572238383 auf `d4344cf` bleibt success (183 passed, 1 Warning, 5,56 s, 73,30 %). Der Docs-CI 47566459024 auf `529679a` bleibt success (183 passed, 1 Warning, 5,51 s, 73,30 %). Der Docs-CI 47455702039 auf `7bf7240` bleibt failure (2 failed, 181 passed, 4,49 s, 73,05 %). Der aufgezeichnete Fehlschlag 47420761224 auf `b87fc8e` bleibt failure (31 failed, 152 passed, 9,71 s, 67,18 %). Der Produkt-Diff von `130afdf` gegen `1809dbe` bleibt die zwei Doku-Dateien. Auto-merge 47619065265 (Laufnummer 736) ist success und hat übersprungen (`PR_LABELS` `[]`). pr-review 47619058757 (Laufnummer 766) ist failure mit 0 Jobs. Der Nightly-Slot 2026-12-06 03:00 UTC war um 07:36 UTC nicht in der Liste (total_count 27). Das Datum in Europe/Paris ist weiter 2026-12-06; dieser Lauf setzt `sync/status-20261206` fort und mergt nicht. Ältere Abgleichsläufe stehen in `PROJECT_STATUS.md`.

- **Akzeptanz:** Sprint-004-Baum ist committet und gemergt. `CURSOR_API_KEY`, Deploy-Secrets und die nächtlichen Integrations-Secrets sind gesetzt. `prod` hat erforderliche Reviewer. `main` verlangt den Check aus `ci.yml`.

### G5 – SQL-Login `bdx_readonly`

- **Status:** offen
- **Ziel:** Read-only SQL-Login auf LDSAP, damit der Collector ohne Windows-Integrated-Auth im Container läuft.
- **Stand:** Skripte `create_bdx_readonly.sql`, `reset_bdx_readonly.sql` und `scripts/Fix-DevSapAccess.ps1` liegen auf `main` (R006, Code geliefert). Das Reset-Template nutzt den Platzhalter `__SAP_DB_PASSWORD__`. Die Deploy-Diagnose von `71e8726` (2026-11-21 07:26:56 UTC) kann `DEV_SBO_LEISINGER` weiter nicht öffnen (ODBC 4060). Dieser Lauf hat LDSAP nicht verbunden und das Reset nicht ausgeführt.
- **Akzeptanz:** Login angelegt, Collector verbindet sich damit read-only. Kein Schreibrecht auf dem SAP-SQL-Server.

### G6 – Container-Deploy auf dem Docker-Host

- **Status:** in Arbeit
- **Ziel:** `docker-compose.yml` auf 192.168.82.33 betreiben. Postgres läuft dort bereits.
- **Abhängigkeit:** G5 ist nicht mehr Voraussetzung für den laufenden DEV-Deploy.
- **Stand:** Deploy to DEV für `71e8726` ist grün (Run 44880160990, aktualisiert 2026-11-21 07:27:01 UTC, `/health/live` um 07:26:54 UTC). Die Diagnose meldete Alembic-Revision `008`. Q2P-Grants und `QUOTER_ENABLED` sind nicht bestätigt, R005 bleibt offen. `.runtime/last-deploy-sha` auf `main` bleibt `6ccc036` und hinkt Actions hinterher. `.env.example` lässt den Dry-Run-Guard offen; der Deploy ist am Host-Guard nicht abgebrochen. Dieser Lauf hat die Host-Datei nicht gelesen.
- **Akzeptanz:** `collector` und `api` laufen im Compose-Stack, `/health/live` ist grün, `SL_DRY_RUN` bleibt auf dem DEV-Host `true`, bis ein Operator es bewusst umstellt.

### G7 – MQTT- oder Kafka-Broker

- **Status:** offen
- **Ziel:** Gebaute Publisher gegen einen echten Broker laufen lassen.
- **Stand:** `MqttPublisher`, `KafkaPublisher` und `RecordingPublisher` liegen auf `origin/main` (R002, #188). `MQTT_ENABLED=false`, kein Broker konfiguriert.
- **Akzeptanz:** Entweder `MQTT_ENABLED=true` plus `MQTT_HOST`, oder `KAFKA_ENABLED=true` plus `KAFKA_BOOTSTRAP_SERVERS`. Events verlassen den Collector, Fehler im Broker brechen den Collector nicht.

### G8 – PROD-Lesebetrieb

- **Status:** offen
- **Ziel:** Collector read-only gegen `SBO_LEISINGER`, ohne DEV- und PROD-Daten in `order_state` zu mischen.
- **Stand:** Letzter erfolgreicher PROD-Leseprobe bleibt FA 38574 vom 2026-11-07. R001 (Health/Diagnose für `POSTGRES_DSN_PROD` und Alembic-Revision) ist seit #188 auf `main`. Eigene PG-DB bzw. Mode-Prefix auf dem Host bleiben offen. Kein neuer PROD-Leselauf in diesem Abgleich.
- **Akzeptanz:** Eigene Postgres-Datenbank oder mode-prefixed `source_key`. Keine Schreibzugriffe auf SAP MSSQL. `SL_DRY_RUN` bleibt unberührt.

### G10 – Quoter Deep-Link in Promise

- **Status:** in Arbeit (BDX-Seite geliefert)
- **Ziel:** Aus der Promise-Akte fehlende Technik/Kalkulation im Quoter klären und mit `return_url` zurückkehren → Recompute.
- **Stand:** R003 ist auf `origin/main` (#188): `QUOTER_UI_URL`, `build_quoter_work_url`, API `POST …/quoter-link`, Promise-UI. Das Quoter-Repo muss `/work` und den Fertig-Redirect noch liefern (`docs/QUOTER_DEEP_LINK.md`).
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
- **Akzeptanz:** Code und die Dry-Run-Prüfung auf DEV sind da. Echte Schreibvorgänge bleiben aus, bis ein Operator den Dry-Run-Guard in der Host-Umgebung öffnet. `.env.example` lässt diesen Guard offen. Dieser Lauf lässt die Datei unverändert.

## Geparkt

### G9 – Mehrere SAP-Firmen, SSO/SCIM

- **Status:** geparkt
- **Ziel:** Mehrere Company-DBs und SSO/SCIM. In `PROJECT_STATUS` als TBD geführt.
- **Akzeptanz:** noch nicht festgelegt. Neue Anforderungen dazu kommen nach `REQUIREMENTS.md`.
