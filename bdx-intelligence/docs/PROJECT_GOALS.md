# BDX Intelligence – Projektziele

> **Zuletzt abgeglichen:** 2026-12-22 00:37 (UTC+1)
> Operativer Stand: `docs/PROJECT_STATUS.md`. Neue Wünsche: `docs/REQUIREMENTS.md`.
> Dieser erste Abgleich übernimmt den Stand aus `PROJECT_STATUS.md` (Stand 2026-11-07 19:51 UTC+1). IDs bleiben stabil.

## Aktiv

### G4 – Sprint 004 landen

- **Status:** in Arbeit
- **Ziel:** CI/CD, Quality-Gates, Integrationstests und den HOTL-Workflow auf `main` haben, mit Secrets, `prod`-Environment und Branch Protection.
- **Stand:** Sprint-004-Code liegt auf `origin/main` (`1f60028`, 2026-12-21 13:53 UTC, nur DORA-Snapshot). Neuester Produkt-Commit ist `71e8726` (#190, 2026-11-21). Diese Sitzung startet mit HEAD `1f60028` (gleich `origin/main`, sauber); der Worktree-Branch davor war `cursor/projektstatus-und-dokumentenabgleich-8850`. Das Paris-Datum ist 2026-12-22, deshalb startet dieser Lauf `sync/status-20261222` von `origin/main`. Der Cursor-Branch liegt nicht auf `origin`. Die Dokumente wurden zuerst von `origin/sync/status-20261221` gelesen. Dieser Branch ist `22db06f` (2026-12-21 22:40 UTC), 25 voraus und 0 zurück. PR #225 ist der einzige offene PR für `sync/status-20261221`, nicht Entwurf, mergeable und CLEAN (Basis-SHA `1f60028`, Kopf `22db06f`, 25 Commits). Dieser Lauf lässt PR #225 offen und mergt nicht. Für `sync/status-20261222` gibt es bei diesem Commit noch keinen Pull Request. `origin/sync/status-20261220` ist `0034461` (2026-12-20 22:35 UTC), 24 voraus und 1 zurück. PR #224 ist der einzige offene PR für diesen Kopf, nicht Entwurf, mergeable und CLEAN. Dieser Lauf lässt PR #224 offen und mergt nicht. `origin/sync/status-20261219` ist `fe54aaf`, 24 voraus und 1 zurück. PR #223 bleibt CLEAN. `origin/sync/status-20261218` ist `9d9a103`, 24 voraus und 1 zurück. PR #222 bleibt CLEAN. `origin/sync/status-20261217` bleibt `daa16ed` (24 voraus und 1 zurück). PR #221 bleibt CLEAN. PR #226 auf `cursor/sync-agent-integration-f8b3` ist offen, mergeable und CLEAN (Kopf `5736d00`, Basis `1f60028`). Dieser Lauf pusht diesen Branch nicht und mergt PR #226 nicht. Die Docs-CI auf `22db06f` (Lauf 1139, Run 50916822197, erstellt 2026-12-21 22:40 UTC, aktualisiert 22:41 UTC) ist bestanden: Pytest 183 bestanden, 8 abgewählt, 1 Warnung, 5,31 s, Abdeckung 73,30 % (6 093 Anweisungen, 1 627 offen). Die Logzeile ist `Required test coverage of 68% reached. Total coverage: 73.30%`. Die Tests `test_lateness_scrap_when_no_material_context` und `test_lateness_waiting_idle` sind auf diesem Lauf bestanden. Die vorherige Docs-CI auf `b5187ad` (Lauf 1138, Run 50905286492) war ebenfalls bestanden. Die frühere Docs-CI auf `9ead41e` (Lauf 1137, Run 50893759372) war ebenfalls bestanden. Der frühere Fehlschlag auf `49bf53e` (Lauf 1116, 2026-12-21 00:36 UTC) bleibt das Ergebnis für jenen Kopf: dieselben zwei Tests scheiterten mit `AttributeError: 'NoneType' object has no attribute 'cause'` und `causes.classified` count=0. Dieselben Tests waren auf `a839743` um 23:36 UTC am 2026-12-20 bestanden (Lauf 1115). Dieser Lesezugriff ist 2026-12-21 23:37 UTC. Ein späterer CI-Lauf für `22db06f` fehlt (`total_count` 1139). Der Diff von `1f60028` nach `22db06f` ändert nur `PROJECT_STATUS.md` und `PROJECT_GOALS.md`. Docker-Smoke hat das Image gebaut und der Entrypoint-Schritt hat `import ok` gedruckt. Ruff und mypy blieben beratend grün. Auto-merge 50916821842 (Workflow-Laufnummer 1116, erstellt 2026-12-21 22:40 UTC, aktualisiert 22:40 UTC) hat geloggt `No 'trivial' label — skipping auto-merge.` Der vorherige Auto-merge auf `b5187ad` ist Lauf 1115 (50905286485). Die Ruleset-Liste hat Länge 0. Das Branch-Objekt von `main` meldet `protected` false, `protection.enabled` ist vorhanden und false, und Required-Status-Checks haben Enforcement `off` (Contexts 0, Checks 0). Der Branch-Protection-Endpunkt antwortete HTTP 403 (`Resource not accessible by integration`), deshalb kommt von dort kein weiteres Flag. `prod` hat keine Protection-Rules und es gibt keinen `prod`-Branch (HTTP 404). Die Nightly 50777577799 (Nummer 43, 2026-12-21 10:11 UTC) scheitert beim Installieren von ODBC Driver 18, bevor Pytest startet. Die Logzeile ist `gpg: cannot open '/dev/tty': No such device or address`, Exit 2. Der Cron bleibt `0 3 * * *` UTC. Der vorherige Schedule-Lauf ist Nummer 42 (2026-12-20 09:04 UTC). Ein Schedule-Lauf mit Erstellzeit 2026-12-21 03:00 UTC fehlt. Nummer 43 ist der neueste Schedule-Lauf. Der Cron-Slot 2026-12-21 03:00 UTC war bei diesem Lesezugriff erreicht. Nummer 43 wurde um 2026-12-21 10:11 UTC erstellt. Der Cron-Slot 2026-12-22 03:00 UTC war bei diesem Lesezugriff noch nicht erreicht. Lint Cleanup 50610163427 (Nummer 7, 2026-12-20 09:54 UTC) hat `chore/ruff-cleanup-20261220` auf `4c25413` gepusht und ist beim Anlegen des Pull Requests gescheitert (`GitHub Actions is not permitted to create or approve pull requests`, Exit 1). Für diesen Kopf gibt es keinen Pull Request. Der Cron in `lint-cleanup.yml` ist `0 4 * * 0` UTC. Ein Schedule-Lauf mit Erstellzeit 2026-12-20 04:00 UTC fehlt. Dieser Lauf pusht diesen Branch nicht. Dieser Lesezugriff ist 2026-12-21 23:37 UTC. Der DORA-Cron in `dora.yml` ist `0 6 * * 1` UTC. Der neueste DORA-Lauf ist Nummer 7 (50815710589, 2026-12-21 13:53 UTC, Kopf `b428b07`) und hat `1f60028` auf `main` committet. Der Slot 2026-12-21 06:00 UTC war erreicht; der Lauf wurde um 13:53 UTC erstellt. `pr-review.yml` lädt nicht (doppelter `env`-Block im Schritt "Fetch PR diff", Lauf 1146, Kopf `22db06f`, keine Jobs, erstellt und aktualisiert 2026-12-21 22:40:27 UTC). Der vorherige Sync-Branch-Fehlschlag ist Lauf 1145 (Kopf `b5187ad`). Secrets, Reviewer und Branch Protection bleiben offen. Details: Git-Snapshot in `PROJECT_STATUS.md`.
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
- **Stand:** Letzter grüner Deploy to DEV bleibt 2026-11-21 für `71e8726` (#190, Lauf 44880160990). Der DORA-Snapshot auf `main` (erzeugt 2026-12-21 13:53 UTC) deckt die letzten 30 Tage seit 2026-11-21 ab und listet 0 Deploys. `.runtime/last-deploy-sha` auf `main` bleibt `6ccc036` (2026-11-07) und hinkt Actions hinterher. R005 (Schema head `008`, Q2P-Grants, Quoter ENABLED) ist host-seitig offen.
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
