# Data Model: Member Accounts

**Feature**: `001-member-accounts` | **Date**: 2026-11-24, revised 2026-11-28 (twice) | **Plan**: [plan.md](./plan.md) | **Research**: [research.md](./research.md)

The site's tables live in the `account` schema in Postgres on the database host. The sign-in provider keeps its own account store in its own schema in the same database: users, password hashes, confirmation secrets and sessions. The provider manages that schema, and the site never migrates or queries it, except for the three triggers below (research R-06; spec FR-007, FR-024). Its exact schema and table names are given in tasks.md.

## Roles

| Role | Login? | Bypasses RLS? | Owns tables? | Used for |
|------|--------|---------------|--------------|----------|
| `app_owner` | Yes (migrations, cleanup and backup audit only) | No | Yes | Running migrations, the audited cleanup job (`npm run db:cleanup`), and writing the `backup_run` audit row. Never used by the running site. Because every table has `FORCE ROW LEVEL SECURITY`, it reaches rows only through the `TO app_owner` cleanup policies below. |
| `app_member` | Yes | No | No | Every request the backend makes for a visitor (research R-05, R-17). Identity comes from `app.auth_subject`, and the session row from `app.session_hash`. |
| `account_fn` | No | No | No | Owner of the three `SECURITY DEFINER` trigger functions (spec FR-024). Reaches the site's rows only through the column grants and `TO account_fn` policies listed below. Its only effect on the provider's store is changing the row being confirmed, inside a `BEFORE` trigger (see below). |

The `account_system` role is removed (revision 2026-11-28): the backend runs no step that crosses accounts.

**The nightly backup export** (spec FR-037, research R-18) connects as the database host's owner role (`postgres`), because it must read the provider's schema as well as the site's. It is an audited admin task (Principle I): it never serves a request, and each run writes a `backup_run` row through `app_owner`. For it, and for `npm run sessions:revoke-all` (FR-034), `postgres` is granted `USAGE` on `account` and `app`, `SELECT` on every `account` table and `DELETE` on `account.web_sessions` (migration 010). `postgres` already bypasses row-level security.

**The database host's built-in roles** (listed in tasks.md) MUST have no privileges on schemas `account` and `app`, and the host's generated data API MUST NOT expose them (spec FR-033). The sign-in provider's own service role owns the provider's schema. It never reads or writes the site's tables, except through the sync triggers, which run as `account_fn`.

Every table below has `ENABLE ROW LEVEL SECURITY` **and** `FORCE ROW LEVEL SECURITY`. With no matching policy, access is denied. Each table and its policies are created in the same migration (Principle I).

Helpers:

- `app.current_subject() RETURNS text` returns `nullif(current_setting('app.auth_subject', true), '')`.
- `app.current_session_hash() RETURNS bytea` returns `decode(nullif(current_setting('app.session_hash', true), ''), 'hex')`.
- `app.current_client_hash() RETURNS text` returns `nullif(current_setting('app.client_hash', true), '')`.

A policy that compares a column to one of them with `=` matches no rows when the setting isn't set, because the comparison is NULL.

---

## Entity: Account (`account.members`)

One row per person who signs up (spec Key Entity "Account"): the site's copy of the provider's user. The table is called `members` for brevity, but it holds both unconfirmed account holders and confirmed members, as the spec defines them. Only confirmed members can sign in (spec FR-011), so in practice `app_member` only ever serves confirmed rows.

| Column | Type | Rules |
|--------|------|-------|
| `id` | `uuid` PK | `DEFAULT gen_random_uuid()` |
| `email_normalized` | `text` NOT NULL | `UNIQUE`; `CHECK (email_normalized = lower(btrim(email_normalized)))`; `CHECK (length(email_normalized) <= 254)`. FR-002, SC-005 |
| `auth_subject` | `text` NOT NULL | `UNIQUE`. The sign-in provider's stable user ID, written by the create trigger. |
| `created_at` | `timestamptz` NOT NULL | `DEFAULT now()` |
| `email_confirmed_at` | `timestamptz` NULL | NULL means unconfirmed (account holder). Set means confirmed (member). Copied from the provider by the confirm trigger. |

**No password column.** The password lives only at the sign-in provider (FR-006).

**Grants and policies**

| Role | Grant | Policy |
|------|-------|--------|
| `app_member` | `SELECT (id, email_normalized, created_at, email_confirmed_at)` | `members_self_select`: `FOR SELECT TO app_member USING (auth_subject = app.current_subject())` |
| `app_member` | no `INSERT`, `UPDATE` or `DELETE` | none (denied; nothing in this feature lets a member change their account) |
| `account_fn` | `SELECT (id, auth_subject, email_confirmed_at)` | `members_fn_select`: `FOR SELECT TO account_fn USING (email_confirmed_at IS NULL)`, needed only to find the unconfirmed row to update. `id` is readable so each audit row names its member (implementation note, 2026-11-28). |
| `account_fn` | `INSERT (email_normalized, auth_subject)` | `members_fn_insert`: `WITH CHECK (email_confirmed_at IS NULL AND auth_subject IS NOT NULL)` |
| `account_fn` | `UPDATE (email_confirmed_at)` | `members_fn_update`: `USING (email_confirmed_at IS NULL AND auth_subject = nullif(current_setting('account.confirming_subject', true), '')) WITH CHECK (email_confirmed_at IS NOT NULL)`. Rows that are already confirmed can't be changed, and a confirmation can't be cleared. *Implementation note (2026-11-28)*: `sync_member_confirmed` sets the transaction-local `account.confirming_subject` to the user being confirmed and updates with no `WHERE` clause, because an `UPDATE … WHERE` would also check the confirmed new row against `members_fn_select`, which shows only unconfirmed rows. The update therefore reaches only that one row. |
| `account_fn` | no `DELETE` | none |
| `app_owner` | keeps its owner privileges | none. Postgres runs the foreign-key checks of `auth_events` and `web_sessions` as this table's owner, so they can't be revoked. With no `TO app_owner` policy and row-level security forced, `app_owner` still reads and changes 0 rows (implementation note, 2026-11-28). |

**State transitions**

```text
(none) --provider creates user (sync_member_created)--> UNCONFIRMED
UNCONFIRMED --provider confirms email (disable_signup_password, then sync_member_confirmed)--> CONFIRMED, no usable password
CONFIRMED, no usable password --password set from a reset email (provider)--> CONFIRMED, password set by the address owner
```

The password state lives only at the provider, not in `members`. A confirmed account can't be signed into until its password is set from a password reset email (spec FR-007, FR-036).

A repeat sign-up or a resend changes nothing here (spec FR-003, FR-012). There is no transition out of CONFIRMED in this feature. Deleting an account comes in feature 04.

---

## Sync triggers (the audited path, spec FR-024)

All three functions are in schema `account`. They are `SECURITY DEFINER`, owned by `account_fn`, with `SET search_path = account, pg_temp`. `EXECUTE` is revoked from `PUBLIC` and granted to no role, so they run only as triggers. They return nothing to any caller and write one `auth_events` row per run. The triggers are created on the provider's user table by a migration run as the database host's owner role, because only it can attach triggers to the provider's schema.

| Function | Trigger | What it does |
|----------|---------|--------------|
| `sync_member_created()` | `AFTER INSERT` on the provider's user table, `FOR EACH ROW` | Inserts `(lower(btrim(NEW.email)), NEW.id::text)` into `members`, then writes `member_created`. If the provider inserts a user that is already confirmed (for example if "confirm email" were switched off), `members_fn_insert` refuses the row. The trigger then fails and so does the sign-up, which fails closed. |
| `disable_signup_password()` | `BEFORE UPDATE OF email_confirmed_at` on the provider's user table, `FOR EACH ROW WHEN (OLD.email_confirmed_at IS NULL AND NEW.email_confirmed_at IS NOT NULL)` | Spec FR-007 (added 2026-11-28). It sets the row's stored password hash (`NEW.encrypted_password` at the provider) to an empty string, which matches no password, so the password entered at sign-up stops working in the same transaction that confirms the email. It writes `signup_password_disabled`. It changes nothing else, and it doesn't touch any other row. It needs no table privilege, because it only changes `NEW`. On the local stack on 2026-11-28, the provider refused password sign-in for an empty hash, and a password set afterwards from a reset email worked (research R-03). Contract cases 9 and 10 keep checking both. |
| `sync_member_confirmed()` | `AFTER UPDATE OF email_confirmed_at` on the provider's user table, `FOR EACH ROW WHEN (OLD.email_confirmed_at IS NULL AND NEW.email_confirmed_at IS NOT NULL)` | Sets `email_confirmed_at = NEW.email_confirmed_at` on the unconfirmed `members` row whose `auth_subject = NEW.id::text`, then writes `member_confirmed`. If no unconfirmed row matches, it changes nothing and writes `member_confirm_unmatched`. |

---

## Entity: Auth event (`account.auth_events`)

The audit trail for the sync triggers and the cleanup job (spec Key Entity "Audit record", FR-024).

| Column | Type | Rules |
|--------|------|-------|
| `id` | `bigint` PK | `GENERATED ALWAYS AS IDENTITY` |
| `occurred_at` | `timestamptz` NOT NULL | `DEFAULT now()` |
| `event_type` | `text` NOT NULL | `CHECK` in (`member_created`, `member_confirmed`, `member_confirm_unmatched`, `signup_password_disabled`, `session_expired`, `cleanup_run`, `backup_run`) |
| `member_id` | `uuid` NULL | FK → `members.id` `ON DELETE SET NULL` |

There are no free-text, JSON or network-address columns, so emails, passwords, tokens and addresses can't end up in this table (FR-021, FR-024).

**Grants and policies**

| Role | Access |
|------|--------|
| `app_member` | None |
| `account_fn` | `INSERT (event_type, member_id)` with `events_fn_insert` `WITH CHECK (event_type IN ('member_created', 'member_confirmed', 'member_confirm_unmatched', 'signup_password_disabled'))`. No `SELECT`. |
| `app_owner` (cleanup only) | `SELECT (id, occurred_at, member_id)` and `UPDATE (member_id)`, the last two only for the `ON DELETE SET NULL` action, which Postgres runs as this table's owner (migration 009; no `UPDATE` policy, so its own updates reach 0 rows); `SELECT (id, occurred_at)` with `events_cleanup_select` `USING (occurred_at < now() - interval '90 days')`; `DELETE` with `events_cleanup_delete` `USING (occurred_at < now() - interval '90 days')`; `INSERT (event_type, member_id)` with `events_cleanup_insert` `WITH CHECK ((event_type IN ('cleanup_run', 'backup_run') AND member_id IS NULL) OR event_type = 'session_expired')` |

Retention: rows older than 90 days are deleted by `npm run db:cleanup`. It runs as `app_owner` through the cleanup policies above. Each run writes one `cleanup_run` row, plus one `session_expired` row per session it ends, so the task is audited. The nightly export writes one `backup_run` row.

Test fixtures that need states the triggers can't produce use a local-only test connection as the local stack's database superuser (`DATABASE_URL_TEST_ADMIN`). It is never set in hosted environments and never used by the running site.

---

## Entity: Web session (`account.web_sessions`)

*Added 2026-11-28 (spec FR-027, FR-028, research R-17).* There is one row per signed-in browser. The backend holds the provider's credentials here, and the browser holds only the cookie.

| Column | Type | Rules |
|--------|------|-------|
| `id` | `uuid` PK | `DEFAULT gen_random_uuid()` |
| `session_hash` | `bytea` NOT NULL | `UNIQUE`. SHA-256 of the 32-byte random cookie value. The cookie value itself is never stored. |
| `auth_subject` | `text` NOT NULL | The provider user ID, from the verified access token. FK → `members.auth_subject` `ON DELETE CASCADE` |
| `access_token_enc` | `bytea` NOT NULL | AES-256-GCM ciphertext (nonce ‖ ciphertext ‖ tag) of the provider access token |
| `refresh_token_enc` | `bytea` NOT NULL | The same for the provider refresh token, replaced on every refresh |
| `key_id` | `text` NOT NULL | Which `SESSION_ENCRYPTION_KEY` encrypted the row (rotation, FR-034) |
| `created_at` | `timestamptz` NOT NULL | `DEFAULT now()`. Absolute limit: 30 days |
| `last_seen_at` | `timestamptz` NOT NULL | `DEFAULT now()`. Updated at most once a minute. Idle limit: 7 days |

Constraint: `CHECK (last_seen_at >= created_at)`.

**Grants and policies**

| Role | Grant | Policy |
|------|-------|--------|
| `app_member` | `SELECT`, `UPDATE (access_token_enc, refresh_token_enc, key_id, last_seen_at)` | `sessions_own_select` and `sessions_own_update`: `USING (session_hash = app.current_session_hash() AND last_seen_at > now() - interval '7 days' AND created_at > now() - interval '30 days')`, and the update also has `WITH CHECK (session_hash = app.current_session_hash())`. Only the row matching the presented cookie is visible, and only within its limits. |
| `app_member` | `INSERT` | `sessions_own_insert`: `WITH CHECK (session_hash = app.current_session_hash() AND auth_subject = app.current_subject())`. The backend sets both settings from the new cookie and the verified token. |
| `app_member` | `DELETE` | `sessions_own_delete`: `USING (session_hash = app.current_session_hash() OR auth_subject = app.current_subject())`. The first condition ends this session. The second ends every session of the verified owner, for sign-out on every device (FR-017) and for setting a password (FR-036, which keeps the new one). |
| `app_owner` (cleanup only) | `SELECT (id, auth_subject, access_token_enc, refresh_token_enc, key_id)`, `DELETE` | `sessions_cleanup_select` and `sessions_cleanup_delete`: `USING (last_seen_at <= now() - interval '7 days' OR created_at <= now() - interval '30 days')`. The job reaches only expired rows, ends each at the provider (refresh, then logout with `local` scope), deletes it and writes `session_expired`. |

**State transitions**

```text
(none) --sign-in or password set--> ACTIVE --request carrying the cookie--> ACTIVE (last_seen_at moves)
ACTIVE --sign-out on any device--> (deleted, every row of that subject)
ACTIVE --7 days idle or 30 days old--> EXPIRED (invisible to app_member) --cleanup--> (ended at provider, deleted)
ACTIVE --provider refuses refresh--> (deleted)
```

---

## Entity: Rate event (`account.rate_events`)

*Added 2026-11-28 (spec FR-016, FR-026, research R-10).* One row per counted request from a visitor network address. It holds no member data.

| Column | Type | Rules |
|--------|------|-------|
| `id` | `bigint` PK | `GENERATED ALWAYS AS IDENTITY` |
| `client_hash` | `text` NOT NULL | HMAC-SHA-256 of the visitor address, keyed with `RATE_LIMIT_SECRET` |
| `bucket` | `text` NOT NULL | `CHECK (bucket IN ('sign_in', 'email_request'))`. `email_request` covers sign-up, resend and reset requests |
| `occurred_at` | `timestamptz` NOT NULL | `DEFAULT now()` |

Index: `(client_hash, bucket, occurred_at DESC)`.

**Grants and policies**

| Role | Access |
|------|--------|
| `app_member` | `INSERT` and `SELECT (bucket, occurred_at)` with `rate_own_insert` and `rate_own_select`, `USING` / `WITH CHECK (client_hash = app.current_client_hash())`. The backend can count only the address of the request in hand. |
| `app_owner` (cleanup only) | `DELETE` with `rate_cleanup_delete` `USING (occurred_at < now() - interval '1 hour')` |

---

## Entity: Email confirmation

This entity is **held by the sign-in provider, not stored in the site's tables** (spec Key Entity "Email confirmation"). The provider creates, stores, checks and expires the secret (1 hour). The site sees it only as the `token_hash` in the link fragment. The confirmation page posts it to the backend, which calls the provider's verify (research R-09). The backend then signs out the provider session that verify creates, keeps no web session for it, and asks the provider to send a password reset email (spec FR-007).

---

## Entity: Password reset link

*Added 2026-11-28.* This entity is **held by the sign-in provider, not stored in the site's tables** (spec Key Entity "Password reset link", FR-036). The provider sends it from the committed recovery template, with `token_hash` in the fragment of `{SITE_URL}/set-password`. It expires after 1 hour, and only the newest works. The set-password page posts it with the new password to the backend. The backend verifies it (type `recovery`), saves the password, and ends every other session for the account: at the provider with `others` scope, and on the site by deleting every other `web_sessions` row for the subject. It then creates a web session for this browser.

---

## Entity: Signed-in session

*Changed 2026-11-28.* A signed-in session is a `web_sessions` row (above) plus the provider session whose credentials that row holds (spec Key Entity "Signed-in session"):

- a short-lived access token (JWT) with `sub` = `members.auth_subject`, verified on every request (research R-05). It expires 900 seconds after it is issued (spec FR-027);
- a refresh token, replaced on every refresh. The provider gives it no expiry on the free plan. Reuse of an old one is refused, but doesn't end the session (research R-03), so nothing relies on that.

Neither token ever reaches the browser (spec FR-028). To end every session after a credential exposure, two things are deleted: every `web_sessions` row (as the database host's owner role), and every row in the provider's session table (spec FR-034, tasks.md).

---

## Requirement traceability

| Requirement | Where it is enforced |
|-------------|----------------------|
| FR-002, SC-005 | `members.email_normalized` UNIQUE + CHECK, plus the provider's own unique email |
| FR-003, FR-008–FR-012 | The sign-in provider (research R-02, R-08, R-09, R-10); the `members` state changes only through the triggers |
| FR-007, SC-015 | `disable_signup_password` in the confirming transaction; the backend ends the verify session and requests the reset email |
| FR-036 | The provider's recovery flow; logout with `others` scope and deletion of the other `web_sessions` rows after the password is saved |
| FR-006, FR-021 | No password columns; `auth_events` has no free text |
| FR-011, FR-013 | The provider refuses sign-in until confirmed; `members.email_confirmed_at` copied by `sync_member_confirmed` |
| FR-019, Principle I, SC-010 | `members_self_select` policy; no `app_member` access to `auth_events`; `app.current_subject()` turns an empty subject into NULL, and a subject for no account matches no row; built-in host roles have no privileges |
| FR-024 | `account_fn` trigger functions (including the one write to the provider's store, `disable_signup_password`) with no `EXECUTE` grant, column-limited policies (no delete, confirmed rows unchangeable, no pre-confirmed insert), one `auth_events` row per run; cleanup limited to rows older than 90 days |
| FR-017, FR-027, FR-028, FR-029, SC-013, SC-016 | `web_sessions` policies (own row only, 7-day and 30-day limits in `USING`, delete-all for the verified subject); cleanup of expired rows at the provider |
| FR-016, FR-026 | `rate_events`, countable only for the request's own `client_hash` |
| FR-034 | `key_id` for re-encryption; deleting all `web_sessions` and provider sessions |
| FR-037 | `backup_run` audit row; the export connection is the owner role, used only by the nightly job |
| FR-033 | Revoked privileges and data API exposure settings for the built-in roles (tasks.md) |
