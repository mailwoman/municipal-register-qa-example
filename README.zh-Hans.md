<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-1d40bc?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

# 市政地址登记册质量保障示例

参考仓库，演示如何使用 [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) 对地址登记册执行自动化、离线的 ISO 19160-3 质量门禁检查。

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

- `data/` 下的合成 CSV 数据集依据 `CC0-1.0` 贡献至公共领域。
- 工作流文件和仓库工具采用 `AGPL-3.0-only OR LicenseRef-Commercial` 双重许可。

完整条款请参见 [`LICENSE`](./LICENSE)。
