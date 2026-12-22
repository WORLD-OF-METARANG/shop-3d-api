<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | f92900821b98 -->
<div dir="rtl" lang="fa-IR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / shop-3d-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/shop-3d-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, MySQL 8, Redis 7, OpenAPI 3.1" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="fa-IR" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**زبان‌های رسمی (۷/۷):** [English](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ja.md)
> **نقش معماری (`backend-distributed` · `REPO-022`):** بک‌اند رسمی فروشگاه دارایی‌های دیجیتال سه‌بعدی **متاورس رنگ (متارنگ)** (`model3d.ir` / 3D RGB) بر پایه `Laravel 13.46` و `PHP 8.4-FPM` که جستجوی کاتالوگ، آپلود تکه‌ای فایل‌های سه‌بعدی (`.glb`، `.gltf`، `.fbx`، `.bin`)، تسویه پرداخت درگاه SOAP پارسیان، پورتال سفارش‌ها و تیکت‌های شهروندان و پل دارایی‌های دنیای سه‌بعدی را در **۶۹ مسیر و ۹۱ عملیات OpenAPI 3.1.0** برای `shop-3d-web` و `world-3d-client` فراهم می‌کند.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / shop-3d-api` (`REPO-022`)

بک‌اند رسمی و بدون‌سر (`Headless API`) فروشگاه دارایی‌های دیجیتال سه‌بعدی برای منظومه متن‌باز ۴۰ مخزنی **متاورس رنگ (متارنگ)** (`GNU AGPL-3.0-only`)، توسعه‌یافته بر پایه **Laravel 13.46**، **PHP 8.4-FPM + Nginx**، **Laravel Sanctum 4.3**، **MySQL 8.0**، **Redis 7.4**، **Pion Chunk Upload** و **درگاه پرداخت SOAP پارسیان**.

> **اعلان اصالت مستندسازی:** این سند استاندارد جایگزین فایل `README.md` قدیمی و منسوخ `iranpsc/3drgb` شده است (که به‌اشتباه به رابط کاربری Blade/Livewire، نسخه PHP 8.1 و مجوز MIT اشاره می‌کرد). تمام واقعیت‌های معماری، فهرست نمادها، اندازه‌گیری‌های انحراف قرارداد و یافته‌های ممیزی امنیتی زیر مستقیماً روی کامیت پایه `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (`origin/main`) در چارچوب `AUDIT-v2026.12.19-R3` راستی‌آزمایی شده‌اند.

---

## ۱. نقش معماری و طبقه‌بندی حاکمیتی چهاربعدی (4D Taxonomy)

مخزن **`WORLD-OF-METARANG/shop-3d-api`** (`REPO-022`) به‌عنوان بک‌اند تجارت الکترونیک، ذخیره‌سازی باینری‌های سه‌بعدی و تحویل سفارش فروشگاه دارایی‌های سه‌بعدی متارنگ (`model3d.ir` / `api.model3d.ir`) عمل می‌کند. لایه نمایش ویترین فروشگاه به مخزن `WORLD-OF-METARANG/shop-3d-web` (`Next.js 16`) منتقل شده و `shop-3d-api` مسئولیت سطح REST `/api/v1`، مستندات Swagger/OpenAPI (`/` و `/docs/openapi.yaml`)، جریان بازگشتی OAuth سامانه **احراز هویت یکپارچه تونل زمان (SSO)** (`/auth/*`)، دانلودهای باینری امضاشده (`/download/{file}`) و کال‌بک درگاه پرداخت SOAP پارسیان (`/callback`) را بر عهده دارد.

| بُعد حاکمیتی | مقدار تأییدشده از کد منبع (Ground-Truth) | مرجع استاندارد شواهد |
| :--- | :--- | :--- |
| **شناسه و نام مخزن** | `REPO-022` · `WORLD-OF-METARANG/shop-3d-api` (`world-of-metarang/shop-3d-api`، نام پکیج کامپوزر `laravel/laravel`) | `audit-engine/catalog/index-40-repos.json` |
| **بُعد ۱ — شاخه علمی** | `backend-distributed` (معماری بک‌اند و سیستم‌های توزیع‌شده) | `audit-engine/catalog/index-40-repos.json` |
| **بُعد ۲ — صفحه اجرا (Plane)** | `Backend-Go-Laravel` (`laravel13-php84-3d-marketplace-api`) | `audit-engine/catalog/index-40-repos.json` |
| **بُعد ۳ — سطح بحرانیت (Tier)** | `Tier-2-Core-Domain` | `audit-engine/catalog/index-40-repos.json` |
| **بُعد ۴ — نسخه بازرسی و آمادگی** | `AUDIT-v2026.12.19-R3` · امتیاز آمادگی **`89%`** | خزانه کالبدشکافی `audit-engine` |
| **هش کامیت پایه (`origin/main`)** | `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (نسخه `v1.0.63` · `Laravel 13.46.0`) | `git rev-parse origin/main` |
| **ابعاد کدبیس** | **`330`** فایل ثبت‌شده · **`15,791`** خط کد عملیاتی غیرآزمونی (`22,713` خط کل کد) در **`234`** ماژول | اسکن مستقیم AST و git |
| **نمادهای نمایه‌شده و سطح API** | **`653`** نماد AST صادرشده/نمایه‌شده · **`69`** مسیر OpenAPI 3.1.0 / **`91`** عملیات | `code-graph/snapshots/repos/shop-3d-api.symbols.json` |
| **مجموعه آزمون خودکار** | **`49`** فایل آزمون PHPUnit 12 · **`290`** مورد آزمون (`6,922` خط کد آزمون؛ هشدار پوشش `TEST-S3A-01` مطالعه شود) | ممیزی مستقیم مجموعه آزمون |
| **مجوز و مالکیت کد** | `GNU AGPL-3.0-only` · مالک سراسری `@hosseinqadiri` (فایل `composer.json` همچنان `MIT` ذکر کرده که در `DEBT-S3A-01` پیگیری می‌شود) | `LICENSE` و `.github/CODEOWNERS` |
| **همتایان قفل اتمی (`Atomic-Lock Peers`)** | `shop-3d-web`، `sso-core`، `shared-contracts`، `world-3d-client`، `ci-actions` | شبکه وابستگی بین‌مخزنی |
| **دامنه‌های مصرف‌شده منظومه** | `model3d.ir`، `api.model3d.ir`، `accounts.irpsc.com`، `pec.shaparak.ir` | `technical-analysis.json` |
| **گروه کاری بله (`Bale`)** | `repo:shop-3d-api` (`team_chat_id: 5336516852`) | `github-bale-router/kv-seed.json` |

---

## ۲. معماری بین‌مخزنی و جریان‌های اجرایی

مخزن `shop-3d-api` در نقطه تلاقی ویترین `Next.js` (`shop-3d-web`)، مصرف‌کنندگان زمان‌اجرای دنیای سه‌بعدی (`world-3d-client`)، **احراز هویت یکپارچه تونل زمان (SSO)** (`sso-core` روی `accounts.irpsc.com`)، فضای ذخیره‌سازی فایل‌های محلی/عمومی و درگاه پرداخت اینترنتی پارسیان (`pec.shaparak.ir`) قرار دارد.

### ۲.۱ توپولوژی بین‌مخزنی و گراف شعاع انفجار

```mermaid
flowchart LR
    subgraph Consumers["کلاینت‌های ویترین و دنیای سه‌بعدی"]
        WEB["shop-3d-web (Next.js 16)<br/>72 فراخوانی API (4 درخواست خام PUT+FormData)"]
        W3D["world-3d-client / مصرف‌کنندگان بیرونی<br/>/api/v1/user/assets/* · /build-package"]
    end

    subgraph ShopAPI["shop-3d-api (Laravel 13 · PHP 8.4 · REPO-022)"]
        ROUTES["routes/api.php (/api/v1)<br/>69 مسیر · 91 عملیات (بدون Throttle)"]
        CHK["CheckoutService (بدون DB::transaction)<br/>درگاه SOAP پارسیان · بدون ریل PSC/PSD"]
        UPL["FileUploadController + SecureFile<br/>SubmitOrderService + DownloadFileJob"]
        DL["File::getUrlAttribute()<br/>لینک‌های دانلود امضاشده دائمی (/download/{file})"]
    end

    subgraph Upstream["احراز هویت، ذخیره‌سازی و درگاه"]
        SSO["sso-core (OAuth + /api/user)"]
        MYSQL["MySQL 8.0 + Redis 7.4"]
        DISK["دیسک محلی + /storage عمومی<br/>(اجرای *.php در Nginx مسدود نیست!)"]
        PARS["درگاه پارسیان (pec.shaparak.ir)"]
        SC["shared-contracts<br/>openapi/shop-3d-api (انحراف 36B)"]
    end

    WEB --> ROUTES
    W3D --> ROUTES
    ROUTES --> CHK & UPL & DL
    ROUTES --> SSO
    CHK --> PARS
    CHK & UPL --> MYSQL
    UPL --> DISK
    SC -. "basicAuth در برابر assetBearerAuth" .-> ROUTES
```

### ۲.۲ توالی اجرای عملیاتی (تسویه درگاه SOAP پارسیان و تحویل دارایی سه‌بعدی)

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as شهروند خریدار (shop-3d-web)
    participant API as shop-3d-api (Laravel 13)
    participant DB as MySQL 8.0
    participant Parsian as درگاه SOAP پارسیان (pec.shaparak.ir)

    Buyer->>API: POST /api/v1/checkout/payment (auth:sanctum)
    API->>DB: ایجاد Order (status=-1) + Transaction (بدون قفل تراکنش)
    API->>Parsian: SalePaymentRequest (SOAP)
    Parsian-->>API: توکن پرداخت (Payment Token)
    API-->>Buyer: هدایت به درگاه پرداخت پارسیان
    Parsian->>API: POST /callback (پارامترهای تأییدنشده) -> 302 FRONTEND_URL/verify
    Buyer->>API: GET /api/v1/checkout/verify?Token=...&status=...
    API->>Parsian: ConfirmPayment (SOAP)
    Note over API,DB: بحرانی SEC-S3A-01: در شکست تأیید، مقدار status ارسالی کاربر (مثل 0) در Order/Transaction ذخیره می‌شود!
    API->>DB: به‌روزرسانی Order و Transaction + ثبت product_user (بدون lockForUpdate)
    API-->>Buyer: خروجی JSON سفارش + لینک‌های امضاشده دائمی (/download/{file})
```

---

## ۳. کالبدشکافی کدبیس، گروه‌های اندپوینت و نمادهای صادرشده

تمام `234` ماژول عملیاتی و پیکربندی روی کامیت پایه `8e83d14a7d6f` با AST نمایه‌سازی شده‌اند (`653` نماد صادرشده). وابستگی‌های زمان اجرا شامل `laravel/framework ^13.0`، `laravel/sanctum ^4.0`، `pion/laravel-chunk-upload ^1.6`، `maatwebsite/excel ^3.1`، `predis/predis ^3.7.1`، `sentry/sentry-laravel ^4.27`، `spatie/laravel-sitemap ^8.0`، `guzzlehttp/guzzle ^7.15.2` و `spatie/laravel-permission ^6.25` (نصب‌شده اما بلااستفاده) است.

### ۳.۱ جدول کامل گروه‌های اندپوینت (`routes/api.php` — ۶۹ مسیر / ۹۱ عملیات + `routes/web.php`)

| گروه اندپوینت | پیشوند مسیر و میان‌افزار احراز هویت | مسیرها و عملیات شاخص | کنترلرهای اصلی |
| :--- | :--- | :--- | :--- |
| **کاتالوگ ویترین و کشف دارایی** | `/api/v1` (عمومی با نشست اختیاری Sanctum) | `GET /products`، `GET /products/store-filters`، `GET /products/{sku}`، `GET /products/{sku}/reviews`، `GET /categories`، `GET /categories/popular`، `GET /categories/top-level`، `GET /categories/{slug}`، `GET /tags/{slug}/products`، `GET /avatars`، `GET /avatars/{avatar}`، `GET /avatars/{avatar}/download`، `GET /build-package` | `ProductController`، `CategoryController`، `TagController`، `AvatarController`، `BuildPackageController` |
| **احراز هویت نشست و دیدگاه‌ها** | `/api/v1` (`auth:sanctum`) | `GET /user`، `POST /logout`، `POST /products/{sku}/reviews`، `PUT /reviews/{review}`، `POST /reviews/{review}/replies`، `PUT /review-replies/{reply}` | `AuthController`، `ProductController` |
| **سبد خرید، تسویه و درگاه پارسیان** | `/api/v1` (سبد عمومی + پرداخت `auth:sanctum` + `verify` عمومی) | `GET/POST/PUT/DELETE /cart/{product?}`، `GET /checkout`، `POST /checkout/account`، `POST /checkout/payment`، `POST /orders/{order}/pay`، `GET /checkout/verify` | `CartController`، `CheckoutController` |
| **پورتال کاربری شهروندان** | `/api/v1/user` (`auth:sanctum`, `verified`) | `GET /dashboard`، `GET /profile`، `PUT /profile`، `GET /orders`، `GET /orders/{order}`، `GET /avatars`، `POST /avatars` | `UserDashboardController`، `UserProfileController`، `UserOrderController`، `UserAvatarController` |
| **تیکت‌های پشتیبانی** | `/api/v1/tickets` (`auth:sanctum`, `verified`) | `GET/POST /`، `GET/PUT/DELETE /{ticket}`، `POST /{ticket}/responses`، `GET /{ticket}/attachment`، `GET /{ticket}/responses/{response}/attachment` | `TicketController` |
| **سفارش اختصاصی و تماس عمومی** | `/api/v1` (عمومی و بدون محدودکننده نرخ) | `POST /contact-us`، `POST /submit-order` (دریافت پیوست سفارش سه‌بعدی اختصاصی — بنگرید به `SEC-S3A-03`) | `ContactController`، `SubmitOrderController` |
| **صفحه مدیریت (Admin Plane)** | `/api/v1/admin` (`auth:sanctum`, `verified`, `admin`) | `GET /dashboard`، عملیات CRUD `/products` + `form-data`، `import`، `upload`، `temp-uploads/discard`، `DELETE /products/{product}/{images,files}/{id}`، CRUD `/categories` + `form-data`، `/tags`، `/attributes`، مدیریت `/reviews` و پاسخ‌ها، `GET /users`، `GET /orders/{order?}`، `GET /contact-messages` | `AdminDashboardController`، `AdminProductController`، `AdminCategoryController`، `AdminTagController`، `AdminAttributeController`، `AdminReviewController`، `AdminUserController`، `AdminSubmitOrderController`، `AdminContactMessageController` |
| **پل دارایی‌های دنیای سه‌بعدی** | `/api/v1/user/assets` (`AuthenticateWithOnceBasic`) | `GET /categories`، `GET /categories/{category}`، `GET /products/{product}` (بنگرید به `SEC-S3A-04`)، `GET /search`، `GET /avatars`، `GET /avatars/{avatar}` | `UserAssetController` |
| **مسیرهای وب بک‌اند و دانلود امضاشده** | `/` (`routes/web.php`) | `GET /` (Swagger UI)، `GET /docs/openapi.yaml`، `GET /auth/{register,redirect,callback}`، `POST /logout`، `GET /download/{file}` (`signed`)، `POST /upload` (`auth`)، `POST /callback` (ارسال‌کننده بازگشت POST پارسیان) | `ApiDocumentationController`، `LoginController`، `RegisterController`، `FileUploadController` |

### ۳.۲ ماژول‌های کلیدی و جدول نمادهای صادرشده

| مسیر ماژول | خطوط کد | لایه | نمادهای کلیدی صادرشده | مسئولیت معماری |
| :--- | :---: | :--- | :--- | :--- |
| `openapi.yaml` | 1,822 | قرارداد | OpenAPI `3.1.0` (`69` مسیر / `91` عملیات) | اسکیمای رسمی محلی عرضه‌شده در `/docs/openapi.yaml` با طرح امنیتی `assetBearerAuth` روی `/user/assets/*`. |
| `app/Models/Product.php` | 329 | مدل | `Product`، `setDelevileryTimeAttribute`، `setSlugAttribute`، `getIsFreeAttribute`، `getUrlAttribute`، `toSitemapTag`، `scopeCreatedByAdmin`، `category`، `images`، `files` | موجودیت مرکزی دارایی سه‌بعدی شامل قیمت‌گذاری، محاسبه رایگان‌بودن، نقشه سایت و روابط تصویر/فایل. |
| `app/Services/CheckoutService.php` | 278 | سرویس | `CheckoutService`، `state`، `accountRedirect`، `initiatePayment`، `verify`، `initiateOrderRepayment` | هماهنگ‌سازی ایجاد سفارش، شروع پرداخت SOAP پارسیان، تأیید پرداخت و ثبت مالکیت `product_user` (`SEC-S3A-01`، `SEC-S3A-06`). |
| `app/Services/AdminProductService.php` | 268 | سرویس | `AdminProductService`، `paginate`، `find`، `nextSku`، `formData`، `store`، `update`، `delete`، `removeImage`، `removeFile`، `import`، `discardTempUpload` | چرخه حیات کاتالوگ مدیریت، درون‌ریزی اکسل، نهایی‌سازی آپلودهای تکه‌ای موقت و پاک‌سازی رسانه. |
| `app/Http/Controllers/Api/V1/UserAssetController.php` | 255 | کنترلر | `UserAssetController`، `getCategories`، `getCategoryProducts`، `getProduct`، `search`، `getAvatars`، `getAvatar` | پل برنامه‌نویسی کاتالوگ و دانلود دارایی سه‌بعدی برای `world-3d-client` (`SEC-S3A-04`). |
| `app/Imports/ProductImport.php` | 225 | درون‌ریزی | `ProductImport`، `array`، `chunkSize` | درون‌ریز دسته‌ای اکسل (Maatwebsite) با ارسال صف دانلود دارایی‌های راه‌دور (`DownloadFileJob`). |
| `app/Services/ProductService.php` | 212 | سرویس | `ProductService`، `list`، `latestProducts`، `findBySku`، `similarProducts`، `paginateForCategory`، `paginateForTag` | فهرست‌سازی محصولات ویترین، فیلترگذاری، صفحه‌بندی دسته/برچسب و محصولات مشابه (`SEC-S3A-07`، `PERF-S3A-01`). |
| `app/Http/Controllers/Api/V1/ProductController.php` | 168 | کنترلر | `ProductController`، `index`، `show`، `reviews`، `storeReview`، `updateReview`، `storeReviewReply`، `updateReviewReply`، `storeFilters` | پرس‌وجوهای عمومی کاتالوگ و جریان ثبت/ویرایش دیدگاه‌ها و پاسخ‌های احرازشده. |
| `app/Models/Category.php` | 160 | مدل | `Category`، `getUrlAttribute`، `getBreadcrumbAttribute`، `toSitemapTag`، `parent`، `children`، `products`، `image` | سلسله‌مراتب دسته‌بندی دارایی‌های سه‌بعدی و محاسبه مسیر راهنما (`Breadcrumb`). |
| `app/Models/User.php` | 156 | مدل | `User`، `role`، `hasRole`، `orders`، `transactions`، `products`، `hasPurchased`، `tickets`، `hasReviewed` | مدل هویت شهروند حاوی توکن‌های Sanctum، فیلد متنی نقش و روابط خرید (`SEC-S3A-07`). |
| `app/Services/CartService.php` | 151 | سرویس | `CartService`، `items`، `snapshot`، `add`، `update`، `remove`، `clear` | مدیریت وضعیت سبد خرید نشست/کاربر و محاسبه جمع جزء. |
| `app/Http/Controllers/FileUploadController.php` | 148 | کنترلر | `FileUploadController`، `upload` | مدیریت آپلود تکه‌ای Pion برای آرشیوها و مدل‌های حجیم سه‌بعدی (`SEC-S3A-06`). |
| `app/Http/Controllers/Api/V1/AdminProductController.php` | 144 | کنترلر | `AdminProductController`، `index`، `formData`، `store`، `show`، `update`، `destroy`، `import`، `destroyImage`، `destroyFile`، `upload`، `discardTempUpload` | اندپوینت‌های REST مدیریت محصولات و دریافت فایل‌های تکه‌ای. |
| `app/Rules/SecureFile.php` | 136 | اعتبارسنجی | `SecureFile`، `validate` | اعتبارسنج آپلود فایل با بررسی صرفاً پسوندی برای `.glb`/`.gltf`/`.fbx`/`.bin` و رد کردن اسکن محتوا برای فایل‌های `>=10MB` (`SEC-S3A-06`). |
| `app/Services/TicketService.php` | 126 | سرویس | `TicketService`، `paginateForUser`، `store`، `show`، `update`، `delete`، `respond`، `downloadAttachment`، `downloadResponseAttachment` | مدیریت تیکت‌های پشتیبانی شهروندان، پاسخ پشتیبان و ارسال امن پیوست‌های خصوصی. |
| `app/Http/Controllers/Auth/LoginController.php` | 120 | کنترلر | `LoginController`، `redirect`، `callback`، `logout` | جریان احراز هویت OAuth سامانه **احراز هویت یکپارچه تونل زمان (SSO)** متصل به `accounts.irpsc.com`. |
| `app/Parsian/{Parsian,Request,RequestResponse}.php` | 309 | درگاه پرداخت | `Parsian`، `Request::send`، `RequestResponse::{success,token,url,redirect}` | کلاینت SOAP بومی پوشاننده متدهای `SalePaymentRequest` و `ConfirmPayment` درگاه پارسیان. |
| `app/Models/{Order,File}.php` و `app/Policies/ProductPolicy.php` | +210 | مجوز / دامنه | `Order::isPaid`، `File::getUrlAttribute`، `ProductPolicy::download` | تشخیص سفارش پرداخت‌شده، صدور لینک امضاشده دائمی و سیاست مجوز دانلود (`SEC-S3A-01`، `SEC-S3A-02`، `SEC-S3A-05`). |
| `app/Jobs/DownloadFileJob.php` | +60 | کار صف | `DownloadFileJob`، `handle` | دانلودکننده پس‌زمینه URL جهت ذخیره تصاویر و فایل‌های GLB از راه دور (آسیب‌پذیری SSRF در `SEC-S3A-05`). |

---

## ۴. قراردادها، یافته‌های ممیزی امنیتی و نقشه راه اصلاح

### ۴.۱ ماتریس راستی‌آزمایی قراردادهای بین‌مخزنی

| حوزه قرارداد / یکپارچه‌سازی | وضعیت تأییدشده از کد منبع (`8e83d14a7d6f`) | وضعیت هم‌ترازی / ریسک |
| :--- | :--- | :---: |
| **`openapi.yaml` در برابر `shared-contracts`** | فایل محلی `openapi.yaml` (`OpenAPI 3.1.0` با `69` مسیر و `91` عملیات) از `assetBearerAuth` روی `/user/assets/*` استفاده می‌کند، اما `shared-contracts/openapi/shop-3d-api/openapi.yaml` همچنان `basicAuth` منسوخ با فراداده متناقض bearer/JWT دارد (**انحراف ۳۶ بایتی در ۸ قطعه**). | **انحراف (`MR-S3A-04`)** |
| **هم‌ترازی با `shop-3d-web` (`Next.js 16`)** | تمامی **۷۲** فراخوانی API در `shop-3d-web/lib/*` با `routes/api.php` منطبق‌اند. **خطر انتقال‌پذیری:** `shop-3d-web` روی ۴ اندپوینت (محصولات و دسته‌های مدیریت، پروفایل کاربر، تیکت‌ها) درخواست خام `PUT` با `multipart/form-data` ارسال می‌کند که نیازمند تابع `request_parse_body()` در **PHP 8.4** است، هرچند `composer.json` نسخه `php: ^8.3` را مجاز دانسته است. | **نیازمند PHP 8.4** |
| **ریل پرداخت (درگاه پارسیان در برابر PSC/PSD)** | در حال حاضر صرفاً ریل ریالی **SOAP پارسیان** (`pec.shaparak.ir`) فعال است و **۰ ریل کیف‌پول PSC/PSD** پیاده‌سازی شده است. `CheckoutService` فاقد `DB::transaction()` و `lockForUpdate()` است، اندپوینت `GET /checkout/verify` با اثر جانبی تغییر وضعیت دارد، هنگام شکست SOAP مقدار `status` کاربر را می‌نویسد و در `config/payment-gateway.php:4` مقدار پیش‌فرض هاردکدشده شناسه پذیرنده دارد. | **بحرانی (`MR-S3A-01`، `MR-S3A-05`)** |
| **کنترل‌های آپلود و دانلود دارایی سه‌بعدی** | مسیر `POST /api/v1/submit-order` فایل‌های دلخواه بدون احراز هویت را روی دیسک عمومی ذخیره می‌کند در حالی‌که `docker/nginx/default.conf` اجرای `*.php` زیر `/storage/` را مسدود نکرده است؛ `ProductPolicy::download()` شرط `where('status', 0)` را ندارد؛ `UserAssetController::getProduct()` مالکیت را بررسی نمی‌کند و `File::getUrlAttribute()` لینک امضاشده دائمی صادر می‌کند. | **بحرانی (`MR-S3A-01`، `MR-S3A-02`)** |
| **RBAC، CORS و محدودسازی نرخ (`Throttle`)** | بسته `spatie/laravel-permission 6.25` نصب شده ولی مطلقاً استفاده نمی‌شود (به‌جای آن فیلد متنی `User::$role` به‌کار رفته)؛ `RateLimiter::for('api')` کد مرده است (`0` مسیر محدودشده)؛ `config/cors.php` دامنه‌های `localhost`/توسعه را با `supports_credentials: true` هاردکد کرده؛ `trustProxies('*')` فعال است و `User::$hidden` توکن‌های متنی `access_token`/`refresh_token` را پنهان نمی‌کند. | **سخت‌سازی (`MR-S3A-03`)** |

### ۴.۲ یافته‌های کالبدشکافی امنیتی، آزمون و کارایی (`AUDIT-v2026.12.19-R3`)

تمامی آسیب‌پذیری‌های موجود روی `origin/main` به‌صورت شفاف به‌عنوان بسته‌های کاری قابل پیگیری در `task-hub` ثبت شده‌اند (در موج‌های مستندسازی هیچ کد اجرایی دستکاری نمی‌شود و هیچ کلید یا شناسه پذیرنده واقعی افشا نمی‌گردد):

| شناسه یافته | شدت | موقعیت در کد منبع | مشاهده کالبدشکافی تأییدشده |
| :--- | :---: | :--- | :--- |
| **`SEC-S3A-01`** | **CRITICAL** | `app/Services/CheckoutService.php:135, 157-164`؛ `app/Models/Order.php:104-107` | دور زدن پرداخت با هزینه صفر: هنگام شکست تأیید SOAP پارسیان، `CheckoutService::verify()` پارامتر کوئری تحت کنترل کلاینت (`status` مانند `status=0`) را در `transactions.status` و `orders.status` ثبت می‌کند و سفارش پرداخت‌نشده را پرداخت‌شده (`Order::isPaid() === true`) علامت می‌زند. |
| **`SEC-S3A-02`** | **CRITICAL** | `app/Policies/ProductPolicy.php:39-44`؛ `app/Http/Resources/ProductResource.php:15, 67` | دور زدن مجوز دانلود با هزینه صفر: `ProductPolicy::download()` وجود سفارش کاربر را بدون فیلتر `where('status', 0)` بررسی می‌کند، بنابراین ایجاد یک سفارش تسویه‌نشده فوراً لینک‌های امضاشده دائمی دانلود را در `GET /api/v1/products/{sku}` باز می‌کند. |
| **`SEC-S3A-03`** | **CRITICAL** | `app/Http/Requests/Api/StoreSubmitOrderRequest.php:44`؛ `app/Services/SubmitOrderService.php:24`؛ `docker/nginx/default.conf:23-34` | آپلود فایل دلخواه بدون احراز هویت در ریشه وب عمومی (RCE / Stored XSS): مسیر `POST /api/v1/submit-order` فاقد اعتبارسنجی MIME/پسوند است و فایل‌ها را روی دیسک `public` (`/storage/attachments/`) ذخیره می‌کند، در حالی‌که Nginx فایل‌های `*.php` را زیر `/var/www/html/public` بدون مسدودسازی `/storage/` اجرا می‌کند. |
| **`SEC-S3A-04`** | **CRITICAL** | `app/Http/Controllers/Api/V1/UserAssetController.php:100-121` | آسیب‌پذیری IDOR افشای دارایی‌های پولی سه‌بعدی: مسیر `GET /api/v1/user/assets/products/{product}` لینک‌های امضاشده دائمی `$file->url` هر محصول را بدون بررسی مالکیت کاربر برمی‌گرداند. |
| **`SEC-S3A-05`** | **HIGH** | `app/Http/Requests/Api/StoreAvatarRequest.php:21-22`؛ `app/Jobs/DownloadFileJob.php:37-38`؛ `app/Models/File.php:48-51`؛ `app/Http/Controllers/Api/V1/{AvatarController,BuildPackageController}.php` | آسیب‌پذیری SSRF از طریق `file_get_contents($this->url)` محافظت‌نشده در `DownloadFileJob` با نوشتن خروجی در `public/avatars/*.png` و `products/*.glb`؛ لینک‌های امضاشده بدون انقضا (`URL::signedRoute`)؛ افشای دارایی‌های منتشرنشده/پولی در `AvatarController::download()` و `BuildPackageController` بدون احراز هویت. |
| **`SEC-S3A-06`** | **HIGH** | `app/Services/CheckoutService.php:84-232`؛ `config/payment-gateway.php:4`؛ `routes/web.php:42-44`؛ `app/Rules/SecureFile.php:79-104`؛ `app/Services/AdminProductService.php:209,245-266` | نبود `DB::transaction`/`lockForUpdate` (شرایط مسابقه تحویل تکراری)، مسیر `GET /checkout/verify` تغییر‌دهنده وضعیت بدون احراز هویت، شناسه پذیرنده پارسیان هاردکدشده در `config/payment-gateway.php:4`، اندپوینت بلااستفاده `POST /upload` با سقف ۱۰۰ مگابایت برای کاربران غیرمدیر، بررسی صرفاً پسوندی فایل‌های سه‌بعدی و رد شدن اسکن محتوا برای فایل‌های `>=10MB` در `SecureFile`، و ایجاد پوشه آپلود با مجوز `0777`. |
| **`SEC-S3A-07`** | **MEDIUM** | `app/Providers/AppServiceProvider.php:31-33`؛ `app/Support/IntendedUrl.php:17`؛ `app/Services/ProductService.php:170-174`؛ `config/cors.php:22-43`؛ `bootstrap/app.php:20-27`؛ `app/Models/User.php:23-46`؛ `.github/workflows/metarang-core.yml:37` | محدودکننده نرخ مرده (`0` مسیر محدودشده)؛ دور زدن پیشوند Open Redirect با `str_starts_with`؛ شرط `orWhere` گروه‌بندی‌نشده در `ProductService` با نشت پیش‌نویس محصولات و آواتارهای خصوصی؛ دامنه‌های CORS توسعه با `credentials: true` و `trustProxies('*')`؛ نبود توکن‌های متنی OAuth در `User::$hidden`؛ تولید موقت `APP_KEY` در `docker/entrypoint.sh`؛ نبود وابستگی `security-gate` در `ai-spec-gate`. |
| **`TEST-S3A-01`** | **HIGH** | `coverage.xml` (۲۷۰ کیلوبایت ثبت‌شده در مخزن)؛ `tests/Feature/CheckoutTest.php`؛ `tests/Unit/Services/CheckoutServiceTest.php` | نمایش ظاهری پوشش آزمون: فایل `coverage.xml` پوشش `100%` (`2,935/2,935`) را به‌دلیل Mock کردن سرویس‌ها گزارش می‌دهد اما هر ۴ آسیب‌پذیری CRITICAL را از دست داده است؛ پکیج `spatie/laravel-permission 6.25` بلااستفاده مانده است. |
| **`PERF-S3A-01`** | **HIGH** | `ProductController`، `CategoryController`، `ProductService`، `AvatarService`، `ReviewService`، `AuthenticateWithOnceBasic`، `app/Parsian/*` | امکان DoS با صفحه‌بندی بی‌سقف `take`/`per_page`، کوئری تمام‌جدولی `ORDER BY RAND()`، نبود ایندکس/قید یکتا روی `transactions.token` و `product_user(product_id, user_id)`، اجرای `User::count()` کامل در هر صفحه دیدگاه و نبود Timeout برای کلاینت‌های HTTP SSO و SOAP پارسیان. |
| **`DEBT-S3A-01`** | **MEDIUM** | `composer.json:8` در برابر `Dockerfile:6`؛ `README.md`؛ `AGENTS.md`؛ `metarang.dna.json` | ناسازگاری PHP `^8.3` در برابر `8.4` برای `PUT + FormData`، منسوخ بودن `README` قدیمی (در این موج برطرف شد)، نبود `AGENTS.md` و `metarang.dna.json` و وابستگی `Dockerfile` به آینه Runflare. |

### ۴.۳ نقشه راه اولویت‌بندی‌شده اصلاح در `task-hub` (اپیک `MR-ALN-06-MARKET`)

| اولویت | شناسه تسک (`Task-UID`) | مخزن‌های هدف | معیارهای پذیرش کلیدی | دستور اعتبارسنجی |
| :---: | :--- | :--- | :--- | :--- |
| **P0** | `MR-S3A-01-PAYMENT-AND-DOWNLOAD-HOTFIX` | `shop-3d-api` | عدم اعتماد به `status` کلاینت در `CheckoutService::verify()`؛ پوشش `DB::transaction()` و `lockForUpdate()`؛ انتقال تأیید به `POST` احرازشده/امضاشده؛ الزام `status=0` در `ProductPolicy::download()`؛ اعمال کنترل مالکیت در `UserAssetController::getProduct()`؛ مهاجرت به `temporarySignedRoute()`؛ حذف و چرخش مقدار پیش‌فرض شناسه پذیرنده پارسیان. | `php artisan test tests/Feature/CheckoutTest.php tests/Unit/Services/CheckoutServiceTest.php` |
| **P0** | `MR-S3A-02-UPLOAD-RCE-SSRF-HARDENING` | `shop-3d-api` | اعمال فهرست مجاز `SecureFile` و ذخیره روی دیسک خصوصی برای `POST /api/v1/submit-order` و تیکت‌ها؛ مسدودسازی اجرای `*.php` زیر `/storage/` در `docker/nginx/default.conf`؛ حذف مسیر بلااستفاده `POST /upload`؛ افزودن اعتبارسنجی Magic-Byte سه‌بعدی (`.glb`/`.gltf`/`.fbx`/`.ktx2`) و اسکن جریانی بالای ۱۰ مگابایت؛ مقاوم‌سازی `DownloadFileJob` در برابر SSRF. | `php artisan test tests/Unit/Rules/SecureFileTest.php tests/Feature/SubmitOrderTest.php` |
| **P1** | `MR-S3A-03-AUTH-CORS-THROTTLE-HARDENING` | `shop-3d-api` | فعال‌سازی `throttle:api` و محدودکننده‌های سخت‌گیرانه؛ اصلاح Open Redirect در `IntendedUrl` با `parse_url()`؛ رمزنگاری و مخفی‌سازی توکن‌های OAuth کاربر و حذف `role` از `$fillable`؛ حذف دامنه‌های CORS توسعه در تولید؛ رفع نشت `orWhere` در `ProductService` و سقف صفحه‌بندی؛ توقف سریع در نبود `APP_KEY`. | `vendor/bin/pint --test && php artisan test` |
| **P1** | `MR-S3A-04-CONTRACT-PARITY-AND-SECURITY-TESTS` | `shop-3d-api` + `shared-contracts` + `shop-3d-web` | همگام‌سازی `shared-contracts/openapi/shop-3d-api/openapi.yaml` (`assetBearerAuth`)؛ یکسان‌سازی `composer.json` با PHP `^8.4` یا مهاجرت `PUT + FormData` در `shop-3d-web` به `POST` با `_method=PUT`؛ افزودن آزمون‌های امنیتی تهاجمی برای `SEC-S3A-01..07` و حذف فایل ثبت‌شده `coverage.xml`. | `php artisan test && git diff --exit-code openapi.yaml` |
| **P2** | `MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS` | `shop-3d-api` + `commercial-service` + `shared-contracts` | اصلاح `.github/workflows/metarang-core.yml:37` (`needs: [governance, security-gate]`)؛ جایگزینی آینه Runflare و برچسب‌های قدیمی در `Dockerfile`؛ افزودن `metarang.dna.json` و `AGENTS.md`؛ اتصال یا حذف `spatie/laravel-permission` بلااستفاده؛ تدوین مشخصات ریل کیف‌پول PSC/PSD در کنار درگاه پارسیان. | `vendor/bin/pint --test && composer test` |

### ۴.۴ نمونه‌های عملی فراخوانی API

```bash
# ۱. مرور کاتالوگ عمومی دارایی‌های سه‌بعدی همراه با صفحه‌بندی
curl -sS "https://api.model3d.ir/api/v1/products?per_page=20" \
  -H "Accept: application/json"

# ۲. آغاز فرآیند پرداخت درگاه SOAP پارسیان (نشست یا توکن احرازشده Sanctum)
curl -sS -X POST "https://api.model3d.ir/api/v1/checkout/payment" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <SANCTUM_TOKEN>"

# ۳. پرس‌وجوی پل دارایی‌های دنیای سه‌بعدی برای world-3d-client (assetBearerAuth)
curl -sS "https://api.model3d.ir/api/v1/user/assets/categories" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <ASSET_BEARER_TOKEN>"
```

---

## ۵. دستورات دقیق نصب، مهاجرت دیتابیس، اجرا، Lint و تست

کانتینرهای محیط تولید با **PHP 8.4-FPM (Alpine) + Nginx + MySQL 8.0 + Redis 7.4** اجرا می‌شوند. از آنجا که `shop-3d-web` درخواست‌های خام `PUT` با `multipart/form-data` ارسال می‌کند، همواره در محیط محلی نیز از **PHP 8.4+** استفاده کنید تا سازگاری کامل `request_parse_body()` تضمین شود.

### ۵.۱ جریان کار محلی با PHP 8.4 و Composer

```bash
# ۱. نصب قطعی وابستگی‌های PHP
composer install --prefer-dist --no-interaction

# ۲. آماده‌سازی محیط و تولید کلید رمزنگاری برنامه
cp .env.example .env
php artisan key:generate

# ۳. اجرای مهاجرت‌های MySQL و اتصال پوشه ذخیره‌سازی عمومی
php artisan migrate
php artisan storage:link

# ۴. اجرای محلی سرور API (رابط Swagger UI در http://127.0.0.1:8000/)
php artisan serve --host=127.0.0.1 --port=8000

# ۵. بررسی سبک کد Laravel Pint و اجرای آزمون‌های PHPUnit 12 / ParaTest
vendor/bin/pint --test
php artisan test
vendor/bin/paratest
```

### ۵.۲ پشته کامل Docker Compose (`PHP 8.4-FPM + Nginx + MySQL 8.0 + Redis 7.4`)

```bash
# ۱. ساخت و راه‌اندازی سرویس‌های storage-init، app (Nginx + PHP 8.4-FPM)، mysql و redis
docker compose up -d --build

# ۲. بررسی سلامت کانتینرها (نقطه سلامت /up، پینگ MySQL و Redis)
docker compose ps

# ۳. اجرای مهاجرت‌های پایگاه‌داده، بررسی Pint و مجموعه کامل آزمون‌ها درون کانتینر
docker compose exec app php artisan migrate --force
docker compose exec app vendor/bin/pint --test
docker compose exec app php artisan test
```

> **نکته درباره `composer test`:** پیش از اجرای محلی `composer test` بخش `scripts` در `composer.json` را بررسی کنید؛ روی کامیت پایه `8e83d14a7d6f`، دستورات `php artisan test` و `vendor/bin/phpunit` نقاط ورود استاندارد تست تا زمان تعریف اسکریپت `composer test` در `MR-S3A-05` هستند.

---

## ۶. ماتریس پیکربندی محیط و زمان اجرا

هرگز فایل `.env` واقعی، اسرار OAuth، گذرواژه‌های پایگاه‌داده یا اطلاعات پذیرنده پارسیان را در مخزن کامیت نکنید. تمامی متغیرهای حساس باید از طریق مدیریت اسرار محیط استقرار (`Dokploy` / `Kubernetes Secrets` / `GitHub Actions Secrets`) تزریق شوند:

| گروه متغیر | کلیدها | مقدار پیش‌فرض / قالب | کاربرد و ملاحظات امنیتی |
| :--- | :--- | :--- | :--- |
| **هسته برنامه** | `APP_NAME`، `APP_ENV`، `APP_KEY`، `APP_DEBUG`، `APP_URL`، `APP_LOCALE` | `3D RGB`، `production`، `base64:...`، `false`، `https://api.model3d.ir`، `fa` | در محیط تولید حتماً `APP_DEBUG=false` و یک `APP_KEY` پایدار ۳۲ بایتی تنظیم شود (از تولید موقت در `docker/entrypoint.sh` پرهیز کنید). |
| **پایگاه‌داده MySQL 8.0** | `DB_CONNECTION`، `DB_HOST`، `DB_PORT`، `DB_DATABASE`، `DB_USERNAME`، `DB_PASSWORD` | `mysql`، `mysql`، `3306`، `3drgb`، `<DB_USER>`، `<DB_PASSWORD>` | پایگاه‌داده تراکنشی اصلی برای محصولات، سفارش‌ها، تراکنش‌ها، تیکت‌ها، دیدگاه‌ها و مجوزهای `product_user`. |
| **کش، صف و نشست Redis 7.4** | `REDIS_CLIENT`، `REDIS_HOST`، `REDIS_PORT`، `REDIS_PASSWORD`، `CACHE_STORE`، `SESSION_DRIVER`، `QUEUE_CONNECTION` | `predis`، `redis`، `6379`، `<REDIS_PASSWORD>`، `redis`، `redis`، `redis` | شبکه داخلی Docker DNS (`redis:6379`) پشتیبان نشست‌ها، کش و صف کارهایی نظیر `DownloadFileJob`. |
| **فرانت‌اند، Sanctum و CORS** | `FRONTEND_URL`، `SESSION_DOMAIN`، `SANCTUM_STATEFUL_DOMAINS`، `CORS_ALLOWED_ORIGINS` | `https://model3d.ir`، `.model3d.ir`، `model3d.ir,api.model3d.ir`، `https://model3d.ir` | کنترل کوکی‌های بین‌دامنه‌ای Sanctum، مقصد هدایت `/callback` و دامنه‌های مجاز CORS (در تولید مقادیر `localhost` حذف شوند؛ `SEC-S3A-07`). |
| **احراز هویت یکپارچه تونل زمان (SSO)** | `OAUTH_SERVER_URL`، `OAUTH_CLIENT_ID`، `OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com`، `<CLIENT_ID>`، `<CLIENT_SECRET>` | اتصال `LoginController` و `AuthenticateWithOnceBasic` به مخزن `WORLD-OF-METARANG/sso-core`. |
| **درگاه پرداخت SOAP پارسیان** | `PAYMENT_GATEWAY_MERCHANT_ID` | `<PARSIAN_MERCHANT_PIN>` (الزامی از طریق مدیریت اسرار) | پین پذیرنده ارسالی به اندپوینت‌های SOAP `pec.shaparak.ir` (`SalePaymentRequest` / `ConfirmPayment`). همواره صریحاً تزریق شود؛ حذف پیش‌فرض هاردکدشده در `MR-S3A-01` پیگیری می‌شود. |
| **پایش و خطایابی (Sentry)** | `SENTRY_LARAVEL_DSN`، `SENTRY_TRACES_SAMPLE_RATE`، `LOG_CHANNEL`، `LOG_LEVEL` | `<SENTRY_DSN>`، `0.1` تا `1.0`، `stderr`، `info` | ثبت استثناهای زمان اجرا، ردیابی کارایی SQL و خطاهای صف بدون ثبت اسرار پرداخت یا OAuth در لاگ‌ها. |
| **ذخیره‌سازی و بوت Docker** | `DATA_STORAGE_PATH`، `DATA_SITEMAP_PATH`، `RUN_MIGRATIONS`، `FILESYSTEM_DISK` | `/opt/3dmeta/storage/app`، `/opt/3dmeta/sitemap`، `true`، `local` | حجم‌های ماندگار میزبان با مالکیت `www-data` (`82:82`) برای فایل‌های باینری سه‌بعدی و نقشه سایت؛ هرگز کل مسیر `storage/` را مانت نکنید. |

---

## ۷. حاکمیت دروازه‌های چهارگانه بدون استثنای `ci-actions@v2`

هر درخواست کشش (`Pull Request`) به شاخه `main` یا `staging` از طریق `.github/workflows/metarang-core.yml` با فراخوانی `WORLD-OF-METARANG/ci-actions@v2` از **۴ دروازه سخت و بدون استثنا** عبور می‌کند:

1. **`governance` (`reusable-pr-governance.yml@v2`):** الزام به استاندارد `Conventional Commits`، امضای حقوقی `git commit -s` (DCO)، شناسه شهروندی معتبر (`HM-\d{4,10}`)، پیوند به `Task-UID` در `WORLD-OF-METARANG/task-hub` و تیک تأیید تعهدنامه DCO و مجوز `GNU AGPL-3.0`.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) و `domain-pr-gates`:** اجرای بررسی سبک کد PHP/Laravel (`vendor/bin/pint --test`)، مجموعه آزمون PHPUnit، اعتبارسنجی اسکیمای OpenAPI/JSON و الزام پایان خط `LF`.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** اسکن اسرار با `Gitleaks`، تحلیل امنیتی ایستا با `Semgrep SAST`، بررسی آسیب‌پذیری وابستگی‌ها با `Trivy`، الزام پین ۴۰ کاراکتری SHA برای اکشن‌های شخص ثالث و ممنوعیت مطلق هرگونه دستورالعمل دور زدن یا سرکوب اسکنرهای ایستا و اسرار درون کد.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** اعتبارسنجی انطباق تغییرات PR با مشخصات تسک متصل در `task-hub` (`gemini-spec-hard-gate`) در کنار شغل‌های `semantic-release` (هنگام `push` روی `main`) و `issue-guard` (روی رویدادهای `issues`).

> **یادداشت ممیزی فعال (`MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS`):** فایل `.github/workflows/metarang-core.yml` در خط ۳۷ مقدار `ai-spec-gate.needs: [governance]` را به‌جای `[governance, security-gate]` تعریف کرده (که می‌تواند باعث برخورد همزمان خطای `429` Gemini با `security-gate` شود) و در خطوط ۱۶ تا ۲۰ مجوزهای گسترده سطح بالای `write` تنظیم کرده است. هر دو مورد برای اصلاح در `MR-S3A-05` برنامه‌ریزی شده‌اند.

---

## ۸. جریان کار Issue-First در `task-hub` و ثبت امتیاز XP

کامیت مستقیم روی شاخه `main` ممنوع است. هر مشارکت مهندسی، اصلاح امنیتی، همگام‌سازی قرارداد یا مستندسازی برای ثبت امتیاز معتبر در **دفترکل منصفانه امتیاز XP و رزومه بین‌المللی** از پروتکل Issue-First پیروی می‌کند:

1. **دریافت و ثبت تسک مصوب:** کار را از یک `Task-UID` فعال در [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) آغاز کنید؛ از جمله موج سوم مستندسازی [`task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106) (`MR-README-03-WAVE3` با زیرایشوی [`shop-3d-api#47`](https://github.com/WORLD-OF-METARANG/shop-3d-api/issues/47))، هاب برنامه [`task-hub#100`](https://github.com/WORLD-OF-METARANG/task-hub/issues/100) (`MR-README-00-INTEL-MESH`) یا اپیک اصلاح امنیتی `MR-ALN-06-MARKET` (`MR-S3A-01..05`).
2. **ترتیب پیش‌از‌پوش زیرایشـو و بررسی شعاع انفجار:** پیش از `push` هر شاخه، مطمئن شوید زیرایشوی مخزن ساخته، تخصیص‌داده، برچسب‌گذاری و به‌عنوان Sub-Issue بومی به ایشوی والد `task-hub` متصل شده است. پیش از تغییر هر اندپوینت مؤثر بر `shop-3d-web`، `sso-core`، `shared-contracts` یا `world-3d-client`، فایل `GEMINI.md` و اسنپ‌شات `code-graph/snapshots/repos/shop-3d-api.symbols.json` را بررسی کنید.
3. **کامیت با DCO، تحویل دوزبانه و هم‌ترازی ۷ زبانه:** تمامی کامیت‌ها را با `git commit -s` امضا کنید، پایان خط `LF` (`\n`) را رعایت نمایید، مستند تحویل دوزبانه (انگلیسی + فارسی) را در `docs/tasks/<TASK-UID>/README.md` بنویسید، هم‌ترازی `README.md` را با هر ۶ فایل `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` حفظ کنید و `Task-UID`، `Citizen-ID` و `Closes WORLD-OF-METARANG/shop-3d-api#<issue>` را در قالب چهاربخشی دوزبانه PR درج نمایید. اعلان‌ها به‌صورت خودکار به گروه کاری بله `5336516852` ارسال می‌شوند.
4. **پیوند به هر ۵ خزانه حاکمیتی:**
   - **خزانه ۱ — پرونده کالبدشکافی فنی (`audit-engine`):** [`audit-engine/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/technical-analysis.json)
   - **خزانه ۲ — اسنپ‌شات نمادهای AST (`code-graph`):** [`code-graph/snapshots/repos/shop-3d-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/shop-3d-api.symbols.json)
   - **خزانه ۳ — راهنمای استاندارد ایجنت هوش مصنوعی (`repo-topology`):** [`repo-topology/topology/agents-guides/shop-3d-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/shop-3d-api.GEMINI.md)
   - **خزانه ۴ — منشور معماری اجرایی (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/shop-3d-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/shop-3d-api-charter.md)
   - **خزانه ۵ — پرونده دانش GEO هوش مصنوعی (`metarang-media`):** [`metarang-media/geo-dossiers/shop-3d-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/shop-3d-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## گراف زندهٔ حاکمیت، توپولوژی میان‌مخزنی و گوگل‌شیت مرکزی

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **نقش رسمی و لایهٔ معماری:** `shop-3d-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for 3D marketplace catalog, licensing & asset orders | سرویس API فروشگاه دارایی‌ها و مدل‌های سه‌بعدی متارنگ با Laravel
- **مسیر تحویل GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **مخزن‌های صفحهٔ کنترل حاکمیت:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [قانون اساسی زنده `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **تأمین‌کنندگان بالادستی:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **مصرف‌کنندگان پایین‌دستی (همتایان `LOCKSTEP`):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server)
- **الگوریتم‌های ثبت‌شدهٔ هسته (`GOV-ALGO-10`):** [`ALG-TOK-08`](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/app/Services/CheckoutService.php#L16-L16) (class CheckoutService) · [رجیستری مرکزی](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **گوگل‌شیت مرکزی ۱۰ تبه (لینک‌های مستقیم عمومی با سطح Commenter):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
