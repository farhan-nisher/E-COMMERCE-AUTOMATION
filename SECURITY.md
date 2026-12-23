# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately using GitHub's **Report a vulnerability** button (Security tab → Advisories), not a public issue. Include steps to reproduce, the affected version or commit, and the impact you observed.

We aim to acknowledge reports within 3 business days and to share a fix timeline within 10. We'll credit you in the release notes unless you prefer otherwise.

## Supported versions

Security fixes are made on the latest release on `main`.

## Scope

In scope: the web app, API, worker, AI service, database policies and migrations in this repository.
Out of scope: vulnerabilities in third-party services (Supabase, Stripe, Shopify, Meta, Google), and issues that require an already-compromised server or leaked service-role key.

## For operators

- Rotate `SUPABASE_SERVICE_ROLE_KEY`, `ENCRYPTION_KEY`, `CRON_SECRET` and `AI_SERVICE_TOKEN` if you suspect exposure. Rotating `ENCRYPTION_KEY` requires reconnecting integrations.
- Keep `ALLOW_PRIVATE_OUTBOUND=false` in production.
- Restrict who has `profiles.is_platform_admin`.

How the platform protects data is described in [docs/security.md](docs/security.md).
