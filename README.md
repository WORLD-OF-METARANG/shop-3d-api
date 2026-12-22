<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | f92900821b98 -->
<div itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / shop-3d-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/shop-3d-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, MySQL 8, Redis 7, OpenAPI 3.1" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="en-US" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Official Languages (7/7):** [English](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ja.md)

> **Architectural Role (`backend-distributed` · `REPO-022`):** Official Laravel 13.46 / PHP 8.4-FPM 3D Digital Asset Marketplace Backend (`model3d.ir` / 3D RGB) powering catalog discovery, chunked 3D file uploads (`.glb`, `.gltf`, `.fbx`, `.bin`), Parsian IPG SOAP checkout, citizen order/ticket portals, and 3D world asset bridges across **69 OpenAPI 3.1.0 paths / 91 operations** for `shop-3d-web` and `world-3d-client`.
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `shop-3d-api` (`REPO-022`)

Official headless 3D Digital Asset Marketplace API backend for the 40-repository **WORLD-OF-METARANG** open-source metaverse ecosystem (`GNU AGPL-3.0-only`), built on **Laravel 13.46**, **PHP 8.4-FPM + Nginx**, **Laravel Sanctum 4.3**, **MySQL 8.0**, **Redis 7.4**, **Pion Chunk Upload**, and **Parsian IPG SOAP**.

> **Documentation Provenance Notice:** This canonical README replaces the obsolete legacy `iranpsc/3drgb` README (which inaccurately referenced a Blade/Livewire UI, PHP 8.1, and an MIT license). All architectural facts, symbol inventories, contract drift measurements, and security audit findings below are verified directly against baseline commit `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (`origin/main`) under `AUDIT-v2026.12.19-R3`.

---

## 1. Architectural Role & 4D Governance Taxonomy

`WORLD-OF-METARANG/shop-3d-api` (`REPO-022`) serves as the headless commerce, 3D binary storage, and fulfillment backend for the MetaRang 3D Asset Marketplace (`model3d.ir` / `api.model3d.ir`). The storefront presentation layer was decoupled into `WORLD-OF-METARANG/shop-3d-web` (Next.js 16), while `shop-3d-api` retains the REST `/api/v1` API surface, Swagger/OpenAPI documentation (`/`, `/docs/openapi.yaml`), **Time-Tunnel SSO** OAuth callback handling (`/auth/*`), signed binary downloads (`/download/{file}`), and Parsian IPG SOAP gateway callbacks (`/callback`).

| Governance Dimension | Verified Ground-Truth Value | Canonical Evidence Source |
| :--- | :--- | :--- |
| **Repository ID & Slug** | `REPO-022` · `WORLD-OF-METARANG/shop-3d-api` (`world-of-metarang/shop-3d-api`, composer `laravel/laravel`) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 1 — Science Branch** | `backend-distributed` | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 2 — Execution Plane** | `Backend-Go-Laravel` (`laravel13-php84-3d-marketplace-api`) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 3 — Criticality Tier** | `Tier-2-Core-Domain` | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 4 — Audit Version & Readiness** | `AUDIT-v2026.12.19-R3` · **`89%`** Audit Readiness Score | `audit-engine` Forensic Vault |
| **Baseline Commit SHA (`origin/main`)** | `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (`v1.0.63` · Laravel `13.46.0`) | `git rev-parse origin/main` |
| **Codebase Footprint** | **`330`** tracked files · **`15,791`** non-test code LOC (`22,713` total LOC) across **`234`** modules | Direct AST & git scan |
| **Indexed Symbols & API Surface** | **`653`** exported/indexed AST symbols · **`69`** OpenAPI 3.1.0 paths / **`91`** operations | `code-graph/snapshots/repos/shop-3d-api.symbols.json` |
| **Automated Test Suite** | **`49`** PHPUnit 12 test files · **`290`** test cases (`6,922` test LOC; see `TEST-S3A-01` coverage caveat) | Direct test suite audit |
| **License & Code Ownership** | `GNU AGPL-3.0-only` · Global CODEOWNER `@hosseinqadiri` (note: `composer.json` still lists `MIT`, tracked in `DEBT-S3A-01`) | `LICENSE`, `.github/CODEOWNERS` |
| **Atomic-Lock Peers** | `shop-3d-web`, `sso-core`, `shared-contracts`, `world-3d-client`, `ci-actions` | Cross-repo dependency mesh |
| **Consumed Ecosystem Domains** | `model3d.ir`, `api.model3d.ir`, `accounts.irpsc.com`, `pec.shaparak.ir` | `technical-analysis.json` |
| **Mapped Bale Working Group** | `repo:shop-3d-api` (`team_chat_id: 5336516852`) | `github-bale-router/kv-seed.json` |

---

## 2. Cross-Repository Architecture & Execution Flows

`shop-3d-api` sits at the intersection of the Next.js storefront (`shop-3d-web`), 3D world runtime consumers (`world-3d-client`), **Time-Tunnel SSO** (`sso-core` at `accounts.irpsc.com`), local/public asset storage, and the Parsian Internet Payment Gateway (`pec.shaparak.ir`).

### 2.1 Cross-Repository Topology & Blast-Radius Graph

```mermaid
flowchart LR
    subgraph Consumers["Storefront & 3D World Clients"]
        WEB["shop-3d-web (Next.js 16)<br/>72 API Calls (4 Raw PUT+FormData)"]
        W3D["world-3d-client / External<br/>/api/v1/user/assets/* · /build-package"]
    end

    subgraph ShopAPI["shop-3d-api (Laravel 13 · PHP 8.4 · REPO-022)"]
        ROUTES["routes/api.php (/api/v1)<br/>69 Paths · 91 Operations (0 Throttle)"]
        CHK["CheckoutService (No DB::transaction)<br/>Parsian IPG SOAP · 0 PSC/PSD Rail"]
        UPL["FileUploadController + SecureFile<br/>SubmitOrderService + DownloadFileJob"]
        DL["File::getUrlAttribute()<br/>Permanent Signed URLs (/download/{file})"]
    end

    subgraph Upstream["Auth, Storage & Gateway"]
        SSO["sso-core (OAuth + /api/user)"]
        MYSQL["MySQL 8.0 + Redis 7.4"]
        DISK["Local Disk + Public /storage<br/>(Nginx *.php Exposed!)"]
        PARS["Parsian IPG (pec.shaparak.ir)"]
        SC["shared-contracts<br/>openapi/shop-3d-api (36B Drift)"]
    end

    WEB --> ROUTES
    W3D --> ROUTES
    ROUTES --> CHK & UPL & DL
    ROUTES --> SSO
    CHK --> PARS
    CHK & UPL --> MYSQL
    UPL --> DISK
    SC -. "basicAuth vs assetBearerAuth" .-> ROUTES
```

### 2.2 Operational Execution Sequence (Parsian IPG Checkout & Asset Fulfillment)

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Citizen Buyer (shop-3d-web)
    participant API as shop-3d-api (Laravel 13)
    participant DB as MySQL 8.0
    participant Parsian as Parsian IPG SOAP (pec.shaparak.ir)

    Buyer->>API: POST /api/v1/checkout/payment (auth:sanctum)
    API->>DB: Create Order (status=-1) + Transaction (No TX Lock)
    API->>Parsian: SalePaymentRequest (SOAP)
    Parsian-->>API: Payment Token
    API-->>Buyer: Redirect to Parsian Gateway
    Parsian->>API: POST /callback (unverified params) -> 302 FRONTEND_URL/verify
    Buyer->>API: GET /api/v1/checkout/verify?Token=...&status=...
    API->>Parsian: ConfirmPayment (SOAP)
    Note over API,DB: CRITICAL SEC-S3A-01: On failure, writes untrusted query status (e.g. 0) to Order/Transaction!
    API->>DB: Update Order & Transaction + Fulfill product_user (No lockForUpdate)
    API-->>Buyer: Order JSON + Permanent Signed Download URLs (/download/{file})
```

---

## 3. Codebase Anatomy, Endpoint Groups & Exported Symbols

All `234` non-test source and configuration modules on baseline `8e83d14a7d6f` were AST-indexed (`653` exported symbols). Runtime dependencies include `laravel/framework ^13.0`, `laravel/sanctum ^4.0`, `pion/laravel-chunk-upload ^1.6`, `maatwebsite/excel ^3.1`, `predis/predis ^3.7.1`, `sentry/sentry-laravel ^4.27`, `spatie/laravel-sitemap ^8.0`, `guzzlehttp/guzzle ^7.15.2`, and `spatie/laravel-permission ^6.25` (installed but unused).

### 3.1 Complete Endpoint Groups (`routes/api.php` — 69 Paths / 91 Operations + `routes/web.php`)

| Endpoint Group | Route Prefix & Auth Middleware | Representative Endpoints & Operations | Primary Controllers |
| :--- | :--- | :--- | :--- |
| **Storefront Catalog & Discovery** | `/api/v1` (Public, optional Sanctum context) | `GET /products`, `GET /products/store-filters`, `GET /products/{sku}`, `GET /products/{sku}/reviews`, `GET /categories`, `GET /categories/popular`, `GET /categories/top-level`, `GET /categories/{slug}`, `GET /tags/{slug}/products`, `GET /avatars`, `GET /avatars/{avatar}`, `GET /avatars/{avatar}/download`, `GET /build-package` | `ProductController`, `CategoryController`, `TagController`, `AvatarController`, `BuildPackageController` |
| **Session Auth & Reviews** | `/api/v1` (`auth:sanctum`) | `GET /user`, `POST /logout`, `POST /products/{sku}/reviews`, `PUT /reviews/{review}`, `POST /reviews/{review}/replies`, `PUT /review-replies/{reply}` | `AuthController`, `ProductController` |
| **Cart & Checkout / IPG** | `/api/v1` (Public cart + `auth:sanctum` pay + public `verify`) | `GET/POST/PUT/DELETE /cart/{product?}`, `GET /checkout`, `POST /checkout/account`, `POST /checkout/payment`, `POST /orders/{order}/pay`, `GET /checkout/verify` | `CartController`, `CheckoutController` |
| **Citizen Account Portal** | `/api/v1/user` (`auth:sanctum`, `verified`) | `GET /dashboard`, `GET /profile`, `PUT /profile`, `GET /orders`, `GET /orders/{order}`, `GET /avatars`, `POST /avatars` | `UserDashboardController`, `UserProfileController`, `UserOrderController`, `UserAvatarController` |
| **Support Tickets** | `/api/v1/tickets` (`auth:sanctum`, `verified`) | `GET/POST /`, `GET/PUT/DELETE /{ticket}`, `POST /{ticket}/responses`, `GET /{ticket}/attachment`, `GET /{ticket}/responses/{response}/attachment` | `TicketController` |
| **Public Custom Orders & Contact** | `/api/v1` (Public, unthrottled) | `POST /contact-us`, `POST /submit-order` (custom 3D order attachment intake — see `SEC-S3A-03`) | `ContactController`, `SubmitOrderController` |
| **Admin Management Plane** | `/api/v1/admin` (`auth:sanctum`, `verified`, `admin`) | `GET /dashboard`, `/products` CRUD + `form-data`, `import`, `upload`, `temp-uploads/discard`, `DELETE /products/{product}/{images,files}/{id}`, `/categories` CRUD + `form-data`, `/tags`, `/attributes`, `/reviews` & replies moderation, `GET /users`, `GET /orders/{order?}`, `GET /contact-messages` | `AdminDashboardController`, `AdminProductController`, `AdminCategoryController`, `AdminTagController`, `AdminAttributeController`, `AdminReviewController`, `AdminUserController`, `AdminSubmitOrderController`, `AdminContactMessageController` |
| **3D World Asset Bridge** | `/api/v1/user/assets` (`AuthenticateWithOnceBasic`) | `GET /categories`, `GET /categories/{category}`, `GET /products/{product}` (see `SEC-S3A-04`), `GET /search`, `GET /avatars`, `GET /avatars/{avatar}` | `UserAssetController` |
| **Backend Web & Signed Downloads** | `/` (`routes/web.php`) | `GET /` (Swagger UI), `GET /docs/openapi.yaml`, `GET /auth/{register,redirect,callback}`, `POST /logout`, `GET /download/{file}` (`signed`), `POST /upload` (`auth`), `POST /callback` (Parsian cross-site POST forwarder) | `ApiDocumentationController`, `LoginController`, `RegisterController`, `FileUploadController` |

### 3.2 Key Source Modules & Exported Symbols

| Module Path | LOC | Layer | Key Exported Symbols | Architectural Responsibility |
| :--- | :---: | :--- | :--- | :--- |
| `openapi.yaml` | 1,822 | Contract | OpenAPI `3.1.0` (`69` paths / `91` ops) | Canonical local API schema served at `/docs/openapi.yaml` with `assetBearerAuth` on `/user/assets/*`. |
| `app/Models/Product.php` | 329 | Model | `Product`, `setDelevileryTimeAttribute`, `setSlugAttribute`, `getIsFreeAttribute`, `getUrlAttribute`, `toSitemapTag`, `scopeCreatedByAdmin`, `category`, `images`, `files` | Core 3D asset entity with pricing, free-flag computation, sitemap hooks, and file/image relations. |
| `app/Services/CheckoutService.php` | 278 | Service | `CheckoutService`, `state`, `accountRedirect`, `initiatePayment`, `verify`, `initiateOrderRepayment` | Orchestrates order creation, Parsian SOAP payment initiation, verification, and `product_user` fulfillment (`SEC-S3A-01`, `SEC-S3A-06`). |
| `app/Services/AdminProductService.php` | 268 | Service | `AdminProductService`, `paginate`, `find`, `nextSku`, `formData`, `store`, `update`, `delete`, `removeImage`, `removeFile`, `import`, `discardTempUpload` | Admin catalog lifecycle, Excel import orchestration, temp chunked upload finalization, and media cleanup. |
| `app/Http/Controllers/Api/V1/UserAssetController.php` | 255 | Controller | `UserAssetController`, `getCategories`, `getCategoryProducts`, `getProduct`, `search`, `getAvatars`, `getAvatar` | Programmatic 3D asset catalog & download bridge for `world-3d-client` (`SEC-S3A-04`). |
| `app/Imports/ProductImport.php` | 225 | Import | `ProductImport`, `array`, `chunkSize` | Maatwebsite Excel batch importer dispatching remote asset downloads (`DownloadFileJob`). |
| `app/Services/ProductService.php` | 212 | Service | `ProductService`, `list`, `latestProducts`, `findBySku`, `similarProducts`, `paginateForCategory`, `paginateForTag` | Storefront product listing, filtering, category/tag pagination, and related items (`SEC-S3A-07`, `PERF-S3A-01`). |
| `app/Http/Controllers/Api/V1/ProductController.php` | 168 | Controller | `ProductController`, `index`, `show`, `reviews`, `storeReview`, `updateReview`, `storeReviewReply`, `updateReviewReply`, `storeFilters` | Public catalog queries and authenticated review/reply workflows. |
| `app/Models/Category.php` | 160 | Model | `Category`, `getUrlAttribute`, `getBreadcrumbAttribute`, `toSitemapTag`, `parent`, `children`, `products`, `image` | Hierarchical taxonomy for 3D categories and breadcrumb resolution. |
| `app/Models/User.php` | 156 | Model | `User`, `role`, `hasRole`, `orders`, `transactions`, `products`, `hasPurchased`, `tickets`, `hasReviewed` | Citizen identity model storing Sanctum tokens, string role field, and purchase relationships (`SEC-S3A-07`). |
| `app/Services/CartService.php` | 151 | Service | `CartService`, `items`, `snapshot`, `add`, `update`, `remove`, `clear` | Session/user shopping cart state and subtotal calculation. |
| `app/Http/Controllers/FileUploadController.php` | 148 | Controller | `FileUploadController`, `upload` | Pion chunked upload handler for large 3D archives and models (`SEC-S3A-06`). |
| `app/Http/Controllers/Api/V1/AdminProductController.php` | 144 | Controller | `AdminProductController`, `index`, `formData`, `store`, `show`, `update`, `destroy`, `import`, `destroyImage`, `destroyFile`, `upload`, `discardTempUpload` | REST admin product CRUD and chunked file ingestion endpoints. |
| `app/Rules/SecureFile.php` | 136 | Validation | `SecureFile`, `validate` | File upload validator with extension-only checks for `.glb`/`.gltf`/`.fbx`/`.bin` and `>=10MB` scan skip (`SEC-S3A-06`). |
| `app/Services/TicketService.php` | 126 | Service | `TicketService`, `paginateForUser`, `store`, `show`, `update`, `delete`, `respond`, `downloadAttachment`, `downloadResponseAttachment` | Citizen support ticket CRUD, staff responses, and private attachment streaming. |
| `app/Http/Controllers/Auth/LoginController.php` | 120 | Controller | `LoginController`, `redirect`, `callback`, `logout` | **Time-Tunnel SSO** OAuth authorization flow against `accounts.irpsc.com`. |
| `app/Parsian/{Parsian,Request,RequestResponse}.php` | 309 | Gateway | `Parsian`, `Request::send`, `RequestResponse::{success,token,url,redirect}` | Native SOAP client wrapping Parsian IPG `SalePaymentRequest` and `ConfirmPayment`. |
| `app/Models/{Order,File}.php` & `app/Policies/ProductPolicy.php` | 210+ | Authz / Domain | `Order::isPaid`, `File::getUrlAttribute`, `ProductPolicy::download` | Paid-order determination, permanent signed URL generation, and download authorization (`SEC-S3A-01`, `SEC-S3A-02`, `SEC-S3A-05`). |
| `app/Jobs/DownloadFileJob.php` | 60+ | Queue Job | `DownloadFileJob`, `handle` | Background URL fetcher writing remote images/GLBs to storage (`SEC-S3A-05` SSRF). |

---

## 4. Contracts, Security Audit Findings & Remediation Roadmap

### 4.1 Cross-Repository Contract Verification Matrix

| Contract / Integration Domain | Verified Ground-Truth State (`8e83d14a7d6f`) | Parity / Risk Status |
| :--- | :--- | :---: |
| **`openapi.yaml` vs `shared-contracts`** | Local `openapi.yaml` (OpenAPI 3.1.0, `69` paths / `91` ops) defines `assetBearerAuth` on `/user/assets/*`, while `shared-contracts/openapi/shop-3d-api/openapi.yaml` retains stale `basicAuth` with contradictory bearer/JWT metadata (**36B drift across 8 hunks**). | **DRIFT (`MR-S3A-04`)** |
| **`shop-3d-web` (Next.js 16) Parity** | All **72** storefront/auth/cart/checkout/user/ticket/admin calls in `shop-3d-web/lib/*` match `routes/api.php`. **Portability Hazard:** `shop-3d-web` sends raw HTTP `PUT` with `multipart/form-data` on 4 endpoints (admin products, admin categories, user profile, tickets), which requires **PHP 8.4** `request_parse_body()` even though `composer.json` declares `php: ^8.3`. | **PHP 8.4 Required** |
| **Payment Rail (Parsian IPG vs PSC/PSD)** | Fiat **Parsian IPG SOAP** (`pec.shaparak.ir`) only; **`0` PSC/PSD wallet rails** exist today. `CheckoutService` has `0` `DB::transaction()` / `lockForUpdate()` calls, exposes state-mutating `GET /checkout/verify`, writes untrusted query `status` on SOAP failure, and `config/payment-gateway.php:4` ships a hardcoded default merchant ID fallback. | **CRITICAL (`MR-S3A-01`, `MR-S3A-05`)** |
| **3D Asset Upload & Download Controls** | `POST /api/v1/submit-order` accepts unauthenticated arbitrary files on the public disk while `docker/nginx/default.conf` allows `*.php` execution under `/storage/`; `ProductPolicy::download()` omits `where('status', 0)`; `UserAssetController::getProduct()` lacks ownership checks; `File::getUrlAttribute()` issues permanent non-expiring signed URLs. | **CRITICAL (`MR-S3A-01`, `MR-S3A-02`)** |
| **RBAC, CORS & Rate Limiting** | `spatie/laravel-permission 6.25` is installed but completely unused (string `User::$role` is used instead); `RateLimiter::for('api')` is dead code (`0` routes throttled); `config/cors.php` hardcodes localhost/dev origins with `supports_credentials: true`; `trustProxies('*')`; `User::$hidden` omits plaintext `access_token`/`refresh_token`. | **HARDENING (`MR-S3A-03`)** |

### 4.2 Forensic Security, Test & Performance Findings (`AUDIT-v2026.12.19-R3`)

All pre-existing `origin/main` vulnerabilities are transparently recorded below as governed `task-hub` remediation items (no production code is altered during documentation waves, and no literal credentials or merchant IDs are exposed):

| Finding ID | Severity | Source Location | Verified Forensic Observation |
| :--- | :---: | :--- | :--- |
| **`SEC-S3A-01`** | **CRITICAL** | `app/Services/CheckoutService.php:135, 157-164`; `app/Models/Order.php:104-107` | Zero-cost payment bypass: on failed Parsian SOAP verification, `CheckoutService::verify()` persists the client-controlled query parameter `status` (e.g., `status=0`) into `transactions.status` and `orders.status`, marking unpaid orders paid (`Order::isPaid() === true`) and unlocking paid 3D downloads. |
| **`SEC-S3A-02`** | **CRITICAL** | `app/Policies/ProductPolicy.php:39-44`; `app/Http/Resources/ProductResource.php:15, 67` | Zero-cost paid 3D asset download bypass: `ProductPolicy::download()` checks `$user->orders()->whereHas('products', ...)->exists()` without `where('status', 0)`, allowing any unpaid checkout order to unlock permanent signed download URLs on `GET /api/v1/products/{sku}`. |
| **`SEC-S3A-03`** | **CRITICAL** | `app/Http/Requests/Api/StoreSubmitOrderRequest.php:44`; `app/Services/SubmitOrderService.php:24`; `docker/nginx/default.conf:23-34` | Unauthenticated arbitrary file upload to public webroot (RCE / Stored XSS): `POST /api/v1/submit-order` lacks MIME/extension validation and writes to the `public` disk (`/storage/attachments/`), while Nginx executes `*.php` under `/var/www/html/public` without denying `/storage/`. |
| **`SEC-S3A-04`** | **CRITICAL** | `app/Http/Controllers/Api/V1/UserAssetController.php:100-121` | IDOR exposing paid 3D assets: `GET /api/v1/user/assets/products/{product}` returns permanent signed `$file->url` download links for any product ID without verifying user ownership. |
| **`SEC-S3A-05`** | **HIGH** | `app/Http/Requests/Api/StoreAvatarRequest.php:21-22`; `app/Jobs/DownloadFileJob.php:37-38`; `app/Models/File.php:48-51`; `app/Http/Controllers/Api/V1/{AvatarController,BuildPackageController}.php` | SSRF via unguarded `file_get_contents($this->url)` in `DownloadFileJob` writing to `public/avatars/*.png` and `products/*.glb`; permanent non-expiring signed URLs (`URL::signedRoute`); unauthenticated `AvatarController::download()` and `BuildPackageController` exposing paid/unpublished assets. |
| **`SEC-S3A-06`** | **HIGH** | `app/Services/CheckoutService.php:84-232`; `config/payment-gateway.php:4`; `routes/web.php:42-44`; `app/Rules/SecureFile.php:79-104`; `app/Services/AdminProductService.php:209,245-266` | Zero `DB::transaction`/`lockForUpdate` (double-fulfillment races), unauthenticated state-mutating `GET /checkout/verify`, hardcoded default Parsian merchant ID fallback in `config/payment-gateway.php:4`, unused non-admin 100 MB `POST /upload` route, extension-only 3D checks + `>=10MB` content-scan skip in `SecureFile`, and `0777` upload directory creation. |
| **`SEC-S3A-07`** | **MEDIUM** | `app/Providers/AppServiceProvider.php:31-33`; `app/Support/IntendedUrl.php:17`; `app/Services/ProductService.php:170-174`; `config/cors.php:22-43`; `bootstrap/app.php:20-27`; `app/Models/User.php:23-46`; `.github/workflows/metarang-core.yml:37` | Dead rate limiter (`0` throttled routes); open redirect prefix bypass (`str_starts_with`); ungrouped `orWhere` in `ProductService` leaking draft products and private avatars; dev CORS origins with `credentials: true` and `trustProxies('*')`; plaintext OAuth tokens omitted from `User::$hidden`; ephemeral `APP_KEY` fallback in `docker/entrypoint.sh`; `ai-spec-gate` missing `security-gate` dependency. |
| **`TEST-S3A-01`** | **HIGH** | `coverage.xml` (270 KB tracked); `tests/Feature/CheckoutTest.php`; `tests/Unit/Services/CheckoutServiceTest.php` | Coverage theater: tracked `coverage.xml` reports `100%` (`2,935/2,935`) statement coverage via mocked services while missing all 4 CRITICAL security bypasses; `spatie/laravel-permission 6.25` remains unused. |
| **`PERF-S3A-01`** | **HIGH** | `ProductController`, `CategoryController`, `ProductService`, `AvatarService`, `ReviewService`, `AuthenticateWithOnceBasic`, `app/Parsian/*` | Unbounded `take`/`per_page` pagination DoS, full-table `ORDER BY RAND()` queries, missing `UNIQUE`/indexes on `transactions.token` and `product_user(product_id, user_id)`, full `User::count()` on every review page, and missing HTTP/SOAP timeouts. |
| **`DEBT-S3A-01`** | **MEDIUM** | `composer.json:8` vs `Dockerfile:6`; `README.md`; `AGENTS.md`; `metarang.dna.json` | PHP `^8.3` vs `8.4` mismatch affecting `PUT + FormData`, stale legacy README metadata (resolved by this wave), missing `AGENTS.md` / `metarang.dna.json`, and Runflare mirror dependency in `Dockerfile`. |

### 4.3 Prioritized `task-hub` Remediation Roadmap (Epic `MR-ALN-06-MARKET`)

| Priority | `Task-UID` | Target Repo(s) | Key Acceptance Criteria | Verification Command |
| :---: | :--- | :--- | :--- | :--- |
| **P0** | `MR-S3A-01-PAYMENT-AND-DOWNLOAD-HOTFIX` | `shop-3d-api` | Reject untrusted `status` in `CheckoutService::verify()`; enforce `DB::transaction()` + `lockForUpdate()`; move verify to authenticated/signed `POST`; require `status=0` in `ProductPolicy::download()`; enforce ownership in `UserAssetController::getProduct()`; migrate to `temporarySignedRoute()`; purge & rotate hardcoded Parsian merchant ID fallback. | `php artisan test tests/Feature/CheckoutTest.php tests/Unit/Services/CheckoutServiceTest.php` |
| **P0** | `MR-S3A-02-UPLOAD-RCE-SSRF-HARDENING` | `shop-3d-api` | Apply `SecureFile` allowlist + private disk storage on `POST /api/v1/submit-order` and tickets; block `*.php` under `/storage/` in `docker/nginx/default.conf`; remove unused `POST /upload`; enforce 3D magic-byte validation (`.glb`/`.gltf`/`.fbx`/`.ktx2`) & streaming scan `>10MB`; harden `DownloadFileJob` against SSRF. | `php artisan test tests/Unit/Rules/SecureFileTest.php tests/Feature/SubmitOrderTest.php` |
| **P1** | `MR-S3A-03-AUTH-CORS-THROTTLE-HARDENING` | `shop-3d-api` | Wire `throttle:api` and strict endpoint limiters; fix `IntendedUrl` open redirect via `parse_url()`; encrypt & hide `User` OAuth tokens and remove `role` from `$fillable`; strip dev CORS origins in production; fix `ProductService` `orWhere` leak and cap pagination; fail fast on empty `APP_KEY`. | `vendor/bin/pint --test && php artisan test` |
| **P1** | `MR-S3A-04-CONTRACT-PARITY-AND-SECURITY-TESTS` | `shop-3d-api` + `shared-contracts` + `shop-3d-web` | Sync `shared-contracts/openapi/shop-3d-api/openapi.yaml` (`assetBearerAuth`); align `composer.json` to PHP `^8.4` or migrate `shop-3d-web` `PUT + FormData` to `POST` with `_method=PUT`; add adversarial PHPUnit tests for `SEC-S3A-01..07` and remove tracked `coverage.xml`. | `php artisan test && git diff --exit-code openapi.yaml` |
| **P2** | `MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS` | `shop-3d-api` + `commercial-service` + `shared-contracts` | Fix `.github/workflows/metarang-core.yml:37` (`needs: [governance, security-gate]`); replace Runflare mirror & legacy labels in `Dockerfile`; add `metarang.dna.json` & `AGENTS.md`; wire or remove unused `spatie/laravel-permission`; specify PSC/PSD wallet rail alongside Parsian IPG. | `vendor/bin/pint --test && composer test` |

### 4.4 API Usage Snippets

```bash
# 1. Browse public 3D catalog with filters
curl -sS "https://api.model3d.ir/api/v1/products?per_page=20" \
  -H "Accept: application/json"

# 2. Initiate Parsian IPG checkout payment (Sanctum authenticated session/token)
curl -sS -X POST "https://api.model3d.ir/api/v1/checkout/payment" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <SANCTUM_TOKEN>"

# 3. Query 3D World Asset Bridge for world-3d-client (assetBearerAuth)
curl -sS "https://api.model3d.ir/api/v1/user/assets/categories" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <ASSET_BEARER_TOKEN>"
```

---

## 5. Exact Install, Migrate, Serve, Lint & Test Commands

Production containers run **PHP 8.4-FPM (Alpine) + Nginx + MySQL 8.0 + Redis 7.4**. Because `shop-3d-web` sends raw `PUT` with `multipart/form-data`, always run **PHP 8.4+** locally to guarantee `request_parse_body()` compatibility.

### 5.1 Local PHP 8.4 + Composer Workflow

```bash
# 1. Install PHP dependencies deterministically
composer install --prefer-dist --no-interaction

# 2. Initialize environment and application encryption key
cp .env.example .env
php artisan key:generate

# 3. Run MySQL database migrations and link public storage
php artisan migrate
php artisan storage:link

# 4. Serve API locally (Swagger UI at http://127.0.0.1:8000/)
php artisan serve --host=127.0.0.1 --port=8000

# 5. Enforce Laravel Pint code style & run PHPUnit 12 / ParaTest suites
vendor/bin/pint --test
php artisan test
vendor/bin/paratest
```

### 5.2 Docker Compose Full Stack (`PHP 8.4-FPM + Nginx + MySQL 8.0 + Redis 7.4`)

```bash
# 1. Build and start storage-init, app (Nginx + PHP 8.4-FPM), mysql, and redis
docker compose up -d --build

# 2. Verify container health (/up healthcheck, MySQL ping, Redis ping)
docker compose ps

# 3. Execute database migrations, Pint lint check, and full PHPUnit suite inside the container
docker compose exec app php artisan migrate --force
docker compose exec app vendor/bin/pint --test
docker compose exec app php artisan test
```

> **Note on `composer test`:** Verify `composer.json` scripts before invoking `composer test` locally; on baseline `8e83d14a7d6f`, `php artisan test` and `vendor/bin/phpunit` are the canonical test entrypoints until `composer test` is wired under `MR-S3A-05`.

---

## 6. Environment & Runtime Configuration Matrix

Never commit live `.env` files, OAuth secrets, database passwords, or Parsian merchant credentials. Inject all sensitive variables via your deployment secret store (Dokploy / Kubernetes Secrets / GitHub Actions Secrets):

| Variable Group | Keys | Default / Format | Purpose & Security Notes |
| :--- | :--- | :--- | :--- |
| **Application Core** | `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_LOCALE` | `3D RGB`, `production`, `base64:...`, `false`, `https://api.model3d.ir`, `fa` | Set `APP_DEBUG=false` and a persistent 32-byte `APP_KEY` in production (avoid ephemeral runtime generation in `docker/entrypoint.sh`). |
| **MySQL 8.0 Database** | `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | `mysql`, `mysql`, `3306`, `3drgb`, `<DB_USER>`, `<DB_PASSWORD>` | Primary transactional store for products, orders, transactions, tickets, reviews, and `product_user` entitlements. |
| **Redis 7.4 Cache / Queue / Session** | `REDIS_CLIENT`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `CACHE_STORE`, `SESSION_DRIVER`, `QUEUE_CONNECTION` | `predis`, `redis`, `6379`, `<REDIS_PASSWORD>`, `redis`, `redis`, `redis` | Internal Docker DNS (`redis:6379`) backing sessions, caches, and queued jobs such as `DownloadFileJob`. |
| **Frontend, Sanctum & CORS** | `FRONTEND_URL`, `SESSION_DOMAIN`, `SANCTUM_STATEFUL_DOMAINS`, `CORS_ALLOWED_ORIGINS` | `https://model3d.ir`, `.model3d.ir`, `model3d.ir,api.model3d.ir`, `https://model3d.ir` | Controls cross-domain Sanctum stateful cookies, `/callback` redirect target, and CORS origins (strip `localhost` entries in production; see `SEC-S3A-07`). |
| **Time-Tunnel SSO (OAuth)** | `OAUTH_SERVER_URL`, `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com`, `<CLIENT_ID>`, `<CLIENT_SECRET>` | Binds `LoginController` and `AuthenticateWithOnceBasic` to `WORLD-OF-METARANG/sso-core`. |
| **Parsian IPG SOAP Gateway** | `PAYMENT_GATEWAY_MERCHANT_ID` | `<PARSIAN_MERCHANT_PIN>` (required via secret manager) | Merchant PIN passed to `pec.shaparak.ir` SOAP endpoints (`SalePaymentRequest` / `ConfirmPayment`). Always override explicitly; hardcoded fallback removal is tracked in `MR-S3A-01`. |
| **Observability (Sentry)** | `SENTRY_LARAVEL_DSN`, `SENTRY_TRACES_SAMPLE_RATE`, `LOG_CHANNEL`, `LOG_LEVEL` | `<SENTRY_DSN>`, `0.1`–`1.0`, `stderr`, `info` | Captures runtime exceptions, SQL performance traces, and queue failures without logging payment/OAuth secrets. |
| **Docker Storage & Boot** | `DATA_STORAGE_PATH`, `DATA_SITEMAP_PATH`, `RUN_MIGRATIONS`, `FILESYSTEM_DISK` | `/opt/3dmeta/storage/app`, `/opt/3dmeta/sitemap`, `true`, `local` | Durable host volumes owned by `www-data` (`82:82`) for 3D binaries and generated sitemaps; never mount all of `storage/`. |

---

## 7. Zero-Override 4-Gate `ci-actions@v2` Governance

Every Pull Request targeting `main` or `staging` is governed by `.github/workflows/metarang-core.yml` invoking `WORLD-OF-METARANG/ci-actions@v2` across **4 mandatory Zero-Override Hard Gates**:

1. **`governance` (`reusable-pr-governance.yml@v2`):** Enforces Conventional Commits, `git commit -s` DCO Sign-Off, valid `Citizen-ID` (`HM-\d{4,10}`), linked `WORLD-OF-METARANG/task-hub` `Task-UID`, and checked DCO / `GNU AGPL-3.0` license boxes.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) & `domain-pr-gates`:** Executes PHP/Laravel linting (`vendor/bin/pint --test`), PHPUnit test verification, OpenAPI/JSON schema checks, and LF line-ending enforcement.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** Runs Gitleaks secret scanning, Semgrep SAST, Trivy dependency/CVE scanning, 40-character Commit SHA pinning validation for third-party GitHub Actions, and strictly forbids inline static-analysis or secret-scanner suppression directives.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** Validates specification alignment of the Pull Request diff against the linked `task-hub` issue (`gemini-spec-hard-gate`), alongside `semantic-release` (on `push` to `main`) and `issue-guard` (on `issues`).

> **Active Forensic Audit Note (`MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS`):** `.github/workflows/metarang-core.yml` currently declares `ai-spec-gate.needs: [governance]` on line 37 instead of `[governance, security-gate]` (which can trigger concurrent Gemini `429` collisions with `security-gate`) and sets broad top-level `write` permissions on lines 16–20. Both items are scheduled for remediation in `MR-S3A-05`.

---

## 8. `task-hub` Issue-First Workflow & XP Attribution

Direct commits to `main` are prohibited. Every engineering, security hotfix, contract sync, and documentation contribution follows the **WORLD-OF-METARANG** Issue-First protocol to earn verified credit in the **XP Equity Ledger**:

1. **Resolve & Claim an Approved Task:** Start from an active `Task-UID` in [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) — such as Wave 3 Documentation [`task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106) (`MR-README-03-WAVE3`, linked sub-issue [`shop-3d-api#47`](https://github.com/WORLD-OF-METARANG/shop-3d-api/issues/47)), Program Hub [`task-hub#100`](https://github.com/WORLD-OF-METARANG/task-hub/issues/100) (`MR-README-00-INTEL-MESH`), or security remediation Epic `MR-ALN-06-MARKET` (`MR-S3A-01..05`).
2. **Pre-Push Sub-Issue Ordering & Blast-Radius Check:** Before pushing any feature branch, ensure the repository sub-issue is created, assigned, labeled, and linked as a native sub-issue of the parent `task-hub` issue. Inspect `GEMINI.md` and `code-graph/snapshots/repos/shop-3d-api.symbols.json` before modifying any endpoint impacting `shop-3d-web`, `sso-core`, `shared-contracts`, or `world-3d-client`.
3. **Commit with DCO, Bilingual Handoff & 7-Language Parity:** Sign every commit (`git commit -s`), preserve strict `LF` (`\n`) line endings, document deliverables bilingually (English + Persian) in `docs/tasks/<TASK-UID>/README.md`, keep root `README.md` synchronized with `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md`, and include `Task-UID`, `Citizen-ID`, and `Closes WORLD-OF-METARANG/shop-3d-api#<issue>` in the 4-section bilingual PR body. Notifications route automatically to Bale Working Group `5336516852`.
4. **Five Governance Vault Cross-References:**
   - **Vault 1 — Forensic Dossier (`audit-engine`):** [`audit-engine/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/technical-analysis.json)
   - **Vault 2 — AST Symbol Snapshot (`code-graph`):** [`code-graph/snapshots/repos/shop-3d-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/shop-3d-api.symbols.json)
   - **Vault 3 — Canonical AI Agent Guide (`repo-topology`):** [`repo-topology/topology/agents-guides/shop-3d-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/shop-3d-api.GEMINI.md)
   - **Vault 4 — Executive Architecture Charter (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/shop-3d-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/shop-3d-api-charter.md)
   - **Vault 5 — GEO AI-Knowledge Dossier (`metarang-media`):** [`metarang-media/geo-dossiers/shop-3d-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/shop-3d-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## Live Governance, Cross-Repo Topology & Master Sheet Graph

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Canonical Role & Layer:** `shop-3d-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for 3D marketplace catalog, licensing & asset orders | سرویس API فروشگاه دارایی‌ها و مدل‌های سه‌بعدی متارنگ با Laravel
- **GOV-STAGE-11 Delivery Route:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Governance Control Plane:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Living Constitution `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Upstream Providers:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Downstream Consumers (`LOCKSTEP` Peers):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server)
- **Cataloged Core Algorithms (`GOV-ALGO-10`):** [`ALG-TOK-08`](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/app/Services/CheckoutService.php#L16-L16) (class CheckoutService) · [Central Registry](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Live 10-Tab Master Google Sheet (Public Commenter Deep-Links):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
