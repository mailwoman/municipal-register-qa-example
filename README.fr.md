<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-active.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# Exemple d'assurance qualité de registre municipal d'adresses

Dépôt de référence illustrant des contrôles qualité automatisés et hors ligne conformes à la norme ISO 19160-3 pour les registres d'adresses avec [Mailwoman](https://mailwoman.post) (la plateforme d'intelligence d'adresses hors ligne) via [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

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

Ce dépôt d'exemple (jeux de données CSV synthétiques sous `data/` et fichiers de workflow de démarrage) est placé dans le domaine public sous `CC0-1.0`. `mailwoman/register-validate-action` est sous licence `Apache-2.0` et la CLI Mailwoman reste sous double licence `AGPL-3.0-only OR LicenseRef-Commercial`.

Consultez [`LICENSE`](./LICENSE) pour les conditions complètes.
