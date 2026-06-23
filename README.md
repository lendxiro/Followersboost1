# FollowerBoost

A social-media growth services ordering platform: customers submit a profile
link and request services (follower growth, likes, engagement, shares,
content promotion); pay via Paystack or Flutterwave; and track order status
through a dashboard. Admins review, fulfill, and manage orders through a
separate admin panel.

## What this codebase does — and deliberately does not do

This app is the **ordering, payment, and tracking layer** for a growth
services business. It intentionally contains **no code that automates
actions against any social media platform** (no bots, no scripted
follows/likes, no scraping of private data). Order fulfillment is handled by
your own operations process — either manually by an admin (status updates in
`/admin/orders`), or by a separate fulfillment system you operate and vet
yourself, which can report progress back via `POST /api/fulfillment/webhook`.

It also never:
- Requests, stores, or transmits a user's social media password
- Presents any screen designed to resemble a platform's login page
- Stores raw payment card details (Paystack/Flutterwave handle all of that)

See `docs/SECURITY.md` and `docs/API.md` for details, and the in-app Privacy
Policy (`/privacy`) for the user-facing data disclosure.

## Stack

- **Framework:** Next.js 14 (App Router), TypeScript
- **Database:** PostgreSQL via Prisma ORM
- **Auth:** Custom email/password auth, bcrypt password hashing, JWT session
  cookies (httpOnly, signed, 7-day expiry)
- **Payments:** Paystack + Flutterwave (server-side initialize/verify +
  signed webhooks)
- **Styling:** Tailwind CSS
- **Charts:** Recharts (admin analytics)

## Project structure

```
prisma/
  schema.prisma        Database schema
  seed.ts               Creates an initial admin user
src/
  app/
    page.tsx            Landing page
    login/ register/    Auth pages
    dashboard/          Customer dashboard (auth-guarded)
    admin/              Admin panel (admin-role-guarded)
    privacy/ terms/      Legal pages
    api/                All backend routes (see docs/API.md)
  components/
    marketing/          Landing page sections
    dashboard/           Customer dashboard UI
    admin/               Admin UI
  lib/
    auth.ts             Password hashing, session JWTs
    db.ts               Prisma client singleton
    validation.ts        Zod schemas for every form/API input
    pricing.ts           Single source of truth for service pricing
    rate-limit.ts         In-memory rate limiter
    payments/            Paystack + Flutterwave clients
  middleware.ts          Edge-level route protection (UX layer only)
docs/
  API.md                Full API reference
  DEPLOYMENT.md          Deployment instructions
  SECURITY.md            Security & privacy implementation notes
```

## Local setup

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Start PostgreSQL** (locally via Docker, or use a hosted instance):
   ```bash
   docker run --name followerboost-db -e POSTGRES_PASSWORD=postgres \
     -e POSTGRES_DB=followerboost -p 5432:5432 -d postgres:16
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   # then edit .env — at minimum set DATABASE_URL and JWT_SECRET
   ```
   Generate a secret:
   ```bash
   openssl rand -base64 32
   ```

4. **Run migrations**
   ```bash
   npx prisma migrate dev --name init
   ```

5. **Seed an admin account** (optional but recommended)
   ```bash
   npm run seed
   ```
   This creates an admin user using `SEED_ADMIN_EMAIL` /
   `SEED_ADMIN_PASSWORD` from your `.env` (defaults shown in
   `.env.example`). **Change this password immediately after first login.**

6. **Run the dev server**
   ```bash
   npm run dev
   ```
   Visit `http://localhost:3000`.

## Payment provider setup

You need test (or live) API keys from both providers to fully exercise
checkout:

- **Paystack:** [dashboard.paystack.com](https://dashboard.paystack.com) →
  Settings → API Keys & Webhooks. Set the webhook URL to
  `https://yourdomain.com/api/payments/paystack/webhook`.
- **Flutterwave:** [dashboard.flutterwave.com](https://dashboard.flutterwave.com)
  → Settings → API. Set the webhook URL to
  `https://yourdomain.com/api/payments/flutterwave/webhook` and copy the
  "Secret Hash" into `FLUTTERWAVE_WEBHOOK_SECRET_HASH`.

Webhooks won't reach `localhost` directly — use a tunnel like `ngrok` during
local testing:
```bash
ngrok http 3000
```
and point each dashboard's webhook URL at the resulting `https://*.ngrok.io`
address.

## Scripts

| Command                  | Description                              |
|---------------------------|-------------------------------------------|
| `npm run dev`              | Start the dev server                      |
| `npm run build`            | Production build (runs `prisma generate`) |
| `npm run start`            | Start the production server               |
| `npm run prisma:migrate`  | Run a new migration in development        |
| `npm run prisma:studio`   | Open Prisma's DB GUI                      |
| `npm run seed`             | Create the seed admin user                |

## Further reading

- [`docs/API.md`](docs/API.md) — full endpoint reference
- [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) — production deployment guide
- [`docs/SECURITY.md`](docs/SECURITY.md) — security & privacy notes
