# TACOS 360 — Restaurant CRM + ERP + TACORA AI Ecosystem

Built directly onto the existing **Grandes Tacos** customer website (`https://tacos-ochre-one.vercel.app/`), preserving its **Carbon & Fuego** identity, 33 menu items, 2 Texas locations, and scroll-storytelling storefront while adding a full commercial SaaS **TACOS 360 Admin CRM** (`/admin`), customer portal (`/account`), table reservations (`/reservations`), real reviews (`/reviews`), support tickets (`/support`), **TACORA AI**, a modular **PHP 8.2/8.3 REST API** (`backend/`), and a normalized **MySQL 8 `tacos360_db`** schema (`backend/database/database.sql`).

---

## Architecture Overview
- **Customer Website** (`/` — React 19, TypeScript, Vite, Tailwind v4, React Router, TanStack Query, Zustand, GSAP, Motion, Lenis, Axios).
- **TACOS 360 Admin CRM** (`/admin/*` — lazy-loaded, Navy `#101D2E` / Gold `#C9A45C` / Cream `#F8F8F6`, persisted Light & Dark mode, Chart.js analytics, 8-role RBAC, 19 modules).
- **PHP REST API** (`backend/` — PHP 8.2/8.3, PDO prepared statements, PSR-4 autoloading with Composer-free fallback, session cookies + CSRF + rate limiting + audit logging).
- **Database** (`backend/database/database.sql` — 46 normalized InnoDB `utf8mb4` tables including all 40 core `tacos360_db` tables, foreign keys, indexes, and `DECIMAL(12,2)` monetary columns).

> **Important note on Vercel & PHP:** Vercel hosts the compiled React/Vite frontend only and does not run conventional stateful PHP/MySQL backends. Host `backend/` and MySQL on **Hostinger** (or another PHP 8.2+ host), then point the frontend to it using `VITE_API_URL` and `VITE_USE_MOCKS=false`.

---

## Folder Structure
```text
.
├── .env.example                       # Frontend Vite env template
├── src/
│   ├── app/                           # Router, providers, PublicLayout, Header, Footer
│   ├── assets/                        # Bespoke food photography + media registry
│   ├── features/
│   │   ├── home/                      # Hero, ticker, 3 GSAP scroll stories, line-up, deals, menudo, catering, locations
│   │   ├── menu/                      # Menu page, cards, item customizer
│   │   ├── cart/                      # Persisted Zustand tray store, drawer, page
│   │   ├── checkout/                  # Pickup/delivery checkout, coupons, payment methods, 9-status order tracker
│   │   ├── customer/                  # Account portal, table reservations, real reviews, support tickets
│   │   ├── ai/                        # TACORA AI floating assistant widget
│   │   └── admin/                     # TACOS 360 CRM (19 modules, Chart.js, Light/Dark mode, printable invoices)
│   ├── mocks/                         # Dev/sandbox preview seed & engine (disabled when VITE_USE_MOCKS=false)
│   └── shared/                        # Framework-free tokens, money, currency, time, phone, rbac, segments, csv, API clients
└── backend/
    ├── .env.example                   # Server secrets template (never commit .env)
    ├── composer.json
    ├── API.md                         # REST API contract documentation
    ├── public/                        # Document root (index.php + .htaccess)
    ├── config/                        # config.php + PDO database.php
    ├── routes/api.php                 # REST route dispatcher
    ├── cli/create-admin.php           # Interactive secure Super Admin creator
    ├── app/
    │   ├── Controllers/               # Auth, Order, Menu, Operations (dashboard, inventory, reservations, support, AI, webhook)
    │   ├── Middleware/                # CORS, Auth/RBAC, RateLimit
    │   ├── Services/                  # Audit, Notification, Inventory, TacoraAi, Mail
    │   └── Helpers/                   # Env, Response, Security
    ├── database/
    │   ├── database.sql               # Combined schema + seeds for phpMyAdmin import
    │   ├── migrations/001_initial_schema.sql
    │   └── seeds/
    │       ├── 001_roles_permissions.sql   # Production-safe RBAC & locations
    │       └── 002_sample_dev_data.sql     # Development sample data only
    └── storage/                       # Logs, rate-limit cache, uploads (protected by .htaccess)
```

---

## Local Development

### 1. Frontend
```bash
npm install
cp .env.example .env.local
# Keep VITE_USE_MOCKS=true for offline preview, or set VITE_USE_MOCKS=false with PHP running
npm run dev
```

### 2. Tests & Production Build
```bash
npx tsc --noEmit
npx vitest run
npm run build
```

### 3. MySQL Database Setup
```bash
mysql -u root -p < backend/database/database.sql
```
*(For production without sample data, import `001_initial_schema.sql` and `001_roles_permissions.sql` only.)*

### 4. PHP Backend Local Server
```bash
cd backend
cp .env.example .env
# Edit .env with your DB_USER, DB_PASS, and optional AI_API_KEY / SMTP credentials
php cli/create-admin.php
php -S 127.0.0.1:8080 -t public
```
*(Syntax check all PHP files: `composer lint` or `find app config public routes cli -name '*.php' -print0 | xargs -0 -n1 php -l`.)*

---

## Initial Administrator Creation
- **No hardcoded admin passwords exist anywhere in the codebase.**
- On the live PHP backend, run `php backend/cli/create-admin.php` via SSH/CLI, **or** visit `/admin/login` when zero admins exist to complete the one-time **Initial Super Admin Setup** form (hashes with `password_hash(..., PASSWORD_DEFAULT)`).
- In sandbox preview mode (`VITE_USE_MOCKS !== 'false'`), you can either complete the setup form or use the clearly labeled **Enter Preview** role selector to inspect any of the 8 RBAC roles.

---

## Role-Based Access Control (8 Roles)
1. **Super Admin** — Full unrestricted access including TACORA AI provider configuration & settings.
2. **Restaurant Admin** — Complete business management (excluding sensitive AI provider config).
3. **Manager** — Orders, kitchen, delivery, reservations, customers, inventory, reports, support.
4. **Order Manager** — Orders, cancellation, delivery dispatch, reservations, stock toggles.
5. **Kitchen Staff** — Kitchen Display System (KDS) and menu availability toggles.
6. **Inventory Manager** — Ingredients, stock transactions, suppliers, POs, recipes & margins.
7. **Cashier** — Payments, billing, invoices, and read-only order lookup.
8. **Customer Support** — Support tickets, review moderation, reservations, and AI chat review.

---

## TACORA AI Configuration
1. Set `AI_PROVIDER` (`openai`, `openrouter`, `anthropic`), `AI_MODEL`, and `AI_API_KEY` inside `backend/.env`.
2. Restart PHP if needed. The API key is **never** sent to React — the CRM only receives `api_key_configured: true/false`.
3. If `AI_API_KEY` is blank or the provider is unreachable, TACORA AI honestly falls back to a menu-grounded database response and verified-only order lookup (matching order number + phone digits or email).

---

## Deployment

### Hostinger (PHP Backend + MySQL)
1. Create a MySQL database & user in hPanel and import `backend/database/database.sql` (or `001_initial_schema.sql` + `001_roles_permissions.sql` for clean production) via phpMyAdmin.
2. Upload `backend/` so `backend/public/` is the document root of your subdomain (e.g. `api.grandestacostx.com`). Keep `.env` and `storage/` outside `public_html`.
3. Create `backend/.env` with `APP_ENV=production`, `APP_DEBUG=false`, `SESSION_COOKIE_SECURE=true`, `SESSION_COOKIE_SAMESITE=None`, `CORS_ALLOWED_ORIGINS=https://tacos-ochre-one.vercel.app`, database credentials, and any optional API keys.
4. Ensure `backend/storage/logs`, `backend/storage/ratelimit`, and `backend/storage/uploads` are writable by PHP (`0750`).
5. Verify `GET https://api.grandestacostx.com/api/health` returns `{"status":"ok"}`.
6. Create your Super Admin via SSH (`php cli/create-admin.php`) or `/admin/login`.

### Vercel (Frontend + CRM)
1. Connect the repository to Vercel (Framework: **Vite**, Build: `npm run build`, Output: `dist`).
2. Add environment variables:
   - `VITE_API_URL=https://api.grandestacostx.com/api`
   - `VITE_USE_MOCKS=false`
   - `VITE_APP_ENTRY=crm` (default; opens `/admin` at `/`) or `VITE_APP_ENTRY=store` (for the standalone customer website deployment)
3. Add a `vercel.json` SPA rewrite (`"/(.*)" -> "/index.html"`) so deep links like `/admin/login` and `/order/:token` resolve cleanly.

---

## Current Defaults & Honest Limitations
- **Currency & Prices:** Default currency is `USD` to preserve the existing inspected **Grandes Tacos (Texas)** menu prices (Section 22 prototype prices, flagged *"Prices not approved"*). Switch live to `PKR`, `EUR`, `GBP`, or `MXN` in **Settings → Currency, Tax & Delivery**.
- **Online Payments:** Raw card numbers and CVV are never collected. Online payment orders remain `pending` until your payment provider sends a signed HMAC webhook to `POST /api/webhooks/payments`.
- **Delivery Tracking:** Milestone-based (`unassigned → assigned → picked_up → out_for_delivery → delivered`). Live GPS tracking is not claimed or included without a GPS SDK/provider.
- **Reviews:** Starts strictly empty (`[]`); zero fake reviews are seeded.
- **Email / WhatsApp:** Logged honestly in `email_logs`; configure SMTP (and optionally PHPMailer via Composer) and official WhatsApp Business Cloud API credentials before enabling live sends.
