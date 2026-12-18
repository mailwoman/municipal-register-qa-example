<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-1d40bc?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# Exemple d'assurance qualité de registre municipal d'adresses

Dépôt de référence illustrant des contrôles qualité automatisés et hors ligne conformes à la norme ISO 19160-3 pour les registres d'adresses à l'aide de [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

## Instantanés synthétiques de registre d'adresses

Toutes les adresses dans `data/` appartiennent à une municipalité fictive (`Riverbend, MN 55901`) et ne contiennent aucune donnée réelle d'habitants ou de parcelles.

- **`data/v1-dirty.csv`** — Export municipal non nettoyé contenant des défauts de qualité injectés volontairement :
  - 6 lignes avec des coordonnées manquantes ou non numériques (`MUNI-0101` à `MUNI-0106`), plus une ligne d'en-tête répétée au milieu du fichier dont les jetons `lat`/`lon` ne sont pas numériques (`nonFinite = 7`, > 5), confirmant que les coordonnées manquantes ne sont jamais regroupées à tort comme un amas de coordonnées empilées.
  - 2 lignes à `(0, 0)` (Null Island, `MUNI-0201`, `MUNI-0202`).
  - 6 adresses distinctes empilées sur la même coordonnée du centroïde de l'hôtel de ville (`44.97780, -93.26500`, `MUNI-0301` à `MUNI-0306`), produisant `stackedPointsCount = 1` et `stackedRecordsTotal = 6`.
  - 1 ligne sans `street_name` (`MUNI-0401`) et 1 ligne sans `house_number` (`MUNI-0402`).
  - 1 ligne d'en-tête CSV répétée insérée au milieu du fichier (`source_record_id,house_number,street_name,...`), déclenchant `headerLeaks`.
- **`data/v2-clean.csv`** — Instantané nettoyé de 26 lignes corrigeant chaque défaut de `v1-dirty.csv` avec des coordonnées valides distinctes, des champs de rue et de numéro civique complets et aucune fuite d'en-tête.

## Workflow de vérification CI

[`.github/workflows/register-qa.yml`](./.github/workflows/register-qa.yml) exécute deux tâches à chaque push et pull request :

1. **`dirty-snapshot-must-fail`** exécute `mailwoman/register-validate-action@main` avec `strict: "true"` sur `data/v1-dirty.csv` (`continue-on-error: true`), puis vérifie que l'action a échoué, publié les artefacts HTML et JSON `v1-dirty-qa-report`, écrit le GitHub Step Summary et relevé chaque catégorie de défaut injecté (`nonFinite > 5`, `nullIsland = 2`, `stackedPointsCount = 1` uniquement avec des coordonnées finies, nom de rue manquant, numéro civique manquant et `headerLeaks`).
2. **`clean-snapshot-must-pass`** exécute `mailwoman/register-validate-action@main` avec `strict: "true"` sur `data/v2-clean.csv`, puis vérifie le code de sortie `0`, zéro erreur et zéro avertissement sur les 26 enregistrements, l'artefact HTML `v2-clean-qa-report` téléversé et le GitHub Step Summary rempli.

## Licences

- Les jeux de données CSV synthétiques sous `data/` sont placés dans le domaine public sous `CC0-1.0`.
- Les fichiers de workflow et les outils du dépôt sont sous double licence `AGPL-3.0-only OR LicenseRef-Commercial`.

Consultez [`LICENSE`](./LICENSE) pour les conditions complètes.
