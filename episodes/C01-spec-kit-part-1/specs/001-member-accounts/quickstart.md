# Quickstart: Validate Member Accounts

**Feature**: `001-member-accounts` | Plan: [plan.md](./plan.md)

This guide proves the feature works end to end on a local machine. It follows the single setup path that the README will contain (Principle IV). It uses the **local sign-in emulator** and **Mailpit**, so it needs no credentials for the sign-in provider, the database host or the email delivery service.

## Prerequisites

| Tool | Version |
|------|---------|
| Node.js | 24 LTS (`.nvmrc`) |
| npm | 11+ (bundled with Node 24) |
| Docker with Compose v2 | Docker Engine 27+ |
| A Chromium, Firefox or WebKit browser for manual checks | current |

## Setup (from a clean clone)

```bash
cp .env.example .env          # placeholders only; local defaults work as-is
npm ci
npm run setup                 # generates the local JWT signing key into .local/ (gitignored)
docker compose up -d db mail  # Postgres 17 on :5432, Mailpit on :1025 (SMTP) / :8025 (web inbox)
npm run db:migrate            # runs db/migrations, plus db/dev-migrations when SIGNIN_PROVIDER=local
npm run dev                   # web app on http://localhost:5173, account API on http://localhost:8787
```

Expected result: `http://localhost:5173` shows the home page with "Sign in" and "Sign up" in the header, and `http://localhost:8025` shows an empty inbox.

## Automated validation

| Command | Proves | Gate |
|---------|--------|------|
| `npm run test:db` | Member A can't read, insert, update or delete member B's rows as `app_member`, with or without a subject set; `account_system` has no table access outside the functions | Principle I |
| `npm run test:api` | Every response in [contracts/account-api.yaml](./contracts/account-api.yaml), the FR-022 sequence, and the rate limits | FR-001–FR-022 |
| `npm run test:contract` | Every case in [contracts/sign-in-provider.md](./contracts/sign-in-provider.md) against the `local` adapter | R-04 |
| `npm run test:web` | Component behaviour and accessibility (labels, error linking, focus) | FR-020 |
| `npm run test:e2e` | Every scenario below in a real browser, plus axe on every route and state in [contracts/ui-routes.md](./contracts/ui-routes.md) | SC-004, SC-007, SC-008 |
| `npm run secrets:scan` | No secrets in the working tree or history | Principle II |

Expected result: every command exits 0. `test:e2e` reports **0 axe violations**.

## Manual validation scenarios

Use a fresh email for each run, for example `ann+<n>@example.test`. Confirmation emails appear in Mailpit at `http://localhost:8025`.

| # | Steps | Expected | Covers |
|---|-------|----------|--------|
| 1 | Open `/sign-up` and enter `Ann@Example.test ` (with a trailing space) and `correct-horse` | "Check your email" message; one email in Mailpit addressed to `ann@example.test` | AC1.1, AC1.2, FR-002 |
| 2 | Sign up again with `ann@example.test` and `other-pass-1` | "An account with this email already exists…" | AC1.3, SC-005 |
| 3 | Sign in with `ann@example.test` / `correct-horse`, then sign out and sign in with `other-pass-1` | The first works; the second shows "The email or password is incorrect." | AC1.4 |
| 4 | Submit `/sign-up` with an empty email, then an empty password, then `short` | The error summary gets focus; each field shows its own message | AC1.5, FR-004 |
| 5 | Sign in as an unconfirmed account | Signed in; the confirmation notice is visible | AC2.3 |
| 6 | Select "Send a new confirmation email", then select it again straight away | The first shows "We've sent a new confirmation email…" and a new email arrives; the second shows "Please wait … seconds" | AC2.4, FR-012 |
| 7 | Open the **older** link from Mailpit | "This link can't be used…" | FR-009 |
| 8 | Open the **newest** link | "Your email is confirmed." | AC2.1 |
| 9 | Open the same link again | "Your email is already confirmed." | AC2.2 |
| 10 | Sign in again | No confirmation notice | AC2.5 |
| 11 | Sign in with a wrong password, then with an unregistered email | Identical message both times | AC3.2, AC3.3, SC-006 |
| 12 | Sign out, then press Back several times | Signed-out header everywhere, no email shown; `/account` goes to `/sign-in` | AC4.1, AC4.2, SC-008 |
| 13 | **FR-022**: sign up `bob@example.test` / `first-pass-1` and don't confirm. Sign up again with `second-pass-2`. Check that `first-pass-1` still works. Open the newest link and check that `second-pass-2` works and `first-pass-1` doesn't. | As described; any session signed in with `first-pass-1` is signed out | FR-022 |
| 14 | Enter a wrong password 10 times for one account, then the correct one | The same generic message, including for the correct password, until 15 minutes have passed | FR-016 |
| 15 | While signed in, open `/sign-up` and `/sign-in` | "You're already signed in as …" | Edge case |
| 16 | Do scenarios 1, 5, 6 and 12 with the keyboard only, then with a screen reader (VoiceOver or NVDA) | Everything works; focus is visible; errors and status messages are announced. Record the result in the PR. | FR-020, Principle III |

## Staging check against the hosted services

Run this once per sign-in provider or configuration change. It is not part of local setup.

```bash
SIGNIN_PROVIDER=hosted npm run test:contract   # needs the staging values in the deployment's secret manager
```

Expected result: every contract case passes against the hosted adapter, including P5 (`setPasswordHash`) and P3 (throttling).

## Reset

```bash
docker compose down -v   # removes local database and mail data
```
