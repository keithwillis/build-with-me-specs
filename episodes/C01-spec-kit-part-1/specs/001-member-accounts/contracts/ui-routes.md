# Contract: Pages, Messages and Emails

**Feature**: `001-member-accounts` | Spec: FR-003 to FR-020 | Research: R-09, R-11, R-12

This is the user-facing contract. End-to-end tests assert this exact wording, so any change to it is a contract change. Every route and state listed here gets an axe-core check in CI (Principle III, SC-007).

## Routes

| Route | Who can open it | States, each checked by axe |
|-------|-----------------|------------------------------|
| `/` | Everyone | Signed out (header shows "Sign in" and "Sign up"); signed in (header shows the email and "Sign out"); signed in but unconfirmed (adds the confirmation notice) |
| `/sign-up` | Everyone | Empty form; field errors; error summary; submitting; check-your-email; already registered; rate limited; **already signed in** (no form, just a message and a link home) |
| `/sign-in` | Everyone | Empty form; field errors; invalid credentials; provider unavailable; submitting; **already signed in** |
| `/confirm-email` | Everyone | Checking; confirmed; already confirmed; link can't be used; try again |
| `/account` | Signed in only | Signed-in view (email, confirmed or not). Visitors are redirected to `/sign-in` without any account data being fetched or shown. |

**Header on every page (FR-017)**: when signed in, it shows `Signed in as {email}` and a `Sign out` button. When signed out, it shows `Sign in` and `Sign up` links.

**Confirmation notice (FR-011, FR-013)**: shown on every page while the signed-in account's `emailConfirmed` is `false`, and never otherwise. It is built as `<section role="region" aria-labelledby="confirm-notice-heading">`, placed straight after the header.

## Messages (exact wording)

| Key | Text | Shown when | Spec |
|-----|------|-----------|------|
| `signup.checkEmail` | **Check your email.** We've sent a confirmation link to {email}. Open it to confirm your account. | 201 from sign-up | AC1.1, FR-005 |
| `signup.emailRegistered` | An account with this email already exists. Try [signing in](/sign-in) instead. | 409 `email_registered` | AC1.3, FR-003 |
| `field.email.required` | Enter your email address. | | AC1.5, FR-004 |
| `field.email.invalid_format` | Enter an email address in the format name@example.com. | | FR-004 |
| `field.password.required` | Enter a password. | | AC1.5, FR-004 |
| `field.password.too_short` | Your password must be at least 8 characters. | | FR-004 |
| `field.password.too_long` | Your password must be 128 characters or fewer. | | FR-004 |
| `form.errorSummary` | There is a problem: | Heading of the error summary | FR-020 |
| `signin.invalid` | The email or password is incorrect. | **Every** credential failure, including throttling | AC3.2, AC3.3, FR-015, FR-016, SC-006 |
| `signin.unavailable` | We can't sign you in right now. Please try again in a few minutes. | Provider or network outage | |
| `signin.success` | You're signed in. | After sign-in (live region, header updates) | AC3.1 |
| `signout.done` | You've signed out. | After sign-out (on `/`) | AC4.1 |
| `already.signedIn` | You're already signed in as {email}. [Go to the home page](/). | `/sign-up` or `/sign-in` while signed in | Edge case |
| `notice.heading` | Confirm your email address | | AC2.3 |
| `notice.body` | We sent a confirmation link to {email}. Open it to finish setting up your account. | | AC2.3 |
| `notice.button` | Send a new confirmation email | | AC2.4 |
| `notice.sent` | We've sent a new confirmation email to {email}. Earlier links no longer work. | 202 | AC2.4 |
| `notice.wait` | Please wait {n} seconds before asking for another email. *(When n > 120, {n} is given in minutes.)* | 429 | FR-012 |
| `rate.signup` | Too many sign-up attempts. Please wait {n} minutes and try again. | 429 from sign-up | R-10 |
| `confirm.checking` | Confirming your email… | Waiting for the POST response | |
| `confirm.done` | **Your email is confirmed.** Thanks, your account is fully set up. | `confirmed` | AC2.1, FR-007 |
| `confirm.already` | **Your email is already confirmed.** There's nothing else you need to do. | `already_confirmed` | AC2.2, FR-008 |
| `confirm.unusable` | **This link can't be used.** It may have expired, been replaced by a newer link, or been copied incorrectly. [Sign in](/sign-in) and choose "Send a new confirmation email" to get a new one. | `link_unusable`, or no token in the fragment | FR-009 |
| `confirm.tryAgain` | We couldn't finish confirming your email. Please open the link again in a few minutes. | `try_again` | R-08 |

Messages never include a password and never say whether a sign-in failed because of the email or the password.

## Accessibility behaviour (FR-020, Principle III)

- Each field has a visible `<label for>`. Errors are rendered in an element whose ID is in the field's `aria-describedby`, and the field gets `aria-invalid="true"`.
- When submission fails, the error summary (`role="alert"`, `tabindex="-1"`) receives focus and links to each field with an error.
- Success and status messages render in a single `aria-live="polite"` region. After a route change, focus moves to the page `<h1>`.
- Each page has a unique `<title>`: "Sign up", "Sign in", "Confirm your email", "Your account" or "Home", followed by the site name.
- Buttons show a busy state with `aria-disabled="true"` while a request is in flight, and stay focusable.
- Password fields use `autocomplete="new-password"` on sign-up and `current-password` on sign-in. Email fields use `autocomplete="email"` with `type="email"`.

## Back button and sign-out (FR-018, SC-008)

After sign-out:

- going Back to `/account` or any earlier page shows the signed-out state (or redirects `/account` to `/sign-in`), with no email or account data, including after a page is restored from the back/forward cache;
- reopening a URL from history behaves the same.

## Emails

Every email is sent from the account API through the email delivery service. Each has plain-text and HTML parts with the same content, `lang="en"`, and no images. Emails never contain a password (FR-006, FR-021).

### Confirmation email (sign-up, resend and repeat sign-up use the same template)

- **Subject**: Confirm your email address
- **Body**:

  > Hi,
  >
  > Please confirm the email address for your {Site name} account by opening this link:
  >
  > **[Confirm my email address]({SITE_URL}/confirm-email#token={token})**
  >
  > This link works for 24 hours. If you asked for more than one email, only the newest link works.
  >
  > If you didn't sign up, you can ignore this email.

- The plain-text part shows the full URL on its own line.
- The repeat sign-up variant adds two sentences after the link: "Opening this link will also set your password to the one entered in the most recent sign-up. If you didn't just sign up again, don't open this link. Sign in with your current password instead." This covers the case where someone else re-signs up with an unconfirmed address. FR-022 would otherwise hand them the account when the owner opens the link (see the plan's Risks).
