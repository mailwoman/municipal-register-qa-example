<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-inactive.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-active.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

# 市政地址登记册质量保障示例

参考仓库，演示如何通过 [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) 使用 [Mailwoman](https://mailwoman.post)（离线地址智能平台）对地址登记册执行自动化、离线的 ISO 19160-3 质量检查。

## 合成地址登记册快照

`data/` 中的所有地址均属于虚构城市（`Riverbend, MN 55901`），不包含任何真实居民或地块记录。

- **`data/v1-dirty.csv`** — 未经清理的市政导出文件，包含预先植入的质量缺陷：
  - 6 行缺失或非数值坐标（`MUNI-0101` 至 `MUNI-0106`），以及文件中间嵌入的一行重复表头，其 `lat`/`lon` 标记为非数值（`nonFinite = 7`，> 5），用于确认缺失坐标不会被误归类为堆叠坐标簇。
  - 2 行位于 `(0, 0)`（Null Island，`MUNI-0201`、`MUNI-0202`）。
  - 6 个不同地址堆叠在同一个市政厅质心坐标上（`44.97780, -93.26500`，`MUNI-0301` 至 `MUNI-0306`），产生 `stackedPointsCount = 1` 和 `stackedRecordsTotal = 6`。
  - 1 行缺失 `street_name`（`MUNI-0401`），1 行缺失 `house_number`（`MUNI-0402`）。
  - 1 行嵌入在文件中间的重复 CSV 表头（`source_record_id,house_number,street_name,...`），触发 `headerLeaks`。
- **`data/v2-clean.csv`** — 清理后的 26 行快照，修复了 `v1-dirty.csv` 中的全部缺陷，具有彼此不同的有效坐标、完整的街道和门牌号字段，且不含泄漏的表头行。

## CI 验证工作流

[`.github/workflows/register-qa.yml`](./.github/workflows/register-qa.yml) 在每次推送和拉取请求时运行两个作业：

1. **`dirty-snapshot-must-fail`** 以 `strict: "true"` 对 `data/v1-dirty.csv` 运行 `mailwoman/register-validate-action@main`（`continue-on-error: true`），然后验证该 Action 已失败、发布了 `v1-dirty-qa-report` HTML 和 JSON 产物、写入了 GitHub Step Summary，并记录了每一类预设缺陷（`nonFinite > 5`、`nullIsland = 2`、仅含有限坐标的 `stackedPointsCount = 1`、缺失街道、缺失门牌号以及 `headerLeaks`）。
2. **`clean-snapshot-must-pass`** 以 `strict: "true"` 对 `data/v2-clean.csv` 运行 `mailwoman/register-validate-action@main`，验证退出码为 `0`、全部 26 条记录零错误且零警告、上传了 `v2-clean-qa-report` HTML 产物，并填充了 GitHub Step Summary。

## 许可协议

本示例仓库（`data/` 下的合成 CSV 数据集及入门工作流文件）整体依据 `CC0-1.0` 贡献至公共领域。调用的 `mailwoman/register-validate-action` 采用 `Apache-2.0` 许可，Mailwoman CLI 仍采用 `AGPL-3.0-only OR LicenseRef-Commercial` 双重许可。

完整条款请参见 [`LICENSE`](./LICENSE)。
