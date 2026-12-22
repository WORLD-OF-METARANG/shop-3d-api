<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | f92900821b98 -->
<div dir="rtl" lang="ar-SA" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / shop-3d-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/shop-3d-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, MySQL 8, Redis 7, OpenAPI 3.1" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ar-SA" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**اللغات الرسمية (٧/٧):** [English](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ja.md)
> **الدور المعماري (`backend-distributed` · `REPO-022`):** الخادم الخلفي الرسمي لسوق الأصول الرقمية ثلاثية الأبعاد في **عالم متارنغ (ميتافيرس الألوان)** (`model3d.ir` / 3D RGB) المبني على `Laravel 13.46` و`PHP 8.4-FPM` لتشغيل استكشاف الكتالوج، والرفع المجزّأ لملفات النماذج ثلاثية الأبعاد (`.glb`، `.gltf`، `.fbx`، `.bin`)، وإتمام الدفع عبر بوابة `Parsian IPG SOAP`، وبوابة طلبات وتذاكر المواطنين، وجسر أصول العالم ثلاثي الأبعاد عبر **٦٩ مساراً و٩١ عملية OpenAPI 3.1.0** لصالح `shop-3d-web` و`world-3d-client`.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / shop-3d-api` (`REPO-022`)

الواجهة البرمجية الخلفية الرسمية غير المقترنة بواجهة (`Headless API`) لسوق الأصول الرقمية ثلاثية الأبعاد ضمن منظومة **عالم متارنغ (ميتافيرس الألوان)** مفتوحة المصدر المكوّنة من ٤٠ مستودعاً (`GNU AGPL-3.0-only`)، والمبنية على **Laravel 13.46**، و**PHP 8.4-FPM + Nginx**، و**Laravel Sanctum 4.3**، و**MySQL 8.0**، و**Redis 7.4**، و**Pion Chunk Upload**، وبوابة **Parsian IPG SOAP**.

> **إشعار توثيق المصدر:** يحل ملف `README.md` المعياري هذا محل الملف القديم المتقادم `iranpsc/3drgb` (الذي أشار بصورة غير دقيقة إلى واجهة Blade/Livewire وإصدار PHP 8.1 وترخيص MIT). جميع الحقائق المعمارية وقوائم الرموز وقياسات انحراف العقود ونتائج التدقيق الأمني أدناه موثّقة مباشرة على الالتزام الأساسي `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (`origin/main`) ضمن إصدار التدقيق `AUDIT-v2026.12.19-R3`.

---

## ١. الدور المعماري والتصنيف الحوكمي رباعي الأبعاد (4D Taxonomy)

يعمل المستودع **`WORLD-OF-METARANG/shop-3d-api`** (`REPO-022`) بصفته الخادم الخلفي للتجارة وتخزين الملفات الثنائية ثلاثية الأبعاد وتنفيذ الطلبات في سوق الأصول ثلاثية الأبعاد (`model3d.ir` / `api.model3d.ir`). فُصلت طبقة العرض الخاصة بالمتجر إلى المستودع `WORLD-OF-METARANG/shop-3d-web` (`Next.js 16`)، بينما يحتفظ `shop-3d-api` بواجهة REST `/api/v1`، وتوثيق Swagger/OpenAPI (`/` و`/docs/openapi.yaml`)، ومسارات رد نداء OAuth الخاصة بـ**بوابة الدخول الموحد نفق الزمن (SSO)** (`/auth/*`)، وتنزيلات الملفات الثنائية الموقّعة (`/download/{file}`)، ومسار عودة بوابة الدفع `Parsian IPG SOAP` (`/callback`).

| البُعد الحوكمي | القيمة الموثّقة من الشيفرة المصدرية (Ground-Truth) | مصدر الأدلة المعياري |
| :--- | :--- | :--- |
| **معرّف المستودع والاسم** | `REPO-022` · `WORLD-OF-METARANG/shop-3d-api` (`world-of-metarang/shop-3d-api`، اسم حزمة Composer هو `laravel/laravel`) | `audit-engine/catalog/index-40-repos.json` |
| **البُعد ١ — الفرع العلمي** | `backend-distributed` (الأنظمة الخلفية والموزّعة) | `audit-engine/catalog/index-40-repos.json` |
| **البُعد ٢ — مستوى التنفيذ (Plane)** | `Backend-Go-Laravel` (`laravel13-php84-3d-marketplace-api`) | `audit-engine/catalog/index-40-repos.json` |
| **البُعد ٣ — فئة الأهمية (Tier)** | `Tier-2-Core-Domain` | `audit-engine/catalog/index-40-repos.json` |
| **البُعد ٤ — إصدار التدقيق والجاهزية** | `AUDIT-v2026.12.19-R3` · درجة الجاهزية **`89%`** | خزينة التدقيق `audit-engine` |
| **تجزئة الالتزام الأساسي (`origin/main`)** | `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (الإصدار `v1.0.63` · `Laravel 13.46.0`) | `git rev-parse origin/main` |
| **بصمة قاعدة الشيفرة** | **`330`** ملفاً متتبّعاً · **`15,791`** سطر شيفرة غير اختبارية (`22,713` سطراً إجمالياً) عبر **`234`** وحدة | فحص AST وgit المباشر |
| **الرموز المفهرسة وسطح API** | **`653`** رمزاً مصدّراً/مفهرساً · **`69`** مسار OpenAPI 3.1.0 / **`91`** عملية | `code-graph/snapshots/repos/shop-3d-api.symbols.json` |
| **مجموعة الاختبارات المؤتمتة** | **`49`** ملف اختبار PHPUnit 12 · **`290`** حالة اختبار (`6,922` سطر اختبار؛ راجع تحفّظ التغطية `TEST-S3A-01`) | التدقيق المباشر للاختبارات |
| **الترخيص وملكية الشيفرة** | `GNU AGPL-3.0-only` · المالك العام `@hosseinqadiri` (لا يزال `composer.json` يذكر `MIT` وهو مرصود ضمن `DEBT-S3A-01`) | `LICENSE` و`.github/CODEOWNERS` |
| **الأقران ذوو القفل الذري (`Atomic-Lock Peers`)** | `shop-3d-web`، `sso-core`، `shared-contracts`، `world-3d-client`، `ci-actions` | شبكة الاعتماديات بين المستودعات |
| **النطاقات المستهلكة في المنظومة** | `model3d.ir`، `api.model3d.ir`، `accounts.irpsc.com`، `pec.shaparak.ir` | `technical-analysis.json` |
| **مجموعة عمل بله (`Bale`)** | `repo:shop-3d-api` (`team_chat_id: 5336516852`) | `github-bale-router/kv-seed.json` |

---

## ٢. المعمارية بين المستودعات وتدفقات التنفيذ

يقع `shop-3d-api` عند نقطة الالتقاء بين واجهة المتجر `Next.js` (`shop-3d-web`)، ومستهلكي بيئة العالم ثلاثي الأبعاد (`world-3d-client`)، و**بوابة الدخول الموحد نفق الزمن (SSO)** (`sso-core` على `accounts.irpsc.com`)، وتخزين الأصول المحلي والعام، وبوابة الدفع الإلكتروني `Parsian IPG` (`pec.shaparak.ir`).

### ٢.١ طوبولوجيا الربط بين المستودعات ومخطط نطاق الأثر

```mermaid
flowchart LR
    subgraph Consumers["عملاء المتجر والعالم ثلاثي الأبعاد"]
        WEB["shop-3d-web (Next.js 16)<br/>72 استدعاء API (4 طلبات PUT+FormData خام)"]
        W3D["world-3d-client / عملاء خارجيون<br/>/api/v1/user/assets/* · /build-package"]
    end

    subgraph ShopAPI["shop-3d-api (Laravel 13 · PHP 8.4 · REPO-022)"]
        ROUTES["routes/api.php (/api/v1)<br/>69 مساراً · 91 عملية (0 تحديد معدل)"]
        CHK["CheckoutService (بدون DB::transaction)<br/>Parsian IPG SOAP · 0 مسار PSC/PSD"]
        UPL["FileUploadController + SecureFile<br/>SubmitOrderService + DownloadFileJob"]
        DL["File::getUrlAttribute()<br/>روابط تنزيل موقّعة دائمة (/download/{file})"]
    end

    subgraph Upstream["المصادقة والتخزين وبوابة الدفع"]
        SSO["sso-core (OAuth + /api/user)"]
        MYSQL["MySQL 8.0 + Redis 7.4"]
        DISK["قرص محلي + /storage عام<br/>(تنفيذ *.php في Nginx غير محجوب!)"]
        PARS["بوابة بارسيان (pec.shaparak.ir)"]
        SC["shared-contracts<br/>openapi/shop-3d-api (انحراف 36B)"]
    end

    WEB --> ROUTES
    W3D --> ROUTES
    ROUTES --> CHK & UPL & DL
    ROUTES --> SSO
    CHK --> PARS
    CHK & UPL --> MYSQL
    UPL --> DISK
    SC -. "basicAuth مقابل assetBearerAuth" .-> ROUTES
```

### ٢.٢ تسلسل التنفيذ التشغيلي (إتمام الدفع عبر Parsian IPG SOAP وتسليم الأصول)

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as المواطن المشتري (shop-3d-web)
    participant API as shop-3d-api (Laravel 13)
    participant DB as MySQL 8.0
    participant Parsian as بوابة Parsian IPG SOAP (pec.shaparak.ir)

    Buyer->>API: POST /api/v1/checkout/payment (auth:sanctum)
    API->>DB: إنشاء Order (status=-1) + Transaction (بدون قفل معاملة)
    API->>Parsian: SalePaymentRequest (SOAP)
    Parsian-->>API: رمز الدفع (Payment Token)
    API-->>Buyer: إعادة توجيه إلى بوابة بارسيان
    Parsian->>API: POST /callback (معاملات غير موثّقة) -> 302 FRONTEND_URL/verify
    Buyer->>API: GET /api/v1/checkout/verify?Token=...&status=...
    API->>Parsian: ConfirmPayment (SOAP)
    Note over API,DB: حرج SEC-S3A-01: عند الفشل يكتب status القادم من العميل (مثل 0) في Order/Transaction!
    API->>DB: تحديث Order وTransaction + تسجيل product_user (بدون lockForUpdate)
    API-->>Buyer: استجابة JSON للطلب + روابط تنزيل موقّعة دائمة (/download/{file})
```

---

## ٣. تشريح قاعدة الشيفرة ومجموعات نقاط النهاية والرموز المصدّرة

تمت فهرسة جميع الوحدات التشغيلية والتكوينية البالغ عددها `234` وحدة على الالتزام الأساسي `8e83d14a7d6f` عبر AST (`653` رمزاً مصدّراً). تشمل اعتماديات وقت التشغيل `laravel/framework ^13.0`، و`laravel/sanctum ^4.0`، و`pion/laravel-chunk-upload ^1.6`، و`maatwebsite/excel ^3.1`، و`predis/predis ^3.7.1`، و`sentry/sentry-laravel ^4.27`، و`spatie/laravel-sitemap ^8.0`، و`guzzlehttp/guzzle ^7.15.2`، و`spatie/laravel-permission ^6.25` (مثبّتة لكنها غير مستخدمة).

### ٣.١ المجموعات الكاملة لنقاط النهاية (`routes/api.php` — ٦٩ مساراً / ٩١ عملية + `routes/web.php`)

| مجموعة نقاط النهاية | بادئة المسار والوسائط الأمنية | المسارات والعمليات النموذجية | المتحكّمات الرئيسية |
| :--- | :--- | :--- | :--- |
| **كتالوج المتجر والاستكشاف** | `/api/v1` (عام مع سياق Sanctum اختياري) | `GET /products`، `GET /products/store-filters`، `GET /products/{sku}`، `GET /products/{sku}/reviews`، `GET /categories`، `GET /categories/popular`، `GET /categories/top-level`، `GET /categories/{slug}`، `GET /tags/{slug}/products`، `GET /avatars`، `GET /avatars/{avatar}`، `GET /avatars/{avatar}/download`، `GET /build-package` | `ProductController`، `CategoryController`، `TagController`، `AvatarController`، `BuildPackageController` |
| **مصادقة الجلسة والمراجعات** | `/api/v1` (`auth:sanctum`) | `GET /user`، `POST /logout`، `POST /products/{sku}/reviews`، `PUT /reviews/{review}`، `POST /reviews/{review}/replies`، `PUT /review-replies/{reply}` | `AuthController`، `ProductController` |
| **سلة التسوق وإتمام الدفع / IPG** | `/api/v1` (سلة عامة + دفع `auth:sanctum` + تحقق `verify` عام) | `GET/POST/PUT/DELETE /cart/{product?}`، `GET /checkout`، `POST /checkout/account`، `POST /checkout/payment`، `POST /orders/{order}/pay`، `GET /checkout/verify` | `CartController`، `CheckoutController` |
| **بوابة حساب المواطن** | `/api/v1/user` (`auth:sanctum`, `verified`) | `GET /dashboard`، `GET /profile`، `PUT /profile`، `GET /orders`، `GET /orders/{order}`، `GET /avatars`، `POST /avatars` | `UserDashboardController`، `UserProfileController`، `UserOrderController`، `UserAvatarController` |
| **تذاكر الدعم الفني** | `/api/v1/tickets` (`auth:sanctum`, `verified`) | `GET/POST /`، `GET/PUT/DELETE /{ticket}`، `POST /{ticket}/responses`، `GET /{ticket}/attachment`، `GET /{ticket}/responses/{response}/attachment` | `TicketController` |
| **الطلبات المخصّصة والتواصل العام** | `/api/v1` (عام دون تحديد معدل) | `POST /contact-us`، `POST /submit-order` (استقبال مرفقات الطلبات ثلاثية الأبعاد المخصّصة — راجع `SEC-S3A-03`) | `ContactController`، `SubmitOrderController` |
| **لوحة الإدارة (Admin Plane)** | `/api/v1/admin` (`auth:sanctum`, `verified`, `admin`) | `GET /dashboard`، عمليات CRUD لـ`/products` + `form-data`، `import`، `upload`، `temp-uploads/discard`، `DELETE /products/{product}/{images,files}/{id}`، CRUD لـ`/categories` + `form-data`، `/tags`، `/attributes`، إشراف `/reviews` والردود، `GET /users`، `GET /orders/{order?}`، `GET /contact-messages` | `AdminDashboardController`، `AdminProductController`، `AdminCategoryController`، `AdminTagController`، `AdminAttributeController`، `AdminReviewController`، `AdminUserController`، `AdminSubmitOrderController`، `AdminContactMessageController` |
| **جسر أصول العالم ثلاثي الأبعاد** | `/api/v1/user/assets` (`AuthenticateWithOnceBasic`) | `GET /categories`، `GET /categories/{category}`، `GET /products/{product}` (راجع `SEC-S3A-04`)، `GET /search`، `GET /avatars`، `GET /avatars/{avatar}` | `UserAssetController` |
| **مسارات الويب الخلفية والتنزيل الموقّع** | `/` (`routes/web.php`) | `GET /` (واجهة Swagger UI)، `GET /docs/openapi.yaml`، `GET /auth/{register,redirect,callback}`، `POST /logout`، `GET /download/{file}` (`signed`)، `POST /upload` (`auth`)، `POST /callback` (محوّل استدعاء POST من بارسيان) | `ApiDocumentationController`، `LoginController`، `RegisterController`، `FileUploadController` |

### ٣.٢ الوحدات المصدرية الرئيسية والرموز المصدّرة

| مسار الوحدة | عدد الأسطر | الطبقة | الرموز الرئيسية المصدّرة | المسؤولية المعمارية |
| :--- | :---: | :--- | :--- | :--- |
| `openapi.yaml` | 1,822 | عقد | OpenAPI `3.1.0` (`69` مساراً / `91` عملية) | مخطط الواجهة المعياري المحلي المعروض على `/docs/openapi.yaml` بمخطط أمان `assetBearerAuth` لمسارات `/user/assets/*`. |
| `app/Models/Product.php` | 329 | نموذج | `Product`، `setDelevileryTimeAttribute`، `setSlugAttribute`، `getIsFreeAttribute`، `getUrlAttribute`، `toSitemapTag`، `scopeCreatedByAdmin`، `category`، `images`، `files` | الكيان الأساسي للأصل ثلاثي الأبعاد بما يشمل التسعير، وحساب المجانية، وخريطة الموقع، وعلاقات الصور والملفات. |
| `app/Services/CheckoutService.php` | 278 | خدمة | `CheckoutService`، `state`، `accountRedirect`، `initiatePayment`، `verify`، `initiateOrderRepayment` | ينسّق إنشاء الطلبات، وبدء الدفع عبر Parsian SOAP، والتحقق، وتسليم حقوق `product_user` (`SEC-S3A-01`، `SEC-S3A-06`). |
| `app/Services/AdminProductService.php` | 268 | خدمة | `AdminProductService`، `paginate`، `find`، `nextSku`، `formData`، `store`، `update`، `delete`، `removeImage`، `removeFile`، `import`، `discardTempUpload` | إدارة دورة حياة كتالوج الإدارة، واستيراد Excel، وإنهاء الرفع المجزّأ المؤقت، وتنظيف الوسائط. |
| `app/Http/Controllers/Api/V1/UserAssetController.php` | 255 | متحكّم | `UserAssetController`، `getCategories`، `getCategoryProducts`، `getProduct`، `search`، `getAvatars`، `getAvatar` | جسر الاستعلام والتنزيل البرمجي للأصول ثلاثية الأبعاد لصالح `world-3d-client` (`SEC-S3A-04`). |
| `app/Imports/ProductImport.php` | 225 | استيراد | `ProductImport`، `array`، `chunkSize` | مستورد Excel الدفعي عبر Maatwebsite الذي يطلق مهام تنزيل الأصول البعيدة (`DownloadFileJob`). |
| `app/Services/ProductService.php` | 212 | خدمة | `ProductService`، `list`، `latestProducts`، `findBySku`، `similarProducts`، `paginateForCategory`، `paginateForTag` | عرض منتجات المتجر وتصفيتها وترقيم الفئات والوسوم والمنتجات المشابهة (`SEC-S3A-07`، `PERF-S3A-01`). |
| `app/Http/Controllers/Api/V1/ProductController.php` | 168 | متحكّم | `ProductController`، `index`، `show`، `reviews`، `storeReview`، `updateReview`، `storeReviewReply`، `updateReviewReply`، `storeFilters` | استعلامات الكتالوج العام وسير عمل المراجعات والردود المصادَق عليها. |
| `app/Models/Category.php` | 160 | نموذج | `Category`، `getUrlAttribute`، `getBreadcrumbAttribute`، `toSitemapTag`، `parent`، `children`، `products`، `image` | التصنيف الهرمي لفئات النماذج ثلاثية الأبعاد وحساب مسار التنقل (`Breadcrumb`). |
| `app/Models/User.php` | 156 | نموذج | `User`، `role`، `hasRole`، `orders`، `transactions`، `products`، `hasPurchased`، `tickets`، `hasReviewed` | نموذج هوية المواطن الذي يخزّن رموز Sanctum وحقل الدور النصي وعلاقات المشتريات (`SEC-S3A-07`). |
| `app/Services/CartService.php` | 151 | خدمة | `CartService`، `items`، `snapshot`، `add`، `update`، `remove`، `clear` | إدارة حالة سلة التسوق للجلسة/المستخدم وحساب الإجمالي الفرعي. |
| `app/Http/Controllers/FileUploadController.php` | 148 | متحكّم | `FileUploadController`، `upload` | معالج الرفع المجزّأ Pion للأرشيفات والنماذج ثلاثية الأبعاد الكبيرة (`SEC-S3A-06`). |
| `app/Http/Controllers/Api/V1/AdminProductController.php` | 144 | متحكّم | `AdminProductController`، `index`، `formData`، `store`، `show`، `update`، `destroy`، `import`، `destroyImage`، `destroyFile`، `upload`، `discardTempUpload` | نقاط نهاية REST الإدارية لعمليات CRUD للمنتجات والرفع المجزّأ. |
| `app/Rules/SecureFile.php` | 136 | تحقق | `SecureFile`، `validate` | أداة التحقق من الملفات المرفوعة بفحص الامتداد فقط لملفات `.glb`/`.gltf`/`.fbx`/`.bin` وتجاوز فحص المحتوى للأحجام `>=10MB` (`SEC-S3A-06`). |
| `app/Services/TicketService.php` | 126 | خدمة | `TicketService`، `paginateForUser`، `store`، `show`، `update`، `delete`، `respond`، `downloadAttachment`، `downloadResponseAttachment` | إدارة تذاكر دعم المواطنين وردود الفريق وبث المرفقات الخاصة. |
| `app/Http/Controllers/Auth/LoginController.php` | 120 | متحكّم | `LoginController`، `redirect`، `callback`، `logout` | تدفق تفويض OAuth لـ**بوابة الدخول الموحد نفق الزمن (SSO)** عبر `accounts.irpsc.com`. |
| `app/Parsian/{Parsian,Request,RequestResponse}.php` | 309 | بوابة دفع | `Parsian`، `Request::send`، `RequestResponse::{success,token,url,redirect}` | عميل SOAP مدمج يغلّف استدعاءات `SalePaymentRequest` و`ConfirmPayment` لبوابة بارسيان. |
| `app/Models/{Order,File}.php` و`app/Policies/ProductPolicy.php` | +210 | صلاحيات / نطاق | `Order::isPaid`، `File::getUrlAttribute`، `ProductPolicy::download` | تحديد حالة الدفع، وتوليد روابط التنزيل الموقّعة الدائمة، وسياسة تفويض التنزيل (`SEC-S3A-01`، `SEC-S3A-02`، `SEC-S3A-05`). |
| `app/Jobs/DownloadFileJob.php` | +60 | مهمة صف | `DownloadFileJob`، `handle` | جالب ملفات خلفي يحفظ الصور وملفات GLB البعيدة في التخزين (ثغرة SSRF ضمن `SEC-S3A-05`). |

---

## ٤. العقود ونتائج التدقيق الأمني وخارطة طريق المعالجة

### ٤.١ مصفوفة التحقق من العقود بين المستودعات

| نطاق العقد / التكامل | الحالة الموثّقة على الشيفرة (`8e83d14a7d6f`) | حالة التطابق / المخاطر |
| :--- | :--- | :---: |
| **`openapi.yaml` مقابل `shared-contracts`** | يعتمد `openapi.yaml` المحلي (`OpenAPI 3.1.0`، `69` مساراً / `91` عملية) مخطط `assetBearerAuth` على `/user/assets/*`، بينما يحتفظ `shared-contracts/openapi/shop-3d-api/openapi.yaml` بـ`basicAuth` القديم مع بيانات تعريف bearer/JWT متناقضة (**انحراف 36 بايت عبر 8 مقاطع**). | **انحراف (`MR-S3A-04`)** |
| **التوافق مع `shop-3d-web` (`Next.js 16`)** | تطابق جميع الاستدعاءات الـ**72** في `shop-3d-web/lib/*` مسارات `routes/api.php`. **مخاطرة القابلية للنقل:** يرسل `shop-3d-web` طلبات `PUT` خام مع `multipart/form-data` على ٤ نقاط نهاية (منتجات وفئات الإدارة، ملف المستخدم، التذاكر)، ما يستلزم دالة `request_parse_body()` في **PHP 8.4** رغم سماح `composer.json` بـ`php: ^8.3`. | **يتطلب PHP 8.4** |
| **مسار الدفع (`Parsian IPG` مقابل `PSC/PSD`)** | بوابة **Parsian IPG SOAP** النقدية فقط (`pec.shaparak.ir`)؛ توجد **0 مسارات لمحافظ PSC/PSD** حالياً. يخلو `CheckoutService` من `DB::transaction()` و`lockForUpdate()`، ويفتح `GET /checkout/verify` لتعديل الحالة، ويكتب قيمة `status` غير الموثوقة عند فشل SOAP، ويتضمن `config/payment-gateway.php:4` معرّف تاجر افتراضياً مضمّناً. | **حرج (`MR-S3A-01`، `MR-S3A-05`)** |
| **ضوابط رفع وتنزيل الأصول ثلاثية الأبعاد** | يقبل `POST /api/v1/submit-order` ملفات عشوائية دون مصادقة على القرص العام بينما يسمح `docker/nginx/default.conf` بتنفيذ `*.php` تحت `/storage/`؛ يغفل `ProductPolicy::download()` شرط `where('status', 0)`؛ يفتقر `UserAssetController::getProduct()` للتحقق من الملكية؛ ويُصدر `File::getUrlAttribute()` روابط موقّعة دائمة دون انتهاء صلاحية. | **حرج (`MR-S3A-01`، `MR-S3A-02`)** |
| **RBAC وCORS وتحديد المعدل (`Throttle`)** | حزمة `spatie/laravel-permission 6.25` مثبّتة لكنها غير مستخدمة إطلاقاً (يُستخدم الحقل النصي `User::$role` بدلاً منها)؛ `RateLimiter::for('api')` شيفرة ميتة (`0` مسارات مقيّدة)؛ يضمّن `config/cors.php` نطاقات `localhost`/التطوير مع `supports_credentials: true`؛ و`trustProxies('*')`؛ ويغفل `User::$hidden` رموز `access_token`/`refresh_token` النصية. | **تقوية (`MR-S3A-03`)** |

### ٤.٢ نتائج التدقيق الأمني والاختبارات والأداء (`AUDIT-v2026.12.19-R3`)

تُوثَّق جميع الثغرات القائمة مسبقاً على `origin/main` بشفافية كحزم عمل معالجة محكومة في `task-hub` (دون تعديل أي شيفرة إنتاجية خلال موجات التوثيق ودون كشف أي بيانات اعتماد أو معرّفات تاجر حقيقية):

| معرّف النتيجة | الخطورة | الموقع في الشيفرة | الملاحظة الجنائية الموثّقة |
| :--- | :---: | :--- | :--- |
| **`SEC-S3A-01`** | **CRITICAL** | `app/Services/CheckoutService.php:135, 157-164`؛ `app/Models/Order.php:104-107` | تجاوز الدفع بتكلفة صفر: عند فشل التحقق عبر Parsian SOAP، يكتب `CheckoutService::verify()` معامل الاستعلام المتحكّم به من العميل `status` (مثل `status=0`) في `transactions.status` و`orders.status`، فيُوسم الطلب غير المدفوع بأنه مدفوع (`Order::isPaid() === true`) وتُفتح تنزيلات الأصول المدفوعة. |
| **`SEC-S3A-02`** | **CRITICAL** | `app/Policies/ProductPolicy.php:39-44`؛ `app/Http/Resources/ProductResource.php:15, 67` | تجاوز تنزيل الأصول ثلاثية الأبعاد المدفوعة بتكلفة صفر: يتحقق `ProductPolicy::download()` من وجود طلب للمستخدم دون تصفية `where('status', 0)`، ما يجعل إنشاء طلب غير مدفوع يكشف فوراً روابط التنزيل الموقّعة الدائمة في `GET /api/v1/products/{sku}`. |
| **`SEC-S3A-03`** | **CRITICAL** | `app/Http/Requests/Api/StoreSubmitOrderRequest.php:44`؛ `app/Services/SubmitOrderService.php:24`؛ `docker/nginx/default.conf:23-34` | رفع ملفات عشوائية دون مصادقة إلى جذر الويب العام (RCE / Stored XSS): يفتقر `POST /api/v1/submit-order` للتحقق من MIME/الامتداد ويخزّن الملفات على القرص `public` (`/storage/attachments/`)، بينما ينفّذ Nginx ملفات `*.php` تحت `/var/www/html/public` دون منع `/storage/`. |
| **`SEC-S3A-04`** | **CRITICAL** | `app/Http/Controllers/Api/V1/UserAssetController.php:100-121` | ثغرة IDOR تكشف الأصول ثلاثية الأبعاد المدفوعة: يعيد `GET /api/v1/user/assets/products/{product}` روابط التنزيل الموقّعة الدائمة `$file->url` لأي معرّف منتج دون التحقق من ملكية المستخدم. |
| **`SEC-S3A-05`** | **HIGH** | `app/Http/Requests/Api/StoreAvatarRequest.php:21-22`؛ `app/Jobs/DownloadFileJob.php:37-38`؛ `app/Models/File.php:48-51`؛ `app/Http/Controllers/Api/V1/{AvatarController,BuildPackageController}.php` | ثغرة SSRF عبر `file_get_contents($this->url)` غير المحمية في `DownloadFileJob` مع الكتابة في `public/avatars/*.png` و`products/*.glb`؛ روابط موقّعة دائمة بلا انتهاء (`URL::signedRoute`)؛ وإتاحة `AvatarController::download()` و`BuildPackageController` دون مصادقة لأصول غير منشورة أو مدفوعة. |
| **`SEC-S3A-06`** | **HIGH** | `app/Services/CheckoutService.php:84-232`؛ `config/payment-gateway.php:4`؛ `routes/web.php:42-44`؛ `app/Rules/SecureFile.php:79-104`؛ `app/Services/AdminProductService.php:209,245-266` | غياب `DB::transaction`/`lockForUpdate` (سباقات التنفيذ المزدوج)، وتعديل الحالة عبر `GET /checkout/verify` دون مصادقة، ومعرّف تاجر بارسيان افتراضي مضمّن في `config/payment-gateway.php:4`، ومسار `POST /upload` غير مستخدم بسقف 100 ميغابايت لغير المشرفين، وفحص امتداد فقط للأصول ثلاثية الأبعاد وتخطي فحص المحتوى فوق `10MB` في `SecureFile`، وإنشاء مجلدات بصلاحية `0777`. |
| **`SEC-S3A-07`** | **MEDIUM** | `app/Providers/AppServiceProvider.php:31-33`؛ `app/Support/IntendedUrl.php:17`؛ `app/Services/ProductService.php:170-174`؛ `config/cors.php:22-43`؛ `bootstrap/app.php:20-27`؛ `app/Models/User.php:23-46`؛ `.github/workflows/metarang-core.yml:37` | محدّد معدل ميت (`0` مسارات مقيّدة)؛ تجاوز بادئة إعادة التوجيه المفتوحة عبر `str_starts_with`؛ شرط `orWhere` غير مجمّع في `ProductService` يسرّب المسودات والصور الرمزية الخاصة؛ نطاقات CORS تطويرية مع `credentials: true` و`trustProxies('*')`؛ إغفال رموز OAuth من `User::$hidden`؛ توليد `APP_KEY` مؤقت في `docker/entrypoint.sh`؛ وغياب اعتمادية `security-gate` في `ai-spec-gate`. |
| **`TEST-S3A-01`** | **HIGH** | `coverage.xml` (270 كيلوبايت متتبّع)؛ `tests/Feature/CheckoutTest.php`؛ `tests/Unit/Services/CheckoutServiceTest.php` | مسرحية التغطية: يعلن `coverage.xml` تغطية عبارات `100%` (`2,935/2,935`) عبر المحاكاة (`Mocks`) بينما فشل في اكتشاف الثغرات الحرجة الأربع؛ كما تظل `spatie/laravel-permission 6.25` غير مستخدمة. |
| **`PERF-S3A-01`** | **HIGH** | `ProductController`، `CategoryController`، `ProductService`، `AvatarService`، `ReviewService`، `AuthenticateWithOnceBasic`، `app/Parsian/*` | هجمات DoS عبر ترقيم `take`/`per_page` غير محدود، واستعلامات `ORDER BY RAND()` على كامل الجدول، وغياب الفهارس/القيود الفريدة على `transactions.token` و`product_user(product_id, user_id)`، ونداء `User::count()` في كل صفحة مراجعات، وغياب مهل الاتصال لـSSO HTTP وParsian SOAP. |
| **`DEBT-S3A-01`** | **MEDIUM** | `composer.json:8` مقابل `Dockerfile:6`؛ `README.md`؛ `AGENTS.md`؛ `metarang.dna.json` | تعارض PHP `^8.3` مع `8.4` المؤثر على `PUT + FormData`، وتقادم ملف `README` القديم (تمت معالجته في هذه الموجة)، وغياب `AGENTS.md` و`metarang.dna.json`، والاعتماد على مرآة Runflare في `Dockerfile`. |

### ٤.٣ خارطة طريق المعالجة ذات الأولوية في `task-hub` (الملحمة `MR-ALN-06-MARKET`)

| الأولوية | `Task-UID` | المستودعات المستهدفة | معايير القبول الرئيسية | أمر التحقق |
| :---: | :--- | :--- | :--- | :--- |
| **P0** | `MR-S3A-01-PAYMENT-AND-DOWNLOAD-HOTFIX` | `shop-3d-api` | عدم الوثوق بـ`status` العميل في `CheckoutService::verify()`؛ فرض `DB::transaction()` و`lockForUpdate()`؛ نقل التحقق إلى `POST` موثّق/موقّع؛ اشتراط `status=0` في `ProductPolicy::download()`؛ فرض التحقق من الملكية في `UserAssetController::getProduct()`؛ التحول إلى `temporarySignedRoute()`؛ إزالة وتدوير معرّف تاجر بارسيان المضمّن. | `php artisan test tests/Feature/CheckoutTest.php tests/Unit/Services/CheckoutServiceTest.php` |
| **P0** | `MR-S3A-02-UPLOAD-RCE-SSRF-HARDENING` | `shop-3d-api` | فرض القائمة البيضاء `SecureFile` والقرص الخاص على `POST /api/v1/submit-order` والتذاكر؛ حظر تنفيذ `*.php` تحت `/storage/` في `docker/nginx/default.conf`؛ إزالة `POST /upload` غير المستخدم؛ إضافة فحص البايتات السحرية ثلاثية الأبعاد (`.glb`/`.gltf`/`.fbx`/`.ktx2`) والفحص المتدفق فوق 10MB؛ تحصين `DownloadFileJob` ضد SSRF. | `php artisan test tests/Unit/Rules/SecureFileTest.php tests/Feature/SubmitOrderTest.php` |
| **P1** | `MR-S3A-03-AUTH-CORS-THROTTLE-HARDENING` | `shop-3d-api` | ربط `throttle:api` ومحدّدات صارمة؛ إصلاح إعادة التوجيه المفتوحة في `IntendedUrl` عبر `parse_url()`؛ تشفير وإخفاء رموز OAuth للمستخدم وإزالة `role` من `$fillable`؛ إزالة نطاقات CORS التطويرية في الإنتاج؛ إصلاح تسرب `orWhere` في `ProductService` وتقييد الترقيم؛ الإيقاف الفوري عند غياب `APP_KEY`. | `vendor/bin/pint --test && php artisan test` |
| **P1** | `MR-S3A-04-CONTRACT-PARITY-AND-SECURITY-TESTS` | `shop-3d-api` + `shared-contracts` + `shop-3d-web` | مزامنة `shared-contracts/openapi/shop-3d-api/openapi.yaml` (`assetBearerAuth`)؛ مواءمة `composer.json` مع PHP `^8.4` أو تحويل `PUT + FormData` في `shop-3d-web` إلى `POST` مع `_method=PUT`؛ إضافة اختبارات PHPUnit هجومية تغطي `SEC-S3A-01..07` وإزالة `coverage.xml` المتتبّع. | `php artisan test && git diff --exit-code openapi.yaml` |
| **P2** | `MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS` | `shop-3d-api` + `commercial-service` + `shared-contracts` | إصلاح `.github/workflows/metarang-core.yml:37` (`needs: [governance, security-gate]`)؛ استبدال مرآة Runflare والتسميات القديمة في `Dockerfile`؛ إضافة `metarang.dna.json` و`AGENTS.md`؛ تفعيل أو إزالة `spatie/laravel-permission`؛ توصيف مسار محفظة PSC/PSD بجانب Parsian IPG. | `vendor/bin/pint --test && composer test` |

### ٤.٤ أمثلة عملية لاستخدام الواجهة البرمجية (API)

```bash
# ١. تصفّح كتالوج الأصول ثلاثية الأبعاد العام مع الترقيم
curl -sS "https://api.model3d.ir/api/v1/products?per_page=20" \
  -H "Accept: application/json"

# ٢. بدء دفع إتمام الطلب عبر Parsian IPG (جلسة أو رمز Sanctum مصادَق عليه)
curl -sS -X POST "https://api.model3d.ir/api/v1/checkout/payment" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <SANCTUM_TOKEN>"

# ٣. الاستعلام عن جسر أصول العالم ثلاثي الأبعاد لعميل world-3d-client (assetBearerAuth)
curl -sS "https://api.model3d.ir/api/v1/user/assets/categories" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <ASSET_BEARER_TOKEN>"
```

---

## ٥. الأوامر الدقيقة للتثبيت وترحيل قاعدة البيانات والتشغيل والتدقيق والاختبار

تعمل حاويات الإنتاج على **PHP 8.4-FPM (Alpine) + Nginx + MySQL 8.0 + Redis 7.4**. ولأن `shop-3d-web` يرسل طلبات `PUT` خاماً مع `multipart/form-data`، استخدم دائماً **PHP 8.4+** محلياً لضمان توافق `request_parse_body()`.

### ٥.١ سير العمل المحلي (PHP 8.4 + Composer)

```bash
# ١. تثبيت اعتماديات PHP بصورة حتمية
composer install --prefer-dist --no-interaction

# ٢. تهيئة ملف البيئة وتوليد مفتاح التشفير للتطبيق
cp .env.example .env
php artisan key:generate

# ٣. تشغيل ترحيلات MySQL وربط التخزين العام
php artisan migrate
php artisan storage:link

# ٤. تشغيل خادم الواجهة البرمجية محلياً (واجهة Swagger UI على http://127.0.0.1:8000/)
php artisan serve --host=127.0.0.1 --port=8000

# ٥. التحقق من نمط الشيفرة عبر Laravel Pint وتشغيل اختبارات PHPUnit 12 / ParaTest
vendor/bin/pint --test
php artisan test
vendor/bin/paratest
```

### ٥.٢ المكدس الكامل عبر Docker Compose (`PHP 8.4-FPM + Nginx + MySQL 8.0 + Redis 7.4`)

```bash
# ١. بناء وتشغيل storage-init وapp (Nginx + PHP 8.4-FPM) وmysql وredis
docker compose up -d --build

# ٢. التحقق من جاهزية الحاويات (فحص الصحة /up وMySQL وRedis)
docker compose ps

# ٣. تنفيذ ترحيلات قاعدة البيانات وفحص Pint وكامل اختبارات PHPUnit داخل الحاوية
docker compose exec app php artisan migrate --force
docker compose exec app vendor/bin/pint --test
docker compose exec app php artisan test
```

> **ملاحظة حول `composer test`:** تحقّق من قسم `scripts` في `composer.json` قبل تشغيل `composer test` محلياً؛ فعلى الالتزام الأساسي `8e83d14a7d6f` يُعد `php artisan test` و`vendor/bin/phpunit` نقطتي التشغيل القياسيتين للاختبار حتى ربط `composer test` في `MR-S3A-05`.

---

## ٦. مصفوفة إعدادات البيئة ووقت التشغيل

لا تقم أبداً بالتزام ملفات `.env` الحية أو أسرار OAuth أو كلمات مرور قاعدة البيانات أو بيانات تاجر بارسيان. احقن جميع المتغيرات الحساسة عبر مخزن الأسرار في بيئة النشر (`Dokploy` / `Kubernetes Secrets` / `GitHub Actions Secrets`):

| مجموعة المتغيرات | المفاتيح | القيمة الافتراضية / الصيغة | الغرض والملاحظات الأمنية |
| :--- | :--- | :--- | :--- |
| **نواة التطبيق** | `APP_NAME`، `APP_ENV`، `APP_KEY`، `APP_DEBUG`، `APP_URL`، `APP_LOCALE` | `3D RGB`، `production`، `base64:...`، `false`، `https://api.model3d.ir`، `fa` | اضبط `APP_DEBUG=false` ومفتاح `APP_KEY` ثابتاً بطول 32 بايت في الإنتاج (تجنّب التوليد المؤقت في `docker/entrypoint.sh`). |
| **قاعدة بيانات MySQL 8.0** | `DB_CONNECTION`، `DB_HOST`، `DB_PORT`، `DB_DATABASE`، `DB_USERNAME`، `DB_PASSWORD` | `mysql`، `mysql`، `3306`، `3drgb`، `<DB_USER>`، `<DB_PASSWORD>` | المخزن المعاملاتي الرئيسي للمنتجات والطلبات والمعاملات والتذاكر والمراجعات وحقوق `product_user`. |
| **ذاكرة التخزين المؤقت والصفوف والجلسات Redis 7.4** | `REDIS_CLIENT`، `REDIS_HOST`، `REDIS_PORT`، `REDIS_PASSWORD`، `CACHE_STORE`، `SESSION_DRIVER`، `QUEUE_CONNECTION` | `predis`، `redis`، `6379`، `<REDIS_PASSWORD>`، `redis`، `redis`، `redis` | عنوان Docker DNS الداخلي (`redis:6379`) لدعم الجلسات والتخزين المؤقت والمهام المجدولة مثل `DownloadFileJob`. |
| **الواجهة الأمامية وSanctum وCORS** | `FRONTEND_URL`، `SESSION_DOMAIN`، `SANCTUM_STATEFUL_DOMAINS`، `CORS_ALLOWED_ORIGINS` | `https://model3d.ir`، `.model3d.ir`، `model3d.ir,api.model3d.ir`، `https://model3d.ir` | يتحكم بملفات تعريف ارتباط Sanctum عبر النطاقات، ووجهة إعادة توجيه `/callback`، ومصادر CORS (أزل نطاقات `localhost` في الإنتاج؛ `SEC-S3A-07`). |
| **بوابة الدخول الموحد نفق الزمن (SSO)** | `OAUTH_SERVER_URL`، `OAUTH_CLIENT_ID`، `OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com`، `<CLIENT_ID>`، `<CLIENT_SECRET>` | يربط `LoginController` و`AuthenticateWithOnceBasic` بالمستودع `WORLD-OF-METARANG/sso-core`. |
| **بوابة Parsian IPG SOAP** | `PAYMENT_GATEWAY_MERCHANT_ID` | `<PARSIAN_MERCHANT_PIN>` (إلزامي عبر مدير الأسرار) | رمز التاجر المُرسل إلى نقاط نهاية SOAP في `pec.shaparak.ir` (`SalePaymentRequest` / `ConfirmPayment`). يجب تمريره صراحةً دوماً؛ إزالة القيمة المضمّنة مُجدولة في `MR-S3A-01`. |
| **المراقبة وتتبع الأخطاء (Sentry)** | `SENTRY_LARAVEL_DSN`، `SENTRY_TRACES_SAMPLE_RATE`، `LOG_CHANNEL`، `LOG_LEVEL` | `<SENTRY_DSN>`، `0.1`–`1.0`، `stderr`، `info` | يلتقط استثناءات وقت التشغيل وتتبعات أداء SQL وإخفاقات الصفوف دون تسجيل أسرار الدفع أو OAuth. |
| **تخزين Docker والإقلاع** | `DATA_STORAGE_PATH`، `DATA_SITEMAP_PATH`، `RUN_MIGRATIONS`، `FILESYSTEM_DISK` | `/opt/3dmeta/storage/app`، `/opt/3dmeta/sitemap`، `true`، `local` | وحدات تخزين دائمة مملوكة لـ`www-data` (`82:82`) للملفات الثنائية ثلاثية الأبعاد وخرائط الموقع؛ لا تقم أبداً بربط كامل مجلد `storage/`. |

---

## ٧. حوكمة بوابات الجودة والأمان الأربع `ci-actions@v2`

يخضع كل طلب سحب (`Pull Request`) موجّه إلى `main` أو `staging` لملف `.github/workflows/metarang-core.yml` الذي يستدعي `WORLD-OF-METARANG/ci-actions@v2` عبر **٤ بوابات صارمة لا تقبل الاستثناء**:

1. **`governance` (`reusable-pr-governance.yml@v2`):** تفرض معيار `Conventional Commits`، وتوقيع `git commit -s` (DCO)، ومعرّف المواطن الصالح (`HM-\d{4,10}`)، والارتباط بـ`Task-UID` في `WORLD-OF-METARANG/task-hub`، وتحديد مربّعي الموافقة على DCO وترخيص `GNU AGPL-3.0`.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) و`domain-pr-gates`:** تنفّذ تدقيق شيفرة PHP/Laravel (`vendor/bin/pint --test`)، واختبارات PHPUnit، وفحوصات مخطط OpenAPI/JSON، وإلزام نهايات الأسطر `LF`.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** تشغّل فحص الأسرار بـ`Gitleaks`، والتحليل الساكن `Semgrep SAST`، وفحص الثغرات والاعتماديات `Trivy`، وتثبيت إجراءات GitHub الخارجية بتجزئة SHA من 40 محرفاً، وتحظر تماماً أي توجيهات مضمّنة لتجاوز أو كتم ماسحات الأمان والأسرار داخل الشيفرة.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** تتحقق من مطابقة تعديلات طلب السحب لمواصفات المهمة المرتبطة في `task-hub` (`gemini-spec-hard-gate`)، إلى جانب وظيفتي `semantic-release` (عند الدفع إلى `main`) و`issue-guard` (عند أحداث `issues`).

> **ملاحظة تدقيق جنائي نشطة (`MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS`):** يعلن `.github/workflows/metarang-core.yml` حالياً `ai-spec-gate.needs: [governance]` في السطر 37 بدلاً من `[governance, security-gate]` (ما قد يسبب تصادمات حد معدل Gemini `429` مع `security-gate`) كما يمنح صلاحيات `write` عامة على المستوى الأعلى في الأسطر 16–20. أُدرج العنصران للمعالجة في `MR-S3A-05`.

---

## ٨. سير عمل Issue-First في `task-hub` وإسناد نقاط XP

الالتزامات المباشرة على `main` محظورة. تتبع كل مساهمة هندسية أو إصلاح أمني أو مزامنة عقود أو توثيق بروتوكول Issue-First الخاص بـ**عالم متارنغ (ميتافيرس الألوان)** لكسب رصيد موثّق في **سجل نقاط الخبرة XP والسيرة الدولية**:

1. **اختيار مهمة معتمدة:** ابدأ من `Task-UID` نشط في [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) — مثل موجة التوثيق الثالثة [`task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106) (`MR-README-03-WAVE3` والمهمة الفرعية [`shop-3d-api#47`](https://github.com/WORLD-OF-METARANG/shop-3d-api/issues/47))، أو مركز البرنامج [`task-hub#100`](https://github.com/WORLD-OF-METARANG/task-hub/issues/100) (`MR-README-00-INTEL-MESH`)، أو ملحمة المعالجة الأمنية `MR-ALN-06-MARKET` (`MR-S3A-01..05`).
2. **ترتيب المهمة الفرعية قبل الدفع وفحص نطاق الأثر:** قبل دفع أي فرع ميزة، تأكّد من إنشاء المهمة الفرعية في المستودع وتعيينها ووسمها وربطها كمهمة فرعية أصلية (`Sub-Issue`) بـ`task-hub`. راجع `GEMINI.md` و`code-graph/snapshots/repos/shop-3d-api.symbols.json` قبل تعديل أي نقطة نهاية تؤثر على `shop-3d-web` أو `sso-core` أو `shared-contracts` أو `world-3d-client`.
3. **الالتزام بتوقيع DCO والتسليم ثنائي اللغة وتكافؤ اللغات السبع:** وقّع كل التزام عبر `git commit -s`، وحافظ على نهايات أسطر `LF` (`\n`) حصراً، ووثّق المخرجات باللغتين الإنجليزية والفارسية في `docs/tasks/<TASK-UID>/README.md`، وحافظ على تزامن `README.md` مع ملفات `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md`، وأدرج `Task-UID` و`Citizen-ID` و`Closes WORLD-OF-METARANG/shop-3d-api#<issue>` في قالب PR الرباعي ثنائي اللغة. تُوجَّه الإشعارات تلقائياً إلى مجموعة عمل بله `5336516852`.
4. **روابط خزائن الحوكمة الخمس:**
   - **الخزينة ١ — الملف الجنائي الفني (`audit-engine`):** [`audit-engine/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/technical-analysis.json)
   - **الخزينة ٢ — لقطة رموز AST (`code-graph`):** [`code-graph/snapshots/repos/shop-3d-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/shop-3d-api.symbols.json)
   - **الخزينة ٣ — دليل وكيل الذكاء الاصطناعي المعياري (`repo-topology`):** [`repo-topology/topology/agents-guides/shop-3d-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/shop-3d-api.GEMINI.md)
   - **الخزينة ٤ — الميثاق المعماري التنفيذي (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/shop-3d-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/shop-3d-api-charter.md)
   - **الخزينة ٥ — ملف المعرفة GEO للذكاء الاصطناعي (`metarang-media`):** [`metarang-media/geo-dossiers/shop-3d-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/shop-3d-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## مخطط الحوكمة الحي وطوبولوجيا المستودعات وجدول البيانات المركزي

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **الدور المعماري والطبقة:** `shop-3d-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for 3D marketplace catalog, licensing & asset orders | سرویس API فروشگاه دارایی‌ها و مدل‌های سه‌بعدی متارنگ با Laravel
- **مسار التسليم GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **مستودعات مستوى التحكم الحوكمي:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [الدستور الحي `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **المزودون الأعلى (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **المستهلكون الأدنى (أقران `LOCKSTEP`):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server)
- **الخوارزميات الأساسية المسجلة (`GOV-ALGO-10`):** [`ALG-TOK-08`](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/app/Services/CheckoutService.php#L16-L16) (class CheckoutService) · [السجل المركزي](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **جدول Google المركزي ذو 10 علامات تبويب (روابط مباشرة للتعليق):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
