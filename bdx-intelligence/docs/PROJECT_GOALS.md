# BDX Intelligence – Projektziele

> **Zuletzt abgeglichen:** 2026-12-16 06:38 (UTC+1)
> Operativer Stand: `docs/PROJECT_STATUS.md`. Neue Wünsche: `docs/REQUIREMENTS.md`.
> Dieser erste Abgleich übernimmt den Stand aus `PROJECT_STATUS.md` (Stand 2026-11-07 19:51 UTC+1). IDs bleiben stabil.

## Aktiv

### G4 – Sprint 004 landen

- **Status:** in Arbeit
- **Ziel:** CI/CD, Quality-Gates, Integrationstests und den HOTL-Workflow auf `main` haben, mit Secrets, `prod`-Environment und Branch Protection.
- **Stand:** Sprint-004-Code liegt auf `origin/main` (`b428b07`, 2026-12-15 00:00 UTC, nur `docs/dora-metrics.md` seit `9a742dd`). Neuester Produkt-Commit ist `71e8726` (#190, 2026-11-21). Das Paris-Datum ist 2026-12-16. Diese Sitzung startete auf `cursor/bc-29e6d56b-8e2a-4c8e-a81a-aa64e16c8e6a-9ed3`, gleichauf mit `origin/main`, und setzt `sync/status-20261216` fort. Sie pusht den Cursor-Branch nicht und schreibt nicht auf `sync/status-20261215`. `origin/sync/status-20261216` steht bei `debcb0d` (voll `debcb0ddc2cb60263c67d2abef99264b9a87ab15`, 2026-12-16 04:33:49 UTC), 6 voraus und 0 hinter `origin/main`. Der Branch `origin/sync/status-20261215` steht bei `d9727d1` (voll `d9727d15af14a1ce70e75bc1b27b3027ac04af58`, 2026-12-15 22:34:36 UTC), 25 voraus und 0 hinter `origin/main`. PR #218 ist offen, kein Entwurf, mergeable, CLEAN, Basis `b428b07`, Kopf `d9727d1`, 25 Commits, 50 Einfügungen, 45 Löschungen, 2 Dateien. `main` ist nicht geschützt (`protected` false, `enabled` false, `enforcement_level` off, leere Required-Checks, Rulesets 0). `prod` hat keine Protection-Rules (`protection_rules` Länge 0). Die Docs-CI von `d9727d1` (Lauf 49664612022, Nummer 994, pull_request, erzeugt 2026-12-15 22:34:45 UTC, aktualisiert 22:35:38 UTC) ist grün: Pytest-Job 152972165368, 183 bestanden, 8 abgewählt, 1 Warnung in 5,17 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 verfehlt). Docker-Smoke-Job 152972165343 ist grün. Ruff-Job 152972165014 und mypy-Job 152972165362 bleiben beratend grün. Auto-Merge 49664611991 (Nummer 971, Job 152972164489, erzeugt 22:34:45 UTC, aktualisiert 22:34:58 UTC) ist grün. Logzeile: "No 'trivial' label — skipping auto-merge." `pr-review.yml` lädt nicht (Lauf 49664601680, Nummer 1001, Kopf `d9727d1`, keine Jobs, erzeugt und aktualisiert 2026-12-15 22:34:42 UTC). Die vorherige Docs-CI von `dbf62a5` (Lauf 49653791446, Nummer 993) ist ebenfalls grün (183 bestanden, 5,42 s, 73,30 %). Lauf 49430665275 (Nummer 972, Kopf `6ec4b66`) ist rot: 2 fehlgeschlagen, 181 bestanden, Abdeckung 73,05 % (`test_lateness_scrap_when_no_material_context`, `test_lateness_waiting_idle`, `AttributeError` auf `cause`). Zwischen `6ec4b66` und `d9727d1` liegt kein Produkt-Commit. PR #219 auf `cursor/sync-agent-usage-08c7` (`cc428f1`) bleibt offen und UNSTABLE; der Pytest-Check ist weiter rot (Job 152137019408), Docs-CI 49425596891 (Nummer 971) scheitert an denselben zwei Tests. Die Nightly 49666331286 (Nummer 37, Kopf `b428b07`, erzeugt 2026-12-15 22:44:12 UTC, aktualisiert 22:44:33 UTC) scheitert in "Install ODBC Driver 18" (`gpg` kann `/dev/tty` nicht öffnen, Exit 2) und "Notify on failure". Die vorherige Nightly 49363203739 (Nummer 36, Kopf `9a742dd`, 2026-12-14 18:41 UTC) scheiterte in denselben zwei Schritten. Der Cron in `integration.yml` bleibt `0 3 * * *` UTC; Lauf 37 wurde um 22:44 UTC angelegt. DORA-Lauf 49424805387 (Nummer 6) ist grün und hat `b428b07` erzeugt. `b428b07` hat diesen einen Workflow-Lauf. Der Cron-Slot 2026-12-16 03:00 UTC hat auch um 05:38 UTC keinen Lauf erzeugt. Warteschlange, waiting, pending, requested und in_progress waren leer. 206 offene Pull Requests (69 Entwürfe), höchste Nummer #220, 0 offene Issues. 223 Remote-Spitzen liegen nicht in `origin/main` (180 `cursor/`, 37 `sync/status-*`, 6 `chore/ruff-cleanup-*`). Branch Protection, `prod`-Reviewer und Secrets bleiben offen. Bei diesem Lesezugriff ist PR #220 offen, kein Entwurf, mergeable, CLEAN, Basis `b428b07`, Kopf `debcb0d`, 6 Commits, 50 Einfügungen, 45 Löschungen, 2 Dateien. Die Docs-CI von `debcb0d` (Lauf 49719256298, Nummer 1000, pull_request, erzeugt 2026-12-16 04:33:55 UTC, aktualisiert 04:34:55 UTC) ist grün: Pytest-Job 153158526163, 183 bestanden, 8 abgewählt, 1 Warnung in 6,06 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 verfehlt). Docker-Smoke-Job 153158526540 ist grün. Ruff-Job 153158526511 und mypy-Job 153158526640 bleiben beratend grün. Auto-Merge 49719256290 (Nummer 977, Job 153158524884, erzeugt 04:33:55 UTC, aktualisiert 04:34:03 UTC) ist grün. Logzeile: "No 'trivial' label — skipping auto-merge." `pr-review.yml` lädt nicht (Lauf 49719249467, Nummer 1007, Kopf `debcb0d`, keine Jobs, erzeugt und aktualisiert 2026-12-16 04:33:52 UTC). Zwischen `1432dd6` und `debcb0d` liegt kein Produkt-Commit. Die vorherige Docs-CI von `1432dd6` (Lauf 49711803210, Nummer 999, pull_request, erzeugt 2026-12-16 03:39:21 UTC, aktualisiert 03:40:10 UTC) ist grün: Pytest-Job 153133892342, 183 bestanden, 8 abgewählt, 1 Warnung in 6,93 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 verfehlt). Docker-Smoke-Job 153133891824 ist grün. Ruff-Job 153133892099 und mypy-Job 153133892196 bleiben beratend grün. Auto-Merge 49711803140 (Nummer 976, Job 153133891273, erzeugt 03:39:21 UTC, aktualisiert 03:39:30 UTC) ist grün. Logzeile: "No 'trivial' label — skipping auto-merge." `pr-review.yml` lädt nicht (Lauf 49711797625, Nummer 1006, Kopf `1432dd6`, keine Jobs, erzeugt und aktualisiert 2026-12-16 03:39:18 UTC). Zwischen `a0368f9` und `1432dd6` liegt kein Produkt-Commit. Die vorherige Docs-CI von `a0368f9` (Lauf 49702921099, Nummer 998, pull_request, erzeugt 2026-12-16 02:35:57 UTC, aktualisiert 02:36:52 UTC) ist grün: Pytest-Job 153104399158, 183 bestanden, 8 abgewählt, 1 Warnung in 5,49 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 verfehlt). Docker-Smoke-Job 153104399263 ist grün. Ruff-Job 153104399130 und mypy-Job 153104398656 bleiben beratend grün. Auto-Merge 49702920997 (Nummer 975, Job 153104398163, erzeugt 02:35:57 UTC, aktualisiert 02:36:04 UTC) ist grün. Logzeile: "No 'trivial' label — skipping auto-merge." `pr-review.yml` lädt nicht (Lauf 49702909464, Nummer 1005, Kopf `a0368f9`, keine Jobs, erzeugt und aktualisiert 2026-12-16 02:35:52 UTC). Zwischen `0f06bcd` und `a0368f9` liegt kein Produkt-Commit. Die vorherige Docs-CI von `0f06bcd` (Lauf 49694246457, Nummer 997, pull_request, erzeugt 2026-12-16 01:36:39 UTC, aktualisiert 01:37:31 UTC) ist grün: Pytest-Job 153075381819, 183 bestanden, 8 abgewählt, 1 Warnung in 4,09 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 verfehlt). Docker-Smoke-Job 153075381424 ist grün. Ruff-Job 153075381875 und mypy-Job 153075381716 bleiben beratend grün. Auto-Merge 49694246278 (Nummer 974, Job 153075380810, erzeugt 01:36:38 UTC, aktualisiert 01:36:49 UTC) ist grün. Logzeile: "No 'trivial' label — skipping auto-merge." `pr-review.yml` lädt nicht (Lauf 49694236553, Nummer 1004, Kopf `0f06bcd`, keine Jobs, erzeugt und aktualisiert 2026-12-16 01:36:34 UTC). Die vorherige Docs-CI von `075a4dc` (Lauf 49685042775, Nummer 996, pull_request, erzeugt 2026-12-16 00:36:51 UTC, aktualisiert 00:37:43 UTC) ist rot: Pytest-Job 153044060869, 2 fehlgeschlagen, 181 bestanden, 8 abgewählt, 1 Warnung in 6,39 s, Abdeckung 73,05 % (6 093 Anweisungen, 1 642 verfehlt). Fehlschläge: `test_lateness_scrap_when_no_material_context` und `test_lateness_waiting_idle` (`AttributeError` auf `cause`). Docker-Smoke-Job 153044061369 ist grün. Ruff-Job 153044061409 und mypy-Job 153044061307 bleiben beratend grün. Auto-Merge 49685042623 (Nummer 973, Job 153044061211, erzeugt 00:36:50 UTC, aktualisiert 00:37:06 UTC) ist grün. Logzeile: "No 'trivial' label — skipping auto-merge." `pr-review.yml` lädt nicht (Lauf 49685032090, Nummer 1003, Kopf `075a4dc`, keine Jobs, erzeugt und aktualisiert 2026-12-16 00:36:46 UTC). Die Docs-CI davor von `abaa451` (Lauf 49675789490, Nummer 995, pull_request, erzeugt 2026-12-15 23:38:49 UTC, aktualisiert 23:39:47 UTC) ist grün: Pytest-Job 153011699881, 183 bestanden, 8 abgewählt, 1 Warnung in 5,84 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 verfehlt). Docker-Smoke-Job 153011700137 ist grün. Ruff-Job 153011699148 und mypy-Job 153011699836 bleiben beratend grün. Auto-Merge 49675789439 (Nummer 972, Job 153011697818, erzeugt 23:38:49 UTC, aktualisiert 23:38:56 UTC) ist grün. Logzeile: "No 'trivial' label — skipping auto-merge." `pr-review.yml` lädt nicht (Lauf 49675771068, Nummer 1002, Kopf `abaa451`, keine Jobs). Zwischen `abaa451` und `075a4dc` liegt kein Produkt-Commit. Zwischen `075a4dc` und `0f06bcd` liegt kein Produkt-Commit. Dieser Lauf lässt PR #218, #219 und #220 offen, mergt sie nicht und öffnet keinen zweiten Pull Request. Die CI des Commits, den dieser Lauf hinzufügt, steht hier noch nicht.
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
