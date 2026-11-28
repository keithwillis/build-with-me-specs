# Phase 0 Research: Member Accounts

**Feature**: `001-member-accounts` | **Date**: 2026-11-24 | **Plan**: [plan.md](./plan.md)

The user fixed three technology choices: a React front end, a Postgres database with row-level security, and a hosted sign-in service. Every document in this feature refers to the vendors generically as **the database host**, **the sign-in provider** and **the email delivery service**. Specific vendors are chosen at deployment time against the selection criteria below (R-03, R-13, R-14).

Each entry records the decision, why it was chosen, and the alternatives considered.

---

## R-01: Overall architecture

**Decision**: Three parts.

1. **Web app**: a React single-page app that renders every page in this feature.
2. **Account API**: a small server-side TypeScript service. It runs the steps a browser can't be trusted with: sign-up, email confirmation, confirmation resends and the signed-in "who am I" read.
3. **Postgres database** on the database host. It holds the member account record and the confirmation and rate-limit records, and row-level security protects all of them.

The sign-in provider checks passwords and issues and ends sessions. The browser talks to it directly for sign-in and sign-out.

**Rationale**:

- The spec's sign-up rules can't run in the browser. FR-003 needs a duplicate check, FR-022 needs a pending password and FR-012 needs rate limits. They also need the sign-in provider's admin credentials, which must stay server-side.
- Keeping password checks and sessions with the sign-in provider is the point of using a hosted service. The site never sees a stored password hash for normal sign-in.
- A thin account API that works with any Postgres host avoids depending on one host's built-in data API.

**Alternatives considered**:

- *Browser talks straight to the database host's built-in data API using the provider's token*: fewer moving parts, but it ties the design to hosts that offer such an API. It also still needs server-side code for sign-up and FR-022.
- *Backend-for-frontend that proxies every sign-in call and keeps provider tokens server-side*: stronger protection against token theft, but it means building session storage and cookie encryption ourselves. That can come later without changing the contracts in this plan.

---

## R-02: Who owns the email confirmation flow

**Decision**: The site runs the confirmation flow itself, not the sign-in provider. The account API creates the confirmation token, stores only its hash, sends the email through the email delivery service, and marks the account confirmed in both the database and the sign-in provider. The sign-in provider's own confirmation emails are turned off.

**Rationale**: The provider's standard flow can't meet several requirements:

- FR-008 needs a distinct "already confirmed" message.
- FR-009 needs an invalid-link page that offers a way to get a new link.
- FR-012 sets exact resend limits.
- FR-022 replaces the password when a newer sign-up's link is opened.
- FR-020 and Principle III require our own accessible pages and emails.

Owning the flow also keeps confirmation state in our database, where later features (08, 09) read it.

**Alternatives considered**: *Use the provider's built-in confirmation*. That is less code, but FR-022 and FR-008 would need provider-specific workarounds, and the message wording would be out of our control.

---

## R-03: Sign-in provider selection criteria

**Decision**: Whichever sign-in provider is chosen MUST offer all of the following. A provider that misses one is rejected.

| # | Capability | Needed for |
|---|------------|-----------|
| P1 | Email + password sign-in from our own form through an SDK or API, with no redirect to a hosted page required | FR-014, FR-020, Principle III |
| P2 | One indistinguishable error for wrong password and unknown email (we also map every failure to one message ourselves) | FR-015, SC-006 |
| P3 | Configurable per-account failed-attempt throttling, set to 10 failures in 15 minutes, that doesn't reveal whether the email exists | FR-016 |
| P4 | Admin API: create a user with an unverified email, mark an email verified, look a user up by email | FR-001, FR-007 |
| P5 | Admin API: set a user's password from a pre-computed hash (argon2id preferred, bcrypt acceptable) | FR-022 with FR-006 |
| P6 | Admin API: revoke all sessions for a user | FR-022 (see R-08) |
| P7 | Built-in confirmation emails can be turned off | R-02 |
| P8 | Signed access tokens (JWT) verifiable from a published key set, with a stable subject identifier | Principle I, R-05 |
| P9 | Refresh-token idle expiry set to 30 days, and sign-out revokes the refresh token | Spec assumption (30-day session), FR-017 |
| P10 | Treats emails case-insensitively, or accepts our normalised email as given | FR-002 |

**Rationale**: These are the points where a hosted service could quietly break the spec. P5 matters most: FR-022 must hold the newer password until its link is opened, but FR-006 forbids storing it in any reversible form. So the site hashes it, and the provider has to accept that hash.

**Fallback if P5 can't be met**: the confirmation page would have to ask for the newer password again. That changes FR-022's behaviour, so it would need a spec change before implementation. It is not an assumption of this plan.

---

## R-04: Running locally without the hosted sign-in provider (Principle IV)

**Decision**: Every sign-in provider call goes through one interface, `SignInProvider`, defined in [contracts/sign-in-provider.md](./contracts/sign-in-provider.md). There are two adapters:

- **`hosted`**: wraps the chosen sign-in provider's SDK and admin API. Used in staging and production.
- **`local`**: a sign-in emulator shipped in this repository. It stores users in a dev-only `local_signin` schema, hashes passwords with argon2id, signs JWTs with a key generated at setup, and applies the same throttling and error rules. It runs inside the account API only when `SIGNIN_PROVIDER=local`, and the production build excludes it.

The same contract test suite runs against both adapters. CI runs it against `local` on every pull request, and the staging pipeline runs it against `hosted`.

**Rationale**: Principle IV forbids a setup that needs private credentials or production systems. Each contributor would otherwise need their own hosted tenant and keys. The contract suite keeps the emulator honest.

**Alternatives considered**:

- *A shared development tenant*: needs credentials to be shared, which breaks Principle II and Principle IV.
- *Per-developer free tenants*: undocumented setup drift, and the setup would depend on an outside account.
- *A generic OpenID Connect mock server*: it doesn't cover the admin operations (P4–P6) or the throttling.

---

## R-05: How the database knows who is asking (row-level security wiring)

**Decision**:

1. For each member request, the account API verifies the sign-in provider's access token: signature against the provider's published keys, plus issuer, audience and expiry.
2. It then opens a transaction on a connection that logs in as `app_member`, a role with `NOBYPASSRLS` that owns nothing.
3. Inside that transaction it runs `set_config('app.auth_subject', <verified subject>, true)`. The setting lasts only until the transaction ends.
4. Policies compare rows to `app.current_subject()`, which reads that setting and returns NULL when it isn't set. Every policy is written so that NULL matches no row. With no subject, every row is denied.

**Rationale**: This works the same on any Postgres host and meets Principle I. Even if application code forgets a `WHERE` clause, the database still returns only the caller's row. Because the setting is transaction-local, a pooled connection can't carry one member's identity into the next request.

**Alternatives considered**:

- *The database host verifying JWTs itself*: only some hosts offer this.
- *A Postgres role per member*: doesn't scale and makes connection pooling hard.
- *Filtering in application code only*: forbidden by Principle I.

---

## R-06: Pre-sign-in flows and the system role

**Decision**: Some flows have no signed-in member: sign-up, opening a confirmation link, and the account API's half of a resend. These run as `account_system`, a login role that:

- does **not** bypass row-level security (`NOBYPASSRLS`, not a table owner);
- has **no direct table privileges**, only `EXECUTE` on a small set of functions in the `account` schema (`register_signup`, `issue_confirmation`, `consume_confirmation`, `record_resend_request`);
- never returns another account's data to the caller, only result codes;
- writes an `auth_events` audit row on every call.

The functions are `SECURITY DEFINER`, but they are owned by `account_fn`. That role can't log in, doesn't bypass row-level security and doesn't own any table. The tables are owned by the migration role and have `FORCE ROW LEVEL SECURITY` set, so the policies apply even to code running as `account_fn`. The policies that let `account_fn` reach rows are written for that role alone, limited to specific columns and specific operations. It has no `DELETE`, and its only `UPDATE` on `members` sets `email_confirmed_at` from NULL to a time. Details are in [data-model.md](./data-model.md).

**Rationale**: Principle I forbids roles that bypass policies from serving requests. A visitor's sign-up must still check whether *some* account already holds an email (FR-003, FR-022). This design keeps every request subject to policies. It narrows cross-account reach to what the spec requires and makes it auditable. It is recorded in the plan's Constitution Check for reviewer sign-off.

**Alternatives considered**:

- *`SECURITY DEFINER` functions owned by the table owner*: the common pattern, but the table owner bypasses row-level security unless it is forced, which Principle I doesn't allow for request handling.
- *Granting `account_system` table privileges directly*: then any query the account API sends could reach those rows, not only the reviewed functions.
- *Duplicate check only through the sign-in provider's admin lookup*: that leaves the race in SC-005 to the provider and splits the source of truth.

---

## R-07: Email normalisation and duplicate prevention

**Decision**: `normalise(email) = lower(trim(email))`, using Unicode-aware lowercase, applied in the account API before any use and enforced again in the database with a `CHECK (email_normalized = lower(btrim(email_normalized)))`. A `UNIQUE` index on `members.email_normalized` makes a second account for the same email impossible, even when two sign-ups race (SC-005). The normalised form is what the site sends to the sign-in provider and shows in the signed-in view.

**Rationale**: FR-002 asks for case- and space-insensitive matching. A database constraint is the only check that holds under concurrent requests.

**Alternatives considered**:

- *`citext` column*: works, but the extension isn't enabled on every host.
- *Stripping dots or plus-tags*: not asked for, and it would merge real addresses.

**Format check (FR-004)**: one `@`, a non-empty local part, a domain with at least one dot, no spaces, at most 254 characters. Browser and server use the same rule, implemented in the shared `validation` package.

---

## R-08: FR-022, re-sign-up on an unconfirmed account

**Decision**:

1. Sign-up for an email whose account is unconfirmed returns the **same** "already registered, try signing in" response as for a confirmed account (FR-003).
2. If the resend limits allow (FR-012), the account API also hashes the new password with argon2id, issues a new confirmation that carries `pending_password_hash`, and marks every earlier unused confirmation for that account as superseded. Superseding clears their pending hashes.
3. When the new link is opened, the account API, in this order:
   1. sets the password at the sign-in provider from the hash (P5);
   2. revokes the account's sessions at the provider (P6);
   3. marks the account confirmed;
   4. clears the pending hash.
   Steps 1–2 are retried until they succeed before the database commit. If they fail, the link stays usable and the person sees a "try again" message.
4. If the limits block the resend, the response is unchanged and no confirmation is issued. The account stays as it was.
5. Expired confirmations have their pending hash cleared. This happens during each sign-up and resend, and in a scheduled cleanup (`npm run db:cleanup`, run hourly by the deployment's scheduler).

**Rationale**:

- Revoking sessions means whoever signed up first with someone else's address loses access once the real owner confirms.
- The pending password is stored only as a one-way hash (FR-006) and discarded when its link expires or is replaced, as FR-022 requires.
- A resend requested from the notice by whoever is signed in replaces the link, so it also discards the newer password. This matches "discarded if the link … is replaced".

---

## R-09: Confirmation tokens

**Decision**:

- 32 bytes from a cryptographically secure random generator, base64url-encoded (43 characters).
- Only the SHA-256 hash is stored.
- Valid for 24 hours. Issuing a new token for the account supersedes the old ones.
- The email link is `{SITE_URL}/confirm-email#token=<token>`. The token sits in the URL *fragment*, so it never reaches server or CDN logs (FR-021), and the page removes it from the address bar with `history.replaceState`.
- The page confirms with a `POST`, so email security scanners that prefetch links can't use up or trigger a confirmation.

**Outcome order** when a token is presented:

1. **unknown**: the hash doesn't match → `unusable`.
2. **already confirmed**: the account is already confirmed → `already_confirmed`, nothing changes. This holds even if the token is expired or superseded (FR-008, AC2.2).
3. **expired or superseded** → `unusable`, with a pointer to sign in and ask for a new email (FR-009).
4. Otherwise → `confirmed`.

**Rationale**: With 256 bits of randomness the token can't be guessed (FR-010). The hash maps to exactly one account, so a link works only for the account it was sent to.

---

## R-10: Rate limits

**Decision**:

- **Confirmation emails (FR-012)**: at most 1 per 60 seconds and 5 per rolling hour per account. The count comes from `email_confirmations.sent_at` and covers both resends and FR-022 sends. A blocked resend from the notice returns `429` with `retryAfterSeconds`, and the page says how long to wait.
- **Sign-up attempts per client network address**: 20 per hour, using a hashed address stored for 24 hours. This limits use of sign-up to discover which emails are registered, as the spec's assumptions anticipate.
- **Failed sign-ins (FR-016)**: enforced by the sign-in provider (P3) and copied exactly in the local emulator. The browser shows the same generic message whether or not throttling applies.

**Rationale**: Counting rows the site already keeps means no extra infrastructure, such as a separate cache, that local setup would have to run.

---

## R-11: Sessions, sign-out and the back button (FR-017, FR-018, SC-008)

**Decision**:

- The sign-in provider's SDK manages the session. The access token stays in memory only. The refresh token is stored the way the provider's SDK recommends, ideally an `HttpOnly` cookie on the provider's domain.
- Sign-out:
  1. calls the provider's sign-out, which revokes the refresh token;
  2. clears the in-memory query cache and auth state;
  3. replaces the current history entry with `/`.
- The account API sends `Cache-Control: no-store` on every response. The web host sends `Cache-Control: no-store` on `index.html`.
- The app listens for `pageshow` with `event.persisted === true` (pages restored from the back/forward cache) and checks the session again before rendering anything account-specific.
- Account details are only rendered from a fresh `GET /api/me`, never from browser storage.

**Rationale**: A single-page app can show stale signed-in content after Back if the browser restores the page from its back/forward cache. Re-checking on `pageshow`, combined with `no-store`, closes that gap. Playwright tests the scenario in a real browser.

---

## R-12: Front-end stack

**Decision**:

- React 19 with TypeScript 5.9, built with Vite 7, routed with React Router 7 in data/SPA mode.
- Forms are plain controlled components with the shared `validation` package. No form library: there are only two forms, and labelled fields with linked errors are simplest to get right by hand.
- Server state uses TanStack Query 5, so the sign-out cache clear is a single call.
- Styling uses CSS Modules with design tokens that are checked for WCAG 2.2 AA contrast.

**Accessibility patterns (FR-020, Principle III)**:

- Every input has a visible `<label>`.
- A field's error is linked with `aria-describedby` and the field gets `aria-invalid="true"`.
- When a submit fails, an error summary at the top of the form receives focus and links to each field.
- Status messages ("check your email", "confirmed") go in an `aria-live="polite"` region, and focus moves to the page heading.
- The confirmation notice is a landmark `region` with a heading and a real `<button>`.
- Focus is always visible, and all targets are at least 24×24 px (WCAG 2.2 target size).

**Alternatives considered**: Next.js or another server-rendering framework. It would bring a server runtime, and this feature doesn't need server rendering. The account API is already the server part.

---

## R-13: Database host selection criteria

**Decision**: The database host MUST provide:

- Postgres 17 or later. Local and CI use the same major version.
- Ability to create roles with `NOBYPASSRLS` and to `FORCE ROW LEVEL SECURITY`.
- TLS connections.
- Separate credentials for the migration role and the runtime roles.
- Automated backups.
- Transaction-mode connection pooling that keeps `set_config(..., true)` scoped to the transaction.

No host-specific extensions are used.

**Rationale**: The design (R-05, R-06) depends only on standard Postgres features, so any host meeting this list works.

---

## R-14: Email delivery

**Decision**:

- The email delivery service is behind an `EmailSender` interface with two adapters:
  - **`smtp`**: local development, pointed at Mailpit in Docker Compose so emails can be seen at `http://localhost:8025`;
  - **`hosted`**: the chosen email delivery service's API.
- Emails are sent from the account API within the request, with up to 3 retries using exponential backoff.
- Every send records a delivery ID, used to measure SC-002 from the service's delivery events.
- Templates are plain text plus simple, accessible HTML: real link text, a `lang` attribute, no image-only content.
- Emails never contain the password (FR-006, FR-021).

**Selection criteria**: an API with delivery-status events or webhooks, and support for SPF, DKIM and DMARC on the site's sending domain.

**Rationale**: Sending within the request keeps the system simple and gets well inside the 2-minute target (SC-002). If volume grows, an outbox table can be added behind the same interface.

---

## R-15: Testing strategy

**Decision**:

| Layer | Tool | Covers |
|-------|------|--------|
| Shared validation and unit | Vitest | Email normalisation, format rules, password length, message mapping |
| Web components | Vitest + Testing Library + `vitest-axe` | Field labelling, error linking, focus management |
| Account API | Vitest + Fastify `inject` against a real local Postgres | Every endpoint in [contracts/account-api.yaml](./contracts/account-api.yaml), FR-022 sequence, rate limits |
| Database isolation (Principle I) | Vitest with `pg`, connecting as `app_member` and `account_system` | Member A can't read, insert, update or delete member B's rows, with no subject set, and through raw SQL without filters; `account_system` can't read tables directly |
| Sign-in provider contract | Vitest suite in `api/tests/contract/` | Same suite against `local` (CI) and `hosted` (staging) |
| End to end + accessibility | Playwright + `@axe-core/playwright` | Every AC1.1–AC4.2 plus edge cases; axe on every route and state; back button after sign-out; keyboard-only path |
| Secrets (Principle II) | gitleaks in CI and as a pre-commit hook | Blocks merge on any finding |

**Rationale**: These are the gates the constitution requires, using one test runner (Vitest) for everything except the browser.

---

## R-16: Migrations and repository tooling

**Decision**:

- Plain SQL migrations, managed with `dbmate`. It is a single binary: in local setup and CI it runs from the Docker Compose `migrate` service, so contributors don't install it themselves.
- Dev-only migrations for the `local_signin` schema live in a separate directory (`db/dev-migrations/`), which production never runs.
- The repository is an npm workspaces monorepo: `web`, `api`, `packages/validation`, `db`, `e2e`.
- Node 24 LTS, pinned in `.nvmrc` and `engines`.

**Rationale**: Plain SQL keeps every row-level security policy readable in the same migration as its table (Principle I). Running the tools in Docker avoids undocumented local installs (Principle IV).
