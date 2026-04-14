# Global Marketplace Scaffold

Minimal Next.js + TypeScript scaffold with Prisma (Postgres) and Stripe Checkout.

Quick start:
1. copy .env.example to .env and set DATABASE_URL and STRIPE_SECRET_KEY
2. npm install
3. npx prisma migrate dev --name init
4. npm run dev

This scaffold provides:
- Product CRUD API (pages/api/products)
- Stripe Checkout integration (pages/api/checkout)
- Simple product listing and product pages
