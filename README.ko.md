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
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-1d40bc?style=flat-square" alt="한국어"></a>
</p>

# 지자체 주소 대장 QA 예제

[`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action)을 사용하여 자동화된 오프라인 ISO 19160-3 주소 대장 품질 게이트를 시연하는 참조 저장소입니다.

## 합성 주소 대장 스냅샷

`data/`의 모든 주소는 가상의 지자체(`Riverbend, MN 55901`)에 속하며 실제 주민이나 필지 기록을 포함하지 않습니다.

- **`data/v1-dirty.csv`** — 의도적으로 삽입된 품질 결함을 포함하는 정제 전 지자체 내보내기 파일:
  - 좌표가 누락되었거나 숫자가 아닌 6개 행(`MUNI-0101` ~ `MUNI-0106`)과 파일 중간에 반복되어 `lat`/`lon` 토큰이 숫자가 아닌 헤더 행 1개(`nonFinite = 7`, > 5)를 포함하여, 누락된 좌표가 중복 좌표 클러스터로 잘못 묶이지 않음을 확인합니다.
  - `(0, 0)`(Null Island) 위치의 2개 행(`MUNI-0201`, `MUNI-0202`).
  - 동일한 시청 중심점 좌표(`44.97780, -93.26500`)에 겹쳐진 6개의 서로 다른 주소(`MUNI-0301` ~ `MUNI-0306`)로, `stackedPointsCount = 1`과 `stackedRecordsTotal = 6`을 생성합니다.
  - `street_name`이 누락된 1개 행(`MUNI-0401`)과 `house_number`가 누락된 1개 행(`MUNI-0402`).
  - 파일 중간에 삽입된 반복 CSV 헤더 행 1개(`source_record_id,house_number,street_name,...`)로 `headerLeaks`를 유발합니다.
- **`data/v2-clean.csv`** — `v1-dirty.csv`의 모든 결함을 해결한 26개 행의 정제 스냅샷으로, 서로 다른 유효 좌표, 완전한 도로명 및 건물번호 필드를 갖추며 누출된 헤더 행이 없습니다.

## CI 검증 워크플로

[`.github/workflows/register-qa.yml`](./.github/workflows/register-qa.yml)은 모든 푸시 및 풀 리퀘스트에서 두 개의 작업을 실행합니다:

1. **`dirty-snapshot-must-fail`**은 `data/v1-dirty.csv`에 대해 `strict: "true"`로 `mailwoman/register-validate-action@main`을 실행(`continue-on-error: true`)한 뒤, 액션이 실패했는지, `v1-dirty-qa-report` HTML 및 JSON 아티팩트를 게시했는지, GitHub Step Summary를 작성했는지, 그리고 삽입된 모든 결함 유형(`nonFinite > 5`, `nullIsland = 2`, 유한 좌표만으로 구성된 `stackedPointsCount = 1`, 도로명 누락, 건물번호 누락, `headerLeaks`)을 기록했는지 검증합니다.
2. **`clean-snapshot-must-pass`**는 `data/v2-clean.csv`에 대해 `strict: "true"`로 `mailwoman/register-validate-action@main`을 실행하고, 종료 코드 `0`, 전체 26개 레코드에서 오류 0건 및 경고 0건, 업로드된 `v2-clean-qa-report` HTML 아티팩트, 그리고 채워진 GitHub Step Summary를 검증합니다.

## 라이선스

- `data/` 아래의 합성 CSV 데이터셋은 `CC0-1.0`에 따라 퍼블릭 도메인으로 헌정됩니다.
- 워크플로 파일 및 저장소 도구는 `AGPL-3.0-only OR LicenseRef-Commercial`로 이중 라이선스됩니다.

전체 약관은 [`LICENSE`](./LICENSE)를 참조하세요.
