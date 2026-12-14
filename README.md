# JK Kesar Herbal — Luxury Kashmiri E-Commerce Platform

A full-stack Next.js (App Router) + Tailwind CSS + SQLite (`node:sqlite`) e-commerce storefront and Admin Dashboard built for **JK Kesar Herbal** (Jammu & Kashmir, India).

## Key Features

- **Brand Storefront (`/`)**: Announcement bar, sticky navigation, full-width Kashmiri saffron hero, 5 featured categories, all 8 signature products, dedicated Pure Kesar section (`1g` / `2g` / `5g` / `10g` editable packs), Our Kashmir Story, Why Choose Us, editable customer testimonials, WhatsApp & contact strip, and luxury footer.
- **Shop & Filters (`/shop`)**: Search, category filter pills, price/name/newest sorting, variant & quantity selection, wishlist hearts, and instant slide-over shopping basket.
- **Product Detail Pages (`/products/[slug]`)**: Multi-image gallery, editable descriptions, key ingredients, benefits, how to use, net quantity, variants, Add to Cart, Buy Now, customer reviews, and related products.
- **Checkout & Indian Payments (`/checkout`, `/orders/[orderNumber]`, `/track-order`)**: Shipping address form, coupon application, Indian payment methods (UPI, Credit/Debit Cards, Net Banking, Cash on Delivery) with Razorpay integration architecture (live gateway processing disabled until merchant credentials are configured), order confirmation, and live order tracking.
- **Customer Account (`/account`)**: Registration, login, order history, and wishlist.
- **Secure Admin Dashboard (`/admin`)**:
  - Default local credentials: `admin@jkkesarherbal.com` / `JKKesar@2026` (override in `.env`).
  - Add/edit/delete products, upload product photographs (`/api/upload`), manage variants/weights & INR pricing, manage inventory, update order statuses & tracking notes, view customers & contact messages, create/toggle discount coupons, edit homepage banners/testimonials/settings, and view sales analytics.

## Running Locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Database & Cloud Deployment

- **Local Persistence**: Uses Node's built-in SQLite database (`data/jk-kesar.db`) so all products, orders, users, reviews, coupons, and settings persist across page refreshes and server restarts.
- **Supabase Migration**: A PostgreSQL schema is included at `supabase/schema.sql` along with `.env.example` for migrating to Supabase in cloud production.
