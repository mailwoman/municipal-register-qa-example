<p align="center">
  <a href="./README.md"><img src="https://mailwoman.post/img/badges/lang-en-inactive.svg" alt="English"></a>
  <a href="./README.de.md"><img src="https://mailwoman.post/img/badges/lang-de-inactive.svg" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://mailwoman.post/img/badges/lang-es-inactive.svg" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://mailwoman.post/img/badges/lang-fr-inactive.svg" alt="Français"></a>
  <a href="./README.it.md"><img src="https://mailwoman.post/img/badges/lang-it-inactive.svg" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://mailwoman.post/img/badges/lang-pt-BR-inactive.svg" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://mailwoman.post/img/badges/lang-ar-active.svg" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hans-inactive.svg" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://mailwoman.post/img/badges/lang-zh-Hant-inactive.svg" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://mailwoman.post/img/badges/lang-ja-inactive.svg" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://mailwoman.post/img/badges/lang-ko-inactive.svg" alt="한국어"></a>
</p>

<div dir="rtl">

# مثال ضمان جودة سجل العناوين البلدي

مستودع مرجعي يوضح بوابات جودة مؤتمتة تعمل دون اتصال بالإنترنت وفق معيار ISO 19160-3 لسجلات العناوين مع [Mailwoman](https://mailwoman.post) (منصة ذكاء العناوين العاملة دون اتصال بالإنترنت) عبر [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action).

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

هذا المستودع التمثيلي (مجموعات بيانات CSV الاصطناعية ضمن `data/` وملفات سير العمل الابتدائية) مخصّص للملكية العامة بموجب `CC0-1.0`. يُرخَّص `mailwoman/register-validate-action` بموجب `Apache-2.0`، وتبقى أداة Mailwoman CLI تحت الترخيص المزدوج `AGPL-3.0-only OR LicenseRef-Commercial`.

راجع [`LICENSE`](./LICENSE) للاطلاع على الشروط الكاملة.

</div>
