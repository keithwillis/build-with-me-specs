# Implementation Plan: Member Accounts

**Branch**: `001-member-accounts` | **Date**: 2026-11-24, revised 2026-11-28 (twice) | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-member-accounts/spec.md`

**Naming rule for this feature's design documents**: spec.md, plan.md, research.md, data-model.md, quickstart.md and the contracts refer to vendors generically as **the database host**, **the sign-in provider** and **the email delivery service**.

**Vendor choice**: all three vendors have been chosen. The database host and the sign-in provider come from the same vendor. All three are named only in [tasks.md](./tasks.md) and in the code and deployment docs those tasks create. The site stays on the sign-in provider's **free plan** and upgrades as demand grows (spec Clarifications, 2026-11-28). The design relies only on the free-plan capabilities in [research.md](./research.md) R-03 (F1–F10). Each provider setting was checked against the docs and on the local stack on 2026-11-28. The rows that couldn't be checked locally are confirmed on the hosted project before launch (tasks.md T146).

## Summary

Visitors can sign up with an email and password, confirm their email from a link, set their password from a password reset email, sign in and sign out (spec User Stories 1–3). Confirming only confirms the email: the sign-up password stops working, and the address owner sets the account's password from their inbox (spec owner decision, 2026-11-28).

The site has three parts:

- **Web app**: a React single-page app that renders every page and message. It talks only to the backend, on the same origin, and never holds the sign-in provider's tokens.
- **Backend for frontend (the backend)**: a TypeScript service, grown from the account API.
  - It runs every sign-in step on the visitor's behalf, calling the sign-in provider with only its publishable key.
  - It keeps each session's provider tokens encrypted in the database, and gives the browser one `__Host-session` cookie (`HttpOnly`, `Secure`, `SameSite=Strict`).
  - It enforces the per-address limits and the session limits: 7 days idle, 30 days at most.
  - Sign-out ends every session the account has, on every device.
- **Sign-in provider**: holds the accounts, passwords, confirmation and reset links, and its own sessions. It sends email through the email delivery service over SMTP.

The site's own tables live in Postgres on the database host, with row-level security forced on every one (Constitution Principle I). Audited triggers keep them in step with the provider's account store. On the free plan there are no automatic backups, so a nightly CI job exports the database, encrypts it and stores it off-site (spec FR-037). Local runs and CI use the provider's own local stack (sign-in service, Postgres and Mailpit in Docker), so the whole site runs from a clean clone without credentials (Principle IV).

The web app is styled mobile first: base styles target a 360 px-wide phone, and wider layouts are added only with `min-width` media queries. Buttons and links have tap targets of at least 44×44 px, and no information or action is reachable only by hovering (Principle V, FR-023).

## Technical Context

**Language/Version**: TypeScript 5.9 on Node.js 24 LTS (backend and tooling); TypeScript 5.9 in the browser (web app); SQL for Postgres 17

**Primary Dependencies**:

- Web app: React 19, Vite 7 (with a dev proxy for `/api`), React Router 7, TanStack Query 5
- Backend: Fastify 5, `@fastify/cookie`, `pg`, `jose` (JWT verification), Node `crypto` (AES-256-GCM, HMAC), and the provider's auth REST API behind `SignInService`
- Email: sent by the sign-in provider over SMTP, through the email delivery service (Mailpit in the local stack)
- Local stack: the sign-in provider's CLI, as an npm dev dependency
- Migrations: `dbmate`, run through Docker Compose against the local stack's Postgres
- Backups: Postgres 17 `pg_dump`, `age` encryption, and an off-site object store, still to be chosen (research R-18)

**Storage**: Postgres 17 on the database host. It holds the provider's own schema, which the provider manages, and the site's `account` schema: `members`, `auth_events`, `web_sessions` and `rate_events`, with row-level security forced on every table (see [data-model.md](./data-model.md)).

**Testing**:

- Vitest for unit, backend and database-isolation tests, and the sign-in provider contract suite (local stack in CI, hosted in staging)
- Testing Library + `vitest-axe` for components
- Playwright + `@axe-core/playwright` for end-to-end and accessibility tests, in Chromium and Firefox locally
- Playwright at a 360 × 800 viewport for the mobile checks: no horizontal scroll (`scrollWidth` no wider than the viewport) and no tap target under 44×44 px on every route and state (SC-009)
- gitleaks for secret scanning

**Target Platform**:

- Evergreen desktop and mobile browsers (last 2 versions of Chromium, Firefox and Safari)
- The backend runs in any Node 24 server-side runtime (a container or a serverless function) behind the same host name as the web app

**Project Type**: Web application (SPA front end + backend for frontend + database)

**Performance Goals**:

- Sign-up completes in under 1 minute (SC-001)
- Sign-in completes in under 15 seconds (SC-003)
- 95% of confirmation emails arrive within 2 minutes (SC-002), while under the site-wide email limits. Measured locally from Mailpit arrival times, and in staging from the email delivery service's `email.delivered` events (tasks.md T139)
- Backend p95 under 500 ms for `GET /api/me`, and under 1.5 s for endpoints that call the provider

**Constraints**:

- WCAG 2.2 AA on every route and state
- Mobile first: works at 360 px wide with no horizontal scrolling, tap targets at least 44×44 px, nothing hover-only (FR-023)
- No password, token, cookie value or other person's data in logs, emails or errors
- `Cache-Control: no-store` on every backend response
- The browser holds only the `__Host-session` cookie. No provider token is in browser storage, page memory or a readable cookie (FR-028)
- Same origin only; every POST needs `Origin: SITE_URL` and a JSON body (FR-030)
- Content security policy with `script-src 'self'`, `connect-src 'self'` and `Referrer-Policy: no-referrer` on every page (FR-028, FR-032)
- Sessions end after 7 days idle or 30 days at most, enforced in the database (FR-027)
- Per visitor address: 150 sign-in attempts per 5 minutes; 30 sign-up, resend and reset requests per 5 minutes (FR-016, FR-026)
- The provider settings below, identical locally and hosted (FR-035)
- Nightly encrypted off-site export, kept 30 days (FR-037)

**Provider settings** (set in the local stack's `config.toml` and in the hosted project, compared by contract case 20; "Checked" is the 2026-11-28 result, research R-03):

| Setting | Value | Spec | Checked |
|---------|-------|------|---------|
| Email sign-up enabled, "confirm email" on | on | FR-005, FR-011 | ✓ local |
| Minimum password length | 8, no character-type rules | FR-004 | ✓ local |
| Access token (JWT) expiry, asymmetric signing key | 900 seconds, ES256 | FR-027, FR-031 | ✓ local |
| Refresh token rotation and reuse interval | on, 10 seconds (default) | FR-027 | ✓ rotation; reuse doesn't end the session, and nothing relies on that |
| Confirmation and reset link (email OTP) expiry | 3600 seconds (default) | FR-009, FR-036 | Hosted check |
| Minimum interval between emails per address | 60 seconds (`"1m"`; the CLI's generated default is `"1s"`) | FR-012 | ✓ local |
| Rate limit: sign-ups and sign-ins (sign-up, resend, recover) | 600 per 5 minutes per address. This is a site-wide ceiling, because the provider sees only the backend's address | FR-026, R-10 | Hosted check (not enforced locally) |
| Rate limit: token endpoint (password sign-in and refresh) | 1800 per 5 minutes per address (site-wide ceiling) | FR-016, R-10 | Hosted check (not enforced locally) |
| Rate limit: token verifications | 600 per 5 minutes per address (site-wide ceiling) | FR-007, R-10 | Hosted check |
| Rate limit: emails sent | 30 per hour (default with custom SMTP) | FR-012, SC-002 | Hosted check |
| Custom SMTP | on: Mailpit locally, the email delivery service hosted (port 465) | R-14 | Hosted check |
| Confirmation and recovery email templates | the committed templates, link in the fragment | FR-032, FR-036 | ✓ local |
| Site URL and allowed redirect URLs | `SITE_URL`, `{SITE_URL}/confirm-email` and `{SITE_URL}/set-password` only | FR-007, FR-036 | ✓ local |
| Data API exposed schemas | do not include `account` or `app` | FR-033 | ✓ local |
| IP address forwarding (`Sb-Forwarded-For`) | off, because it needs the secret key (research R-01) | R-10 | n/a |
| Session time-box and inactivity timeout | not set (paid plan only); the backend enforces 7 and 30 days | FR-027 | n/a |

**Backend settings** (environment, identical locally and hosted apart from secrets): cookie `__Host-session`; idle 7 days; absolute 30 days; `last_seen_at` throttle 60 seconds; per-address limits as above; key set fetch timeout 3 seconds.

**Scale/Scope**: Small public membership site (expected under 10k members). The email delivery service's free plan allows 100 emails a day, which caps new members at about 50 a day. This feature has 8 routes, 8 backend endpoints, 4 site tables and 2 email templates.

All items are resolved. There are no NEEDS CLARIFICATION markers left (see [research.md](./research.md)).

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-checked after Phase 1 design.*

| Principle / Gate | How this plan meets it | Status |
|------------------|------------------------|--------|
| **I. Member Data Isolation in the Database** (non-negotiable) | **Default deny**: every site table (`members`, `auth_events`, `web_sessions`, `rate_events`) has `ENABLE` + `FORCE ROW LEVEL SECURITY` and no access without a policy. **Own row only**: every request runs as `app_member` (`NOBYPASSRLS`, owns nothing), with the verified token subject and the cookie's hash in transaction-local settings. `members_self_select` returns only the caller's row. A `web_sessions` row is visible only with its own cookie hash, and only within 7 days idle and 30 days total. The only bulk delete allowed is of the verified owner's own sessions. `app_member` has no access to event rows. **No bypass roles**: the migration role `app_owner` never serves requests, and the database host's built-in roles have no privileges on the site's schemas. **Policies with tables**: each table's policies are created in the same migration. **Tests**: `npm run test:db` proves at the database layer that member A cannot read, insert, update or delete member B's rows, including through raw SQL with no filters and with no subject or session set. | PASS, with the notes below |
| **Note on the sign-in provider's account store** | The provider keeps its users, password hashes and sessions in its own schema in the same database, and its service role owns those tables, so row-level security doesn't apply to it there. This plan treats that schema as the sign-in service's internal credential store, not as a site table holding member data. No member request reaches it: the backend never queries it, and the host's built-in roles and data API have no access to it (FR-033, checked by tasks.md T024). **This reading of Principle I needs the reviewer's explicit agreement** in the same pull request acknowledgement as the audited path (tasks.md T149). If the reviewer disagrees, the constitution needs an amendment, or a sign-in provider whose store is outside the site's database. | Needs reviewer acknowledgement |
| **Note on the audited path (spec FR-024)** | The provider runs the cross-account steps itself (duplicate check, confirmation, resend, reset). The site's cross-account writes are the sync from the provider's user table into `account.members`, plus one write back into the provider's store: emptying the sign-up password when the email is confirmed (spec FR-007). Three `SECURITY DEFINER` trigger functions do them. They are owned by `account_fn`, which can't log in, doesn't bypass row-level security and doesn't own tables. No role has `EXECUTE` on them, so they run only as triggers, and they reach rows only through column-limited `TO account_fn` policies. They can do three things and nothing else: add an unconfirmed row, confirm an unconfirmed row, and clear the stored password hash on the provider row being confirmed. There is no delete, no change to a confirmed row, no change to any other provider row, and nothing returned. Each run writes an audit row (data-model.md "Sync triggers"). This is the "separate audited path" the constitution's Security & Data Constraints require for cross-account access. **The reviewer must explicitly acknowledge this in the pull request** (tasks.md T149). | Needs reviewer acknowledgement |
| **Note on the cleanup job** | Tables have `FORCE ROW LEVEL SECURITY`, so the owner role `app_owner` is held to policies too. `npm run db:cleanup` runs as `app_owner` through narrow `TO app_owner` policies that reach only three kinds of row: `auth_events` older than 90 days, expired `web_sessions` (which it first ends at the provider), and `rate_events` older than 1 hour. Each run writes a `cleanup_run` audit row, plus `session_expired` rows. It never serves a member request ([data-model.md](./data-model.md)). | PASS |
| **Note on the backup export** (spec FR-037) | The nightly CI export connects as the database host's owner role, because it must read the provider's schema as well as the site's. It is an audited admin task: it never serves a request, and each run writes a `backup_run` row. The export holds real member data, so it is encrypted inside the CI job with a public key and stored off-site, never as a CI artifact or in the repository (Principle II). The restore rehearsal runs in a throwaway CI runner, never on a developer machine (Principle IV: local runs never use real member data). **The reviewer must acknowledge this together with the audited path** (tasks.md T149). | Needs reviewer acknowledgement |
| **II. No Secrets in the Repository** (non-negotiable) | All configuration comes from environment variables. `.env.example` has placeholders only. `.env`, `*.pem` and the local stack's signing keys file are in `.gitignore`. gitleaks runs in CI as a merge-blocking check and as a pre-commit hook. These exist only in the deployment's secret manager, CI secrets or the provider's dashboard: the session encryption key, the rate-limit hashing key, database passwords, the SMTP key, the backup database credential and the storage credential. The backup's private decryption key is held offline by the owner. Only the public encryption key is committed. The site holds no sign-in admin or secret key. | PASS |
| **III. Accessible Pages** | Every route and state in [contracts/ui-routes.md](./contracts/ui-routes.md) gets an axe-core check in Playwright, and CI requires zero violations. Labelled fields, linked errors, focused error summary, live-region status messages, visible focus and tap targets of at least 44×44 px (Principle V; this replaces the 24 px minimum in research R-12). The site uses its own forms instead of hosted sign-in pages, so every page is under our control. The emails use our committed accessible templates. Manual keyboard and screen-reader checks are recorded in the PR (quickstart scenario 18). | PASS |
| **IV. One Documented Setup** | One README setup path: `npm ci` → `npm run setup` (starts the local stack with the committed `config.toml` and generates local keys) → `db:migrate` → `dev`. The provider's local stack removes any need for hosted credentials or production access (research R-04). Seed data is synthetic. CI runs the same setup from scratch before the tests. The backup workflow is deployment tooling, not part of local setup. | PASS |
| **V. Mobile First** | Base styles target a 360 px-wide phone, and wider layouts are added with `min-width` media queries. Every route and state in [contracts/ui-routes.md](./contracts/ui-routes.md) is loaded in Playwright at a 360 px viewport, and CI fails on horizontal scrolling or a tap target under 44×44 px. That is larger than the 24 px minimum in research R-12, and the 44 px rule applies. Nothing is shown or done only on hover. Wide content reflows instead of widening the page. | PASS |
| **Security & Data Constraints** | `/api/me` needs a valid session. Visitors get no member data. Logs use a redaction list (`password`, `token`, `tokenHash`, `authorization`, `cookie`, `set-cookie`) plus a scrubber that removes email addresses and token-shaped strings from messages, errors and stack traces (spec FR-021). `auth_events` has no free-text columns. Cross-site and cross-origin requests are refused, and a token that can't be verified gets no data (FR-030, FR-031). Every exposed credential can be replaced by following `docs/credential-rotation.md` (FR-034). Test data uses `@example.test` addresses. | PASS |
| **Quality gates 1–5** | `test:db`, `secrets:scan`, the axe checks in `test:e2e`, README setup verified in CI, and the 360 px mobile checks in `test:e2e` plus the no-hover-only check in `lint` | PASS |

**Gate result (pre-research)**: PASS. No unjustified violations, so Phase 0 can proceed.

**Gate result (post-design re-check, 2026-11-28)**: PASS, with three items for reviewer acknowledgement: the audited path, the backup export, and the reading of Principle I for the provider's own account store.

## Risks and design notes

- **Free-plan security gaps accepted in the spec** (Clarifications 2026-11-28):
  - no sign-in throttle per account, only per visitor address;
  - no leaked-password check;
  - response timing on failed sign-in isn't guaranteed equal.

  These are spec decisions. The provider's session timeouts and password hook become available on a paid plan, and can be switched on as a second layer after an upgrade.
- **Per-address limits behind the backend**: the provider sees the backend's address for every visitor, so its own per-address limits are raised to ceilings for the whole site, and the backend enforces the real per-visitor limits (research R-10). If the ceilings are set too low, everyone is locked out together. If they turn out not to be adjustable on the free plan, the pre-launch check fails and the site needs either IP forwarding (which needs the secret key) or a paid plan. Either way it goes back to the spec owner.
- **Visitor address from the hosting platform**: the per-address limits depend on reading the real client address from a header that only the hosting platform can set. The deployment doc names which header, and the backend ignores it when it isn't behind that platform.
- **`__Host-` cookies over local http**: Chromium and Firefox accept `Secure` cookies on `http://localhost`, but WebKit doesn't reliably. Local and CI end-to-end runs use Chromium and Firefox. Safari is checked against staging over https in the pre-launch check.
- **Squatting prevention depends on a write to the provider's user table** (spec owner decision 2026-11-28). The `disable_signup_password` trigger empties the stored password hash in the same transaction that confirms the email. The local stack confirmed that the provider then refuses the sign-up password, and that a password set from a reset email works (contract case 9; case 10 checks that setting it ends the other sessions). A provider upgrade could change how it writes that row, so the hosted contract run in the staging check repeats them. If the check fails, the fallback is to stop and take it back to the spec owner. The trigger is never to be quietly removed.
- **Email capacity**: every new member gets two emails (confirmation and reset). The email delivery service's free plan allows 100 a day and 3,000 a month, and the provider's site-wide limit is 30 an hour. That is about 50 sign-ups a day. If a send fails, the backend shows `service.unavailable`. Upgrade the email plan when real traffic gets near this.
- **The sign-up password is never used to sign in** (spec Assumptions). It only triggers the "confirm your email first" message. Dropping it from the form would change FR-001 and feature-01.md, so it stays.
- **Undocumented provider behaviours**: contract cases 1–11 passed on the local stack on 2026-11-28, and still run first in CI and in the hosted check (tasks.md T016). A different result sends the affected requirement back to the spec.
- **Free projects pause after a week of inactivity** on the hosted free plan. The nightly export probably counts as activity. Staging may still need to be woken before the staging check (tasks.md T145).
- **Backups**: the off-site object store isn't chosen yet, and the 30-day retention is a plan choice. The export can't be tested without real data, so the restore rehearsal (tasks.md T144) happens before launch, against the staging project.
- **Content security policy and the dev server**: the Vite dev server injects inline scripts, so the policy is added only to the built `index.html`. The security header tests run against `vite preview`.

## Project Structure

### Documentation (this feature)

```text
specs/001-member-accounts/
├── plan.md              # This file
├── research.md          # Phase 0: decisions R-01 to R-18, including the 2026-11-28 free-plan check
├── data-model.md        # Phase 1: tables, roles, policies, triggers, state transitions
├── quickstart.md        # Phase 1: setup and validation scenarios
├── contracts/
│   ├── account-api.yaml     # OpenAPI 3.1 for the backend
│   ├── sign-in-provider.md  # SignInService interface and contract tests
│   └── ui-routes.md         # Routes, states, exact messages, emails, accessibility behaviour
├── checklists/
│   └── requirements.md      # From /speckit-specify
└── tasks.md             # Phase 2 output (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
package.json                 # npm workspaces: web, api, packages/*, e2e; the provider CLI as a dev dependency
.nvmrc                       # 24
.env.example                 # every variable, placeholder values only
.gitignore                   # .env, *.pem, node_modules, dist, the local stack's temp files and signing keys
.gitleaks.toml
docker-compose.yml           # migrate (dbmate), pointed at the local stack's Postgres
<local stack config dir>/    # config.toml (the provider settings above), templates/confirmation.html, templates/recovery.html; name in tasks.md
backup/age-recipient.txt     # public key for encrypting exports (the private key is held offline)
README.md                    # the single setup section (Principle IV)

packages/
└── validation/              # shared email normalisation and format rules, password rules, field error codes
    ├── src/
    └── tests/

web/
├── index.html
├── src/
│   ├── app/                 # router, layout, header, live region, pageshow re-check, BroadcastChannel sign-out
│   ├── session/             # session context (reads GET /api/me; holds no tokens)
│   ├── pages/               # Home, SignUp, SignIn, ResendConfirmation, ConfirmEmail, ResetPassword, SetPassword, Account
│   ├── components/          # TextField, ErrorSummary, Button
│   ├── api/                 # typed backend client (same origin, cookie)
│   └── messages.ts          # all wording from contracts/ui-routes.md
└── tests/                   # Vitest + Testing Library + vitest-axe

api/
├── src/
│   ├── server.ts            # Fastify app, no-store, origin and JSON checks, log redaction
│   ├── routes/              # sign-up, sign-in, sign-out, confirm-email, confirmation-email, password-reset, set-password, me
│   ├── session/             # cookie, web_sessions store, AES-256-GCM, idle and absolute limits, refresh
│   ├── limits/              # per-visitor-address limits (rate_events)
│   ├── db/                  # app_member pool, withMember(subject, sessionHash) helper
│   └── sign-in/             # SignInService (the provider's auth REST API) and the JWT verifier
└── tests/
    ├── unit/
    ├── integration/         # endpoint tests against the local stack
    └── contract/            # provider-behaviour and sign-in-provider contract suites (local stack and hosted)

db/
├── migrations/              # dbmate SQL: roles, schema, tables + policies, triggers
├── cleanup.sql              # retention and session expiry job (runs as app_owner)
└── tests/                   # Vitest + pg row-level security isolation tests (Principle I)

e2e/
├── tests/                   # Playwright: every AC, edge cases, back button, every-device sign-out, keyboard path
└── a11y/                    # axe on every route and state in contracts/ui-routes.md

.github/workflows/ci.yml     # setup from scratch (local stack) → secrets scan → lint → test:db → test:api → test:contract → test:web → test:e2e
.github/workflows/backup.yml # nightly export → age → off-site store; manual restore rehearsal
```

**Structure Decision**: This is a web application split into `web/` (React SPA), `api/` (the backend for frontend) and `db/` (SQL migrations and isolation tests), plus a shared `packages/validation` so the forms and the backend apply the same rules for FR-002 and FR-004. `e2e/` holds the browser and accessibility gates. Everything is in one npm workspace, so the README has one setup path.

## Complexity Tracking

| Item | Why needed | Simpler alternative rejected because |
|------|-----------|--------------------------------------|
| A backend for frontend holding the provider tokens | The spec owner requires that the browser never holds them (FR-028), that sign-out reaches every device (FR-017), and 7-day and 30-day limits that the free plan can't enforce (FR-027) | Browser-held tokens were rejected by the spec owner; the provider's session timeouts need a paid plan |
| Per-visitor limits in the backend (`rate_events`) | The provider sees only the backend's address | Forwarding the visitor's address needs the provider's secret key |
| A site-owned `account.members` copy kept in step by triggers | Principle I needs member data in tables the site's row-level security governs, and later features join against it | Reading the provider's user table directly would need member requests to reach the provider's schema |
| `account_fn` owning `SECURITY DEFINER` trigger functions | The sync writes rows for accounts other than the requester's | A trigger running as the table owner would bypass row-level security, against Principle I |
| A nightly export from CI | The free plan has no automatic backups (FR-037) | The provider's daily backups need a paid plan |
