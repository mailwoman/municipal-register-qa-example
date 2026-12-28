<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-active.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# Esempio di controllo qualità del registro comunale degli indirizzi

Repository di riferimento che dimostra controlli di qualità automatizzati e offline conformi a ISO 19160-3 per i registri degli indirizzi con [Mailwoman](https://mailwoman.post) (la piattaforma offline di intelligence per gli indirizzi) tramite [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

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

Questo repository di esempio (dataset CSV sintetici in `data/` e file di workflow iniziali) è dedicato al pubblico dominio sotto `CC0-1.0`. `mailwoman/register-validate-action` è concesso in licenza `Apache-2.0` e la CLI Mailwoman mantiene la doppia licenza `AGPL-3.0-only OR LicenseRef-Commercial`.

Consulta [`LICENSE`](./LICENSE) per i termini completi.
