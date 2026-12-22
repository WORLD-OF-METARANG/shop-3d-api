<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | f92900821b98 -->
<div dir="ltr" lang="tr-TR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / shop-3d-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/shop-3d-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, MySQL 8, Redis 7, OpenAPI 3.1" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="tr-TR" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Resmî Diller (7/7):** [English](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ja.md)
> **Mimari Rol (`backend-distributed` · `REPO-022`):** **Metarang Açık Kaynak Metaverse** ekosistemi için `Laravel 13.46` ve `PHP 8.4-FPM` tabanlı resmî 3B Dijital Varlık Pazaryeri arka ucu (`model3d.ir` / 3D RGB). `shop-3d-web` ve `world-3d-client` istemcilerine **69 OpenAPI 3.1.0 yolu / 91 işlem** üzerinden katalog keşfi, parçalı 3B dosya yükleme (`.glb`, `.gltf`, `.fbx`, `.bin`), Parsian IPG SOAP ödeme akışı, vatandaş sipariş/destek portalları ve 3B dünya varlık köprüsü sunar.
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `shop-3d-api` (`REPO-022`)

40 depolu **Metarang Açık Kaynak Metaverse** ekosistemi (`GNU AGPL-3.0-only`) için **Laravel 13.46**, **PHP 8.4-FPM + Nginx**, **Laravel Sanctum 4.3**, **MySQL 8.0**, **Redis 7.4**, **Pion Chunk Upload** ve **Parsian IPG SOAP** üzerine inşa edilmiş resmî başsız (`Headless API`) 3B Dijital Varlık Pazaryeri arka ucu.

> **Dokümantasyon Kaynak Bildirimi:** Bu kanonik `README.md` dosyası, eski ve geçerliliğini yitirmiş `iranpsc/3drgb` README'sinin yerini alır (eski belge hatalı biçimde Blade/Livewire arayüzüne, PHP 8.1'e ve MIT lisansına atıfta bulunuyordu). Aşağıdaki tüm mimari bulgular, sembol envanterleri, sözleşme sapma ölçümleri ve güvenlik denetim sonuçları, `AUDIT-v2026.12.19-R3` kapsamında doğrudan `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (`origin/main`) temel commit'i üzerinden doğrulanmıştır.

---

## 1. Mimari Rol ve 4 Boyutlu Yönetişim Taksonomisi (4D Taxonomy)

`WORLD-OF-METARANG/shop-3d-api` (`REPO-022`), Metarang 3B Varlık Pazaryeri (`model3d.ir` / `api.model3d.ir`) için başsız ticaret, 3B ikili dosya depolama ve sipariş teslim arka ucu olarak görev yapar. Vitrin sunum katmanı `WORLD-OF-METARANG/shop-3d-web` (`Next.js 16`) deposuna ayrıştırılmış; `shop-3d-api` ise REST `/api/v1` API yüzeyini, Swagger/OpenAPI dokümantasyonunu (`/`, `/docs/openapi.yaml`), **Zaman Tüneli Tekli Oturum Açma (SSO)** OAuth geri çağrılarını (`/auth/*`), imzalı ikili indirmeleri (`/download/{file}`) ve Parsian IPG SOAP ağ geçidi dönüşlerini (`/callback`) üstlenmektedir.

| Yönetişim Boyutu | Doğrulanmış Kaynak Kodu Değeri (Ground-Truth) | Kanonik Kanıt Kaynağı |
| :--- | :--- | :--- |
| **Depo Kimliği ve Adı** | `REPO-022` · `WORLD-OF-METARANG/shop-3d-api` (`world-of-metarang/shop-3d-api`, Composer `laravel/laravel`) | `audit-engine/catalog/index-40-repos.json` |
| **Boyut 1 — Bilim Dalı** | `backend-distributed` | `audit-engine/catalog/index-40-repos.json` |
| **Boyut 2 — Yürütme Düzlemi** | `Backend-Go-Laravel` (`laravel13-php84-3d-marketplace-api`) | `audit-engine/catalog/index-40-repos.json` |
| **Boyut 3 — Kritiklik Katmanı** | `Tier-2-Core-Domain` | `audit-engine/catalog/index-40-repos.json` |
| **Boyut 4 — Denetim Sürümü ve Hazırlık** | `AUDIT-v2026.12.19-R3` · **`%89`** Denetim Hazırlık Puanı | `audit-engine` Adli Kasası |
| **Temel Commit SHA (`origin/main`)** | `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (`v1.0.63` · Laravel `13.46.0`) | `git rev-parse origin/main` |
| **Kod Tabanı Büyüklüğü** | **`330`** izlenen dosya · **`234`** modülde **`15,791`** test dışı kod satırı (toplam `22,713` LOC) | Doğrudan AST ve git taraması |
| **İndekslenen Semboller ve API Yüzeyi** | **`653`** dışa aktarılan/indekslenen AST sembolü · **`69`** OpenAPI 3.1.0 yolu / **`91`** işlem | `code-graph/snapshots/repos/shop-3d-api.symbols.json` |
| **Otomatik Test Paketi** | **`49`** PHPUnit 12 test dosyası · **`290`** test senaryosu (`6,922` test LOC; bkz. `TEST-S3A-01` kapsam uyarısı) | Doğrudan test paketi denetimi |
| **Lisans ve Kod Sahipliği** | `GNU AGPL-3.0-only` · Küresel CODEOWNER `@hosseinqadiri` (`composer.json` hâlâ `MIT` içerir, `DEBT-S3A-01` içinde izlenir) | `LICENSE`, `.github/CODEOWNERS` |
| **Atomik Kilit Eşleri (`Atomic-Lock Peers`)** | `shop-3d-web`, `sso-core`, `shared-contracts`, `world-3d-client`, `ci-actions` | Depolar arası bağımlılık ağı |
| **Tüketilen Ekosistem Alan Adları** | `model3d.ir`, `api.model3d.ir`, `accounts.irpsc.com`, `pec.shaparak.ir` | `technical-analysis.json` |
| **Eşlenen Bale Çalışma Grubu** | `repo:shop-3d-api` (`team_chat_id: 5336516852`) | `github-bale-router/kv-seed.json` |

---

## 2. Depolar Arası Mimari ve Yürütme Akışları

`shop-3d-api`; Next.js vitrini (`shop-3d-web`), 3B dünya istemcileri (`world-3d-client`), **Zaman Tüneli Tekli Oturum Açma (SSO)** (`accounts.irpsc.com` üzerindeki `sso-core`), yerel/genel dosya depolaması ve Parsian İnternet Ödeme Ağ Geçidi (`pec.shaparak.ir`) kesişiminde konumlanır.

### 2.1 Depolar Arası Topoloji ve Etki Yarıçapı Grafiği

```mermaid
flowchart LR
    subgraph Consumers["Vitrin ve 3B Dünya İstemcileri"]
        WEB["shop-3d-web (Next.js 16)<br/>72 API Çağrısı (4 Ham PUT+FormData)"]
        W3D["world-3d-client / Harici İstemciler<br/>/api/v1/user/assets/* · /build-package"]
    end

    subgraph ShopAPI["shop-3d-api (Laravel 13 · PHP 8.4 · REPO-022)"]
        ROUTES["routes/api.php (/api/v1)<br/>69 Yol · 91 İşlem (0 Hız Sınırı)"]
        CHK["CheckoutService (DB::transaction yok)<br/>Parsian IPG SOAP · 0 PSC/PSD Hattı"]
        UPL["FileUploadController + SecureFile<br/>SubmitOrderService + DownloadFileJob"]
        DL["File::getUrlAttribute()<br/>Kalıcı İmzalı URL'ler (/download/{file})"]
    end

    subgraph Upstream["Kimlik Doğrulama, Depolama ve Ödeme"]
        SSO["sso-core (OAuth + /api/user)"]
        MYSQL["MySQL 8.0 + Redis 7.4"]
        DISK["Yerel Disk + Genel /storage<br/>(Nginx *.php Çalıştırması Açık!)"]
        PARS["Parsian IPG (pec.shaparak.ir)"]
        SC["shared-contracts<br/>openapi/shop-3d-api (36B Sapma)"]
    end

    WEB --> ROUTES
    W3D --> ROUTES
    ROUTES --> CHK & UPL & DL
    ROUTES --> SSO
    CHK --> PARS
    CHK & UPL --> MYSQL
    UPL --> DISK
    SC -. "basicAuth / assetBearerAuth farkı" .-> ROUTES
```

### 2.2 Operasyonel Yürütme Sırası (Parsian IPG SOAP Ödeme ve Varlık Teslimi)

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Vatandaş Alıcı (shop-3d-web)
    participant API as shop-3d-api (Laravel 13)
    participant DB as MySQL 8.0
    participant Parsian as Parsian IPG SOAP (pec.shaparak.ir)

    Buyer->>API: POST /api/v1/checkout/payment (auth:sanctum)
    API->>DB: Order (status=-1) + Transaction oluştur (TX Kilidi Yok)
    API->>Parsian: SalePaymentRequest (SOAP)
    Parsian-->>API: Ödeme Jetonu (Payment Token)
    API-->>Buyer: Parsian Ödeme Geçidine Yönlendirme
    Parsian->>API: POST /callback (doğrulanmamış parametreler) -> 302 FRONTEND_URL/verify
    Buyer->>API: GET /api/v1/checkout/verify?Token=...&status=...
    API->>Parsian: ConfirmPayment (SOAP)
    Note over API,DB: KRİTİK SEC-S3A-01: Başarısızlıkta istemci sorgu status değerini (örn. 0) Order/Transaction'a yazar!
    API->>DB: Order & Transaction güncelle + product_user teslim et (lockForUpdate yok)
    API-->>Buyer: Sipariş JSON + Kalıcı İmzalı İndirme URL'leri (/download/{file})
```

---

## 3. Kod Tabanı Anatomisi, Uç Nokta Grupları ve Dışa Aktarılan Semboller

Temel commit `8e83d14a7d6f` üzerindeki tüm `234` test dışı kaynak ve yapılandırma modülü AST ile indekslenmiştir (`653` dışa aktarılan sembol). Çalışma zamanı bağımlılıkları arasında `laravel/framework ^13.0`, `laravel/sanctum ^4.0`, `pion/laravel-chunk-upload ^1.6`, `maatwebsite/excel ^3.1`, `predis/predis ^3.7.1`, `sentry/sentry-laravel ^4.27`, `spatie/laravel-sitemap ^8.0`, `guzzlehttp/guzzle ^7.15.2` ve `spatie/laravel-permission ^6.25` (kurulu ancak kullanılmıyor) yer alır.

### 3.1 Tam Uç Nokta Grupları (`routes/api.php` — 69 Yol / 91 İşlem + `routes/web.php`)

| Uç Nokta Grubu | Yol Ön Eki ve Kimlik Ara Katmanı | Temsili Uç Noktalar ve İşlemler | Ana Denetleyiciler |
| :--- | :--- | :--- | :--- |
| **Vitrin Kataloğu ve Keşif** | `/api/v1` (Herkese açık, isteğe bağlı Sanctum bağlamı) | `GET /products`, `GET /products/store-filters`, `GET /products/{sku}`, `GET /products/{sku}/reviews`, `GET /categories`, `GET /categories/popular`, `GET /categories/top-level`, `GET /categories/{slug}`, `GET /tags/{slug}/products`, `GET /avatars`, `GET /avatars/{avatar}`, `GET /avatars/{avatar}/download`, `GET /build-package` | `ProductController`, `CategoryController`, `TagController`, `AvatarController`, `BuildPackageController` |
| **Oturum Doğrulama ve İncelemeler** | `/api/v1` (`auth:sanctum`) | `GET /user`, `POST /logout`, `POST /products/{sku}/reviews`, `PUT /reviews/{review}`, `POST /reviews/{review}/replies`, `PUT /review-replies/{reply}` | `AuthController`, `ProductController` |
| **Sepet, Ödeme ve IPG** | `/api/v1` (Açık sepet + `auth:sanctum` ödeme + açık `verify`) | `GET/POST/PUT/DELETE /cart/{product?}`, `GET /checkout`, `POST /checkout/account`, `POST /checkout/payment`, `POST /orders/{order}/pay`, `GET /checkout/verify` | `CartController`, `CheckoutController` |
| **Vatandaş Hesap Portalı** | `/api/v1/user` (`auth:sanctum`, `verified`) | `GET /dashboard`, `GET /profile`, `PUT /profile`, `GET /orders`, `GET /orders/{order}`, `GET /avatars`, `POST /avatars` | `UserDashboardController`, `UserProfileController`, `UserOrderController`, `UserAvatarController` |
| **Destek Talepleri (Tickets)** | `/api/v1/tickets` (`auth:sanctum`, `verified`) | `GET/POST /`, `GET/PUT/DELETE /{ticket}`, `POST /{ticket}/responses`, `GET /{ticket}/attachment`, `GET /{ticket}/responses/{response}/attachment` | `TicketController` |
| **Herkese Açık Özel Sipariş ve İletişim** | `/api/v1` (Herkese açık, hız sınırsız) | `POST /contact-us`, `POST /submit-order` (özel 3B sipariş eki alımı — bkz. `SEC-S3A-03`) | `ContactController`, `SubmitOrderController` |
| **Yönetici Yönetim Düzlemi (Admin)** | `/api/v1/admin` (`auth:sanctum`, `verified`, `admin`) | `GET /dashboard`, `/products` CRUD + `form-data`, `import`, `upload`, `temp-uploads/discard`, `DELETE /products/{product}/{images,files}/{id}`, `/categories` CRUD + `form-data`, `/tags`, `/attributes`, `/reviews` ve yanıt moderasyonu, `GET /users`, `GET /orders/{order?}`, `GET /contact-messages` | `AdminDashboardController`, `AdminProductController`, `AdminCategoryController`, `AdminTagController`, `AdminAttributeController`, `AdminReviewController`, `AdminUserController`, `AdminSubmitOrderController`, `AdminContactMessageController` |
| **3B Dünya Varlık Köprüsü** | `/api/v1/user/assets` (`AuthenticateWithOnceBasic`) | `GET /categories`, `GET /categories/{category}`, `GET /products/{product}` (bkz. `SEC-S3A-04`), `GET /search`, `GET /avatars`, `GET /avatars/{avatar}` | `UserAssetController` |
| **Arka Uç Web ve İmzalı İndirmeler** | `/` (`routes/web.php`) | `GET /` (Swagger UI), `GET /docs/openapi.yaml`, `GET /auth/{register,redirect,callback}`, `POST /logout`, `GET /download/{file}` (`signed`), `POST /upload` (`auth`), `POST /callback` (Parsian siteler arası POST yönlendiricisi) | `ApiDocumentationController`, `LoginController`, `RegisterController`, `FileUploadController` |

### 3.2 Ana Kaynak Modüller ve Dışa Aktarılan Semboller

| Modül Yolu | LOC | Katman | Öne Çıkan Semboller | Mimari Sorumluluk |
| :--- | :---: | :--- | :--- | :--- |
| `openapi.yaml` | 1,822 | Sözleşme | OpenAPI `3.1.0` (`69` yol / `91` işlem) | `/docs/openapi.yaml` altında sunulan ve `/user/assets/*` için `assetBearerAuth` tanımlayan yerel API şeması. |
| `app/Models/Product.php` | 329 | Model | `Product`, `setDelevileryTimeAttribute`, `setSlugAttribute`, `getIsFreeAttribute`, `getUrlAttribute`, `toSitemapTag`, `scopeCreatedByAdmin`, `category`, `images`, `files` | Fiyatlandırma, ücretsiz ürün kontrolü, site haritası kancaları ve dosya/görsel ilişkilerini yöneten çekirdek 3B varlık modeli. |
| `app/Services/CheckoutService.php` | 278 | Servis | `CheckoutService`, `state`, `accountRedirect`, `initiatePayment`, `verify`, `initiateOrderRepayment` | Sipariş oluşturma, Parsian SOAP ödeme başlatma, doğrulama ve `product_user` teslimatını koordine eder (`SEC-S3A-01`, `SEC-S3A-06`). |
| `app/Services/AdminProductService.php` | 268 | Servis | `AdminProductService`, `paginate`, `find`, `nextSku`, `formData`, `store`, `update`, `delete`, `removeImage`, `removeFile`, `import`, `discardTempUpload` | Yönetici katalog yaşam döngüsü, Excel içe aktarma, geçici parçalı yükleme tamamlama ve medya temizliği. |
| `app/Http/Controllers/Api/V1/UserAssetController.php` | 255 | Denetleyici | `UserAssetController`, `getCategories`, `getCategoryProducts`, `getProduct`, `search`, `getAvatars`, `getAvatar` | `world-3d-client` için programatik 3B varlık kataloğu ve indirme köprüsü (`SEC-S3A-04`). |
| `app/Imports/ProductImport.php` | 225 | İçe Aktarma | `ProductImport`, `array`, `chunkSize` | Uzak varlık indirmelerini (`DownloadFileJob`) tetikleyen Maatwebsite Excel toplu içe aktarıcısı. |
| `app/Services/ProductService.php` | 212 | Servis | `ProductService`, `list`, `latestProducts`, `findBySku`, `similarProducts`, `paginateForCategory`, `paginateForTag` | Vitrin ürün listeleme, filtreleme, kategori/etiket sayfalama ve benzer ürünler (`SEC-S3A-07`, `PERF-S3A-01`). |
| `app/Http/Controllers/Api/V1/ProductController.php` | 168 | Denetleyici | `ProductController`, `index`, `show`, `reviews`, `storeReview`, `updateReview`, `storeReviewReply`, `updateReviewReply`, `storeFilters` | Herkese açık katalog sorguları ve kimlik doğrulamalı inceleme/yanıt akışları. |
| `app/Models/Category.php` | 160 | Model | `Category`, `getUrlAttribute`, `getBreadcrumbAttribute`, `toSitemapTag`, `parent`, `children`, `products`, `image` | 3B kategorileri için hiyerarşik taksonomi ve ekmek kırıntısı (`Breadcrumb`) çözümlemesi. |
| `app/Models/User.php` | 156 | Model | `User`, `role`, `hasRole`, `orders`, `transactions`, `products`, `hasPurchased`, `tickets`, `hasReviewed` | Sanctum jetonlarını, metin tabanlı rol alanını ve satın alma ilişkilerini tutan vatandaş kimlik modeli (`SEC-S3A-07`). |
| `app/Services/CartService.php` | 151 | Servis | `CartService`, `items`, `snapshot`, `add`, `update`, `remove`, `clear` | Oturum/kullanıcı alışveriş sepeti durumu ve ara toplam hesaplaması. |
| `app/Http/Controllers/FileUploadController.php` | 148 | Denetleyici | `FileUploadController`, `upload` | Büyük 3B arşivleri ve modelleri için Pion parçalı yükleme işleyicisi (`SEC-S3A-06`). |
| `app/Http/Controllers/Api/V1/AdminProductController.php` | 144 | Denetleyici | `AdminProductController`, `index`, `formData`, `store`, `show`, `update`, `destroy`, `import`, `destroyImage`, `destroyFile`, `upload`, `discardTempUpload` | Yönetici ürün CRUD ve parçalı dosya yükleme REST uç noktaları. |
| `app/Rules/SecureFile.php` | 136 | Doğrulama | `SecureFile`, `validate` | `.glb`/`.gltf`/`.fbx`/`.bin` için yalnızca uzantı kontrolü yapan ve `>=10MB` dosyada içerik taramasını atlayan doğrulayıcı (`SEC-S3A-06`). |
| `app/Services/TicketService.php` | 126 | Servis | `TicketService`, `paginateForUser`, `store`, `show`, `update`, `delete`, `respond`, `downloadAttachment`, `downloadResponseAttachment` | Vatandaş destek talepleri CRUD, ekip yanıtları ve özel ek dosya akışı. |
| `app/Http/Controllers/Auth/LoginController.php` | 120 | Denetleyici | `LoginController`, `redirect`, `callback`, `logout` | `accounts.irpsc.com` ile **Zaman Tüneli Tekli Oturum Açma (SSO)** OAuth yetkilendirme akışı. |
| `app/Parsian/{Parsian,Request,RequestResponse}.php` | 309 | Ağ Geçidi | `Parsian`, `Request::send`, `RequestResponse::{success,token,url,redirect}` | Parsian IPG `SalePaymentRequest` ve `ConfirmPayment` yöntemlerini sarmalayan yerel SOAP istemcisi. |
| `app/Models/{Order,File}.php` ve `app/Policies/ProductPolicy.php` | 210+ | Yetkilendirme / Alan | `Order::isPaid`, `File::getUrlAttribute`, `ProductPolicy::download` | Ödenmiş sipariş tespiti, kalıcı imzalı URL üretimi ve indirme yetkilendirme politikası (`SEC-S3A-01`, `SEC-S3A-02`, `SEC-S3A-05`). |
| `app/Jobs/DownloadFileJob.php` | 60+ | Kuyruk İşi | `DownloadFileJob`, `handle` | Uzak görselleri ve GLB dosyalarını depolamaya yazan arka plan indiricisi (`SEC-S3A-05` SSRF). |

---

## 4. Sözleşmeler, Güvenlik Denetim Bulguları ve İyileştirme Yol Haritası

### 4.1 Depolar Arası Sözleşme Doğrulama Matrisi

| Sözleşme / Entegrasyon Alanı | Doğrulanmış Temel Durum (`8e83d14a7d6f`) | Eşitlik / Risk Durumu |
| :--- | :--- | :---: |
| **`openapi.yaml` vs `shared-contracts`** | Yerel `openapi.yaml` (OpenAPI 3.1.0, `69` yol / `91` işlem) `/user/assets/*` üzerinde `assetBearerAuth` kullanırken `shared-contracts/openapi/shop-3d-api/openapi.yaml` çelişkili bearer/JWT üst verileriyle eski `basicAuth` tanımını korur (**8 blokta 36B sapma**). | **SAPMA (`MR-S3A-04`)** |
| **`shop-3d-web` (Next.js 16) Uyumu** | `shop-3d-web/lib/*` içindeki tüm **72** API çağrısı `routes/api.php` ile eşleşir. **Taşınabilirlik Riski:** `shop-3d-web` 4 uç noktada (yönetici ürünleri/kategorileri, kullanıcı profili, talepler) `multipart/form-data` ile ham HTTP `PUT` gönderir; `composer.json` `php: ^8.3` dese de bu işlem **PHP 8.4** `request_parse_body()` gerektirir. | **PHP 8.4 Zorunlu** |
| **Ödeme Hattı (Parsian IPG vs PSC/PSD)** | Yalnızca itibari **Parsian IPG SOAP** (`pec.shaparak.ir`); bugün **`0` PSC/PSD cüzdan hattı** vardır. `CheckoutService` içinde `DB::transaction()` / `lockForUpdate()` yoktur, durum değiştiren `GET /checkout/verify` açıktır, SOAP hatasında istemci `status` değeri yazılır ve `config/payment-gateway.php:4` sabit kodlanmış varsayılan üye işyeri kimliği içerir. | **KRİTİK (`MR-S3A-01`, `MR-S3A-05`)** |
| **3B Varlık Yükleme ve İndirme Kontrolleri** | `POST /api/v1/submit-order` kimlik doğrulamasız rastgele dosyaları genel diske yazar ve `docker/nginx/default.conf` `/storage/` altında `*.php` yürütmesine izin verir; `ProductPolicy::download()` `where('status', 0)` filtresini atlar; `UserAssetController::getProduct()` sahiplik kontrolü yapmaz; `File::getUrlAttribute()` süresiz imzalı URL üretir. | **KRİTİK (`MR-S3A-01`, `MR-S3A-02`)** |
| **RBAC, CORS ve Hız Sınırlama** | `spatie/laravel-permission 6.25` kurulu ancak hiç kullanılmıyor (bunun yerine metin `User::$role` kullanılıyor); `RateLimiter::for('api')` ölü koddur (`0` rota sınırlı); `config/cors.php` `supports_credentials: true` ile `localhost`/geliştirme kökenlerini sabit kodlar; `trustProxies('*')` açıktır; `User::$hidden` açık metin `access_token`/`refresh_token` alanlarını gizlemez. | **SERTLEŞTİRME (`MR-S3A-03`)** |

### 4.2 Güvenlik, Test ve Performans Adli Bulguları (`AUDIT-v2026.12.19-R3`)

`origin/main` üzerindeki mevcut tüm zafiyetler `task-hub` iyileştirme iş paketleri olarak şeffaf biçimde belgelenmiştir (dokümantasyon dalgalarında üretim kodu değiştirilmez ve gerçek kimlik bilgileri ya da üye işyeri kimlikleri kesinlikle paylaşılmaz):

| Bulgu ID | Önem | Kaynak Konumu | Doğrulanmış Adli Gözlem |
| :--- | :---: | :--- | :--- |
| **`SEC-S3A-01`** | **CRITICAL** | `app/Services/CheckoutService.php:135, 157-164`; `app/Models/Order.php:104-107` | Sıfır maliyetli ödeme atlatma: Parsian SOAP doğrulaması başarısız olduğunda `CheckoutService::verify()`, istemci kontrolündeki `status` sorgu parametresini (örn. `status=0`) `transactions.status` ve `orders.status` alanlarına yazar; ödenmemiş siparişi ödenmiş (`Order::isPaid() === true`) işaretleyerek ücretli 3B indirmelerini açar. |
| **`SEC-S3A-02`** | **CRITICAL** | `app/Policies/ProductPolicy.php:39-44`; `app/Http/Resources/ProductResource.php:15, 67` | Sıfır maliyetli ücretli 3B varlık indirme atlatması: `ProductPolicy::download()` kullanıcı siparişlerini `where('status', 0)` olmadan kontrol eder; ödenmemiş bir sipariş oluşturmak `GET /api/v1/products/{sku}` üzerinde kalıcı imzalı indirme URL'lerini anında açar. |
| **`SEC-S3A-03`** | **CRITICAL** | `app/Http/Requests/Api/StoreSubmitOrderRequest.php:44`; `app/Services/SubmitOrderService.php:24`; `docker/nginx/default.conf:23-34` | Genel web köküne kimlik doğrulamasız rastgele dosya yükleme (RCE / Stored XSS): `POST /api/v1/submit-order` MIME/uzantı doğrulaması yapmadan dosyaları `public` diskine (`/storage/attachments/`) yazar; Nginx ise `/storage/` dizinini engellemeden `/var/www/html/public` altında `*.php` yürütür. |
| **`SEC-S3A-04`** | **CRITICAL** | `app/Http/Controllers/Api/V1/UserAssetController.php:100-121` | Ücretli 3B varlıkları ifşa eden IDOR: `GET /api/v1/user/assets/products/{product}` kullanıcı sahipliğini doğrulamadan herhangi bir ürün kimliği için kalıcı imzalı `$file->url` bağlantıları döndürür. |
| **`SEC-S3A-05`** | **HIGH** | `app/Http/Requests/Api/StoreAvatarRequest.php:21-22`; `app/Jobs/DownloadFileJob.php:37-38`; `app/Models/File.php:48-51`; `app/Http/Controllers/Api/V1/{AvatarController,BuildPackageController}.php` | `DownloadFileJob` içinde korumasız `file_get_contents($this->url)` üzerinden `public/avatars/*.png` ve `products/*.glb` konumlarına yazan SSRF; süresiz imzalı URL'ler (`URL::signedRoute`); kimlik doğrulamasız `AvatarController::download()` ve `BuildPackageController` aracılığıyla yayımlanmamış/ücretli varlıkların ifşası. |
| **`SEC-S3A-06`** | **HIGH** | `app/Services/CheckoutService.php:84-232`; `config/payment-gateway.php:4`; `routes/web.php:42-44`; `app/Rules/SecureFile.php:79-104`; `app/Services/AdminProductService.php:209,245-266` | `DB::transaction`/`lockForUpdate` eksikliği (çift teslimat yarış durumları), kimlik doğrulamasız durum değiştiren `GET /checkout/verify`, `config/payment-gateway.php:4` içinde sabit kodlanmış varsayılan Parsian üye işyeri kimliği, kullanılmayan yönetici dışı 100 MB `POST /upload` rotası, `SecureFile` içinde yalnızca uzantı kontrolü + `>=10MB` tarama atlaması ve `0777` yükleme dizini oluşturma. |
| **`SEC-S3A-07`** | **MEDIUM** | `app/Providers/AppServiceProvider.php:31-33`; `app/Support/IntendedUrl.php:17`; `app/Services/ProductService.php:170-174`; `config/cors.php:22-43`; `bootstrap/app.php:20-27`; `app/Models/User.php:23-46`; `.github/workflows/metarang-core.yml:37` | Ölü hız sınırlayıcı (`0` sınırlı rota); `str_starts_with` açık yönlendirme ön ek atlatması; `ProductService` içinde gruplanmamış `orWhere` ile taslak ürün ve özel avatar sızıntısı; `credentials: true` ile geliştirme CORS kökenleri ve `trustProxies('*')`; `User::$hidden` dışında kalan açık OAuth jetonları; `docker/entrypoint.sh` içinde geçici `APP_KEY` üretimi; `ai-spec-gate` için eksik `security-gate` bağımlılığı. |
| **`TEST-S3A-01`** | **HIGH** | `coverage.xml` (270 KB izlenen dosya); `tests/Feature/CheckoutTest.php`; `tests/Unit/Services/CheckoutServiceTest.php` | Kapsam yanılsaması: izlenen `coverage.xml` taklit (`mock`) servislerle `%100` (`2,935/2,935`) deyim kapsamı bildirirken 4 CRITICAL güvenlik atlatmasının tamamını kaçırır; `spatie/laravel-permission 6.25` kullanılmaz. |
| **`PERF-S3A-01`** | **HIGH** | `ProductController`, `CategoryController`, `ProductService`, `AvatarService`, `ReviewService`, `AuthenticateWithOnceBasic`, `app/Parsian/*` | Sınırsız `take`/`per_page` sayfalama DoS'u, tam tablo `ORDER BY RAND()` sorguları, `transactions.token` ve `product_user(product_id, user_id)` üzerinde eksik `UNIQUE`/indeksler, her inceleme sayfasında tam `User::count()` ve SSO HTTP / Parsian SOAP zaman aşımı eksikliği. |
| **`DEBT-S3A-01`** | **MEDIUM** | `composer.json:8` vs `Dockerfile:6`; `README.md`; `AGENTS.md`; `metarang.dna.json` | `PUT + FormData`'yı etkileyen PHP `^8.3` / `8.4` uyumsuzluğu, eski README meta verileri (bu dalgada giderildi), eksik `AGENTS.md` / `metarang.dna.json` ve `Dockerfile` içinde Runflare yansısı bağımlılığı. |

### 4.3 Önceliklendirilmiş `task-hub` İyileştirme Yol Haritası (Epik `MR-ALN-06-MARKET`)

| Öncelik | `Task-UID` | Hedef Depo(lar) | Temel Kabul Kriterleri | Doğrulama Komutu |
| :---: | :--- | :--- | :--- | :--- |
| **P0** | `MR-S3A-01-PAYMENT-AND-DOWNLOAD-HOTFIX` | `shop-3d-api` | `CheckoutService::verify()` içinde istemci `status` değerine güvenmeme; `DB::transaction()` + `lockForUpdate()` uygulama; doğrulamayı kimlik doğrulamalı/imzalı `POST`'a taşıma; `ProductPolicy::download()` içinde `status=0` zorunluluğu; `UserAssetController::getProduct()` sahiplik kontrolü; `temporarySignedRoute()` geçişi; sabit kodlanmış Parsian üye işyeri kimliğini temizleyip döndürme. | `php artisan test tests/Feature/CheckoutTest.php tests/Unit/Services/CheckoutServiceTest.php` |
| **P0** | `MR-S3A-02-UPLOAD-RCE-SSRF-HARDENING` | `shop-3d-api` | `POST /api/v1/submit-order` ve taleplerde `SecureFile` izin listesi + özel disk depolaması; `docker/nginx/default.conf` içinde `/storage/` altında `*.php` engelleme; kullanılmayan `POST /upload` rotasını kaldırma; 3B sihirli bayt doğrulaması (`.glb`/`.gltf`/`.fbx`/`.ktx2`) ve `>10MB` akış taraması; `DownloadFileJob` SSRF sertleştirmesi. | `php artisan test tests/Unit/Rules/SecureFileTest.php tests/Feature/SubmitOrderTest.php` |
| **P1** | `MR-S3A-03-AUTH-CORS-THROTTLE-HARDENING` | `shop-3d-api` | `throttle:api` ve sıkı uç nokta sınırlayıcılarını bağlama; `IntendedUrl` açık yönlendirmesini `parse_url()` ile düzeltme; `User` OAuth jetonlarını şifreleyip gizleme ve `role` alanını `$fillable`'dan çıkarma; üretimde geliştirme CORS kökenlerini temizleme; `ProductService` `orWhere` sızıntısını düzeltme ve sayfalamayı sınırlama; eksik `APP_KEY` durumunda hızlı hata verme. | `vendor/bin/pint --test && php artisan test` |
| **P1** | `MR-S3A-04-CONTRACT-PARITY-AND-SECURITY-TESTS` | `shop-3d-api` + `shared-contracts` + `shop-3d-web` | `shared-contracts/openapi/shop-3d-api/openapi.yaml` (`assetBearerAuth`) eşitleme; `composer.json`'ı PHP `^8.4` ile hizalama veya `shop-3d-web` `PUT + FormData` çağrılarını `POST` + `_method=PUT` yapısına geçirme; `SEC-S3A-01..07` için saldırı senaryolu PHPUnit testleri ekleme ve izlenen `coverage.xml` dosyasını kaldırma. | `php artisan test && git diff --exit-code openapi.yaml` |
| **P2** | `MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS` | `shop-3d-api` + `commercial-service` + `shared-contracts` | `.github/workflows/metarang-core.yml:37` (`needs: [governance, security-gate]`) düzeltmesi; `Dockerfile` içinde Runflare yansısı ve eski etiketlerin değiştirilmesi; `metarang.dna.json` ve `AGENTS.md` eklenmesi; kullanılmayan `spatie/laravel-permission`'ın bağlanması veya kaldırılması; Parsian IPG yanında PSC/PSD cüzdan hattının tanımlanması. | `vendor/bin/pint --test && composer test` |

### 4.4 API Kullanım Örnekleri

```bash
# 1. Herkese açık 3B kataloğunu sayfalama ile sorgulama
curl -sS "https://api.model3d.ir/api/v1/products?per_page=20" \
  -H "Accept: application/json"

# 2. Parsian IPG ödeme akışını başlatma (Sanctum kimlik doğrulamalı oturum/jeton)
curl -sS -X POST "https://api.model3d.ir/api/v1/checkout/payment" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <SANCTUM_TOKEN>"

# 3. world-3d-client için 3B Dünya Varlık Köprüsünü sorgulama (assetBearerAuth)
curl -sS "https://api.model3d.ir/api/v1/user/assets/categories" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <ASSET_BEARER_TOKEN>"
```

---

## 5. Kesin Kurulum, Göç, Çalıştırma, Lint ve Test Komutları

Üretim kapsayıcıları **PHP 8.4-FPM (Alpine) + Nginx + MySQL 8.0 + Redis 7.4** üzerinde çalışır. `shop-3d-web` `multipart/form-data` ile ham `PUT` gönderdiği için `request_parse_body()` uyumluluğu adına yerelde de daima **PHP 8.4+** kullanın.

### 5.1 Yerel PHP 8.4 + Composer İş Akışı

```bash
# 1. PHP bağımlılıklarını deterministik biçimde kurun
composer install --prefer-dist --no-interaction

# 2. Ortam dosyasını ve uygulama şifreleme anahtarını oluşturun
cp .env.example .env
php artisan key:generate

# 3. MySQL veritabanı göçlerini çalıştırın ve genel depolamayı bağlayın
php artisan migrate
php artisan storage:link

# 4. API sunucusunu yerelde başlatın (Swagger UI: http://127.0.0.1:8000/)
php artisan serve --host=127.0.0.1 --port=8000

# 5. Laravel Pint kod stili denetimini ve PHPUnit 12 / ParaTest paketlerini çalıştırın
vendor/bin/pint --test
php artisan test
vendor/bin/paratest
```

### 5.2 Docker Compose Tam Yığını (`PHP 8.4-FPM + Nginx + MySQL 8.0 + Redis 7.4`)

```bash
# 1. storage-init, app (Nginx + PHP 8.4-FPM), mysql ve redis servislerini derleyip başlatın
docker compose up -d --build

# 2. Kapsayıcı sağlığını doğrulayın (/up sağlık kontrolü, MySQL ping, Redis ping)
docker compose ps

# 3. Kapsayıcı içinde göçleri, Pint denetimini ve tam PHPUnit paketini çalıştırın
docker compose exec app php artisan migrate --force
docker compose exec app vendor/bin/pint --test
docker compose exec app php artisan test
```

> **`composer test` Notu:** Yerelde `composer test` çalıştırmadan önce `composer.json` içindeki `scripts` bölümünü doğrulayın; `8e83d14a7d6f` temel commit'inde `composer test` `MR-S3A-05` kapsamında eklenene kadar kanonik test komutları `php artisan test` ve `vendor/bin/phpunit`'tir.

---

## 6. Ortam ve Çalışma Zamanı Yapılandırma Matrisi

Canlı `.env` dosyalarını, OAuth gizli anahtarlarını, veritabanı parolalarını veya Parsian üye işyeri kimlik bilgilerini asla depoya işlemeyin. Tüm hassas değişkenleri dağıtım gizli deposu (`Dokploy` / `Kubernetes Secrets` / `GitHub Actions Secrets`) üzerinden enjekte edin:

| Değişken Grubu | Anahtarlar | Varsayılan / Biçim | Amaç ve Güvenlik Notları |
| :--- | :--- | :--- | :--- |
| **Uygulama Çekirdeği** | `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_LOCALE` | `3D RGB`, `production`, `base64:...`, `false`, `https://api.model3d.ir`, `fa` | Üretimde `APP_DEBUG=false` ve kalıcı 32 baytlık `APP_KEY` ayarlayın (`docker/entrypoint.sh` geçici anahtar üretiminden kaçının). |
| **MySQL 8.0 Veritabanı** | `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | `mysql`, `mysql`, `3306`, `3drgb`, `<DB_USER>`, `<DB_PASSWORD>` | Ürünler, siparişler, işlemler, destek talepleri, incelemeler ve `product_user` hakları için birincil işlemsel veritabanı. |
| **Redis 7.4 Önbellek / Kuyruk / Oturum** | `REDIS_CLIENT`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `CACHE_STORE`, `SESSION_DRIVER`, `QUEUE_CONNECTION` | `predis`, `redis`, `6379`, `<REDIS_PASSWORD>`, `redis`, `redis`, `redis` | Oturumları, önbelleği ve `DownloadFileJob` gibi kuyruk işlerini destekleyen dahili Docker DNS (`redis:6379`). |
| **Ön Uç, Sanctum ve CORS** | `FRONTEND_URL`, `SESSION_DOMAIN`, `SANCTUM_STATEFUL_DOMAINS`, `CORS_ALLOWED_ORIGINS` | `https://model3d.ir`, `.model3d.ir`, `model3d.ir,api.model3d.ir`, `https://model3d.ir` | Alan adları arası Sanctum durum çerezlerini, `/callback` yönlendirme hedefini ve CORS kökenlerini yönetir (üretimde `localhost` girdilerini kaldırın; `SEC-S3A-07`). |
| **Zaman Tüneli Tekli Oturum Açma (SSO)** | `OAUTH_SERVER_URL`, `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com`, `<CLIENT_ID>`, `<CLIENT_SECRET>` | `LoginController` ve `AuthenticateWithOnceBasic` bileşenlerini `WORLD-OF-METARANG/sso-core`'a bağlar. |
| **Parsian IPG SOAP Ağ Geçidi** | `PAYMENT_GATEWAY_MERCHANT_ID` | `<PARSIAN_MERCHANT_PIN>` (gizli yöneticiden zorunlu) | `pec.shaparak.ir` SOAP uç noktalarına (`SalePaymentRequest` / `ConfirmPayment`) gönderilen üye işyeri PIN'i. Daima açıkça tanımlayın; sabit kodlanmış varsayılanın kaldırılması `MR-S3A-01`'de izlenir. |
| **Gözlemlenebilirlik (Sentry)** | `SENTRY_LARAVEL_DSN`, `SENTRY_TRACES_SAMPLE_RATE`, `LOG_CHANNEL`, `LOG_LEVEL` | `<SENTRY_DSN>`, `0.1`–`1.0`, `stderr`, `info` | Ödeme/OAuth sırlarını günlüğe yazmadan çalışma zamanı istisnalarını, SQL izlerini ve kuyruk hatalarını yakalar. |
| **Docker Depolama ve Başlatma** | `DATA_STORAGE_PATH`, `DATA_SITEMAP_PATH`, `RUN_MIGRATIONS`, `FILESYSTEM_DISK` | `/opt/3dmeta/storage/app`, `/opt/3dmeta/sitemap`, `true`, `local` | 3B ikili dosyalar ve site haritaları için `www-data` (`82:82`) sahipliğinde kalıcı ana makine birimleri; `storage/` dizininin tamamını asla bağlamayın. |

---

## 7. `ci-actions@v2` Dörtlü Zorunlu Kalite Kapısı

`main` veya `staging` dallarını hedefleyen her Pull Request, `.github/workflows/metarang-core.yml` dosyası üzerinden `WORLD-OF-METARANG/ci-actions@v2` çağrılarak **4 zorunlu istisnasız kalite kapısından** geçirilir:

1. **`governance` (`reusable-pr-governance.yml@v2`):** `Conventional Commits` biçimini, `git commit -s` DCO imzasını, geçerli `Citizen-ID` (`HM-\d{4,10}`), bağlı `WORLD-OF-METARANG/task-hub` `Task-UID` bilgisini ve işaretli DCO / `GNU AGPL-3.0` lisans onay kutularını zorunlu kılar.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) ve `domain-pr-gates`:** PHP/Laravel stil denetimi (`vendor/bin/pint --test`), PHPUnit test doğrulaması, OpenAPI/JSON şema kontrolleri ve `LF` satır sonu kuralını yürütür.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** `Gitleaks` gizli taraması, `Semgrep SAST` statik analizi, `Trivy` bağımlılık/CVE taraması, üçüncü taraf GitHub Actions için 40 karakterlik Commit SHA sabitleme doğrulaması çalıştırır ve kod içinde satır içi statik analiz ya da gizli tarayıcı bastırma yönergelerini kesinlikle yasaklar.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** Pull Request farkının bağlı `task-hub` görevinin teknik şartnamesiyle uyumunu (`gemini-spec-hard-gate`) denetler; ayrıca `main` itmelerinde `semantic-release` ve `issues` olaylarında `issue-guard` çalışır.

> **Aktif Adli Denetim Notu (`MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS`):** `.github/workflows/metarang-core.yml` 37. satırda `[governance, security-gate]` yerine `ai-spec-gate.needs: [governance]` tanımlar (bu durum `security-gate` ile eşzamanlı Gemini `429` çakışmalarına yol açabilir) ve 16–20. satırlarda geniş üst düzey `write` izinleri verir. Her iki bulgu `MR-S3A-05` kapsamında giderilecektir.

---

## 8. `task-hub` Issue-First İş Akışı ve XP Katkı Atfı

`main` dalına doğrudan commit yasaktır. Tüm mühendislik, güvenlik düzeltmesi, sözleşme eşitleme ve dokümantasyon katkıları **XP Katkı Defteri ve Uluslararası Özgeçmiş** sisteminde doğrulanmış kredi kazanmak için **Metarang Açık Kaynak Metaverse** Issue-First protokolünü izler:

1. **Onaylı Görev Seçimi:** [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) üzerindeki aktif bir `Task-UID` ile başlayın — örneğin 3. Dalga Dokümantasyon [`task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106) (`MR-README-03-WAVE3`, bağlı alt görev [`shop-3d-api#47`](https://github.com/WORLD-OF-METARANG/shop-3d-api/issues/47)), Program Merkezi [`task-hub#100`](https://github.com/WORLD-OF-METARANG/task-hub/issues/100) (`MR-README-00-INTEL-MESH`) veya güvenlik iyileştirme epiği `MR-ALN-06-MARKET` (`MR-S3A-01..05`).
2. **Push Öncesi Alt Görev Sırası ve Etki Yarıçapı Kontrolü:** Herhangi bir özellik dalını itmeden önce depo alt görevinin oluşturulduğundan, atandığından, etiketlendiğinden ve üst `task-hub` görevine yerel Sub-Issue olarak bağlandığından emin olun. `shop-3d-web`, `sso-core`, `shared-contracts` veya `world-3d-client`'ı etkileyen bir uç noktayı değiştirmeden önce `GEMINI.md` ve `code-graph/snapshots/repos/shop-3d-api.symbols.json` dosyalarını inceleyin.
3. **DCO İmzası, İki Dilli Teslim ve 7 Dil Eşitliği:** Her commit'i `git commit -s` ile imzalayın, yalnızca `LF` (`\n`) satır sonlarını koruyun, teslimatları `docs/tasks/<TASK-UID>/README.md` içinde iki dilli (İngilizce + Farsça) belgeleyin, kök `README.md` dosyasını `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` ile senkronize tutun ve 4 bölümlü iki dilli PR şablonunda `Task-UID`, `Citizen-ID` ile `Closes WORLD-OF-METARANG/shop-3d-api#<issue>` bilgilerini belirtin. Bildirimler otomatik olarak Bale Çalışma Grubu `5336516852`'ye yönlendirilir.
4. **Beş Yönetişim Kasası Çapraz Bağlantıları:**
   - **Kasa 1 — Adli Teknik Dosya (`audit-engine`):** [`audit-engine/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/technical-analysis.json)
   - **Kasa 2 — AST Sembol Anlık Görüntüsü (`code-graph`):** [`code-graph/snapshots/repos/shop-3d-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/shop-3d-api.symbols.json)
   - **Kasa 3 — Kanonik Yapay Zekâ Ajan Kılavuzu (`repo-topology`):** [`repo-topology/topology/agents-guides/shop-3d-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/shop-3d-api.GEMINI.md)
   - **Kasa 4 — Yönetici Mimari Şartnamesi (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/shop-3d-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/shop-3d-api-charter.md)
   - **Kasa 5 — GEO Yapay Zekâ Bilgi Dosyası (`metarang-media`):** [`metarang-media/geo-dossiers/shop-3d-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/shop-3d-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## Canlı Yönetişim, Çapraz Depo Topolojisi ve Master Sheet Grafiği

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Resmî Rol ve Mimari Katman:** `shop-3d-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for 3D marketplace catalog, licensing & asset orders | سرویس API فروشگاه دارایی‌ها و مدل‌های سه‌بعدی متارنگ با Laravel
- **GOV-STAGE-11 Teslimat Hattı:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Yönetişim Kontrol Düzlemi Depoları:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Yaşayan Anayasa `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Üst Akış Sağlayıcılar:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Alt Akış Tüketiciler (`LOCKSTEP` Eşleri):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server)
- **Kataloglanmış Çekirdek Algoritmalar (`GOV-ALGO-10`):** [`ALG-TOK-08`](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/app/Services/CheckoutService.php#L16-L16) (class CheckoutService) · [Merkezî Kayıt Defteri](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Canlı 10 Sekmeli Master Google Sheet (Herkese Açık Yorumcu Bağlantıları):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
