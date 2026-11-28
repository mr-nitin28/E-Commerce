# Covet — Multi-Vendor E-Commerce Marketplace

A full-stack multi-vendor e-commerce platform built with **Next.js (App Router)**, **TypeScript**, **Tailwind CSS v4**, **Prisma (MySQL)**, **NextAuth v5**, and **Stripe**.

Many independent vendors list products under one unified storefront and checkout flow, while separate customer, vendor, and admin portals isolate data and operations on the server by role.

---

## Key Features

### Storefront (`/`)
- Curated storefront sections: hero banner, flash deals with countdown, featured products, featured deals, top sellers, latest products, new arrivals, best-selling tabs, brand showcase, and category rails
- 3-level category browsing (`/category/[...slug]`) with price, brand, and sort filters
- Seller directory (`/sellers`) and dedicated vendor storefronts (`/sellers/[slug]`)
- Product detail pages (`/products/[slug]`) with attribute variations, image gallery, verified-buyer reviews, and quick-view modal
- Persistent wishlist and seller-grouped shopping cart
- Multi-vendor checkout (`/checkout`) supporting **Stripe PaymentIntents** (with webhook reconciliation at `/api/stripe/webhook`) and **Cash on Delivery (COD)**, splitting parent orders into per-vendor sub-orders
- Order confirmation and printable customer invoices (`/invoice/[orderNumber]`)

### Customer Dashboard (`/dashboard`)
- Order history, order detail breakdown, order tracking, and cancellation where eligible
- Verified-buyer product reviews tied to purchased order items
- Wishlist management
- Direct customer-to-vendor inbox/chat (`/dashboard/inbox`)
- Profile and password management

### Vendor Dashboard (`/vendor/dashboard`)
- Vendor registration, onboarding, and approval-status gating (`/vendor/pending`)
- Store analytics, sub-order management (`/vendor/dashboard/orders`), payment status tracking, and printable vendor invoices (`/vendor-invoice/[id]`)
- Product CRUD with variations, multi-image galleries, and stock management
- Vendor-scoped coupons (store-wide or product-specific; percentage, fixed amount, or free shipping)
- Customer chat console (`/vendor/dashboard/chat`)
- Store profile settings including private TIN certificate storage (`/vendor/profile/tin`)
- Order, product, and transaction reports

### Admin Dashboard (`/admin/dashboard`)
- Platform-wide overview, analytics charts, and all-orders oversight (`/admin/orders`, `/admin-invoice/[orderNumber]`)
- Brand and 3-tier category taxonomy management (`Category` -> `SubCategory` -> `SubSubCategory`)
- Vendor management and approval workflows
- Product moderation (`PENDING` / `APPROVED` / `REJECTED`) and storefront featured/popular controls
- Customer list and review moderation/visibility controls
- Earnings, order, product, and inventory stock reports

---

## Tech Stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **Styling:** Tailwind CSS v4 (`@tailwindcss/postcss`), Sora & Instrument Sans via `next/font/google`
- **Database & ORM:** MySQL (`mysql2`), Prisma (`@prisma/client`)
- **Authentication:** NextAuth v5 (`next-auth` + `@auth/prisma-adapter`), JWT sessions, `bcryptjs`
- **Validation:** Zod
- **Payments:** Stripe (`stripe`, `@stripe/stripe-js`, `@stripe/react-stripe-js`)
- **Notifications:** `react-hot-toast`

---

## Project Structure

```text
├── app/
│   ├── (admin)/admin/        # Admin dashboard, catalog, orders, vendors, reviews, reports
│   ├── (auth)/               # Customer, vendor, and admin login/registration routes
│   ├── (seller)/vendor/      # Vendor dashboard, products, coupons, orders, chat, profile
│   ├── (shop)/               # Storefront, checkout, order confirmation, customer dashboard
│   ├── api/                  # NextAuth handler, Stripe webhook, wishlist API
│   ├── admin-invoice/        # Admin printable invoice view
│   ├── invoice/              # Customer printable invoice view
│   └── vendor-invoice/       # Vendor printable invoice view
├── components/               # Modular UI components grouped by domain
├── docs/                     # Product requirements (PRD) and design token specification
├── lib/                      # Server queries, Zod schemas, Stripe helpers, upload utilities
├── prisma/
│   ├── migrations/           # Prisma MySQL migrations
│   ├── schema.prisma         # Database schema
│   └── seed.ts               # Initial admin account seeder
├── public/
│   └── uploads/              # Local development upload directory (.gitkeep tracked)
├── types/                    # TypeScript declarations (NextAuth session types)
├── auth.config.ts            # Edge-safe Auth.js configuration
├── auth.ts                   # Server Auth.js setup with Credentials provider
└── middleware.ts             # Role-based route protection
```

---

## Getting Started

### Prerequisites
- **Node.js** 20+ (Node 22+ recommended for running `prisma/seed.ts` directly via `node`)
- **MySQL** 8+ / MariaDB 10.4+
- **Stripe CLI / Test Account** (optional, required for Stripe checkout & webhook testing)

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment variables
Copy `.env.example` to `.env` and fill in your local credentials:

```bash
cp .env.example .env
```

Required variables:
| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | MySQL connection string for Prisma |
| `AUTH_SECRET` / `NEXTAUTH_SECRET` | Secret used to sign Auth.js JWT tokens |
| `AUTH_URL` / `NEXTAUTH_URL` | Base application URL (e.g. `http://localhost:3000`) |
| `AUTH_TRUST_HOST` | Trust host header in Auth.js (`true` for local/proxy setups) |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` / `ADMIN_NAME` | Credentials for the seeded admin account |
| `NEXT_PUBLIC_APP_NAME` / `NEXT_PUBLIC_APP_URL` | Public storefront brand name and URL |
| `STRIPE_SECRET_KEY` | Server-side Stripe secret key (`sk_test_...`) |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret (`whsec_...`) |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Browser-safe Stripe publishable key (`pk_test_...`) |

### 3. Run database migrations and seed admin user
```bash
npx prisma generate
npx prisma migrate deploy
npm run db:seed
```

### 4. Start the development server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Next.js development server |
| `npm run build` | Build production bundle |
| `npm run start` | Run production server |
| `npm run lint` | Run ESLint checks |
| `npm run typecheck` | Run TypeScript type check (`tsc --noEmit`) |
| `npm run db:seed` | Seed the default admin account via `prisma/seed.ts` |
