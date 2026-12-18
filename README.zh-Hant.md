<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-1d40bc?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# 市政地址名冊品質保證範例

參考儲存庫，示範如何使用 [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) 執行自動化、離線的 ISO 19160-3 地址名冊品質把關。

## 合成地址名冊快照

`data/` 中的所有地址均屬於虛構市政區（`Riverbend, MN 55901`），不含任何真實居民或地籍紀錄。

- **`data/v1-dirty.csv`** — 未經清理的市政匯出檔，包含預先植入的品質缺陷：
  - 6 列缺少或為非數值的座標（`MUNI-0101` 至 `MUNI-0106`），外加一列嵌於檔案中段的重複標頭列，其 `lat`/`lon` 權杖為非數值（`nonFinite = 7`，> 5），以確認缺少的座標絕不會被誤歸為堆疊座標叢集。
  - 2 列位於 `(0, 0)`（Null Island，`MUNI-0201`、`MUNI-0202`）。
  - 6 筆不同地址堆疊於同一個市政廳質心座標（`44.97780, -93.26500`，`MUNI-0301` 至 `MUNI-0306`），產生 `stackedPointsCount = 1` 與 `stackedRecordsTotal = 6`。
  - 1 列缺少 `street_name`（`MUNI-0401`），以及 1 列缺少 `house_number`（`MUNI-0402`）。
  - 1 列嵌於檔案中段的重複 CSV 標頭列（`source_record_id,house_number,street_name,...`），觸發 `headerLeaks`。
- **`data/v2-clean.csv`** — 清理後的 26 列快照，修復 `v1-dirty.csv` 中的所有缺陷，具備各自獨立的有效座標、完整的街道與門牌欄位，且無外洩的標頭列。

## CI 驗證工作流程

[`.github/workflows/register-qa.yml`](./.github/workflows/register-qa.yml) 會在每次推送與拉取請求時執行兩項作業：

1. **`dirty-snapshot-must-fail`** 以 `strict: "true"` 對 `data/v1-dirty.csv` 執行 `mailwoman/register-validate-action@main`（`continue-on-error: true`），隨後驗證該 Action 已失敗、發布了 `v1-dirty-qa-report` HTML 與 JSON 成品、寫入了 GitHub Step Summary，並記錄每一類植入缺陷（`nonFinite > 5`、`nullIsland = 2`、僅包含有限座標的 `stackedPointsCount = 1`、缺少街道、缺少門牌號碼及 `headerLeaks`）。
2. **`clean-snapshot-must-pass`** 以 `strict: "true"` 對 `data/v2-clean.csv` 執行 `mailwoman/register-validate-action@main`，驗證結束碼為 `0`、全部 26 筆紀錄零錯誤且零警告、已上傳 `v2-clean-qa-report` HTML 成品，且已填寫 GitHub Step Summary。

## 授權條款

- `data/` 下的合成 CSV 資料集依 `CC0-1.0` 釋出至公眾領域。
- 工作流程檔案與儲存庫工具採用 `AGPL-3.0-only OR LicenseRef-Commercial` 雙重授權。

完整條款請參閱 [`LICENSE`](./LICENSE)。
