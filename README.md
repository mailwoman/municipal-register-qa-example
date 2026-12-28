<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-active.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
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

# Municipal Address Register QA Example

Reference repository demonstrating automated, offline ISO 19160-3 address register quality checks with [Mailwoman](https://mailwoman.post) (the offline address intelligence platform) via [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

## Synthetic address register snapshots

All addresses in `data/` belong to a fictional municipality (`Riverbend, MN 55901`) and contain no real resident or parcel records.

- **`data/v1-dirty.csv`** — Uncleaned municipal export containing seeded quality defects:
  - 6 rows with missing or non-numeric coordinates (`MUNI-0101` through `MUNI-0106`), plus a mid-file repeated header row whose `lat`/`lon` tokens are non-numeric (`nonFinite = 7`, > 5), confirming missing coordinates are never falsely grouped as a stacked coordinate cluster.
  - 2 rows at `(0, 0)` null island (`MUNI-0201`, `MUNI-0202`).
  - 6 distinct addresses stacked on one identical city-hall centroid coordinate (`44.97780, -93.26500`, `MUNI-0301` through `MUNI-0306`), producing `stackedPointsCount = 1` and `stackedRecordsTotal = 6`.
  - 1 row missing `street_name` (`MUNI-0401`) and 1 row missing `house_number` (`MUNI-0402`).
  - 1 repeated CSV header row embedded mid-file (`source_record_id,house_number,street_name,...`), triggering `headerLeaks`.
- **`data/v2-clean.csv`** — Cleaned 26-row snapshot resolving every defect in `v1-dirty.csv` with distinct valid coordinates, complete street and house-number fields, and no leaked header rows.

## CI verification workflow

[`.github/workflows/register-qa.yml`](./.github/workflows/register-qa.yml) runs two jobs on every push and pull request:

1. **`dirty-snapshot-must-fail`** runs `mailwoman/register-validate-action@main` with `strict: "true"` against `data/v1-dirty.csv` (`continue-on-error: true`), then verifies that the action failed, published the `v1-dirty-qa-report` HTML and JSON artifacts, wrote the GitHub Step Summary, and recorded every seeded defect class (`nonFinite > 5`, `nullIsland = 2`, `stackedPointsCount = 1` with finite coordinates only, missing street, missing house number, and header leaks).
2. **`clean-snapshot-must-pass`** runs `mailwoman/register-validate-action@main` with `strict: "true"` against `data/v2-clean.csv`, verifies exit code `0`, zero errors and zero warnings across all 26 records, the uploaded `v2-clean-qa-report` HTML artifact, and the populated GitHub Step Summary.

## Licensing

This example repository (synthetic CSV datasets under `data/` and starter workflow files) is dedicated to the public domain under `CC0-1.0`. The invoked `mailwoman/register-validate-action` is licensed under `Apache-2.0`, and the Mailwoman CLI remains dual-licensed under `AGPL-3.0-only OR LicenseRef-Commercial`.

See [`LICENSE`](./LICENSE) for full terms.
