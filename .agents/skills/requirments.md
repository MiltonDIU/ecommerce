# 🛒 eCommerce Website Development Plan
### Project: Sharif Unipessoal LDA (Sharif Disney)

---

> [!IMPORTANT]
> **Architecture Decision (Confirmed April 2026)**
> - Framework: **Laravel 13**
> - Admin Panel: **Filament v5** (Livewire v4)
> - Frontend: **Next.js 15** + Tailwind CSS
> - Architecture: **Modular (nwidart/laravel-modules:^13.0)**
> - Database: **PostgreSQL 16**
> - Infrastructure: **Docker + Nginx + Redis**
> - Multi-team Streams: **A (Backend Core) | B (Commerce Engine) | C (Frontend) | D (Design)**

---

## 📌 1. Technology Stack
- **Backend:** Laravel 13 (confirmed) | module-based architecture under `modules/` (project root, NOT inside `app/`)
- **Admin Panel:** Filament v5 + Livewire v4 (released Jan 2026 — latest stable)
- **Database:** PostgreSQL 16
- **Frontend:** Next.js 15 (React) + Tailwind CSS
- **Search Engine:** Typesense (Vector Search) — Phase 3
- **Async Processing:** Laravel Horizon + Redis Queues
- **Server Setup:** Docker + Nginx + Ubuntu VPS (now developed on my local machine)
- **CI/CD:** GitHub Actions (Pest tests + Pint lint on every push)
- **Design:** UI/UX (Figma based on brand identity)

---

## 🏢 2. Business Information
- **Company Name:** Sharif Unipessoal LDA
- **Brand Name:** Sharif Disney
- **Website:** https://sharifunipessoal.com/
- **Physical Shop:** Yes
- **Target Market:** Portugal, Spain, France, Italy (All Europe) + Bangladesh (SSLCommerz)
- **Product Type:** Multi-brand
- **Product Range:** 1,000 – 10,000

---

## 🏗️ 3. Module-Based Architecture (NEW — Mandatory)

> [!IMPORTANT]
> **Correct Path:** All modules live at **`modules/`** in the **project root** (same level as `app/`, `config/`, `routes/`).
> ❌ `app/Modules/` — WRONG
> ✅ `modules/` — CORRECT

All business logic lives in `modules/`. Each module is managed by `nwidart/laravel-modules` and contains its own service providers, models, and migrations.

### Laravel Default Structure First
Before any module code, follow standard Laravel conventions:
- `app/Http/Controllers/` — base controller only
- `app/Models/` — only shared/global models (e.g., `User` base)
- `app/Providers/` — `AppServiceProvider`, `AuthServiceProvider`, etc.
- Module-specific code lives entirely inside `modules/{ModuleName}/`

### Project Root Structure
```
ecommerce/                    ← project root
├── app/                      ← Laravel default (keep standard)
│   ├── Http/
│   ├── Models/
│   └── Providers/
├── modules/                  ← ALL business modules here
│   ├── ProjectFoundation/
│   ├── Auth/
│   ├── Catalog/
│   └── ...
├── config/
├── routes/
├── composer.json
└── ...
```

| Module Directory | Owns | Team Stream |
|-----------------|------|------------|
| `modules/ProjectFoundation` | Base setup, health check, API response helpers | A |
| `modules/Auth` | Admin auth, customer auth, RBAC, social login | A |
| `modules/Catalog` | Products, categories, variants, media, specs | A |
| `modules/Inventory` | Stock, movements, low-stock alerts | A |
| `modules/Procurement` | Suppliers, Purchase Orders, stock receipts | A |
| `modules/Cart` | Guest cart, auth cart, cart merge | B |
| `modules/Payments` | Gateway registry, Stripe, PayPal, SSLCommerz, COD | B |
| `modules/Orders` | Order workflow, cancellation, invoices, tracking | B |
| `modules/Shipping` | Shipping rules, courier API, delivery tracking | B |
| `modules/Customers` | Customer portal, addresses, wishlist | C |
| `modules/Marketing` | Coupons, flash sales, campaigns, affiliates | B |
| `modules/Notifications` | Email, in-app, push, Brevo, OneSignal | B |
| `modules/Support` | Live chat (Crisp), tickets, FAQ | C |
| `modules/Analytics` | Reports, sales, inventory, GA4, Clarity | C |
| `modules/Settings` | Multi-currency, payment gateway config, RBAC settings | A |

### Each Module's Internal Structure
```
 modules/Auth/
├── module.json                ← REQUIRED: nwidart module config
├── composer.json              ← Autoload and dependencies
├── src/                       ← Source code
│   ├── Providers/
│   │   └── AuthServiceProvider.php
│   ├── Models/
│   ├── Http/
│   │   ├── Controllers/
│   │   ├── Requests/
│   │   └── Resources/
│   ├── Services/
│   ├── Contracts/
│   ├── Events/
│   ├── Listeners/
│   └── Routes/
│       ├── api.php
│       └── web.php
└── database/
    ├── migrations/
    ├── seeders/
    └── factories/
```

### Module `composer.json` Template
```json
{
    "name": "sharif-disney/auth-module",
    "description": "Auth & RBAC module for Sharif Disney eCommerce",
    "type": "library",
    "autoload": {
        "psr-4": {
            "Modules\\Auth\\": "src/"
        }
    },
    "extra": {
        "laravel": {
            "providers": [
                "Modules\\Auth\\AuthServiceProvider"
            ]
        }
    }
}
```

### Root `composer.json` — Register All Modules
Add to your project root `composer.json`:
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

Modules are auto-discovered by `nwidart/laravel-modules`. Ensure `modules` directory is correctly mapped in `modules.php` config.

### Module Rules (Enforced)
- ❌ No business logic inside Controllers — use Services/Actions
- ❌ No cross-module direct model access (e.g., `use Modules\Inventory\Models\Stock` from Catalog is FORBIDDEN)
- ❌ `app/Modules/` path — does NOT exist in this project
- ✅ Inter-module communication ONLY via: **Contracts (interfaces)**, **Events/Listeners**, **Service injection**
- ✅ Each module has its own: Models, Migrations, Routes, Tests, Config, `composer.json`
- ✅ Shared interfaces/contracts go in the module that **owns** the concept (e.g., `StockServiceInterface` in `modules/Inventory/src/Contracts/`)

### Cross-Module Communication Example
```php
// ✅ CORRECT: Catalog uses Inventory via Contract
use Modules\Inventory\Contracts\StockServiceInterface;

class ProductService
{
    public function __construct(private StockServiceInterface $stock) {}
}

// ❌ WRONG: direct model access across modules
use Modules\Inventory\Models\StockMovement; // FORBIDDEN in Catalog
```

---

## 🛍️ 4. Shopping Cart
- Customer account mandatory (guest checkout allowed at MVP)
- Cart save option
- Multiple shipping addresses
- Coupon/discount at checkout
- Tax calculation (Stripe Tax for EU VAT auto-calc)
- Delivery charge auto-calculation (location-based)

---

## 📦 5. Product Management
- Category & subcategory (max 2 levels)
- Product variants (Size, Color, Weight, etc.)
- Image upload (Spatie Media Library — WebP conversion)
- Video preview (optional — Phase 2)
- Product specifications (key-value)
- Tags/labels (New, Hot, Discount, Featured)
- Stock management
- Low stock notification

---

## 📑 6. Order Management
- Order workflow (Pending → Processing → Shipped → Delivered)
- Order cancellation
- Return & refund system (Phase 2)
- Auto invoice generation (spatie/laravel-pdf)
- Bulk order processing (Phase 2)
- Order tracking

---

## 👤 7. Customer Features
- Registration & login
- Social login (Google — MVP | Facebook — Phase 2)
- Wishlist
- Product reviews & ratings
- Loyalty points (Phase 2)
- Referral system (Rewardful SaaS — Phase 3)
- Activity log/report

---

## 💬 8. Customer Support
- Live chat (Crisp.chat — SaaS, no custom build)
- Support ticket system (via Crisp)
- FAQ section (static page at MVP)

---

## 🌍 9. Multi-language & Currency
- Languages: Portuguese (primary), English
- Language switcher (next-intl)
- Currency: EUR (base), GBP, USD, BDT (display)
- Currency switcher
- Auto exchange rate update (Fixer.io API — daily cron)

---

## 💳 10. Payment Methods
- Cash on Delivery (COD)
- Visa / MasterCard (Stripe)
- PayPal (international)
- **SSLCommerz (BDT — Bangladesh)** — additional, optional
- MB Way / Multibanco — Phase 2 (Easypay)
- Partial payment option — Phase 3
- All gateways: backend-configurable on/off without code changes

---

## 🚚 11. Delivery & Shipping
- Courier integration (DHL/CTT — confirm provider)
- Delivery charge calculation
- Flat rate / Location-based / Weight-based
- Delivery tracking (Phase 2 — real-time courier API)
- Estimated delivery time

---

## 📢 12. Marketing Features
- Coupon / promo code
- Flash sales (Phase 2)
- Campaign management (Phase 2)
- Affiliate / referral marketing (Rewardful — Phase 3)
- Newsletter subscription (Brevo)
- Email marketing integration (Brevo)

---

## 📊 13. Reports & Analytics
- Sales report
- Product performance
- Customer purchase report
- Order report
- Inventory report
- Profit margin report (requires procurement cost data)
- Google Analytics 4 + Microsoft Clarity (frontend)

---

## 📱 14. Mobile Apps
- Android & iOS apps (Flutter — Phase 3)
- PWA at MVP (next-pwa — included in Next.js storefront)
- Push notifications (OneSignal — Phase 2 web, Phase 3 mobile)
- API integration (Laravel Sanctum + versioned REST API)

---

## 🔍 15. SEO Features
- SEO-friendly URLs
- Meta title & description management
- Auto sitemap generation (Next.js route handler)
- Schema markup (JSON-LD — Phase 2)
- Blog/content marketing (Ghost CMS headless — Phase 2)

---

## 🔐 16. Admin Authentication
- Admin login (Filament v5 built-in)
- Forgot password
- Activity logs (spatie/laravel-activitylog)
- 2FA (Laravel Fortify — Phase 2)

---

## 👥 17. User Roles & Permissions
- Role-based access control (spatie/laravel-permission)
- Roles: Super Admin, Manager, Staff, Customer
- Backend-configurable permissions
- Filament v5 RBAC management UI

---

## 🛡️ 18. Security
- Two-factor authentication (Phase 2)
- Login activity logs
- Admin action logs
- Backup system (spatie/laravel-backup — daily automated)
- GDPR compliance (Phase 3)
- WAF (Cloudflare — Phase 3)

---

## ♻️ 19. Backup & Recovery
- Full backup and recovery system
- Daily automated backups via spatie/laravel-backup
- Backup stored to Cloudflare R2 / S3
- Backup restoration tested quarterly

---

## 🎨 20. Design & UI
- Fully custom UI/UX design (Figma)
- Filament v5 admin — custom brand theme
- Next.js 15 storefront — responsive + PWA

---

## 📚 21. Documentation
- System documentation
- Database documentation (ERD in .agetns/diagrams/)
- API documentation (Scribe — Phase 3)
- Module README per module

---

## 💰 22. Monthly Maintenance Cost
- VPS server (€80–€200/mo)
- SSL certificate / Cloudflare (€0–€50/mo)
- Developer/technical support (€500–€1,500/mo)
- Domain renewal (~€1.5/mo)

---

## 📦 23. Product Procurement / Purchase System (ADDED)
- Supplier management (contacts, terms, product mapping)
- Purchase Order (PO) system (draft → received → closed)
- Stock entry via purchase receipts (auto-increments inventory)
- Unit cost tracking (enables profit margin reports)

---

## 🔄 24. Inventory Flow
- Purchase-based stock update (primary)
- Manual admin adjustment with reason log
- Stock movement full audit trail
- POS sync with physical shop (Phase 3 — confirm POS software first)