# Contract: `SignInService` interface

**Feature**: `001-member-accounts` | Research: R-01–R-04, R-09–R-11, R-17 | Revised 2026-11-28 (backend for frontend)

This is the only boundary between the site and the sign-in provider. Since the second 2026-11-28 revision it lives **only on the server**, inside the backend (`api/src/sign-in/service.ts`). The browser never calls the provider and never sees its tokens (spec FR-028).

It runs in two environments, which differ only in their URL and keys:

- **local**: the provider's local stack (research R-04), for local runs and CI;
- **hosted**: the provider's hosted project, for staging and production.

The backend calls the provider's auth REST API with the **publishable key only**. It holds no secret or admin key. **Every case below must pass in both environments** (spec FR-035).

## `SignInService` (`api/src/sign-in/service.ts`)

| Method | Behaviour | Spec |
|--------|-----------|------|
| `signUp(email, password): Promise<SignUpResult>` | Normalises the email and calls sign-up with the redirect `{SITE_URL}/confirm-email`. Returns `{ ok: true }` for a new email, for `user_already_exists` and for `over_email_send_rate_limit`, never telling them apart. Returns `{ ok: false, reason: 'unavailable' }` for an outage. | FR-001, FR-003, FR-005 |
| `signIn(email, password): Promise<SignInResult>` | Password grant. Returns `{ ok: true, tokens }`, or `{ ok: false, reason }` where `reason` is one of: `'invalid_credentials'` (wrong password, unknown email, or the provider's own 429); `'email_not_confirmed'` (only the provider's `email_not_confirmed` error, which needs the correct password); `'unavailable'`. | FR-011, FR-014, FR-015, SC-006 |
| `refresh(refreshToken): Promise<RefreshResult>` | Refresh grant. Returns `{ ok: true, tokens }` with the rotated pair, `{ ok: false, reason: 'refused' }` if the provider refuses the token (the backend then deletes the session), or `unavailable`. | FR-027, FR-031 |
| `signOut(accessToken, scope: 'global' \| 'local' \| 'others'): Promise<void>` | Provider logout with that scope. `global` is used for sign-out (every device), `local` for ending an expired or verify session, and `others` after setting a password. A 401, 403 or 404 counts as done. It throws `Unavailable` on an outage. | FR-017, FR-027, FR-036 |
| `resendConfirmation(email): Promise<RequestResult>` | Sign-up resend. `{ ok: true }` whether or not an unconfirmed account exists, including for `over_email_send_rate_limit`. Otherwise `unavailable`. | FR-012 |
| `confirmEmail(tokenHash): Promise<ConfirmResult>` | Verifies `token_hash` with type `signup`. On success it signs the returned session out with `local` scope, requests a reset email for the confirmed address, and returns `{ ok: true, email }`. It never returns the tokens. Any refusal returns `{ ok: false, reason: 'unusable' }`. | FR-007–FR-010, SC-015 |
| `requestPasswordReset(email): Promise<RequestResult>` | Recover, with the redirect `{SITE_URL}/set-password`. `{ ok: true }` whether or not an account exists. Otherwise `unavailable`. | FR-036 |
| `setPassword(tokenHash, password): Promise<SetPasswordResult>` | Verifies `token_hash` with type `recovery`, saves the password, then calls `signOut(…, 'others')`. Returns `{ ok: true, tokens }` for the new web session. An invalid link returns `unusable` and changes nothing. A refused password returns `weak_password`. Otherwise `unavailable`. | FR-029, FR-036 |
| `verifyAccessToken(jwt): Promise<{ subject }>` | Checks the signature against the provider's key set, plus issuer, audience and expiry. Throws on any failure, including when the key set can't be fetched within 3 seconds. | Principle I, FR-031 |

Invariants:

- Tokens never leave the backend. They are kept only encrypted in `account.web_sessions` (data-model.md).
- No method logs a password, a token, a `token_hash` or an email address (FR-021).
- The backend sends no `Sb-Forwarded-For` header. That header needs the provider's secret key, which the site doesn't hold. The backend applies the per-address limits itself (research R-10).

## Contract test cases (local stack and hosted)

**Provider behaviours the docs don't state.** All of these passed on the local stack on 2026-11-28 (research R-03). They still run first, in CI and in the hosted check, because a provider upgrade could change them.

1. Sign-up for a confirmed email returns `422 user_already_exists` from the provider. `signUp` returns `{ ok: true }`, no email is sent, and the account's password is unchanged (FR-003, AC1.3, AC1.4).
2. Sign-up for an unconfirmed email returns `200` more than 60 seconds after the last email, and sends a new link without changing the password. Within 60 seconds it returns `429 over_email_send_rate_limit`. `signUp` returns `{ ok: true }` either way (FR-003).
3. Unconfirmed sign-in returns `email_not_confirmed` with the correct password, and `invalid_credentials` with a wrong one, the same as for an unknown email (FR-011, FR-015).
4. After a newer link is sent, the older one returns `unusable` (FR-012).
5. A used link returns `unusable`, and so does a link older than 1 hour. The hour is checked hosted, or with the test-admin fixture locally (FR-008, FR-009).
6. `confirmEmail` with a valid link returns `{ ok: true, email }` and no tokens. `members.email_confirmed_at` is set, and a "Set your password" email arrives (FR-007, FR-024).
7. The provider refuses a 7-character password (`weak_password`) and a 73-character one (`validation_failed`) (FR-004).
8. Deleting a user's rows from the provider's session table, as the owner role, makes that user's refresh tokens fail (FR-034).
9. After any confirmation link is opened, `signIn` with the sign-up password returns `invalid_credentials`, and a `signup_password_disabled` row exists. This is checked for links from sign-up, a repeat sign-up and a resend (FR-007, FR-012, SC-015).
10. After a recovery link is verified, the password can be saved. A `signOut(…, 'others')` then makes every other refresh token for the account fail, while the current one still refreshes (FR-036).
11. Presenting an already-used refresh token is refused (`refresh_token_already_used`), but the session isn't ended. This is recorded only: nothing relies on it (FR-027).

**Settings and service behaviour**:

12. An issued access token has `exp − iat = 900`, `alg` ES256, and `sub` equal to the provider user ID and `members.auth_subject` (FR-027, R-05).
13. A wrong password and an unknown email give identical `SignInResult` values (SC-006).
14. After `signOut(…, 'global')`, a refresh token from a second sign-in, standing in for another device, is refused (FR-017, SC-013).
15. `verifyAccessToken` rejects tampered, expired, wrong-issuer and wrong-audience tokens, and throws when the key set can't be fetched or takes longer than 3 seconds (FR-031).
16. Both emails come from the committed templates, with `{SITE_URL}/confirm-email#token_hash=…&type=signup` and `{SITE_URL}/set-password#token_hash=…&type=recovery` (FR-032). Locally they arrive in the local stack's Mailpit.
17. `setPassword` returns tokens. The new password signs in, the sign-up password doesn't, and every refresh token issued before it is refused (FR-029, FR-036, SC-015).
18. The squatter case end to end. Person A signs up with B's address. B either signs up again or asks for a resend, opens the newest link, and sets a password from the reset email. At every step A's password gets `email_not_confirmed` or `invalid_credentials` (SC-015).
19. `requestPasswordReset` for an unknown email returns `{ ok: true }` and sends nothing (FR-036).
20. The settings comparison, run hosted only. Every row of plan.md "Provider settings" has the same value in `config.toml` and in the hosted project's Auth config, including the site-wide rate-limit ceilings (FR-035).

## Configuration (names only; values are in `.env`, never committed, per Principle II)

| Variable | Used by | Notes |
|----------|---------|-------|
| `SIGNIN_URL` | api | The provider's base URL (local stack or hosted) |
| `SIGNIN_PUBLISHABLE_KEY` | api | Public key. It isn't a secret, but it is no longer sent to the browser |
| `SIGNIN_ISSUER` | api | Token issuer URL |
| `SIGNIN_AUDIENCE` | api | Expected token audience |
