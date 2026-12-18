<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-1d40bc?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# Exemplo de garantia de qualidade de cadastro municipal de endereços

Repositório de referência que demonstra verificações de qualidade automatizadas e offline em conformidade com a norma ISO 19160-3 para cadastros de endereços usando [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

## Snapshots sintéticos de cadastro de endereços

Todos os endereços em `data/` pertencem a um município fictício (`Riverbend, MN 55901`) e não contêm registros reais de moradores ou lotes.

- **`data/v1-dirty.csv`** — Exportação municipal sem limpeza contendo defeitos de qualidade inseridos propositalmente:
  - 6 linhas com coordenadas ausentes ou não numéricas (`MUNI-0101` a `MUNI-0106`), além de uma linha de cabeçalho repetida no meio do arquivo cujos tokens `lat`/`lon` são não numéricos (`nonFinite = 7`, > 5), confirmando que coordenadas ausentes nunca são agrupadas incorretamente como um cluster de coordenadas empilhadas.
  - 2 linhas em `(0, 0)` (Null Island, `MUNI-0201`, `MUNI-0202`).
  - 6 endereços distintos empilhados na mesma coordenada do centroide da prefeitura (`44.97780, -93.26500`, `MUNI-0301` a `MUNI-0306`), gerando `stackedPointsCount = 1` e `stackedRecordsTotal = 6`.
  - 1 linha sem `street_name` (`MUNI-0401`) e 1 linha sem `house_number` (`MUNI-0402`).
  - 1 linha de cabeçalho CSV repetida incorporada no meio do arquivo (`source_record_id,house_number,street_name,...`), acionando `headerLeaks`.
- **`data/v2-clean.csv`** — Snapshot limpo de 26 linhas que corrige todos os defeitos de `v1-dirty.csv` com coordenadas válidas distintas, campos completos de logradouro e número e sem linhas de cabeçalho vazadas.

## Workflow de verificação em CI

[`.github/workflows/register-qa.yml`](./.github/workflows/register-qa.yml) executa dois jobs a cada push e pull request:

1. **`dirty-snapshot-must-fail`** executa `mailwoman/register-validate-action@main` com `strict: "true"` em `data/v1-dirty.csv` (`continue-on-error: true`), depois verifica se a action falhou, publicou os artefatos HTML e JSON `v1-dirty-qa-report`, escreveu o GitHub Step Summary e registrou todas as classes de defeitos inseridas (`nonFinite > 5`, `nullIsland = 2`, `stackedPointsCount = 1` apenas com coordenadas finitas, logradouro ausente, número ausente e `headerLeaks`).
2. **`clean-snapshot-must-pass`** executa `mailwoman/register-validate-action@main` com `strict: "true"` em `data/v2-clean.csv`, verifica o código de saída `0`, zero erros e zero avisos em todos os 26 registros, o artefato HTML `v2-clean-qa-report` enviado e o GitHub Step Summary preenchido.

## Licenciamento

- Os conjuntos de dados CSV sintéticos em `data/` são dedicados ao domínio público sob `CC0-1.0`.
- Os arquivos de workflow e as ferramentas do repositório possuem licença dupla sob `AGPL-3.0-only OR LicenseRef-Commercial`.

Consulte [`LICENSE`](./LICENSE) para os termos completos.
