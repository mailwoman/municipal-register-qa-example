<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-1d40bc?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# 自治体住所台帳 QA サンプル

[`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) を用いた、自動かつオフラインの ISO 19160-3 住所台帳品質ゲートを示すリファレンスリポジトリです。

## 合成住所台帳スナップショット

`data/` 内のすべての住所は架空の自治体（`Riverbend, MN 55901`）に属しており、実在の住民や地番レコードは一切含まれていません。

- **`data/v1-dirty.csv`** — 意図的に品質欠陥を埋め込んだ未クレンジングの自治体エクスポート：
  - 座標が欠損または非数値である 6 行（`MUNI-0101` 〜 `MUNI-0106`）、および `lat`/`lon` トークンが非数値となるファイル途中の重複ヘッダー行 1 行（`nonFinite = 7`、> 5）。これにより、欠損座標が重複座標クラスターとして誤分類されないことを確認します。
  - `(0, 0)`（Null Island）を指す 2 行（`MUNI-0201`、`MUNI-0202`）。
  - 市庁舎の同一重心座標（`44.97780, -93.26500`）に積み重なった 6 件の異なる住所（`MUNI-0301` 〜 `MUNI-0306`）。これにより `stackedPointsCount = 1`、`stackedRecordsTotal = 6` が検出されます。
  - `street_name` が欠損した 1 行（`MUNI-0401`）および `house_number` が欠損した 1 行（`MUNI-0402`）。
  - ファイル途中に埋め込まれた重複 CSV ヘッダー行 1 行（`source_record_id,house_number,street_name,...`）。これにより `headerLeaks` が検出されます。
- **`data/v2-clean.csv`** — `v1-dirty.csv` のすべての欠陥を解消した 26 行のクレンジング済みスナップショット。個別の有効座標、欠損のない通り名および番地フィールドを備え、ヘッダー行の混入はありません。

## CI 検証ワークフロー

[`.github/workflows/register-qa.yml`](./.github/workflows/register-qa.yml) は、すべてのプッシュおよびプルリクエストで 2 つのジョブを実行します：

1. **`dirty-snapshot-must-fail`** は `data/v1-dirty.csv` に対して `strict: "true"` で `mailwoman/register-validate-action@main` を実行し（`continue-on-error: true`）、アクションが失敗したこと、`v1-dirty-qa-report` HTML/JSON アーティファクトが公開されたこと、GitHub Step Summary が出力されたこと、および埋め込んだすべての欠陥種別（`nonFinite > 5`、`nullIsland = 2`、有限座標のみによる `stackedPointsCount = 1`、通り名欠損、番地欠損、`headerLeaks`）が記録されたことを検証します。
2. **`clean-snapshot-must-pass`** は `data/v2-clean.csv` に対して `strict: "true"` で `mailwoman/register-validate-action@main` を実行し、終了コード `0`、全 26 件でエラー 0・警告 0、`v2-clean-qa-report` HTML アーティファクトのアップロード、および GitHub Step Summary の出力を検証します。

## ライセンス

- `data/` 配下の合成 CSV データセットは `CC0-1.0` のもとでパブリックドメインに提供されています。
- ワークフローファイルおよびリポジトリツールは `AGPL-3.0-only OR LicenseRef-Commercial` のデュアルライセンスで提供されています。

全文は [`LICENSE`](./LICENSE) を参照してください。
