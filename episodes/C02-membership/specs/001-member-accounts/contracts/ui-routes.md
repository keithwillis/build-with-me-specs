# Contract: Pages, Messages and Emails

**Feature**: `001-member-accounts` | Spec: FR-003 to FR-020 | Research: R-09, R-11, R-12 | Revised 2026-11-28 (twice)

This is the user-facing contract. End-to-end tests assert this exact wording, so any change to it is a contract change. Every route and state listed here gets an axe-core check in CI (Principle III, SC-007).

## Routes

| Route | Who can open it | States, each checked by axe |
|-------|-----------------|------------------------------|
| `/` | Everyone | Signed out (header shows "Sign in" and "Sign up"); signed in (header shows the email and "Sign out") |
| `/sign-up` | Everyone | Empty form; field errors; error summary; submitting; check-your-email; rate limited; provider unavailable; **already signed in** (no form, just a message and a link home) |
| `/sign-in` | Everyone | Empty form; field errors; invalid credentials; email not confirmed; provider unavailable; submitting; **already signed in**. Has a "Set or reset your password" link to `/reset-password` |
| `/resend-confirmation` | Everyone | Empty form; field errors; submitting; sent; wait; provider unavailable |
| `/confirm-email` | Everyone | Checking; confirmed (with "check your email to set your password"); link can't be used; provider unavailable |
| `/reset-password` | Everyone | Empty form; field errors; submitting; sent; wait; provider unavailable *(added 2026-11-28)* |
| `/set-password` | Everyone with a reset link | Checking link; form; field errors; submitting; done; link can't be used; provider unavailable *(added 2026-11-28)* |
| `/account` | Signed in only | Signed-in view (email). Visitors are redirected to `/sign-in` without any account data being fetched or shown. |

**Security headers on every page (FR-028, FR-032)**: the built `index.html` carries a content security policy whose `script-src` is `'self'` only, with no inline scripts, and `<meta name="referrer" content="no-referrer">`. No page loads a script, style, font or image from another origin. `connect-src` is `'self'` only. The pages talk only to the backend on the same origin, never to the sign-in provider. No page reads or writes `localStorage`, `sessionStorage` or `document.cookie` for anything to do with sign-in (FR-028).

**`/confirm-email` and `/set-password` token handling (FR-032, FR-036)**: `/set-password` handles its `token_hash` exactly as below.

**`/confirm-email` token handling (FR-032)**: the page reads `token_hash` and `type` from the URL fragment, then immediately calls `history.replaceState` to remove them from the address bar and the history entry. It never writes the token to `localStorage`, `sessionStorage` or cookies, and sends it only in the JSON body of `POST /api/confirm-email` (or `POST /api/set-password`). Like every page, it loads no script, style, font or image from another origin, under a content security policy limited to the site's own origin (FR-028), and it sends `Referrer-Policy: no-referrer`.

**Header on every page (FR-017)**: when signed in, it shows `Signed in as {email}` and a `Sign out` button. When signed out, it shows `Sign in` and `Sign up` links.

The confirmation notice is removed (FR-013, revised 2026-11-28): only confirmed members can be signed in.

## Messages (exact wording)

| Key | Text | Shown when | Spec |
|-----|------|-----------|------|
| `signup.checkEmail` | **Check your email.** If {email} is new to us, we've sent a confirmation link to it. Open it to confirm your account. If you already have an account, [sign in](/sign-in) instead. [Didn't get the email?](/resend-confirmation) | 202 from `POST /api/sign-up`, for a new or a registered email | AC1.1, AC1.3, FR-003, FR-005 |
| `field.email.required` | Enter your email address. | | AC1.5, FR-004 |
| `field.email.invalid_format` | Enter an email address in the format name@example.com. | | FR-004 |
| `field.password.required` | Enter a password. | | AC1.5, FR-004 |
| `field.password.too_short` | Your password must be at least 8 characters. | | FR-004 |
| `field.password.too_long` | Your password is too long. Use 72 characters or fewer (fewer if it has accented or non-Latin characters). | | FR-004 |
| `form.errorSummary` | There is a problem: | Heading of the error summary | FR-020 |
| `signin.invalid` | The email or password is incorrect. | **Every** credential failure, including the per-address limit | AC3.2, AC3.3, FR-015, FR-016, SC-006 |
| `signin.notConfirmed` | **Confirm your email first.** Open the confirmation link we sent to {email}. [Send a new confirmation email](/resend-confirmation) | `signIn` returns `email_not_confirmed` (only with the correct password) | AC2.3, FR-011 |
| `signin.unavailable` | We can't sign you in right now. Please try again in a few minutes. | Provider or network outage | |
| `signin.success` | You're signed in. | After sign-in (live region, header updates) | AC3.1 |
| `signout.done` | You've signed out on all your devices. | After sign-out (on `/`) | AC4.1, FR-017 |
| `already.signedIn` | You're already signed in as {email}. [Go to the home page](/). | `/sign-up` or `/sign-in` while signed in | Edge case |
| `resend.heading` | Send a new confirmation email | Heading of `/resend-confirmation` | AC2.4 |
| `resend.sent` | If there's an unconfirmed account for {email}, we've sent a new confirmation link to it. Earlier links no longer work. | `resendConfirmation` returns `ok` | AC2.4, FR-012 |
| `resend.wait` | Please wait a minute before asking for another email. | `resendConfirmation` returns `rate_limited` | FR-012 |
| `rate.signup` | Too many attempts from your network. Please wait a few minutes and try again. | `signUp` returns `rate_limited` | FR-026 |
| `service.unavailable` | Something went wrong on our side. Please try again in a few minutes. | Any backend endpoint returns 503 `unavailable` | FR-031 |
| `confirm.checking` | Confirming your email… | Waiting for `confirmEmail` | |
| `confirm.done` | **Your email is confirmed.** We've sent an email to {email} so you can set your password. Open it to finish setting up your account. The password you chose when you signed up no longer works. [Didn't get it?](/reset-password) | `confirmEmail` returns `ok` | AC2.1, FR-007 |
| `reset.heading` | Set or reset your password | Heading of `/reset-password` | FR-036 |
| `reset.sent` | If there's an account for {email}, we've sent an email to it with a link to set your password. The link works for 1 hour. | `requestPasswordReset` returns `ok` | FR-036 |
| `reset.wait` | Please wait a minute before asking for another email. | `requestPasswordReset` returns `rate_limited` | FR-036 |
| `setPassword.heading` | Choose your password | Heading of `/set-password` | AC2.6, FR-036 |
| `setPassword.done` | **Your password is set.** You're signed in, and any other sessions for your account have been signed out. | `setPassword` returns `ok` | AC2.6, FR-029, FR-036 |
| `setPassword.unusable` | **This link can't be used.** It may have been used already, expired (links last 1 hour), been replaced by a newer link, or been copied incorrectly. [Ask for a new one](/reset-password). | `setPassword` returns `unusable`, or no token in the fragment | FR-036 |
| `confirm.unusable` | **This link can't be used.** It may have been used already, expired (links last 1 hour), been replaced by a newer link, or been copied incorrectly. If you've already confirmed your email, [sign in](/sign-in). Otherwise, [send a new confirmation email](/resend-confirmation). | `confirmEmail` returns `unusable`, or no token in the fragment | AC2.2, FR-008, FR-009 |

Messages never include a password and never say whether a sign-in failed because of the email or the password.

## Accessibility behaviour (FR-020, Principle III)

- Each field has a visible `<label for>`. Errors are rendered in an element whose ID is in the field's `aria-describedby`, and the field gets `aria-invalid="true"`.
- When submission fails, the error summary (`role="alert"`, `tabindex="-1"`) receives focus and links to each field with an error.
- Success and status messages render in a single `aria-live="polite"` region. After a route change, focus moves to the page `<h1>`.
- Each page has a unique `<title>`: "Sign up", "Sign in", "Send a new confirmation email", "Confirm your email", "Set or reset your password", "Choose your password", "Your account" or "Home", followed by the site name.
- The password field on `/set-password` uses `autocomplete="new-password"` and the FR-004 rules from the shared validation package, with the same field messages as sign-up.
- Buttons show a busy state with `aria-disabled="true"` while a request is in flight, and stay focusable.
- Password fields use `autocomplete="new-password"` on sign-up and `current-password` on sign-in. Email fields use `autocomplete="email"` with `type="email"`.

## Back button and sign-out (FR-018, SC-008)

After sign-out:

- going Back to `/account` or any earlier page shows the signed-out state (or redirects `/account` to `/sign-in`), with no email or account data, including after a page is restored from the back/forward cache;
- reopening a URL from history behaves the same;
- this holds for every route and state in the Routes table, including the `Signed in as {email}` header on public pages (SC-008);
- other open tabs of the site on the same device switch to the signed-out state within 2 seconds, without a reload, and drop any account data they were showing (FR-018). The signing-out tab tells them on a `BroadcastChannel('session')`;
- every other device shows the signed-out state on its next request, because its session has ended too (FR-017);
- a session unused for 7 days, or started 30 days ago, shows the signed-out state on the next visit, with no message (FR-027);
- if the sign-in provider can't be reached, the page still shows the signed-out state and `signout.done`, because the backend ends the sessions regardless (FR-017).

## Emails

The sign-in provider sends every email in this feature through the site's custom SMTP account at the email delivery service (Mailpit locally), using the committed template (research R-14). The template is HTML with `lang="en"` and no images. The provider doesn't let us set a separate plain-text part, so the HTML also shows the full URL as text on its own line. Emails never contain a password (FR-006, FR-021).

### Confirmation email (sign-up and resend use the same template)

- **Subject**: Confirm your email address
- **Body**:

  > Hi,
  >
  > Please confirm the email address for your {Site name} account by opening this link:
  >
  > **[Confirm my email address]({SITE_URL}/confirm-email#token_hash={token_hash}&type=signup)**
  >
  > This link works for 1 hour. If you asked for more than one email, only the newest link works.
  >
  > If you didn't sign up, you can ignore this email.

- The full URL is also shown as text on its own line below the link.
- The repeat sign-up variant is removed (FR-022 withdrawn).

### Password reset email (after confirmation and on request; added 2026-11-28)

- **Subject**: Set your password
- **Body**:

  > Hi,
  >
  > Use this link to set the password for your {Site name} account:
  >
  > **[Set my password]({SITE_URL}/set-password#token_hash={token_hash}&type=recovery)**
  >
  > This link works for 1 hour. If you asked for more than one email, only the newest link works.
  >
  > If you didn't ask for this, you can ignore this email. Your account stays as it is.

- The full URL is also shown as text on its own line below the link.
