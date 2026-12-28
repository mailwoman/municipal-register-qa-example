<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-active.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# Exemplo de garantia de qualidade de cadastro municipal de endereços

Repositório de referência que demonstra verificações de qualidade automatizadas e offline em conformidade com a norma ISO 19160-3 para cadastros de endereços com o [Mailwoman](https://mailwoman.post) (a plataforma offline de inteligência de endereços) por meio de [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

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

Este repositório de exemplo (conjuntos de dados CSV sintéticos em `data/` e arquivos de workflow iniciais) é dedicado ao domínio público sob `CC0-1.0`. A ação `mailwoman/register-validate-action` é licenciada sob `Apache-2.0`, e a CLI do Mailwoman permanece sob licença dupla `AGPL-3.0-only OR LicenseRef-Commercial`.

Consulte [`LICENSE`](./LICENSE) para os termos completos.
