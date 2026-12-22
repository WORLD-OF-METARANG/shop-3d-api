<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | f92900821b98 -->
<div dir="ltr" lang="zh-CN" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / shop-3d-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/shop-3d-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, MySQL 8, Redis 7, OpenAPI 3.1" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="zh-CN" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**官方语言 (7/7):** [English](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ja.md)
> **架构定位 (`backend-distributed` · `REPO-022`):** **Metarang 国际开源元宇宙**官方 3D 数字资产商城后端（`model3d.ir` / 3D RGB），基于 `Laravel 13.46` 与 `PHP 8.4-FPM` 构建，通过 **69 条 OpenAPI 3.1.0 路径 / 91 项操作**为 `shop-3d-web` 与 `world-3d-client` 提供目录检索、分片 3D 文件上传（`.glb`、`.gltf`、`.fbx`、`.bin`）、Parsian IPG SOAP 支付结算、公民订单与工单门户以及 3D 世界资产桥接服务。
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `shop-3d-api` (`REPO-022`)

面向 40 仓库规模 **Metarang 国际开源元宇宙**生态（`GNU AGPL-3.0-only`）的官方无头（`Headless API`）3D 数字资产商城后端，基于 **Laravel 13.46**、**PHP 8.4-FPM + Nginx**、**Laravel Sanctum 4.3**、**MySQL 8.0**、**Redis 7.4**、**Pion Chunk Upload** 与 **Parsian IPG SOAP** 构建。

> **文档溯源声明：** 本规范 `README.md` 全面替代已过时的旧版 `iranpsc/3drgb` README（旧文档错误地指向 Blade/Livewire UI、PHP 8.1 与 MIT 许可证）。下文所有架构事实、符号清单、契约漂移测量与安全审计发现均基于 `AUDIT-v2026.12.19-R3` 对基线提交 `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1`（`origin/main`）的直接源码取证验证。

---

## 1. 架构定位与四维治理分类法 (4D Taxonomy)

`WORLD-OF-METARANG/shop-3d-api`（`REPO-022`）承担 Metarang 3D 资产商城（`model3d.ir` / `api.model3d.ir`）的无头电商交易、3D 二进制资产存储与订单履约职责。前端商城界面已解耦至 `WORLD-OF-METARANG/shop-3d-web`（`Next.js 16`），而 `shop-3d-api` 保留 REST `/api/v1` 接口面、Swagger/OpenAPI 文档（`/`、`/docs/openapi.yaml`）、**时间隧道统一身份认证 (Time-Tunnel SSO)** OAuth 回调（`/auth/*`）、签名文件下载（`/download/{file}`）及 Parsian IPG SOAP 网关回调（`/callback`）。

| 治理维度 | 经源码验证的基线真值 (Ground-Truth) | 规范证据来源 |
| :--- | :--- | :--- |
| **仓库 ID 与标识** | `REPO-022` · `WORLD-OF-METARANG/shop-3d-api`（`world-of-metarang/shop-3d-api`，Composer 包名 `laravel/laravel`） | `audit-engine/catalog/index-40-repos.json` |
| **维度 1 — 学科分支** | `backend-distributed` | `audit-engine/catalog/index-40-repos.json` |
| **维度 2 — 执行平面** | `Backend-Go-Laravel`（`laravel13-php84-3d-marketplace-api`） | `audit-engine/catalog/index-40-repos.json` |
| **维度 3 — 关键性等级** | `Tier-2-Core-Domain` | `audit-engine/catalog/index-40-repos.json` |
| **维度 4 — 审计版本与就绪度** | `AUDIT-v2026.12.19-R3` · **`89%`** 审计就绪评分 | `audit-engine` 审计保险库 |
| **基线提交 SHA (`origin/main`)** | `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1`（`v1.0.63` · Laravel `13.46.0`） | `git rev-parse origin/main` |
| **代码库规模** | **`330`** 个受跟踪文件 · **`15,791`** 行非测试业务代码（总计 `22,713` 行），覆盖 **`234`** 个模块 | 直接 AST 与 Git 扫描 |
| **索引符号与 API 规模** | **`653`** 个导出/索引 AST 符号 · **`69`** 条 OpenAPI 3.1.0 路径 / **`91`** 项操作 | `code-graph/snapshots/repos/shop-3d-api.symbols.json` |
| **自动化测试套件** | **`49`** 个 PHPUnit 12 测试文件 · **`290`** 个测试用例（`6,922` 行测试代码；详见 `TEST-S3A-01` 覆盖率说明） | 测试套件直接审计 |
| **许可证与代码所有权** | `GNU AGPL-3.0-only` · 全局 CODEOWNER `@hosseinqadiri`（注：`composer.json` 仍标为 `MIT`，由 `DEBT-S3A-01` 跟踪） | `LICENSE`、`.github/CODEOWNERS` |
| **原子锁对等仓库** | `shop-3d-web`、`sso-core`、`shared-contracts`、`world-3d-client`、`ci-actions` | 跨仓库依赖网格 |
| **消费的生态域名** | `model3d.ir`、`api.model3d.ir`、`accounts.irpsc.com`、`pec.shaparak.ir` | `technical-analysis.json` |
| **映射 Bale 工作群组** | `repo:shop-3d-api`（`team_chat_id: 5336516852`） | `github-bale-router/kv-seed.json` |

---

## 2. 跨仓库架构与执行流

`shop-3d-api` 位于 Next.js 商城前端（`shop-3d-web`）、3D 世界运行时客户端（`world-3d-client`）、**时间隧道统一身份认证 (Time-Tunnel SSO)**（位于 `accounts.irpsc.com` 的 `sso-core`）、本地/公共文件存储与 Parsian 支付网关（`pec.shaparak.ir`）的核心交汇点。

### 2.1 跨仓库拓扑与爆炸半径图

```mermaid
flowchart LR
    subgraph Consumers["商城前端与 3D 世界客户端"]
        WEB["shop-3d-web (Next.js 16)<br/>72 个 API 调用（4 个原始 PUT+FormData）"]
        W3D["world-3d-client / 外部客户端<br/>/api/v1/user/assets/* · /build-package"]
    end

    subgraph ShopAPI["shop-3d-api (Laravel 13 · PHP 8.4 · REPO-022)"]
        ROUTES["routes/api.php (/api/v1)<br/>69 路径 · 91 操作（0 限流）"]
        CHK["CheckoutService（无 DB::transaction）<br/>Parsian IPG SOAP · 0 PSC/PSD 通道"]
        UPL["FileUploadController + SecureFile<br/>SubmitOrderService + DownloadFileJob"]
        DL["File::getUrlAttribute()<br/>永久签名下载链接 (/download/{file})"]
    end

    subgraph Upstream["认证、存储与支付网关"]
        SSO["sso-core (OAuth + /api/user)"]
        MYSQL["MySQL 8.0 + Redis 7.4"]
        DISK["本地磁盘 + 公共 /storage<br/>（Nginx 未阻止 *.php 执行！）"]
        PARS["Parsian IPG (pec.shaparak.ir)"]
        SC["shared-contracts<br/>openapi/shop-3d-api（36B 漂移）"]
    end

    WEB --> ROUTES
    W3D --> ROUTES
    ROUTES --> CHK & UPL & DL
    ROUTES --> SSO
    CHK --> PARS
    CHK & UPL --> MYSQL
    UPL --> DISK
    SC -. "basicAuth 对比 assetBearerAuth" .-> ROUTES
```

### 2.2 运营执行时序图（Parsian IPG SOAP 结算与 3D 资产履约）

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as 公民买家 (shop-3d-web)
    participant API as shop-3d-api (Laravel 13)
    participant DB as MySQL 8.0
    participant Parsian as Parsian IPG SOAP 网关 (pec.shaparak.ir)

    Buyer->>API: POST /api/v1/checkout/payment (auth:sanctum)
    API->>DB: 创建 Order (status=-1) + Transaction（无事务锁）
    API->>Parsian: SalePaymentRequest (SOAP)
    Parsian-->>API: 返回支付令牌 (Payment Token)
    API-->>Buyer: 重定向至 Parsian 支付网关
    Parsian->>API: POST /callback（未验签参数）-> 302 FRONTEND_URL/verify
    Buyer->>API: GET /api/v1/checkout/verify?Token=...&status=...
    API->>Parsian: ConfirmPayment (SOAP)
    Note over API,DB: 严重漏洞 SEC-S3A-01：验签失败时仍将客户端传入的 status（如 0）写入 Order/Transaction！
    API->>DB: 更新 Order 与 Transaction 并履约 product_user（无 lockForUpdate）
    API-->>Buyer: 返回订单 JSON 与永久签名下载链接 (/download/{file})
```

---

## 3. 代码库解剖、完整端点分组与导出符号表

基线提交 `8e83d14a7d6f` 上的全部 `234` 个非测试源码与配置模块已完成 AST 索引（共 `653` 个导出符号）。核心运行时依赖包括 `laravel/framework ^13.0`、`laravel/sanctum ^4.0`、`pion/laravel-chunk-upload ^1.6`、`maatwebsite/excel ^3.1`、`predis/predis ^3.7.1`、`sentry/sentry-laravel ^4.27`、`spatie/laravel-sitemap ^8.0`、`guzzlehttp/guzzle ^7.15.2` 以及 `spatie/laravel-permission ^6.25`（已安装但未启用）。

### 3.1 完整端点分组（`routes/api.php` — 69 路径 / 91 操作 + `routes/web.php`）

| 端点分组 | 路径前缀与认证中间件 | 代表性端点与操作 | 核心控制器 |
| :--- | :--- | :--- | :--- |
| **商城目录与发现** | `/api/v1`（公开，可选 Sanctum 会话） | `GET /products`、`GET /products/store-filters`、`GET /products/{sku}`、`GET /products/{sku}/reviews`、`GET /categories`、`GET /categories/popular`、`GET /categories/top-level`、`GET /categories/{slug}`、`GET /tags/{slug}/products`、`GET /avatars`、`GET /avatars/{avatar}`、`GET /avatars/{avatar}/download`、`GET /build-package` | `ProductController`、`CategoryController`、`TagController`、`AvatarController`、`BuildPackageController` |
| **会话认证与评论** | `/api/v1`（`auth:sanctum`） | `GET /user`、`POST /logout`、`POST /products/{sku}/reviews`、`PUT /reviews/{review}`、`POST /reviews/{review}/replies`、`PUT /review-replies/{reply}` | `AuthController`、`ProductController` |
| **购物车、结算与 IPG** | `/api/v1`（公开购物车 + `auth:sanctum` 支付 + 公开 `verify`） | `GET/POST/PUT/DELETE /cart/{product?}`、`GET /checkout`、`POST /checkout/account`、`POST /checkout/payment`、`POST /orders/{order}/pay`、`GET /checkout/verify` | `CartController`、`CheckoutController` |
| **公民账户门户** | `/api/v1/user`（`auth:sanctum`、`verified`） | `GET /dashboard`、`GET /profile`、`PUT /profile`、`GET /orders`、`GET /orders/{order}`、`GET /avatars`、`POST /avatars` | `UserDashboardController`、`UserProfileController`、`UserOrderController`、`UserAvatarController` |
| **支持工单** | `/api/v1/tickets`（`auth:sanctum`、`verified`） | `GET/POST /`、`GET/PUT/DELETE /{ticket}`、`POST /{ticket}/responses`、`GET /{ticket}/attachment`、`GET /{ticket}/responses/{response}/attachment` | `TicketController` |
| **公开定制订单与联系** | `/api/v1`（公开且无限流） | `POST /contact-us`、`POST /submit-order`（定制 3D 订单附件接收 — 详见 `SEC-S3A-03`） | `ContactController`、`SubmitOrderController` |
| **后台管理平面 (Admin)** | `/api/v1/admin`（`auth:sanctum`、`verified`、`admin`） | `GET /dashboard`、`/products` CRUD + `form-data`、`import`、`upload`、`temp-uploads/discard`、`DELETE /products/{product}/{images,files}/{id}`、`/categories` CRUD + `form-data`、`/tags`、`/attributes`、`/reviews` 与回复审核、`GET /users`、`GET /orders/{order?}`、`GET /contact-messages` | `AdminDashboardController`、`AdminProductController`、`AdminCategoryController`、`AdminTagController`、`AdminAttributeController`、`AdminReviewController`、`AdminUserController`、`AdminSubmitOrderController`、`AdminContactMessageController` |
| **3D 世界资产桥接** | `/api/v1/user/assets`（`AuthenticateWithOnceBasic`） | `GET /categories`、`GET /categories/{category}`、`GET /products/{product}`（详见 `SEC-S3A-04`）、`GET /search`、`GET /avatars`、`GET /avatars/{avatar}` | `UserAssetController` |
| **后端 Web 与签名下载** | `/`（`routes/web.php`） | `GET /`（Swagger UI）、`GET /docs/openapi.yaml`、`GET /auth/{register,redirect,callback}`、`POST /logout`、`GET /download/{file}`（`signed`）、`POST /upload`（`auth`）、`POST /callback`（Parsian 跨站 POST 转发器） | `ApiDocumentationController`、`LoginController`、`RegisterController`、`FileUploadController` |

### 3.2 核心源码模块与导出符号表

| 模块路径 | 行数 | 分层 | 核心导出符号 | 架构职责 |
| :--- | :---: | :--- | :--- | :--- |
| `openapi.yaml` | 1,822 | 契约 | OpenAPI `3.1.0`（`69` 路径 / `91` 操作） | 在 `/docs/openapi.yaml` 发布的本地规范 API 定义，对 `/user/assets/*` 使用 `assetBearerAuth`。 |
| `app/Models/Product.php` | 329 | 模型 | `Product`、`setDelevileryTimeAttribute`、`setSlugAttribute`、`getIsFreeAttribute`、`getUrlAttribute`、`toSitemapTag`、`scopeCreatedByAdmin`、`category`、`images`、`files` | 核心 3D 资产实体，涵盖定价、免费判定、站点地图钩子及图像/文件关联。 |
| `app/Services/CheckoutService.php` | 278 | 服务 | `CheckoutService`、`state`、`accountRedirect`、`initiatePayment`、`verify`、`initiateOrderRepayment` | 编排订单创建、Parsian SOAP 发起支付、回调校验与 `product_user` 权益发放（`SEC-S3A-01`、`SEC-S3A-06`）。 |
| `app/Services/AdminProductService.php` | 268 | 服务 | `AdminProductService`、`paginate`、`find`、`nextSku`、`formData`、`store`、`update`、`delete`、`removeImage`、`removeFile`、`import`、`discardTempUpload` | 管理端商品目录生命周期、Excel 导入编排、临时分片上传提交与媒体清理。 |
| `app/Http/Controllers/Api/V1/UserAssetController.php` | 255 | 控制器 | `UserAssetController`、`getCategories`、`getCategoryProducts`、`getProduct`、`search`、`getAvatars`、`getAvatar` | 面向 `world-3d-client` 的编程式 3D 资产目录与下载桥接（`SEC-S3A-04`）。 |
| `app/Imports/ProductImport.php` | 225 | 导入 | `ProductImport`、`array`、`chunkSize` | 基于 Maatwebsite Excel 的批量导入器，派发远程资产下载任务（`DownloadFileJob`）。 |
| `app/Services/ProductService.php` | 212 | 服务 | `ProductService`、`list`、`latestProducts`、`findBySku`、`similarProducts`、`paginateForCategory`、`paginateForTag` | 商城商品列表、过滤、分类/标签分页与相似推荐（`SEC-S3A-07`、`PERF-S3A-01`）。 |
| `app/Http/Controllers/Api/V1/ProductController.php` | 168 | 控制器 | `ProductController`、`index`、`show`、`reviews`、`storeReview`、`updateReview`、`storeReviewReply`、`updateReviewReply`、`storeFilters` | 公开目录查询与认证后的评论/回复流程。 |
| `app/Models/Category.php` | 160 | 模型 | `Category`、`getUrlAttribute`、`getBreadcrumbAttribute`、`toSitemapTag`、`parent`、`children`、`products`、`image` | 3D 分类层级树与面包屑导航解析。 |
| `app/Models/User.php` | 156 | 模型 | `User`、`role`、`hasRole`、`orders`、`transactions`、`products`、`hasPurchased`、`tickets`、`hasReviewed` | 公民身份模型，包含 Sanctum 令牌、字符串角色字段与购买关系（`SEC-S3A-07`）。 |
| `app/Services/CartService.php` | 151 | 服务 | `CartService`、`items`、`snapshot`、`add`、`update`、`remove`、`clear` | 会话/用户购物车状态与小计计算。 |
| `app/Http/Controllers/FileUploadController.php` | 148 | 控制器 | `FileUploadController`、`upload` | 面向大型 3D 压缩包与模型的 Pion 分片上传处理器（`SEC-S3A-06`）。 |
| `app/Http/Controllers/Api/V1/AdminProductController.php` | 144 | 控制器 | `AdminProductController`、`index`、`formData`、`store`、`show`、`update`、`destroy`、`import`、`destroyImage`、`destroyFile`、`upload`、`discardTempUpload` | 管理端商品 CRUD 与分片文件接入 REST 接口。 |
| `app/Rules/SecureFile.php` | 136 | 校验 | `SecureFile`、`validate` | 上传文件校验器，对 `.glb`/`.gltf`/`.fbx`/`.bin` 仅按扩展名校验且跳过 `>=10MB` 内容扫描（`SEC-S3A-06`）。 |
| `app/Services/TicketService.php` | 126 | 服务 | `TicketService`、`paginateForUser`、`store`、`show`、`update`、`delete`、`respond`、`downloadAttachment`、`downloadResponseAttachment` | 公民支持工单 CRUD、客服回复与私有附件流式下载。 |
| `app/Http/Controllers/Auth/LoginController.php` | 120 | 控制器 | `LoginController`、`redirect`、`callback`、`logout` | 对接 `accounts.irpsc.com` 的**时间隧道统一身份认证 (Time-Tunnel SSO)** OAuth 授权流。 |
| `app/Parsian/{Parsian,Request,RequestResponse}.php` | 309 | 支付网关 | `Parsian`、`Request::send`、`RequestResponse::{success,token,url,redirect}` | 封装 Parsian IPG `SalePaymentRequest` 与 `ConfirmPayment` 的原生 SOAP 客户端。 |
| `app/Models/{Order,File}.php` 与 `app/Policies/ProductPolicy.php` | 210+ | 授权 / 领域 | `Order::isPaid`、`File::getUrlAttribute`、`ProductPolicy::download` | 已支付订单判定、永久签名 URL 生成与下载权限策略（`SEC-S3A-01`、`SEC-S3A-02`、`SEC-S3A-05`）。 |
| `app/Jobs/DownloadFileJob.php` | 60+ | 队列任务 | `DownloadFileJob`、`handle` | 后台 URL 拉取器，将远程图片与 GLB 写入存储（`SEC-S3A-05` SSRF）。 |

---

## 4. 契约验证矩阵、安全审计发现与修复路线图

### 4.1 跨仓库契约验证矩阵

| 契约 / 集成领域 | 经源码验证的基线状态（`8e83d14a7d6f`） | 一致性 / 风险状态 |
| :--- | :--- | :---: |
| **`openapi.yaml` 对比 `shared-contracts`** | 本地 `openapi.yaml`（OpenAPI 3.1.0，`69` 路径 / `91` 操作）在 `/user/assets/*` 使用 `assetBearerAuth`，而 `shared-contracts/openapi/shop-3d-api/openapi.yaml` 仍保留过时的 `basicAuth` 且带有矛盾的 bearer/JWT 元数据（**跨 8 处差异块，共 36 字节漂移**）。 | **漂移 (`MR-S3A-04`)** |
| **`shop-3d-web` (Next.js 16) 一致性** | `shop-3d-web/lib/*` 中的全部 **72** 个接口调用均与 `routes/api.php` 匹配。**可移植性风险：** `shop-3d-web` 在 4 个端点（管理端商品/分类、用户资料、工单）发送原始 HTTP `PUT` + `multipart/form-data`，依赖 **PHP 8.4** `request_parse_body()`，尽管 `composer.json` 允许 `php: ^8.3`。 | **强制要求 PHP 8.4** |
| **支付通道（Parsian IPG 对比 PSC/PSD）** | 当前仅支持法币 **Parsian IPG SOAP**（`pec.shaparak.ir`），**尚无 PSC/PSD 钱包支付通道**。`CheckoutService` 缺少 `DB::transaction()` 与 `lockForUpdate()`，暴露改变状态的 `GET /checkout/verify`，SOAP 失败时写入不可信的查询参数 `status`，且 `config/payment-gateway.php:4` 存在硬编码默认商户 ID 回退值。 | **严重 (`MR-S3A-01`、`MR-S3A-05`)** |
| **3D 资产上传与下载访问控制** | `POST /api/v1/submit-order` 接受未认证任意文件并写入公共磁盘，同时 `docker/nginx/default.conf` 允许执行 `/storage/` 下的 `*.php`；`ProductPolicy::download()` 缺失 `where('status', 0)`；`UserAssetController::getProduct()` 缺少归属校验；`File::getUrlAttribute()` 签发永不过期的签名链接。 | **严重 (`MR-S3A-01`、`MR-S3A-02`)** |
| **RBAC、CORS 与速率限制** | 已安装 `spatie/laravel-permission 6.25` 但完全未使用（实际使用字符串字段 `User::$role`）；`RateLimiter::for('api')` 为死代码（`0` 条路由启用限流）；`config/cors.php` 硬编码 `localhost`/开发源且启用 `supports_credentials: true`；配置 `trustProxies('*')`；`User::$hidden` 遗漏明文 `access_token`/`refresh_token`。 | **待加固 (`MR-S3A-03`)** |

### 4.2 安全、测试与性能取证发现 (`AUDIT-v2026.12.19-R3`)

以下所有既有 `origin/main` 风险均透明登记为 `task-hub` 治理修复工作包（文档波次不修改生产代码，且严禁在文档中暴露任何真实凭证或商户 ID）：

| 发现 ID | 严重级别 | 源码位置 | 经核实的取证结论 |
| :--- | :---: | :--- | :--- |
| **`SEC-S3A-01`** | **CRITICAL** | `app/Services/CheckoutService.php:135, 157-164`；`app/Models/Order.php:104-107` | 零成本支付绕过：Parsian SOAP 校验失败时，`CheckoutService::verify()` 将客户端可控的查询参数 `status`（如 `status=0`）写入 `transactions.status` 与 `orders.status`，将未支付订单标记为已支付（`Order::isPaid() === true`）并解锁付费 3D 资产下载。 |
| **`SEC-S3A-02`** | **CRITICAL** | `app/Policies/ProductPolicy.php:39-44`；`app/Http/Resources/ProductResource.php:15, 67` | 零成本付费 3D 资产下载绕过：`ProductPolicy::download()` 检查用户订单时未过滤 `where('status', 0)`，创建未支付订单即可在 `GET /api/v1/products/{sku}` 获取永久签名下载链接。 |
| **`SEC-S3A-03`** | **CRITICAL** | `app/Http/Requests/Api/StoreSubmitOrderRequest.php:44`；`app/Services/SubmitOrderService.php:24`；`docker/nginx/default.conf:23-34` | 未认证任意文件上传至公共 Web 根目录（RCE / 存储型 XSS）：`POST /api/v1/submit-order` 缺少 MIME/扩展名校验并写入 `public` 磁盘（`/storage/attachments/`），同时 Nginx 执行 `/var/www/html/public` 下 `*.php` 且未拒绝 `/storage/`。 |
| **`SEC-S3A-04`** | **CRITICAL** | `app/Http/Controllers/Api/V1/UserAssetController.php:100-121` | 付费 3D 资产越权访问 (IDOR)：`GET /api/v1/user/assets/products/{product}` 未校验用户所有权即返回任意商品的永久签名下载链接 `$file->url`。 |
| **`SEC-S3A-05`** | **HIGH** | `app/Http/Requests/Api/StoreAvatarRequest.php:21-22`；`app/Jobs/DownloadFileJob.php:37-38`；`app/Models/File.php:48-51`；`app/Http/Controllers/Api/V1/{AvatarController,BuildPackageController}.php` | `DownloadFileJob` 中未受保护的 `file_get_contents($this->url)` 导致 SSRF 并写入 `public/avatars/*.png` 与 `products/*.glb`；永不过期的签名 URL（`URL::signedRoute`）；未认证的 `AvatarController::download()` 与 `BuildPackageController` 泄露未发布或付费资产。 |
| **`SEC-S3A-06`** | **HIGH** | `app/Services/CheckoutService.php:84-232`；`config/payment-gateway.php:4`；`routes/web.php:42-44`；`app/Rules/SecureFile.php:79-104`；`app/Services/AdminProductService.php:209,245-266` | 缺少 `DB::transaction`/`lockForUpdate`（重复履约竞态），未认证且改变状态的 `GET /checkout/verify`，`config/payment-gateway.php:4` 硬编码默认 Parsian 商户 ID，未使用的非管理员 100 MB `POST /upload` 路由，`SecureFile` 仅做扩展名检查且跳过 `>=10MB` 内容扫描，以及以 `0777` 权限创建上传目录。 |
| **`SEC-S3A-07`** | **MEDIUM** | `app/Providers/AppServiceProvider.php:31-33`；`app/Support/IntendedUrl.php:17`；`app/Services/ProductService.php:170-174`；`config/cors.php:22-43`；`bootstrap/app.php:20-27`；`app/Models/User.php:23-46`；`.github/workflows/metarang-core.yml:37` | 死代码限流器（`0` 条限流路由）；`str_starts_with` 导致的开放重定向前缀绕过；`ProductService` 未分组 `orWhere` 泄露草稿商品与私有头像；生产环境残留开发 CORS 源并开启 `credentials: true` 与 `trustProxies('*')`；`User::$hidden` 遗漏明文 OAuth 令牌；`docker/entrypoint.sh` 临时生成 `APP_KEY`；`ai-spec-gate` 缺少对 `security-gate` 的依赖。 |
| **`TEST-S3A-01`** | **HIGH** | `coverage.xml`（Git 跟踪 270 KB）；`tests/Feature/CheckoutTest.php`；`tests/Unit/Services/CheckoutServiceTest.php` | 覆盖率假象：受跟踪的 `coverage.xml` 报告 `100%`（`2,935/2,935`）语句覆盖率，但因高度依赖 Mock 而漏检全部 4 个 CRITICAL 安全绕过；`spatie/laravel-permission 6.25` 处于闲置状态。 |
| **`PERF-S3A-01`** | **HIGH** | `ProductController`、`CategoryController`、`ProductService`、`AvatarService`、`ReviewService`、`AuthenticateWithOnceBasic`、`app/Parsian/*` | 无上限 `take`/`per_page` 分页 DoS、全表 `ORDER BY RAND()` 查询、`transactions.token` 与 `product_user(product_id, user_id)` 缺少 `UNIQUE`/索引、每页评论执行全表 `User::count()` 以及 SSO HTTP 与 Parsian SOAP 缺少超时配置。 |
| **`DEBT-S3A-01`** | **MEDIUM** | `composer.json:8` 对比 `Dockerfile:6`；`README.md`；`AGENTS.md`；`metarang.dna.json` | PHP `^8.3` 与 `8.4` 声明不一致影响 `PUT + FormData`，旧版 README 过时（本波次已解决），缺失 `AGENTS.md` / `metarang.dna.json`，以及 `Dockerfile` 依赖 Runflare 镜像源。 |

### 4.3 `task-hub` 优先级修复路线图（史诗 `MR-ALN-06-MARKET`）

| 优先级 | `Task-UID` | 目标仓库 | 核心验收标准 | 验证命令 |
| :---: | :--- | :--- | :--- | :--- |
| **P0** | `MR-S3A-01-PAYMENT-AND-DOWNLOAD-HOTFIX` | `shop-3d-api` | 在 `CheckoutService::verify()` 中禁止信任客户端 `status`；使用 `DB::transaction()` + `lockForUpdate()`；将校验迁移为认证/签名 `POST`；在 `ProductPolicy::download()` 强制 `status=0`；在 `UserAssetController::getProduct()` 校验所有权；迁移至 `temporarySignedRoute()`；清除并轮换硬编码 Parsian 商户 ID。 | `php artisan test tests/Feature/CheckoutTest.php tests/Unit/Services/CheckoutServiceTest.php` |
| **P0** | `MR-S3A-02-UPLOAD-RCE-SSRF-HARDENING` | `shop-3d-api` | 对 `POST /api/v1/submit-order` 与工单启用 `SecureFile` 白名单及私有磁盘存储；在 `docker/nginx/default.conf` 禁止 `/storage/` 下执行 `*.php`；移除闲置 `POST /upload`；增加 3D 魔数校验（`.glb`/`.gltf`/`.fbx`/`.ktx2`）与 `>10MB` 流式扫描；加固 `DownloadFileJob` 防御 SSRF。 | `php artisan test tests/Unit/Rules/SecureFileTest.php tests/Feature/SubmitOrderTest.php` |
| **P1** | `MR-S3A-03-AUTH-CORS-THROTTLE-HARDENING` | `shop-3d-api` | 绑定 `throttle:api` 及严格端点限流器；通过 `parse_url()` 修复 `IntendedUrl` 开放重定向；加密并隐藏 `User` OAuth 令牌并从 `$fillable` 移除 `role`；生产环境移除开发 CORS 源；修复 `ProductService` `orWhere` 泄露并限制分页上限；缺失 `APP_KEY` 时快速失败。 | `vendor/bin/pint --test && php artisan test` |
| **P1** | `MR-S3A-04-CONTRACT-PARITY-AND-SECURITY-TESTS` | `shop-3d-api` + `shared-contracts` + `shop-3d-web` | 同步 `shared-contracts/openapi/shop-3d-api/openapi.yaml`（`assetBearerAuth`）；将 `composer.json` 对齐 PHP `^8.4` 或把 `shop-3d-web` 的 `PUT + FormData` 迁移为 `POST` + `_method=PUT`；新增覆盖 `SEC-S3A-01..07` 的对抗性 PHPUnit 测试并移除受跟踪的 `coverage.xml`。 | `php artisan test && git diff --exit-code openapi.yaml` |
| **P2** | `MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS` | `shop-3d-api` + `commercial-service` + `shared-contracts` | 修复 `.github/workflows/metarang-core.yml:37`（`needs: [governance, security-gate]`）；替换 `Dockerfile` 中的 Runflare 镜像源与旧标签；补齐 `metarang.dna.json` 与 `AGENTS.md`；接入或移除闲置的 `spatie/laravel-permission`；在 Parsian IPG 旁定义 PSC/PSD 钱包支付通道规范。 | `vendor/bin/pint --test && composer test` |

### 4.4 API 调用示例

```bash
# 1. 分页浏览公开 3D 资产目录
curl -sS "https://api.model3d.ir/api/v1/products?per_page=20" \
  -H "Accept: application/json"

# 2. 发起 Parsian IPG 支付结算（需已认证的 Sanctum 会话或令牌）
curl -sS -X POST "https://api.model3d.ir/api/v1/checkout/payment" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <SANCTUM_TOKEN>"

# 3. 面向 world-3d-client 查询 3D 世界资产桥接（assetBearerAuth）
curl -sS "https://api.model3d.ir/api/v1/user/assets/categories" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <ASSET_BEARER_TOKEN>"
```

---

## 5. 精确安装、迁移、启动、代码规范与测试命令

生产容器基于 **PHP 8.4-FPM (Alpine) + Nginx + MySQL 8.0 + Redis 7.4** 运行。由于 `shop-3d-web` 发送原始 `PUT` + `multipart/form-data`，本地开发务必使用 **PHP 8.4+** 以保障 `request_parse_body()` 行为一致。

### 5.1 本地 PHP 8.4 + Composer 工作流

```bash
# 1. 确定性安装 PHP 依赖
composer install --prefer-dist --no-interaction

# 2. 初始化环境变量并生成应用加密密钥
cp .env.example .env
php artisan key:generate

# 3. 执行 MySQL 数据库迁移并建立公共存储软链
php artisan migrate
php artisan storage:link

# 4. 本地启动 API 服务（Swagger UI 位于 http://127.0.0.1:8000/）
php artisan serve --host=127.0.0.1 --port=8000

# 5. 执行 Laravel Pint 代码规范校验与 PHPUnit 12 / ParaTest 测试
vendor/bin/pint --test
php artisan test
vendor/bin/paratest
```

### 5.2 Docker Compose 全栈运行 (`PHP 8.4-FPM + Nginx + MySQL 8.0 + Redis 7.4`)

```bash
# 1. 构建并启动 storage-init、app (Nginx + PHP 8.4-FPM)、mysql 与 redis
docker compose up -d --build

# 2. 检查容器健康状态（/up 健康检查、MySQL ping、Redis ping）
docker compose ps

# 3. 在容器内运行数据库迁移、Pint 校验与完整 PHPUnit 测试套件
docker compose exec app php artisan migrate --force
docker compose exec app vendor/bin/pint --test
docker compose exec app php artisan test
```

> **关于 `composer test` 的说明：** 在本地运行 `composer test` 前请确认 `composer.json` 的 `scripts` 定义；在基线提交 `8e83d14a7d6f` 上，标准测试入口为 `php artisan test` 与 `vendor/bin/phpunit`（`composer test` 别名计划在 `MR-S3A-05` 中接入）。

---

## 6. 环境变量与运行时配置矩阵

严禁提交生产 `.env` 文件、OAuth 密钥、数据库密码或 Parsian 商户凭据。所有敏感配置必须通过部署平台的密钥管理器（`Dokploy` / `Kubernetes Secrets` / `GitHub Actions Secrets`）注入：

| 变量分组 | 键名 | 默认值 / 格式 | 用途与安全注意事项 |
| :--- | :--- | :--- | :--- |
| **应用核心** | `APP_NAME`、`APP_ENV`、`APP_KEY`、`APP_DEBUG`、`APP_URL`、`APP_LOCALE` | `3D RGB`、`production`、`base64:...`、`false`、`https://api.model3d.ir`、`fa` | 生产环境必须设置 `APP_DEBUG=false` 并提供持久化的 32 字节 `APP_KEY`（避免依赖 `docker/entrypoint.sh` 临时生成）。 |
| **MySQL 8.0 数据库** | `DB_CONNECTION`、`DB_HOST`、`DB_PORT`、`DB_DATABASE`、`DB_USERNAME`、`DB_PASSWORD` | `mysql`、`mysql`、`3306`、`3drgb`、`<DB_USER>`、`<DB_PASSWORD>` | 存储商品、订单、交易、工单、评论及 `product_user` 权益的核心事务数据库。 |
| **Redis 7.4 缓存 / 队列 / 会话** | `REDIS_CLIENT`、`REDIS_HOST`、`REDIS_PORT`、`REDIS_PASSWORD`、`CACHE_STORE`、`SESSION_DRIVER`、`QUEUE_CONNECTION` | `predis`、`redis`、`6379`、`<REDIS_PASSWORD>`、`redis`、`redis`、`redis` | 内部 Docker DNS（`redis:6379`），支撑会话、缓存与 `DownloadFileJob` 等异步队列任务。 |
| **前端、Sanctum 与 CORS** | `FRONTEND_URL`、`SESSION_DOMAIN`、`SANCTUM_STATEFUL_DOMAINS`、`CORS_ALLOWED_ORIGINS` | `https://model3d.ir`、`.model3d.ir`、`model3d.ir,api.model3d.ir`、`https://model3d.ir` | 控制跨子域 Sanctum 状态 Cookie、`/callback` 跳转目标与 CORS 来源（生产环境移除 `localhost` 条目；详见 `SEC-S3A-07`）。 |
| **时间隧道统一身份认证 (Time-Tunnel SSO)** | `OAUTH_SERVER_URL`、`OAUTH_CLIENT_ID`、`OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com`、`<CLIENT_ID>`、`<CLIENT_SECRET>` | 将 `LoginController` 与 `AuthenticateWithOnceBasic` 绑定至 `WORLD-OF-METARANG/sso-core`。 |
| **Parsian IPG SOAP 网关** | `PAYMENT_GATEWAY_MERCHANT_ID` | `<PARSIAN_MERCHANT_PIN>`（必须通过密钥管理器注入） | 调用 `pec.shaparak.ir` SOAP 接口（`SalePaymentRequest` / `ConfirmPayment`）所需的商户 PIN；始终显式覆盖，移除硬编码回退由 `MR-S3A-01` 跟踪。 |
| **可观测性 (Sentry)** | `SENTRY_LARAVEL_DSN`、`SENTRY_TRACES_SAMPLE_RATE`、`LOG_CHANNEL`、`LOG_LEVEL` | `<SENTRY_DSN>`、`0.1`–`1.0`、`stderr`、`info` | 采集运行时异常、SQL 性能追踪与队列故障，严禁记录支付或 OAuth 密钥。 |
| **Docker 存储与启动** | `DATA_STORAGE_PATH`、`DATA_SITEMAP_PATH`、`RUN_MIGRATIONS`、`FILESYSTEM_DISK` | `/opt/3dmeta/storage/app`、`/opt/3dmeta/sitemap`、`true`、`local` | 归属 `www-data`（`82:82`）的宿主机持久化卷，用于 3D 文件与站点地图；切勿挂载整个 `storage/` 目录。 |

---

## 7. `ci-actions@v2` 四重零妥协质量门禁

所有指向 `main` 或 `staging` 的 Pull Request 均由 `.github/workflows/metarang-core.yml` 调用 `WORLD-OF-METARANG/ci-actions@v2` 执行 **4 道强制质量与安全门禁**：

1. **`governance` (`reusable-pr-governance.yml@v2`)：** 强制校验 `Conventional Commits`、`git commit -s` DCO 签名、合法 `Citizen-ID`（`HM-\d{4,10}`）、已关联的 `WORLD-OF-METARANG/task-hub` `Task-UID` 以及勾选的 DCO / `GNU AGPL-3.0` 许可声明。
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) 与 `domain-pr-gates`：** 执行 PHP/Laravel 规范校验（`vendor/bin/pint --test`）、PHPUnit 测试、OpenAPI/JSON 架构验证以及严格 `LF` 换行符检查。
3. **`security-gate` (`reusable-security-gate.yml@v2`)：** 运行 `Gitleaks` 密钥扫描、`Semgrep SAST` 静态分析、`Trivy` 依赖与 CVE 扫描、第三方 GitHub Actions 40 位 Commit SHA 锁定检查，并严禁在代码中使用任何内联静态分析或密钥扫描器屏蔽指令。
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`)：** 对照关联的 `task-hub` 需求规格校验 PR 变更一致性（`gemini-spec-hard-gate`），并配合 `semantic-release`（推送至 `main` 时触发）与 `issue-guard`（工单事件触发）。

> **活跃取证审计提示 (`MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS`)：** `.github/workflows/metarang-core.yml` 第 37 行当前声明 `ai-spec-gate.needs: [governance]` 而非 `[governance, security-gate]`（可能与 `security-gate` 并发触发 Gemini `429` 限流冲突），且第 16–20 行设置了过宽的顶层 `write` 权限。两项均已纳入 `MR-S3A-05` 修复计划。

---

## 8. `task-hub` Issue-First 工作流与 XP 贡献归属

禁止直接向 `main` 分支提交代码。所有工程研发、安全修复、契约同步与文档贡献均须遵循 **Metarang 国际开源元宇宙** Issue-First 协议，以在 **XP 贡献积分账本与国际工程履历** 中获得经验证的积分记录：

1. **认领已批准任务：** 从 [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) 的活跃 `Task-UID` 启动工作，例如第三波文档任务 [`task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106)（`MR-README-03-WAVE3`，关联子工单 [`shop-3d-api#47`](https://github.com/WORLD-OF-METARANG/shop-3d-api/issues/47)）、总纲中心 [`task-hub#100`](https://github.com/WORLD-OF-METARANG/task-hub/issues/100)（`MR-README-00-INTEL-MESH`）或安全修复史诗 `MR-ALN-06-MARKET`（`MR-S3A-01..05`）。
2. **推送前子工单顺序与爆炸半径核查：** 在推送任何特性分支前，必须先创建仓库子工单、指派负责人、标注分类标签，并将其作为原生 Sub-Issue 关联至父级 `task-hub` 工单。修改任何影响 `shop-3d-web`、`sso-core`、`shared-contracts` 或 `world-3d-client` 的端点前，请先查阅 `GEMINI.md` 与 `code-graph/snapshots/repos/shop-3d-api.symbols.json`。
3. **DCO 签名、双语交付与 7 语言同步：** 每次提交使用 `git commit -s` 签名并保持严格 `LF`（`\n`）换行，在 `docs/tasks/<TASK-UID>/README.md` 撰写英波双语交付说明，保持根目录 `README.md` 与 `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` 全量同步，并在四段式双语 PR 模板中填写 `Task-UID`、`Citizen-ID` 与 `Closes WORLD-OF-METARANG/shop-3d-api#<issue>`。通知将自动路由至 Bale 工作群组 `5336516852`。
4. **五大治理保险库交叉引用：**
   - **保险库 1 — 技术取证档案 (`audit-engine`)：** [`audit-engine/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/technical-analysis.json)
   - **保险库 2 — AST 符号快照 (`code-graph`)：** [`code-graph/snapshots/repos/shop-3d-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/shop-3d-api.symbols.json)
   - **保险库 3 — 规范 AI 智能体指南 (`repo-topology`)：** [`repo-topology/topology/agents-guides/shop-3d-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/shop-3d-api.GEMINI.md)
   - **保险库 4 — 执行架构宪章 (`executive-specs`)：** [`executive-specs/architecture/dossiers/backend-distributed/shop-3d-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/shop-3d-api-charter.md)
   - **保险库 5 — GEO AI 知识档案 (`metarang-media`)：** [`metarang-media/geo-dossiers/shop-3d-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/shop-3d-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## 实时治理、跨仓库拓扑与主表（Master Sheet）图谱

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **规范角色与架构层:** `shop-3d-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for 3D marketplace catalog, licensing & asset orders | سرویس API فروشگاه دارایی‌ها و مدل‌های سه‌بعدی متارنگ با Laravel
- **GOV-STAGE-11 交付路径:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **治理控制平面仓库:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [动态治理宪章 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上游提供方:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **下游消费方（`LOCKSTEP` 协同节点）:** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server)
- **已编目核心算法（`GOV-ALGO-10`）:** [`ALG-TOK-08`](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/app/Services/CheckoutService.php#L16-L16) (class CheckoutService) · [中央注册表](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **10 标签页主 Google Sheet 实时公开链接（Commenter 权限）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
