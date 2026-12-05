# BDX Intelligence – Projektziele

> **Zuletzt abgeglichen:** 2026-12-05 17:39 (UTC+1)
> Operativer Stand: `docs/PROJECT_STATUS.md`. Neue Wünsche: `docs/REQUIREMENTS.md`.
> Dieser erste Abgleich übernimmt den Stand aus `PROJECT_STATUS.md` (Stand 2026-11-07 19:51 UTC+1). IDs bleiben stabil.

## Aktiv

### G4 – Sprint 004 landen

- **Status:** in Arbeit
- **Ziel:** CI/CD, Quality-Gates, Integrationstests und den HOTL-Workflow auf `main` haben, mit Secrets, `prod`-Environment und Branch Protection.
- **Stand:** Sprint-004-Code liegt auf `origin/main` (`71e8726`). Offen bleiben Branch Protection (`main` meldet `protected` false), `prod` ohne Protection Rules, die nächtliche ODBC-Installation (Nightly 47515220396, Laufnummer 27, failure; der vorherige Nightly 47262971612, Laufnummer 26, bleibt failure) und der ungültige PR-Review-Workflow. Docs-PR #207 ist offen, kein Entwurf, MERGEABLE und CLEAN, 17 Commits, Kopf `d10dfb4`, `baseRefOid` `1809dbe`. Docs-CI 47537164768 (Laufnummer 744, pull_request, angelegt 2026-12-05 15:36:17 UTC, aktualisiert 15:37:05 UTC) ist success: 183 passed, 8 deselected, 1 Warning in 6,65 s, Coverage 73,30 % (6 093 Statements, 1 627 missed), Gate 68 % erreicht. Pytest installierte fastapi 0.165.2, `opentelemetry-api` 1.46.1, structlog 26.1.0 und sqlalchemy 2.1.10. Der Docs-CI 47531538900 auf `37fd835` bleibt success (183 passed, 1 Warning, 5,22 s, 73,30 %). Der Docs-CI 47526148727 auf `2eedc0c` bleibt success (183 passed, 1 Warning, 5,88 s, 73,30 %). Der Docs-CI 47520538441 auf `89cb6e1` bleibt success (183 passed, 2 Warnings, 7,35 s, 73,30 %). Der Docs-CI 47515347818 auf `83b33a9` bleibt success (183 passed, 7,63 s, 73,30 %). Der Docs-CI 47510113065 auf `f6aa140` bleibt success (183 passed, 4,27 s, 73,30 %). Der Docs-CI 47455702039 auf `7bf7240` bleibt failure (2 failed, 181 passed, 4,49 s, 73,05 %). Der vorherige Docs-CI 47448505604 auf `63c7f18` bleibt success (183 passed, 7,68 s, 73,30 %). Der vorherige Docs-CI 47440458565 auf `170a34e` bleibt success (183 passed, 5,90 s, 73,30 %). Der aufgezeichnete Fehlschlag 47420761224 auf `b87fc8e` bleibt failure (31 failed, 152 passed, 9,71 s, 67,18 %). Der Produkt-Diff von `d10dfb4` gegen `1809dbe` bleibt die zwei Doku-Dateien. Auto-merge 47537164766 (Laufnummer 721) ist success und hat übersprungen (`PR_LABELS` `[]`). pr-review 47537159461 (Laufnummer 751) ist failure mit 0 Jobs. Das Datum in Europe/Paris ist 2026-12-05; dieser Lauf setzt `sync/status-20261205` fort und mergt nicht. Ältere Abgleichsläufe stehen in `PROJECT_STATUS.md`.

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
