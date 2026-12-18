<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-1d40bc?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# Esempio di controllo qualità del registro comunale degli indirizzi

Repository di riferimento che dimostra controlli di qualità automatizzati e offline conformi a ISO 19160-3 per i registri degli indirizzi tramite [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

## Istantanee sintetiche del registro degli indirizzi

Tutti gli indirizzi in `data/` appartengono a un comune immaginario (`Riverbend, MN 55901`) e non contengono dati reali di residenti o particelle catastali.

- **`data/v1-dirty.csv`** — Esportazione comunale non ripulita contenente difetti di qualità inseriti intenzionalmente:
  - 6 righe con coordinate mancanti o non numeriche (`MUNI-0101` fino a `MUNI-0106`), più una riga di intestazione ripetuta a metà file i cui token `lat`/`lon` non sono numerici (`nonFinite = 7`, > 5), confermando che le coordinate mancanti non vengono mai raggruppate erroneamente come un cluster di coordinate sovrapposte.
  - 2 righe su `(0, 0)` (Null Island, `MUNI-0201`, `MUNI-0202`).
  - 6 indirizzi distinti sovrapposti sulla stessa coordinata del centroide del municipio (`44.97780, -93.26500`, `MUNI-0301` fino a `MUNI-0306`), producendo `stackedPointsCount = 1` e `stackedRecordsTotal = 6`.
  - 1 riga priva di `street_name` (`MUNI-0401`) e 1 riga priva di `house_number` (`MUNI-0402`).
  - 1 riga di intestazione CSV ripetuta incorporata a metà file (`source_record_id,house_number,street_name,...`), che attiva `headerLeaks`.
- **`data/v2-clean.csv`** — Istantanea ripulita di 26 righe che risolve ogni difetto di `v1-dirty.csv` con coordinate valide distinte, campi completi di via e numero civico e nessuna intestazione duplicata.

## Workflow di verifica CI

[`.github/workflows/register-qa.yml`](./.github/workflows/register-qa.yml) esegue due job a ogni push e pull request:

1. **`dirty-snapshot-must-fail`** esegue `mailwoman/register-validate-action@main` con `strict: "true"` su `data/v1-dirty.csv` (`continue-on-error: true`), quindi verifica che l'azione sia fallita, abbia pubblicato gli artefatti HTML e JSON `v1-dirty-qa-report`, abbia scritto il GitHub Step Summary e abbia registrato ogni classe di difetto introdotta (`nonFinite > 5`, `nullIsland = 2`, `stackedPointsCount = 1` solo con coordinate finite, via mancante, numero civico mancante e `headerLeaks`).
2. **`clean-snapshot-must-pass`** esegue `mailwoman/register-validate-action@main` con `strict: "true"` su `data/v2-clean.csv`, verifica il codice di uscita `0`, zero errori e zero avvisi su tutti i 26 record, l'artefatto HTML `v2-clean-qa-report` caricato e il GitHub Step Summary compilato.

## Licenze

- I dataset CSV sintetici in `data/` sono dedicati al pubblico dominio sotto `CC0-1.0`.
- I file di workflow e gli strumenti del repository sono concessi con doppia licenza `AGPL-3.0-only OR LicenseRef-Commercial`.

Consulta [`LICENSE`](./LICENSE) per i termini completi.
