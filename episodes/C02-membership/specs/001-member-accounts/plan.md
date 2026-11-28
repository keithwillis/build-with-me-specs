# Implementation Plan: Member Accounts

**Branch**: `001-member-accounts` | **Date**: 2026-11-24 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-member-accounts/spec.md`

**Naming rule for all documents in this feature**: vendors are referred to generically as **the database host**, **the sign-in provider** and **the email delivery service**. Vendors are chosen at deployment time against the criteria in [research.md](./research.md) R-03, R-13 and R-14.

## Summary

Visitors can sign up with an email and password, confirm their email from a link, sign in and sign out (spec User Stories 1–3).

The site has three parts:

- **Web app**: a React single-page app that renders every page and message.
- **Sign-in provider**: a hosted service that checks passwords and holds sessions.
- **Account API**: a small TypeScript service that runs the server-side rules: duplicate-email refusal (FR-003), the site's own email confirmation flow (FR-007–FR-012), and the FR-022 pending password replacement.

Account and confirmation records are kept in Postgres on the database host. Row-level security is forced on every table, and every request runs as a role that does not bypass it (Constitution Principle I). A local sign-in emulator and a local mail catcher sit behind the same interfaces as the hosted services, so the whole site runs from a clean clone without credentials (Principle IV).

## Technical Context

**Language/Version**: TypeScript 5.9 on Node.js 24 LTS (account API and tooling); TypeScript 5.9 in the browser (web app); SQL for Postgres 17

**Primary Dependencies**:

- Web app: React 19, Vite 7, React Router 7, TanStack Query 5, and the sign-in provider's browser SDK (behind `SignInClient`)
- Account API: Fastify 5, `pg`, `jose` (JWT verification), `zod`, `argon2`, and the sign-in provider's admin SDK (behind `SignInAdmin`)
- Email: the email delivery service's API, or SMTP to Mailpit locally (behind `EmailSender`)
- Migrations: `dbmate`, run through Docker Compose

**Storage**: Postgres 17 on the database host, with row-level security forced on every table (see [data-model.md](./data-model.md)). Sessions and password credentials are held by the sign-in provider.

**Testing**:

- Vitest for unit, API and database-isolation tests, and the sign-in provider contract suite
- Testing Library + `vitest-axe` for components
- Playwright + `@axe-core/playwright` for end-to-end and accessibility tests
- gitleaks for secret scanning

**Target Platform**:

- Evergreen desktop and mobile browsers (last 2 versions of Chromium, Firefox and Safari)
- The account API runs in any Node 24 server-side runtime (container or serverless functions)

**Project Type**: Web application (SPA front end + small API + database)

**Performance Goals**:

- Sign-up completes in under 1 minute (SC-001)
- Sign-in completes in under 15 seconds (SC-003)
- 95% of confirmation emails arrive within 2 minutes (SC-002)
- Account API p95 under 500 ms, excluding email send time

**Constraints**:

- WCAG 2.2 AA on every route and state
- No password, token or other person's data in logs, emails or errors
- `Cache-Control: no-store` on account responses
- Confirmation links expire after 24 hours
- Sessions end after 30 days idle
- Resends limited to 1 per 60 seconds and 5 per hour
- Sign-in throttled after 10 failures in 15 minutes

**Scale/Scope**: Small public membership site (expected under 10k members). This feature has 5 routes, 4 API endpoints, 3 tables and 1 email template.

All items are resolved. There are no NEEDS CLARIFICATION markers left (see [research.md](./research.md)).

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-checked after Phase 1 design.*

| Principle / Gate | How this plan meets it | Status |
|------------------|------------------------|--------|
| **I. Member Data Isolation in the Database** (non-negotiable) | **Default deny**: every table (`members`, `email_confirmations`, `auth_events`) has `ENABLE` + `FORCE ROW LEVEL SECURITY` and no access without a policy. **Own row only**: signed-in requests run as `app_member` (`NOBYPASSRLS`, owns nothing), with the verified token subject in a transaction-local setting. `members_self_select` returns only the caller's row. `app_member` has no access at all to confirmation or event rows. **No bypass roles**: the migration role `app_owner` never serves requests. **Policies with tables**: each table's policies are created in the same migration. **Tests**: `npm run test:db` proves at the database layer that member A cannot read, insert, update or delete member B's rows, including through raw SQL with no filters and with no subject set. | PASS, with the note below |
| **Note on pre-sign-in flows** | Sign-up and confirmation links have no signed-in member, but FR-003 and FR-022 need to know whether *some* account holds an email. These flows run as `account_system`, which **does not bypass row-level security**. It can only `EXECUTE` the reviewed `account.*` functions. They are owned by `account_fn`, which can't log in, doesn't bypass row-level security and doesn't own tables, and they reach rows only through column-limited `TO account_fn` policies. The functions return only result codes (never another account's data), have no `DELETE`, can't change a confirmed account, and write an audit row on every call (research R-06). This is the "separate audited path" the constitution's Security & Data Constraints require for cross-account access. **The reviewer must explicitly acknowledge this in the pull request.** | Needs reviewer acknowledgement |
| **II. No Secrets in the Repository** (non-negotiable) | All configuration comes from environment variables. `.env.example` has placeholders only. `.env`, `.local/` (generated dev JWT key) and `*.pem` are in `.gitignore`. gitleaks runs in CI as a merge-blocking check and as a pre-commit hook. The local emulator generates its signing key at setup, so no key is committed. Hosted credentials (`SIGNIN_ADMIN_SECRET`, database passwords, the email delivery service's key) exist only in the deployment's secret manager. | PASS |
| **III. Accessible Pages** | Every route and state in [contracts/ui-routes.md](./contracts/ui-routes.md) gets an axe-core check in Playwright, and CI requires zero violations. Labelled fields, linked errors, focused error summary, live-region status messages, visible focus and 24 px targets (research R-12). The site uses its own forms instead of hosted sign-in pages, so every page is under our control. Manual keyboard and screen-reader checks are recorded in the PR (quickstart scenario 16). | PASS |
| **IV. One Documented Setup** | One README setup path: `npm ci` → `npm run setup` → `docker compose up` → `db:migrate` → `dev` ([quickstart.md](./quickstart.md)). The `local` sign-in adapter and Mailpit remove any need for hosted credentials or production access (research R-04). Seed data is synthetic. CI runs the same setup from scratch before the tests. | PASS |
| **Security & Data Constraints** | `/api/me` and `/api/confirmation-email` need a verified token. Visitors get no member data. Logs use a redaction list (`password`, `token`, `authorization`) and `auth_events` has no free-text columns. Test data uses `@example.test` addresses. | PASS |
| **Quality gates 1–4** | `test:db`, `secrets:scan`, the axe checks in `test:e2e`, and README setup verified in CI | PASS |

**Gate result (pre-research)**: PASS. No unjustified violations, so Phase 0 can proceed.

**Gate result (post-design re-check)**: PASS. The data model, contracts and quickstart add no new tables, roles or setup steps beyond those assessed above. The one open item is the reviewer acknowledgement of the pre-sign-in path, which the constitution's "explicit, separate, audited" rule requires.

## Risks and design notes

- **FR-022 account takeover risk**: FR-022 lets the real owner of an address take back an account that someone else registered with it. That is the intent. But it also works the other way. Suppose A signs up with their own address and hasn't confirmed yet. An attacker then signs up again with A's address. The newest confirmation email now carries the attacker's password. If A opens it, A's account gets the attacker's password. To reduce this risk:
  - that email variant warns the reader not to open the link unless they just signed up again ([contracts/ui-routes.md](./contracts/ui-routes.md));
  - opening the link revokes all sessions;
  - the resend limits apply.

  This behaviour comes from the clarified spec. It isn't changed here, but **it is worth a second look by the spec owner**.
- **Hosted provider must support importing password hashes (criterion P5)**: if the chosen provider can't set a password from a hash, FR-022 can't be met as written without a spec change (research R-03 fallback).
- **Sign-up reveals that an email is registered**: the spec accepts this (Assumptions). It is reduced by a per-network-address sign-up limit (research R-10).

## Project Structure

### Documentation (this feature)

```text
specs/001-member-accounts/
├── plan.md              # This file
├── research.md          # Phase 0: decisions R-01 to R-16
├── data-model.md        # Phase 1: tables, roles, policies, functions, state transitions
├── quickstart.md        # Phase 1: setup and validation scenarios
├── contracts/
│   ├── account-api.yaml     # OpenAPI 3.1 for the account API
│   ├── sign-in-provider.md  # SignInClient / SignInAdmin interface and contract tests
│   └── ui-routes.md         # Routes, states, exact messages, emails, accessibility behaviour
├── checklists/
│   └── requirements.md      # From /speckit-specify
└── tasks.md             # Phase 2 output (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
package.json                 # npm workspaces: web, api, packages/*, e2e
.nvmrc                       # 24
.env.example                 # every variable, placeholder values only
.gitignore                   # .env, .local/, *.pem, node_modules, dist
.gitleaks.toml
docker-compose.yml           # db (postgres:17), mail (mailpit), migrate (dbmate)
README.md                    # the single setup section (Principle IV)

packages/
└── validation/              # shared email normalisation and format rules, password rules, field error codes
    ├── src/
    └── tests/

web/
├── index.html
├── src/
│   ├── app/                 # router, layout, header, live region, pageshow re-check
│   ├── auth/                # SignInClient interface + adapters (hosted, local), session context
│   ├── pages/               # Home, SignUp, SignIn, ConfirmEmail, Account
│   ├── components/          # TextField, ErrorSummary, ConfirmationNotice, Button
│   ├── api/                 # typed account API client
│   └── messages.ts          # all wording from contracts/ui-routes.md
└── tests/                   # Vitest + Testing Library + vitest-axe

api/
├── src/
│   ├── server.ts            # Fastify app, no-store headers, log redaction
│   ├── routes/              # sign-up, confirm-email, confirmation-email, me
│   ├── db/                  # pools for app_member / account_system, withMember(subject) helper
│   ├── sign-in/             # SignInAdmin interface, hosted adapter, local emulator (excluded from production build)
│   ├── email/               # EmailSender interface, smtp + hosted adapters, templates
│   └── security/            # token generation and hashing, password hashing for FR-022, client hash
└── tests/
    ├── unit/
    ├── integration/         # endpoint tests against local Postgres + Mailpit
    └── contract/            # sign-in-provider.contract.test.ts (local and hosted)

db/
├── migrations/              # dbmate SQL: roles, schema, tables + policies, functions
├── dev-migrations/          # local_signin schema (local only)
├── cleanup.sql              # expiry and retention job (runs as app_owner)
└── tests/                   # Vitest + pg row-level security isolation tests (Principle I)

e2e/
├── tests/                   # Playwright: AC1.1–AC4.2, edge cases, back button, keyboard path
└── a11y/                    # axe on every route and state in contracts/ui-routes.md

.github/workflows/ci.yml     # setup from scratch → secrets scan → test:db → test:api → test:contract → test:web → test:e2e
```

**Structure Decision**: This is a web application split into `web/` (React SPA), `api/` (account API) and `db/` (SQL migrations and isolation tests), plus a shared `packages/validation` so browser and server apply the same rules for FR-002 and FR-004. `e2e/` holds the browser and accessibility gates. Everything is in one npm workspace, so the README has one setup path.

## Complexity Tracking

| Item | Why needed | Simpler alternative rejected because |
|------|-----------|--------------------------------------|
| Account API alongside a hosted sign-in service | FR-003, FR-012 and FR-022 need server-side rules and the provider's admin credentials | The browser can't hold admin credentials or enforce rate limits |
| Running confirmation in-house instead of using the provider's flow | FR-008, FR-009 and FR-022 behaviour, and accessible pages and emails | The provider's flows can't express "already confirmed", pending passwords or our wording |
| `account_system` / `account_fn` roles for pre-sign-in flows | Sign-up must see whether *any* account holds an email | `SECURITY DEFINER` as the table owner would bypass row-level security, against Principle I |
| Local sign-in emulator | Principle IV: run without credentials | Shared or per-developer hosted tenants need credentials and undocumented setup |
