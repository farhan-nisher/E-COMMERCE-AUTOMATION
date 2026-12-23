# AI CommerceOS

**Automate your store. Accelerate your growth.**

AI CommerceOS is an open-source automation platform for online stores. It connects to Shopify or WooCommerce, keeps products, orders, inventory and customers in one place, and automates the repetitive work: product copy, order triage, low-stock alerts, support replies, abandoned-cart recovery, marketing campaigns and reporting. A visual workflow builder ties it together, and a business assistant answers questions from your real store data.

It is a working application: a Next.js app, a Python AI service, and a Supabase (Postgres) database with row-level security. Nothing in it fakes success. Integrations without credentials report that they're not configured, AI features without a provider fall back to deterministic logic or say they're unavailable, and plans only change when Stripe confirms a payment.

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Integrations](#integrations)
- [Testing](#testing)
- [Deployment](#deployment)
- [Security](#security)
- [API](#api)
- [Project status and roadmap](#project-status-and-roadmap)
- [Contributing](#contributing)
- [License](#license)

## Features

| Module | What it does |
| --- | --- |
| **Product management** | AI-written SEO titles, descriptions, tags and categories; missing-information checks with a quality score; price recommendations from cost, margin rules and market prices you record; marketing copy; CSV import; bulk status, tag, category and price changes. |
| **Order automation** | Orders arrive from Shopify, WooCommerce, the API or manual entry. Each is categorised (standard, high value, international, wholesale, pre-order), scored for risk (velocity, mismatched addresses, unusual totals) and checked for duplicates. Status updates, fulfilment with tracking (synced back to Shopify/WooCommerce), order confirmations, admin notifications and shipment tracking via Shippo or EasyPost. |
| **Smart inventory** | Real-time stock with reservations and an audit trail of every movement; low-stock detection and alerts; demand forecasts (Holt-Winters with weekly seasonality); days-of-cover, restock quantities and fast/slow-mover classification; CSV inventory report. |
| **AI support agent** | Answers product, shipping and order-status questions on an embeddable chat widget and in the support inbox, grounded in your knowledge base (vector search with full-text fallback) and real order data. Sentiment and complaint categorisation, automatic human handoff, full conversation history. |
| **Marketing automation** | Facebook and Instagram captions, promotional emails, abandoned-cart recovery, product recommendations, follow-up workflows, RFM customer segmentation and campaign results. Email and WhatsApp campaigns go only to customers who opted in. |
| **Sales analytics** | Revenue, orders, AOV, customers and repeat rate for any period with period-over-period change; daily/weekly/monthly series; best sellers; status and risk breakdowns; 30-day forecast with backtest error; anomaly detection; rule-based insights with an optional AI-written summary. |
| **Workflow engine** | Event, schedule (cron with time zone) and manual triggers; 17 step types including conditions with branches, waits, notifications, email/WhatsApp, order and inventory actions, AI generation and outbound webhooks; retries with exponential backoff; per-step execution logs; safe test runs that simulate side effects. Ships with the five example workflows from the brief as templates. |
| **Business assistant** | Ask "Show me today's sales", "Which products are running low?" or "Find order #1042". Questions are routed to typed queries over your store's data; the LLM only rephrases the factual result and is never asked to invent numbers. |
| **Platform** | Multi-store tenancy, five roles (owner, admin, manager, support, analyst), team invitations, API keys, audit log, notifications, subscription plans with enforced limits, Stripe billing, platform admin dashboard. |

All 16 pages from the brief are implemented: landing, authentication, dashboard, products, orders, inventory, customers, support, marketing, analytics, workflow builder, assistant, integrations, billing, settings and admin.

## Screenshots

There are no screenshots in this repository yet, deliberately: they should be taken from a real running instance rather than mocked up. To capture your own:

1. Follow [Getting started](#getting-started) and sign up.
2. Run `cd apps/web && SEED_OWNER_EMAIL=you@example.com npm run seed:demo` to create a store clearly labelled "Demo Tea Shop (sample data)".
3. Select it in the store switcher and capture the pages you need. Save images under `docs/screenshots/` and link them here.

## Architecture

```
                     ┌──────────────────────── Vercel / Node ────────────────────────┐
 Browser ──────────▶ │ Next.js 14 (apps/web)                                          │
 (React, Tailwind,   │  • App Router pages + UI kit                                   │
  Recharts)          │  • /api/v1/* route handlers (Zod, RBAC, rate limits, audit)    │
                     │  • /api/webhooks/* (signature verified, deduplicated)          │
 Shopify, Woo,  ───▶ │  • /api/oauth/* callbacks                                      │
 Stripe, PayPal,     │  • /api/cron/* or `npm run worker` → job queue + scheduler     │
 Meta, Shippo …      └───────────┬───────────────────────────────┬────────────────────┘
                                 │ service role (server only)    │ bearer token
                                 ▼                               ▼
                     ┌───────────────────────────┐   ┌───────────────────────────────┐
                     │ Supabase                  │   │ AI service (services/ai)      │
                     │  • Postgres + RLS         │   │  FastAPI                      │
                     │  • Auth                   │   │  • OpenAI / Anthropic / Ollama│
                     │  • Storage (images)       │   │  • forecasting, RFM, pricing, │
                     │  • pgvector (RAG)         │   │    anomalies, sentiment…      │
                     │  • job queue, events      │   │  (no database access)         │
                     └───────────────────────────┘   └───────────────────────────────┘
```

- **Event-driven.** Webhooks and app actions write to `events`; active workflows matching the event are queued as jobs. Jobs are claimed with `FOR UPDATE SKIP LOCKED`, retried with backoff and dead-lettered after their last attempt.
- **Tenant isolation.** Every table has `store_id` and RLS policies via `is_store_member()` / `has_store_role()`. The service-role client is used only on the server and always with an explicit store id. Integration credentials are AES-256-GCM encrypted in a separate table with no RLS policies, so no user session can read them.
- **AI service boundary.** LLM and statistics code lives in a separate Python service with no database access. The web app sends it only the data a feature needs, meters usage per store, and degrades gracefully when it's unavailable.

More detail: [docs/architecture.md](docs/architecture.md).

### Repository layout

```
apps/web/            Next.js app: pages, API routes, worker, unit and integration tests
  app/               Pages (App Router) and API route handlers
  components/        UI kit, app shell, charts, feature components
  lib/               Domain logic, services, integrations, workflows, billing, security
  worker/            Standalone job worker
  scripts/           Demo data seeding
services/ai/         FastAPI AI service with tests
supabase/            Migrations, pgTAP tests, local config
docs/                Architecture, API, configuration, integrations, security, deployment
n8n/                 Example n8n workflows
```

## Getting started

### Prerequisites

- Node.js 20 or 22, npm 10
- Python 3.12
- [Supabase CLI](https://supabase.com/docs/guides/cli) and Docker (for local Supabase)

### 1. Clone and configure

```bash
git clone https://github.com/<you>/ai-commerceos.git
cd ai-commerceos
cp .env.example .env.local          # web app
cp .env.example services/ai/.env    # AI service (only the AI_* / provider keys are read)
```

Generate the secrets the app needs:

```bash
openssl rand -base64 32   # ENCRYPTION_KEY
openssl rand -hex 24      # CRON_SECRET
openssl rand -hex 24      # AI_SERVICE_TOKEN (same value in both env files)
```

### 2. Start Supabase

```bash
supabase start            # prints the local URL, anon key and service role key
supabase db reset         # applies supabase/migrations
```

Put the printed values in `.env.local` as `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` and `SUPABASE_SERVICE_ROLE_KEY`.

### 3. Start the AI service

```bash
cd services/ai
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
uvicorn app.main:app --reload --port 8000
```

Without an LLM key the service still runs forecasting, inventory, pricing, segmentation, anomaly and sentiment endpoints; generation endpoints return `503 not_configured` and the web app uses its fallbacks.

### 4. Start the web app and worker

```bash
cd apps/web
cp ../../.env.local .env.local
npm install
npm run dev               # http://localhost:3000
npm run worker:dev        # second terminal: job queue + scheduler (reads .env.local)
```

Sign up, create a store, and you're in. Local Supabase sends confirmation emails to Inbucket at http://localhost:54324.

### Docker

`docker compose up` runs the web app, worker and AI service (and optionally n8n with `--profile n8n`). Supabase still runs through the CLI. See [docs/deployment.md](docs/deployment.md).

## Configuration

Every variable is listed in [.env.example](.env.example) and explained in [docs/configuration.md](docs/configuration.md). Only `NEXT_PUBLIC_*` values reach the browser; everything else stays on the server.

| Required | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | Database and auth |
| `ENCRYPTION_KEY` | Encrypts integration credentials (32+ characters) |
| `CRON_SECRET` | Protects the cron endpoints |
| `NEXT_PUBLIC_APP_URL` | Used for OAuth redirects and webhook URLs |

| Optional | Enables |
| --- | --- |
| `AI_SERVICE_URL`, `AI_SERVICE_TOKEN` + a provider key in the AI service | AI generation, forecasts, insights |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_*` | Subscription billing |
| `SHOPIFY_API_KEY`, `SHOPIFY_API_SECRET` | Shopify OAuth app |
| `META_APP_ID`, `META_APP_SECRET`, `META_WEBHOOK_VERIFY_TOKEN` | Facebook, Instagram, WhatsApp |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Gmail sending |

## Integrations

| Provider | Connection | What works |
| --- | --- | --- |
| Shopify | OAuth (GraphQL Admin API) | Product/order/customer/inventory sync, abandoned checkouts, fulfilment and cancellation pushed back, webhooks incl. mandatory GDPR topics |
| WooCommerce | REST API keys | Product/order sync, status and stock updates, auto-registered HMAC webhooks |
| Stripe | Restricted key | Payment events reconcile order payment status |
| PayPal | REST app credentials | Payment events, verified through PayPal's verification API |
| Facebook Page | Meta OAuth | Publish posts |
| Instagram | Meta OAuth (business account) | Publish image posts |
| WhatsApp Business | Cloud API token | Template messages and 24-hour-window replies, inbound messages to the support inbox |
| Gmail | Google OAuth | Order confirmations, campaigns, cart recovery, invitations |
| Shippo, EasyPost | API keys | Shipment tracking updates |
| n8n | Signing secret + API key | Signed outbound webhooks from workflows, inbound events and orders |

Setup steps for each, including the permissions requested: [docs/integrations.md](docs/integrations.md). Each provider has a **Test** button that makes a real API call, and none of them reports "connected" without verifying the credentials first.

## Testing

```bash
# Web: unit tests (domain logic, workflow engine, signatures, crypto, URL safety, assistant routing)
cd apps/web && npm test

# Web: type check and lint
npm run typecheck && npm run lint

# Web: integration tests against local Supabase (RLS isolation, plan protection, queue, usage limits)
NEXT_PUBLIC_SUPABASE_URL=… NEXT_PUBLIC_SUPABASE_ANON_KEY=… SUPABASE_SERVICE_ROLE_KEY=… npm run test:integration

# Database: pgTAP policy tests
supabase test db

# AI service
cd services/ai && pytest && ruff check app tests
```

CI runs all of these plus a production build and a secret scan: [.github/workflows/ci.yml](.github/workflows/ci.yml). See [docs/testing.md](docs/testing.md).

## Deployment

The reference setup is **Vercel** (web app), **Supabase** (database, auth, storage) and any container host for the AI service (Fly.io, Render, Railway, Cloud Run). Background jobs run either through Vercel Cron (every minute, which requires a Vercel Pro plan) or the standalone worker on a container host. Step-by-step: [docs/deployment.md](docs/deployment.md).

## Security

- Supabase Auth with email confirmation and password reset; role-based permissions checked in every API route and again by RLS in the database.
- Secrets never reach the browser. Provider credentials are encrypted at rest and decrypted only inside server-side integration code.
- Every webhook is signature-verified (HMAC, Stripe `t=/v1=`, PayPal verification API, Meta `X-Hub-Signature-256`) and deduplicated.
- Zod validation on every input; rate limits on auth-sensitive and expensive routes; SSRF protection on all user-supplied URLs.
- Audit log for security-relevant actions; error log with secret redaction.
- Messaging respects consent: campaigns skip customers without opt-in, and WhatsApp follows Meta's template and 24-hour rules.

Details and how to report a vulnerability: [SECURITY.md](SECURITY.md) and [docs/security.md](docs/security.md).

## API

All application endpoints live under `/api/v1`, use the Supabase session cookie (or an API key for `/api/v1/automation/*`) and return JSON errors of the form `{ "error": { "code", "message" } }`. The full reference is in [docs/api.md](docs/api.md). The AI service publishes OpenAPI docs at `/docs` outside production.

## Project status and roadmap

The core platform, all eight modules, all 16 pages and the listed integrations are implemented and covered by unit tests. Integrations are written against the providers' official APIs but must be verified with your own developer accounts before production use. [docs/roadmap.md](docs/roadmap.md) lists what's done, what's partial and what's next.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md) first.

## License

[MIT](LICENSE)
