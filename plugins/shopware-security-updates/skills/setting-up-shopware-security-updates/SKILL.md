---
name: setting-up-shopware-security-updates
description: Use when a Shopware 6 project should get, or already has, the automated security updates from alphanauten/project-template-shopware (security-update.yml, deploy-production.yml, deploy-staging.yml, reusable-*.yml@v1), with or without a staging server, or when such a setup fails, deploys unexpectedly or never auto-merges.
---

# Sicherheitsupdates in einem Shopware-Projekt einrichten

## Überblick

Die Logik liegt in `alphanauten/project-template-shopware` als Reusable Workflows. Das Projekt bekommt nur kurze Aufrufer. **Was welche Variable und welches Secret tut, steht in den Kopfkommentaren von `security-update.yml`, `deploy-production.yml` und `deploy-staging.yml` im Template unter `@v1`. Lies sie zuerst.** Dieser Skill ergänzt, was du am Projekt prüfen musst und wie du übergibst.

## Ablauf

1. **Betriebsart bestimmen.** Gibt es einen Staging-Host (`inventory.yaml`/`deploy.php`, bestehende `deploy-staging.yml`)? Dann mit Staging: `deploy-staging.yml` übernehmen, `STAGING_URL` setzen. Sonst ohne Staging: `deploy-staging.yml` weglassen. Ohne Staging deployt jeder Merge auf `main` sofort nach Produktion.
2. **Projekt prüfen** (Tabelle unten), bevor du Dateien schreibst.
3. **Aufrufer schreiben.** Kopiere `security-update.yml` und `deploy-production.yml`, mit Staging auch `deploy-staging.yml`, aus dem Template. Alte Workflows gleichen Namens ersetzt du vollständig:
   - Alle `uses:` bleiben auf `@v1`, nie `@main` oder ein Branch.
   - Setze `php_version` überall auf dieselbe Server-Minor (Security-Update, Build, Staging). Smoke-Test und Rollback stecken in `reusable-deploy.yml` (`smoke_url`, `rollback`), keine eigenen Jobs dafür im Aufrufer.
   - Projektspezifische Eingaben aus dem alten Workflow übernehmen, z. B. `node_version`. Was der alte Workflow nicht setzt, bleibt beim Standard.
   - Weitere Dateien (AGENTS.md, README, …) nur auf Nachfrage ändern.
4. **actionlint** ausführen, z. B. `docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:latest`. SC2016 zu PHP in einfachen Anführungszeichen ist erwartet. actionlint prüft keine Eingaben entfernter Workflows: Gleiche jedes `with:` von Hand mit `on.workflow_call.inputs` der Reusables in `@v1` ab.
5. **Als Branch und PR übergeben.** Die GitHub-Einstellungen unten kommen als Checkliste in die PR-Beschreibung. Ohne Staging schreibst du deutlich hinein: Der Merge selbst deployt nach Produktion, also tagsüber mergen. Außerdem gehören zwei Grenzen hinein: Der Smoke-Test deckt weder Checkout noch Zahlung ab, und der Rollback dreht keine DB-Migrationen zurück.

## Projekt prüfen

| Prüfung | Wie | Warum |
|---|---|---|
| PHP-Version des Servers | `.ddev/config.yaml`, `devenv.nix`, `php_version` im alten Workflow, Hoster | Composer löst gegen diese Version auf |
| Kein `config.platform.php` | `composer.json` | Shopware rät davon ab. `"8.4"` gilt als 8.4.0 und blockiert Pakete, die ≥ 8.4.1 verlangen. Falls vorhanden: entfernen und `composer update --lock` mit **Composer ≥ 2.11** ausführen (ältere Versionen löschen `published-time` aus dem Lock) |
| Läuft ohne Dev-Pakete | `deployer/deployer` und `shopware/deployment-helper` stehen in `require`. `config/bundles.php`: Dev-Bundles nur für `dev`/`test`. Kein Code in `custom/`/`config/` nutzt ein Paket aus `require-dev` | `reusable-deploy.yml@v1` baut mit `--no-dev` |
| Security-Plugin | `store.shopware.com/swagplatformsecurity` in `composer.json` | Spur 1 aktualisiert es. Fehlt es, mit dem Kollegen klären |
| Smoke-Test besteht heute | `curl` auf `PRODUCTION_URL` (und die Staging-URL), jeweils die Ziel-URL ohne Redirect (www/non-www): `/` 200 mit `</html>`, `/search?search=test` 200, unbekannte URL 404, `/admin` 200 mit `</html>`. Basic Auth als Secret `*_BASIC_AUTH` | Ein Smoke-Test, der schon heute scheitert, löst nach dem ersten Deploy einen Rollback aus |
| Erster Lauf | `composer audit --locked --no-dev` | sagt voraus, ob sofort ein PR kommt |

Lies nie `auth.json` oder `.env*`. Für Composer-Befehle ohne Zugangsdaten setzt du `COMPOSER_HOME` auf ein leeres Verzeichnis.

## GitHub-Einstellungen (Checkliste für den Kollegen)

1. Security-Bot-App für das Repo freigeben und die Org-Secrets `SECURITY_BOT_*` unter „Repository access“ für das Repo freigeben.
2. `SHOPWARE_PACKAGES_TOKEN` als **Repository-Secret** anlegen, mit dem Composer-Token genau dieses Shops (Shopware Account → Shops → Composer-Token). Der Token gilt pro Shop. Ein Environment-Secret (z. B. nur in `production`) sieht der Security-Job nicht, weil er ohne Environment läuft.
3. Variablen setzen: `PRODUCTION_URL` und, nur mit Staging, `STAGING_URL`. Optional: `DEPLOY_FREEZE`, Zeitfenster.
4. Settings → „Allow auto-merge“ aktivieren. Vorhandene PR-Checks (z. B. PHPStan aus `tests.yml`) als **Required Status Checks** auf `main` eintragen, damit der Auto-Merge auf sie wartet. Gibt es keine, merged der Auto-Merge direkt nach dem Build-Check.
5. Schutzregeln der Environments prüfen: Required Reviewers oder Branch-Filter auf `production` halten automatischen Deploy und Rollback an, bis jemand freigibt.
6. Den ersten Security-PR von Hand prüfen und mergen. Erst danach `SECURITY_AUTOMERGE=true` setzen, mit Staging auch `SECURITY_AUTODEPLOY=true`.

**Die Bot-App bekommt nie ein Bypass-Recht auf die Branch Protection.** Ein Bypass hebelt Build-Check und Required Checks aus und bringt ungeprüfte Updates live.

## Häufige Fehler

| Fehler | Folge |
|---|---|
| `uses: …@main` oder `@<branch>` | Ungetestete Template-Änderungen landen sofort im Shop. Wird der Branch gelöscht, bricht der Workflow |
| `cancel-in-progress: true` bei Deploys | Ein abgebrochener Deployer-Lauf hinterlässt einen Lock |
| Ohne Staging `SECURITY_AUTODEPLOY`/`SHOPWARE_AUTOMERGE` setzen | Wirkungslos, das Zeitfenster gilt beim Merge |
| Eigene `AUTODEPLOY_DAYS`/`AUTODEPLOY_HOURS`, aber Cron unverändert | Der Lauf liegt außerhalb des Fensters: ohne Staging wird nie gemergt, mit Staging nie automatisch deployt (Gate-Termine in `deploy-production.yml`) |
| Gate wieder stündlich planen | Rund 50 übersprungene Läufe pro Woche in Actions; zwei Termine im Fenster reichen, weil der Sicherheitslauf einmal täglich kommt |
| `PRODUCTION_URL` fehlt | Kein Smoke-Test und kein Rollback |
| Alter Aufrufer mit eigenen `smoke`/`rollback`-Jobs und zusätzlich `smoke_url`/`rollback` | Smoke-Test doppelt, im Fehlerfall zwei Rollbacks, also zwei Releases zurück |
| Bot-App mit Bypass, damit „es durchgeht“ | Build-Check und Required Checks wirken nicht mehr |
