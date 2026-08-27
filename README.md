# Pan Shop Ordering & Management Application

Modern **ORDER ONLINE → PAY ONLINE → SHOP PREPARES → CUSTOMER PICKS UP** system for Pan shops.

**No delivery in this version.** Customers collect from the shop.

## Features Implemented (MVP Core)

- **3 Roles**: Customer, Shopkeeper, Admin
- Multi-shop ready architecture
- Categories: Cutting / Complete + extensible
- Product catalog with shop-specific pricing & availability
- Add-ons & basic customization (sweetness etc.)
- Cart + Checkout (Pickup only)
- UPI/QR payment – shopkeeper uploads QR, customer scans or downloads
- Unique human-readable order numbers (`PAN-YYYYMMDD-XXXXX`)
- Full order status lifecycle with history
- Shopkeeper dashboard (New / Preparing / Ready / Completed)
- Customer order tracking timeline
- Estimated waiting time (basic)
- QR code for pickup verification
- Favorites & Reorder foundation
- Seed data for immediate testing
- Mobile-first responsive UI with dark mode support
- Prisma + PostgreSQL schema matching the full specification

## Tech Stack

- Next.js 15 (App Router) + TypeScript
- Tailwind CSS + shadcn-style components
- Prisma + PostgreSQL
- UPI QR payment (Razorpay temporarily disabled)
- JWT auth (simple credentials)
- Zustand (cart)
- Zod validation

## Quick Start (Ready to Use)

### 1. Prerequisites
- Node.js 20+
- PostgreSQL database (free: [Neon.tech](https://neon.tech) or Supabase)

### 2. Clone / Download
```bash
# If you push this repo to GitHub first
git clone https://github.com/YOUR_USERNAME/pan-shop-app.git
cd pan-shop-app
```

### 3. Install
```bash
npm install
```

### 4. Environment
```bash
cp .env.example .env
```
Edit `.env`:
- `DATABASE_URL` → your Postgres connection string
- `JWT_SECRET` → long random string
- Razorpay test keys from https://dashboard.razorpay.com (Test Mode)

### 5. Database
```bash
npx prisma db push
npm run db:seed
```

### 6. Run
```bash
npm run dev
```
Open http://localhost:3000

### Demo Logins (after seed)
| Role        | Mobile       | Password   |
|-------------|--------------|------------|
| Admin       | 9999999999   | admin123   |
| Shopkeeper1 | 8888888881   | shop123    |
| Shopkeeper2 | 8888888882   | shop123    |
| Customer    | 7777777777   | customer123|

## Deploy to Vercel (Free)

1. Push code to your GitHub (see below).
2. Go to [vercel.com](https://vercel.com) → New Project → Import the GitHub repo.
3. Add Environment Variables (same as `.env`).
4. For database: use Neon or Supabase (Vercel Postgres also works).
5. Deploy. Vercel will run `prisma generate` via postinstall.

**Important for production**:
- Use production Razorpay keys.
- Set `NEXT_PUBLIC_APP_URL` to your Vercel domain.
- Enable Razorpay webhooks pointing to `/api/payments/webhook`.
- Never commit real secrets.

## Push to GitHub (akshaymorkar1996 or your account)

```bash
cd pan-shop-app
git init
git add .
git commit -m "Initial Pan Shop Ordering & Management App"
git branch -M main
git remote add origin https://github.com/akshaymorkar1996/pan-shop-app.git
# Create the empty repo on GitHub first, then:
git push -u origin main
```

If the username does not exist or you don't have access, create a new repository under your own GitHub account and push there.

## Project Structure
```
src/
  app/                  # App Router pages + API routes
    api/                # REST APIs (auth, orders, payments...)
    (customer)/         # Customer pages
    (shopkeeper)/       # Shopkeeper dashboard
    (admin)/            # Admin dashboard
  components/           # UI components
  lib/                  # prisma, auth, razorpay helpers
  store/                # Zustand cart
prisma/
  schema.prisma         # Full normalized schema
  seed.ts               # Demo data
```

## Order Flow (Implemented)
1. Customer browses pans → customizes → cart → checkout (Pickup)
2. Backend creates Razorpay order
3. Customer pays
4. Backend verifies signature → confirms order → notifies shopkeeper
5. Shopkeeper accepts → prepares → marks Ready
6. Customer gets notification + shows order number / QR at shop
7. Shopkeeper marks Completed

## Next Steps for Full Production
- Add Socket.io or Supabase Realtime for live alerts & waiting time
- Firebase Cloud Messaging for push + sound
- Full reports + CSV/Excel export
- Coupon engine
- Ratings after completion
- Advanced queue/waiting-time algorithm
- Rate limiting, CSRF, audit log UI
- Image upload for products
- PWA support for installable app

## License
MIT – build on top of this for your pan shop business.

---
Built to match the detailed Pan Shop specification.
