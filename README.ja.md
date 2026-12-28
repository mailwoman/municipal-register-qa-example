<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-active.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# 自治体住所台帳 QA サンプル

[`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) を介してオフライン住所インテリジェンス基盤 [Mailwoman](https://mailwoman.post) を用いた、自動かつオフラインの ISO 19160-3 住所台帳品質チェックを示すリファレンスリポジトリです。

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

このサンプルリポジトリ全体（`data/` 配下の合成 CSV データセットおよびスターターワークフローファイル）は `CC0-1.0` のもとでパブリックドメインに提供されています。呼び出される `mailwoman/register-validate-action` は `Apache-2.0`、Mailwoman CLI は `AGPL-3.0-only OR LicenseRef-Commercial` のデュアルライセンスです。

全文は [`LICENSE`](./LICENSE) を参照してください。
