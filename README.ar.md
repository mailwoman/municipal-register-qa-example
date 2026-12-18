<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-1d40bc?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

<div dir="rtl">

# مثال ضمان جودة سجل العناوين البلدي

مستودع مرجعي يوضح بوابات جودة مؤتمتة تعمل دون اتصال بالإنترنت وفق معيار ISO 19160-3 لسجلات العناوين باستخدام [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

## لقطات سجل العناوين الاصطناعية

تنتمي جميع العناوين في `data/` إلى بلدية خيالية (`Riverbend, MN 55901`) ولا تحتوي على أي سجلات حقيقية لسكان أو قطع أراضٍ.

- **`data/v1-dirty.csv`** — تصدير بلدي غير منقّح يحتوي على عيوب جودة مزروعة عمداً:
  - 6 صفوف بإحداثيات مفقودة أو غير رقمية (من `MUNI-0101` إلى `MUNI-0106`)، إضافةً إلى صف رأس مكرر في منتصف الملف قيم `lat`/`lon` فيه غير رقمية (`nonFinite = 7`، أكبر من 5)، مما يؤكد أن الإحداثيات المفقودة لا تُجمَّع أبداً عن طريق الخطأ كعنقود إحداثيات مكدسة.
  - صفّان عند النقطة `(0, 0)` (جزيرة الصفر، `MUNI-0201` و`MUNI-0202`).
  - 6 عناوين مميزة مكدسة على إحداثي واحد مطابق لمركز مبنى البلدية (`44.97780, -93.26500`، من `MUNI-0301` إلى `MUNI-0306`)، مما ينتج عنه `stackedPointsCount = 1` و`stackedRecordsTotal = 6`.
  - صف واحد يفتقد `street_name` (`MUNI-0401`) وصف واحد يفتقد `house_number` (`MUNI-0402`).
  - صف رأس CSV مكرر مدمج في منتصف الملف (`source_record_id,house_number,street_name,...`)، مما يفعّل `headerLeaks`.
- **`data/v2-clean.csv`** — لقطة منقّحة من 26 صفاً تعالج كل عيب في `v1-dirty.csv` بإحداثيات صالحة ومميزة، وحقول مكتملة لاسم الشارع ورقم المبنى، ودون أي صفوف رؤوس متسربة.

## سير عمل التحقق في CI

يشغّل [`.github/workflows/register-qa.yml`](./.github/workflows/register-qa.yml) مهمتين عند كل push وطلب سحب:

1. **`dirty-snapshot-must-fail`** يشغّل `mailwoman/register-validate-action@main` مع `strict: "true"` على `data/v1-dirty.csv` (`continue-on-error: true`)، ثم يتحقق من فشل الإجراء، ونشر مخرجات HTML وJSON باسم `v1-dirty-qa-report`، وكتابة GitHub Step Summary، وتسجيل كل فئة من العيوب المزروعة (`nonFinite > 5`، و`nullIsland = 2`، و`stackedPointsCount = 1` بإحداثيات منتهية فقط، والشارع المفقود، ورقم المبنى المفقود، و`headerLeaks`).
2. **`clean-snapshot-must-pass`** يشغّل `mailwoman/register-validate-action@main` مع `strict: "true"` على `data/v2-clean.csv`، ويتحقق من رمز الخروج `0`، وصفر أخطاء وصفر تحذيرات عبر جميع السجلات الـ 26، ورفع مخرج HTML باسم `v2-clean-qa-report`، وامتلاء GitHub Step Summary.

## الترخيص

- مجموعات بيانات CSV الاصطناعية ضمن `data/` مخصصة للملكية العامة بموجب `CC0-1.0`.
- ملفات سير العمل وأدوات المستودع مرخصة ترخيصاً مزدوجاً بموجب `AGPL-3.0-only OR LicenseRef-Commercial`.

راجع [`LICENSE`](./LICENSE) للاطلاع على الشروط الكاملة.

</div>
