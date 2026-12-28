# BDX Intelligence – Projektziele

> **Zuletzt abgeglichen:** 2026-12-15 23:34 (UTC+1)
> Operativer Stand: `docs/PROJECT_STATUS.md`. Neue Wünsche: `docs/REQUIREMENTS.md`.
> Dieser erste Abgleich übernimmt den Stand aus `PROJECT_STATUS.md` (Stand 2026-11-07 19:51 UTC+1). IDs bleiben stabil.

## Aktiv

### G4 – Sprint 004 landen

- **Status:** in Arbeit
- **Ziel:** CI/CD, Quality-Gates, Integrationstests und den HOTL-Workflow auf `main` haben, mit Secrets, `prod`-Environment und Branch Protection.
- **Stand:** Sprint-004-Code liegt auf `origin/main` (`b428b07`, 2026-12-15 00:00 UTC, nur `docs/dora-metrics.md` seit `9a742dd`). Neuester Produkt-Commit ist `71e8726` (#190, 2026-11-21). Das Paris-Datum ist 2026-12-15, daher schreibt dieser Lauf weiter auf `sync/status-20261215` (PR #218). Diese Sitzung startete auf `cursor/project-documentation-synchronization-8b61`, gleichauf mit `origin/main`. Vor diesem Commit steht der Branch bei `dbf62a5` (voll `dbf62a5b49d9a01751f195059de95c82710d2df2`, 2026-12-15 21:38:22 UTC), 24 voraus und 0 hinter `origin/main`; `origin/main` ist bereits gemergt (`e8e31ba`). PR #218 ist offen, kein Entwurf, mergeable, CLEAN, 24 Commits, 50 Einfügungen, 45 Löschungen, 2 Dateien. `main` ist nicht geschützt (`protected` false, Rulesets 0). Der Protection-Detail-Endpunkt lieferte diese Lesung "Resource not accessible by integration", deshalb wurden `enabled` und `enforcement_level` nicht neu gelesen. `prod` hat keine Protection-Rules (`protection_rules` Länge 0). Die Docs-CI von `dbf62a5` (Lauf 49653791446, Nummer 993, pull_request, erzeugt 2026-12-15 21:38:31 UTC, aktualisiert 21:39:26 UTC) ist grün: Pytest-Job 152933468570, 183 bestanden, 8 abgewählt, 1 Warnung in 5,42 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 verfehlt). Docker-Smoke-Job 152933468503 ist grün. Ruff-Job 152933468482 und mypy-Job 152933468079 bleiben beratend grün. Auto-Merge 49653791409 (Nummer 970, Job 152933467531, erzeugt 21:38:31 UTC, aktualisiert 21:38:39 UTC) ist grün. Logzeile: "No 'trivial' label — skipping auto-merge." `pr-review.yml` lädt nicht (Lauf 49653775134, Nummer 1000, Kopf `dbf62a5`, keine Jobs, erzeugt und aktualisiert 2026-12-15 21:38:26 UTC). Die vorherige Docs-CI von `b197953` (Lauf 49641444228, Nummer 992, pull_request, erzeugt 2026-12-15 20:36:19 UTC, aktualisiert 20:37:18 UTC) ist grün: Pytest-Job 152889150131, 183 bestanden, 8 abgewählt, 1 Warnung in 6,39 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 verfehlt). Docker-Smoke-Job 152889150044 ist grün. Ruff-Job 152889150612 und mypy-Job 152889150009 bleiben beratend grün. Auto-Merge 49641444568 (Nummer 969, Job 152889151417, erzeugt 20:36:20 UTC, aktualisiert 20:36:35 UTC) ist grün. Logzeile: "No 'trivial' label — skipping auto-merge." Der vorherige pr-review-Lauf 49641425390 (Nummer 999, Kopf `b197953`, keine Jobs, erzeugt und aktualisiert 2026-12-15 20:36:13 UTC) ist ebenfalls fehlgeschlagen. Die vorherige Docs-CI von `a7d6094` (Lauf 49628854697, Nummer 991, pull_request, erzeugt 2026-12-15 19:34:26 UTC, aktualisiert 19:35:22 UTC) ist grün: Pytest-Job 152844058717, 183 bestanden, 8 abgewählt, 1 Warnung in 7,31 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 verfehlt). Docker-Smoke-Job 152844058792 ist grün. Ruff-Job 152844058748 und mypy-Job 152844058016 bleiben beratend grün. Auto-Merge 49628854592 (Nummer 968, Job 152844057491, erzeugt 19:34:26 UTC, aktualisiert 19:34:34 UTC) ist grün. Logzeile: "No 'trivial' label — skipping auto-merge." Der vorherige pr-review-Lauf 49628831463 (Nummer 998, Kopf `a7d6094`, keine Jobs, 2026-12-15 19:34:20 UTC) ist ebenfalls fehlgeschlagen. Die vorherige Docs-CI 49617323599 (Nummer 990, Kopf `86858c4`) ist ebenfalls grün (183 bestanden, 7,29 s, 73,30 %). Lauf 49604503232 (Nummer 989, Kopf `2486f7d`) ist ebenfalls grün (183 bestanden, 5,27 s, 73,30 %). Lauf 49591162433 (Nummer 988, Kopf `2447ee6`) ist grün (183 bestanden, 7,17 s, 73,30 %). Lauf 49578095838 (Nummer 987, Kopf `46fa05b`) ist grün (183 bestanden, 5,65 s, 73,30 %). Lauf 49565545013 (Nummer 986, Kopf `05420e9`) ist grün (183 bestanden, 4,49 s, 73,30 %). Lauf 49430665275 (Nummer 972, Kopf `6ec4b66`) ist rot: 2 fehlgeschlagen, 181 bestanden, Abdeckung 73,05 % (`test_lateness_scrap_when_no_material_context`, `test_lateness_waiting_idle`, `AttributeError` auf `cause`). Zwischen `6ec4b66` und `dbf62a5` liegt kein Produkt-Commit. PR #219 auf `cursor/sync-agent-usage-08c7` (`cc428f1`) bleibt offen und UNSTABLE; der Pytest-Check ist weiter rot, Docs-CI 49425596891 (Nummer 971) scheitert an denselben zwei Tests. Die Nightly 49363203739 (Nummer 36, Kopf `9a742dd`, 2026-12-14 18:41 UTC) scheitert weiter bei der ODBC-Installation. Bis 23:34 UTC+1 ist am 2026-12-15 kein Schedule-Lauf entstanden, mehr als neunzehn Stunden nach der Cron-Minute 03:00 UTC. DORA-Lauf 49424805387 (Nummer 6) ist grün und hat `b428b07` erzeugt. `b428b07` hat keine Workflow-Läufe. Warteschlange, waiting, pending, requested und in_progress waren leer. Branch Protection, `prod`-Reviewer und Secrets bleiben offen. Dieser Lauf lässt PR #218 offen und lässt den Branch von #219 unverändert. Die CI des Commits, den dieser Lauf hinzufügt, steht hier noch nicht.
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
