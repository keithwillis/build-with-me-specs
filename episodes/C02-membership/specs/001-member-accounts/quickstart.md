# Quickstart: Validate Member Accounts

**Feature**: `001-member-accounts` | Plan: [plan.md](./plan.md) | Revised 2026-11-28

This guide proves the feature works end to end on a local machine. It follows the single setup path that the README will contain (Principle IV). It uses the **sign-in provider's local stack**, which runs the sign-in service, Postgres and the Mailpit mail catcher in Docker. So it needs no credentials for the sign-in provider, the database host or the email delivery service.

## Prerequisites

| Tool | Version |
|------|---------|
| Node.js | 24 LTS (`.nvmrc`) |
| npm | 11+ (bundled with Node 24) |
| Docker with Compose v2 | Docker Engine 27+ (Docker Desktop on macOS and Windows) |
| A Chromium or Firefox browser for manual checks | current (WebKit doesn't reliably accept `Secure` cookies on `http://localhost`; Safari is checked on staging) |

## Setup (from a clean clone)

```bash
cp .env.example .env          # placeholders only; setup fills in the local values
npm ci                        # also installs the provider CLI as a dev dependency
npm run setup                 # generates the local signing key, session and rate-limit keys; starts the local stack; writes local values into .env
npm run db:migrate            # applies db/migrations to the local stack's Postgres
npm run dev                   # web app on http://localhost:5173 (proxies /api), backend on http://localhost:8787
```

Expected result: `http://localhost:5173` shows the home page with "Sign in" and "Sign up" in the header, and `http://127.0.0.1:54324` shows an empty Mailpit inbox.

## Automated validation

| Command | Proves | Gate |
|---------|--------|------|
| `npm run test:db` | Member A can't read, insert, update or delete member B's rows as `app_member`, with or without a subject or session set. A session row is readable only with its own hash and within 7 days idle and 30 days total. The triggers' limits hold. The host's built-in roles have no access | Principle I |
| `npm run test:api` | Every response in [contracts/account-api.yaml](./contracts/account-api.yaml). Also: cookie attributes, origin and JSON checks, per-address limits, session limits with a controlled clock, every-device sign-out, failing closed, and log redaction | FR-001–FR-037 |
| `npm run test:contract` | Every case in [contracts/sign-in-provider.md](./contracts/sign-in-provider.md) against the local stack (cases 1–11 first) | R-03, FR-035 |
| `npm run test:web` | Component behaviour and accessibility (labels, error linking, focus) | FR-020 |
| `npm run test:e2e` | Every scenario below in a real browser, plus axe on every route and state in [contracts/ui-routes.md](./contracts/ui-routes.md), and no sign-in tokens in browser storage | SC-004, SC-007, SC-008, SC-013 |
| `npm run secrets:scan` | No secrets in the working tree or history | Principle II |

Expected result: every command exits 0. `test:e2e` reports **0 axe violations**.

## Manual validation scenarios

Use a fresh email for each run, for example `ann+<n>@example.test`. Emails appear in Mailpit at `http://127.0.0.1:54324`.

| # | Steps | Expected | Covers |
|---|-------|----------|--------|
| 1 | Open `/sign-up` and enter `Ann@Example.test ` (with a trailing space) and `correct-horse` | "Check your email" message; one confirmation email in Mailpit addressed to `ann@example.test` | AC1.1, AC1.2, FR-002 |
| 2 | Sign up again with `ann@example.test` and `other-pass-1` | The same "Check your email" message, word for word | AC1.3, FR-003, SC-005 |
| 3 | Sign in with `ann@example.test` / `correct-horse`, then with `other-pass-1` | "Confirm your email first", with a link to send a new one; then "The email or password is incorrect." | AC2.3, AC1.4, FR-011 |
| 4 | Submit `/sign-up` with an empty email, then an empty password, then `short` | The error summary gets focus; each field shows its own message | AC1.5, FR-004 |
| 5 | On `/resend-confirmation`, ask for a new email for `ann@example.test`, then again straight away | The first shows "If there's an unconfirmed account…" and a new email arrives; the second shows "Please wait a minute…" | AC2.4, FR-012 |
| 6 | Open the **older** confirmation link from Mailpit | "This link can't be used…" | FR-009 |
| 7 | Open the **newest** link | "Your email is confirmed. We've sent an email … so you can set your password." The header stays signed out, and a "Set your password" email arrives | AC2.1, FR-007 |
| 8 | Sign in with `correct-horse` | "The email or password is incorrect." (the sign-up password no longer works) | FR-007, SC-015 |
| 9 | Open the same confirmation link again | "This link can't be used…", with a sign-in link | AC2.2, FR-008 |
| 10 | Open the "Set your password" email and choose `owner-pass-4` | "Your password is set." The header shows "Signed in as ann@example.test" | AC2.6, FR-036 |
| 11 | In DevTools, look at Application → Storage | Only one cookie, `__Host-session` (HttpOnly, Secure, SameSite=Strict); nothing about sign-in in local or session storage | FR-028 |
| 12 | Sign in as the same member in a second browser, then sign out in the first | "You've signed out on all your devices." The second browser shows the signed-out state on its next page load | AC4.1, FR-017, SC-013 |
| 13 | Press Back several times in the first browser | Signed-out header everywhere, no email shown; `/account` goes to `/sign-in` | AC4.2, FR-018, SC-008 |
| 14 | Sign in with a wrong password, then with an unregistered email | Identical message both times | AC3.2, AC3.3, SC-006 |
| 15 | **Squatting**: sign up `bob+<n>@example.test` / `squatter-pass-1`. Sign up again with the same address, open the newest link, and set `owner-pass-2` from the reset email | `squatter-pass-1` never signs in at any step; `owner-pass-2` does | SC-015 |
| 16 | On `/reset-password`, ask for an email with an unregistered address | The same "If there's an account…" message; nothing arrives in Mailpit | FR-036 |
| 17 | While signed in, open `/sign-up` and `/sign-in` | "You're already signed in as …" | Edge case |
| 18 | Do scenarios 1, 5, 7, 10 and 12 with the keyboard only, then with a screen reader (VoiceOver or NVDA) | Everything works; focus is visible; errors and status messages are announced. Record the result in the PR. | FR-020, Principle III |

The per-address limits (FR-016, FR-026) and the 7-day and 30-day session limits (FR-027) are covered by automated tests with a controlled clock and request counts. They have no manual scenario.

## Pre-launch check on the hosted project

Run this before launch, and again after any provider setting or plan change. It is not part of local setup.

1. Apply the hosted setup doc (its path is in tasks.md) to the staging project.
2. Confirm on the hosted project each row of plan.md "Provider settings" marked "Hosted check", and each row of research.md R-03 marked the same way: link lifetime, rate-limit ceilings and whether they can be set on the free plan, the site-wide email limit, custom SMTP, templates, and signing keys.
3. Run the contract suite against the hosted project. Case 20, the settings comparison, must pass.
4. Run the end-to-end sign-in and sign-out scenarios in Safari against staging over https.
5. Measure SC-002 with the email delivery service's delivery events.
6. Rehearse a restore of the latest nightly export into a throwaway environment, and check the account count and the canary sign-in (SC-017).

Expected result: everything passes and is recorded in the provider behaviour record (its path is in tasks.md). A failure goes back to the spec owner.

## Reset

```bash
npm run stack:stop             # stops the local stack and removes its data
```
