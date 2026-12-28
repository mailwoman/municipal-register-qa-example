<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-active.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# Ejemplo de control de calidad de registro municipal de direcciones

Repositorio de referencia que demuestra puertas de calidad automatizadas y sin conexión conforme a ISO 19160-3 para registros de direcciones con [Mailwoman](https://mailwoman.post) (la plataforma sin conexión de inteligencia de direcciones) mediante [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

## Instantáneas sintéticas del registro de direcciones

Todas las direcciones en `data/` pertenecen a un municipio ficticio (`Riverbend, MN 55901`) y no contienen datos reales de residentes ni de parcelas.

- **`data/v1-dirty.csv`** — Exportación municipal sin limpiar con defectos de calidad introducidos deliberadamente:
  - 6 filas con coordenadas faltantes o no numéricas (`MUNI-0101` a `MUNI-0106`), más una fila de encabezado repetida a mitad del archivo cuyos tokens `lat`/`lon` no son numéricos (`nonFinite = 7`, > 5), confirmando que las coordenadas faltantes nunca se agrupan erróneamente como un cúmulo de coordenadas apiladas.
  - 2 filas en `(0, 0)` (Null Island, `MUNI-0201`, `MUNI-0202`).
  - 6 direcciones distintas apiladas en una misma coordenada centroide del ayuntamiento (`44.97780, -93.26500`, `MUNI-0301` a `MUNI-0306`), produciendo `stackedPointsCount = 1` y `stackedRecordsTotal = 6`.
  - 1 fila sin `street_name` (`MUNI-0401`) y 1 fila sin `house_number` (`MUNI-0402`).
  - 1 fila de encabezado CSV repetida incrustada a mitad del archivo (`source_record_id,house_number,street_name,...`), lo que activa `headerLeaks`.
- **`data/v2-clean.csv`** — Instantánea limpia de 26 filas que corrige cada defecto de `v1-dirty.csv` con coordenadas válidas distintas, campos completos de calle y número de casa y sin filas de encabezado filtradas.

## Flujo de trabajo de verificación en CI

[`.github/workflows/register-qa.yml`](./.github/workflows/register-qa.yml) ejecuta dos trabajos en cada push y pull request:

1. **`dirty-snapshot-must-fail`** ejecuta `mailwoman/register-validate-action@main` con `strict: "true"` sobre `data/v1-dirty.csv` (`continue-on-error: true`), y luego verifica que la acción haya fallado, haya publicado los artefactos HTML y JSON `v1-dirty-qa-report`, haya escrito el GitHub Step Summary y haya registrado todas las clases de defectos introducidos (`nonFinite > 5`, `nullIsland = 2`, `stackedPointsCount = 1` solo con coordenadas finitas, calle faltante, número de casa faltante y `headerLeaks`).
2. **`clean-snapshot-must-pass`** ejecuta `mailwoman/register-validate-action@main` con `strict: "true"` sobre `data/v2-clean.csv`, y verifica el código de salida `0`, cero errores y cero advertencias en los 26 registros, el artefacto HTML `v2-clean-qa-report` cargado y el GitHub Step Summary poblado.

## Licencias

Este repositorio de ejemplo (conjuntos de datos CSV sintéticos bajo `data/` y archivos de flujo de trabajo iniciales) está dedicado al dominio público bajo `CC0-1.0`. `mailwoman/register-validate-action` tiene licencia `Apache-2.0` y la CLI de Mailwoman mantiene la licencia dual `AGPL-3.0-only OR LicenseRef-Commercial`.

Consulte [`LICENSE`](./LICENSE) para los términos completos.
