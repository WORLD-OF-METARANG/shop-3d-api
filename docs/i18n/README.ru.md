<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | f92900821b98 -->
<div dir="ltr" lang="ru-RU" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / shop-3d-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/shop-3d-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, MySQL 8, Redis 7, OpenAPI 3.1" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ru-RU" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Официальные языки (7/7):** [English](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/docs/i18n/README.ja.md)
> **Архитектурная роль (`backend-distributed` · `REPO-022`):** Официальный бэкенд маркетплейса цифровых 3D-активов **Метавселенной Метаранг** (`model3d.ir` / 3D RGB) на базе `Laravel 13.46` и `PHP 8.4-FPM`, обеспечивающий каталог, фрагментированную загрузку 3D-файлов (`.glb`, `.gltf`, `.fbx`, `.bin`), оплату через `Parsian IPG SOAP`, порталы заказов и тикетов граждан, а также мост 3D-активов через **69 маршрутов и 91 операцию OpenAPI 3.1.0** для `shop-3d-web` и `world-3d-client`.
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `shop-3d-api` (`REPO-022`)

Официальный headless-бэкенд маркетплейса цифровых 3D-активов для 40-репозиторной открытой экосистемы **Метавселенной Метаранг** (`GNU AGPL-3.0-only`), построенный на **Laravel 13.46**, **PHP 8.4-FPM + Nginx**, **Laravel Sanctum 4.3**, **MySQL 8.0**, **Redis 7.4**, **Pion Chunk Upload** и **Parsian IPG SOAP**.

> **Уведомление о происхождении документации:** Данный канонический `README.md` заменяет устаревший файл `iranpsc/3drgb` (который ошибочно ссылался на Blade/Livewire UI, PHP 8.1 и лицензию MIT). Все архитектурные факты, перечни символов, измерения расхождений контрактов и результаты аудита безопасности ниже верифицированы напрямую по базовому коммиту `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (`origin/main`) в рамках релиза `AUDIT-v2026.12.19-R3`.

---

## 1. Архитектурная роль и 4D-таксономия управления

Репозиторий **`WORLD-OF-METARANG/shop-3d-api`** (`REPO-022`) выступает headless-бэкендом электронной коммерции, хранения 3D-бинарников и выдачи покупок для маркетплейса 3D-активов Метаранг (`model3d.ir` / `api.model3d.ir`). Слой витрины вынесен в `WORLD-OF-METARANG/shop-3d-web` (`Next.js 16`), тогда как `shop-3d-api` обслуживает REST API `/api/v1`, интерактивную документацию Swagger/OpenAPI (`/`, `/docs/openapi.yaml`), OAuth-обработчики **Единого входа «Туннель времени» (SSO)** (`/auth/*`), подписанные загрузки файлов (`/download/{file}`) и обратный вызов платёжного шлюза `Parsian IPG SOAP` (`/callback`).

| Измерение управления | Верифицированное значение (Ground-Truth) | Канонический источник |
| :--- | :--- | :--- |
| **ID репозитория и имя** | `REPO-022` · `WORLD-OF-METARANG/shop-3d-api` (`world-of-metarang/shop-3d-api`, пакет Composer `laravel/laravel`) | `audit-engine/catalog/index-40-repos.json` |
| **Измерение 1 — Научная ветвь** | `backend-distributed` | `audit-engine/catalog/index-40-repos.json` |
| **Измерение 2 — Плоскость исполнения** | `Backend-Go-Laravel` (`laravel13-php84-3d-marketplace-api`) | `audit-engine/catalog/index-40-repos.json` |
| **Измерение 3 — Уровень критичности** | `Tier-2-Core-Domain` | `audit-engine/catalog/index-40-repos.json` |
| **Измерение 4 — Версия аудита и готовность** | `AUDIT-v2026.12.19-R3` · индекс готовности **`89%`** | Хранилище аудита `audit-engine` |
| **Базовый коммит (`origin/main`)** | `8e83d14a7d6f2c019af4a55c3e550b5ac6caeab1` (`v1.0.63` · Laravel `13.46.0`) | `git rev-parse origin/main` |
| **Масштаб кодовой базы** | **`330`** отслеживаемых файлов · **`15,791`** строк нетестового кода (`22,713` всего) в **`234`** модулях | Прямое сканирование AST и git |
| **Индексированные символы и API** | **`653`** экспортируемых/индексированных символа AST · **`69`** путей OpenAPI 3.1.0 / **`91`** операция | `code-graph/snapshots/repos/shop-3d-api.symbols.json` |
| **Автоматизированные тесты** | **`49`** файлов тестов PHPUnit 12 · **`290`** тест-кейсов (`6,922` строк тестов; см. оговорку покрытия `TEST-S3A-01`) | Прямой аудит набора тестов |
| **Лицензия и владение кодом** | `GNU AGPL-3.0-only` · глобальный CODEOWNER `@hosseinqadiri` (в `composer.json` всё ещё указано `MIT`, задача `DEBT-S3A-01`) | `LICENSE`, `.github/CODEOWNERS` |
| **Партнёры атомарной блокировки** | `shop-3d-web`, `sso-core`, `shared-contracts`, `world-3d-client`, `ci-actions` | Граф межрепозиторных зависимостей |
| **Потребляемые домены экосистемы** | `model3d.ir`, `api.model3d.ir`, `accounts.irpsc.com`, `pec.shaparak.ir` | `technical-analysis.json` |
| **Рабочая группа Bale** | `repo:shop-3d-api` (`team_chat_id: 5336516852`) | `github-bale-router/kv-seed.json` |

---

## 2. Межрепозиторная архитектура и потоки выполнения

`shop-3d-api` находится на стыке витрины Next.js (`shop-3d-web`), клиентов 3D-мира (`world-3d-client`), **Единого входа «Туннель времени» (SSO)** (`sso-core` на `accounts.irpsc.com`), локального/публичного файлового хранилища и платёжного шлюза Parsian IPG (`pec.shaparak.ir`).

### 2.1 Топология связей и граф радиуса поражения

```mermaid
flowchart LR
    subgraph Consumers["Клиенты витрины и 3D-мира"]
        WEB["shop-3d-web (Next.js 16)<br/>72 вызова API (4 сырых PUT+FormData)"]
        W3D["world-3d-client / Внешние клиенты<br/>/api/v1/user/assets/* · /build-package"]
    end

    subgraph ShopAPI["shop-3d-api (Laravel 13 · PHP 8.4 · REPO-022)"]
        ROUTES["routes/api.php (/api/v1)<br/>69 путей · 91 операция (0 Throttle)"]
        CHK["CheckoutService (нет DB::transaction)<br/>Parsian IPG SOAP · 0 рельсов PSC/PSD"]
        UPL["FileUploadController + SecureFile<br/>SubmitOrderService + DownloadFileJob"]
        DL["File::getUrlAttribute()<br/>Постоянные подписанные URL (/download/{file})"]
    end

    subgraph Upstream["Аутентификация, хранилище и шлюз"]
        SSO["sso-core (OAuth + /api/user)"]
        MYSQL["MySQL 8.0 + Redis 7.4"]
        DISK["Локальный диск + публичный /storage<br/>(Выполнение *.php в Nginx не закрыто!)"]
        PARS["Parsian IPG (pec.shaparak.ir)"]
        SC["shared-contracts<br/>openapi/shop-3d-api (расхождение 36B)"]
    end

    WEB --> ROUTES
    W3D --> ROUTES
    ROUTES --> CHK & UPL & DL
    ROUTES --> SSO
    CHK --> PARS
    CHK & UPL --> MYSQL
    UPL --> DISK
    SC -. "basicAuth против assetBearerAuth" .-> ROUTES
```

### 2.2 Последовательность выполнения (Оплата через Parsian IPG SOAP и выдача активов)

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Покупатель-гражданин (shop-3d-web)
    participant API as shop-3d-api (Laravel 13)
    participant DB as MySQL 8.0
    participant Parsian as Шлюз Parsian IPG SOAP (pec.shaparak.ir)

    Buyer->>API: POST /api/v1/checkout/payment (auth:sanctum)
    API->>DB: Создать Order (status=-1) + Transaction (без TX-блокировки)
    API->>Parsian: SalePaymentRequest (SOAP)
    Parsian-->>API: Платёжный токен (Payment Token)
    API-->>Buyer: Редирект на платёжный шлюз Parsian
    Parsian->>API: POST /callback (непроверенные параметры) -> 302 FRONTEND_URL/verify
    Buyer->>API: GET /api/v1/checkout/verify?Token=...&status=...
    API->>Parsian: ConfirmPayment (SOAP)
    Note over API,DB: КРИТИЧНО SEC-S3A-01: при отказе записывает клиентский query status (напр. 0) в Order/Transaction!
    API->>DB: Обновить Order и Transaction + выдать product_user (без lockForUpdate)
    API-->>Buyer: JSON заказа + постоянные подписанные ссылки (/download/{file})
```

---

## 3. Анатомия кодовой базы, группы эндпоинтов и экспортируемые символы

Все `234` нетестовых модуля кода и конфигурации на коммите `8e83d14a7d6f` проиндексированы через AST (`653` символа). Зависимости времени выполнения включают `laravel/framework ^13.0`, `laravel/sanctum ^4.0`, `pion/laravel-chunk-upload ^1.6`, `maatwebsite/excel ^3.1`, `predis/predis ^3.7.1`, `sentry/sentry-laravel ^4.27`, `spatie/laravel-sitemap ^8.0`, `guzzlehttp/guzzle ^7.15.2` и `spatie/laravel-permission ^6.25` (установлен, но не используется).

### 3.1 Полные группы эндпоинтов (`routes/api.php` — 69 путей / 91 операция + `routes/web.php`)

| Группа эндпоинтов | Префикс и middleware аутентификации | Основные маршруты и операции | Контроллеры |
| :--- | :--- | :--- | :--- |
| **Каталог витрины и поиск** | `/api/v1` (Публичный, опциональный контекст Sanctum) | `GET /products`, `GET /products/store-filters`, `GET /products/{sku}`, `GET /products/{sku}/reviews`, `GET /categories`, `GET /categories/popular`, `GET /categories/top-level`, `GET /categories/{slug}`, `GET /tags/{slug}/products`, `GET /avatars`, `GET /avatars/{avatar}`, `GET /avatars/{avatar}/download`, `GET /build-package` | `ProductController`, `CategoryController`, `TagController`, `AvatarController`, `BuildPackageController` |
| **Сессионный Auth и отзывы** | `/api/v1` (`auth:sanctum`) | `GET /user`, `POST /logout`, `POST /products/{sku}/reviews`, `PUT /reviews/{review}`, `POST /reviews/{review}/replies`, `PUT /review-replies/{reply}` | `AuthController`, `ProductController` |
| **Корзина, оформление и IPG** | `/api/v1` (Публичная корзина + оплата `auth:sanctum` + публичный `verify`) | `GET/POST/PUT/DELETE /cart/{product?}`, `GET /checkout`, `POST /checkout/account`, `POST /checkout/payment`, `POST /orders/{order}/pay`, `GET /checkout/verify` | `CartController`, `CheckoutController` |
| **Личный кабинет гражданина** | `/api/v1/user` (`auth:sanctum`, `verified`) | `GET /dashboard`, `GET /profile`, `PUT /profile`, `GET /orders`, `GET /orders/{order}`, `GET /avatars`, `POST /avatars` | `UserDashboardController`, `UserProfileController`, `UserOrderController`, `UserAvatarController` |
| **Тикеты поддержки** | `/api/v1/tickets` (`auth:sanctum`, `verified`) | `GET/POST /`, `GET/PUT/DELETE /{ticket}`, `POST /{ticket}/responses`, `GET /{ticket}/attachment`, `GET /{ticket}/responses/{response}/attachment` | `TicketController` |
| **Индивидуальные заказы и обратная связь** | `/api/v1` (Публичный, без лимита запросов) | `POST /contact-us`, `POST /submit-order` (приём вложений для кастомных 3D-заказов — см. `SEC-S3A-03`) | `ContactController`, `SubmitOrderController` |
| **Административная плоскость** | `/api/v1/admin` (`auth:sanctum`, `verified`, `admin`) | `GET /dashboard`, CRUD `/products` + `form-data`, `import`, `upload`, `temp-uploads/discard`, `DELETE /products/{product}/{images,files}/{id}`, CRUD `/categories` + `form-data`, `/tags`, `/attributes`, модерация `/reviews` и ответов, `GET /users`, `GET /orders/{order?}`, `GET /contact-messages` | `AdminDashboardController`, `AdminProductController`, `AdminCategoryController`, `AdminTagController`, `AdminAttributeController`, `AdminReviewController`, `AdminUserController`, `AdminSubmitOrderController`, `AdminContactMessageController` |
| **Мост 3D-активов мира** | `/api/v1/user/assets` (`AuthenticateWithOnceBasic`) | `GET /categories`, `GET /categories/{category}`, `GET /products/{product}` (см. `SEC-S3A-04`), `GET /search`, `GET /avatars`, `GET /avatars/{avatar}` | `UserAssetController` |
| **Веб-маршруты и подписанные загрузки** | `/` (`routes/web.php`) | `GET /` (Swagger UI), `GET /docs/openapi.yaml`, `GET /auth/{register,redirect,callback}`, `POST /logout`, `GET /download/{file}` (`signed`), `POST /upload` (`auth`), `POST /callback` (пересылка кросс-сайтового POST от Parsian) | `ApiDocumentationController`, `LoginController`, `RegisterController`, `FileUploadController` |

### 3.2 Ключевые модули исходного кода и экспортируемые символы

| Путь модуля | Строк | Слой | Ключевые экспортируемые символы | Архитектурная ответственность |
| :--- | :---: | :--- | :--- | :--- |
| `openapi.yaml` | 1,822 | Контракт | OpenAPI `3.1.0` (`69` путей / `91` операция) | Локальная схема API на `/docs/openapi.yaml` с `assetBearerAuth` для `/user/assets/*`. |
| `app/Models/Product.php` | 329 | Модель | `Product`, `setDelevileryTimeAttribute`, `setSlugAttribute`, `getIsFreeAttribute`, `getUrlAttribute`, `toSitemapTag`, `scopeCreatedByAdmin`, `category`, `images`, `files` | Базовая сущность 3D-актива: цены, признак бесплатности, генерация sitemap и связи изображений/файлов. |
| `app/Services/CheckoutService.php` | 278 | Сервис | `CheckoutService`, `state`, `accountRedirect`, `initiatePayment`, `verify`, `initiateOrderRepayment` | Оркестрация заказов, инициация Parsian SOAP, верификация и выдача прав `product_user` (`SEC-S3A-01`, `SEC-S3A-06`). |
| `app/Services/AdminProductService.php` | 268 | Сервис | `AdminProductService`, `paginate`, `find`, `nextSku`, `formData`, `store`, `update`, `delete`, `removeImage`, `removeFile`, `import`, `discardTempUpload` | Управление каталогом администратора, импорт Excel, финализация временных загрузок и очистка медиа. |
| `app/Http/Controllers/Api/V1/UserAssetController.php` | 255 | Контроллер | `UserAssetController`, `getCategories`, `getCategoryProducts`, `getProduct`, `search`, `getAvatars`, `getAvatar` | Программный мост каталога и загрузки 3D-активов для `world-3d-client` (`SEC-S3A-04`). |
| `app/Imports/ProductImport.php` | 225 | Импорт | `ProductImport`, `array`, `chunkSize` | Пакетный импортёр Maatwebsite Excel, отправляющий задачи удалённой загрузки (`DownloadFileJob`). |
| `app/Services/ProductService.php` | 212 | Сервис | `ProductService`, `list`, `latestProducts`, `findBySku`, `similarProducts`, `paginateForCategory`, `paginateForTag` | Листинг товаров витрины, фильтрация, пагинация по категориям/тегам и подбор похожих (`SEC-S3A-07`, `PERF-S3A-01`). |
| `app/Http/Controllers/Api/V1/ProductController.php` | 168 | Контроллер | `ProductController`, `index`, `show`, `reviews`, `storeReview`, `updateReview`, `storeReviewReply`, `updateReviewReply`, `storeFilters` | Публичные запросы каталога и авторизованные сценарии отзывов и ответов. |
| `app/Models/Category.php` | 160 | Модель | `Category`, `getUrlAttribute`, `getBreadcrumbAttribute`, `toSitemapTag`, `parent`, `children`, `products`, `image` | Иерархическая таксономия 3D-категорий и расчёт навигационных цепочек (`Breadcrumb`). |
| `app/Models/User.php` | 156 | Модель | `User`, `role`, `hasRole`, `orders`, `transactions`, `products`, `hasPurchased`, `tickets`, `hasReviewed` | Модель гражданина с токенами Sanctum, строковым полем роли и связями покупок (`SEC-S3A-07`). |
| `app/Services/CartService.php` | 151 | Сервис | `CartService`, `items`, `snapshot`, `add`, `update`, `remove`, `clear` | Состояние корзины сессии/пользователя и расчёт промежуточной суммы. |
| `app/Http/Controllers/FileUploadController.php` | 148 | Контроллер | `FileUploadController`, `upload` | Обработчик чанковой загрузки Pion для крупных 3D-архивов и моделей (`SEC-S3A-06`). |
| `app/Http/Controllers/Api/V1/AdminProductController.php` | 144 | Контроллер | `AdminProductController`, `index`, `formData`, `store`, `show`, `update`, `destroy`, `import`, `destroyImage`, `destroyFile`, `upload`, `discardTempUpload` | REST-эндпоинты администрирования товаров и фрагментированной загрузки файлов. |
| `app/Rules/SecureFile.php` | 136 | Валидация | `SecureFile`, `validate` | Валидатор загрузок с проверкой только по расширению для `.glb`/`.gltf`/`.fbx`/`.bin` и пропуском сканирования содержимого при `>=10MB` (`SEC-S3A-06`). |
| `app/Services/TicketService.php` | 126 | Сервис | `TicketService`, `paginateForUser`, `store`, `show`, `update`, `delete`, `respond`, `downloadAttachment`, `downloadResponseAttachment` | CRUD тикетов поддержки, ответы сотрудников и отдача приватных вложений. |
| `app/Http/Controllers/Auth/LoginController.php` | 120 | Контроллер | `LoginController`, `redirect`, `callback`, `logout` | Поток OAuth-авторизации **Единого входа «Туннель времени» (SSO)** через `accounts.irpsc.com`. |
| `app/Parsian/{Parsian,Request,RequestResponse}.php` | 309 | Шлюз | `Parsian`, `Request::send`, `RequestResponse::{success,token,url,redirect}` | Встроенный SOAP-клиент для вызовов `SalePaymentRequest` и `ConfirmPayment` шлюза Parsian IPG. |
| `app/Models/{Order,File}.php` и `app/Policies/ProductPolicy.php` | 210+ | Доступ / Домен | `Order::isPaid`, `File::getUrlAttribute`, `ProductPolicy::download` | Проверка оплаты заказа, генерация бессрочных подписанных URL и политика прав скачивания (`SEC-S3A-01`, `SEC-S3A-02`, `SEC-S3A-05`). |
| `app/Jobs/DownloadFileJob.php` | 60+ | Очередь | `DownloadFileJob`, `handle` | Фоновый загрузчик URL, сохраняющий удалённые изображения и GLB-файлы (SSRF — `SEC-S3A-05`). |

---

## 4. Контракты, результаты аудита безопасности и план устранения

### 4.1 Матрица верификации межрепозиторных контрактов

| Область контракта / интеграции | Подтверждённое состояние (`8e83d14a7d6f`) | Статус паритета / риска |
| :--- | :--- | :---: |
| **`openapi.yaml` против `shared-contracts`** | Локальный `openapi.yaml` (OpenAPI 3.1.0, `69` путей / `91` операция) задаёт `assetBearerAuth` для `/user/assets/*`, тогда как `shared-contracts/openapi/shop-3d-api/openapi.yaml` сохраняет устаревший `basicAuth` с противоречивыми метаданными bearer/JWT (**расхождение 36 байт в 8 фрагментах**). | **РАСХОЖДЕНИЕ (`MR-S3A-04`)** |
| **Совместимость с `shop-3d-web` (Next.js 16)** | Все **72** вызова API в `shop-3d-web/lib/*` соответствуют `routes/api.php`. **Риск переносимости:** `shop-3d-web` отправляет сырой HTTP `PUT` с `multipart/form-data` на 4 эндпоинта (товары и категории админа, профиль, тикеты), что требует `request_parse_body()` из **PHP 8.4**, хотя `composer.json` разрешает `php: ^8.3`. | **Требуется PHP 8.4** |
| **Платёжный контур (Parsian IPG против PSC/PSD)** | Только фиатный **Parsian IPG SOAP** (`pec.shaparak.ir`); **0 рельсов кошельков PSC/PSD**. В `CheckoutService` отсутствуют `DB::transaction()` и `lockForUpdate()`, `GET /checkout/verify` изменяет состояние, при ошибке SOAP записывается клиентский `status`, а `config/payment-gateway.php:4` содержит зашитый резервный ID мерчанта. | **КРИТИЧНО (`MR-S3A-01`, `MR-S3A-05`)** |
| **Контроль загрузки и скачивания 3D-активов** | `POST /api/v1/submit-order` принимает неаутентифицированные произвольные файлы на публичный диск, а `docker/nginx/default.conf` выполняет `*.php` под `/storage/`; `ProductPolicy::download()` не проверяет `where('status', 0)`; `UserAssetController::getProduct()` не проверяет владение; `File::getUrlAttribute()` выдаёт бессрочные подписанные URL. | **КРИТИЧНО (`MR-S3A-01`, `MR-S3A-02`)** |
| **RBAC, CORS и Rate Limiting** | `spatie/laravel-permission 6.25` установлен, но не используется (используется строковое поле `User::$role`); `RateLimiter::for('api')` — мёртвый код (`0` ограниченных маршрутов); `config/cors.php` содержит `localhost`/dev-источники с `supports_credentials: true`; `trustProxies('*')`; `User::$hidden` не скрывает открытые `access_token`/`refresh_token`. | **УСИЛЕНИЕ (`MR-S3A-03`)** |

### 4.2 Выявленные дефекты безопасности, тестирования и производительности (`AUDIT-v2026.12.19-R3`)

Все существующие уязвимости на `origin/main` прозрачно зафиксированы как управляемые рабочие пакеты `task-hub` (в волнах документации рабочий код не изменяется, а реальные учётные данные и ID мерчантов не раскрываются):

| ID находки | Критичность | Расположение в коде | Подтверждённое криминалистическое наблюдение |
| :--- | :---: | :--- | :--- |
| **`SEC-S3A-01`** | **CRITICAL** | `app/Services/CheckoutService.php:135, 157-164`; `app/Models/Order.php:104-107` | Обход оплаты с нулевой стоимостью: при отказе верификации Parsian SOAP метод `CheckoutService::verify()` сохраняет управляемый клиентом query-параметр `status` (например, `status=0`) в `transactions.status` и `orders.status`, помечая неоплаченный заказ как оплаченный (`Order::isPaid() === true`) и открывая доступ к платным 3D-загрузкам. |
| **`SEC-S3A-02`** | **CRITICAL** | `app/Policies/ProductPolicy.php:39-44`; `app/Http/Resources/ProductResource.php:15, 67` | Бесплатный обход скачивания платных 3D-активов: `ProductPolicy::download()` проверяет наличие заказа без фильтра `where('status', 0)`, поэтому создание неоплаченного заказа сразу открывает постоянные подписанные ссылки в `GET /api/v1/products/{sku}`. |
| **`SEC-S3A-03`** | **CRITICAL** | `app/Http/Requests/Api/StoreSubmitOrderRequest.php:44`; `app/Services/SubmitOrderService.php:24`; `docker/nginx/default.conf:23-34` | Неаутентифицированная загрузка произвольных файлов в публичный webroot (RCE / Stored XSS): `POST /api/v1/submit-order` не проверяет MIME/расширение и пишет на диск `public` (`/storage/attachments/`), тогда как Nginx исполняет `*.php` под `/var/www/html/public` без запрета для `/storage/`. |
| **`SEC-S3A-04`** | **CRITICAL** | `app/Http/Controllers/Api/V1/UserAssetController.php:100-121` | IDOR, раскрывающий платные 3D-активы: `GET /api/v1/user/assets/products/{product}` возвращает постоянные подписанные ссылки `$file->url` для любого ID продукта без проверки владения пользователем. |
| **`SEC-S3A-05`** | **HIGH** | `app/Http/Requests/Api/StoreAvatarRequest.php:21-22`; `app/Jobs/DownloadFileJob.php:37-38`; `app/Models/File.php:48-51`; `app/Http/Controllers/Api/V1/{AvatarController,BuildPackageController}.php` | SSRF через незащищённый `file_get_contents($this->url)` в `DownloadFileJob` с записью в `public/avatars/*.png` и `products/*.glb`; бессрочные подписанные URL (`URL::signedRoute`); неаутентифицированный доступ в `AvatarController::download()` и `BuildPackageController` к неопубликованным/платным активам. |
| **`SEC-S3A-06`** | **HIGH** | `app/Services/CheckoutService.php:84-232`; `config/payment-gateway.php:4`; `routes/web.php:42-44`; `app/Rules/SecureFile.php:79-104`; `app/Services/AdminProductService.php:209,245-266` | Отсутствие `DB::transaction`/`lockForUpdate` (гонки повторной выдачи), изменяющий состояние неаутентифицированный `GET /checkout/verify`, зашитый резервный ID мерчанта Parsian в `config/payment-gateway.php:4`, неиспользуемый неадминский `POST /upload` на 100 МБ, проверка 3D-файлов только по расширению и пропуск сканирования `>=10MB` в `SecureFile`, а также права `0777` на директории загрузок. |
| **`SEC-S3A-07`** | **MEDIUM** | `app/Providers/AppServiceProvider.php:31-33`; `app/Support/IntendedUrl.php:17`; `app/Services/ProductService.php:170-174`; `config/cors.php:22-43`; `bootstrap/app.php:20-27`; `app/Models/User.php:23-46`; `.github/workflows/metarang-core.yml:37` | Мёртвый rate limiter (`0` маршрутов); обход Open Redirect через префикс `str_starts_with`; несгруппированный `orWhere` в `ProductService`, раскрывающий черновики и приватные аватары; dev CORS-источники с `credentials: true` и `trustProxies('*')`; открытые OAuth-токены вне `User::$hidden`; эфемерный `APP_KEY` в `docker/entrypoint.sh`; отсутствие зависимости `security-gate` у `ai-spec-gate`. |
| **`TEST-S3A-01`** | **HIGH** | `coverage.xml` (270 КБ в git); `tests/Feature/CheckoutTest.php`; `tests/Unit/Services/CheckoutServiceTest.php` | Иллюзия покрытия: `coverage.xml` заявляет `100%` (`2,935/2,935`) покрытия операторов за счёт моков, но пропускает все 4 критических обхода безопасности; `spatie/laravel-permission 6.25` не задействован. |
| **`PERF-S3A-01`** | **HIGH** | `ProductController`, `CategoryController`, `ProductService`, `AvatarService`, `ReviewService`, `AuthenticateWithOnceBasic`, `app/Parsian/*` | DoS через неограниченные `take`/`per_page`, полнотабличный `ORDER BY RAND()`, отсутствие `UNIQUE`/индексов на `transactions.token` и `product_user(product_id, user_id)`, полный `User::count()` на каждой странице отзывов и отсутствие таймаутов у клиентов SSO HTTP и Parsian SOAP. |
| **`DEBT-S3A-01`** | **MEDIUM** | `composer.json:8` против `Dockerfile:6`; `README.md`; `AGENTS.md`; `metarang.dna.json` | Расхождение PHP `^8.3` и `8.4`, влияющее на `PUT + FormData`, устаревший старый README (устранено в данной волне), отсутствие `AGENTS.md` / `metarang.dna.json` и зависимость от зеркала Runflare в `Dockerfile`. |

### 4.3 Приоритетная дорожная карта устранения в `task-hub` (Эпик `MR-ALN-06-MARKET`)

| Приоритет | `Task-UID` | Целевые репозитории | Ключевые критерии приёмки | Команда верификации |
| :---: | :--- | :--- | :--- | :--- |
| **P0** | `MR-S3A-01-PAYMENT-AND-DOWNLOAD-HOTFIX` | `shop-3d-api` | Исключить доверие клиентскому `status` в `CheckoutService::verify()`; обернуть платежи в `DB::transaction()` + `lockForUpdate()`; перевести верификацию на аутентифицированный/подписанный `POST`; проверять `status=0` в `ProductPolicy::download()`; ограничить `UserAssetController::getProduct()` проверкой владения; перейти на `temporarySignedRoute()`; удалить и перевыпустить резервный ID мерчанта Parsian. | `php artisan test tests/Feature/CheckoutTest.php tests/Unit/Services/CheckoutServiceTest.php` |
| **P0** | `MR-S3A-02-UPLOAD-RCE-SSRF-HARDENING` | `shop-3d-api` | Включить белый список `SecureFile` и приватный диск для `POST /api/v1/submit-order` и тикетов; запретить выполнение `*.php` под `/storage/` в `docker/nginx/default.conf`; удалить неиспользуемый `POST /upload`; добавить проверку magic-bytes 3D-форматов (`.glb`/`.gltf`/`.fbx`/`.ktx2`) и потоковое сканирование `>10MB`; защитить `DownloadFileJob` от SSRF. | `php artisan test tests/Unit/Rules/SecureFileTest.php tests/Feature/SubmitOrderTest.php` |
| **P1** | `MR-S3A-03-AUTH-CORS-THROTTLE-HARDENING` | `shop-3d-api` | Подключить `throttle:api` и строгие лимитеры; исправить Open Redirect в `IntendedUrl` через `parse_url()`; зашифровать и скрыть OAuth-токены `User`, убрать `role` из `$fillable`; удалить dev CORS-источники в продакшене; исправить утечку `orWhere` в `ProductService` и ограничить пагинацию; падать при пустом `APP_KEY`. | `vendor/bin/pint --test && php artisan test` |
| **P1** | `MR-S3A-04-CONTRACT-PARITY-AND-SECURITY-TESTS` | `shop-3d-api` + `shared-contracts` + `shop-3d-web` | Синхронизировать `shared-contracts/openapi/shop-3d-api/openapi.yaml` (`assetBearerAuth`); привести `composer.json` к PHP `^8.4` или перевести `PUT + FormData` в `shop-3d-web` на `POST` с `_method=PUT`; добавить состязательные тесты PHPUnit для `SEC-S3A-01..07` и удалить `coverage.xml` из git. | `php artisan test && git diff --exit-code openapi.yaml` |
| **P2** | `MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS` | `shop-3d-api` + `commercial-service` + `shared-contracts` | Исправить `.github/workflows/metarang-core.yml:37` (`needs: [governance, security-gate]`); заменить зеркало Runflare и устаревшие метки в `Dockerfile`; добавить `metarang.dna.json` и `AGENTS.md`; подключить или удалить `spatie/laravel-permission`; специфицировать кошельковый контур PSC/PSD рядом с Parsian IPG. | `vendor/bin/pint --test && composer test` |

### 4.4 Примеры использования API

```bash
# 1. Просмотр публичного каталога 3D-активов с пагинацией
curl -sS "https://api.model3d.ir/api/v1/products?per_page=20" \
  -H "Accept: application/json"

# 2. Инициация оплаты через Parsian IPG (аутентифицированная сессия/токен Sanctum)
curl -sS -X POST "https://api.model3d.ir/api/v1/checkout/payment" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <SANCTUM_TOKEN>"

# 3. Запрос моста 3D-активов для world-3d-client (assetBearerAuth)
curl -sS "https://api.model3d.ir/api/v1/user/assets/categories" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <ASSET_BEARER_TOKEN>"
```

---

## 5. Точные команды установки, миграций, запуска, линтинга и тестов

Продакшен-контейнеры работают на **PHP 8.4-FPM (Alpine) + Nginx + MySQL 8.0 + Redis 7.4**. Поскольку `shop-3d-web` отправляет сырой `PUT` с `multipart/form-data`, локально всегда используйте **PHP 8.4+** для поддержки `request_parse_body()`.

### 5.1 Локальный цикл разработки (PHP 8.4 + Composer)

```bash
# 1. Детерминированная установка PHP-зависимостей
composer install --prefer-dist --no-interaction

# 2. Инициализация окружения и генерация ключа шифрования
cp .env.example .env
php artisan key:generate

# 3. Применение миграций MySQL и создание симлинка публичного хранилища
php artisan migrate
php artisan storage:link

# 4. Локальный запуск API (Swagger UI доступен на http://127.0.0.1:8000/)
php artisan serve --host=127.0.0.1 --port=8000

# 5. Проверка стиля кода Laravel Pint и запуск наборов PHPUnit 12 / ParaTest
vendor/bin/pint --test
php artisan test
vendor/bin/paratest
```

### 5.2 Полный стек Docker Compose (`PHP 8.4-FPM + Nginx + MySQL 8.0 + Redis 7.4`)

```bash
# 1. Сборка и запуск storage-init, app (Nginx + PHP 8.4-FPM), mysql и redis
docker compose up -d --build

# 2. Проверка состояния контейнеров (healthcheck /up, MySQL ping, Redis ping)
docker compose ps

# 3. Выполнение миграций, проверки Pint и полного набора PHPUnit внутри контейнера
docker compose exec app php artisan migrate --force
docker compose exec app vendor/bin/pint --test
docker compose exec app php artisan test
```

> **Примечание о `composer test`:** Проверьте секцию `scripts` в `composer.json` перед запуском `composer test`; на базовом коммите `8e83d14a7d6f` каноническими точками запуска тестов являются `php artisan test` и `vendor/bin/phpunit` до подключения `composer test` в задаче `MR-S3A-05`.

---

## 6. Матрица переменных окружения и конфигурации времени выполнения

Никогда не коммитьте рабочие файлы `.env`, секреты OAuth, пароли БД или учётные данные мерчанта Parsian. Передавайте чувствительные переменные исключительно через хранилище секретов платформы развёртывания (`Dokploy` / `Kubernetes Secrets` / `GitHub Actions Secrets`):

| Группа переменных | Ключи | Значение по умолчанию / формат | Назначение и требования безопасности |
| :--- | :--- | :--- | :--- |
| **Ядро приложения** | `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_LOCALE` | `3D RGB`, `production`, `base64:...`, `false`, `https://api.model3d.ir`, `fa` | Задавайте `APP_DEBUG=false` и постоянный 32-байтовый `APP_KEY` в продакшене (избегайте эфемерной генерации в `docker/entrypoint.sh`). |
| **База данных MySQL 8.0** | `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | `mysql`, `mysql`, `3306`, `3drgb`, `<DB_USER>`, `<DB_PASSWORD>` | Основное транзакционное хранилище товаров, заказов, транзакций, тикетов, отзывов и прав `product_user`. |
| **Кэш, очереди и сессии Redis 7.4** | `REDIS_CLIENT`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `CACHE_STORE`, `SESSION_DRIVER`, `QUEUE_CONNECTION` | `predis`, `redis`, `6379`, `<REDIS_PASSWORD>`, `redis`, `redis`, `redis` | Внутренний Docker DNS (`redis:6379`) для сессий, кэша и фоновых задач очередей вроде `DownloadFileJob`. |
| **Фронтенд, Sanctum и CORS** | `FRONTEND_URL`, `SESSION_DOMAIN`, `SANCTUM_STATEFUL_DOMAINS`, `CORS_ALLOWED_ORIGINS` | `https://model3d.ir`, `.model3d.ir`, `model3d.ir,api.model3d.ir`, `https://model3d.ir` | Управляет междоменными cookies Sanctum, целью редиректа `/callback` и разрешёнными источниками CORS (удаляйте `localhost` в продакшене; `SEC-S3A-07`). |
| **Единый вход «Туннель времени» (SSO)** | `OAUTH_SERVER_URL`, `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com`, `<CLIENT_ID>`, `<CLIENT_SECRET>` | Связывает `LoginController` и `AuthenticateWithOnceBasic` с `WORLD-OF-METARANG/sso-core`. |
| **Шлюз Parsian IPG SOAP** | `PAYMENT_GATEWAY_MERCHANT_ID` | `<PARSIAN_MERCHANT_PIN>` (обязательно из менеджера секретов) | PIN мерчанта для SOAP-методов `pec.shaparak.ir` (`SalePaymentRequest` / `ConfirmPayment`). Всегда переопределяйте явно; удаление зашитого значения отслеживается в `MR-S3A-01`. |
| **Наблюдаемость (Sentry)** | `SENTRY_LARAVEL_DSN`, `SENTRY_TRACES_SAMPLE_RATE`, `LOG_CHANNEL`, `LOG_LEVEL` | `<SENTRY_DSN>`, `0.1`–`1.0`, `stderr`, `info` | Фиксирует исключения, трассировки SQL и ошибки очередей без логирования платёжных и OAuth-секретов. |
| **Хранилище Docker и запуск** | `DATA_STORAGE_PATH`, `DATA_SITEMAP_PATH`, `RUN_MIGRATIONS`, `FILESYSTEM_DISK` | `/opt/3dmeta/storage/app`, `/opt/3dmeta/sitemap`, `true`, `local` | Постоянные тома хоста с владельцем `www-data` (`82:82`) для 3D-файлов и sitemap; никогда не монтируйте весь каталог `storage/`. |

---

## 7. Четыре обязательных шлюза `ci-actions@v2` (Zero-Override)

Каждый Pull Request в ветки `main` или `staging` контролируется рабочим процессом `.github/workflows/metarang-core.yml`, вызывающим `WORLD-OF-METARANG/ci-actions@v2` через **4 обязательных шлюза без исключений**:

1. **`governance` (`reusable-pr-governance.yml@v2`):** Проверяет `Conventional Commits`, DCO-подпись `git commit -s`, валидный `Citizen-ID` (`HM-\d{4,10}`), привязку к `Task-UID` в `WORLD-OF-METARANG/task-hub` и отметки согласия с DCO и лицензией `GNU AGPL-3.0`.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) и `domain-pr-gates`:** Запускает проверку стиля PHP/Laravel (`vendor/bin/pint --test`), тесты PHPUnit, валидацию схем OpenAPI/JSON и строгий контроль окончаний строк `LF`.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** Выполняет поиск секретов `Gitleaks`, статический анализ `Semgrep SAST`, сканирование зависимостей/CVE `Trivy`, проверку 40-символьного SHA-пиннинга сторонних GitHub Actions и строго запрещает любые встроенные директивы подавления или обхода сканеров в коде.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** Проверяет соответствие диффа PR спецификации связанной задачи в `task-hub` (`gemini-spec-hard-gate`), совместно с `semantic-release` (при `push` в `main`) и `issue-guard` (при событиях `issues`).

> **Активная заметка аудита (`MR-S3A-05-GOVERNANCE-CI-AND-PSC-READINESS`):** В `.github/workflows/metarang-core.yml` на строке 37 указано `ai-spec-gate.needs: [governance]` вместо `[governance, security-gate]` (что способно вызывать коллизии квот Gemini `429` с `security-gate`), а на строках 16–20 заданы широкие права `write` верхнего уровня. Оба пункта запланированы к исправлению в `MR-S3A-05`.

---

## 8. Issue-First процесс в `task-hub` и учёт баллов XP

Прямые коммиты в `main` запрещены. Все инженерные правки, исправления безопасности, синхронизации контрактов и обновления документации следуют протоколу Issue-First **Метавселенной Метаранг** для начисления подтверждённых баллов в **Реестр опыта XP и международного резюме**:

1. **Выбор утверждённой задачи:** Начните с активного `Task-UID` в [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) — например, волны 3 документации [`task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106) (`MR-README-03-WAVE3`, связанная подзадача [`shop-3d-api#47`](https://github.com/WORLD-OF-METARANG/shop-3d-api/issues/47)), хаба программы [`task-hub#100`](https://github.com/WORLD-OF-METARANG/task-hub/issues/100) (`MR-README-00-INTEL-MESH`) или эпика безопасности `MR-ALN-06-MARKET` (`MR-S3A-01..05`).
2. **Порядок создания подзадачи до push и анализ радиуса поражения:** Перед отправкой любой ветки убедитесь, что подзадача репозитория создана, назначена, размечена и привязана как нативный Sub-Issue к родительской задаче `task-hub`. Изучите `GEMINI.md` и `code-graph/snapshots/repos/shop-3d-api.symbols.json` перед изменением любых эндпоинтов, влияющих на `shop-3d-web`, `sso-core`, `shared-contracts` или `world-3d-client`.
3. **Коммит с DCO, двуязычная передача и паритет 7 языков:** Подписывайте каждый коммит (`git commit -s`), сохраняйте исключительно окончания строк `LF` (`\n`), оформляйте двуязычную (английский + персидский) документацию в `docs/tasks/<TASK-UID>/README.md`, синхронизируйте корневой `README.md` с `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` и указывайте `Task-UID`, `Citizen-ID` и `Closes WORLD-OF-METARANG/shop-3d-api#<issue>` в 4-секционном двуязычном шаблоне PR. Уведомления автоматически маршрутизируются в рабочую группу Bale `5336516852`.
4. **Ссылки на все 5 хранилищ управления:**
   - **Хранилище 1 — Криминалистическое досье (`audit-engine`):** [`audit-engine/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/shop-3d-api/technical-analysis.json)
   - **Хранилище 2 — Снимок AST-символов (`code-graph`):** [`code-graph/snapshots/repos/shop-3d-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/shop-3d-api.symbols.json)
   - **Хранилище 3 — Каноническое руководство ИИ-агента (`repo-topology`):** [`repo-topology/topology/agents-guides/shop-3d-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/shop-3d-api.GEMINI.md)
   - **Хранилище 4 — Исполнительный архитектурный устав (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/shop-3d-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/shop-3d-api-charter.md)
   - **Хранилище 5 — GEO-досье знаний для ИИ (`metarang-media`):** [`metarang-media/geo-dossiers/shop-3d-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/shop-3d-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## Живой граф управления, межрепозиторной топологии и Master Sheet

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Каноническая роль и слой:** `shop-3d-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for 3D marketplace catalog, licensing & asset orders | سرویس API فروشگاه دارایی‌ها و مدل‌های سه‌بعدی متارنگ با Laravel
- **Маршрут доставки GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Репозитории плоскости управления:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Живая Конституция `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Поставщики вверх по потоку (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Потребители вниз по потоку (`LOCKSTEP`):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server)
- **Каталогизированные алгоритмы ядра (`GOV-ALGO-10`):** [`ALG-TOK-08`](https://github.com/WORLD-OF-METARANG/shop-3d-api/blob/main/app/Services/CheckoutService.php#L16-L16) (class CheckoutService) · [Центральный реестр](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Единая таблица Master Google Sheet (10 вкладок, публичные ссылки):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
