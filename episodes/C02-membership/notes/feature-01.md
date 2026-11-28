# Feature 01: Member Accounts

## Summary

A visitor can create a free account with an email and password, confirm their email address, sign in and sign out. This is the base that every later feature builds on.

## Users

| Role | Who they are |
|------|--------------|
| **Visitor** | Anyone who isn't signed in |
| **Account holder (unconfirmed)** | Someone who has signed up but hasn't confirmed their email yet |
| **Member** | An account holder who has confirmed their email |

## User Stories

1. As a visitor, I want to sign up for a free account so I can become a member.
2. As a new account holder, I want to confirm my email so my account is fully active.
3. As a member, I want to sign in so I can use my account.
4. As a member, I want to sign out so no one else can use my account on this device.

## Acceptance Criteria

Each criterion is written to be tested by a person using the site.

### Sign up

- **AC1.1:** A visitor enters an email that isn't registered and a password, and submits the sign-up form. An account is created, and the visitor sees a message asking them to check their email.
- **AC1.2:** After AC1.1, a confirmation email with a link arrives at that address.
- **AC1.3:** A visitor tries to sign up with an email that's already registered. No new account is created, and the visitor sees a message that suggests signing in instead.
- **AC1.4:** After AC1.3, the original password still signs in to the account, and the password entered in the second attempt doesn't.
- **AC1.5:** A visitor submits the sign-up form with the email or the password left empty. No account is created, and the visitor is told what's missing.

### Email confirmation

- **AC2.1:** An account holder opens the link in their confirmation email. They see a message saying their email is confirmed.
- **AC2.2:** A member opens their confirmation link a second time. They're told their email is already confirmed, and nothing else changes.
- **AC2.3:** An account holder who hasn't confirmed their email signs in. They're signed in and see a notice asking them to confirm their email.
- **AC2.4:** From the notice in AC2.3, the account holder asks for a new confirmation email, and it arrives.
- **AC2.5:** A member who has confirmed their email signs in and doesn't see the confirmation notice.

### Sign in

- **AC3.1:** A member enters the correct email and password and is signed in. The site shows that they're signed in.
- **AC3.2:** A person enters a registered email with the wrong password. Sign-in fails, and the message doesn't say which part was wrong.
- **AC3.3:** A person enters an email that isn't registered. Sign-in fails with the same message as in AC3.2.

### Sign out

- **AC4.1:** A signed-in member signs out. The site shows that they're no longer signed in.
- **AC4.2:** After signing out, using the browser's back button doesn't make the site treat them as signed in again.

## Edge Cases Covered

| Edge case | Covered by |
|-----------|-----------|
| The same email signs up twice | AC1.3, AC1.4 |
| An email that's never confirmed | AC2.3, AC2.4 |
| A confirmation link is used twice | AC2.2 |
| Wrong sign-in details | AC3.2, AC3.3 |

## Assumptions

- An account holder who hasn't confirmed their email can still sign in. Later features decide what they're blocked from, for example downloads in feature 08.
- The site only needs an email and a password at sign-up. Profile details come in feature 03.

## Out of Scope

These are covered by later features in `backlog.md`:

- Password reset (feature 02)
- Viewing or editing a profile (feature 03)
- Deleting an account (feature 04)
- The admin member list (feature 05)
