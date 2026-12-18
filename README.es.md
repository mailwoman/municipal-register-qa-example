<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-1d40bc?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# Ejemplo de control de calidad de registro municipal de direcciones

Repositorio de referencia que demuestra puertas de calidad automatizadas y sin conexión conforme a ISO 19160-3 para registros de direcciones mediante [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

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

- Los conjuntos de datos CSV sintéticos bajo `data/` están dedicados al dominio público bajo `CC0-1.0`.
- Los archivos de flujo de trabajo y herramientas del repositorio tienen doble licencia bajo `AGPL-3.0-only OR LicenseRef-Commercial`.

Consulte [`LICENSE`](./LICENSE) para los términos completos.
