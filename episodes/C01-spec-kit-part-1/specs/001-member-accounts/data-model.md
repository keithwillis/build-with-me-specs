# Data Model: Member Accounts

**Feature**: `001-member-accounts` | **Date**: 2026-11-24 | **Plan**: [plan.md](./plan.md) | **Research**: [research.md](./research.md)

All tables live in the `account` schema in Postgres on the database host. The sign-in provider holds the credential that sign-in checks (the password hash it stores) and the sessions. The site's database holds everything the spec's rules depend on.

## Roles

| Role | Login? | Bypasses RLS? | Owns tables? | Used for |
|------|--------|---------------|--------------|----------|
| `app_owner` | Yes (migrations only) | No | Yes | Running migrations. Never used by the running site. |
| `app_member` | Yes | No | No | Account API requests from a signed-in person. Identity comes from `app.auth_subject` (research R-05). |
| `account_system` | Yes | No | No | Account API steps that run before sign-in (sign-up, confirmation link) and the resend step. Has `EXECUTE` on the `account` functions below and **no table privileges**. |
| `account_fn` | No | No | No | Owner of the `SECURITY DEFINER` functions. Reaches rows only through the column grants and `TO account_fn` policies listed below. |

Every table below has `ENABLE ROW LEVEL SECURITY` **and** `FORCE ROW LEVEL SECURITY`. With no matching policy, access is denied. Each table and its policies are created in the same migration (Principle I).

Helper: `app.current_subject() RETURNS text` returns `nullif(current_setting('app.auth_subject', true), '')`. A policy that compares a column to it with `=` matches no rows when no subject is set, because the comparison is NULL.

---

## Entity: Account (`account.members`)

One row per person who signs up (spec Key Entity "Account").

| Column | Type | Rules |
|--------|------|-------|
| `id` | `uuid` PK | `DEFAULT gen_random_uuid()` |
| `email_normalized` | `text` NOT NULL | `UNIQUE`; `CHECK (email_normalized = lower(btrim(email_normalized)))`; `CHECK (length(email_normalized) <= 254)`. FR-002, SC-005 |
| `auth_subject` | `text` NULL | `UNIQUE`. The sign-in provider's stable user ID. Set straight after the provider user is created, in the same sign-up transaction. |
| `created_at` | `timestamptz` NOT NULL | `DEFAULT now()` |
| `email_confirmed_at` | `timestamptz` NULL | NULL means unconfirmed (account holder). Set means confirmed (member). |

Constraints: `CHECK (email_confirmed_at IS NULL OR auth_subject IS NOT NULL)`.

**No password column.** The password lives only at the sign-in provider (FR-006).

**Grants and policies**

| Role | Grant | Policy |
|------|-------|--------|
| `app_member` | `SELECT (id, email_normalized, created_at, email_confirmed_at)` | `members_self_select`: `FOR SELECT TO app_member USING (auth_subject = app.current_subject())` |
| `app_member` | no `INSERT`, `UPDATE` or `DELETE` | none (denied; nothing in this feature lets a member change their account) |
| `account_fn` | `SELECT (id, email_normalized, auth_subject, email_confirmed_at)` | `members_fn_select`: `FOR SELECT TO account_fn USING (true)`, needed for the duplicate check (FR-003, FR-022) |
| `account_fn` | `INSERT (email_normalized)` | `members_fn_insert`: `WITH CHECK (email_confirmed_at IS NULL AND auth_subject IS NULL)` |
| `account_fn` | `UPDATE (auth_subject, email_confirmed_at)` | `members_fn_update`: `USING (email_confirmed_at IS NULL)`. Rows that are already confirmed can't be changed. |
| `account_fn` | no `DELETE` | none |

**State transitions**

```text
(none) --register_signup--> UNCONFIRMED --complete_confirmation--> CONFIRMED
                                ^   |
                                |   +-- repeat sign-up (FR-022): stays UNCONFIRMED and
                                |       gets a new confirmation that carries a pending password
                                +------ resend (FR-012): stays UNCONFIRMED
```

There is no transition out of CONFIRMED in this feature. Deleting an account comes in feature 04.

---

## Entity: Email confirmation (`account.email_confirmations`)

One row per confirmation email sent (spec Key Entity "Email confirmation").

| Column | Type | Rules |
|--------|------|-------|
| `id` | `uuid` PK | `DEFAULT gen_random_uuid()` |
| `member_id` | `uuid` NOT NULL | FK → `members.id` `ON DELETE CASCADE` |
| `token_hash` | `bytea` NOT NULL | `UNIQUE`. SHA-256 of the 32-byte random token. The raw token is never stored (FR-010). |
| `reason` | `text` NOT NULL | `CHECK (reason IN ('sign_up','resend','repeat_sign_up'))` |
| `pending_password_hash` | `text` NULL | argon2id or bcrypt hash of the newer password (FR-022). `CHECK (pending_password_hash IS NULL OR reason = 'repeat_sign_up')` |
| `sent_at` | `timestamptz` NOT NULL | `DEFAULT now()`. Used for the FR-012 limits. |
| `expires_at` | `timestamptz` NOT NULL | `sent_at + interval '24 hours'` |
| `superseded_at` | `timestamptz` NULL | Set when a newer confirmation is issued for the same member |
| `consumed_at` | `timestamptz` NULL | Set when this link confirms the account |
| `delivery_id` | `text` NULL | ID returned by the email delivery service, used to measure SC-002 |

Constraints:

- `CHECK (pending_password_hash IS NULL OR (consumed_at IS NULL AND superseded_at IS NULL))`. A pending password never outlives its link.
- At most one *active* confirmation per member: a partial unique index on `(member_id) WHERE consumed_at IS NULL AND superseded_at IS NULL`.

Index: `(member_id, sent_at DESC)` for the rate-limit count.

**Grants and policies**

| Role | Access |
|------|--------|
| `app_member` | **None.** No grants and no policies. Members never read token or password hashes, not even their own. |
| `account_fn` | `SELECT, INSERT`, and `UPDATE (superseded_at, consumed_at, pending_password_hash, delivery_id)`, with policies `FOR SELECT/INSERT/UPDATE TO account_fn USING (true) WITH CHECK (true)`. No `DELETE` (the cleanup job runs as `app_owner`; see below). |

**State transitions**

```text
ACTIVE --opened while account unconfirmed--> CONSUMED   (account becomes CONFIRMED)
ACTIVE --newer confirmation issued---------> SUPERSEDED (pending_password_hash cleared)
ACTIVE --now() > expires_at----------------> EXPIRED    (derived, not stored; pending hash cleared by cleanup)
```

**Validation rules (from the spec)**

- Limits on sending (FR-012): a new row for a member is refused if any row for that member has `sent_at > now() - 60s`, or if there are 5 or more with `sent_at > now() - 1h`. This applies to `resend` and `repeat_sign_up`. The first `sign_up` row is always allowed.
- Outcome order when a link is opened: see research R-09.

---

## Entity: Auth event (`account.auth_events`)

An audit trail and the sign-up rate-limit source. It is not a spec entity but supports FR-016 in local mode, research R-10, and the audited cross-account path in research R-06.

| Column | Type | Rules |
|--------|------|-------|
| `id` | `bigint` PK | `GENERATED ALWAYS AS IDENTITY` |
| `occurred_at` | `timestamptz` NOT NULL | `DEFAULT now()` |
| `event_type` | `text` NOT NULL | `CHECK` in (`signup_created`, `signup_duplicate`, `signup_rate_limited`, `confirmation_issued`, `confirmation_rate_limited`, `confirmation_consumed`, `confirmation_already_confirmed`, `confirmation_unusable`, `password_replaced`) |
| `member_id` | `uuid` NULL | FK → `members.id` `ON DELETE SET NULL` |
| `client_hash` | `text` NULL | HMAC-SHA-256 of the client network address, keyed with `RATE_LIMIT_SECRET`. Cleared after 24 hours. |

There are no free-text or JSON columns, so emails, passwords and tokens can't end up in this table (FR-021).

**Grants and policies**

| Role | Access |
|------|--------|
| `app_member` | None |
| `account_fn` | `INSERT` with `WITH CHECK (true)`; `SELECT (event_type, occurred_at, client_hash)` with `USING (true)` for the sign-up rate-limit count |

Retention: rows older than 90 days are deleted, and `client_hash` is set to NULL after 24 hours. Both happen in `npm run db:cleanup`, which runs as `app_owner` and is the only scheduled admin task.

---

## Entity: Signed-in session

This entity is **held by the sign-in provider, not stored in the site's database** (spec Key Entity "Signed-in session"). The site sees it only as:

- a short-lived access token (JWT) with `sub` = `members.auth_subject`, verified on every account API call (research R-05);
- a refresh token that the provider SDK manages, with a 30-day idle expiry (provider criterion P9), revoked on sign-out (FR-017) and when FR-022 replaces the password (research R-08).

---

## Functions (the only path `account_system` has)

All are in schema `account`. They are `SECURITY DEFINER`, owned by `account_fn`, with `SET search_path = account, pg_temp`. Only `account_system` has `EXECUTE`, which is revoked from `PUBLIC`. Every function writes an `auth_events` row. None returns another account's email or any personal data. The account API supplies the hashes (password hash, token hash), so plain-text secrets never enter SQL.

| Function | Input | Returns | Notes |
|----------|-------|---------|-------|
| `register_signup(email_normalized text, client_hash text)` | | `(outcome text, member_id uuid)`, where outcome ∈ `created`, `duplicate_unconfirmed`, `duplicate_confirmed`, `rate_limited` | `INSERT … ON CONFLICT (email_normalized) DO NOTHING`, then classifies the result. The account API turns both `duplicate_*` outcomes into the same response (FR-003). |
| `attach_auth_subject(member_id uuid, auth_subject text)` | | `void` | Only when `auth_subject IS NULL`. Called in the same transaction as `register_signup`, after the provider user is created. |
| `issue_confirmation(member_id uuid, reason text, token_hash bytea, pending_password_hash text)` | | `(outcome text, confirmation_id uuid, retry_after_seconds int)`, where outcome ∈ `issued`, `rate_limited`, `already_confirmed` | Supersedes earlier active rows for the member and clears their pending hashes. Applies the FR-012 limits. |
| `issue_confirmation_for_subject(auth_subject text, token_hash bytea)` | | same as above | Resend from the notice. The account API passes the verified token subject, never a value from the request body. |
| `record_delivery(confirmation_id uuid, delivery_id text)` | | `void` | |
| `begin_confirmation(token_hash bytea)` | | `(outcome text, confirmation_id uuid, member_id uuid, auth_subject text, pending_password_hash text)`, where outcome ∈ `confirmable`, `already_confirmed`, `unusable` | Locks the row with `SELECT … FOR UPDATE`. Follows the outcome order in research R-09. |
| `complete_confirmation(confirmation_id uuid)` | | `void` | Sets `consumed_at`, sets `members.email_confirmed_at = now()`, and clears `pending_password_hash`. Called only after the provider calls succeed (research R-08). |

---

## Dev-only: local sign-in emulator (`local_signin` schema)

This schema is created by `db/dev-migrations/` only, and only when `SIGNIN_PROVIDER=local` (research R-04). It is never deployed.

| Table | Purpose |
|-------|---------|
| `local_signin.users` | `subject uuid PK`, `email text UNIQUE`, `password_hash text` (argon2id), `email_verified bool` |
| `local_signin.refresh_tokens` | `token_hash bytea PK`, `subject`, `last_used_at`, `revoked_at`; idle expiry of 30 days |
| `local_signin.failed_attempts` | `email text`, `attempted_at`; 10 failures in 15 minutes pauses sign-in for that email for 15 minutes (FR-016) |

The emulator connects as a separate dev role, `local_signin_svc`, which has privileges on this schema only.

---

## Requirement traceability

| Requirement | Where it is enforced |
|-------------|----------------------|
| FR-002, SC-005 | `members.email_normalized` UNIQUE + CHECK |
| FR-003 | `register_signup` outcome mapping, plus the account API's single response |
| FR-006, FR-021 | No password columns; only hashes; `auth_events` has no free text |
| FR-007–FR-010 | `email_confirmations`, `begin_confirmation`, `complete_confirmation` |
| FR-011, FR-013 | `members.email_confirmed_at`, read by `GET /api/me` |
| FR-012 | `issue_confirmation*` limit check |
| FR-019, Principle I | `members_self_select` policy; no `app_member` access to the other tables |
| FR-022 | `pending_password_hash` lifecycle and its CHECK constraints |
