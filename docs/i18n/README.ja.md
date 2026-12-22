<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | f92900821b98 -->
<div dir="ltr" lang="ja-JP" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / shop-3d-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/shop-3d-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, MySQL 8, Redis 7, OpenAPI 3.1" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ja-JP" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**公式言語 (7/7):** [English](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ja.md)
> **アーキテクチャ上の役割 (`backend-distributed` · `REPO-022`):** **Metarang オープンソースメタバース**公式の `Laravel 13.46` / `PHP 8.4-FPM` 製 3D デジタルアセットマーケットプレイスバックエンド（`model3d.ir` / 3D RGB）。`shop-3d-web` および `world-3d-client` 向けに、**69 の OpenAPI 3.1.0 パス / 91 オペレーション**を通じてカタログ検索、分割 3D ファイルアップロード（`.glb`、`.gltf`、`.fbx`、`.bin`）、Parsian IPG SOAP 決済、市民注文・サポートチケットポータル、3D ワールドアセットブリッジを提供します。
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `shop-3d-api` (`REPO-022`)

40 リポジトリで構成される **Metarang オープンソースメタバース** エコシステム（`GNU AGPL-3.0-only`）の公式ヘッドレス 3D デジタルアセットマーケットプレイス API バックエンドです。**Laravel 13.46**、**PHP 8.4-FPM + Nginx**、**Laravel Sanctum 4.3**、**MySQL 8.0**、**Redis 7.4**、**Pion Chunk Upload**、および **Parsian IPG SOAP** 上に構築されています。

> **ドキュメント来歴に関する注記:** 本正規 `README.md` は、旧来の `iranpsc/3drgb` README（Blade/Livewire UI、PHP 8.1、MIT ライセンスを誤って記載していた旧文書）を完全に置き換えるものです。以下のアーキテクチャ事実、シンボル目録、コントラクト乖離計測、セキュリティ監査結果はすべて `AUDIT-v2026.12.19-R3` においてベースラインコミット `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1`（`origin/main`）から直接検証されています。

---

## 1. アーキテクチャ上の役割と 4D ガバナンス分類 (4D Taxonomy)

`WORLD-OF-METARANG/shop-3d-api`（`REPO-022`）は、Metarang 3D アセットマーケットプレイス（`model3d.ir` / `api.model3d.ir`）のヘッドレス商取引、3D バイナリストレージ、および注文履行を担うバックエンドです。ストアフロント表示層は `WORLD-OF-METARANG/shop-3d-web`（`Next.js 16`）へ分離され、`shop-3d-api` は REST `/api/v1` API、Swagger/OpenAPI ドキュメント（`/`、`/docs/openapi.yaml`）、**タイムトンネル統合認証 (Time-Tunnel SSO)** OAuth コールバック（`/auth/*`）、署名付きダウンロード（`/download/{file}`）、および Parsian IPG SOAP ゲートウェイコールバック（`/callback`）を担当します。

| ガバナンス次元 | 検証済みソースコード実測値 (Ground-Truth) | 正規証跡ソース |
| :--- | :--- | :--- |
| **リポジトリ ID・スラッグ** | `REPO-022` · `WORLD-OF-METARANG/shop-3d-api`（`world-of-metarang/shop-3d-api`、Composer パッケージ `laravel/laravel`） | `audit-engine/catalog/index-40-repos.json` |
| **次元 1 — 科学領域ブランチ** | `backend-distributed` | `audit-engine/catalog/index-40-repos.json` |
| **次元 2 — 実行プレーン** | `Backend-Go-Laravel`（`laravel13-php84-3d-marketplace-api`） | `audit-engine/catalog/index-40-repos.json` |
| **次元 3 — 重要度ティア** | `Tier-2-Core-Domain` | `audit-engine/catalog/index-40-repos.json` |
| **次元 4 — 監査バージョンと準備度** | `AUDIT-v2026.12.19-R3` · **`89%`** 監査準備度スコア | `audit-engine` フォレンジック保管庫 |
| **ベースラインコミット SHA (`origin/main`)** | `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1`（`v1.0.63` · Laravel `13.46.0`） | `git rev-parse origin/main` |
| **コードベース規模** | 追跡ファイル **`330`** 件 · **`234`** モジュールに非テストコード **`15,791`** LOC（総計 `22,713` LOC） | 直接 AST / Git スキャン |
| **索引シンボルと API 規模** | 公開・索引 AST シンボル **`653`** 件 · OpenAPI 3.1.0 **`69`** パス / **`91`** オペレーション | `code-graph/snapshots/repos/shop-3d-api.symbols.json` |
| **自動テストスイート** | PHPUnit 12 テストファイル **`49`** 件 · **`290`** テストケース（`6,922` テスト LOC。`TEST-S3A-01` のカバレッジ注記を参照） | テストスイート直接監査 |
| **ライセンスとコード所有権** | `GNU AGPL-3.0-only` · グローバル CODEOWNER `@hosseinqadiri`（`composer.json` は未更新で `MIT` 記載、`DEBT-S3A-01` 追跡中） | `LICENSE`, `.github/CODEOWNERS` |
| **アトミックロックピア** | `shop-3d-web`, `sso-core`, `shared-contracts`, `world-3d-client`, `ci-actions` | リポジトリ間依存メッシュ |
| **連携エコシステムドメイン** | `model3d.ir`, `api.model3d.ir`, `accounts.irpsc.com`, `pec.shaparak.ir` | `technical-analysis.json` |
| **対応 Bale ワーキンググループ** | `repo:shop-3d-api`（`team_chat_id: 5336516852`） | `github-bale-router/kv-seed.json` |

---

## 2. リポジトリ間アーキテクチャと実行フロー

`shop-3d-api` は Next.js ストアフロント（`shop-3d-web`）、3D ワールドランタイムクライアント（`world-3d-client`）、**タイムトンネル統合認証 (Time-Tunnel SSO)**（`accounts.irpsc.com` の `sso-core`）、ローカル/パブリックストレージ、および Parsian 決済ゲートウェイ（`pec.shaparak.ir`）の結節点として機能します。

### 2.1 リポジトリ間トポロジおよび影響範囲グラフ

```mermaid
flowchart LR
    subgraph Consumers["ストアフロントおよび 3D ワールドクライアント"]
        WEB["shop-3d-web (Next.js 16)<br/>72 API 呼び出し（4 件の生 PUT+FormData）"]
        W3D["world-3d-client / 外部クライアント<br/>/api/v1/user/assets/* · /build-package"]
    end

    subgraph ShopAPI["shop-3d-api (Laravel 13 · PHP 8.4 · REPO-022)"]
        ROUTES["routes/api.php (/api/v1)<br/>69 パス · 91 操作（レート制限 0）"]
        CHK["CheckoutService（DB::transaction なし）<br/>Parsian IPG SOAP · PSC/PSD レール 0"]
        UPL["FileUploadController + SecureFile<br/>SubmitOrderService + DownloadFileJob"]
        DL["File::getUrlAttribute()<br/>無期限署名付き URL (/download/{file})"]
    end

    subgraph Upstream["認証・ストレージ・決済ゲートウェイ"]
        SSO["sso-core (OAuth + /api/user)"]
        MYSQL["MySQL 8.0 + Redis 7.4"]
        DISK["ローカルディスク + 公開 /storage<br/>（Nginx *.php 実行が未遮断！）"]
        PARS["Parsian IPG (pec.shaparak.ir)"]
        SC["shared-contracts<br/>openapi/shop-3d-api（36B 乖離）"]
    end

    WEB --> ROUTES
    W3D --> ROUTES
    ROUTES --> CHK & UPL & DL
    ROUTES --> SSO
    CHK --> PARS
    CHK & UPL --> MYSQL
    UPL --> DISK
    SC -. "basicAuth 対 assetBearerAuth" .-> ROUTES
```

### 2.2 運用実行シーケンス（Parsian IPG SOAP 決済および 3D アセット履行）

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as 市民購入者 (shop-3d-web)
    participant API as shop-3d-api (Laravel 13)
    participant DB as MySQL 8.0
    participant Parsian as Parsian IPG SOAP (pec.shaparak.ir)

    Buyer->>API: POST /api/v1/checkout/payment (auth:sanctum)
    API->>DB: Order (status=-1) + Transaction 作成（TX ロックなし）
    API->>Parsian: SalePaymentRequest (SOAP)
    Parsian-->>API: 決済トークン (Payment Token)
    API-->>Buyer: Parsian ゲートウェイへリダイレクト
    Parsian->>API: POST /callback（未検証パラメータ）-> 302 FRONTEND_URL/verify
    Buyer->>API: GET /api/v1/checkout/verify?Token=...&status=...
    API->>Parsian: ConfirmPayment (SOAP)
    Note over API,DB: 致命的 SEC-S3A-01：検証失敗時にクライアント由来の status（例: 0）を Order/Transaction へ書き込み！
    API->>DB: Order・Transaction 更新 + product_user 付与（lockForUpdate なし）
    API-->>Buyer: 注文 JSON + 無期限署名付きダウンロード URL (/download/{file})
```

---

## 3. コードベース解剖・エンドポイント群・公開シンボル一覧

ベースライン `8e83d14a7d6f` の全 `234` 非テストモジュールおよび設定ファイルは AST 索引化済み（`653` シンボル）です。主なランタイム依存関係は `laravel/framework ^13.0`、`laravel/sanctum ^4.0`、`pion/laravel-chunk-upload ^1.6`、`maatwebsite/excel ^3.1`、`predis/predis ^3.7.1`、`sentry/sentry-laravel ^4.27`、`spatie/laravel-sitemap ^8.0`、`guzzlehttp/guzzle ^7.15.2`、および `spatie/laravel-permission ^6.25`（導入済みだが未使用）です。

### 3.1 完全エンドポイントグループ一覧（`routes/api.php` — 69 パス / 91 オペレーション + `routes/web.php`）

| エンドポイント群 | プレフィックス・認証ミドルウェア | 代表的エンドポイント・操作 | 主なコントローラ |
| :--- | :--- | :--- | :--- |
| **ストアフロントカタログ・検索** | `/api/v1`（公開、任意 Sanctum コンテキスト） | `GET /products`, `GET /products/store-filters`, `GET /products/{sku}`, `GET /products/{sku}/reviews`, `GET /categories`, `GET /categories/popular`, `GET /categories/top-level`, `GET /categories/{slug}`, `GET /tags/{slug}/products`, `GET /avatars`, `GET /avatars/{avatar}`, `GET /avatars/{avatar}/download`, `GET /build-package` | `ProductController`, `CategoryController`, `TagController`, `AvatarController`, `BuildPackageController` |
| **セッション認証・レビュー** | `/api/v1`（`auth:sanctum`） | `GET /user`, `POST /logout`, `POST /products/{sku}/reviews`, `PUT /reviews/{review}`, `POST /reviews/{review}/replies`, `PUT /review-replies/{reply}` | `AuthController`, `ProductController` |
| **カート・チェックアウト・IPG** | `/api/v1`（公開カート + `auth:sanctum` 決済 + 公開 `verify`） | `GET/POST/PUT/DELETE /cart/{product?}`, `GET /checkout`, `POST /checkout/account`, `POST /checkout/payment`, `POST /orders/{order}/pay`, `GET /checkout/verify` | `CartController`, `CheckoutController` |
| **市民アカウントポータル** | `/api/v1/user`（`auth:sanctum`, `verified`） | `GET /dashboard`, `GET /profile`, `PUT /profile`, `GET /orders`, `GET /orders/{order}`, `GET /avatars`, `POST /avatars` | `UserDashboardController`, `UserProfileController`, `UserOrderController`, `UserAvatarController` |
| **サポートチケット** | `/api/v1/tickets`（`auth:sanctum`, `verified`） | `GET/POST /`, `GET/PUT/DELETE /{ticket}`, `POST /{ticket}/responses`, `GET /{ticket}/attachment`, `GET /{ticket}/responses/{response}/attachment` | `TicketController` |
| **公開カスタム注文・問い合わせ** | `/api/v1`（公開・レート制限なし） | `POST /contact-us`, `POST /submit-order`（カスタム 3D 注文添付ファイル受付 — `SEC-S3A-03` 参照） | `ContactController`, `SubmitOrderController` |
| **管理者管理プレーン (Admin)** | `/api/v1/admin`（`auth:sanctum`, `verified`, `admin`） | `GET /dashboard`, `/products` CRUD + `form-data`, `import`, `upload`, `temp-uploads/discard`, `DELETE /products/{product}/{images,files}/{id}`, `/categories` CRUD + `form-data`, `/tags`, `/attributes`, `/reviews` および返信モデレーション, `GET /users`, `GET /orders/{order?}`, `GET /contact-messages` | `AdminDashboardController`, `AdminProductController`, `AdminCategoryController`, `AdminTagController`, `AdminAttributeController`, `AdminReviewController`, `AdminUserController`, `AdminSubmitOrderController`, `AdminContactMessageController` |
| **3D ワールドアセットブリッジ** | `/api/v1/user/assets`（`AuthenticateWithOnceBasic`） | `GET /categories`, `GET /categories/{category}`, `GET /products/{product}`（`SEC-S3A-04` 参照）, `GET /search`, `GET /avatars`, `GET /avatars/{avatar}` | `UserAssetController` |
| **バックエンド Web・署名付き DL** | `/`（`routes/web.php`） | `GET /`（Swagger UI）, `GET /docs/openapi.yaml`, `GET /auth/{register,redirect,callback}`, `POST /logout`, `GET /download/{file}`（`signed`）, `POST /upload`（`auth`）, `POST /callback`（Parsian クロスサイト POST 転送） | `ApiDocumentationController`, `LoginController`, `RegisterController`, `FileUploadController` |

### 3.2 主要ソースモジュールと公開シンボル表

| モジュールパス | LOC | レイヤ | 主な公開シンボル | アーキテクチャ責務 |
| :--- | :---: | :--- | :--- | :--- |
| `openapi.yaml` | 1,822 | コントラクト | OpenAPI `3.1.0`（`69` パス / `91` 操作） | `/docs/openapi.yaml` で配信されるローカル正規 API スキーマ（`/user/assets/*` に `assetBearerAuth` 採用）。 |
| `app/Models/Product.php` | 329 | モデル | `Product`, `setDelevileryTimeAttribute`, `setSlugAttribute`, `getIsFreeAttribute`, `getUrlAttribute`, `toSitemapTag`, `scopeCreatedByAdmin`, `category`, `images`, `files` | 価格、無料判定、サイトマップフック、画像・ファイル関連を持つ中核 3D アセットエンティティ。 |
| `app/Services/CheckoutService.php` | 278 | サービス | `CheckoutService`, `state`, `accountRedirect`, `initiatePayment`, `verify`, `initiateOrderRepayment` | 注文作成、Parsian SOAP 決済開始、検証、および `product_user` 権限付与を制御（`SEC-S3A-01`, `SEC-S3A-06`）。 |
| `app/Services/AdminProductService.php` | 268 | サービス | `AdminProductService`, `paginate`, `find`, `nextSku`, `formData`, `store`, `update`, `delete`, `removeImage`, `removeFile`, `import`, `discardTempUpload` | 管理者カタログのライフサイクル、Excel 取込、一時チャンクアップロード確定、メディア削除。 |
| `app/Http/Controllers/Api/V1/UserAssetController.php` | 255 | コントローラ | `UserAssetController`, `getCategories`, `getCategoryProducts`, `getProduct`, `search`, `getAvatars`, `getAvatar` | `world-3d-client` 向けプログラマティック 3D アセットカタログ・DL ブリッジ（`SEC-S3A-04`）。 |
| `app/Imports/ProductImport.php` | 225 | インポート | `ProductImport`, `array`, `chunkSize` | リモートアセット取得ジョブ（`DownloadFileJob`）を発行する Maatwebsite Excel バッチ取込器。 |
| `app/Services/ProductService.php` | 212 | サービス | `ProductService`, `list`, `latestProducts`, `findBySku`, `similarProducts`, `paginateForCategory`, `paginateForTag` | ストアフロント商品一覧、検索フィルタ、カテゴリ/タグページング、類似商品取得（`SEC-S3A-07`, `PERF-S3A-01`）。 |
| `app/Http/Controllers/Api/V1/ProductController.php` | 168 | コントローラ | `ProductController`, `index`, `show`, `reviews`, `storeReview`, `updateReview`, `storeReviewReply`, `updateReviewReply`, `storeFilters` | 公開カタログ参照および認証済みレビュー・返信ワークフロー。 |
| `app/Models/Category.php` | 160 | モデル | `Category`, `getUrlAttribute`, `getBreadcrumbAttribute`, `toSitemapTag`, `parent`, `children`, `products`, `image` | 3D カテゴリの階層分類およびパンくずリスト（`Breadcrumb`）解決。 |
| `app/Models/User.php` | 156 | モデル | `User`, `role`, `hasRole`, `orders`, `transactions`, `products`, `hasPurchased`, `tickets`, `hasReviewed` | Sanctum トークン、文字列ロール項目、購入リレーションを保持する市民モデル（`SEC-S3A-07`）。 |
| `app/Services/CartService.php` | 151 | サービス | `CartService`, `items`, `snapshot`, `add`, `update`, `remove`, `clear` | セッション/ユーザー単位のカート状態管理と小計計算。 |
| `app/Http/Controllers/FileUploadController.php` | 148 | コントローラ | `FileUploadController`, `upload` | 大容量 3D アーカイブ・モデル向け Pion 分割アップロードハンドラ（`SEC-S3A-06`）。 |
| `app/Http/Controllers/Api/V1/AdminProductController.php` | 144 | コントローラ | `AdminProductController`, `index`, `formData`, `store`, `show`, `update`, `destroy`, `import`, `destroyImage`, `destroyFile`, `upload`, `discardTempUpload` | 管理者向け商品 CRUD および分割ファイル取り込み REST エンドポイント。 |
| `app/Rules/SecureFile.php` | 136 | バリデーション | `SecureFile`, `validate` | `.glb`/`.gltf`/`.fbx`/`.bin` の拡張子のみ検証し `>=10MB` の内容スキャンをスキップする検証ルール（`SEC-S3A-06`）。 |
| `app/Services/TicketService.php` | 126 | サービス | `TicketService`, `paginateForUser`, `store`, `show`, `update`, `delete`, `respond`, `downloadAttachment`, `downloadResponseAttachment` | 市民サポートチケット CRUD、担当者返信、非公開添付ファイル配信。 |
| `app/Http/Controllers/Auth/LoginController.php` | 120 | コントローラ | `LoginController`, `redirect`, `callback`, `logout` | `accounts.irpsc.com` と連携する**タイムトンネル統合認証 (Time-Tunnel SSO)** OAuth 認可フロー。 |
| `app/Parsian/{Parsian,Request,RequestResponse}.php` | 309 | ゲートウェイ | `Parsian`, `Request::send`, `RequestResponse::{success,token,url,redirect}` | Parsian IPG の `SalePaymentRequest` / `ConfirmPayment` をラップするネイティブ SOAP クライアント。 |
| `app/Models/{Order,File}.php`・`app/Policies/ProductPolicy.php` | 210+ | 認可 / ドメイン | `Order::isPaid`, `File::getUrlAttribute`, `ProductPolicy::download` | 支払済判定、無期限署名付き URL 発行、ダウンロード認可ポリシー（`SEC-S3A-01`, `SEC-S3A-02`, `SEC-S3A-05`）。 |
| `app/Jobs/DownloadFileJob.php` | 60+ | キュージョブ | `DownloadFileJob`, `handle` | リモート画像・GLB をストレージへ書き込むバックグラウンド取得ジョブ（`SEC-S3A-05` SSRF）。 |

---

## 4. コントラクト検証・セキュリティ監査結果・修正ロードマップ

### 4.1 リポジトリ間コントラクト検証マトリクス

| コントラクト / 連携領域 | ソース検証済みベースライン状態 (`8e83d14a7d6f`) | 整合性 / リスク状態 |
| :--- | :--- | :---: |
| **`openapi.yaml` 対 `shared-contracts`** | ローカル `openapi.yaml`（OpenAPI 3.1.0、`69` パス / `91` 操作）は `/user/assets/*` に `assetBearerAuth` を定義する一方、`shared-contracts/openapi/shop-3d-api/openapi.yaml` は矛盾する bearer/JWT メタデータ付きで旧 `basicAuth` を保持（**8 ハンクに跨る 36B 乖離**）。 | **乖離 (`MR-S3A-04`)** |
| **`shop-3d-web` (Next.js 16) 整合性** | `shop-3d-web/lib/*` の全 **72** API 呼び出しが `routes/api.php` と一致。**移植性リスク:** `shop-3d-web` は 4 エンドポイント（管理商品・管理カテゴリ・ユーザープロフィール・チケット）で `multipart/form-data` 付き生 HTTP `PUT` を送信するため、`composer.json` が `php: ^8.3` を許容していても **PHP 8.4** の `request_parse_body()` が必須。 | **PHP 8.4 必須** |
| **決済レール（Parsian IPG 対 PSC/PSD）** | 現在は法定通貨 **Parsian IPG SOAP**（`pec.shaparak.ir`）のみで、**PSC/PSD ウォレットレールは `0`**。`CheckoutService` に `DB::transaction()` / `lockForUpdate()` がなく、状態変更を伴う `GET /checkout/verify` を公開し、SOAP 失敗時に未検証クエリ `status` を書き込み、`config/payment-gateway.php:4` にハードコードされた既定加盟店 ID フォールバックを含む。 | **致命的 (`MR-S3A-01`, `MR-S3A-05`)** |
| **3D アセットアップロード・DL 制御** | `POST /api/v1/submit-order` が未認証の任意ファイルを公開ディスクに保存し `docker/nginx/default.conf` が `/storage/` 配下の `*.php` 実行を許可。`ProductPolicy::download()` は `where('status', 0)` を欠き、`UserAssetController::getProduct()` は所有権検証を欠き、`File::getUrlAttribute()` は無期限署名付き URL を発行。 | **致命的 (`MR-S3A-01`, `MR-S3A-02`)** |
| **RBAC・CORS・レート制限** | `spatie/laravel-permission 6.25` は導入済みだが完全未使用（文字列 `User::$role` を使用）。`RateLimiter::for('api')` はデッドコード（適用ルート `0`）。`config/cors.php` が `supports_credentials: true` で `localhost`/開発オリジンをハードコードし、`trustProxies('*')` を設定。`User::$hidden` が平文 `access_token`/`refresh_token` を除外漏れ。 | **要強化 (`MR-S3A-03`)** |

### 4.2 セキュリティ・テスト・性能フォレンジック監査結果 (`AUDIT-v2026.12.19-R3`)

既存の `origin/main` 脆弱性はすべて `task-hub` 修正ワークパッケージとして透明に記録されています（ドキュメント波では本番コードを変更せず、実際の認証情報や加盟店 ID は一切記載しません）：

| 指摘 ID | 深刻度 | ソース箇所 | 検証済みフォレンジック所見 |
| :--- | :---: | :--- | :--- |
| **`SEC-S3A-01`** | **CRITICAL** | `app/Services/CheckoutService.php:135, 157-164`; `app/Models/Order.php:104-107` | ゼロコスト決済バイパス：Parsian SOAP 検証失敗時、`CheckoutService::verify()` がクライアント制御のクエリパラメータ `status`（例：`status=0`）を `transactions.status` と `orders.status` に保存し、未払注文を支払済（`Order::isPaid() === true`）にして有料 3D ダウンロードを解放。 |
| **`SEC-S3A-02`** | **CRITICAL** | `app/Policies/ProductPolicy.php:39-44`; `app/Http/Resources/ProductResource.php:15, 67` | ゼロコスト有料 3D アセット DL バイパス：`ProductPolicy::download()` が `where('status', 0)` なしで注文存在を確認するため、未払チェックアウト注文を作成するだけで `GET /api/v1/products/{sku}` から無期限署名付き DL URL が取得可能。 |
| **`SEC-S3A-03`** | **CRITICAL** | `app/Http/Requests/Api/StoreSubmitOrderRequest.php:44`; `app/Services/SubmitOrderService.php:24`; `docker/nginx/default.conf:23-34` | 公開ウェブルートへの未認証任意ファイルアップロード（RCE / Stored XSS）：`POST /api/v1/submit-order` が MIME/拡張子検証なしで `public` ディスク（`/storage/attachments/`）に保存し、Nginx が `/storage/` を拒否せず `/var/www/html/public` 配下の `*.php` を実行。 |
| **`SEC-S3A-04`** | **CRITICAL** | `app/Http/Controllers/Api/V1/UserAssetController.php:100-121` | 有料 3D アセット露出 IDOR：`GET /api/v1/user/assets/products/{product}` がユーザー所有権を検証せず任意の商品 ID に対する無期限署名付きリンク `$file->url` を返却。 |
| **`SEC-S3A-05`** | **HIGH** | `app/Http/Requests/Api/StoreAvatarRequest.php:21-22`; `app/Jobs/DownloadFileJob.php:37-38`; `app/Models/File.php:48-51`; `app/Http/Controllers/Api/V1/{AvatarController,BuildPackageController}.php` | `DownloadFileJob` の無保護な `file_get_contents($this->url)` による `public/avatars/*.png`・`products/*.glb` への SSRF、無期限署名付き URL（`URL::signedRoute`）、未認証の `AvatarController::download()` および `BuildPackageController` による非公開/有料アセット露出。 |
| **`SEC-S3A-06`** | **HIGH** | `app/Services/CheckoutService.php:84-232`; `config/payment-gateway.php:4`; `routes/web.php:42-44`; `app/Rules/SecureFile.php:79-104`; `app/Services/AdminProductService.php:209,245-266` | `DB::transaction`/`lockForUpdate` 欠如（二重履行競合）、未認証で状態変更する `GET /checkout/verify`、`config/payment-gateway.php:4` のハードコード既定 Parsian 加盟店 ID、未使用の非管理者 100 MB `POST /upload`、`SecureFile` の拡張子のみ検証と `>=10MB` スキャン省略、および `0777` ディレクトリ作成。 |
| **`SEC-S3A-07`** | **MEDIUM** | `app/Providers/AppServiceProvider.php:31-33`; `app/Support/IntendedUrl.php:17`; `app/Services/ProductService.php:170-174`; `config/cors.php:22-43`; `bootstrap/app.php:20-27`; `app/Models/User.php:23-46`; `.github/workflows/metarang-core.yml:37` | 未使用レート制限（適用ルート `0`）、`str_starts_with` によるオープンリダイレクト迂回、`ProductService` の未グループ化 `orWhere` による下書き商品・非公開アバター漏洩、`credentials: true` 付き開発 CORS オリジンと `trustProxies('*')`、`User::$hidden` からの OAuth トークン漏れ、`docker/entrypoint.sh` の一時 `APP_KEY` 生成、`ai-spec-gate` の `security-gate` 依存欠落。 |
| **`TEST-S3A-01`** | **HIGH** | `coverage.xml`（Git 追跡 270 KB）; `tests/Feature/CheckoutTest.php`; `tests/Unit/Services/CheckoutServiceTest.php` | カバレッジの錯覚：追跡中の `coverage.xml` はモック多用により `100%`（`2,935/2,935`）文カバレッジを示す一方、4 件の CRITICAL バイパスすべてを未検出。`spatie/laravel-permission 6.25` も未使用。 |
| **`PERF-S3A-01`** | **HIGH** | `ProductController`, `CategoryController`, `ProductService`, `AvatarService`, `ReviewService`, `AuthenticateWithOnceBasic`, `app/Parsian/*` | 上限なし `take`/`per_page` ページング DoS、全表走査 `ORDER BY RAND()`、`transactions.token` と `product_user(product_id, user_id)` の `UNIQUE`/インデックス欠如、全レビュー画面での `User::count()`、SSO HTTP および Parsian SOAP のタイムアウト未設定。 |
| **`DEBT-S3A-01`** | **MEDIUM** | `composer.json:8` 対 `Dockerfile:6`; `README.md`; `AGENTS.md`; `metarang.dna.json` | `PUT + FormData` に影響する PHP `^8.3` / `8.4` 不整合、旧 README メタデータ（本波で解消）、`AGENTS.md`・`metarang.dna.json` 未整備、`Dockerfile` の Runflare ミラー依存。 |

### 4.3 優先度付き `task-hub` 修正ロードマップ（エピック `MR-ALN-06-MARKET`）

| 優先度 | `Task-UID` | 対象リポジトリ | 主な受入基準 | 検証コマンド |
| :---: | :--- | :--- | :--- | :--- |
| **P0** | `MR-S3A-01-PAYMENT-AND-DOWNLOAD-HOTFIX` | `shop-3d-api` | `CheckoutService::verify()` でクライアント `status` を信頼しない、`DB::transaction()` + `lockForUpdate()` 適用、検証を認証/署名付き `POST` へ移行、`ProductPolicy::download()` で `status=0` 必須化、`UserAssetController::getProduct()` に所有権検証追加、`temporarySignedRoute()` 移行、ハードコード Parsian 加盟店 ID の削除・ローテーション。 | `php artisan test tests/Feature/CheckoutTest.php tests/Unit/Services/CheckoutServiceTest.php` |
| **P0** | `MR-S3A-02-UPLOAD-RCE-SSRF-HARDENING` | `shop-3d-api` | `POST /api/v1/submit-order` およびチケットに `SecureFile` 許可リスト + 非公開ディスク保存を適用、`docker/nginx/default.conf` で `/storage/` 下の `*.php` を遮断、未使用 `POST /upload` を削除、3D マジックバイト検証（`.glb`/`.gltf`/`.fbx`/`.ktx2`）と `>10MB` ストリーミングスキャン実装、`DownloadFileJob` の SSRF 対策強化。 | `php artisan test tests/Unit/Rules/SecureFileTest.php tests/Feature/SubmitOrderTest.php` |
| **P1** | `MR-S3A-03-AUTH-CORS-THROTTLE-HARDENING` | `shop-3d-api` | `throttle:api` および厳格なエンドポイント制限を接続、`parse_url()` で `IntendedUrl` オープンリダイレクト修正、`User` の OAuth トークン暗号化・非表示化および `$fillable` から `role` 除外、本番 CORS 開発オリジン削除、`ProductService` の `orWhere` 漏洩修正とページング上限設定、`APP_KEY` 未設定時の即時終了。 | `vendor/bin/pint --test && php artisan test` |
| **P1** | `MR-S3A-04-CONTRACT-PARITY-AND-SECURITY-TESTS` | `shop-3d-api` + `shared-contracts` + `shop-3d-web` | `shared-contracts/openapi/shop-3d-api/openapi.yaml`（`assetBearerAuth`）同期、`composer.json` の PHP `^8.4` 整合または `shop-3d-web` の `PUT + FormData` を `POST` + `_method=PUT` へ移行、`SEC-S3A-01..07` を網羅する敵対的 PHPUnit テスト追加と追跡 `coverage.xml` 削除。 | `php artisan test && git diff --exit-code openapi.yaml` |
| **P2** | `MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS` | `shop-3d-api` + `commercial-service` + `shared-contracts` | `.github/workflows/metarang-core.yml:37`（`needs: [governance, security-gate]`）修正、`Dockerfile` の Runflare ミラーと旧ラベル置換、`metarang.dna.json`・`AGENTS.md` 追加、未使用 `spatie/laravel-permission` の接続または削除、Parsian IPG と並行する PSC/PSD ウォレット決済仕様策定。 | `vendor/bin/pint --test && composer test` |

### 4.4 API 利用スニペット

```bash
# 1. 公開 3D カタログのページング取得
curl -sS "https://api.model3d.ir/api/v1/products?per_page=20" \
  -H "Accept: application/json"

# 2. Parsian IPG 決済の開始（認証済み Sanctum セッションまたはトークン）
curl -sS -X POST "https://api.model3d.ir/api/v1/checkout/payment" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <SANCTUM_TOKEN>"

# 3. world-3d-client 向け 3D ワールドアセットブリッジ照会（assetBearerAuth）
curl -sS "https://api.model3d.ir/api/v1/user/assets/categories" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <ASSET_BEARER_TOKEN>"
```

---

## 5. 正確なインストール・マイグレーション・起動・Lint・テストコマンド

本番コンテナは **PHP 8.4-FPM (Alpine) + Nginx + MySQL 8.0 + Redis 7.4** で動作します。`shop-3d-web` が `multipart/form-data` 付きの生 `PUT` を送信するため、`request_parse_body()` 互換性を保つ目的でローカル開発でも必ず **PHP 8.4+** を使用してください。

### 5.1 ローカル PHP 8.4 + Composer ワークフロー

```bash
# 1. PHP 依存関係を決定論的にインストール
composer install --prefer-dist --no-interaction

# 2. 環境ファイル初期化およびアプリケーション暗号鍵生成
cp .env.example .env
php artisan key:generate

# 3. MySQL マイグレーション実行と公開ストレージリンク作成
php artisan migrate
php artisan storage:link

# 4. ローカル API サーバー起動（Swagger UI: http://127.0.0.1:8000/）
php artisan serve --host=127.0.0.1 --port=8000

# 5. Laravel Pint コードスタイル検査および PHPUnit 12 / ParaTest 実行
vendor/bin/pint --test
php artisan test
vendor/bin/paratest
```

### 5.2 Docker Compose フルスタック（`PHP 8.4-FPM + Nginx + MySQL 8.0 + Redis 7.4`）

```bash
# 1. storage-init、app (Nginx + PHP 8.4-FPM)、mysql、redis をビルド・起動
docker compose up -d --build

# 2. コンテナ稼働健全性を確認（/up ヘルスチェック、MySQL ping、Redis ping）
docker compose ps

# 3. コンテナ内でマイグレーション、Pint 検査、全 PHPUnit スイートを実行
docker compose exec app php artisan migrate --force
docker compose exec app vendor/bin/pint --test
docker compose exec app php artisan test
```

> **`composer test` に関する注記:** ローカルで `composer test` を実行する前に `composer.json` の `scripts` を確認してください。ベースライン `8e83d14a7d6f` では、`MR-S3A-05` で `composer test` が定義されるまで `php artisan test` および `vendor/bin/phpunit` が正規のテスト実行コマンドです。

---

## 6. 環境変数およびランタイム設定マトリクス

本番 `.env` ファイル、OAuth シークレット、DB パスワード、Parsian 加盟店認証情報は絶対にコミットしないでください。機密変数はすべてデプロイ基盤のシークレットストア（`Dokploy` / `Kubernetes Secrets` / `GitHub Actions Secrets`）から注入してください：

| 変数グループ | キー | 既定値 / 形式 | 用途とセキュリティ上の注意点 |
| :--- | :--- | :--- | :--- |
| **アプリケーション中核** | `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_LOCALE` | `3D RGB`, `production`, `base64:...`, `false`, `https://api.model3d.ir`, `fa` | 本番環境では必ず `APP_DEBUG=false` と永続 32 バイト `APP_KEY` を設定（`docker/entrypoint.sh` の一時生成に依存しない）。 |
| **MySQL 8.0 データベース** | `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | `mysql`, `mysql`, `3306`, `3drgb`, `<DB_USER>`, `<DB_PASSWORD>` | 商品・注文・決済トランザクション・チケット・レビュー・`product_user` 権利を管理する主トランザクション DB。 |
| **Redis 7.4 キャッシュ・キュー・セッション** | `REDIS_CLIENT`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `CACHE_STORE`, `SESSION_DRIVER`, `QUEUE_CONNECTION` | `predis`, `redis`, `6379`, `<REDIS_PASSWORD>`, `redis`, `redis`, `redis` | セッション・キャッシュ・`DownloadFileJob` などの非同期キューを支える内部 Docker DNS（`redis:6379`）。 |
| **フロントエンド・Sanctum・CORS** | `FRONTEND_URL`, `SESSION_DOMAIN`, `SANCTUM_STATEFUL_DOMAINS`, `CORS_ALLOWED_ORIGINS` | `https://model3d.ir`, `.model3d.ir`, `model3d.ir,api.model3d.ir`, `https://model3d.ir` | クロスドメイン Sanctum Cookie、`/callback` リダイレクト先、CORS 許可オリジンを制御（本番では `localhost` を削除、`SEC-S3A-07`）。 |
| **タイムトンネル統合認証 (Time-Tunnel SSO)** | `OAUTH_SERVER_URL`, `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com`, `<CLIENT_ID>`, `<CLIENT_SECRET>` | `LoginController` および `AuthenticateWithOnceBasic` を `WORLD-OF-METARANG/sso-core` に接続。 |
| **Parsian IPG SOAP ゲートウェイ** | `PAYMENT_GATEWAY_MERCHANT_ID` | `<PARSIAN_MERCHANT_PIN>`（シークレットマネージャ必須） | `pec.shaparak.ir` SOAP エンドポイント（`SalePaymentRequest` / `ConfirmPayment`）へ渡す加盟店 PIN。必ず明示指定し、既定ハードコード除去は `MR-S3A-01` で対応。 |
| **可観測性 (Sentry)** | `SENTRY_LARAVEL_DSN`, `SENTRY_TRACES_SAMPLE_RATE`, `LOG_CHANNEL`, `LOG_LEVEL` | `<SENTRY_DSN>`, `0.1`–`1.0`, `stderr`, `info` | 決済・OAuth シークレットをログ出力せずにランタイム例外・SQL トレース・キュー障害を収集。 |
| **Docker ストレージ・起動制御** | `DATA_STORAGE_PATH`, `DATA_SITEMAP_PATH`, `RUN_MIGRATIONS`, `FILESYSTEM_DISK` | `/opt/3dmeta/storage/app`, `/opt/3dmeta/sitemap`, `true`, `local` | 3D バイナリとサイトマップ向けの `www-data`（`82:82`）所有永続ボリューム。`storage/` 全体をマウントしてはならない。 |

---

## 7. `ci-actions@v2` 4段階ゼロオーバーライド品質ゲート

`main` または `staging` 向けのすべての Pull Request は `.github/workflows/metarang-core.yml` から `WORLD-OF-METARANG/ci-actions@v2` を呼び出し、**例外なしの 4 段階必須品質・セキュリティゲート**を通過する必要があります：

1. **`governance` (`reusable-pr-governance.yml@v2`):** `Conventional Commits`、`git commit -s` による DCO 署名、有効な `Citizen-ID`（`HM-\d{4,10}`）、`WORLD-OF-METARANG/task-hub` の `Task-UID` 紐付け、および DCO / `GNU AGPL-3.0` ライセンス同意チェックを強制。
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) および `domain-pr-gates`:** PHP/Laravel Lint（`vendor/bin/pint --test`）、PHPUnit テスト検証、OpenAPI/JSON スキーマ検証、および厳格な `LF` 改行コードを検証。
3. **`security-gate` (`reusable-security-gate.yml@v2`):** `Gitleaks` シークレット検出、`Semgrep SAST` 静的解析、`Trivy` 依存・CVE 検査、サードパーティ GitHub Actions の 40 文字コミット SHA ピン留めを実行し、コード内での静的解析・シークレット検出スキャナのインライン抑制ディレクティブを全面禁止。
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** 紐付けられた `task-hub` 仕様書に対する PR 差分の整合性を検証（`gemini-spec-hard-gate`）。加えて `main` へのプッシュ時に `semantic-release`、`issues` イベント時に `issue-guard` を実行。

> **継続中のフォレンジック監査注記 (`MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS`):** `.github/workflows/metarang-core.yml` 37 行目は現在 `ai-spec-gate.needs: [governance]` のみを指定しており（`security-gate` との同時実行による Gemini `429` レート制限衝突を招く恐れあり）、16〜20 行目には広範なトップレベル `write` 権限が付与されています。両項目は `MR-S3A-05` にて修正予定です。

---

## 8. `task-hub` Issue-First ワークフローと XP 貢献帰属

`main` への直接コミットは禁止されています。すべてのエンジニアリング、セキュリティ修正、コントラクト同期、ドキュメント貢献は、**XP貢献台帳および国際エンジニア実績**で検証済みクレジットを獲得するために **Metarang オープンソースメタバース** の Issue-First プロトコルに従います：

1. **承認済みタスクの着手:** [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) 上の有効な `Task-UID` から開始します（例：第 3 波ドキュメント [`task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106) `MR-README-03-WAVE3`・サブ Issue [`shop-3d-api#47`](https://github.com/WORLD-OF-METARANG/shop-3d-api/issues/47)、プログラムハブ [`task-hub#100`](https://github.com/WORLD-OF-METARANG/task-hub/issues/100) `MR-README-00-INTEL-MESH`、またはセキュリティ修正エピック `MR-ALN-06-MARKET` `MR-S3A-01..05`）。
2. **プッシュ前のサブ Issue 順序と影響範囲確認:** ブランチをプッシュする前に、必ず対象リポジトリのサブ Issue を作成・担当者割当・ラベル付与し、親 `task-hub` Issue のネイティブ Sub-Issue として紐付けてください。`shop-3d-web`、`sso-core`、`shared-contracts`、`world-3d-client` に影響するエンドポイントを変更する前に、`GEMINI.md` と `code-graph/snapshots/repos/shop-3d-api.symbols.json` を確認してください。
3. **DCO 署名・二言語ハンドオフ・7 言語パリティ:** すべてのコミットに `git commit -s` で署名し、`LF`（`\n`）改行コードを厳守し、`docs/tasks/<TASK-UID>/README.md` に英語・ペルシャ語二言語の引き継ぎ文書を記録してください。ルート `README.md` と `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` の完全同期を維持し、4 セクション二言語 PR 本文に `Task-UID`、`Citizen-ID`、`Closes WORLD-OF-METARANG/shop-3d-api#<issue>` を記載してください。通知は Bale ワーキンググループ `5336516852` へ自動配信されます。
4. **5 大ガバナンス保管庫クロスリファレンス:**
   - **保管庫 1 — フォレンジック技術調書 (`audit-engine`):** [`audit-engine/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/technical-analysis.json)
   - **保管庫 2 — AST シンボルスナップショット (`code-graph`):** [`code-graph/snapshots/repos/shop-3d-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/shop-3d-api.symbols.json)
   - **保管庫 3 — 正規 AI エージェントガイド (`repo-topology`):** [`repo-topology/topology/agents-guides/shop-3d-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/shop-3d-api.GEMINI.md)
   - **保管庫 4 — エグゼクティブアーキテクチャ憲章 (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/shop-3d-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/shop-3d-api-charter.md)
   - **保管庫 5 — GEO AI ナレッジ調書 (`metarang-media`):** [`metarang-media/geo-dossiers/shop-3d-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/shop-3d-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## ライブ・ガバナンス、リポジトリ間トポロジー＆マスターシート・グラフ

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **標準ロールとアーキテクチャ層:** `shop-3d-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for 3D marketplace catalog, licensing & asset orders | سرویس API فروشگاه دارایی‌ها و مدل‌های سه‌بعدی متارنگ با Laravel
- **GOV-STAGE-11 デリバリー経路:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **ガバナンス制御プレーン:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [リビング憲法 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上流プロバイダー:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **下流コンシューマー（`LOCKSTEP` ピア）:** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server)
- **登録済みコアアルゴリズム（`GOV-ALGO-10`）:** [`ALG-TOK-08`](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/app/Services/CheckoutService.php#L16-L16) (class CheckoutService) · [中央レジストリ](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **ライブ 10 タブ Master Google Sheet（公開コメント権限ディープリンク）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
