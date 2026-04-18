# ⚙️ Build Order Execution Plan — UPDATED
### Project: Sharif Disney | Laravel 13 + Filament v5 + Livewire v4 + Next.js 15
### Architecture: Module-Based (`modules/` at project root, sibling of `app/`) | Multi-Team Streams

---

## ⚡ REVISED EXECUTION ORDER

```
STEP 1: Install nwidart/laravel-modules → composer require nwidart/laravel-modules:^13.0
STEP 2: Configure Modules Path → Set to 'modules' in config/modules.php
STEP 3: Scaffold M01 → php artisan module:make ProjectFoundation
STEP 4: Verify Laravel boots → php artisan works + /api/v1/health returns 200
STEP 5: Activate Stream A → Continue development inside modules/
STEP 6: Activate Stream B → Begin after M02 DB schema complete
STEP 7: Activate Stream C → Begin after M05 API endpoints ready
```

---

## 🔴 CRITICAL PATH (Must Never Be Delayed)
```
M01 → M02 → M03 → M04 → M05 → M09 → M10 → M11 → M12
```

## ✂️ MVP CUT LINE
> M01–M16 complete = go-live ready. M17+ are post-launch.

---

## 🔁 PARALLEL STREAMS

| Stream | Owner | Module Path | Starts When |
|--------|-------|------------|------------|
| **A** — Backend Core | Dev 1 | `Modules/ProjectFoundation` → `Auth` → `Catalog` → `Inventory` → `Procurement` | Day 1 |
| **B** — Commerce Engine | Dev 2 | `Modules/Settings` → `Cart` → `Payments` → `Orders` → `Shipping` | After M02 |
| **C** — Frontend | Dev 3 | `Next.js storefront` + `Modules/Customers` | After M05 API ready |
| **D** — Design | Designer | Figma system → component library | Day 1 (independent) |

---

## 🟢 PHASE 1 — MVP EXECUTION

---

### ▶ PRE-STEP — Bootstrap (One-Time)
**Run once. Blocks everything.**

```bash
cd /home/Project/ecommerce
composer require nwidart/laravel-modules:^13.0
php artisan vendor:publish --provider="Nwidart\Modules\LaravelModulesServiceProvider"
# Update config/modules.php to set 'path' => base_path('modules')
# Update composer.json for Modules autoloading if necessary
php artisan module:make ProjectFoundation
```

**Validate:**
```bash
php artisan --version          # Must show Laravel 13.x
php artisan module:list        # Must show ProjectFoundation (enabled)
curl http://localhost:8000/api/v1/health   # Must return {"success":true}
```

---

### ▶ M01 — Project Foundation
**Module:** `modules/ProjectFoundation/`
**Stream A | Week 1 | Blocker for ALL**

- [ ] Confirm `.env` is complete (DB, mail, redis, Sentry DSN)
- [ ] Confirm `ModuleRegistry` registered in `config/app.php`
- [ ] Verify `ProjectFoundationServiceProvider` boots without error
- [ ] Confirm `GET /api/v1/health` returns `{"success":true,...}`
- [ ] Install & configure Telescope: `php artisan telescope:install && php artisan migrate`
- [ ] Install & configure Horizon: `php artisan horizon:install && php artisan migrate`
- [ ] Add `ApiResponse` class to `app/Http/Responses/` (used by all modules)
- [ ] Update `app/Exceptions/Handler.php` → JSON for all `/api/*` routes
- [ ] Configure `spatie/laravel-backup` → set disk to R2/S3 in `config/backup.php`
- [ ] Add daily backup schedule in `routes/console.php`
- [ ] Initialize Pest: `./vendor/bin/pest --init`
- [ ] Write smoke test: `GET /api/v1/health` → 200 + success structure
- [ ] Run: `./vendor/bin/pest tests/Feature/Foundation/`
- [ ] Git commit: `feat(M01): Project Foundation — health check, ApiResponse, exception handler, Telescope, Horizon`
- [ ] Git tag: `v0.1-foundation`

---

### ▶ M02 — Database Architecture
**Module:** `modules/*/database/migrations/` (distributed per module)
**Stream A | Week 1–2 | Blocks M03, M08**

- [ ] Design ERD at dbdiagram.io → export PNG → save to `.agetns/diagrams/erd_v1.png`
- [ ] Create migration in `modules/Auth/database/migrations/`: `users` table
  - UUID PK, name, email, phone, password, currency_preference, is_active, email_verified_at, SoftDeletes
- [ ] Create migration in `modules/Auth/database/migrations/`: Spatie roles/permissions tables
- [ ] Create migration in `modules/Catalog/database/migrations/`: `categories` table
- [ ] Create migration in `modules/Catalog/database/migrations/`: `products` table
- [ ] Create migration in `modules/Catalog/database/migrations/`: `product_variants` table
- [ ] Create migration in `modules/Catalog/database/migrations/`: `product_specifications` table
- [ ] Create migration in `modules/Inventory/database/migrations/`: `stock_movements` table
- [ ] Create migration in `modules/Procurement/database/migrations/`: `suppliers` table
- [ ] Create migration in `modules/Procurement/database/migrations/`: `purchase_orders` + `purchase_order_items`
- [ ] Create migration in `modules/Settings/database/migrations/`: `currencies` table
- [ ] Create migration in `modules/Settings/database/migrations/`: `payment_gateways` table
- [ ] Create migration in `modules/Cart/database/migrations/`: `carts` + `cart_items`
- [ ] Create migration in `modules/Orders/database/migrations/`: `orders` + `order_items`
- [ ] Create migration in `modules/Orders/database/migrations/`: `invoices` table
- [ ] Create migration in `modules/Shipping/database/migrations/`: `shipping_zones` + `shipping_rules`
- [ ] Create migration in `modules/Marketing/database/migrations/`: `coupons` table
- [ ] Run: `php artisan migrate` → verify clean schema
- [ ] Create factories in each module's `Database/Factories/`
- [ ] Create `DatabaseSeeder` calling all module seeders
- [ ] Git commit: `feat(M02): Distributed database schema — all module migrations`
- [ ] Git tag: `v0.2-database`

---

### ▶ M03 — Authentication & RBAC
**Module:** `modules/Auth/`
**Stream A | Week 2–3 | Blocks M04**

#### M03-A: Admin Auth (Filament v5)
- [ ] Install Filament v5: `composer require filament/filament:"^5.0"`
- [ ] Run: `php artisan filament:install --panels`
- [ ] Create `AdminPanelProvider` in `app/Providers/Filament/`
- [ ] Set panel path to `/admin`, guards to `web`
- [ ] Test: `http://localhost:8000/admin/login` loads

#### M03-B: Customer Auth (Sanctum API)
- [ ] Install: `composer require laravel/sanctum` (if not installed)
- [ ] Publish: `php artisan vendor:publish --tag=sanctum-config`
- [ ] Create `modules/Auth/src/Http/Controllers/AuthController.php`
  - `register()`, `login()`, `logout()`, `me()`
- [ ] Add `MustVerifyEmail` to User model
- [ ] Create `modules/Auth/src/Http/Requests/RegisterRequest.php`
- [ ] Create `modules/Auth/src/Http/Requests/LoginRequest.php`
- [ ] Create `modules/Auth/src/Http/Resources/UserResource.php`
- [ ] Create forgot/reset password controllers
- [ ] Install Socialite: `composer require laravel/socialite`
- [ ] Create `modules/Auth/src/Http/Controllers/SocialAuthController.php`
  - `googleRedirect()`, `googleCallback()`
- [ ] Register routes in `modules/Auth/src/Routes/api.php`
- [ ] Write feature tests in `modules/Auth/tests/Feature/`

#### M03-C: RBAC
- [ ] Install: `composer require spatie/laravel-permission` (if not installed)
- [ ] Publish + migrate Spatie permission tables
- [ ] Create `modules/Auth/database/seeders/RoleSeeder.php`
  - Roles: Super Admin, Manager, Staff, Customer
- [ ] Create `modules/Auth/database/seeders/PermissionSeeder.php`
  - Groups: `catalog.*`, `orders.*`, `customers.*`, `payments.*`, `inventory.*`
- [ ] Apply `role` middleware to admin routes
- [ ] Install: `composer require spatie/laravel-activitylog`
- [ ] Configure activity log to auto-log `Auth` model events
- [ ] Git commit: `feat(M03): Auth module — Sanctum API auth, Filament admin, RBAC, Socialite`
- [ ] Git tag: `v0.3-auth`

---

### ▶ M04 — Admin Panel (Filament v5)
**Module:** Filament panel — spans all modules via Filament Resources
**Stream A | Week 3 | Blocks M05**

- [ ] Create custom Filament theme: `php artisan make:filament-theme`
- [ ] Set brand colors in theme CSS (Sharif Disney palette from Figma)
- [ ] Build theme: `npm run build`
- [ ] Register theme in `AdminPanelProvider`
- [ ] Create Navigation Groups in `AdminPanelProvider`:
  - Catalog, Orders, Customers, Procurement, Settings, Analytics
- [ ] Create Filament dashboard widgets:
  - `TotalOrdersWidget`, `TotalRevenueWidget`, `ActiveProductsWidget`, `LowStockWidget`
- [ ] Create `AdminProfilePage` (Filament custom page)
- [ ] Register activity log viewer (Filament table page or plugin)
- [ ] Test: Login → see dashboard → see all nav groups
- [ ] Git commit: `feat(M04): Filament v5 admin panel — custom theme, navigation, dashboard widgets`
- [ ] Git tag: `v0.4-admin-panel`

---

### ▶ M05 — Product Catalog
**Module:** `modules/Catalog/`
**Stream A | Week 4–6 | Blocks M06, M09, M14**

#### M05-A: Categories
- [ ] Create `modules/Catalog/src/Models/Category.php` (parent_id, name, slug, image, meta fields, SoftDeletes)
- [ ] Create `modules/Catalog/src/Http/Resources/CategoryResource.php`
- [ ] Create `modules/Catalog/src/Http/Controllers/CategoryController.php`
- [ ] Create `CategoryResource` Filament resource (CRUD + reorder)
- [ ] Register API route: `GET /api/v1/categories` (tree structure)

#### M05-B: Products
- [ ] Create `modules/Catalog/src/Models/Product.php`
- [ ] Create `modules/Catalog/src/Services/ProductService.php`
- [ ] Create `ProductResource` Filament resource
  - Form tabs: General, Variants, Media, Specifications, SEO
- [ ] Register API routes: `GET /api/v1/products`, `GET /api/v1/products/{slug}`

#### M05-C: Variants
- [ ] Create `modules/Catalog/src/Models/ProductVariant.php`
- [ ] Filament `RelationManager`: variants inside product form
- [ ] API: include variants in product detail response

#### M05-D: Media
- [ ] Install: `composer require spatie/laravel-medialibrary`
- [ ] Add `InteractsWithMedia` to `Product` model
- [ ] Configure R2/S3 disk in `config/filesystems.php`
- [ ] Register `images` media collection with WebP conversion
- [ ] Filament: `SpatieMediaLibraryFileUpload` on product form

#### M05-E: Specifications
- [ ] Add `specifications` JSON column migration to `products`
- [ ] Filament `KeyValue` repeater for specs
- [ ] Include specs in `ProductResource` API response

- [ ] Write feature tests in `modules/Catalog/tests/Feature/`
- [ ] Git commit: `feat(M05): Catalog module — products, categories, variants, media, specs`
- [ ] Git tag: `v0.5-catalog`

---

### ▶ M06 — Inventory & Stock
**Module:** `modules/Inventory/`
**Stream A | Week 6–7 | Blocks M07**

- [ ] Create `modules/Inventory/src/Models/StockMovement.php`
- [ ] Create `modules/Inventory/src/Services/StockService.php`
  - `add(variant, qty, source)`, `deduct(variant, qty, source)`, `adjust(variant, qty, reason)`
- [ ] Create `modules/Inventory/src/Contracts/StockServiceInterface.php` (other modules inject this)
- [ ] Create `modules/Inventory/src/Jobs/CheckLowStockJob.php` (queued, daily schedule)
- [ ] Create `modules/Inventory/src/Listeners/DeductStockOnOrderPlaced.php`
- [ ] Create `modules/Inventory/src/Listeners/ReleaseStockOnOrderCancelled.php`
- [ ] Register listeners in `InventoryServiceProvider`
- [ ] Add `low_stock_threshold` to `product_variants` table (migration)
- [ ] Filament: Stock movements table on variant detail (read-only)
- [ ] Filament: Manual adjustment action (qty + reason field)
- [ ] API: `GET /api/v1/products/{id}/stock`
- [ ] Git commit: `feat(M06): Inventory module — StockService, movements, low-stock alerts`
- [ ] Git tag: `v0.6-inventory`

---

### ▶ M07 — Supplier & Procurement
**Module:** `modules/Procurement/`
**Stream A | Week 7–9**

- [ ] Create `modules/Procurement/src/Models/Supplier.php`
- [ ] Create `modules/Procurement/src/Models/PurchaseOrder.php`
- [ ] Create `modules/Procurement/src/Models/PurchaseOrderItem.php`
- [ ] Create `modules/Procurement/src/Services/ProcurementService.php`
  - `receivePO(po, items[])` → calls `StockServiceInterface::add()` per item (injected via contract)
- [ ] Create `SupplierResource` Filament resource (CRUD)
- [ ] Create `PurchaseOrderResource` Filament resource
  - PO status actions: Draft → Sent → Received → Closed
  - "Receive Stock" action → input qty per item → auto-increment stock
- [ ] PDF PO generation: `spatie/laravel-pdf` → downloadable from Filament
- [ ] Git commit: `feat(M07): Procurement module — suppliers, POs, stock receipt`
- [ ] Git tag: `v0.7-procurement`

---

### ▶ M08 — Multi-Currency & Settings
**Module:** `modules/Settings/`
**Stream B | Week 2–3 | Parallel with M03**

- [ ] Create `modules/Settings/src/Models/Currency.php`
- [ ] Create `modules/Settings/src/Services/CurrencyService.php`
  - `getRate(code)`, `convert(amountEur, currency)`, `format(amount, currency)`
- [ ] Create `modules/Settings/src/Contracts/CurrencyServiceInterface.php` (other modules inject this)
- [ ] Create `modules/Settings/src/Jobs/UpdateExchangeRatesJob.php`
  - Calls Fixer.io API → updates `currencies` table
- [ ] Schedule `UpdateExchangeRatesJob` daily at midnight
- [ ] Create global helper `price_in(eur, currency)` in `app/helpers.php`
- [ ] Create `SetUserCurrencyMiddleware` → reads `?currency=` query or session
- [ ] Seed currencies: EUR(1.0), GBP, USD, BDT
- [ ] Create `modules/Settings/src/Models/PaymentGateway.php`
- [ ] Filament Settings page: Currency list (toggle active, override rate)
- [ ] Filament Settings page: Payment gateway list (toggle, edit encrypted config)
- [ ] API: `GET /api/v1/currencies`
- [ ] Git commit: `feat(M08): Settings module — multi-currency, exchange rates, gateway registry`
- [ ] Git tag: `v0.8-settings`

---

### ▶ M09 — Shopping Cart
**Module:** `modules/Cart/`
**Stream B | Week 4–5 | Blocks M10, M11, M15**

- [ ] Create `modules/Cart/src/Models/Cart.php` + `CartItem.php`
- [ ] Create `modules/Cart/src/Services/CartService.php`
  - `add()`, `update()`, `remove()`, `merge()`, `summary()`, `applyCoupon()` (placeholder)
- [ ] Guest cart: session-based with `cart_session_id` cookie
- [ ] Auth cart: persisted to `carts` + `cart_items` DB tables
- [ ] `CartService::merge()` called on login event (listen to `Login` event)
- [ ] Stock validation in `add()` → calls `StockServiceInterface` (injected from Inventory module)
- [ ] Register routes in `modules/Cart/src/Routes/api.php`:
  - `GET/POST/PATCH/DELETE /api/v1/cart/...`
- [ ] Feature tests: add, update, remove, merge, stock validation fail
- [ ] Git commit: `feat(M09): Cart module — guest+auth cart, stock validation, merge`
- [ ] Git tag: `v0.9-cart`

---

### ▶ M10 — Payment Gateways
**Module:** `modules/Payments/`
**Stream B | Week 5–8 | Blocks M11**

- [ ] Create `modules/Payments/src/Contracts/PaymentGatewayInterface.php`
  - Methods: `charge(Order, payload): PaymentResult`, `refund(Payment, amount): RefundResult`, `supports(currency, region): bool`
- [ ] Create `modules/Payments/src/Services/PaymentGatewayRegistry.php`
  - `availableFor(currency, region)`: queries `payment_gateways` DB → resolves driver class
- [ ] Seed `payment_gateways` table: stripe, paypal, cod, sslcommerz
- [ ] Create `modules/Payments/src/Gateways/StripeGateway.php`
  - Stripe Checkout Session, webhook handler, Stripe Tax
- [ ] Create `modules/Payments/src/Gateways/PayPalGateway.php`
  - Orders API v2, redirect flow, webhook
- [ ] Create `modules/Payments/src/Gateways/CodGateway.php`
  - Sets payment status to `pending_cod`
- [ ] Create `modules/Payments/src/Gateways/SSLCommerzGateway.php`
  - EUR→BDT conversion via `CurrencyServiceInterface` (injected from Settings module), IPN webhook handler
- [ ] Register webhook routes (CSRF-excluded) in `modules/Payments/src/Routes/api.php`
- [ ] Filament: Payment gateway management page (toggle + edit config)
- [ ] Test all gateways in sandbox mode
- [ ] Git commit: `feat(M10): Payments module — gateway registry, Stripe, PayPal, COD, SSLCommerz`
- [ ] Git tag: `v0.10-payments`

---

### ▶ M11 — Checkout
**Module:** `modules/Orders/` (Checkout is part of Orders flow)
**Stream B | Week 8–10 | Blocks M12**

- [ ] Create `modules/Orders/src/Services/CheckoutService.php`
- [ ] Create `modules/Shipping/src/Services/ShippingService.php`
  - `calculate(address, cart)` → returns available methods + costs from `shipping_rules` DB
- [ ] `CheckoutService` steps:
  1. Validate address
  2. Get shipping options via `ShippingServiceInterface` (injected from Shipping module)
  3. Get payment methods via `PaymentGatewayRegistry::availableFor()`
  4. Place order → `OrderService::create()`
  5. Deduct stock → fire `OrderPlaced` event → `Inventory` listens and calls `StockService::deduct()`
  6. Clear cart
  7. Redirect to gateway → `gateway->charge(order)`
- [ ] Create `modules/Orders/src/Services/OrderService.php`
  - `create(cart, address, shipping, gateway)` → creates Order + OrderItems
  - Generates order reference: `ORD-{YEAR}-{RANDOM6}`
  - Fires `OrderPlaced` event
- [ ] Register API routes in `modules/Orders/src/Routes/api.php`:
  - `POST /api/v1/checkout/address`
  - `GET /api/v1/checkout/shipping-methods`
  - `GET /api/v1/checkout/payment-methods`
  - `POST /api/v1/checkout/place-order`
- [ ] Feature tests: guest checkout, auth checkout, stock deduction
- [ ] Git commit: `feat(M11): Checkout — CheckoutService, OrderService, ShippingService`
- [ ] Git tag: `v0.11-checkout`

---

### ▶ M12 — Order Management
**Module:** `modules/Orders/`
**Stream B | Week 10–12 | Blocks M13, M16**

- [ ] Create `modules/Orders/src/Models/Order.php` + `OrderItem.php`
- [ ] Create `OrderResource` Filament (table + detail page)
  - Status action buttons: Processing, Shipped, Delivered, Cancelled
- [ ] Create `modules/Orders/src/Events/OrderStatusChanged.php`
- [ ] Create `modules/Orders/src/Actions/CancelOrderAction.php`
  - Validates pre-shipped, fires stock release event (Inventory listens)
- [ ] API: `POST /api/v1/orders/{id}/cancel`
- [ ] Create `modules/Orders/src/Services/InvoiceService.php`
  - `generate(order)` → renders Blade PDF → stores via Media Library
- [ ] Create `modules/Orders/resources/views/pdf/invoice.blade.php` (professional layout)
- [ ] Listen to `OrderPlaced` → call `InvoiceService::generate()`
- [ ] API: `GET /api/v1/orders/{id}/invoice` (PDF download)
- [ ] API: `GET /api/v1/orders/{id}/tracking` (status timeline)
- [ ] Git commit: `feat(M12): Orders module — workflow, cancellation, invoice, tracking`
- [ ] Git tag: `v0.12-orders`

---

### ▶ M15 — Coupons & Discounts
**Module:** `modules/Marketing/`
**Stream B | Week 5–6 | Parallel with M10**

- [ ] Create `modules/Marketing/src/Models/Coupon.php`
  - Fields: code, type(fixed/percent/free_shipping), value, min_order, max_uses, used_count, expires_at, product_ids[], category_ids[]
- [ ] Create `modules/Marketing/src/Contracts/CouponServiceInterface.php`
- [ ] Create `modules/Marketing/src/Services/CouponService.php`
  - `validate(code, cart)` → returns discount amount or ValidationException
- [ ] `CartService::applyCoupon()` → calls `CouponServiceInterface` (injected — no direct model access)
- [ ] Create `CouponResource` Filament (CRUD)
- [ ] API: `POST /api/v1/cart/coupon`
- [ ] Git commit: `feat(M15): Marketing module — coupons, discount engine`
- [ ] Git tag: `v0.15-coupons`

---

### ▶ M16 — Notifications
**Module:** `modules/Notifications/`
**Stream B | Week 11–12 | Parallel with M12**

- [ ] Configure Brevo SMTP in `.env`
- [ ] Create notification classes in `modules/Notifications/src/Notifications/`:
  - `OrderPlacedNotification` (customer) — order summary + invoice attached
  - `OrderStatusChangedNotification` (customer) — status + tracking link
  - `LowStockNotification` (admin) — product + current stock
  - `NewUserRegisteredNotification` (admin)
- [ ] Create HTML email templates in `modules/Notifications/resources/views/emails/`
- [ ] Register event listeners in `NotificationsServiceProvider` (listens to events from Orders, Auth modules)
- [ ] Add database notification channel → store in-app notifications
- [ ] API: `GET /api/v1/notifications` + `PATCH /api/v1/notifications/{id}/read`
- [ ] Add `notification_preferences` JSON column to `users`
- [ ] Git commit: `feat(M16): Notifications module — Brevo mail, in-app alerts, event listeners`
- [ ] Git tag: `v0.16-notifications`

---

### ▶ M13 — Customer Portal (Next.js)
**Module:** `modules/Customers/` (API) + Next.js frontend
**Stream C | Week 13–16 | Starts after M12 API complete**

- [ ] Create `modules/Customers/src/Http/Controllers/ProfileController.php`
- [ ] Create `modules/Customers/src/Http/Controllers/AddressController.php`
- [ ] Register routes in `modules/Customers/src/Routes/api.php`:
  - `GET/PATCH /api/v1/profile`
  - `GET/POST/PUT/DELETE /api/v1/addresses`
  - `GET /api/v1/orders` (customer's own orders only)
- [ ] Next.js: setup project in `/frontend/` directory
- [ ] Next.js: install `next-intl` (PT/EN), configure locale routing
- [ ] Next.js: `/account/*` protected layout (Sanctum token in httpOnly cookie)
- [ ] Next.js pages: `/account/orders`, `/account/orders/[id]`, `/account/profile`, `/account/addresses`
- [ ] Git commit: `feat(M13): Customers module — profile API + Next.js portal pages`
- [ ] Git tag: `v0.13-customer-portal`

---

### ▶ M14 — Storefront (Next.js)
**Stream C | Week 10–18 | Parallel track with M13**

- [ ] Global Layout: Header (logo, search, cart icon, currency, language switcher)
- [ ] Global Layout: Footer (links, newsletter embed)
- [ ] Page: `/` — Homepage (hero, featured products, category grid)
- [ ] Page: `/products` — Listing (SSR, filters: price, brand, category, color, size)
- [ ] Page: `/products/[slug]` — Product Detail (gallery, variant selector, add-to-cart, specs)
- [ ] Cart drawer (slide-in, persists across pages)
- [ ] Page: `/checkout` — Multi-step (Address → Shipping → Payment → Confirm)
- [ ] Page: `/orders/[ref]/confirmation` — Thank-you page
- [ ] Page: `/orders/[ref]/tracking` — Public tracking timeline
- [ ] Configure `next-pwa` → `manifest.json` + service worker
- [ ] Configure `next/metadata` per page (title, description, OG tags)
- [ ] Add JSON-LD schema: `Product` on product pages
- [ ] Generate `sitemap.xml` via Next.js route handler
- [ ] Git commit: `feat(M14): Storefront — homepage, listing, product detail, checkout, PWA, SEO`
- [ ] Git tag: `v0.14-storefront`

---

## 🟡 PHASE 2 EXECUTION (Weeks 23–36)
> Start after MVP live. Assign by priority from user feedback.

| Module | Location | Est. Duration |
|--------|---------|--------------|
| M17 Reviews | `Modules/Catalog/` | 1 week |
| M18 Wishlist | `Modules/Customers/` | 0.5 week |
| M19 Returns | `Modules/Orders/` | 1.5 weeks |
| M20 Courier | `Modules/Shipping/` | 2 weeks |
| M21 MB Way | `Modules/Payments/` | 1 week |
| M22 Marketing | `Modules/Marketing/` | 1.5 weeks |
| M23 Loyalty | `Modules/Customers/` | 1.5 weeks |
| M24 Reports | `Modules/Analytics/` | 2 weeks |
| M25 2FA | `Modules/Auth/` | 0.5 week |
| M26 Blog | Next.js + Ghost CMS | 0.5 week |

---

## 🔴 PHASE 3 EXECUTION (Weeks 37–50)

| Module | Location | Est. Duration |
|--------|---------|--------------|
| M27 Typesense | `Modules/Catalog/` | 1.5 weeks |
| M28 Mobile API | All Modules | 2 weeks |
| M29 Flutter | Separate repo | 6–8 weeks |
| M30 Affiliate | `Modules/Marketing/` | 0.5 week |
| M31 POS Sync | `Modules/Inventory/` | 2–3 weeks |
| M32 GDPR | All Modules | 1.5 weeks |

---

## 📊 Module → Directory Map (All 32)

> [!IMPORTANT]
> All module paths are relative to **project root** as `modules/{Name}/`. NOT `app/Modules/`.

| Module ID | Name | `modules/` Directory |
|-----------|------|----------------------|
| M01 | Project Foundation | `modules/ProjectFoundation/` |
| M02 | Database Architecture | Distributed across all modules |
| M03 | Auth & RBAC | `modules/Auth/` |
| M04 | Admin Panel (Filament v5) | Filament Resources in each module |
| M05 | Product Catalog | `modules/Catalog/` |
| M06 | Inventory & Stock | `modules/Inventory/` |
| M07 | Procurement | `modules/Procurement/` |
| M08 | Multi-Currency & Settings | `modules/Settings/` |
| M09 | Shopping Cart | `modules/Cart/` |
| M10 | Payment Gateways | `modules/Payments/` |
| M11 | Checkout | `modules/Orders/` (CheckoutService) |
| M12 | Order Management | `modules/Orders/` |
| M13 | Customer Portal | `modules/Customers/` + Next.js |
| M14 | Storefront | Next.js frontend |
| M15 | Coupons & Discounts | `modules/Marketing/` |
| M16 | Notifications | `modules/Notifications/` |
| M17 | Reviews & Ratings | `modules/Catalog/` |
| M18 | Wishlist | `modules/Customers/` |
| M19 | Returns & Refunds | `modules/Orders/` |
| M20 | Shipping & Courier | `modules/Shipping/` |
| M21 | MB Way / Multibanco | `modules/Payments/` (new gateway) |
| M22 | Marketing Tools | `modules/Marketing/` |
| M23 | Loyalty Points | `modules/Customers/` |
| M24 | Reports & Analytics | `modules/Analytics/` |
| M25 | Two-Factor Auth | `modules/Auth/` |
| M26 | Blog / CMS | Next.js + Ghost API |
| M27 | Typesense Search | `modules/Catalog/` |
| M28 | Mobile REST API | All modules |
| M29 | Mobile Apps | Flutter (separate repo) |
| M30 | Affiliate System | `modules/Marketing/` (Rewardful) |
| M31 | POS Sync | `modules/Inventory/` |
| M32 | Security & GDPR | All modules |
