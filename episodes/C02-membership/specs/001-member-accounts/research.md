# Phase 0 Research: Member Accounts

**Feature**: `001-member-accounts` | **Date**: 2026-11-24, revised 2026-11-28 (twice) | **Plan**: [plan.md](./plan.md)

The user fixed three technology choices: a React front end, a Postgres database with row-level security, and a hosted sign-in service. Every document in this feature refers to the vendors generically as **the database host**, **the sign-in provider** and **the email delivery service**. The vendors are named only in tasks.md.

**Revisions 2026-11-28**:

- **First revision**: the chosen sign-in provider is used as it comes on its free plan. It comes from the same vendor as the database host and keeps its accounts in its own schema inside the site's Postgres database. It ships a local stack (its CLI) that runs the same sign-in service, Postgres and a mail catcher in Docker.
- **Second revision**: the spec owner's decisions.
  - A **backend for frontend** holds every session's credentials, and the browser gets only a session cookie.
  - Sign-out ends every session on every device.
  - Sessions end after 7 days idle or 30 days at most.
  - A nightly export from CI replaces the backups the free plan lacks.
  - Email goes through the chosen email delivery service as custom SMTP.
  - The free-plan settings were checked against the provider's docs and on its local stack (R-03).

  R-01–R-04, R-06, R-08–R-11 and R-13–R-16 are rewritten for these, and R-17 and R-18 are new. R-05, R-07 and R-12 keep their decisions.

Each entry records the decision, why it was chosen, and the alternatives considered.

---

## R-01: Overall architecture

**Decision**: Three parts.

1. **Web app**: a React single-page app that renders every page in this feature. It talks only to the backend, on the same origin. It never calls the sign-in provider and never holds its credentials.
2. **Backend for frontend (the backend)**: a TypeScript service that grew out of the account API. It runs every sign-in step on the visitor's behalf: sign-up, sign-in, sign-out, confirmation, resend, password reset, setting a password and `GET /api/me`. It calls the sign-in provider with only the public publishable key. It keeps each session's provider credentials encrypted in the database (R-17), and gives the browser one `__Host-` session cookie. It enforces the per-address limits (R-10) and the session limits (R-11). It holds no admin credential for the provider.
3. **Postgres database** on the database host. It holds the provider's own schema (managed by the provider) and the site's `account` schema. Row-level security protects the site's tables. Triggers keep the site's tables in step with the provider's account store (R-06).

The pages and the backend are served from one origin: Vite proxies `/api` locally, and one host serves both hosted.

**Rationale**:

- The spec owner requires that the browser never holds the sign-in credentials (spec FR-028), so a server has to hold them.
- The provider's free plan has no idle or absolute session timeouts. The backend owns the sessions, so it can enforce 7 days and 30 days itself (spec FR-027).
- The provider's per-address limits would see only the backend's address. The backend sees the real visitor address, so it enforces the limits itself (R-10).

**Alternatives considered**:

- *Browser talks to the provider directly* (the first revision): the browser would hold the tokens, which the spec owner rejected.
- *Pass the visitor's address to the provider*: the provider honours `Sb-Forwarded-For` only on requests made with its **secret key**, and only after enabling "IP address forwarding". That would put an admin credential on the backend, so it is rejected.
- *Keep tokens in an encrypted cookie instead of a server-side store*: the spec owner asked for the tokens to stay on the server, and a server-side store is also what lets sign-out end every device at once.

---

## R-02: Who owns the email confirmation flow

**Decision**: The sign-in provider owns the link, with "confirm email" switched on. It creates the link, stores and checks the secret, sends the email through custom SMTP (R-14), and refuses password sign-in until the email is confirmed.

The confirmation page reads `token_hash` from the URL fragment and posts it to the backend. The backend calls the provider's verify, and the `disable_signup_password` trigger empties the sign-up password in the same transaction (R-06). The backend then signs that verify session out at the provider, asks the provider for a password reset email, and creates no backend session (spec FR-007).

**Rationale**: This is the provider's free-plan behaviour with the spec owner's squatting rule on top. The template is editable on the free plan, so the link keeps the secret in the fragment (R-09).

**Consequences accepted in the spec**:

- an unconfirmed account can't sign in (FR-011);
- a used link looks the same as an invalid one (FR-008);
- links last 1 hour (FR-009);
- every new member gets two emails, the confirmation and then the reset.

---

## R-03: Free-plan capabilities, and the check of 2026-11-28

**Decision**: The design relies only on these free-plan capabilities.

| # | Capability (free plan) | Used for |
|---|------------------------|----------|
| F1 | Email and password sign-up and sign-in through the provider's auth REST API, called by the backend with the publishable key | FR-001, FR-014 |
| F2 | "Confirm email" on: confirmation email from an editable template, password sign-in refused until confirmed, a resend call | FR-005, FR-007, FR-011, FR-012 |
| F3 | Minimum password length setting (8), no character-type rules | FR-004 |
| F4 | Per-address rate limits that can be changed (raised to ceilings for the whole site, R-10), and one email per address per 60 seconds | FR-012, FR-016, FR-026 |
| F5 | Custom SMTP, so emails go through the email delivery service | R-14 |
| F6 | Access-token lifetime setting (900 seconds) and asymmetric signing keys published as a key set | FR-027, FR-031 |
| F7 | Refresh-token rotation | FR-027 |
| F8 | Sign-out scopes `global`, `local` and `others`, called with the user's access token | FR-017, FR-036 |
| F9 | A local stack (CLI) running the same sign-in service, Postgres and a mail catcher, configured from a committed `config.toml` | Principle IV, FR-035 |
| F10 | Triggers on the provider's user table, created by the database owner role | FR-007, FR-024 |

**Not available on the free plan**, per the provider's pricing page:

- the password verification hook;
- leaked-password protection;
- session time-box and inactivity timeouts;
- automatic backups and point-in-time recovery.

The built-in email service delivers only to the project team, at 2 an hour.

**Check results, 2026-11-28.** Each setting was checked against the provider's docs, and on a throwaway local stack (CLI v2.98.1) set up as plan.md "Provider settings" describes.

| Setting or behaviour | Docs | Local stack | Result |
|----------------------|------|-------------|--------|
| "Confirm email" on | `auth.email.enable_confirmations` | Settings report confirmations on; sign-up returns no session | ✓ |
| Minimum password length 8 | Setting exists; no key on the config docs page | `auth.minimum_password_length = 8` exists; a 7-character password gets `422 weak_password` | ✓ |
| Passwords over 72 characters | Not stated | 73 characters gets `400 validation_failed` ("cannot be longer than 72 characters") | ✓ refused (characters, not bytes; the backend checks bytes) |
| Access token 900 s, asymmetric key | `auth.jwt_expiry`, max one week; JWKS at `/auth/v1/.well-known/jwks.json` | `exp − iat = 900`, `alg` ES256; the key set has one EC P-256 key. the CLI's signing-key generator needs an existing keys file (`[]`) | ✓ |
| Refresh-token rotation and reuse | `enable_refresh_token_rotation`, `refresh_token_reuse_interval = 10`; docs say reuse revokes the session | Reusing an older token gets `400 refresh_token_already_used`, but the newest token **still works**. Reusing the immediate parent after 11 s returned `200` | ✗ The session isn't revoked on reuse. Spec FR-027 no longer relies on it |
| One email per address per 60 s | `auth.email.max_frequency` (docs default "1m"; the generated config has "1s") | Set to "1m": a resend or repeat sign-up within 60 s gets `429 over_email_send_rate_limit` | ✓ (the backend maps a sign-up 429 to the FR-003 response) |
| Link lifetime 1 hour | `auth.email.otp_expiry = 3600`, maximum not stated | Default kept; expiry not timed | Hosted check |
| Templates (confirmation, recovery) with `token_hash` in the fragment | `auth.email.template.<type>.subject/content_path`, `{{ .TokenHash }}`, `{{ .SiteURL }}` | Both arrive with the set subject and the fragment link; a plain-text part is also present | ✓ |
| Sign-up for a registered email | Not stated | Unconfirmed: `200`, new link sent after 60 s, password unchanged. Confirmed: `422 user_already_exists` | ✓ for unconfirmed; the backend maps the confirmed case to the FR-003 response |
| Unconfirmed sign-in | Not stated | Correct password: `400 email_not_confirmed`. Wrong password: `400 invalid_credentials`, the same as an unknown email | ✓ |
| A newer link replaces older ones; a used link is refused | Not stated | Both get `403 otp_expired` | ✓ |
| Verify signs in | Not stated | `200` with a session (`amr` `otp`) | ✓ (the backend signs that session out, R-02) |
| Trigger on the provider's user table; empty hash refuses sign-in | Not stated | `postgres` can create the `BEFORE UPDATE` trigger. After confirming, the hash is empty and both the sign-up and the repeat passwords get `invalid_credentials` | ✓ |
| Recovery link, then set password | Template and `type=recovery` | Recovery verify gives a session; `PUT /user` sets the password; the new password signs in | ✓ |
| Sign-out `others` and `global` | Documented | `others`: other sessions refused, the current one works. `global`: refreshes on every device refused; the old access token gets `403` from the provider | ✓ |
| Deleting the user's provider sessions | Not stated | `DELETE` on the session table as `postgres` makes its refresh tokens fail | ✓ |
| Data API excludes `account` | `api.schemas` | A request for an unlisted `account` schema gets `406 PGRST106` | ✓ |
| Per-address limits (sign-up 30 per 5 min, token 150 per 5 min) | Documented and customizable; plan restriction not stated | 35 sign-ups and 40 failed sign-ins from one address were **not** refused | Not enforced locally. Hosted check |
| Site-wide email limit with custom SMTP | `auth.rate_limit.email_sent`, needs SMTP | Not testable with the local mail catcher | Hosted check |
| Rate-limit changes, custom SMTP, templates and signing keys allowed on the free plan | Custom SMTP "Included" on Free; the rest not stated | n/a | Hosted check |

The CLI version that was checked names the mail catcher section `[inbucket]` (later versions call it `[local_smtp]`).

**Pre-launch hosted check**: every row marked "Hosted check" above, plus every row of plan.md "Provider settings", is confirmed on the hosted project before launch (tasks.md). If one fails, it goes back to the spec owner.

---

## R-04: Running locally (Principle IV)

**Decision**: Local runs and CI use the sign-in provider's local stack, started with its CLI (an npm dev dependency, run through `npx`). It runs Auth, Postgres 17 (`db.major_version`), the Data API, Studio and the mail catcher, all in Docker. The committed `config.toml` holds every setting the spec depends on, and both email templates live in the repository. The backend runs locally on port 8787, with Vite proxying `/api` to it from port 5173, so the cookie is same-origin. dbmate applies the site's migrations to the local stack's Postgres.

**Rationale**: The same software runs locally and hosted, so FR-035 needs a settings comparison, not a second adapter. No hosted account or credential is needed locally.

**Alternatives considered**:

- *An in-repository emulator*: it would have to copy the provider's behaviour exactly.
- *A shared hosted development project*: needs shared credentials, which breaks Principles II and IV.

---

## R-05: How the database knows who is asking (row-level security wiring)

**Decision**:

1. For each member request, the backend verifies the session's access token: signature against the provider's published keys, plus issuer, audience and expiry.
2. It then opens a transaction on a connection that logs in as `app_member`, a role with `NOBYPASSRLS` that owns nothing.
3. Inside that transaction it runs `set_config('app.auth_subject', <verified subject>, true)`. The setting lasts only until the transaction ends. For session rows it also sets `app.session_hash` (R-17).
4. Policies compare rows to `app.current_subject()`, which reads that setting and returns NULL when it isn't set. Every policy is written so that NULL matches no row. With no subject, every row is denied.

**Rationale**: This works the same on any Postgres host and meets Principle I. Even if application code forgets a `WHERE` clause, the database still returns only the caller's row. Because the setting is transaction-local, a pooled connection can't carry one member's identity into the next request.

**Alternatives considered**:

- *The database host verifying JWTs itself*: only some hosts offer this.
- *A Postgres role per member*: doesn't scale and makes connection pooling hard.
- *Filtering in application code only*: forbidden by Principle I.

---

## R-06: Triggers on the provider's user table (the audited path)

**Decision**: Three triggers on the provider's user table, with functions owned by `account_fn`, which can't log in, doesn't bypass row-level security and doesn't own any table:

- **`sync_member_created`**, after insert: adds an unconfirmed `account.members` row with the normalised email and the user ID as `auth_subject`.
- **`disable_signup_password`**, before update of the email confirmation time, when it goes from NULL to a time: empties the row's stored password hash, so the sign-up password stops working in the same transaction (spec FR-007). Checked on the local stack (R-03).
- **`sync_member_confirmed`**, after the same update: sets `email_confirmed_at` on the matching unconfirmed row.

No role has `EXECUTE` on the functions. They are `SECURITY DEFINER` with forced row-level security and column-limited `TO account_fn` policies. Each run writes an `auth_events` row. The triggers are created by the database host's owner role (`postgres`), the only role that can attach triggers to the provider's schema.

**Rationale**: The provider runs the cross-account steps (duplicate check, confirmation, resend) itself. The site's own cross-account writes are this sync and the one password-hash write. Triggers can't be called with chosen inputs.

**Alternatives considered**:

- *The backend calls the provider's admin API to change the password*: needs the secret key.
- *A provider "before user created" hook*: runs before the user exists.

---

## R-07: Email normalisation and duplicate prevention

**Decision**: `normalise(email) = lower(trim(email))`, using Unicode-aware lowercase. The web app and the backend apply it before calling the sign-in provider (sign-up, sign-in, resend, reset). The sync trigger applies `lower(btrim(...))` again when it writes `members.email_normalized`, which a `CHECK` enforces. Two unique indexes make a second account for the same email impossible, even when two sign-ups race (SC-005): the provider's own unique email index, and one on `members.email_normalized`. The normalised form is what the site sends to the sign-in provider and shows in the signed-in view.

**Rationale**: FR-002 asks for case- and space-insensitive matching. A database constraint is the only check that holds under concurrent requests.

**Alternatives considered**:

- *`citext` column*: works, but the extension isn't enabled on every host.
- *Stripping dots or plus-tags*: not asked for, and it would merge real addresses.

**Format and password checks (FR-004)**: one `@`, a non-empty local part, a domain with at least one dot, no spaces, at most 254 characters. Passwords must be 8 characters to 72 bytes. The shared `validation` package runs these checks in the web app's forms and again in the backend for every request.

---

## R-08: Repeat sign-up for an existing email

**Decision**: The backend calls the provider's sign-up exactly as for a new email, and always answers with the FR-003 response. Several provider results map to that same response:

- `200`, which covers a new email and an unconfirmed repeat (the provider re-sends the link);
- `422 user_already_exists`, for a confirmed email;
- `429 over_email_send_rate_limit`, for a repeat within 60 seconds.

The backend's own per-address limit gives the only visible 429.

**Rationale**: It hides registration (FR-003). The checks in R-03 confirmed each result.

---

## R-09: Confirmation and password reset links

**Decision**:

- The provider generates the secrets, stores and checks them, and expires them after 1 hour (`otp_expiry`, default).
- The templates build `{SITE_URL}/confirm-email#token_hash=…&type=signup` and `{SITE_URL}/set-password#token_hash=…&type=recovery`. The secret sits in the URL fragment, so it never reaches any server log (FR-021, FR-032).
- The page reads the secret, removes it with `history.replaceState`, and posts it to the backend in a JSON body. The backend calls the provider's verify. The `POST` stops email scanners that prefetch links from using it up.

**Rationale**: The provider's defaults meet FR-010. The fragment and the `POST` keep the secret out of logs.

---

## R-10: Rate limits

**Decision**: The backend enforces the per-address limits on the real visitor address, taken from the hosting platform's trusted forwarded-for header, and never from a header the client can set. It counts them in `account.rate_events`, using HMAC-SHA-256 of the address keyed with `RATE_LIMIT_SECRET`, kept for 1 hour.

- **Sign-in (FR-016)**: 150 attempts per 5 minutes per address. A refusal maps to `signin.invalid`.
- **Sign-up, resend and reset requests (FR-026)**: 30 per 5 minutes per address, shared. A refusal maps to `rate.signup`, `resend.wait` or `reset.wait`.

The provider's own limits, set identically in `config.toml` and hosted (FR-035):

- **Per-address limits as site-wide ceilings**: the provider sees only the backend's address, so these are set high enough for the whole site's peak, as plan choices. `sign_in_sign_ups = 600` and `token_verifications = 600` per 5 minutes. `token_refresh = 1800` per 5 minutes covers password sign-in and refreshes, which is roughly 5,000 active sessions refreshing every 15 minutes.
- **Per email address**: `max_frequency = "1m"`.
- **Site-wide email**: `email_sent = 30` per hour (the default with custom SMTP). The email delivery service's free plan also caps mail at 100 a day and 3,000 a month (R-14).

**Rationale**: The provider can't tell visitors apart behind the backend without its secret key (R-01). If the ceilings were left at the defaults, about 150 token requests in 5 minutes across the whole site would lock everyone out.

---

## R-11: Sessions, sign-out and the back button (FR-017, FR-018, FR-027, FR-028, SC-008)

**Decision**:

- **Sign-in**: the backend runs the password grant, verifies the access token, and stores the access and refresh tokens encrypted in `account.web_sessions` (R-17). It sets `__Host-session=<random 32 bytes, base64url>` with `HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=2592000`. Nothing about the session is put in browser storage.
- **Each request**: the backend looks the session up by the SHA-256 of the cookie value. Expired rows are invisible, because the policy only shows rows used in the last 7 days and started in the last 30 days. If the access token is close to expiry, the backend refreshes it and stores the rotated pair. It updates `last_seen_at` at most once a minute.
- **Sign-out**: the backend calls the provider's logout with `scope=global` using the session's access token, refreshing it first if needed. It deletes every `web_sessions` row for the member, clears the cookie, and returns `204`. If the provider can't be reached, the rows are still deleted (spec FR-017).
- **Expiry**: `npm run db:cleanup` ends expired sessions at the provider (refresh, then `logout?scope=local`) and deletes them.
- **Cross-tab**: after sign-out the page posts on a `BroadcastChannel('session')`. Other tabs drop their account data and re-check `GET /api/me` within 2 seconds. Other devices get 401 on their next request.
- **Caching and the back button**: the backend sends `Cache-Control: no-store` on every response, and so does the web host on `index.html`. The app re-checks the session on `pageshow` with `event.persisted`. Account details are only rendered from a fresh `GET /api/me`.
- **Cross-site request forgery (FR-030)**: the cookie is `SameSite=Strict`. Every state-changing request must carry `Origin: SITE_URL` and `Content-Type: application/json`. No CORS headers are ever sent.

**Rationale**: The spec owner's decisions (Clarifications 2026-11-28). Server-held tokens make every-device sign-out and the 7-day and 30-day limits enforceable by the site's own database, not by the provider's paid-plan timeouts.

**Alternatives considered**: *The provider's time-box and inactivity settings*: these are on its paid plan. The site stays on the free plan, and they can be switched on as a second layer after an upgrade.

---

## R-12: Front-end stack

**Decision**:

- React 19 with TypeScript 5.9, built with Vite 7, routed with React Router 7 in data/SPA mode.
- Forms are plain controlled components with the shared `validation` package. No form library: the forms are few and small, and labelled fields with linked errors are simplest to get right by hand.
- Server state uses TanStack Query 5, so the sign-out cache clear is a single call.
- Styling uses CSS Modules with design tokens that are checked for WCAG 2.2 AA contrast.

**Accessibility patterns (FR-020, Principle III)**:

- Every input has a visible `<label>`.
- A field's error is linked with `aria-describedby` and the field gets `aria-invalid="true"`.
- When a submit fails, an error summary at the top of the form receives focus and links to each field.
- Status messages ("check your email", "confirmed") go in an `aria-live="polite"` region, and focus moves to the page heading.
- Focus is always visible, and all targets are at least 24×24 px (WCAG 2.2 target size).

**Alternatives considered**: Next.js or another server-rendering framework. It would bring a server runtime, and this feature doesn't need server rendering. The backend is already the server part.

---

## R-13: Database host

**Decision**: The database host is the same vendor as the sign-in provider, and its Postgres holds both the provider's schema and the site's `account` schema. It MUST provide:

- Postgres 17 or later. The local stack uses the same major version.
- Ability to create roles with `NOBYPASSRLS` and to `FORCE ROW LEVEL SECURITY`.
- Ability to create triggers on the provider's user table (R-06).
- TLS connections.
- Separate credentials for the migration role, the runtime role and the backup export.
- Transaction-mode connection pooling that keeps `set_config(..., true)` scoped to the transaction.
- A way to keep the site's schemas out of its generated data API, and to revoke its built-in roles' access to them (FR-033).

Automated backups are no longer a host requirement. The free plan has none, so the site makes its own (R-18).

**Rationale**: The design depends only on standard Postgres features plus the provider's schema being in the same database.

---

## R-14: Email delivery

**Decision**:

- The sign-in provider sends every email in this feature through custom SMTP. Locally that is the local stack's mail catcher. Hosted, it is the email delivery service's SMTP endpoint: implicit TLS on port 465, username and password per its docs, with the password being an API key stored only in the provider's SMTP settings (FR-034).
- Both templates are committed next to `config.toml` and applied to the hosted project from the same files. They are accessible HTML with no images, and the provider also adds a plain-text part (R-03).
- SC-002 is measured from Mailpit arrival times locally, and in staging from the email delivery service's `email.delivered` webhook events (one endpoint is allowed on its free plan).
- **Capacity**: the email delivery service's free plan allows 100 emails a day, 3,000 a month and 3 domains. Each new member uses 2 emails (confirmation and reset), so about 50 sign-ups a day. When this binds, the paid plan is the upgrade path.

**Selection criteria (met)**: SMTP sending, delivery events, and SPF, DKIM and DMARC on the sending domain.

**Rationale**: The provider's built-in mail delivers only to project team addresses, at 2 an hour. Custom SMTP is included on its free plan.

---

## R-15: Testing strategy

**Decision**:

| Layer | Tool | Covers |
|-------|------|--------|
| Shared validation and unit | Vitest | Email normalisation, format rules, password length, message mapping, cookie and token encryption helpers |
| Web components | Vitest + Testing Library + `vitest-axe` | Field labelling, error linking, focus management |
| Backend | Vitest + Fastify `inject` against the local stack | Every endpoint in [contracts/account-api.yaml](./contracts/account-api.yaml), cookie attributes, forgery checks, per-address limits, session limits with a controlled clock, every-device sign-out, failing closed, log redaction |
| Database isolation (Principle I) | Vitest with `pg`, connecting as `app_member` and as the host's built-in roles | Member A can't read, insert, update or delete member B's rows, with no subject set, and through raw SQL without filters; a session row is readable only with its own hash and within its limits; the triggers' limits; the built-in roles have no access |
| Sign-in provider contract | Vitest suite in `api/tests/contract/` | The behaviours in R-03 and the settings in R-10 and R-11, run against the local stack (CI) and the hosted project (staging), plus a settings comparison (FR-035) |
| End to end + accessibility | Playwright + `@axe-core/playwright` | Every AC plus edge cases; axe on every route and state; back button after sign-out; keyboard-only path; no tokens in browser storage |
| Backup (FR-037) | CI job + restore rehearsal | Nightly export succeeds and is encrypted off-site; restore into a throwaway stack brings back the account count and the canary account signs in |
| Secrets (Principle II) | gitleaks in CI and as a pre-commit hook | Blocks merge on any finding |

**Rationale**: These are the gates the constitution requires, using one test runner (Vitest) for everything except the browser.

---

## R-16: Migrations and repository tooling

**Decision**:

- Plain SQL migrations for the site's schemas, managed with `dbmate`, run from a Docker Compose `migrate` service against the local stack's Postgres, and against the hosted database in deployment. The sign-in provider's own schema is managed by the provider and never migrated by us.
- The local stack's `config.toml` and email templates are committed. A setting changed there must be changed the same way hosted (FR-035, checked by the contract suite).
- The repository is an npm workspaces monorepo: `web`, `api`, `packages/validation`, `db`, `e2e`.
- Node 24 LTS, pinned in `.nvmrc` and `engines`.

**Rationale**: Plain SQL keeps every row-level security policy readable in the same migration as its table (Principle I). Running the tools in Docker or through `npx` avoids undocumented local installs (Principle IV).

---

## R-17: The backend's session store

**Decision**: Table `account.web_sessions` (data-model.md), one row per signed-in browser.

- The cookie value is 32 random bytes, and only its SHA-256 is stored.
- The provider's access and refresh tokens are stored encrypted with AES-256-GCM, under `SESSION_ENCRYPTION_KEY`, with a key ID for rotation.
- Row-level security lets `app_member` see a row only when two things hold:
  - `session_hash = app.current_session_hash()`;
  - `last_seen_at > now() − 7 days AND created_at > now() − 30 days`.
- `app_member` may delete every row of its own verified subject (sign-out on every device), and may insert only a row whose subject and hash match the transaction's settings.

**Rationale**: Holding the cookie is the capability, so the database lets each request reach only its own row, and expired rows can't be read even if application code is wrong (Principle I, spec FR-019, FR-027). Postgres is already part of the stack, so no extra session store is needed for local setup.

**Alternatives considered**:

- *An in-memory store*: it is lost on restart and not shared across instances.
- *Redis*: another service for local setup and hosting.

---

## R-18: Backups on the free plan (FR-037)

**Decision**:

- **Schedule and command**: a scheduled CI workflow runs nightly. It connects with `BACKUP_DATABASE_URL`, the database owner role over a direct TLS connection, and runs `pg_dump` with Postgres 17 client tools on the provider's auth schema and the site's `account` and `app` schemas. It also runs the provider CLI's `db dump --role-only` for roles. The provider CLI's `db dump` skips the auth schema by default, so it isn't used for data.
- **Encryption**: the dump is streamed through `age`, encrypting to a committed public key. The private key is held offline by the owner, never in CI.
- **Storage**: the encrypted file is uploaded to off-site object storage at a different vendor from the database host, under a write-only credential, with a 30-day lifecycle rule. No CI artifact is kept.
- **Audit**: one `backup_run` audit row per run.
- **Failure**: the workflow fails, and GitHub notifies the owner.
- **Restore rehearsal**: before launch, a manual CI workflow starts a throwaway local stack inside the CI runner, restores the latest export with the private key supplied for that run only, and checks two things: the account count matches the count recorded at export, and the synthetic canary account signs in. The runner is then deleted. A restore is never done on a developer machine.

**Rationale**: The provider's docs recommend regular exports for free-plan projects. A nightly job may also count as activity, which free projects need, because they pause after a week without any.

**Alternatives considered**: *Upgrade to the paid plan for its daily backups*: the spec owner chose to stay on the free plan for now.
