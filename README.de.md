<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-active.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# Beispiel für kommunale Adressregister-Qualitätssicherung

Referenz-Repository zur Demonstration automatisierter, offline ausführbarer ISO-19160-3-Qualitätsprüfungen für Adressregister mit [Mailwoman](https://mailwoman.post) (der Offline-Plattform für Adressintelligenz) über [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

## Synthetische Adressregister-Snapshots

Alle Adressen in `data/` gehören zu einer fiktiven Gemeinde (`Riverbend, MN 55901`) und enthalten keine realen Einwohner- oder Flurstücksdaten.

- **`data/v1-dirty.csv`** — Unbereinigter kommunaler Export mit absichtlich eingebrachten Qualitätsmängeln:
  - 6 Zeilen mit fehlenden oder nicht-numerischen Koordinaten (`MUNI-0101` bis `MUNI-0106`) sowie eine mitten in der Datei wiederholte Kopfzeile mit nicht-numerischen `lat`/`lon`-Tokens (`nonFinite = 7`, > 5), was bestätigt, dass fehlende Koordinaten niemals fälschlich als gestapelter Koordinaten-Cluster gruppiert werden.
  - 2 Zeilen auf Null Island `(0, 0)` (`MUNI-0201`, `MUNI-0202`).
  - 6 unterschiedliche Adressen, die auf denselben Zentroid des Rathauses gestapelt sind (`44.97780, -93.26500`, `MUNI-0301` bis `MUNI-0306`), was `stackedPointsCount = 1` und `stackedRecordsTotal = 6` erzeugt.
  - 1 Zeile ohne `street_name` (`MUNI-0401`) und 1 Zeile ohne `house_number` (`MUNI-0402`).
  - 1 wiederholte CSV-Kopfzeile mitten in der Datei (`source_record_id,house_number,street_name,...`), die `headerLeaks` auslöst.
- **`data/v2-clean.csv`** — Bereinigter Snapshot mit 26 Zeilen, der jeden Fehler aus `v1-dirty.csv` behebt, mit eindeutigen gültigen Koordinaten, vollständigen Straßen- und Hausnummernfeldern sowie ohne eingebettete Kopfzeilen.

## CI-Verifizierungsworkflow

[`.github/workflows/register-qa.yml`](./.github/workflows/register-qa.yml) führt bei jedem Push und Pull Request zwei Jobs aus:

1. **`dirty-snapshot-must-fail`** führt `mailwoman/register-validate-action@main` mit `strict: "true"` gegen `data/v1-dirty.csv` aus (`continue-on-error: true`) und prüft anschließend, dass die Action fehlgeschlagen ist, die HTML- und JSON-Artefakte `v1-dirty-qa-report` veröffentlicht hat, die GitHub Step Summary geschrieben hat und jede eingebrachte Fehlerklasse erfasst hat (`nonFinite > 5`, `nullIsland = 2`, `stackedPointsCount = 1` ausschließlich mit endlichen Koordinaten, fehlender Straßenname, fehlende Hausnummer und `headerLeaks`).
2. **`clean-snapshot-must-pass`** führt `mailwoman/register-validate-action@main` mit `strict: "true"` gegen `data/v2-clean.csv` aus und prüft Exit-Code `0`, null Fehler und null Warnungen über alle 26 Datensätze, das hochgeladene HTML-Artefakt `v2-clean-qa-report` sowie die gefüllte GitHub Step Summary.

## Lizenzierung

Dieses Beispiel-Repository (synthetische CSV-Datensätze unter `data/` und Starter-Workflow-Dateien) ist unter `CC0-1.0` gemeinfrei gewidmet. `mailwoman/register-validate-action` steht unter `Apache-2.0`, und die Mailwoman-CLI bleibt doppelt lizenziert unter `AGPL-3.0-only OR LicenseRef-Commercial`.

Siehe [`LICENSE`](./LICENSE) für die vollständigen Bedingungen.
