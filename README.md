<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-1d40bc?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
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

# Municipal Address Register QA Example

Reference repository demonstrating automated, offline ISO 19160-3 address register quality gates using [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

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

- Synthetic CSV datasets under `data/` are dedicated to the public domain under `CC0-1.0`.
- Workflow files and repository tooling are dual-licensed under `AGPL-3.0-only OR LicenseRef-Commercial`.

See [`LICENSE`](./LICENSE) for full terms.
