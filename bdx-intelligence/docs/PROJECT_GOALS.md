# BDX Intelligence – Projektziele

> **Zuletzt abgeglichen:** 2026-12-07 00:36 (UTC+1)
> Operativer Stand: `docs/PROJECT_STATUS.md`. Neue Wünsche: `docs/REQUIREMENTS.md`.
> Dieser erste Abgleich übernimmt den Stand aus `PROJECT_STATUS.md` (Stand 2026-11-07 19:51 UTC+1). IDs bleiben stabil.

## Aktiv

### G4 – Sprint 004 landen

- **Status:** in Arbeit
- **Ziel:** CI/CD, Quality-Gates, Integrationstests und den HOTL-Workflow auf `main` haben, mit Secrets, `prod`-Environment und Branch Protection.
- **Stand:** Sprint-004-Code liegt auf `origin/main` (`71e8726`). Offen bleiben Branch Protection (`main` meldet `protected` false), `prod` ohne Protection Rules, die nächtliche ODBC-Installation (Nightly 47644055462, Laufnummer 28, failure, Schritte „Install ODBC Driver 18“ und „Notify on failure“; der vorherige Nightly 47515220396, Laufnummer 27, bleibt failure; der Nightly 47262971612, Laufnummer 26, bleibt failure) und der ungültige PR-Review-Workflow. Docs-PR #208 ist offen, kein Entwurf, MERGEABLE und CLEAN, 24 Commits, Kopf `220c813`, `baseRefOid` `1809dbe`. CLEAN ist der abgerechnete Check-Stand von `220c813`, kein Inhaltskonflikt: `git merge-tree --write-tree` schrieb `4420510715f7efacba744cb7b93840b24a8a0624`, den Baum von `220c813`. Branch Protection ist aus, deshalb ist CLEAN kein erforderlicher Status-Gate. Docs-CI 47711261153 (Laufnummer 775, pull_request, angelegt 2026-12-06 22:37:48 UTC, aktualisiert 22:38:41 UTC) ist success. Pytest-Job 146277222397 lief 22:37:51–22:38:26 UTC: 183 passed, 8 deselected, 1 Warning in 7,62 s, Coverage 73,30 % (6 093 Statements, 1 627 missed), Gate 68 % erreicht. Pytest installierte fastapi 0.165.2, `opentelemetry-api` 1.46.1, structlog 26.1.0 und sqlalchemy 2.1.10. Der Docs-CI 47705152786 (Laufnummer 774, pull_request, angelegt 2026-12-06 21:38:34 UTC, aktualisiert 21:39:23 UTC) bleibt success. Pytest-Job 146257893759 lief 21:38:36–21:39:10 UTC: 183 passed, 8 deselected, 1 Warning in 6,06 s, Coverage 73,30 % (6 093 Statements, 1 627 missed), Gate 68 % erreicht. Pytest installierte fastapi 0.165.2, `opentelemetry-api` 1.46.1, structlog 26.1.0 und sqlalchemy 2.1.10. Der Docs-CI 47698953707 (Laufnummer 773, pull_request, angelegt 2026-12-06 20:39:08 UTC, aktualisiert 20:39:54 UTC) bleibt success. Pytest-Job 146238323350 lief 20:39:10–20:39:48 UTC: 183 passed, 8 deselected, 1 Warning in 7,69 s, Coverage 73,30 % (6 093 Statements, 1 627 missed), Gate 68 % erreicht. Pytest installierte fastapi 0.165.2, `opentelemetry-api` 1.46.1, structlog 26.1.0 und sqlalchemy 2.1.10. Der Docs-CI 47692560934 (Laufnummer 772, pull_request, angelegt 2026-12-06 19:37:11 UTC, aktualisiert 19:37:56 UTC) bleibt success. Pytest-Job 146218140197 lief 19:37:13–19:37:46 UTC: 183 passed, 8 deselected, 1 Warning in 5,09 s, Coverage 73,30 % (6 093 Statements, 1 627 missed), Gate 68 % erreicht. Pytest installierte fastapi 0.165.2, `opentelemetry-api` 1.46.1, structlog 26.1.0 und sqlalchemy 2.1.10. Der Docs-CI 47686286271 (Laufnummer 771, pull_request, angelegt 2026-12-06 18:36:14 UTC, aktualisiert 18:37:01 UTC) bleibt success. Pytest-Job 146198419354 lief 18:36:16–18:36:51 UTC: 183 passed, 8 deselected, 1 Warning in 8,26 s, Coverage 73,30 % (6 093 Statements, 1 627 missed), Gate 68 % erreicht. Pytest installierte fastapi 0.165.2, `opentelemetry-api` 1.46.1, structlog 26.1.0 und sqlalchemy 2.1.10. Der Docs-CI 47680323033 auf `c2a4756` bleibt success (183 passed, 1 Warning, 5,63 s, 73,30 %). Der Docs-CI 47674398748 auf `c31948d` bleibt success (183 passed, 1 Warning, 7,11 s, 73,30 %). Der Docs-CI 47668372469 auf `a4af731` bleibt success (183 passed, 1 Warning, 7,56 s, 73,30 %). Der Docs-CI 47662111082 auf `b072189` bleibt success (183 passed, 1 Warning, 4,50 s, 73,30 %). Der Docs-CI 47656025428 auf `b635668` bleibt success (183 passed, 1 Warning, 5,36 s, 73,30 %). Der Docs-CI 47650215918 auf `c6782e9` bleibt success (183 passed, 1 Warning, 6,48 s, 73,30 %). Der Docs-CI 47644710902 auf `b14cc1a` bleibt success (183 passed, 1 Warning, 5,66 s, 73,30 %). Der Docs-CI 47639679255 auf `c1218d5` bleibt success (183 passed, 1 Warning, 7,43 s, 73,30 %). Der Docs-CI 47634028749 auf `bd3754d` bleibt success (183 passed, 1 Warning, 5,14 s, 73,30 %). Der Docs-CI 47629042734 auf `8fccae8` bleibt success (183 passed, 1 Warning, 5,69 s, 73,30 %). Der Docs-CI 47623820059 auf `4b4c1d0` bleibt success (183 passed, 1 Warning, 7,59 s, 73,30 %). Der Docs-CI 47619065267 auf `130afdf` bleibt success (183 passed, 1 Warning, 5,24 s, 73,30 %). Der Docs-CI 47614169583 auf `2f1200b` bleibt success (183 passed, 1 Warning, 7,25 s, 73,30 %). Der Docs-CI 47609012260 auf `2bed636` bleibt success (183 passed, 1 Warning, 6,55 s, 73,30 %). Der Docs-CI 47604183884 auf `b3cf37b` bleibt success (183 passed, 1 Warning, 6,87 s, 73,30 %). Der Docs-CI 47599018131 auf `15f04d0` bleibt success (183 passed, 1 Warning, 8,06 s, 73,30 %). Der Docs-CI 47593996196 auf `f95240f` bleibt success (183 passed, 1 Warning, 5,67 s, 73,30 %). Der Docs-CI 47588866090 auf `d7227a3` bleibt failure (2 failed, 181 passed, 6,49 s, 73,05 %). Dieser Lauf beschreibt 47588866090 nicht als grün. Der Docs-CI 47583369692 auf `bf8d94b` bleibt success (183 passed, 1 Warning, 6,12 s, 73,30 %). Der Docs-CI 47577830984 auf `da1bac4` bleibt success (183 passed, 1 Warning, 5,67 s, 73,30 %). Der Docs-CI 47455702039 auf `7bf7240` bleibt failure (2 failed, 181 passed, 4,49 s, 73,05 %). Der aufgezeichnete Fehlschlag 47420761224 auf `b87fc8e` bleibt failure (31 failed, 152 passed, 9,71 s, 67,18 %). Der Produkt-Diff von `220c813` gegen `1809dbe` bleibt die zwei Doku-Dateien. Auto-merge 47711261264 (Laufnummer 752) ist success und hat übersprungen (`PR_LABELS` `[]`). pr-review 47711254323 (Laufnummer 782) ist failure mit 0 Jobs. Der vorherige Auto-merge 47705152790 (Laufnummer 751) und pr-review 47705145988 (Laufnummer 781) bleiben wie zuletzt aufgezeichnet. Lint Cleanup 47651752962 (Laufnummer 5, schedule, Kopf `1809dbe`) ist failure im Schritt „Create trivial PR“ und hat `origin/chore/ruff-cleanup-20261206` bei `63bdfdb` ohne offenen PR hinterlassen. Dieser Lauf mergt den Branch nicht. Der Schedule-Lauf 47644055462 ist um 11:29 UTC angelegt; ein Eintrag mit created_at um 03:00 UTC am 2026-12-06 fehlt (integration.yml total_count 28, Tagesfilter 1). Das Datum in Europe/Paris ist 2026-12-07; dieser Lauf startet `sync/status-20261207` von `origin/main`, setzt `sync/status-20261206` nicht fort und mergt nicht. Ältere Abgleichsläufe stehen in `PROJECT_STATUS.md`.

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
