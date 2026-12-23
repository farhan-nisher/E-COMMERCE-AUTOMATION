# Contributing to AI CommerceOS

Thanks for helping. This guide covers how to set up, what we expect in a pull request, and a few rules that keep the project trustworthy.

## Set up

Follow [Getting started](README.md#getting-started). You need local Supabase for anything that touches the database.

## Before you open a pull request

1. Open an issue first for anything larger than a bug fix, so we can agree on the approach.
2. Keep pull requests focused: one change, with tests.
3. Run the checks CI runs:

   ```bash
   cd apps/web && npm run lint && npm run typecheck && npm test
   cd services/ai && ruff check app tests && pytest
   supabase test db
   ```

4. Database changes go in a **new** migration in `supabase/migrations/` (never edit an applied one). Every new table needs `store_id`, RLS enabled, policies, and a pgTAP test in `supabase/tests/`.
5. Update the docs in `docs/` when behaviour or configuration changes, and add an entry to `CHANGELOG.md`.

## Project rules

- **No simulated success.** If a feature depends on credentials or a provider that isn't configured, it must say so (`not_configured`), not pretend it worked.
- **No secrets in code, fixtures or tests.** Use placeholders and `example.com` addresses. CI runs gitleaks.
- **Tenant isolation is non-negotiable.** Server code using the service-role client must always filter by the authenticated store's id. Prefer the user-scoped client so RLS applies.
- **The assistant answers from data.** New assistant capabilities are typed queries; the LLM may phrase a result but never produce figures.
- **Messaging requires consent.** Anything that contacts customers must check consent and platform rules.
- **Validate every input** with Zod at the route boundary.

## Code style

- TypeScript strict mode, functional React components, Tailwind with the design tokens in `tailwind.config.ts`.
- Python: typed, formatted to `ruff`'s rules.
- Interface copy: sentence case, plain verbs, buttons say what happens ("Save changes", not "Submit"). Errors explain what went wrong and how to fix it.

## Commit messages

Use the imperative mood ("Add WooCommerce refund sync"). Reference issues with `Fixes #123`.

## Reporting security issues

Don't open a public issue. See [SECURITY.md](SECURITY.md).
