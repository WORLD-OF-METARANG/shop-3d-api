# MR-README-03-WAVE3 — Full-Depth 7-Language `README.md` & Forensic Sync (`shop-3d-api`)

## English Architecture & Handoff Summary

- **Task-UID:** `MR-README-03-WAVE3`
- **Citizen-ID:** `HM-2000001` (`@hosseinqadiri`)
- **Parent Hub Issue:** [`WORLD-OF-METARANG/task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106)
- **Linked Sub-Issue:** [`WORLD-OF-METARANG/shop-3d-api#47`](https://github.com/WORLD-OF-METARANG/shop-3d-api/issues/47)
- **Target Repository:** `WORLD-OF-METARANG/shop-3d-api` (`REPO-022`)
- **Audit Baseline:** `AUDIT-v2026.12.19-R3` · Baseline Commit `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (`origin/main`)

### Deliverables

1. **Root English `README.md` (`en-US`, LTR):** Replaced the obsolete legacy `iranpsc/3drgb` README (Blade UI / PHP 8.1 / MIT) with a full-depth 8-section enterprise documentation bundle grounded in `audit-engine/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md` and `technical-analysis.json`. Includes `<!-- METARANG-7LANG-HEADER-START -->` with `https://schema.org/SoftwareSourceCode` microdata (`version="AUDIT-v2026.12.19-R3"`), 3 live `audit-engine` SVG badges, 7-language switcher, 2 `mermaid` architecture/sequence diagrams, complete `/api/v1` (69 paths / 91 ops) + web endpoint catalog, key exported symbols table, cross-repo contract parity matrix (`openapi.yaml` 36B drift, `shop-3d-web` 72 API calls & PHP 8.4 `PUT + FormData`), transparent documentation of `SEC-S3A-01..07` & `MR-S3A-01..05` without exposing literal secrets, exact PHP 8.4 / Composer / Docker commands, environment matrix, 4-gate `ci-actions@v2` governance, and all 5 Governance Vault links.
2. **Full-Depth 6-Language Translations (`docs/i18n/`):** Complete 8-section translations with zero omitted sections, tables, diagrams, or CLI blocks using the canonical MetaRang multilingual glossary:
   - `docs/i18n/README.fa.md` (`dir="rtl" lang="fa-IR"`)
   - `docs/i18n/README.ar.md` (`dir="rtl" lang="ar-SA"`)
   - `docs/i18n/README.ru.md` (`dir="ltr" lang="ru-RU"`)
   - `docs/i18n/README.zh.md` (`dir="ltr" lang="zh-CN"`)
   - `docs/i18n/README.tr.md` (`dir="ltr" lang="tr-TR"`)
   - `docs/i18n/README.ja.md` (`dir="ltr" lang="ja-JP"`)
3. **Zero Runtime Code Mutation:** Documentation-only delivery on branch `feat/mr-readme-03-wave3-7lang`; zero PHP source files, workflows, or schemas modified.

### Local Verification Commands

```bash
# 1. Verify LF line endings across all 8 documentation deliverables
! grep -rn $'\r' README.md docs/i18n/README.*.md docs/tasks/MR-README-03-WAVE3/README.md

# 2. Verify 7-language word counts and header/RTL structural parity
wc -w README.md docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md

# 3. Repository native lint & test verification (inside PHP 8.4 container or local PHP 8.4 toolchain)
vendor/bin/pint --test
php artisan test
```

---

<div dir="rtl" lang="fa-IR">

## خلاصه فنی و تحویل تسک (فارسی)

- **شناسه تسک (`Task-UID`):** `MR-README-03-WAVE3`
- **شناسه شهروندی (`Citizen-ID`):** `HM-2000001` (`@hosseinqadiri`)
- **ایشوی والد (`Parent Hub`):** [`WORLD-OF-METARANG/task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106)
- **زیرایشوی مخزن (`Sub-Issue`):** [`WORLD-OF-METARANG/shop-3d-api#47`](https://github.com/WORLD-OF-METARANG/shop-3d-api/issues/47)
- **مخزن هدف:** `WORLD-OF-METARANG/shop-3d-api` (`REPO-022`)
- **نسخه بازرسی:** `AUDIT-v2026.12.19-R3` · کامیت پایه `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (`origin/main`)

### تحویل‌دادنی‌ها

1. **بازنویسی کامل `README.md` انگلیسی (`en-US`):** جایگزینی کامل فایل قدیمی و منسوخ `iranpsc/3drgb` (Blade / PHP 8.1 / MIT) با مستندسازی ۸ بخشی و کدبنیان برگرفته از `FORENSIC_DOSSIER.md` و `technical-analysis.json` در خزانه `audit-engine`، شامل هدر استاندارد `Schema.org SoftwareSourceCode`، سه نشان زنده `audit-engine`، سوییچر ۷ زبان، ۲ نمودار `mermaid` معماری و توالی پرداخت پارسیان، جدول کامل گروه‌های اندپوینت (`/api/v1` با ۶۹ مسیر و ۹۱ عملیات) و نمادهای کلیدی، ماتریس راستی‌آزمایی قراردادها (انحراف ۳۶ بایتی `shared-contracts` و وابستگی `PUT + FormData` به PHP 8.4)، مستندسازی شفاف یافته‌های `SEC-S3A-01..07` و نقشه راه `MR-S3A-01..05` بدون افشای هیچ مقدار محرمانه، دستورات دقیق نصب و تست، جدول متغیرهای محیطی، حاکمیت ۴ دروازه‌ای `ci-actions@v2` و پیوند به هر ۵ خزانه حاکمیتی.
2. **ترجمه کامل و هم‌عمق ۶ زبان دیگر (`docs/i18n/`):** ترجمه کامل هر ۸ بخش بدون حذف هیچ جدول، نمودار یا دستور CLI با رعایت واژه‌نامه رسمی **متاورس رنگ (متارنگ)** و پوشش `RTL` کامل برای فارسی (`fa-IR`) و عربی (`ar-SA`) و `LTR` برای روسی (`ru-RU`)، چینی (`zh-CN`)، ترکی (`tr-TR`) و ژاپنی (`ja-JP`).
3. **انطباق کامل با خط‌مشی بدون تغییر کد اجرایی:** این تحویل صرفاً مستندسازی روی شاخه `feat/mr-readme-03-wave3-7lang` بوده و هیچ فایل PHP یا ورک‌فلو تغییر داده نشده است.

### دستورات اعتبارسنجی محلی

```bash
# ۱. بررسی نبود کاراکتر CRLF در هر ۸ فایل مستندسازی
! grep -rn $'\r' README.md docs/i18n/README.*.md docs/tasks/MR-README-03-WAVE3/README.md

# ۲. بررسی شمارش کلمات ۷ زبان و تراز ساختاری
wc -w README.md docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md

# ۳. بررسی سبک کد و اجرای آزمون‌های PHPUnit (در محیط PHP 8.4 یا کانتینر Docker)
vendor/bin/pint --test
php artisan test
```

</div>
