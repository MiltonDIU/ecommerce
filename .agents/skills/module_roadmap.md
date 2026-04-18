# 🗺️ Laravel eCommerce — Module Development Roadmap
### Project: Sharif Disney | Framework: Laravel 13 + Filament v5 + Livewire v4 + Next.js 15

> [!IMPORTANT]
> **Confirmed Stack Versions (April 2026)**
> - Laravel **13**
> - Filament **v5.x** (released Jan 2026 — latest stable as of Apr 2026, v5.5.1)
> - Livewire **v4** (Filament v5 was built specifically for Livewire v4 compatibility)
> - Next.js **15** (frontend storefront)
> - PostgreSQL **16**
> - Architecture: **Modular (nwidart/laravel-modules:^13.0)** — team-isolated, no cross-module model access
> 
> ❌ `app/Modules/` — WRONG path
> ✅ `modules/` (project root) — CORRECT

## 🏗️ Module Directory Map

> [!IMPORTANT]
> All modules live at **`modules/`** in the **project root** — same level as `app/`, `config/`, `routes/`.
> Each module is a **standalone Laravel package** with its own `composer.json`.

### Project Root Structure
```
ecommerce/                ← project root
├── app/                  ← Laravel default structure (keep standard)
│   ├── Http/
│   ├── Models/           ← only shared/global models
│   └── Providers/
├── modules/              ← ALL business modules live here
│   ├── ProjectFoundation/
│   │   ├── composer.json
│   │   ├── src/
│   │   └── database/
│   │   ├── module.json
│   │   ├── app/
│   │   └── config/
│   │   ├── package.json
│   │   ├── routes/
│   │   └── resources/
        others 
│   ├── Catalog/
│   └── ...
├── bootstrap/
│   └── providers.php     ← register each module's ServiceProvider here
├── composer.json         ← root composer: path-repositories for all modules
└── ...
```

| Module ID | Name | `modules/` Path | Stream |
|-----------|------|-----------------|--------|
| M01 | Project Foundation | `modules/ProjectFoundation/` | A |
| M02 | Database Architecture | Distributed across all modules | A |
| M03 | Auth & RBAC | `modules/Auth/` | A |
| M04 | Admin Panel Filament v5 | Filament Resources per module | A |
| M05 | Product Catalog | `modules/Catalog/` | A |
| M06 | Inventory & Stock | `modules/Inventory/` | A |
| M07 | Procurement | `modules/Procurement/` | A |
| M08 | Multi-Currency & Settings | `modules/Settings/` | B |
| M09 | Shopping Cart | `modules/Cart/` | B |
| M10 | Payment Gateways | `modules/Payments/` | B |
| M11 | Checkout | `modules/Orders/` (CheckoutService) | B |
| M12 | Order Management | `modules/Orders/` | B |
| M13 | Customer Portal | `modules/Customers/` + Next.js | C |
| M14 | Storefront | Next.js `/frontend/` | C |
| M15 | Coupons | `modules/Marketing/` | B |
| M16 | Notifications | `modules/Notifications/` | B |
| M17 | Reviews | `modules/Catalog/` | C |
| M18 | Wishlist | `modules/Customers/` | C |
| M19 | Returns & Refunds | `modules/Orders/` | B |
| M20 | Shipping & Courier | `modules/Shipping/` | B |
| M21 | MB Way / Multibanco | `modules/Payments/` | B |
| M22 | Marketing Tools | `modules/Marketing/` | B |
| M23 | Loyalty Points | `modules/Customers/` | C |
| M24 | Reports & Analytics | `modules/Analytics/` | C |
| M25 | Two-Factor Auth | `modules/Auth/` | A |
| M26 | Blog / CMS | Next.js + Ghost API | C |
| M27 | Typesense Search | `modules/Catalog/` | A |
| M28 | Mobile REST API | All modules | A+B |
| M29 | Mobile Apps Flutter | Separate Flutter repo | Mobile |
| M30 | Affiliate System | `modules/Marketing/` | B |
| M31 | POS Sync | `modules/Inventory/` | A |
| M32 | Security & GDPR | All modules | All |

## 🔒 Module Architecture Rules

### Laravel Default Structure First
Always follow standard Laravel conventions for shared code:
- `app/Http/Controllers/` → base/abstract controllers only
- `app/Models/` → global shared models only (avoid; prefer module-scoped models)
- `app/Providers/AppServiceProvider.php` → bind module contracts to implementations here
- All actual business logic goes in `modules/{Name}/src/`

### Enforcement Rules
- ❌ No business logic inside Controllers — use `Services/` or `Actions/`
- ❌ No cross-module direct model access (e.g., `Catalog` using `use Modules\Inventory\Models\StockMovement` is **FORBIDDEN**)
- ❌ `app/Modules/` path — does **NOT** exist in this project
- ✅ Cross-module communication: **Contracts (interfaces)** → **Events/Listeners** → **Service injection** (in that priority)
- ✅ Each module owns: `Models`, `migrations`, `Routes`, `Tests`, `Config`, `composer.json`
- ✅ Modules are managed by `nwidart/laravel-modules`. registration is automatic.
- ✅ Each module has a `README.md` (documents: owned contracts, events dispatched, events listened)
- ✅ Contracts live inside the module that **owns** the concept (e.g., `StockServiceInterface` → `modules/Inventory/src/Contracts/`)

### Cross-Module Communication — Correct Patterns
```php
// ✅ PATTERN 1: Contract injection (preferred)
// modules/Cart/src/Services/CartService.php
use Modules\Inventory\Contracts\StockServiceInterface;

class CartService
{
    public function __construct(private StockServiceInterface $stock) {}
    public function add($variant, $qty): void {
        if (!$this->stock->hasStock($variant, $qty)) {
            throw new InsufficientStockException();
        }
    }
}

// ✅ PATTERN 2: Events (cross-module side effects)
// modules/Orders/src/Services/OrderService.php
event(new OrderPlaced($order)); // Inventory listens → deducts stock

// ❌ FORBIDDEN: Direct model access across modules
use Modules\Inventory\Models\StockMovement; // in Catalog = FORBIDDEN
```

### Service Provider Registration
```php
// bootstrap/providers.php  (Laravel 13 standard — NOT config/app.php)
return [
    App\Providers\AppServiceProvider::class,
];
```

### Module `composer.json` — Required for Each Module
```json
{
    "name": "sharif-disney/auth-module",
    "description": "Auth & RBAC module",
    "type": "library",
    "autoload": {
        "psr-4": {
            "Modules\\Auth\\": "src/"
        }
    },
    "extra": {
        "laravel": {
            "providers": ["Modules\\Auth\\AuthServiceProvider"]
        }
    }
}
```

### Root `composer.json` — Path Repositories
```json
{
    "repositories": [
        {"type": "path", "url": "modules/*"}
    ],
    "require": {
        "sharif-disney/project-foundation-module": "*",
        "sharif-disney/auth-module": "*",
        "sharif-disney/catalog-module": "*"
    }
}
```

---

## 📐 System Overview

```
Foundation Layer     →  DevOps, DB, Auth, RBAC
Core Commerce        →  Products, Cart, Orders, Payments
Operations           →  Procurement, Inventory, Shipping
Customer Layer       →  Portal, Wishlist, Reviews, Loyalty
Marketing            →  Coupons, Campaigns, Email, SEO
Support              →  Live Chat, Tickets, FAQ
Intelligence         →  Reports, Analytics, Audit Logs
Scale                →  Mobile API, PWA, Multi-currency, Search
```

---

## 🟢 PHASE 1 — Foundation & MVP (Weeks 1–22)

> Goal: Launch a revenue-generating store. Real orders, real payments.

---

### M01 — Project Foundation
- **Difficulty:** Basic
- **Description:** Project scaffolding, environment, codebase structure
- **Dependencies:** None — start here
- **Features:**
  - Laravel 13 project setup
  - Nginx + PostgreSQL config
  - `.env` structure & config management
  - GitHub repo + branch strategy (`main`, `dev`, `feature/*`)
  - GitHub Actions CI pipeline (lint, test)
  - Telescope (local debugging)
  - Horizon (queue dashboard)
  - Base API response structure (`JsonResource`, `ApiResponse` helper)
  - Global exception handler
  - Logging setup (daily + Sentry)

---

### M02 — Database Architecture
- **Difficulty:** Basic → Intermediate
- **Description:** Design and migrate all core tables
- **Dependencies:** M01
- **Features:**
  - ERD design (draw.io / dbdiagram.io)
  - Core migrations: users, roles, products, orders, payments, currencies
  - UUID primary keys strategy
  - Soft deletes where needed
  - Database seeders & factories
  - `spatie/laravel-backup` configured

---

### M03 — Authentication & Authorization (Admin + Customer)
- **Difficulty:** Basic
- **Description:** Secure login system for both admin and customers
- **Dependencies:** M01, M02
- **Sub-modules:**
  - **M03-A Admin Auth**
    - Email/password login (Filament default)
    - Forgot password + reset
    - Session management
  - **M03-B Customer Auth**
    - Register / Login / Logout
    - Email verification
    - Forgot password
    - Google OAuth (`laravel/socialite`)
  - **M03-C RBAC**
    - `spatie/laravel-permission` setup
    - Roles: Super Admin, Manager, Staff, Customer
    - Permission seeder
    - Middleware guards

---

### M04 — Admin Panel (Filament v5)
- **Difficulty:** Basic → Intermediate
- **Description:** Full-featured backend admin interface using Filament v5 + Livewire v4
- **Dependencies:** M03
- **Features:**
  - Filament **v5** install (`composer require filament/filament:"^5.0"`)
  - Livewire **v4** (single-file components, scoped styles — Filament v5 handles this natively)
  - Custom theme (brand colors via Filament v5 theming API)
  - Dashboard with stats widgets (orders, revenue, users, inventory)
  - Navigation groups: Catalog, Orders, Customers, Procurement, Settings
  - Activity log viewer (`spatie/laravel-activitylog`)
  - Admin profile settings
  - **Filament Blueprint** (optional: generate AI-ready implementation plans for each resource)
  - Upgrade note: v5 upgrade from v4 is straightforward — upgrade script provided by Filament team

---

### M05 — Product Catalog Module
- **Difficulty:** Intermediate
- **Description:** Full product management with variants and media
- **Dependencies:** M04
- **Sub-modules:**
  - **M05-A Categories**
    - Tree structure (parent/child, max 2 levels)
    - Slug, image, SEO fields
    - Filament resource + reorder
  - **M05-B Products**
    - CRUD (name, description, SKU, brand, category)
    - Status: draft / active / archived
    - Product tags (New, Hot, Discount, Featured)
    - SEO fields (meta title, meta description, slug)
    - Filament v5 resource with full form (uses Livewire v4 single-file component under the hood)
  - **M05-C Product Variants**
    - Attribute types: Size, Color, Weight
    - Variant matrix (e.g., Red + XL)
    - Per-variant: SKU, price, stock, images
  - **M05-D Media Manager**
    - `spatie/laravel-medialibrary` integration
    - Multi-image upload per product
    - Image optimization (WebP conversion)
    - Cloudflare R2 / S3 disk config
  - **M05-E Product Specifications**
    - Key-value spec table per product
    - Filament repeater field

---

### M06 — Inventory & Stock Management
- **Difficulty:** Intermediate
- **Description:** Track stock levels with full audit trail
- **Dependencies:** M05
- **Features:**
  - Stock field per variant
  - Stock movement log (every change recorded with source)
  - Low stock threshold per product (configurable)
  - Low stock notification (queued job → email/notification)
  - Manual stock adjustment (admin, with reason)
  - Stock status: In Stock / Low Stock / Out of Stock

---

### M07 — Supplier & Procurement Module
- **Difficulty:** Intermediate
- **Description:** Manage suppliers and incoming stock via purchase orders
- **Dependencies:** M06
- **Sub-modules:**
  - **M07-A Supplier Management**
    - Supplier CRUD (name, contact, country, payment terms)
    - Supplier → Product mapping
    - Filament resource
  - **M07-B Purchase Orders (PO)**
    - Create PO: select supplier + products + qty + cost
    - PO statuses: Draft → Sent → Partial → Received → Closed
    - PDF PO generation (`spatie/laravel-pdf`)
  - **M07-C Stock Entry via Receipt**
    - Receive against PO (partial or full)
    - Auto-increment stock on receipt confirmation
    - Record unit cost price per received item

---

### M08 — Multi-Currency & Exchange Rates
- **Difficulty:** Intermediate
- **Description:** EUR-based pricing with display in multiple currencies
- **Dependencies:** M02
- **Features:**
  - `currencies` table (code, symbol, rate_to_eur, is_active)
  - Fixer.io API integration (daily cron job updates rates)
  - Currency selection stored in session/cookie
  - Price display helper: `price_in(amount_eur, currency)`
  - Admin: enable/disable currencies, override rate manually

---

### M09 — Shopping Cart
- **Difficulty:** Intermediate
- **Description:** Persistent cart for logged-in users; session cart for guests
- **Dependencies:** M05, M08
- **Features:**
  - Guest cart (session-based)
  - Logged-in cart (DB-persisted)
  - Cart merge on login
  - Add / update quantity / remove item
  - Coupon application (placeholder hook)
  - Cart summary: subtotal, discount, tax, shipping, total
  - Stock validation on add-to-cart

---

### M10 — Payment Gateway Module
- **Difficulty:** Intermediate → Advanced
- **Description:** Pluggable, backend-configurable payment system
- **Dependencies:** M09
- **Sub-modules:**
  - **M10-A Gateway Registry**
    - `payment_gateways` DB table (key, name, is_active, config_json encrypted, regions, currencies)
    - `PaymentGatewayInterface` contract
    - Registry resolves active gateways at runtime
    - Admin: toggle on/off, edit config — no code change needed
  - **M10-B Stripe**
    - Card payments (EUR, GBP, USD)
    - Stripe Checkout hosted page
    - Webhook handler (payment.succeeded, payment.failed)
    - Stripe Tax (auto EU VAT)
  - **M10-C PayPal**
    - PayPal Orders API v2
    - Redirect + callback flow
    - Webhook handler
  - **M10-D Cash on Delivery (COD)**
    - Simple flag on order
    - Admin manual confirmation
  - **M10-E SSLCommerz (BDT — Bangladesh)**
    - `sslcommerz/sslcommerz-laravel` SDK
    - BDT amount = EUR × BDT rate (from M08)
    - IPN webhook handler
    - Sandbox testing mode

---

### M11 — Checkout & Order Placement
- **Difficulty:** Intermediate → Advanced
- **Description:** Full checkout flow from cart to confirmed order
- **Dependencies:** M09, M10
- **Features:**
  - Guest checkout (no forced registration)
  - Shipping address form
  - Shipping method selection (rule-based: flat/zone/weight)
  - Tax calculation (via Stripe Tax or manual EU VAT rules)
  - Coupon discount application
  - Payment method selection (filtered by region + currency)
  - Order confirmation + email notification
  - Auto order reference generation (`ORD-2026-XXXXXX`)

---

### M12 — Order Management
- **Difficulty:** Intermediate
- **Description:** Full order lifecycle management
- **Dependencies:** M11
- **Sub-modules:**
  - **M12-A Order Workflow**
    - Statuses: Pending → Processing → Shipped → Delivered → Cancelled
    - Admin status update with notes
    - Customer email notification on each status change
  - **M12-B Order Cancellation**
    - Customer-initiated (before shipped)
    - Admin-initiated (any stage)
    - Auto stock release on cancel
  - **M12-C Invoice Generation**
    - PDF invoice (`spatie/laravel-pdf`)
    - Auto-generated on order confirmation
    - Downloadable by customer and admin
  - **M12-D Order Tracking**
    - Status timeline (visual progress bar on frontend)
    - Basic status page (no courier API yet — Phase 2)

---

### M13 — Customer Portal (Frontend — Next.js)
- **Difficulty:** Intermediate
- **Description:** Customer-facing account dashboard
- **Dependencies:** M03-B, M12, M09
- **Features:**
  - My Orders (list + detail + tracking)
  - Profile management (name, email, password)
  - Address book (add/edit/delete shipping addresses)
  - Wishlist
  - Downloadable invoices
  - Review & rating submission

---

### M14 — Storefront (Frontend — Next.js)
- **Difficulty:** Intermediate → Advanced
- **Description:** Public-facing eCommerce store
- **Dependencies:** M05, M08, M09
- **Features:**
  - Homepage (hero, featured products, categories, banners)
  - Category / subcategory listing with filters (price, brand, size, color)
  - Product detail page (images, variants, specs, reviews)
  - Search bar (Typesense powered)
  - Cart drawer / cart page
  - Checkout page
  - Multi-language switcher (PT / EN) — `next-intl`
  - Currency switcher
  - Responsive + PWA enabled (`next-pwa`)
  - SEO: meta tags, OG tags, JSON-LD schema per page

---

### M15 — Coupon & Discount Module
- **Difficulty:** Basic → Intermediate
- **Description:** Promo codes and discount rules
- **Dependencies:** M09
- **Features:**
  - Coupon types: fixed / percentage / free shipping
  - Usage limits (per coupon, per user)
  - Expiry date
  - Min order value requirement
  - Product/category restriction
  - Admin CRUD (Filament)
  - Cart-level validation

---

### M16 — Notification System
- **Difficulty:** Intermediate
- **Description:** Multi-channel notifications (email, in-app)
- **Dependencies:** M03, M12
- **Features:**
  - Laravel notification channels: mail, database
  - Notification types: order placed, status update, low stock, new user
  - Email templates (Blade + beautiful HTML)
  - Brevo (Sendinblue) SMTP / API integration
  - In-app notification bell (Filament + customer portal)
  - Notification preferences (customer opt-in/out)

---

## 🟡 PHASE 2 — Enhancement (Weeks 23–36)

> Goal: Increase retention, trust, and operational efficiency

---

### M17 — Customer Reviews & Ratings
- **Difficulty:** Basic
- **Dependencies:** M13, M05
- **Features:**
  - Star rating + text review per product
  - Verified purchase badge
  - Admin moderation (approve/reject)
  - Average rating display on product page

---

### M18 — Wishlist Module
- **Difficulty:** Basic
- **Dependencies:** M13, M05
- **Features:**
  - Add/remove products
  - Wishlist → Cart
  - Persist in DB (logged-in users)

---

### M19 — Return & Refund Module
- **Difficulty:** Intermediate
- **Dependencies:** M12, M10
- **Features:**
  - Customer raises return request (reason + photos)
  - Admin review: approve / reject / partial
  - Stripe refund API on approval
  - Stock returned to inventory (if item resellable)
  - Return status tracking

---

### M20 — Shipping & Courier Integration
- **Difficulty:** Intermediate → Advanced
- **Dependencies:** M12
- **Features:**
  - Shipping rule engine: flat rate / zone-based / weight-based
  - Courier API integration (DHL / CTT — confirm provider)
  - Tracking number stored on order
  - Real-time tracking via courier API
  - Estimated delivery date calculation

---

### M21 — Portugal Local Payments (MB Way / Multibanco)
- **Difficulty:** Intermediate
- **Dependencies:** M10-A
- **Features:**
  - Easypay SDK integration
  - MB Way: phone number input → push notification to customer
  - Multibanco: entity + reference generation
  - Webhook callback handling
  - Register as a new gateway in M10-A registry

---

### M22 — Marketing Module
- **Difficulty:** Intermediate
- **Dependencies:** M15, M16
- **Sub-modules:**
  - **M22-A Flash Sales** — scheduled start/end, sale price override
  - **M22-B Campaign Manager** — group products + discount + banner
  - **M22-C Newsletter** — Brevo list sync, subscription widget
  - **M22-D Email Campaigns** — managed via Brevo dashboard (no custom build)

---

### M23 — Loyalty Points System
- **Difficulty:** Intermediate
- **Dependencies:** M12, M13
- **Features:**
  - Points earned per order (configurable rate)
  - Points redeemable at checkout (partial discount)
  - Points balance in customer portal
  - Points expiry (optional)
  - Points history log

---

### M24 — Reports & Analytics Module
- **Difficulty:** Intermediate → Advanced
- **Dependencies:** M12, M05, M06
- **Features:**
  - Sales report (by date range, product, category)
  - Order report (status breakdown)
  - Inventory report (current stock, low stock list)
  - Customer report (new vs returning)
  - Profit margin report (requires M07 cost price data)
  - Google Analytics 4 eCommerce events (frontend)
  - Microsoft Clarity heatmaps (frontend)
  - Filament dashboard widgets

---

### M25 — Two-Factor Authentication (2FA)
- **Difficulty:** Intermediate
- **Dependencies:** M03
- **Features:**
  - Admin 2FA (Google Authenticator via Laravel Fortify)
  - Customer optional 2FA
  - Backup codes

---

### M26 — Blog / Content Marketing
- **Difficulty:** Basic
- **Dependencies:** M14
- **Features:**
  - Ghost CMS (headless, API mode)
  - Next.js fetches posts from Ghost Content API
  - SEO-optimized blog post pages
  - Category filtering + related posts

---

## 🔴 PHASE 3 — Advanced / Scaling (Weeks 37–50)

> Goal: Scale to full platform with mobile apps and advanced intelligence

---

### M27 — Full-Text & Vector Search (Typesense)
- **Difficulty:** Advanced
- **Dependencies:** M05, M14
- **Features:**
  - `typesense/laravel-scout-typesense-driver` integration
  - Product search index (name, brand, category, tags, specs)
  - Faceted filters (price range, brand, color, size)
  - Autocomplete / instant search (frontend)
  - Typo-tolerant search
  - Vector similarity search (optional — "similar products")

---

### M28 — Mobile REST API (Laravel API)
- **Difficulty:** Advanced
- **Dependencies:** All core modules (M05–M16)
- **Features:**
  - Versioned API (`/api/v1/`)
  - Laravel Sanctum token auth
  - API resources for all modules
  - Rate limiting + throttling
  - API documentation (Scribe / Swagger)
  - Push notification endpoint (OneSignal integration)

---

### M29 — Mobile Apps (Flutter)
- **Difficulty:** Advanced
- **Dependencies:** M28
- **Features:**
  - Android + iOS
  - Product browsing, search, cart, checkout
  - Customer portal (orders, profile, wishlist)
  - Stripe + PayPal + SSLCommerz in-app
  - Push notifications (OneSignal)
  - Deep links

---

### M30 — Affiliate / Referral System
- **Difficulty:** Advanced
- **Dependencies:** M03-B, M12
- **Features:**
  - Use **Rewardful** (SaaS, Stripe-native) — no custom build
  - Custom referral codes per customer
  - Commission tracking
  - Payout management (manual Phase 3)

---

### M31 — POS / Physical Shop Sync
- **Difficulty:** Advanced
- **Dependencies:** M06, M28
- **Features:**
  - Identify physical shop POS software
  - Two-way stock sync (online ↔ physical)
  - Unified inventory pool
  - Webhook or scheduled poll sync

---

### M32 — Advanced Security & Compliance
- **Difficulty:** Advanced
- **Dependencies:** All modules
- **Features:**
  - GDPR compliance (cookie consent, data export, right to delete)
  - EU VAT OSS/IOSS reporting (cross-border sales)
  - Security audit & penetration testing
  - WAF rules (Cloudflare)
  - Automated backup verification

---

## 📊 Module Dependency Map

```
M01 (Foundation)
 └── M02 (Database)
      ├── M03 (Auth/RBAC)
      │    └── M04 (Admin Panel)
      │         └── M05 (Products)
      │              └── M06 (Inventory)
      │                   └── M07 (Procurement)
      ├── M08 (Currency)
      └── M09 (Cart) ← M05 + M08
           └── M10 (Payments)
                └── M11 (Checkout)
                     └── M12 (Orders)
                          ├── M13 (Customer Portal)
                          └── M16 (Notifications)
M14 (Storefront) ← M05 + M08 + M09 [parallel with M10–M13]
M15 (Coupons)    ← M09
```

---

## 🔁 Parallel Development Tracks

| Track | Modules | Team |
|-------|---------|------|
| **Backend Core** | M01 → M02 → M03 → M04 → M05 → M06 → M07 | Backend Dev 1 |
| **Commerce Engine** | M08 → M09 → M10 → M11 → M12 | Backend Dev 2 |
| **Frontend Storefront** | M14 (starts after M05 API ready) | Frontend Dev |
| **Customer Portal** | M13 (starts after M03-B + M12) | Frontend Dev |
| **Design System** | Figma → Component library | UI/UX Designer |

---

## 📋 Quick Reference: All Modules

> [!NOTE]
> **Module Path Convention:** `modules/{Name}/` at project root. Each has its own `composer.json`, `src/`, `database/`.
> **Contracts:** Each module exposes public interfaces in `src/Contracts/` for other modules to depend on.

| ID | Module | `modules/` Path | Phase | Difficulty | Key Contract Exposed |
|----|--------|-----------------|-------|-----------|---------------------|
| M01 | Project Foundation | `ProjectFoundation/` | 1 | Basic | — |
| M02 | Database Architecture | Distributed | 1 | Basic | — |
| M03 | Auth & RBAC | `Auth/` | 1 | Basic | `AuthServiceInterface` |
| M04 | Admin Panel (Filament v5) | Filament Resources per module | 1 | Basic | — |
| M05 | Product Catalog | `Catalog/` | 1 | Intermediate | `ProductServiceInterface` |
| M06 | Inventory & Stock | `Inventory/` | 1 | Intermediate | `StockServiceInterface` |
| M07 | Procurement & PO | `Procurement/` | 1 | Intermediate | `ProcurementServiceInterface` |
| M08 | Multi-Currency | `Settings/` | 1 | Intermediate | `CurrencyServiceInterface` |
| M09 | Shopping Cart | `Cart/` | 1 | Intermediate | `CartServiceInterface` |
| M10 | Payment Gateways | `Payments/` | 1 | Intermediate/Adv | `PaymentGatewayInterface` |
| M11 | Checkout & Orders | `Orders/` | 1 | Intermediate/Adv | `CheckoutServiceInterface` |
| M12 | Order Management | `Orders/` | 1 | Intermediate | `OrderServiceInterface` |
| M13 | Customer Portal (FE) | `Customers/` + Next.js | 1 | Intermediate | `CustomerServiceInterface` |
| M14 | Storefront (FE) | Next.js `/frontend/` | 1 | Intermediate/Adv | — |
| M15 | Coupons & Discounts | `Marketing/` | 1 | Basic/Int | `CouponServiceInterface` |
| M16 | Notifications | `Notifications/` | 1 | Intermediate | — |
| M17 | Reviews & Ratings | `Catalog/` | 2 | Basic | — |
| M18 | Wishlist | `Customers/` | 2 | Basic | — |
| M19 | Returns & Refunds | `Orders/` | 2 | Intermediate | — |
| M20 | Shipping & Courier | `Shipping/` | 2 | Intermediate/Adv | `ShippingServiceInterface` |
| M21 | MB Way / Multibanco | `Payments/` | 2 | Intermediate | via `PaymentGatewayInterface` |
| M22 | Marketing Tools | `Marketing/` | 2 | Intermediate | — |
| M23 | Loyalty Points | `Customers/` | 2 | Intermediate | — |
| M24 | Reports & Analytics | `Analytics/` | 2 | Intermediate/Adv | — |
| M25 | Two-Factor Auth | `Auth/` | 2 | Intermediate | — |
| M26 | Blog / CMS | Next.js + Ghost API | 2 | Basic | — |
| M27 | Typesense Search | `Catalog/` | 3 | Advanced | — |
| M28 | Mobile REST API | All modules | 3 | Advanced | — |
| M29 | Mobile Apps (Flutter) | Separate Flutter repo | 3 | Advanced | — |
| M30 | Affiliate System | `Marketing/` | 3 | Advanced | — |
| M31 | POS Sync | `Inventory/` | 3 | Advanced | — |
| M32 | Security & GDPR | All modules | 3 | Advanced | — |
