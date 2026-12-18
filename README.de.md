<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-1d40bc?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# Beispiel für kommunale Adressregister-Qualitätssicherung

Referenz-Repository zur Demonstration automatisierter, offline ausführbarer ISO-19160-3-Qualitätsprüfungen für Adressregister mit [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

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

- Synthetische CSV-Datensätze unter `data/` sind unter `CC0-1.0` gemeinfrei gewidmet.
- Workflow-Dateien und Repository-Werkzeuge stehen unter der Doppellizenz `AGPL-3.0-only OR LicenseRef-Commercial`.

Siehe [`LICENSE`](./LICENSE) für die vollständigen Bedingungen.
