# Feature Specification: Member Accounts

**Feature Branch**: `001-member-accounts`

**Created**: 2026-11-10

**Status**: Draft

**Input**: User description: "the feature described in feature-01.md" (Feature 01: Member Accounts: a visitor can create a free account with an email and password, confirm their email address, sign in and sign out.)

## Clarifications

### Session 2026-11-10

- Q: What should happen to an account whose email is never confirmed? → A: If someone signs up again with an unconfirmed email, send a new confirmation email. Opening that link confirms the account and sets the password from the newer sign-up. The old password stops working.

## User Scenarios & Testing *(mandatory)*

### Roles

| Role | Who they are |
|------|--------------|
| **Visitor** | Anyone who isn't signed in |
| **Account holder (unconfirmed)** | Someone who has signed up but hasn't confirmed their email yet |
| **Member** | An account holder who has confirmed their email |

### User Story 1 - Sign up for a free account (Priority: P1)

A visitor enters an email address and a password on the sign-up form. The site creates an account and asks them to check their email. An email that is already registered is refused without changing the existing account.

**Why this priority**: Every later feature needs an account to exist. Without sign-up there are no members.

**Independent Test**: Sign up with a new email and check that the account exists (the "check your email" message appears and a confirmation email arrives). Then try the same email again and check that it is refused.

**Acceptance Scenarios**:

1. **Given** a visitor with an email that isn't registered, **When** they enter that email and a valid password and submit the sign-up form, **Then** an account is created and they see a message asking them to check their email. *(AC1.1)*
2. **Given** an account was just created as in scenario 1, **When** the visitor checks that inbox, **Then** a confirmation email containing a confirmation link has arrived. *(AC1.2)*
3. **Given** an email that is already registered, **When** a visitor tries to sign up with it, **Then** no new account is created and they see a message that suggests signing in instead. *(AC1.3)*
4. **Given** the refused sign-up in scenario 3, **When** someone signs in with that email, **Then** the original password works and the password entered in the second sign-up attempt does not. (If the existing account is unconfirmed, this holds until the new confirmation link from scenario 6 is opened.) *(AC1.4)*
5. **Given** a visitor on the sign-up form, **When** they submit it with the email or the password left empty, **Then** no account is created and they are told which field is missing. *(AC1.5)*
6. **Given** an email registered to an account whose email is not confirmed, **When** a visitor signs up with it again and then opens the new confirmation link sent to that address, **Then** the account is confirmed, the password from the newer sign-up works, and the old password no longer works. *(clarified 2026-11-10)*

---

### User Story 2 - Sign in and sign out (Priority: P1)

A member enters their email and password to sign in, and the site shows they are signed in. When they sign out, the site no longer treats them as signed in, even if they use the browser's back button.

**Why this priority**: An account is only useful if its owner can get into it and leave it safely. Together with sign-up, this is the smallest useful slice.

**Independent Test**: With an existing account, sign in with correct details, then with wrong details and with an unregistered email, and compare the messages. Sign out and press the browser's back button.

**Acceptance Scenarios**:

1. **Given** a member, **When** they enter their correct email and password, **Then** they are signed in and the site shows that they are signed in. *(AC3.1)*
2. **Given** a registered email, **When** a person enters it with the wrong password, **Then** sign-in fails with a message that doesn't say which part was wrong. *(AC3.2)*
3. **Given** an email that isn't registered, **When** a person tries to sign in with it, **Then** sign-in fails with the same message as in scenario 2. *(AC3.3)*
4. **Given** a signed-in member, **When** they sign out, **Then** the site shows that they are no longer signed in. *(AC4.1)*
5. **Given** a member who has just signed out, **When** they use the browser's back button, **Then** the site does not treat them as signed in and shows no account information. *(AC4.2)*

---

### User Story 3 - Confirm email address (Priority: P2)

A new account holder opens the link in their confirmation email and their email is confirmed, which makes them a member. An account holder who hasn't confirmed can still sign in, sees a notice asking them to confirm, and can ask for a new confirmation email from that notice.

**Why this priority**: Confirmation proves the address belongs to the account holder, and later features (for example downloads in feature 08) depend on it. Sign-up and sign-in still work without it, so it comes after Stories 1 and 2.

**Independent Test**: Sign up, sign in before confirming and check for the notice, ask for a new confirmation email, open the link, check the confirmed message, open the link again, then sign in again and check the notice has gone.

**Acceptance Scenarios**:

1. **Given** an account holder with a confirmation email, **When** they open its link, **Then** they see a message saying their email is confirmed. *(AC2.1)*
2. **Given** a member whose email is already confirmed, **When** they open their confirmation link again, **Then** they are told their email is already confirmed and nothing else changes. *(AC2.2)*
3. **Given** an account holder who hasn't confirmed their email, **When** they sign in, **Then** they are signed in and see a notice asking them to confirm their email. *(AC2.3)*
4. **Given** the notice in scenario 3, **When** the account holder asks for a new confirmation email, **Then** a new confirmation email arrives at their address. *(AC2.4)*
5. **Given** a member who has confirmed their email, **When** they sign in, **Then** they do not see the confirmation notice. *(AC2.5)*

---

### Edge Cases

- **Same email signs up twice**: refused, and the original account and password are unchanged (AC1.3, AC1.4).
- **Someone signs up with an email they don't own, and the owner signs up later**: if the account is still unconfirmed, the owner's sign-up sends a new confirmation email to that address. Opening it confirms the account and the owner's password replaces the earlier one. Until the link is opened, nothing changes (FR-022).
- **Same email with different letter case or surrounding spaces** (for example `Ann@Example.com ` and `ann@example.com`): treated as the same email for sign-up and sign-in.
- **Email that's never confirmed**: the account holder can still sign in, sees the notice, and can ask for a new confirmation email (AC2.3, AC2.4).
- **Confirmation link used twice**: the second use says the email is already confirmed and changes nothing (AC2.2).
- **Confirmation link that is invalid, altered or expired**: the person is told the link can't be used and is shown how to get a new one. No account changes.
- **Several confirmation emails requested**: the most recent link confirms the email. Asking repeatedly in a short time is limited, and the person is told to wait before asking again.
- **Wrong sign-in details**: one generic failure message for both a wrong password and an unregistered email (AC3.2, AC3.3).
- **Repeated failed sign-ins**: after repeated failures for the same account in a short period, further attempts are slowed or paused for a while, with the same generic message style.
- **Email or password left empty, or email not in a valid format**: no account is created and the person is told what to fix (AC1.5).
- **Password that is too short**: no account is created and the person is told the minimum length.
- **Back button after sign-out**: the site does not treat the person as signed in and shows no account information (AC4.2).
- **Signed-in person visits the sign-up or sign-in page**: the site shows they are already signed in rather than creating a second session or account.

## Requirements *(mandatory)*

### Functional Requirements

**Sign up**

- **FR-001**: Visitors MUST be able to create a free account by giving an email address and a password.
- **FR-002**: The site MUST treat emails as the same regardless of letter case and leading or trailing spaces, and MUST allow at most one account per email.
- **FR-003**: When sign-up uses an email that is already registered, the site MUST NOT create an account or change the existing account (including its password), and MUST show a message suggesting the person sign in instead. The message MUST be the same whether the existing account is confirmed or unconfirmed. For an unconfirmed account, FR-022 also applies.
- **FR-022**: When sign-up uses an email whose account is still unconfirmed, the site MUST send a new confirmation email to that address, subject to the FR-012 rate limits. The new link replaces earlier ones. Opening it MUST confirm the account and replace its password with the one from the newer sign-up, and the old password MUST stop working. Until the link is opened, the existing account and password MUST stay unchanged. The newer password MUST be stored only in protected form (FR-006) and MUST be discarded if the link expires or is replaced.
- **FR-004**: The site MUST refuse sign-up when the email or password is empty, the email is not in a valid format, or the password is shorter than 8 characters. It MUST say which field needs fixing and why.
- **FR-005**: After a successful sign-up, the site MUST show a message asking the person to check their email, and MUST send a confirmation email containing a confirmation link to that address.
- **FR-006**: The site MUST store passwords only in a form that cannot be turned back into the original password, and MUST never display, email or log a password.

**Email confirmation**

- **FR-007**: Opening a valid confirmation link MUST mark the account's email as confirmed and show a message saying so.
- **FR-008**: Opening a confirmation link for an email that is already confirmed MUST say it is already confirmed and change nothing.
- **FR-009**: Opening an invalid, altered or expired confirmation link MUST change nothing, say that the link can't be used, and point the person to a way of getting a new one.
- **FR-010**: Confirmation links MUST be impossible to guess and MUST work only for the account they were sent for.
- **FR-011**: An account holder who hasn't confirmed their email MUST be able to sign in, and MUST see a notice asking them to confirm whenever they are signed in.
- **FR-012**: From that notice, the account holder MUST be able to ask for a new confirmation email, which is sent to their registered address. Requests MUST be limited to a reasonable rate (no more than one every 60 seconds and 5 per hour per account).
- **FR-013**: A member whose email is confirmed MUST NOT see the confirmation notice.

**Sign in**

- **FR-014**: Account holders MUST be able to sign in with their email and password, after which the site MUST show that they are signed in.
- **FR-015**: Failed sign-in MUST show one message that is the same for a wrong password and for an unregistered email, and MUST NOT reveal which part was wrong.
- **FR-016**: The site MUST slow or temporarily pause sign-in attempts after repeated failures for the same account (for example after 10 failures in 15 minutes), without revealing whether the email is registered.

**Sign out**

- **FR-017**: Signed-in people MUST be able to sign out from any page where they are signed in, after which the site MUST show that they are no longer signed in.
- **FR-018**: After sign-out, returning to earlier pages (including with the browser's back button) MUST NOT make the site treat the person as signed in or show their account information.

**Across the feature**

- **FR-019**: A person's account information MUST be visible and changeable only to that person while signed in. No one else can see another person's account through this feature.
- **FR-020**: Every page and state in this feature (forms, error messages, confirmation messages, the signed-in view and the confirmation notice) MUST be usable by keyboard alone and with a screen reader, with labelled form fields and error messages that are announced and linked to the field they describe.
- **FR-021**: Error messages, emails and records kept by the site MUST NOT include passwords or other people's account details.

### Key Entities

- **Account**: one per person who signs up. Holds the email address (unique, compared regardless of case), the protected password, whether the email is confirmed, when the account was created, and when the email was confirmed. An account is either unconfirmed (account holder) or confirmed (member).
- **Email confirmation**: a single-purpose link sent to an account's email address. Belongs to one account, has a time it was sent and a time after which it stops working, and can confirm that account's email. When it comes from a repeat sign-up for an unconfirmed account (FR-022), it also holds the newer password in protected form, which replaces the account's password when the link is opened.
- **Signed-in session**: the state of a person being signed in on a device. Belongs to one account, starts at sign-in, and ends at sign-out or when it expires.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A first-time visitor can complete sign-up in under 1 minute.
- **SC-002**: 95% of confirmation emails arrive within 2 minutes of sign-up or of asking for a new one.
- **SC-003**: A member can sign in in under 15 seconds from opening the sign-in page.
- **SC-004**: 100% of the acceptance criteria (AC1.1–AC4.2) pass when tested by a person using the site.
- **SC-005**: In testing, 0 duplicate accounts can be created for the same email, including with different letter case.
- **SC-006**: The failed sign-in message is word-for-word identical for wrong passwords and unregistered emails in 100% of test attempts.
- **SC-007**: Every page and state in this feature has zero accessibility violations under automated checks and can be completed by keyboard alone.
- **SC-008**: After sign-out, 0 account pages or account details can be reached through back-button navigation or reopening earlier pages.

## Assumptions

- An account holder who hasn't confirmed their email can still sign in. Later features decide what they are blocked from (for example downloads in feature 08).
- Sign-up needs only an email and a password. Profile details come in feature 03.
- The duplicate-email message in AC1.3 deliberately tells the person that the email is registered, as feature-01.md asks. This differs from sign-in, where the message is kept generic. Rate limits (FR-012, FR-016) reduce the risk of someone using sign-up to check which emails are registered.
- Minimum password length is 8 characters with no required mix of character types, following common current guidance. Longer passwords are allowed (at least 64 characters).
- Confirmation links stop working 24 hours after they are sent. Asking for a new confirmation email makes earlier unused links stop working.
- A signed-in session ends at sign-out, or after 30 days without use. "Remember me" options and signing out of all devices are out of scope.
- The site can send email to any address a visitor enters. Choosing an email provider is a planning decision.
- Out of scope for this feature (covered later in `backlog.md`): password reset (02), viewing or editing a profile (03), deleting an account (04), and the admin member list (05). Changing an account's email address is also out of scope.
