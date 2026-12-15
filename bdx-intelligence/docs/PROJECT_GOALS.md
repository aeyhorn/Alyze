# BDX Intelligence – Projektziele

> **Zuletzt abgeglichen:** 2026-12-15 13:38 (UTC+1)
> Operativer Stand: `docs/PROJECT_STATUS.md`. Neue Wünsche: `docs/REQUIREMENTS.md`.
> Dieser erste Abgleich übernimmt den Stand aus `PROJECT_STATUS.md` (Stand 2026-11-07 19:51 UTC+1). IDs bleiben stabil.

## Aktiv

### G4 – Sprint 004 landen

- **Status:** in Arbeit
- **Ziel:** CI/CD, Quality-Gates, Integrationstests und den HOTL-Workflow auf `main` haben, mit Secrets, `prod`-Environment und Branch Protection.
- **Stand:** Sprint-004-Code liegt auf `origin/main` (`b428b07`, 2026-12-15 00:00 UTC, nur `docs/dora-metrics.md` seit `9a742dd`). Neuester Produkt-Commit ist `71e8726` (#190, 2026-11-21). Das Paris-Datum ist 2026-12-15, daher schreibt dieser Lauf weiter auf `sync/status-20261215` (PR #218). Diese Sitzung startete auf `cursor/projektstatus-synchronisierung-und-dokumentation-1579`, gleichauf mit `origin/main`. Der Branch steht bei `1b6206a` (voll `1b6206a0aa86f9f37733efedcaa40c3535aed7c4`, 2026-12-15 11:38:05 UTC), 14 voraus und 0 hinter `origin/main`; `origin/main` ist bereits gemergt (`e8e31ba`). PR #218 ist offen, kein Entwurf, mergeable, CLEAN, 14 Commits, 50 Einfügungen, 45 Löschungen, 2 Dateien. Die Lesung direkt nach dem Push desselben Kopfes (12:38 UTC+1) war UNSTABLE, solange die Docs-CI 983 lief; diese Lesung ist CLEAN. `main` ist nicht geschützt (`protected` false, Rulesets 0). Das Protection-Detail lieferte diesmal 403, daher sind `protection.enabled` und `enforcement_level` hier nicht erneut gelesen. `prod` hat keine Protection-Rules. Die Docs-CI von `1b6206a` (Lauf 49531283318, Nummer 983, pull_request, erzeugt 2026-12-15 11:38:18 UTC, aktualisiert 11:39:05 UTC) ist grün: Pytest-Job 152495948446, 183 bestanden, 8 abgewählt, 1 Warnung in 5,09 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 verfehlt). Docker-Smoke-Job 152495947784 ist grün. Ruff-Job 152495948355 und mypy-Job 152495948445 bleiben beratend grün. Auto-Merge 49531283532 (Nummer 960, Job 152495947836, erzeugt 11:38:18 UTC, aktualisiert 11:38:25 UTC) ist grün. Logzeile: "No 'trivial' label — skipping auto-merge." `pr-review.yml` lädt nicht (Lauf 49531272454, Nummer 990, Kopf `1b6206a`, keine Jobs, erzeugt und aktualisiert 2026-12-15 11:38:14 UTC). Die vorherige Docs-CI 49520586783 (Nummer 982, Kopf `b8c5d06`) ist ebenfalls grün (183 bestanden, 5,92 s, 73,30 %). Lauf 981 (`ebeae5e`), Lauf 980 (`eb432b7`) und die Läufe 979 (`4f65b30`), 978 (`17a0bf1`), 977 (`170a980`), 976 (`0b36b29`), 975 (`fb558fe`), 974 (`74dac69`) und 973 (`8a41ef0`) sind grün (73,30 %). Lauf 49430665275 (Nummer 972, Kopf `6ec4b66`) ist rot: 2 fehlgeschlagen, 181 bestanden, Abdeckung 73,05 % (`test_lateness_scrap_when_no_material_context`, `test_lateness_waiting_idle`, `AttributeError` auf `cause`). Zwischen `6ec4b66` und `1b6206a` liegt kein Produkt-Commit. PR #219 auf `cursor/sync-agent-usage-08c7` (`cc428f1`) bleibt offen und UNSTABLE; seine Docs-CI 49425596891 (Nummer 971) scheitert an denselben zwei Tests. Die Nightly 49363203739 (Nummer 36, Kopf `9a742dd`, 2026-12-14 18:41 UTC) scheitert weiter bei der ODBC-Installation. Bis 13:38 UTC+1 ist am 2026-12-15 kein Schedule-Lauf entstanden, mehr als neun Stunden nach der Cron-Minute 03:00 UTC. DORA-Lauf 49424805387 (Nummer 6) ist grün und hat `b428b07` erzeugt. Branch Protection, `prod`-Reviewer und Secrets bleiben offen. Dieser Lauf lässt PR #218 offen und lässt den Branch von #219 unverändert. Die CI des Commits, den dieser Lauf hinzufügt, steht hier noch nicht.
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
- **Stand:** Letzter grüner Deploy to DEV ist 2026-11-21 für `71e8726` (#190). `.runtime/last-deploy-sha` auf `main` bleibt `6ccc036` und hinkt Actions hinterher. R005 (Schema head `008`, Q2P-Grants, Quoter ENABLED) ist host-seitig offen.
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
