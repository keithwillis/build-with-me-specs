---

description: "Task list for feature 001-member-accounts"
---

# Tasks: Member Accounts

**Input**: Design documents from `/specs/001-member-accounts/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (account-api.yaml, sign-in-provider.md, ui-routes.md), quickstart.md

**Tests**: Requested. Every acceptance scenario in spec.md has its own test task, placed before the code it tests. Every route and state in [contracts/ui-routes.md](./contracts/ui-routes.md) also has a test at a 360 px-wide viewport (Constitution Principle V, FR-023, SC-009). Write each test first and confirm it fails before starting the implementation task that follows it.

**Revision 2026-11-28 (third)**: rewritten and renumbered for the spec owner's confirmation and changes (spec Clarifications, "spec owner confirmation and changes"). Those changes are: a backend for frontend that holds every token, sign-out on every device, 7-day and 30-day session limits, the nightly backup export, and Resend as SMTP. The free-plan check of 2026-11-28 is recorded in research.md R-03. No task in any earlier list had been started.

Earlier lists had a task "T126", the spec owner's decision on the FR-022 risk. It isn't in this list: it was done by the spec owner's confirmation on 2026-11-28, recorded in spec.md Clarifications.

**Vendors (this file only)**:

- **Database host**: Supabase (Postgres).
- **Sign-in provider**: Supabase Auth on the Free plan, with no Auth Hooks and no secret key used by the site.
- **Email delivery service**: Resend, connected as Supabase Auth's custom SMTP: host `smtp.resend.com`, port 465 (implicit TLS), username `resend`, password a Resend API key. The free plan allows 100 emails a day and 3,000 a month, and one webhook endpoint (used for `email.delivered`).
- **CI**: GitHub Actions.
- **Off-site backup storage**: still to be chosen. It must be a different vendor from Supabase.

spec.md, plan.md, research.md, data-model.md, quickstart.md and the contracts keep the generic names on purpose.

Local runs and CI use the **Supabase CLI local stack** (`npx supabase start`). The 2026-11-28 check used CLI v2.98.1, which names the mail section `[inbucket]`. These Supabase names stand behind the generic ones:

- the local stack's config directory is `supabase/` (`supabase/config.toml`, `supabase/templates/`, `supabase/signing_keys.json`);
- the provider's user table is `auth.users` (`id`, `email`, `email_confirmed_at`, `encrypted_password`), and its session tables are `auth.sessions` and `auth.refresh_tokens`;
- the host's built-in roles are `anon`, `authenticated`, `service_role`, `supabase_auth_admin` and `postgres`;
- the auth REST API is under `{SIGNIN_URL}/auth/v1`;
- local ports: API 54321, Postgres 54322, Studio 54323, Mailpit 54324.

**Organization**: Tasks are grouped by user story so each story can be built and tested on its own.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an unfinished task)
- **[Story]**: The user story the task belongs to (US1, US2, US3)
- Every task names its file path

## Acceptance scenario → test task map

| Scenario | Test task | Scenario | Test task |
|----------|-----------|----------|-----------|
| US1 #1 (AC1.1) | T069 | US2 #4 (AC4.1) | T089 |
| US1 #2 (AC1.2) | T070 | US2 #5 (AC4.2) | T090 |
| US1 #3 (AC1.3) | T071 | US3 #1 (AC2.1) | T115 |
| US1 #4 (AC1.4) | T072 | US3 #2 (AC2.2) | T116 |
| US1 #5 (AC1.5) | T073 | US3 #3 (AC2.3) | T117 |
| US1 #6 (AC1.6) | withdrawn | US3 #4 (AC2.4) | T118 |
| US2 #1 (AC3.1) | T086 | US3 #5 (AC2.5) | T119 |
| US2 #2 (AC3.2) | T087 | US3 #6 (AC2.6) | T120 |
| US2 #3 (AC3.3) | T088 | | |

## 360 px route and state → test task map

| Route | States | Test task |
|-------|--------|-----------|
| `/` | signed out | T065 |
| `/` | signed in | T103 |
| `/sign-up` | empty form, field errors, error summary, submitting, check your email, rate limited, provider unavailable | T078 |
| `/sign-up` | already signed in | T104 |
| `/sign-in` | empty form, field errors, invalid credentials, email not confirmed, provider unavailable, submitting, already signed in | T102 |
| `/resend-confirmation` | empty form, field errors, submitting, sent, wait, provider unavailable | T132 |
| `/confirm-email` | checking, confirmed, link can't be used, provider unavailable | T131 |
| `/reset-password`, `/set-password` | every state in ui-routes.md | T133 |
| `/account` | signed-in view | T105 |
| All of the above | coverage guard against ui-routes.md | T136 |

## Security requirement → test task → implementation task map

| Requirement | Test task (write first) | Implementation task |
|-------------|-------------------------|---------------------|
| Undocumented provider behaviours (contract cases 1–11, all passed locally 2026-11-28) | T016 | none (provider behaviour; a different result goes back to the spec) |
| FR-003, FR-012, FR-027, SC-013 (provider settings and `SignInService`) | T038 (cases 12–19) | T004, T040 |
| FR-035 local and hosted settings match; free-plan settings confirmed before launch | T038 (case 20), T039 | T004, T042, T145, T146 |
| FR-016, FR-026 per-visitor limits | T048 | T050 |
| FR-017 sign-out on every device, including when the provider is down | T081, T091 | T096 |
| FR-018 other tabs, SC-008 every route | T092, T093 | T098, T100 |
| FR-019, SC-010 isolation matrix | T023, T025, T026 | T030, T031, T032, T033 |
| FR-021, SC-014 logs and browser storage | T049, T138, T061 | T050 |
| FR-024 triggers and cleanup | T027, T029 | T034, T036 |
| FR-007, FR-012, FR-029, FR-036, SC-015 squatting prevented | T016 (case 9), T028, T038 (cases 17, 18), T121, T120 | T035, T123, T125 |
| FR-027, SC-016 session limits (7 days idle, 30 days) | T026, T047, T029 | T032, T050, T036 |
| FR-028 cookie only, nothing in the browser | T044, T047, T061 | T050, T062 |
| FR-030 cross-site and cross-origin requests refused | T046 | T050 |
| FR-031 fail closed | T038 (case 15), T047 | T041, T050 |
| FR-032 confirmation and reset secrets | T114, T122 | T062, T127, T129 |
| FR-033 hosted database exposure | T024, T043 | T022, T042 |
| FR-034 credential exposure | T016 (case 8), T140 | T141 |
| FR-037, SC-017 nightly backup and restore | T142 | T143, T144, T146 |
| SC-002 email timing | T139 | T004, T042 (SMTP and webhook) |

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Workspace, tooling, the Supabase local stack and the single local setup path (Principle IV)

- [X] T001 Create the npm workspaces root in `package.json`: workspaces `web`, `api`, `packages/validation`, `db`, `e2e`; `engines.node` `>=24 <25`; the `supabase` CLI as a dev dependency; scripts `setup`, `stack:start`, `stack:stop` (`supabase stop --no-backup`), `dev`, `db:migrate`, `db:cleanup`, `test:db`, `test:api`, `test:contract`, `test:web`, `test:e2e`, `secrets:scan`, `lint`, `sessions:revoke-all`. Also add `.nvmrc` containing `24`
- [X] T002 [P] Add `supabase/.temp/`, `supabase/.branches/`, `supabase/signing_keys.json` and `dist/` to `.gitignore` (it already covers `.env`, `.env.*`, `*.pem`, `node_modules/`)
- [X] T003 [P] Create `.env.example` with placeholder values only for every variable:
  - `SIGNIN_URL` (`http://127.0.0.1:54321`), `SIGNIN_PUBLISHABLE_KEY`, `SIGNIN_ISSUER` (`http://127.0.0.1:54321/auth/v1`), `SIGNIN_AUDIENCE` (`authenticated`);
  - `DATABASE_URL_OWNER`, `DATABASE_URL_MEMBER`, and `DATABASE_URL_TEST_ADMIN` (local and CI only: the local stack's `postgres` superuser, used only by test fixtures; never set in hosted environments);
  - `SESSION_ENCRYPTION_KEYS` (`<key_id>:<base64 32 bytes>[,…]`, the first one encrypts), `RATE_LIMIT_SECRET`, `TRUSTED_CLIENT_IP_HEADER` (empty locally);
  - `SITE_URL` (`http://localhost:5173`) and `SITE_NAME`.

  Comment the hosted mapping: `SIGNIN_URL=https://<project-ref>.supabase.co`, the hosted publishable key, the issuer `https://<project-ref>.supabase.co/auth/v1`, `DATABASE_URL_MEMBER` through the transaction pooler (port 6543), and `DATABASE_URL_OWNER` through the direct or session connection. There is no Supabase secret key and no Resend key: the site holds neither. The Resend key lives only in Supabase's SMTP settings
- [X] T004 Run `npx supabase init` and set `supabase/config.toml` to every row of plan.md "Provider settings". The key names below were checked on 2026-11-28:
  - `db.major_version = 17`;
  - `auth.site_url = "http://localhost:5173"` and `auth.additional_redirect_urls` with exactly `{SITE_URL}/confirm-email` and `{SITE_URL}/set-password`;
  - `auth.jwt_expiry = 900`, `auth.signing_keys_path = "./signing_keys.json"`, `auth.enable_refresh_token_rotation = true`, `auth.refresh_token_reuse_interval = 10`;
  - `auth.minimum_password_length = 8`, `auth.password_requirements = ""`;
  - `[auth.rate_limit]`: `sign_in_sign_ups = 600`, `token_refresh = 1800`, `token_verifications = 600`, `email_sent = 30`;
  - `auth.email.enable_confirmations = true`, `auth.email.max_frequency = "1m"` (the generated default is `"1s"`), `auth.email.otp_expiry = 3600`;
  - `[auth.email.template.confirmation]` (subject "Confirm your email address", `content_path = "./supabase/templates/confirmation.html"`) and `[auth.email.template.recovery]` (subject "Set your password", `content_path = "./supabase/templates/recovery.html"`);
  - `api.schemas = ["public", "graphql_public"]`, which leaves out `account` and `app`;
  - no `[auth.sessions]` section (Pro plan only);
  - locally, mail goes to the built-in mail catcher (`[inbucket]` in CLI v2.98.1), with no `[auth.email.smtp]` section.
- [X] T005 [P] Write `supabase/templates/confirmation.html` with the exact wording in contracts/ui-routes.md "Confirmation email". The link is `{{ .SiteURL }}/confirm-email#token_hash={{ .TokenHash }}&type=signup`. Show the full URL as text on its own line, set `lang="en"`, and use no images and no password
- [X] T006 [P] Write `supabase/templates/recovery.html` with the exact wording in contracts/ui-routes.md "Password reset email". The link is `{{ .SiteURL }}/set-password#token_hash={{ .TokenHash }}&type=recovery`, with the same rules
- [X] T007 [P] Create `docker-compose.yml` with one service, `migrate` (`dbmate`, mounting `db/migrations`, connecting with `DATABASE_URL_OWNER` to the local stack's Postgres on `host.docker.internal:54322`)
- [X] T008 [P] Configure gitleaks in `.gitleaks.toml` and a pre-commit hook in `.githooks/pre-commit`, installed by a `prepare` script in `package.json`. Besides the defaults, it also flags:
  - Supabase secret keys `sb_secret_…`, service-role JWTs and personal access tokens `sbp_…`;
  - Resend API keys `re_…`;
  - `AGE-SECRET-KEY-…`;
  - the contents of `signing_keys.json`.
- [X] T009 [P] Create `tsconfig.base.json` (TypeScript 5.9, strict), `eslint.config.js` and `.prettierrc` at the repository root
- [X] T010 [P] Scaffold `packages/validation/package.json`, `packages/validation/tsconfig.json` and `packages/validation/vitest.config.ts`
- [X] T011 [P] Scaffold `api/package.json` (Fastify 5, `@fastify/cookie`, `pg`, `jose`), `api/tsconfig.json` and `api/vitest.config.ts` with projects `unit`, `integration` and `contract`
- [X] T012 [P] Scaffold `web/package.json` (React 19, Vite 7, React Router 7, TanStack Query 5, Testing Library, `vitest-axe`; no Supabase library), `web/vite.config.ts` (dev and preview proxy `/api` → `http://localhost:8787`), `web/index.html` and `web/src/main.tsx`. Also scaffold `db/package.json` (Vitest, `pg`) and `db/vitest.config.ts`
- [X] T013 [P] Scaffold `e2e/package.json` and `e2e/playwright.config.ts`. Add `desktop-chromium` and `desktop-firefox` projects, and a `mobile-360` project (viewport 360 × 800, `hasTouch: true`, `isMobile: true` in Chromium). Every spec under `e2e/mobile/` runs only in `mobile-360`. WebKit runs only against staging, over https
- [X] T014 Write `scripts/setup.mjs` (`npm run setup`). It never prints a key or writes a secret anywhere except `.env` and `supabase/signing_keys.json`.
  - If `supabase/signing_keys.json` doesn't exist, write `[]` to it and run `npx supabase gen signing-key --algorithm ES256`. The CLI needs the file to exist (checked 2026-11-28).
  - Run `npx supabase start`.
  - Write the local `SIGNIN_URL`, `SIGNIN_PUBLISHABLE_KEY`, `SIGNIN_ISSUER`, `DATABASE_URL_OWNER` and `DATABASE_URL_TEST_ADMIN` from `npx supabase status -o env` into `.env`.
  - Generate `SESSION_ENCRYPTION_KEYS` and `RATE_LIMIT_SECRET` into `.env` if they're empty.
- [X] T015 Write the single setup section in `README.md`: prerequisites with versions (Node 24, Docker), then `cp .env.example .env` → `npm ci` → `npm run setup` → `npm run db:migrate` → `npm run dev`, as in quickstart.md. State that no Supabase or Resend account is needed locally, that emails appear in Mailpit at `http://127.0.0.1:54324`, and that manual checks use Chromium or Firefox
- [X] T016 Write `api/tests/contract/provider-behaviour.contract.test.ts` with contract cases 1–11 from contracts/sign-in-provider.md, calling the auth REST API and Mailpit directly. Run it against the local stack. All 11 behaved as expected on 2026-11-28 (research.md R-03).
  - Copy the R-03 check table and the test output into `docs/supabase-behaviour.md`.
  - Case 9 needs T035, so it is skipped until that task is done.
  - If any case changes later (a CLI or provider upgrade), stop and raise it: the dependent spec requirement comes back for a decision.
- [X] T017 Create `.github/workflows/ci.yml`: run the README setup from scratch (including `npm run setup`, which starts the local stack in Docker), then `secrets:scan` → `lint` (includes T135) → `test:db` → `test:api` → `test:contract` (local stack) → `test:web` → `test:e2e` (Chromium, Firefox and mobile projects); every step blocks merge

**Checkpoint**: `npm ci` and `npm run setup` work from a clean clone, and T016 passes (cases 1–8, 10 and 11).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Shared rules, the site's tables, policies and triggers, the sign-in seam, the backend shell (sessions, limits, checks), the web shell and the test helpers that every story needs

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

### Shared validation (FR-002, FR-004)

- [X] T018 [P] Write failing tests in `packages/validation/tests/email.test.ts`: `normalise()` trims and lowercases (Unicode-aware), so `Ann@Example.test ` becomes `ann@example.test`; the format rule from research R-07 (one `@`, non-empty local part, a dot in the domain, no spaces, at most 254 characters after normalising); and the error codes `required` and `invalid_format`
- [X] T019 [P] Write failing tests in `packages/validation/tests/password.test.ts`: empty gives `required`, 7 characters gives `too_short`, 8 characters and 72 ASCII characters pass, 73 ASCII characters give `too_long`, a password of 37 two-byte characters (74 bytes in UTF-8) gives `too_long`, the limit is counted in UTF-8 bytes, and there are no character-mix rules
- [X] T020 Implement `packages/validation/src/email.ts`, `packages/validation/src/password.ts` and `packages/validation/src/index.ts` (exports `normalise`, `validateCredentials`, `validateEmail`, `validatePassword` returning `FieldError[]`) so T018–T019 pass. It is used by the web forms and by every backend endpoint

### Database: roles, schema, tables, policies and triggers (Principle I, FR-019, FR-024, FR-027)

- [X] T021 Write `db/migrations/001_roles.sql`: create `app_owner`, `app_member` and `account_fn` with exactly the attributes in the data-model.md Roles table (all `NOBYPASSRLS`; `account_fn` `NOLOGIN`; only `app_owner` owns objects). It runs as `postgres`, locally and hosted. Every later migration starts with `SET ROLE app_owner` so `app_owner` owns every table, except the trigger creation in T034 and T035
- [X] T022 Write `db/migrations/002_schema.sql`: schemas `account` and `app`; the helpers `app.current_subject()`, `app.current_session_hash()` and `app.current_client_hash()` as defined in data-model.md; `REVOKE ALL ... FROM PUBLIC`; and `REVOKE ALL ON SCHEMA account, app FROM anon, authenticated, service_role`, with default privileges revoked too. `service_role` bypasses row-level security, so it must have no privileges here (FR-033)
- [X] T023 [P] Write failing isolation tests in `db/tests/members-isolation.test.ts`, connecting as `app_member`: member A can't read, insert, update or delete member B's `account.members` row, through raw SQL with no `WHERE` clause; with no subject set, every query returns 0 rows; the subject set with `set_config(..., true)` doesn't carry over to the next transaction on the same connection
- [X] T024 [P] Write failing tests in `db/tests/supabase-exposure.test.ts` (FR-033). They run against the local stack in CI and against the hosted project in T145:
  - `anon`, `authenticated` and `service_role` have no privileges on any object in `account` and `app`;
  - a Data API request with `Accept-Profile: account` gets `406 PGRST106` (as checked on 2026-11-28);
  - `anon` and `authenticated` can't read `auth.users`, `auth.sessions` or `auth.refresh_tokens`.
- [X] T025 [P] Write failing isolation tests in `db/tests/isolation-matrix.test.ts` for SC-010 and FR-019. For every pair of role and table in `account` (`members`, `auth_events`, `web_sessions`, `rate_events`), try `SELECT`, `INSERT`, `UPDATE` and `DELETE` through raw SQL with no `WHERE` clause.
  - The roles: `app_member` with member A's subject (and A's session hash and client hash), with no settings, with `''` settings, and with a subject that matches no account; also `anon`, `authenticated` and `service_role`.
  - Assert that the only operations allowed are the ones data-model.md grants. Every other attempt must be denied or return 0 rows.
- [X] T026 [P] Write failing tests in `db/tests/web-sessions.test.ts` (FR-019, FR-027, SC-016), using `DATABASE_URL_TEST_ADMIN` only to back-date rows:
  - as `app_member`, a row is visible only with its own `session_hash`, and invisible once `last_seen_at` is 7 days old or `created_at` is 30 days old;
  - a row can be inserted only when its `session_hash` and `auth_subject` match the settings;
  - deleting with A's subject removes every session of A and none of B's;
  - an update can't change `session_hash` or `auth_subject`.
- [X] T027 [P] Write failing tests in `db/tests/sync-triggers.test.ts` (FR-024) against the local stack:
  - a sign-up through the auth REST API creates one unconfirmed `account.members` row with the normalised email and `auth_subject = auth.users.id`, plus a `member_created` event;
  - opening the confirmation link from Mailpit sets `email_confirmed_at` and writes `member_confirmed`;
  - as `DATABASE_URL_TEST_ADMIN`: inserting an already confirmed `auth.users` row fails; confirming a user with no matching unconfirmed row writes `member_confirm_unmatched` and changes nothing; a confirmed row's `email_confirmed_at` can't be changed again;
  - no login role can `EXECUTE` the trigger functions, and none of them deletes a row.
- [X] T028 [P] Write failing tests in `db/tests/disable-signup-password.test.ts` (FR-007, SC-015) against the local stack:
  - after a confirmation link from Mailpit is opened, `auth.users.encrypted_password` is empty, `signup_password_disabled` is written once, and the sign-up password gets `invalid_credentials`;
  - the same holds for a resent link and for a repeat sign-up's link;
  - every other `auth.users` row is unchanged;
  - a later password set from a reset email stays set and writes no event.
- [X] T029 [P] Write failing tests in `db/tests/cleanup.test.ts` with seeded rows, run as `app_owner`. `db:cleanup` must do the following:
  - delete only `auth_events` older than 90 days and `rate_events` older than 1 hour;
  - for each `web_sessions` row past its idle or absolute limit, end the provider session (refresh, then `logout?scope=local`), delete the row, and write `session_expired`. Afterwards that provider refresh token is refused (SC-016);
  - write exactly one `cleanup_run` row;
  - read or change no other row.
- [X] T030 Write `db/migrations/003_members.sql`: table `account.members` exactly as data-model.md, with `ENABLE` + `FORCE ROW LEVEL SECURITY`, its column grants and policies, all in the same migration
- [X] T031 Write `db/migrations/004_auth_events.sql`: table `account.auth_events` exactly as data-model.md (the `event_type` CHECK lists `member_created`, `member_confirmed`, `member_confirm_unmatched`, `signup_password_disabled`, `session_expired`, `cleanup_run`, `backup_run`), with forced row-level security, the `account_fn` insert policy and the `app_owner` cleanup policies; no `app_member` access
- [X] T032 Write `db/migrations/005_web_sessions.sql`: table `account.web_sessions` exactly as data-model.md, with forced row-level security, the `sessions_own_*` policies for `app_member` (the 7-day and 30-day limits in `USING`) and the `sessions_cleanup_*` policies for `app_owner`
- [X] T033 Write `db/migrations/006_rate_events.sql`: table `account.rate_events` and its index exactly as data-model.md, with forced row-level security, the `rate_own_*` policies for `app_member` and `rate_cleanup_delete` for `app_owner`
- [X] T034 Write `db/migrations/007_sync_triggers.sql`:
  - the functions `account.sync_member_created()` and `account.sync_member_confirmed()` as data-model.md "Sync triggers" describes (`SECURITY DEFINER`, owner `account_fn`, `SET search_path = account, pg_temp`, `EXECUTE` granted to no one);
  - then, after `RESET ROLE` so it runs as `postgres`, the triggers `on_auth_user_created` and `on_auth_user_confirmed` on `auth.users`.
- [X] T035 Write `db/migrations/008_disable_signup_password.sql`: the function `account.disable_signup_password()` as data-model.md describes, then, after `RESET ROLE`, the trigger `on_auth_user_confirming` (`BEFORE UPDATE OF email_confirmed_at ON auth.users FOR EACH ROW WHEN (OLD.email_confirmed_at IS NULL AND NEW.email_confirmed_at IS NOT NULL)`). The same trigger shape was proven on the local stack on 2026-11-28. Run T028 and contract case 9 of T016 and confirm they pass
- [X] T036 Write `db/scripts/cleanup.mjs` (`npm run db:cleanup`, connects as `app_owner`, uses the session crypto and `SignInService` from T050 and T040) and `db/cleanup.sql`, as T029 describes. Hosted, it runs hourly from the deployment's scheduler. Run T029 and confirm it passes
- [X] T037 Wire `npm run db:migrate` in `db/scripts/migrate.mjs`: run dbmate through the compose `migrate` service on `db/migrations` against the local stack. Run T023–T028 and confirm they pass (fix the migrations if not)

### Sign-in seam (contracts/sign-in-provider.md)

- [X] T038 Write the failing contract suite in `api/tests/contract/sign-in-provider.contract.test.ts` for cases 12–20, calling `SignInService` against `SIGNIN_URL` (the local stack in CI, the hosted project in T145). Use Mailpit locally, or the staging test inbox hosted, for links.
  - Case 20 reads the hosted Auth config through the Supabase Management API, with a `SUPABASE_ACCESS_TOKEN` taken from the staging secret manager. It compares that config with `supabase/config.toml`, and is skipped locally.
- [X] T039 [P] Write the failing contract coverage guard `api/tests/contract/coverage.test.ts` (FR-035). Parse the numbered "Contract test cases" list in contracts/sign-in-provider.md. Fail if any case number has no matching `case N:` test in the two contract files, or if any case other than 20 is skipped in either environment
- [X] T040 Implement `SignInService` in `api/src/sign-in/service.ts` against `{SIGNIN_URL}/auth/v1`, with the `apikey` header set to `SIGNIN_PUBLISHABLE_KEY` only. It never sends `Sb-Forwarded-For`.
  - `signUp` → `POST /signup` with `email_redirect_to`. Map `200`, `422 user_already_exists` and `429 over_email_send_rate_limit` to `{ ok: true }`.
  - `signIn` → `POST /token?grant_type=password`. Map `email_not_confirmed` to `email_not_confirmed`, and both `invalid_credentials` and 429 to `invalid_credentials`.
  - `refresh` → `POST /token?grant_type=refresh_token`.
  - `signOut` → `POST /logout?scope=…` with the access token.
  - `resendConfirmation` → `POST /resend`.
  - `confirmEmail` → `POST /verify` with type `signup`, then `logout?scope=local` with the returned token, then `POST /recover`.
  - `requestPasswordReset` → `POST /recover` with `redirect_to`.
  - `setPassword` → `POST /verify` with type `recovery`, then `PUT /user`, then `logout?scope=others`.
  - Network errors and 5xx → `unavailable`.

  Run T038 cases 12–14 and 16–19 locally and confirm they pass
- [X] T041 Implement the verifier in `api/src/sign-in/verifier.ts`: `jose` `createRemoteJWKSet(new URL(SIGNIN_ISSUER + '/.well-known/jwks.json'), { timeoutDuration: 3000 })`, checking issuer `SIGNIN_ISSUER` and audience `SIGNIN_AUDIENCE`, throwing on every failure. Run case 15 of T038 and confirm it passes
- [X] T042 Write `docs/supabase-setup.md`, linked from the README's deployment notes (not from local setup). It covers the hosted settings, all matching plan.md "Provider settings" and `supabase/config.toml`:
  - Auth: confirm email on; minimum length 8 with no requirements; JWT expiry 900; asymmetric signing key on; refresh rotation with a 10-second reuse interval; OTP expiry 3600; email frequency 60 s; the rate-limit ceilings (600, 1800, 600, emails 30 per hour); IP address forwarding off; no session time-box or inactivity timeout (Pro only);
  - Resend: custom SMTP to `smtp.resend.com:465` with username `resend`, the Resend API key as password, and sender name and address. Also the Resend domain's SPF, DKIM and DMARC records, and one Resend webhook endpoint for `email.delivered` (SC-002);
  - both templates uploaded from `supabase/templates/`; Site URL and the two redirect URLs; Data API schemas excluding `account` and `app`;
  - a role inventory listing every database role, whether it bypasses row-level security, and confirming that none of them serves a site request (FR-033);
  - hosting: the SPA and the backend under one host name, the platform header for the visitor's address (`TRUSTED_CLIENT_IP_HEADER`), and runtime roles through the transaction pooler (`<role>.<project-ref>` user names);
  - where each secret lives (the deployment's secret manager, GitHub Actions secrets and the Supabase dashboard only);
  - a note that Free projects pause after a week of inactivity.
- [X] T043 [P] Write `db/tests/hosted-roles-inventory.test.ts` (FR-033). It is skipped unless `DATABASE_URL_OWNER` points at a hosted Supabase project. It lists every role in `pg_roles` and fails in three cases: a role is missing from the T042 inventory, a role is listed with the wrong `rolbypassrls`/`rolsuper` value, or the `DATABASE_URL_MEMBER` user bypasses row-level security. Run it in T145

### Backend shell: sessions, limits and request checks (FR-016, FR-021, FR-026–FR-031)

- [X] T044 [P] Write failing unit tests in `api/tests/unit/session-crypto.test.ts`:
  - cookie values are 32 random bytes in base64url (43 characters), and only their SHA-256 is returned for storage;
  - AES-256-GCM encrypts and decrypts with the first key in `SESSION_ENCRYPTION_KEYS`, decryption uses the row's `key_id`, and a tampered ciphertext or an unknown `key_id` fails;
  - the client hash is HMAC-SHA-256 with `RATE_LIMIT_SECRET`.
- [X] T045 [P] Write failing integration tests in `api/tests/integration/db-roles.test.ts`: `withMember({ subject, sessionHash, clientHash }, fn)` runs `fn` in one transaction as `app_member` with the three settings set by `set_config(..., true)`, and the next transaction on the same pooled connection sees none of them
- [X] T046 [P] Write failing integration tests in `api/tests/integration/server.test.ts` (FR-030):
  - every response has `Cache-Control: no-store` and no `Access-Control-*` header;
  - every POST without `Origin: SITE_URL`, or without a JSON content type, gets 403 `origin_not_allowed` and changes nothing;
  - unknown errors give a `Problem` body with no stack trace.
- [X] T047 [P] Write failing integration tests in `api/tests/integration/session.test.ts` (FR-027, FR-028, FR-031, SC-016), with a controlled clock:
  - a session cookie is set as `__Host-session` with `HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=2592000` and no `Domain`;
  - `GET /api/me` works with it, and the stored row holds only ciphertext;
  - after 7 days without a request, or 30 days after sign-in, `GET /api/me` gets 401, and the cookie is cleared;
  - `last_seen_at` moves at most once a minute;
  - a near-expiry access token is refreshed, and the rotated pair is stored;
  - if the provider refuses the refresh, the row is deleted and the request gets 401;
  - if the key set is unreachable, the request gets 503 `unavailable` with no account fields, and the session is kept.
- [X] T048 [P] Write failing integration tests in `api/tests/integration/limits.test.ts` (FR-016, FR-026, SC-012):
  - the 151st sign-in attempt in 5 minutes from one address gets the byte-identical `invalid_credentials` 401;
  - the 31st request across sign-up, confirmation-email and password-reset from one address gets 429 with `Retry-After`;
  - another address isn't affected;
  - the address is read only from `TRUSTED_CLIENT_IP_HEADER` when it is set, and otherwise from the socket;
  - `rate_events` holds only HMAC values.
- [X] T049 [P] Write failing integration tests in `api/tests/integration/log-redaction.test.ts` (FR-021). Capture pino output while sending requests whose bodies, headers and cookies contain an email address, a password, a `tokenHash`, a session cookie, and provider access and refresh tokens. Also throw an error whose message and stack contain a token and an email. Assert that none of those values appear in the logs, and that accounts are identified by `members.id` only
- [X] T050 Implement the backend shell:
  - `api/src/server.ts`: Fastify, `@fastify/cookie`, the `no-store` hook, the origin and JSON check for POSTs, no CORS, the `Problem` error handler, and pino redaction for `password`, `token`, `tokenHash`, `authorization`, `cookie` and `set-cookie`, plus serializers that scrub emails and token-shaped strings;
  - `api/src/session/crypto.ts`, `api/src/session/store.ts` (create, look up by hash, touch, rotate, delete one, delete all for a subject) and `api/src/session/require-session.ts` (refresh and verify, map failures as T047 describes);
  - `api/src/limits/rate.ts`;
  - `api/src/db/pools.ts` and `api/src/db/with-member.ts` (one `pg` pool for `DATABASE_URL_MEMBER`, no named prepared statements, so the Supabase transaction pooler works).

  Run T044–T049 and confirm they pass

### Web shell

- [X] T051 [P] Create `web/src/messages.ts` with every message key and its exact wording from contracts/ui-routes.md
- [X] T052 [P] Create mobile-first design tokens and base styles in `web/src/styles/tokens.css` and `web/src/styles/global.css`: base styles for a 360 px-wide screen, wider layouts only in `min-width` media queries, a minimum 44 × 44 px size for every button and link, `overflow-wrap: anywhere` on text that can hold an email, visible focus, WCAG 2.2 AA contrast, and no `:hover`-only content
- [X] T053 [P] Write failing component tests in `web/tests/components/TextField.test.tsx`: visible `<label for>`, error in an element referenced by `aria-describedby`, `aria-invalid="true"` when there's an error, `autocomplete` and `type` passed through, no `vitest-axe` violations
- [X] T054 [P] Write failing component tests in `web/tests/components/ErrorSummary.test.tsx`: heading "There is a problem:", `role="alert"`, `tabindex="-1"`, receives focus when shown, links to each field with an error
- [X] T055 [P] Write failing component tests in `web/tests/components/Button.test.tsx`: busy state sets `aria-disabled="true"`, stays focusable and ignores repeat activation; rendered size is at least 44 × 44 px
- [X] T056 Implement `web/src/components/TextField.tsx`, `web/src/components/ErrorSummary.tsx` and `web/src/components/Button.tsx` (with CSS Modules) so T053–T055 pass
- [X] T057 Implement the typed backend client in `web/src/api/client.ts`: relative `/api` URLs, `credentials: 'same-origin'`, JSON bodies, and `Problem.code` mapped to typed errors. It never reads or writes a token, `localStorage`, `sessionStorage` or `document.cookie`
- [X] T058 Implement the session context in `web/src/session/session-context.tsx`: `status` (`signed_out` / `signed_in`) comes from `GET /api/me`, and account data is kept only in TanStack Query
- [X] T059 Implement the app shell in `web/src/app/router.tsx`, `web/src/app/Layout.tsx`, `web/src/app/LiveRegion.tsx` and `web/src/app/Header.tsx` (signed-out state: "Sign in" and "Sign up" links): one `aria-live="polite"` region, focus moves to the page `<h1>` after each route change, and a unique `<title>` on each page
- [X] T060 Implement the home page in `web/src/pages/Home.tsx` (signed-out state), and set `Cache-Control: no-store` for `index.html` in `web/vite.config.ts` (`server.headers` and `preview.headers`)
- [X] T061 [P] Write failing e2e test `e2e/tests/security/headers.spec.ts` (FR-028, FR-032), run against `vite preview` of the production build:
  - every route in contracts/ui-routes.md has a content security policy with `script-src 'self'`, `connect-src 'self'`, no inline scripts, and `<meta name="referrer" content="no-referrer">`;
  - the browser makes no request to `SIGNIN_URL`;
  - after sign-in, `localStorage`, `sessionStorage` and `document.cookie` hold nothing about sign-in, and the only cookie in the context is the HttpOnly `__Host-session`.
- [X] T062 Add the content security policy and referrer meta tags to the built `web/index.html` with a Vite plugin in `web/vite.config.ts` (`transformIndexHtml`, `apply: 'build'`), and make the Playwright security specs use `vite preview`. Run T061 and confirm it passes

### End-to-end test helpers

- [X] T063 [P] Write `e2e/support/mobile.ts`: `expectMobileOk(page, label)` asserts three things:
  - `document.documentElement.scrollWidth <= window.innerWidth`, and no element is wider than the viewport;
  - every visible `a`, `button`, `input`, `[role=button]` and `[tabindex]` is at least 44 × 44 px, or the 44 × 44 area centred on it overlaps no other target;
  - no element inside `main` is cut off on the right.
- [X] T064 [P] Write the e2e helpers:
  - `e2e/support/axe.ts`: `expectNoAxeViolations(page, state)` with `@axe-core/playwright` and the WCAG 2.2 AA tags;
  - `e2e/support/mailpit.ts`: fetches messages by recipient from Mailpit's API on port 54324 and pulls `token_hash` from either link;
  - `e2e/fixtures/accounts.ts`: creates an unconfirmed account through `POST /api/sign-up`. A confirmed one also has its Mailpit confirmation link posted to `/api/confirm-email`, and its password set from the "Set your password" email through `/api/set-password`, so the triggers and the backend run for real. States the provider can't produce on demand, such as an expired link, use `DATABASE_URL_TEST_ADMIN`, which refuses to run unless the host is local. Test-only, `@example.test` addresses.
- [X] T065 Write `e2e/mobile/home-signed-out.mobile.spec.ts`: `/` signed out at 360 px passes `expectMobileOk` and axe; header links "Sign in" and "Sign up" are tappable and don't overlap
- [X] T066 Write `e2e/mobile/helper-selftest.mobile.spec.ts` with `e2e/mobile/fixtures/broken.html` (a 400 px-wide block and a 30 × 30 px button) and assert that `expectMobileOk` **fails** on it, so the 360 px checks can't pass vacuously

**Checkpoint**: `test:db`, `test:api` (shell), `test:contract` (local stack) and `test:web` pass; `npm run dev` shows the signed-out home page; T065 and T066 pass.

---

## Phase 3: User Story 1 - Sign up for a free account (Priority: P1) 🎯 MVP

**Goal**: A visitor signs up with an email and password, sees "Check your email" and receives a confirmation email. A registered email gets the same response, and the existing account is unchanged.

**Independent Test**: Sign up with a new email: the "Check your email" message appears and one email arrives in Mailpit. Sign up again with the same email in different case: the same message, still one account.

### Tests for User Story 1 (write first; they must fail) ⚠️

- [X] T067 [P] [US1] Write failing API tests in `api/tests/integration/sign-up.test.ts`:
  - 202 `check_email`, byte-identical for a new email, a confirmed one, an unconfirmed one, and an unconfirmed one again within 60 seconds;
  - 422 for each FR-004 rule, checked on the server, including a 73-byte password, before any provider call;
  - 503 `unavailable` when the provider can't be reached;
  - no `Set-Cookie`, and no password or email in the logs.
- [X] T068 [P] [US1] Write failing page tests in `web/tests/pages/SignUp.test.tsx` with a mocked client:
  - labelled email (`type="email"`, `autocomplete="email"`) and password (`autocomplete="new-password"`) fields;
  - client-side errors use the shared validation package, and on a failed submit the error summary gets focus;
  - 202 shows `signup.checkEmail` with its sign-in and resend links; 429 shows `rate.signup`; 503 shows `service.unavailable`;
  - no `vitest-axe` violations.
- [X] T069 [P] [US1] Write failing e2e test `e2e/tests/sign-up/ac1-1-account-created.spec.ts` for **US1 scenario 1 (AC1.1)**: sign up with `Ann+<n>@Example.test ` (capitals, trailing space) and a valid password → `signup.checkEmail` message showing the normalised email, in the live region, with focus on the `<h1>`; one unconfirmed `account.members` row exists
- [X] T070 [P] [US1] Write failing e2e test `e2e/tests/sign-up/ac1-2-confirmation-email.spec.ts` for **US1 scenario 2 (AC1.2)**: after a sign-up, Mailpit has exactly one email to the normalised address, subject "Confirm your email address", with a `/confirm-email#token_hash=…&type=signup` link and the full URL shown as text, and no password
- [X] T071 [P] [US1] Write failing e2e test `e2e/tests/sign-up/ac1-3-duplicate.spec.ts` for **US1 scenario 3 (AC1.3)**: sign up again with a registered email (once confirmed, once unconfirmed, once in different case). Each time the page text is byte-identical to the new-email case, and there is still one `account.members` row for that email
- [X] T072 [P] [US1] Write failing e2e test `e2e/tests/sign-up/ac1-4-original-password.spec.ts` for **US1 scenario 4 (AC1.4)**: after a repeat sign-up with a second password, signing in with the second password gets `signin.invalid`, for an unconfirmed account and for a confirmed one. For the confirmed one, the member's own password, set by the T064 fixture, still signs in
- [X] T073 [P] [US1] Write failing e2e test `e2e/tests/sign-up/ac1-5-missing-fields.spec.ts` for **US1 scenario 5 (AC1.5)**: submit with email empty, then password empty, then both → no account is created, the error summary gets focus and lists each missing field, each field shows its own message (`field.email.required`, `field.password.required`) linked by `aria-describedby`. Also cover `invalid_format`, `too_short` and `too_long`

### Implementation for User Story 1

- [X] T074 [US1] Implement `POST /api/sign-up` in `api/src/routes/sign-up.ts` per contracts/account-api.yaml: validate on the server, apply the `email_request` limit, call `SignInService.signUp`, and answer 202 for every `ok`. Register it in `api/src/server.ts`. Run T067 and confirm it passes
- [X] T075 [US1] Implement the sign-up page in `web/src/pages/SignUp.tsx` (states: empty form, field errors with error summary, submitting, check your email, rate limited, provider unavailable) using `TextField`, `ErrorSummary`, `Button`, the backend client and `web/src/messages.ts`. Run T068 and confirm it passes
- [X] T076 [US1] Add the `/sign-up` route in `web/src/app/router.tsx` with the title "Sign up – {SITE_NAME}", and make `npm run dev` start web (5173) and backend (8787) together from `package.json`. Run T069–T073 and confirm they pass (T072 also needs US3)
- [X] T077 [P] [US1] Write `e2e/a11y/sign-up.a11y.spec.ts` (desktop projects) and confirm it passes: zero axe violations in every `/sign-up` state from T078
- [X] T078 [US1] Write `e2e/mobile/sign-up.mobile.spec.ts` and confirm it passes: at 360 × 800, `/sign-up` passes `expectMobileOk` and axe in each state (empty form, field errors, error summary, submitting, check your email with a 60-character email address, rate limited and provider unavailable with mocked responses)

**Checkpoint**: User Story 1 works on its own. This is the MVP.

---

## Phase 4: User Story 2 - Sign in and sign out (Priority: P1)

**Goal**: A member signs in with email and password, the site shows they are signed in, and sign-out ends every session the account has, on every device, even after Back.

**Independent Test**: With a confirmed account (T064 fixture), sign in with correct details, then with a wrong password and with an unregistered email, and compare the messages. Sign in on a second browser, sign out on the first, and check that both are signed out. Press Back several times.

### Tests for User Story 2 (write first; they must fail) ⚠️

- [X] T079 [P] [US2] Write failing API tests in `api/tests/integration/me.test.ts`: `GET /api/me` with a valid session returns only the caller's `id`, `email`, `emailConfirmed`, `createdAt`; with another member's rows present it never returns them; 401 with no cookie, an unknown cookie, or a session whose subject has no row; `no-store` set
- [X] T080 [P] [US2] Write failing API tests in `api/tests/integration/sign-in.test.ts`:
  - 204 with the `__Host-session` cookie for a member;
  - a byte-identical 401 `invalid_credentials` for a wrong password and for an unknown email;
  - 409 `email_not_confirmed` only with the correct password of an unconfirmed account, with no cookie;
  - 422 for empty fields, and 503 when the provider can't be reached.
- [X] T081 [P] [US2] Write failing API tests in `api/tests/integration/sign-out.test.ts` (FR-017, SC-013):
  - with three sessions of one member (three cookies), `POST /api/sign-out` with one cookie returns 204 and clears it;
  - all three cookies then get 401, every `web_sessions` row of that member is gone, and every provider refresh token issued for them is refused;
  - another member's session still works;
  - with the provider unreachable, the 204, the cleared cookie and the deleted rows are the same;
  - with no session, it still returns 204.
- [X] T082 [P] [US2] Write failing page tests in `web/tests/pages/SignIn.test.tsx` with a mocked client:
  - labelled fields with `autocomplete="current-password"`; empty fields give field errors and error summary focus;
  - 401 shows exactly `signin.invalid`; 409 shows `signin.notConfirmed` with a link to `/resend-confirmation`; 503 shows `signin.unavailable`;
  - the "Set or reset your password" link goes to `/reset-password`;
  - busy state while submitting, and no axe violations.
- [X] T083 [P] [US2] Write failing component tests in `web/tests/app/Header.test.tsx`: signed in shows "Signed in as {email}" and a `Sign out` `<button>`; signed out shows the two links; a 254-character email wraps instead of widening the header
- [X] T084 [P] [US2] Write failing page tests in `web/tests/pages/Account.test.tsx`: a visitor is redirected to `/sign-in` with no account data shown; a signed-in person sees their email
- [X] T085 [P] [US2] Write failing e2e test `e2e/tests/sign-in/already-signed-in.spec.ts` (edge case): while signed in, `/sign-up` and `/sign-in` show `already.signedIn` with the email and a home link, and no form

### Scenario tests for User Story 2 (write first; they must fail) ⚠️

- [X] T086 [P] [US2] Write failing e2e test `e2e/tests/sign-in/ac3-1-signed-in.spec.ts` for **US2 scenario 1 (AC3.1)**: a confirmed member signs in with the correct email (in different case) and password → `signin.success` in the live region and the header shows "Signed in as {email}"
- [X] T087 [P] [US2] Write failing e2e test `e2e/tests/sign-in/ac3-2-wrong-password.spec.ts` for **US2 scenario 2 (AC3.2)**: a registered email with the wrong password → sign-in fails with exactly `signin.invalid` and the header stays signed out
- [X] T088 [P] [US2] Write failing e2e test `e2e/tests/sign-in/ac3-3-unregistered-email.spec.ts` for **US2 scenario 3 (AC3.3)**: an unregistered email → the failure message's text content is word-for-word identical to the one captured in the AC3.2 flow in the same test (SC-006)
- [X] T089 [P] [US2] Write failing e2e test `e2e/tests/sign-out/ac4-1-signed-out.spec.ts` for **US2 scenario 4 (AC4.1)**: a signed-in member selects "Sign out" → lands on `/`, `signout.done` ("You've signed out on all your devices.") is announced, and the header shows "Sign in" and "Sign up"
- [X] T090 [P] [US2] Write failing e2e test `e2e/tests/sign-out/ac4-2-back-button.spec.ts` for **US2 scenario 5 (AC4.2, SC-008)**: sign in, visit `/account`, sign out, press Back several times (including a page restored from the back/forward cache) and reopen `/account` from history → signed-out header on every page, the email never appears in the DOM, and `/account` redirects to `/sign-in`
- [X] T091 [P] [US2] Write failing e2e test `e2e/tests/sign-out/every-device.spec.ts` (FR-017, SC-013): sign the same member in from two browser contexts, standing in for two devices. Sign out in the first, then reload `/account` in the second → redirected to `/sign-in`, signed-out header, and no email in the DOM
- [X] T092 [P] [US2] Write failing e2e test `e2e/tests/sign-out/other-tabs.spec.ts` (FR-018, SC-008): sign in, open `/` and `/account` in two pages of the same browser context, and sign out in one. Within 2 seconds, with no reload, the other shows the signed-out header, has no email in the DOM, and has `/account` redirected to `/sign-in`
- [X] T093 [P] [US2] Write failing e2e test `e2e/tests/sign-out/every-route.spec.ts` (SC-008). Parse the Routes table in contracts/ui-routes.md, visit each route while signed in, and sign out. Then go Back to each route and reopen each from history, including pages restored from the back/forward cache. Assert that the email never appears in the DOM and the header shows "Sign in" and "Sign up" on every route

### Implementation for User Story 2

- [X] T094 [US2] Implement `GET /api/me` in `api/src/routes/me.ts`: `require-session`, then `withMember` selecting `id`, `email_normalized`, `created_at`, `email_confirmed_at` from `account.members` with no `WHERE` on the subject (row-level security does the filtering). If there is no row, return 401. Register it in `api/src/server.ts`. Run T079 and confirm it passes
- [X] T095 [US2] Implement `POST /api/sign-in` in `api/src/routes/sign-in.ts`: validate, apply the `sign_in` limit, call `SignInService.signIn`, verify the access token, create the `web_sessions` row and set the cookie. Map the results as contracts/account-api.yaml says. Run T080 and confirm it passes
- [X] T096 [US2] Implement `POST /api/sign-out` in `api/src/routes/sign-out.ts`: refresh if needed, `SignInService.signOut(…, 'global')` (an outage is logged and ignored), delete every `web_sessions` row of the subject, clear the cookie, 204. Run T081 and confirm it passes
- [X] T097 [US2] Implement the sign-in page in `web/src/pages/SignIn.tsx` (states: empty form, field errors, invalid credentials, email not confirmed, provider unavailable, submitting, already signed in), with its "Set or reset your password" link, and the "already signed in" state of `web/src/pages/SignUp.tsx`. Add the `/sign-in` route with the title "Sign in – {SITE_NAME}" in `web/src/app/router.tsx`. Run T082, T085 and T086–T088 and confirm they pass
- [X] T098 [US2] Implement the signed-in header and sign-out in `web/src/app/Header.tsx`. It shows "Signed in as {email}" from `GET /api/me`. `Sign out` posts to `/api/sign-out`, then posts `signed-out` on `BroadcastChannel('session')`, then calls `queryClient.clear()`, then `navigate('/', { replace: true })`, then announces `signout.done`. Run T083, T089 and T091 and confirm they pass
- [X] T099 [US2] Implement `web/src/pages/Account.tsx` and its route guard in `web/src/app/router.tsx` (redirect visitors to `/sign-in`; title "Your account – {SITE_NAME}"), and the back/forward cache re-check in `web/src/app/pageshow.ts` (on `pageshow` with `event.persisted`, hide account content and refetch `/api/me` before showing it again). Run T084 and T090 and confirm they pass
- [X] T100 [US2] In `web/src/session/session-context.tsx`, listen on `BroadcastChannel('session')`: on `signed-out`, call `queryClient.clear()`, set `status` to `signed_out`, and redirect `/account` to `/sign-in`. Run T092 and T093 and confirm they pass
- [X] T101 [P] [US2] Write `e2e/a11y/sign-in-account.a11y.spec.ts` (desktop projects) and confirm it passes: zero axe violations on every `/sign-in` state, `/account`, `/` signed in, and `/sign-up` already signed in
- [X] T102 [US2] Write `e2e/mobile/sign-in.mobile.spec.ts` and confirm it passes: at 360 × 800, `/sign-in` passes `expectMobileOk` and axe in each state (empty form, field errors, invalid credentials, email not confirmed, provider unavailable via a mocked response, submitting, already signed in)
- [X] T103 [P] [US2] Write `e2e/mobile/home-signed-in.mobile.spec.ts` and confirm it passes: `/` signed in at 360 px, with a 60-character email in the header, passes `expectMobileOk` and axe; the `Sign out` button is at least 44 × 44 px
- [X] T104 [P] [US2] Write `e2e/mobile/sign-up-signed-in.mobile.spec.ts` and confirm it passes: the "already signed in" state of `/sign-up` at 360 px passes `expectMobileOk` and axe
- [X] T105 [P] [US2] Write `e2e/mobile/account.mobile.spec.ts` and confirm it passes: `/account` at 360 px passes `expectMobileOk` and axe

**Checkpoint**: User Stories 1 and 2 both work on their own.

---

## Phase 5: User Story 3 - Confirm email address (Priority: P2)

**Goal**: Opening the confirmation link only confirms the email, and the sign-up password stops working. The address owner sets their password from the "Set your password" email, which ends every earlier session. An unconfirmed account holder can't sign in, is told to confirm first, and can ask for a new confirmation email.

**Independent Test**: Sign up and try to sign in before confirming (`signin.notConfirmed`). Ask for a new email, then open the older link (can't be used) and the newest: confirmed, not signed in, and the sign-up password refused. Set a password from the "Set your password" email and sign in with it. Open the confirmation link again: it can't be used, and offers a sign-in link.

### Tests for User Story 3 (write first; they must fail) ⚠️

- [X] T106 [P] [US3] Write failing API tests in `api/tests/integration/confirm-email.test.ts`:
  - 200 `confirmed` with the email, and no `Set-Cookie`;
  - afterwards the sign-up password gets 401, and a "Set your password" email arrives in Mailpit;
  - 400 `link_unusable` for an altered, used, superseded or expired (test-admin) token, with nothing changed;
  - 503 when the provider can't be reached.
- [X] T107 [P] [US3] Write failing API tests in `api/tests/integration/email-requests.test.ts` (FR-012, FR-036):
  - `POST /api/confirmation-email` and `POST /api/password-reset` each return a byte-identical 202 whether or not the account exists, and send an email only when it does;
  - a second request within 60 seconds still gets 202 and sends nothing;
  - 422 for an invalid email, and 429 from the shared per-address limit.
- [X] T108 [P] [US3] Write failing API tests in `api/tests/integration/set-password.test.ts` (FR-029, FR-036, SC-015):
  - with two existing sessions of the member, a valid reset link and a valid password return 200 with a new `__Host-session` cookie;
  - both old cookies then get 401, and their provider refresh tokens are refused;
  - the new password signs in and the sign-up password doesn't;
  - 400 for an unusable link, and 422 for a 7-character or a 73-byte password, with nothing changed.
- [X] T109 [P] [US3] Write failing page tests in `web/tests/pages/ConfirmEmail.test.tsx`:
  - it reads `token_hash` from `location.hash`, removes it with `history.replaceState`, and posts it to `/api/confirm-email` exactly once, even under React StrictMode;
  - it shows `confirm.checking`, then `confirm.done` (with the "Didn't get it?" link, the session still `signed_out`), `confirm.unusable` (also when there's no token) or `service.unavailable`.
- [X] T110 [P] [US3] Write failing page tests in `web/tests/pages/ResendConfirmation.test.tsx`: labelled email field with validation; 202 shows `resend.sent` with the normalised email; 429 shows `resend.wait`; 503 shows `service.unavailable`; busy state; no axe violations
- [X] T111 [P] [US3] Write failing page tests in `web/tests/pages/ResetPassword.test.tsx`: labelled email field with validation; 202 shows `reset.sent`; 429 shows `reset.wait`; 503 shows `service.unavailable`; busy state; no axe violations
- [X] T112 [P] [US3] Write failing page tests in `web/tests/pages/SetPassword.test.tsx`:
  - it reads `token_hash` from `location.hash` and removes it with `history.replaceState`;
  - the labelled password field (`autocomplete="new-password"`) uses the FR-004 rules from the shared validation package;
  - 200 shows `setPassword.done` and the signed-in header; 400 (or no token) shows `setPassword.unusable`; 422 shows the field error; 503 shows `service.unavailable`;
  - no axe violations.
- [X] T113 [P] [US3] Write failing e2e test `e2e/tests/confirm-email/unusable-link.spec.ts` (FR-009): an altered token, an expired token (made older than 1 hour through the test-admin fixture on `auth.users`) and a superseded token each show `confirm.unusable` with working "sign in" and "send a new confirmation email" links. The account stays unconfirmed, and the token is gone from the address bar
- [X] T114 [P] [US3] Write failing e2e test `e2e/tests/confirm-email/token-leakage.spec.ts` (FR-032), run against `vite preview`. Open a confirmation link and assert:
  - the only request carrying the token is `POST /api/confirm-email`, and the browser makes no request to `SIGNIN_URL`;
  - once `confirm.checking` shows, neither `location.href` nor the current history entry contains the fragment;
  - the token is in neither `localStorage` nor `sessionStorage`;
  - the referrer meta tag is `no-referrer`.

### Scenario tests for User Story 3 (write first; they must fail) ⚠️

- [X] T115 [P] [US3] Write failing e2e test `e2e/tests/confirm-email/ac2-1-confirmed.spec.ts` for **US3 scenario 1 (AC2.1)**: open the link from the sign-up email in Mailpit → `confirm.done`. The header stays signed out, `account.members.email_confirmed_at` is set, signing in with the sign-up password gets `signin.invalid`, and a "Set your password" email arrives
- [X] T116 [P] [US3] Write failing e2e test `e2e/tests/confirm-email/ac2-2-reopened.spec.ts` for **US3 scenario 2 (AC2.2)**: open the same link again after confirming → `confirm.unusable` with its "sign in" link, and `email_confirmed_at` is unchanged
- [X] T117 [P] [US3] Write failing e2e test `e2e/tests/confirm-email/ac2-3-not-confirmed.spec.ts` for **US3 scenario 3 (AC2.3)**: an unconfirmed account holder signs in with the correct password → not signed in, `signin.notConfirmed` with a working link to `/resend-confirmation`. The same email with a wrong password → `signin.invalid`
- [X] T118 [P] [US3] Write failing e2e test `e2e/tests/confirm-email/ac2-4-new-email.spec.ts` for **US3 scenario 4 (AC2.4)**. From `/resend-confirmation` and from the `signin.notConfirmed` link:
  - asking for a new email → `resend.sent` is announced and a new email arrives in Mailpit;
  - the older link now shows `confirm.unusable`;
  - an email with no unconfirmed account → the same `resend.sent` text, and no email arrives.
- [X] T119 [P] [US3] Write failing e2e test `e2e/tests/confirm-email/ac2-5-signed-in.spec.ts` for **US3 scenario 5 (AC2.5)**: a confirmed member who has set their password (fixture) signs in → signed in, and no "confirm your email" text appears on `/` or `/account`
- [X] T120 [P] [US3] Write failing e2e test `e2e/tests/confirm-email/ac2-6-set-password.spec.ts` for **US3 scenario 6 (AC2.6)**. Confirm an account, sign it in from a second browser context with a password set earlier by the fixture, then open a new "Set your password" email in the first context and choose a new password → `setPassword.done`, and the header shows "Signed in as {email}". The new password signs in and the sign-up password doesn't. The second context's next page load shows the signed-out state (FR-029)
- [X] T121 [P] [US3] Write failing e2e test `e2e/tests/confirm-email/squatting-prevented.spec.ts` (SC-015). Person A signs up with `owner+<n>@example.test` and `squatter-pass-1`. Then run two variants:
  - B signs up again with the same address and opens the newest link;
  - B asks for a new link on `/resend-confirmation` and opens it.

  In both, B then sets `owner-pass-2` from the "Set your password" email. After every step, `squatter-pass-1` gets `signin.notConfirmed` (before confirmation) or `signin.invalid` (after). A never gets a signed-in header, and `owner-pass-2` signs in at the end
- [X] T122 [P] [US3] Write failing e2e tests in `e2e/tests/confirm-email/set-password-links.spec.ts` (FR-032, FR-036), run against `vite preview`:
  - on `/set-password`, an altered, expired (test-admin) or superseded reset link shows `setPassword.unusable` with a working link to `/reset-password`, and nothing changes;
  - the token is gone from the address bar and the history entry once the form shows;
  - it is sent only in `POST /api/set-password`, and never written to storage;
  - `/reset-password` for an email with no account shows the same `reset.sent` text, and no email arrives.

### Implementation for User Story 3

- [X] T123 [US3] Implement `POST /api/confirm-email` in `api/src/routes/confirm-email.ts` with `SignInService.confirmEmail`: 200 `{ result, email }`, no cookie; 400 for `unusable`; 503 for an outage. Run T106 and confirm it passes
- [X] T124 [US3] Implement `POST /api/confirmation-email` and `POST /api/password-reset` in `api/src/routes/email-requests.ts`: validate, apply the `email_request` limit, call `resendConfirmation` or `requestPasswordReset`, and answer 202 for every `ok`. Run T107 and confirm it passes
- [X] T125 [US3] Implement `POST /api/set-password` in `api/src/routes/set-password.ts`: validate on the server, then call `SignInService.setPassword`, verify the new access token, delete every other `web_sessions` row of the subject, and create a new row and cookie. Run T108 and confirm it passes
- [X] T126 [US3] Implement `web/src/pages/ResendConfirmation.tsx` (states: empty form, field errors, submitting, sent, wait, provider unavailable) and the `/resend-confirmation` route with the title "Send a new confirmation email – {SITE_NAME}". Run T110 and T118 and confirm they pass
- [X] T127 [US3] Implement `web/src/pages/ConfirmEmail.tsx` (states: checking, confirmed, link can't be used, provider unavailable) and the `/confirm-email` route with the title "Confirm your email – {SITE_NAME}". Run T109, T113, T114 and T115–T117 and confirm they pass
- [X] T128 [US3] Implement `web/src/pages/ResetPassword.tsx` (states: empty form, field errors, submitting, sent, wait, provider unavailable) and the `/reset-password` route with the title "Set or reset your password – {SITE_NAME}". Run T111 and confirm it passes
- [X] T129 [US3] Implement `web/src/pages/SetPassword.tsx` (states: checking link, form, field errors, submitting, done, link can't be used, provider unavailable) and the `/set-password` route with the title "Choose your password – {SITE_NAME}". Run T112, T119, T120, T121, T122 and T072 and confirm they pass
- [X] T130 [P] [US3] Write `e2e/a11y/confirm-and-password.a11y.spec.ts` (desktop projects) and confirm it passes: zero axe violations on every `/confirm-email`, `/resend-confirmation`, `/reset-password` and `/set-password` state
- [X] T131 [US3] Write `e2e/mobile/confirm-email.mobile.spec.ts` and confirm it passes: at 360 × 800, `/confirm-email` passes `expectMobileOk` and axe in each state (checking, with the request held back; confirmed; link can't be used, including its links; provider unavailable, with a mocked response)
- [X] T132 [P] [US3] Write `e2e/mobile/resend-confirmation.mobile.spec.ts` and confirm it passes: at 360 × 800, `/resend-confirmation` passes `expectMobileOk` and axe in each state, with a 60-character email in `resend.sent`
- [X] T133 [P] [US3] Write `e2e/mobile/reset-password.mobile.spec.ts` and `e2e/mobile/set-password.mobile.spec.ts`, and confirm they pass: at 360 × 800, every `/reset-password` and `/set-password` state in contracts/ui-routes.md passes `expectMobileOk` and axe, with a 60-character email in `reset.sent`

**Checkpoint**: All three user stories work on their own.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Gates that span every story, backups, credential rotation, the hosted Supabase checks and documentation

- [X] T134 [P] Write `e2e/tests/keyboard-only.spec.ts`: complete quickstart scenarios 1, 5, 7, 10 and 12 with the keyboard only (Tab, Shift+Tab, Enter, Space), asserting visible focus on each step and focus on the error summary or `<h1>` where ui-routes.md says
- [X] T135 [P] Write `scripts/check-no-hover-only.mjs` (part of `npm run lint`): fail on any CSS rule in `web/src` that changes `display`, `visibility`, `opacity` or `content` only under `:hover` without the same rule for `:focus-visible` or `:focus-within` (Principle V)
- [X] T136 Write the coverage guard `e2e/mobile/coverage.spec.ts`: parse the Routes table in `specs/001-member-accounts/contracts/ui-routes.md` and fail if any route and state has no matching `expectMobileOk` label in `e2e/mobile/` or no `expectNoAxeViolations` label in `e2e/a11y/` or `e2e/mobile/`. Confirm it passes with T065, T078, T102–T105, T131, T132 and T133
- [X] T137 [P] Write `api/tests/integration/latency.test.ts`: p95 under 500 ms for `GET /api/me` across 200 requests, and under 1.5 s for `POST /api/sign-in` across 50
- [X] T138 [P] Write `e2e/tests/security/logs-end-to-end.spec.ts` (SC-014). Run sign-up, confirmation, resend, password reset, setting a password, sign-in, sign-out and `GET /api/me` against the local stack while capturing the backend's log output. Assert that the logs contain 0 email addresses, passwords, `token_hash` values, provider tokens, cookie values and `Authorization` values. Also assert that backend responses and Mailpit messages contain 0 passwords and 0 other accounts' emails. Confirm it passes with T050
- [X] T139 [P] Measure SC-002.
  - **Locally**: write `api/tests/integration/email-timing.test.ts`. For 20 sign-ups and 20 resends, spaced to stay under the limits, the time from the request to the message appearing in Mailpit is under 2 minutes for at least 19 of each.
  - **Staging**: write `scripts/email-latency.mjs` (`npm run report:email-latency`). It sends 20 confirmation emails through the hosted project to a staging test inbox, and reads each delivered time from the Resend `email.delivered` webhook events. It fails unless at least 19 arrive within 2 minutes. That uses 20 of Resend's 100 free daily emails, so it runs on a day with no launch traffic.
  - Run the staging part in T145, and record the 95th percentile in `docs/supabase-behaviour.md`.
- [X] T140 [P] Write failing integration tests in `api/tests/integration/credential-rotation.test.ts` (FR-034) against the local stack:
  - after `npm run setup -- --rotate-signing-key` (new key in `supabase/signing_keys.json`, old one removed, stack restarted), every session gets 401;
  - after a new first key is added to `SESSION_ENCRYPTION_KEYS` and the old one removed, old sessions get 401 and new ones work;
  - after `npm run sessions:revoke-all`, every `web_sessions` row and every provider refresh token is gone;
  - after `RATE_LIMIT_SECRET` changes, only the per-address counts reset;
  - no script prints a key or a token.
- [X] T141 Implement credential exposure handling for FR-034:
  - a `--rotate-signing-key` option in `scripts/setup.mjs`;
  - `scripts/revoke-all-sessions.mjs` (`npm run sessions:revoke-all`), which connects with `DATABASE_URL_OWNER` as `postgres`, deletes every row of `account.web_sessions` and `auth.sessions`, and writes counts but no IDs;
  - `docs/credential-rotation.md`, linked from `docs/supabase-setup.md`. For each credential it gives where to replace it, which services to restart, and when to run `sessions:revoke-all` (always after a signing key or session key). The credentials are: the Supabase JWT signing keys (rotate in the dashboard, then revoke the old key), `SESSION_ENCRYPTION_KEYS`, `RATE_LIMIT_SECRET`, each database role password, the Resend API key in Supabase's SMTP settings, `BACKUP_DATABASE_URL`, the backup `age` key pair, the off-site storage credential, and the staging `SUPABASE_ACCESS_TOKEN`.

  Run T140 and confirm it passes
- [X] T142 [P] Write failing tests in `scripts/tests/backup.test.mjs` (FR-037, SC-017), against the local stack with synthetic accounts and a test-only `age` key pair:
  - `scripts/backup-export.mjs` produces one `age`-encrypted file, and no plaintext email from the seed appears in it;
  - decrypted, it holds the `auth`, `account` and `app` schemas and their rows;
  - a `backup_run` audit row is written, and nothing is left on disk unencrypted;
  - `scripts/backup-restore.mjs` restores it into a fresh local stack, and the `auth.users` count equals the count recorded in the export's metadata;
  - a canary account signs in after the restore.
- [ ] T143 Implement the nightly export:
  - `scripts/backup-export.mjs` runs `pg_dump` (Postgres 17 client) of schemas `auth`, `account` and `app`, plus `supabase db dump --role-only`, over `BACKUP_DATABASE_URL`. It streams through `age -R backup/age-recipient.txt`, records the account count in a small metadata file, uploads both to the off-site store under a write-only credential, and writes `backup_run` as `app_owner`.
  - `.github/workflows/backup.yml` runs it on a nightly schedule. It uses GitHub Actions secrets for `BACKUP_DATABASE_URL` and the storage credential, uploads no artifacts, and fails the workflow if any step fails, which notifies the owner.
  - Commit the public key `backup/age-recipient.txt`. The private key is never in the repository or CI.
  - Choose the off-site store (any vendor other than Supabase, with a 30-day lifecycle rule), and record the choice in this file's vendor list and in `docs/supabase-setup.md`.

  Run T142 and confirm it passes
- [X] T144 Implement the restore rehearsal. Write `scripts/backup-restore.mjs` and `.github/workflows/restore-rehearsal.yml` (manual dispatch only). The workflow starts a throwaway local stack inside the runner, downloads the latest export, and decrypts it with the private key, pasted as a one-time masked input for that run. It then restores the export, checks the account count and the canary sign-in, and fails otherwise. The runner is discarded afterwards. Write the steps in `docs/backup-restore.md`, which says a restore is never done on a developer machine
- [ ] T145 Run the staging check against the hosted Supabase project. Apply `docs/supabase-setup.md` first, and wake the project if it has paused. Then run, with the staging values from the secret manager:
  - `test:contract` against the hosted project, all cases including case 20 (the settings comparison);
  - `db/tests/supabase-exposure.test.ts` and `db/tests/hosted-roles-inventory.test.ts`;
  - the T139 staging script.

  Record the results in `docs/supabase-behaviour.md`
- [ ] T146 Before launch, confirm the free-plan settings on the hosted project (spec FR-035, Clarifications 2026-11-28). Record each result in `docs/supabase-behaviour.md`, and take any failure back to the spec owner. Confirm:
  - every row of plan.md "Provider settings" and research.md R-03 marked "Hosted check": link expiry, whether the rate-limit ceilings can be set on the Free plan and are in force, the emails-sent limit with Resend SMTP, custom SMTP, both templates, and the asymmetric signing key;
  - that IP address forwarding is off, and that no session time-box or inactivity timeout is set;
  - the Resend domain's SPF, DKIM and DMARC records, and that the `email.delivered` webhook is live;
  - that sign-in and sign-out work in Safari against staging over https, including the `__Host-session` cookie;
  - that one nightly backup has run, and that T144's rehearsal passes against a staging export, with a canary account created there for this purpose;
  - that T145 passes.
- [X] T147 Update the `README.md` setup section to match the final commands and environment variables, and add a short deployment note that links to `docs/supabase-setup.md`, `docs/credential-rotation.md` and `docs/backup-restore.md` (Principle IV)
- [ ] T148 Run every automated command in quickstart.md from a clean clone and then its manual scenarios (including the VoiceOver or NVDA pass), and put the results in `specs/001-member-accounts/checklists/validation.md` for the pull request
- [ ] T149 In the pull request description, describe four things:
  - the audited path (spec FR-024; plan.md Constitution Check, "Note on the audited path" and "Note on the cleanup job"): the three triggers on `auth.users`, including `disable_signup_password`, and the `app_owner` cleanup policies, including ending expired sessions;
  - the backup export (plan.md "Note on the backup export");
  - the reading of Principle I for Supabase Auth's own `auth` schema (plan.md "Note on the sign-in provider's account store");
  - the backend's session store (`web_sessions`).

  Get the reviewer's explicit acknowledgement of each in the PR, and record it in `specs/001-member-accounts/checklists/validation.md`. The PR doesn't merge without it

---

## Dependencies & Execution Order

### Phase dependencies

- **Setup (Phase 1)**: no dependencies. T004, T005 and T006 come before T014, and T014 before T016. If T016 shows a change from the 2026-11-28 results, it goes back to the spec before Phase 3.
- **Foundational (Phase 2)**:
  - Phase 2 depends on Setup and blocks every story.
  - T037 needs T021–T035.
  - T038 and T039 come before T040 and T041.
  - T044–T049 come before T050.
  - T036 needs T050 and T040.
  - T061 comes before T062.
- **US1 (Phase 3)**: depends on Foundational only. T072's confirmed case also needs US3.
- **US2 (Phase 4)**: depends on Foundational. Its tests use the T064 fixture, which needs US3's backend routes (T123, T125), so build those routes first or alongside. T097 adds the "already signed in" state to `web/src/pages/SignUp.tsx`; if US1 isn't done yet, it creates a minimal page that T075 later fills in.
- **US3 (Phase 5)**: depends on Foundational and US2 (sign-in after setting a password).
- **Polish (Phase 6)**:
  - Polish depends on every story it checks.
  - T140 comes before T141, and T142 before T143 and T144.
  - T145 needs T042, T043, T139 and T038.
  - T146 needs T145 and T144, and comes last before launch.

### Within each story

1. Tests first; run them and confirm they fail.
2. Database and backend routes → web pages and routes.
3. Each implementation task names the tests it must make pass.
4. The 360 px and axe specs come last, once the pages render every state.

### Story completion order

```text
Setup (T016) → Foundational ─┬─> US1 (P1, MVP)
                                         └─> US2 (P1) ──> US3 (P2)
                                                            └──> Polish → T146
```

---

## Parallel Examples

### Foundational

```text
T018, T019                         validation tests
T023 … T029                    database isolation, exposure, matrix, sessions, triggers, cleanup tests
T044 … T049                    backend shell tests
T053, T054, T055   component tests
T063, T064                      e2e helpers
```

### User Story 1

```text
T067, T068, T069 … T073
```

### User Story 2

```text
T079 … T085                           API, page, header, edge-case tests
T086 … T093                          acceptance scenario and sign-out tests
T103, T104, T105            360 px specs after T099
```

### User Story 3

```text
T106 … T114                         API, page, edge-case and token-leakage tests
T115 … T122                          acceptance scenario, squatting and set-password link tests
T130, T132, T133             axe and 360 px specs after T129
```

---

## Implementation Strategy

### MVP first (User Story 1)

1. Phase 1 Setup, including T016. If the local stack's behaviour differs from the 2026-11-28 results, stop and take it back to the spec.
2. Phase 2 Foundational.
3. Phase 3 US1. Stop and validate with quickstart scenarios 1, 2 and 4, plus T078 at 360 px.

### Incremental delivery

1. US1 → people can sign up (MVP).
2. US2 → sign in, and sign out on every device. US1 and US2 together are the smallest useful slice in the spec.
3. US3 → confirmation, the "confirm first" message, resends, and setting a password from the reset email (squatting prevented).
4. Polish → backups and restore rehearsal, credential rotation, the staging check, SC-002 timing, reviewer acknowledgement, keyboard and screen-reader record, final README, and then T146.

### Notes

- Supabase and Resend are named only here and in the code and docs these tasks create: `supabase/`, `docs/supabase-*.md` and the `.env.example` comments. spec.md, plan.md, research.md, data-model.md, quickstart.md and the contracts never name them.
- Constitution gates:
  - Principle I → T023–T029, T043, T149;
  - Principle II → T008, T017, T138, T143;
  - Principle III → T077, T101, T130, T134, T148;
  - Principle IV → T015, T017, T147, T144;
  - Principle V → T063, T065, T066, T078, T102–T105, T131, T132, T133, T135, T136.

---

## Phase 7: Convergence

- [X] T150 Add an always-visible "Send a new confirmation email" link to `/resend-confirmation` in the page links of `web/src/pages/SignIn.tsx`, next to "Set or reset your password" and "Sign up". Today it appears only inside the `signin.notConfirmed` error. Cover it in `web/tests/pages/SignIn.test.tsx`, and check its 44 × 44 px target in `e2e/mobile/sign-in.mobile.spec.ts` per FR-012 (partial)
- [ ] T151 Tell the person to wait when a new confirmation email is refused inside 60 seconds, after a reload and from any page, without revealing whether an unconfirmed account exists. Today `resendConfirmation` in `api/src/sign-in/service.ts` turns every refusal into `{ ok: true }`, so `resend.wait` (contracts/ui-routes.md: "`resendConfirmation` returns `rate_limited`") shows only from the component-state check in `web/src/pages/email-request-page.tsx`. In `api/src/routes/email-requests.ts`, apply a per-email 60-second window, keyed by an HMAC of the normalised email with `RATE_LIMIT_SECRET`, to every request whether or not an account exists. Answer 429 `rate_limited` with `Retry-After`. Keep the key for at most 1 hour, never the email itself. Any new table or row kind gets forced row-level security and its policies in the same migration (Principle I), plus a `db:cleanup` rule. Change the "second request within 60 seconds still gets 202" assertion in `api/tests/integration/email-requests.test.ts` (T107) to a 429 that is byte-identical for existing and unknown emails. Add a reload case to `web/tests/pages/ResendConfirmation.test.tsx` and to `e2e/tests/confirm-email/ac2-4-new-email.spec.ts` per FR-012, Edge: several confirmation emails (partial)
- [ ] T152 Schedule `npm run db:cleanup` hourly in hosted environments. Add `.github/workflows/cleanup.yml` (hourly cron plus manual dispatch, `timeout-minutes` under 60, no artifacts, failure notifies the owner) with `DATABASE_URL_OWNER`, `SESSION_ENCRYPTION_KEYS`, `SIGNIN_URL` and `SIGNIN_PUBLISHABLE_KEY` from GitHub Actions secrets. Name it in `docs/supabase-setup.md` (replacing the "run it from the deployment's scheduler" instruction at line 153) and in `docs/credential-rotation.md`. Run it once against staging and record the `cleanup_run` row in `docs/supabase-behaviour.md`. Then `rate_events` older than 1 hour and `auth_events` older than 90 days are deleted, and expired sessions are ended at the sign-in service per FR-026, FR-027, FR-024 (partial)
- [ ] T153 Complete T149. Open the pull request with its four items (the audited path and cleanup policies, the backup export, the reading of Principle I for the `auth` schema, and `web_sessions`). Get the reviewer's explicit acknowledgement of each, and fill the "Acknowledged by / date" column in `specs/001-member-accounts/checklists/validation.md`. The PR doesn't merge until every row is filled per FR-024, plan: Constitution Check (partial)
- [ ] T154 Run `db/tests/supabase-exposure.test.ts` and `db/tests/hosted-roles-inventory.test.ts` against the hosted staging project (the FR-033 part of T145), with `DATABASE_URL_OWNER` pointing at it. Fix any role missing from the `docs/supabase-setup.md` inventory, and record the results in `docs/supabase-behaviour.md`, replacing "not run" per FR-033 (partial)
- [ ] T155 Run `npm run test:contract` against the hosted staging project, with every case including case 20 (the settings comparison with `supabase/config.toml`), as T145 describes. Then do the T146 free-plan confirmation. Record each result in `docs/supabase-behaviour.md`, and take any failure back to the spec owner instead of changing the code to pass per FR-035 (partial)
- [ ] T156 Complete T143 so the nightly export can succeed:
  - the owner runs `npm run backup:keygen -- <path outside the repo>` and commits only the `age1…` public key to `backup/age-recipient.txt`;
  - choose the off-site store (not Supabase), and record it in this file's vendor list and in `docs/supabase-setup.md`;
  - set `BACKUP_UPLOAD_COMMAND` (Actions variable) and the write-only storage credential (Actions secret);
  - add a 30-day lifecycle rule on the store and document it in `docs/backup-restore.md`;
  - run `.github/workflows/backup.yml` by manual dispatch and confirm that it uploads and writes `backup_run`.

  Then run `npm run test:backup` (T142) and confirm it passes per FR-037 (partial)
- [ ] T157 After T156, create the synthetic canary account in staging and run `.github/workflows/restore-rehearsal.yml` against a staging export. Confirm that the restored `auth.users` count matches the export metadata and that the canary signs in. Record the run in `docs/supabase-behaviour.md`, and how the 29-of-30-nights rate is watched (the backup workflow's run history, and failure notifications) in `docs/backup-restore.md`. Keep `backup.yml`'s `timeout-minutes` at or under 60, so an export is off-site within 1 hour or fails per SC-017 (missing)
- [ ] T158 Run `.github/workflows/ci.yml` from a clean clone on GitHub Actions, with every step including `test:e2e` in `desktop-firefox`, which hasn't run anywhere yet. Fix what fails. Record the run link and the counts per suite in the "Automated" table of `specs/001-member-accounts/checklists/validation.md`, and tick its two "Still to do" items. T159–T173 use this run as their evidence per plan: Testing, T017, T148 (partial)
- [ ] T159 Measure sign-up time. In the T148 manual pass, time at least three people who haven't seen the site, from opening `/sign-up` to `signup.checkEmail`, and record each time in `checklists/validation.md`. All must be under 1 minute. Also add `e2e/tests/timing/sign-up-time.spec.ts`: it types at human speed (`pressSequentially` with a delay) and fails if the flow takes over 60 s per SC-001 (missing)
- [ ] T160 Measure sign-in time the same way: timed manual runs in the T148 pass, from opening `/sign-in` to `signin.success`, recorded in `checklists/validation.md`, all under 15 s. Add `e2e/tests/timing/sign-in-time.spec.ts` with the same human-speed typing, failing over 15 s per SC-003 (missing)
- [ ] T161 Run `api/tests/integration/email-timing.test.ts` in the T158 CI run, and `npm run report:email-latency` against staging (the T139 part of T145). Record the 95th percentile of each in `docs/supabase-behaviour.md` per SC-002 (partial)
- [ ] T162 Have a person (not the implementer) run quickstart.md manual scenarios 1–17 covering AC1.1–AC1.5, AC2.1–AC2.6, AC3.1–AC3.3 and AC4.1–AC4.2 in Chromium or Firefox, and fill the "Manual scenarios" table in `checklists/validation.md` with a result for each acceptance criterion (the manual part of T148) per SC-004 (missing)
- [ ] T163 From the T158 run, record the pass of `api/tests/integration/sign-up.test.ts` and `e2e/tests/sign-up/ac1-3-duplicate.spec.ts` (0 duplicate `account.members` rows, including different case) in `checklists/validation.md` per SC-005 (partial)
- [ ] T164 From the T158 run, record the pass of the byte-identical 401 cases in `api/tests/integration/sign-in.test.ts` and `limits.test.ts`, and of `e2e/tests/sign-in/ac3-3-unregistered-email.spec.ts`, in both desktop browsers, in `checklists/validation.md` per SC-006 (partial)
- [ ] T165 From the T158 run, record zero axe violations in `e2e/a11y/*` and `e2e/mobile/*`, where colour contrast is on, unlike the jsdom tests. Record a pass of `e2e/tests/keyboard-only.spec.ts` in Chromium and Firefox. Do the screen-reader pass (quickstart scenario 18, VoiceOver or NVDA) by hand and record both in `checklists/validation.md` per SC-007 (partial)
- [ ] T166 From the T158 run, record the pass of `e2e/tests/sign-out/every-route.spec.ts`, `ac4-2-back-button.spec.ts` and `other-tabs.spec.ts` (the 2-second limit) in Chromium and Firefox, in `checklists/validation.md` per SC-008 (partial)
- [ ] T167 From the T158 run, record the pass of every `e2e/mobile/*.mobile.spec.ts`, including `coverage.spec.ts` and the failing self-test `helper-selftest.mobile.spec.ts`, in the `mobile-360` project, in `checklists/validation.md` per SC-009 (partial)
- [ ] T168 From the T158 run, record the pass of `db/tests/isolation-matrix.test.ts` in `checklists/validation.md`, with the number of role, table and operation cases it ran and 0 leaks per SC-010 (partial)
- [ ] T169 Record the pass of `api/tests/integration/limits.test.ts` from the T158 run. Run the 150-attempt and 30-request cases against the staging deployment too, from one test address, during the T145 check, and record both in `docs/supabase-behaviour.md` per SC-012 (partial)
- [ ] T170 From the T158 run, record the pass of `api/tests/integration/sign-out.test.ts`, `e2e/tests/sign-out/every-device.spec.ts` and `e2e/tests/security/headers.spec.ts` (nothing copyable in browser storage) in `checklists/validation.md` per SC-013 (partial)
- [ ] T171 From the T158 run, record the pass of `api/tests/integration/log-redaction.test.ts` and `e2e/tests/security/logs-end-to-end.spec.ts` in `checklists/validation.md` per SC-014 (partial)
- [ ] T172 Record the pass of contract cases 9 and 18 and of `e2e/tests/confirm-email/squatting-prevented.spec.ts` from the T158 run. Record contract cases 9 and 18 against the hosted project, from the T155 run, in `docs/supabase-behaviour.md` per SC-015 (partial)
- [ ] T173 From the T158 run, record the pass of `api/tests/integration/session.test.ts`, `db/tests/web-sessions.test.ts` and `db/tests/cleanup.test.ts` (controlled clock, and the provider refresh token refused after cleanup) in `checklists/validation.md` per SC-016 (partial)
