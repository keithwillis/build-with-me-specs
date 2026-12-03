# Feature Specification: Member Accounts

**Feature Branch**: `001-member-accounts`

**Created**: 2026-11-10

**Status**: Draft

**Input**: User description: "the feature described in feature-01.md" (Feature 01: Member Accounts: a visitor can create a free account with an email and password, confirm their email address, sign in and sign out.)

## Clarifications

### Session 2026-11-10

- Q: What should happen to an account whose email is never confirmed? → A: If someone signs up again with an unconfirmed email, send a new confirmation email. Opening that link confirms the account and sets the password from the newer sign-up. The old password stops working. *(Superseded 2026-11-28 by "Use the sign-in service as it comes" below: a repeat sign-up sends a new link but never changes the password.)*

### Session 2026-11-28 (security checklist review, `checklists/security.md`)

- Q: Should FR-022 stay as clarified, given the account takeover risk in plan.md "Risks and design notes"? → A: Keep it, with these safeguards: the repeat sign-up email warns the reader not to open the link unless they just signed up again; opening it ends every session (FR-029); the FR-012 limits apply; and a resend from the notice can no longer discard a pending newer password (FR-012). The remaining risk is accepted: an address owner who opens a repeat sign-up link they didn't ask for gets a password they don't know. They can recover with password reset in feature 02. *(Superseded 2026-11-28 below: FR-022 is withdrawn, so this risk no longer exists.)*
- Q: Someone signs up with an address they don't own and the owner opens that *original* confirmation link. What happens? → A: Accepted as is. The account is confirmed with the first person's password, and their sessions keep running. The email tells anyone who didn't sign up to ignore it, so opening the link counts as the owner accepting the sign-up. The owner can take the account back with password reset in feature 02, which must end every session. *(Superseded 2026-11-28 by the spec owner's squatting decision below: the case is now prevented.)*
- Q: Can an attacker lock a real member out through sign-in throttling? → A: Yes, for 15 minutes at a time, by repeating failures against that member's email. Accepted. The pause ends on its own, and the per-address limit (FR-025) slows anyone doing this to many accounts. *(Superseded 2026-11-28 below: there is no throttle per account, so this lockout can't happen.)*
- Q: Is there an absolute maximum session lifetime? → A: No. Sessions end after 30 days without use. Instead, each refresh credential works only once, and reusing an old one ends the session (FR-027). *(Changed 2026-11-28 below: there is no idle expiry either.)*
- Q: What if the sign-in service can't be reached at sign-out? → A: The device still forgets the session and shows the person as signed out. The session at the sign-in service then ends through the 30-day idle expiry. Accepted, because the device no longer holds anything that could revive it (FR-017). *(Changed 2026-11-28 below: without idle expiry, that session stays valid at the service, which is accepted for the same reason.)*

### Session 2026-11-28 (use the sign-in service as it comes)

- Q: The chosen sign-in service can't meet several requirements on its free plan. What should the spec require? → A: Throttling, passwords, email confirmation and sessions behave as the sign-in service's free plan provides them, with no extensions or hooks added. Where a free-plan setting exists and the service's documentation confirms the value can be set (minimum password length 8, access-credential lifetime 15 minutes, per-address limits), the spec's value is kept. Otherwise the service's default applies. Local runs use the service's own local stack, so they behave the same.
- Q: Can an account holder who hasn't confirmed their email sign in? → A: No. The sign-in service refuses them. If they enter the correct password, the site tells them to confirm their email first and offers a new confirmation email. This changes AC2.3–AC2.5 of feature-01.md, and the confirmation notice is gone.
- Q: What does sign-up show for an email that is already registered? → A: The same "check your email" message as for a new email, so sign-up no longer reveals which emails are registered. If the existing account is unconfirmed, the sign-in service sends a new confirmation link. The password never changes. This changes AC1.3 of feature-01.md, withdraws AC1.6 and FR-022, and the Assumption about deliberately revealing registration no longer applies.
- Q: Is there a sign-in throttle per account? → A: No. Sign-in is limited only per network address, by the sign-in service's built-in limit. Accepted risk: someone using many addresses can keep guessing one account's password. The minimum length of 8 characters (FR-004) is the main defence, because leaked password checks aren't on the free plan.
- Q: How long do sessions last? → A: Until sign-out, or until an already-used refresh credential is presented again. The free plan has no idle or absolute timeout (FR-027). *(Changed 2026-11-28 by the spec owner below: the site's backend ends sessions after 7 days idle or 30 days at most.)*
- Q: Must a failed sign-in take the same time for an unregistered email and a wrong password? → A: No longer required. The sign-in service doesn't document it, so SC-011 is withdrawn. Accepted risk: response timing might reveal whether an email is registered.

### Session 2026-11-28 (spec owner decision on account squatting, `checklists/security.md` CHK022–CHK024)

- Q: Someone signs up with an address they don't own. Should the spec accept, or prevent, the case where the owner opens that confirmation link and the account ends up with the first person's password? → A: **Prevent it** (decided by the spec owner). Opening a confirmation link only confirms the email. It doesn't sign anyone in, and from that moment the password entered at sign-up stops working. The site then sends a password reset email to the address. The owner sets their own password from it, and every session from the earlier sign-up ends. This supersedes the "accepted as is" answer in the security checklist review session above.
- Q: Does a resent confirmation link behave differently? → A: No. A resent link follows the same rule (FR-012). So asking for a new link can't help anyone hold an account for an address they don't control.

### Session 2026-11-28 (spec owner confirmation and changes)

- Q: Does the spec owner confirm the 2026-11-28 Clarifications above? → A: Yes, all of them, with the changes in this session. This is the spec owner's decision that the earlier task "get the spec owner's decision on the FR-022 takeover risk and record it in Clarifications" asked for.
- Q: What does sign-out end? → A: Every session the account has, on every device, including at the sign-in service (FR-017). This replaces "sign-out ends that session".
- Q: Where are the sign-in credentials held? → A: Never in the browser. A backend for frontend keeps them on the server, and the browser gets only a secure session cookie (FR-028). The backend ends a session after 7 days without use or 30 days at most (FR-027). The sign-in service's own session timeouts are on its paid plan; the site stays on the free plan and upgrades as demand grows.
- Q: How is the data backed up? → A: The site stays on the free plan, which has no automatic backups. A nightly database export runs from CI and is stored off-site (FR-037).
- Q: How is email sent? → A: Through the chosen email delivery service, connected as the sign-in service's custom mail server. The vendor is named in tasks.md.
- Q: How are the free-plan settings checked? → A: Each setting was checked against the sign-in service's docs and on its local stack on 2026-11-28 (results in research.md R-03). A task confirms them on the hosted project before launch.
- Q: What did that check change? → A: Four things.
  - The backend now checks every password on the server, and the sign-in service itself refuses passwords over 72 characters. So FR-004's accepted risk is gone.
  - Reusing an already-used refresh credential was refused, but it didn't end the session. The backend now holds every refresh credential, so FR-027 no longer requires reuse to end the session.
  - Signing up with a confirmed email gets a distinct "already exists" error from the sign-in service. A repeat sign-up within 60 seconds gets a rate-limit error. The backend turns both into the FR-003 response.
  - With a backend in front, the sign-in service sees the backend's network address for everyone. So the backend enforces the per-address limits itself (FR-016, FR-026), and the sign-in service's per-address limits are raised to ceilings for the whole site. Passing the visitor's address on to the sign-in service would need its secret key, which the site doesn't hold.

## User Scenarios & Testing *(mandatory)*

### Roles

| Role | Who they are |
|------|--------------|
| **Visitor** | Anyone who isn't signed in |
| **Account holder (unconfirmed)** | Someone who has signed up but hasn't confirmed their email yet. They can't sign in until they confirm (FR-011) |
| **Member** | An account holder who has confirmed their email |

### User Story 1 - Sign up for a free account (Priority: P1)

A visitor enters an email address and a password on the sign-up form. The site creates an account and asks them to check their email. An email that is already registered gets the same message, and the existing account is not changed.

**Why this priority**: Every later feature needs an account to exist. Without sign-up there are no members.

**Independent Test**: Sign up with a new email and check that the account exists (the "check your email" message appears and a confirmation email arrives). Then try the same email again and check that no second account is created and the original password still works.

**Acceptance Scenarios**:

1. **Given** a visitor with an email that isn't registered, **When** they enter that email and a valid password and submit the sign-up form, **Then** an account is created and they see a message asking them to check their email. *(AC1.1)*
2. **Given** an account was just created as in scenario 1, **When** the visitor checks that inbox, **Then** a confirmation email containing a confirmation link has arrived. *(AC1.2)*
3. **Given** an email that is already registered, **When** a visitor tries to sign up with it, **Then** no new account is created and they see the same "check your email" message as in scenario 1, which also suggests signing in if they already have an account. *(AC1.3, changed 2026-11-28)*
4. **Given** the sign-up in scenario 3, **When** someone signs in with that email, **Then** the password entered in the second sign-up attempt does not work. For a confirmed account, the member's own password (set as in AC2.6) still works. *(AC1.4, changed 2026-11-28)*
5. **Given** a visitor on the sign-up form, **When** they submit it with the email or the password left empty, **Then** no account is created and they are told which field is missing. *(AC1.5)*
6. *Withdrawn 2026-11-28: a repeat sign-up no longer replaces the password (FR-022 withdrawn).* *(AC1.6)*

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

A new account holder opens the link in their confirmation email. Their email is confirmed, which makes them a member. They aren't signed in, and the password from sign-up stops working. The site sends them a password reset email, and they set their own password from it. Setting it ends every earlier session for the account. An account holder who hasn't confirmed can't sign in yet. If they try with the correct password, they are told to confirm first and can ask for a new confirmation email.

**Why this priority**: Confirmation proves the address belongs to the account holder, and later features (for example downloads in feature 08) depend on it. Setting the password from the inbox means whoever controls the address controls the account (Clarifications 2026-11-28). It comes after Stories 1 and 2 because it builds on the sign-up and sign-in pages.

**Independent Test**: Sign up and try to sign in before confirming: sign-in is refused with the "confirm your email first" message. Ask for a new confirmation email and open the link: the email is confirmed, you aren't signed in, and the sign-up password no longer works. Open the password reset email and set a password, then sign in with it. Open the confirmation link again and check it can't be used.

**Acceptance Scenarios**:

1. **Given** an account holder with a confirmation email, **When** they open its link, **Then** they see a message saying their email is confirmed and that an email to set their password is on its way. They are not signed in, and the password entered at sign-up no longer works. *(AC2.1, changed 2026-11-28)*
2. **Given** a member whose email is already confirmed, **When** they open their confirmation link again, **Then** they are told the link can't be used and that they can sign in if they have already confirmed, and nothing changes. *(AC2.2, changed 2026-11-28)*
3. **Given** an account holder who hasn't confirmed their email, **When** they try to sign in with the correct password, **Then** they are not signed in and are told to confirm their email first, with a way to ask for a new confirmation email. *(AC2.3, changed 2026-11-28)*
4. **Given** the message in scenario 3, or the "send a new confirmation email" page, **When** the account holder asks for a new confirmation email, **Then** a new confirmation email arrives at their address. *(AC2.4, changed 2026-11-28)*
5. **Given** a member who has confirmed their email and set their password, **When** they sign in, **Then** they are signed in and see no request to confirm. *(AC2.5, changed 2026-11-28)*
6. **Given** a member whose email was just confirmed, **When** they open the password reset email and choose a password, **Then** they can sign in with it, the password entered at sign-up doesn't work, and every session for the account that existed before has ended. *(AC2.6, added 2026-11-28)*

---

### Edge Cases

- **Same email signs up twice**: no second account, the same "check your email" message, and the original account and password are unchanged (AC1.3, AC1.4). If the account is unconfirmed, a new confirmation link is sent (FR-003).
- **Someone signs up with an email they don't own, and the owner signs up later**: the owner sees "check your email", and a new confirmation link for the existing account arrives. Opening it confirms the email and stops the first person's password working. The owner then sets their own password from the password reset email. The first person never gets in (FR-007, FR-036).
- **Same email with different letter case or surrounding spaces** (for example `Ann@Example.com ` and `ann@example.com`): treated as the same email for sign-up and sign-in.
- **Email that's never confirmed**: the account holder can't sign in. With the correct password, they are told to confirm first and can ask for a new confirmation email (AC2.3, AC2.4).
- **Confirmation link used twice**: the second use says the link can't be used and that they can sign in if they have already confirmed. Nothing changes (AC2.2).
- **Confirmation link that is invalid, altered or expired**: the person is told the link can't be used and is shown how to get a new one. No account changes. Links stop working 1 hour after they are sent.
- **Several confirmation emails requested**: the newest link confirms the email. Asking more than once in 60 seconds for one address is refused, and the person is told to wait (FR-012).
- **New confirmation email asked for with an email that has no unconfirmed account**: the same "if there's an unconfirmed account, we've sent a link" message is shown, and no email is sent (FR-012).
- **Wrong sign-in details**: one generic failure message for both a wrong password and an unregistered email (AC3.2, AC3.3).
- **Many sign-in attempts from one network address**: after the backend's per-address limit, further attempts from that address are refused with the same generic message until the limit window passes (FR-016).
- **Someone signs up with an address they don't own, and the owner opens that original confirmation link**: the email is confirmed, and the first person's password stops working at that moment. The owner sets their own password from the password reset email, and every earlier session ends. Prevented (Clarifications 2026-11-28, FR-007, FR-036).
- **Someone who signed up with an address they don't own asks for a new confirmation link**: the link goes to the owner's inbox and follows the same rule, so it gives the first person nothing (FR-012).
- **The confirmation link is opened but the password is never set**: the account is confirmed, but no one can sign in until a password is set from a password reset email. The person can ask for another one from the sign-in page (FR-036).
- **Sign-out in one tab while other tabs are open**: the other tabs stop showing account information and show the signed-out state (FR-018).
- **Sign-out on one device while signed in on others**: every other device is signed out too. It shows the signed-out state on its next request (FR-017).
- **Sign-out while the sign-in service can't be reached**: every session the account has on the site still ends at once. The sign-in service's credentials for it stay valid there, but nobody holds them, because the backend deletes them (FR-017).
- **A session left unused for 7 days, or 30 days after sign-in**: it has ended. The next visit shows the signed-out state (FR-027).
- **Email or password left empty, or email not in a valid format**: no account is created and the person is told what to fix (AC1.5).
- **Password that is too short or too long**: no account is created and the person is told the minimum or maximum length (FR-004).
- **Back button after sign-out**: the site does not treat the person as signed in and shows no account information (AC4.2).
- **Signed-in person visits the sign-up or sign-in page**: the site shows they are already signed in rather than creating a second session or account.

## Requirements *(mandatory)*

### Functional Requirements

**Sign up**

- **FR-001**: Visitors MUST be able to create a free account by giving an email address and a password.
- **FR-002**: The site MUST treat emails as the same regardless of letter case and leading or trailing spaces, and MUST allow at most one account per email.
- **FR-003**: When sign-up uses an email that is already registered, the site MUST NOT create an account or change the existing account (including its password). It MUST show the same "check your email" message as for a new email, so sign-up doesn't reveal whether an email is registered. If the existing account is unconfirmed, a new confirmation email MUST be sent to that address, subject to the FR-012 limits. If it is confirmed, no email is sent.
- **FR-022**: *Withdrawn 2026-11-28.* A repeat sign-up never replaces the password (FR-003).
- **FR-004**: The site MUST refuse sign-up when the email or password is empty, the email is not in a valid format, or the password is shorter than 8 characters or longer than 72 bytes (72 plain letters, digits or symbols; fewer if it uses accented or non-Latin characters, which take more than one byte each). It MUST say which field needs fixing and why. A password over the limit MUST be refused, never silently shortened. The backend MUST check these rules on the server for every sign-up and every password it sets, so they can't be bypassed. The sign-in service also refuses passwords shorter than 8 or longer than 72 characters (checked 2026-11-28). *(Changed 2026-11-28: the accepted risk is gone.)*
- **FR-005**: After a successful sign-up, the site MUST show a message asking the person to check their email, and MUST send a confirmation email containing a confirmation link to that address.
- **FR-006**: The site MUST store passwords only in a form that cannot be turned back into the original password, and MUST never display, email or log a password.
- **FR-026**: Sign-up attempts MUST be limited per visitor network address by the site's backend: 30 requests per 5 minutes from one address, shared with requests for a new confirmation email or a password reset email. Further attempts MUST be refused with a message asking the person to wait a few minutes. To apply the limit, the backend MAY keep a one-way keyed hash of the network address for at most 1 hour, and never the address itself. The sign-in service's own per-address limits see only the backend's address, so they are set as ceilings for the whole site (plan.md). *(Changed 2026-11-28.)*

**Email confirmation**

- **FR-007**: Opening a valid confirmation link MUST mark the account's email as confirmed and show a message saying so. It MUST only confirm the email. *(Changed 2026-11-28, Clarifications.)* That means:
  - it MUST NOT leave the person signed in;
  - from the moment the email is confirmed, the password entered at sign-up MUST stop working, and the database MUST enforce this, not only the page;
  - every session for the account that existed before MUST end;
  - the site MUST then send a password reset email to that address, so the owner can set their own password (FR-036).

  This applies to every confirmation link, whether it came from sign-up, a repeat sign-up or a resend.
- **FR-008**: Opening a confirmation link for an email that is already confirmed MUST change nothing. It MUST show the FR-009 message, which also says that a person who has already confirmed can sign in. *(Changed 2026-11-28: the sign-in service doesn't tell a used link apart from an invalid one.)*
- **FR-009**: Opening an invalid, altered or expired confirmation link MUST change nothing, say that the link can't be used, and point the person to a way of getting a new one. Links stop working 1 hour after they are sent.
- **FR-010**: Confirmation links MUST be impossible to guess and MUST work only for the account they were sent for. The sign-in service generates and checks the link's secret, and the site never stores it.
- **FR-032**: The confirmation secret MUST reach only the site's backend, in a request body, and from there the sign-in service. It MUST be kept out of every log (it travels in the part of the link that browsers don't send to servers). The confirmation page MUST remove it from the address bar and the browser history entry as soon as it has read it. The page MUST NOT load scripts, images, fonts or anything else from another site, so the secret can't leak through the `Referer` header or a third-party script. The secret MUST NOT be written to browser storage.
- **FR-011**: An account holder who hasn't confirmed their email MUST NOT be able to sign in. If they sign in with the correct password, the site MUST tell them to confirm their email first and offer a new confirmation email. This reveals that the account exists only to someone who knows its password. Each later feature MUST state whether a new capability needs a confirmed email. If it doesn't say, the capability needs a confirmed email. *(Changed 2026-11-28.)*
- **FR-012**: A person MUST be able to ask for a new confirmation email by entering their email address, from a page linked from the sign-in page, the "check your email" message and the "link can't be used" message. The site MUST show the same message whether or not an unconfirmed account exists for that email, and the email is sent only if one does. Requests are limited to one every 60 seconds per email address (by the sign-in service) and by the FR-026 limit per network address (by the backend). The site-wide limits on emails sent per hour and per day also apply. A refused request MUST tell the person to wait. A resent link follows FR-007 exactly like the first one. *(Changed 2026-11-28: the limit of 5 per hour per account is gone, and resent links follow the spec owner's squatting decision.)*
- **FR-036**: *Added 2026-11-28 (Clarifications, spec owner decision).* A person MUST be able to set their account's password from a password reset email. Setting it this way is the only way a confirmed account gets a usable password in this feature.
  - **The email**: it is sent automatically after a confirmation link is opened (FR-007). A person can also ask for one by entering their email address on a page linked from the sign-in page and the "email confirmed" message. The site MUST show the same message whether or not an account exists for that email, and sends the email only if one does.
  - **The link**: it stops working 1 hour after it is sent, and only the newest one works. Requests are limited like FR-012.
  - **Setting the password**: opening the link lets the person choose a password under the FR-004 rules. When it is saved, every other session for the account MUST end, on every device and at the sign-in service, including any from the earlier sign-up. The person who set it stays signed in, through a new backend session.
  - **Refusals**: an invalid, used or expired link MUST change nothing and point the person to a way of getting a new one.
  - **Secret handling**: the link's secret is handled as FR-032 requires for confirmation secrets.
- **FR-013**: *Changed 2026-11-28.* No confirmation notice is shown, because only members can be signed in. The site MUST NOT ask a signed-in person to confirm their email.

**Sign in**

- **FR-014**: Members MUST be able to sign in with their email and password, after which the site MUST show that they are signed in.
- **FR-015**: Failed sign-in MUST show one message that is the same for a wrong password and for an unregistered email, and MUST NOT reveal which part was wrong. The FR-011 message for an unconfirmed account is shown only when the password is correct. *(Changed 2026-11-28: the requirement for equal response times is withdrawn and accepted as a risk.)*
- **FR-016**: Sign-in attempts MUST be limited per visitor network address by the site's backend: 150 attempts per 5 minutes from one address. *(Changed 2026-11-28.)* A refused attempt MUST show the same message as FR-015 ("The email or password is incorrect."). The "can't sign you in right now" message is only for when the sign-in service can't be reached, and MUST NOT be shown for a wrong, unknown or refused credential. There is no limit per account. Accepted risk: someone using many network addresses can keep guessing one account's password, and many people behind one shared address can be refused together (Clarifications 2026-11-28).
- **FR-025**: *Merged into FR-016 on 2026-11-28.*

**Sign out**

- **FR-017**: Signed-in people MUST be able to sign out from any page where they are signed in, after which the site MUST show that they are no longer signed in. *(Changed 2026-11-28 by the spec owner.)*
  - **What ends**: sign-out MUST end every session the account has, on every device. Every other device MUST show the signed-out state on its next request.
  - **At the sign-in service**: every refresh credential it issued for the account MUST be refused from then on.
  - **If the sign-in service can't be reached**: the backend MUST still end every session the account has on the site at once, and delete their credentials. The sign-in service's credentials then stay valid there, but nobody holds them. This gap is accepted.
- **FR-018**: After sign-out, returning to earlier pages (including with the browser's back button, pages the browser restores from its cache, and reopening a URL from history) MUST NOT make the site treat the person as signed in or show their account information. This includes the `Signed in as {email}` header on public pages as well as `/account`. Other tabs of the site open on the same device MUST stop showing account information and show the signed-out state within 2 seconds, without being reloaded. Other devices do so on their next request (FR-017).

**Sessions**

- **FR-027**: *Changed 2026-11-28 by the spec owner.* Each signed-in session is held by the site's backend.
  - **Credentials**: the sign-in service's credentials for the session are a short-lived access credential, which MUST expire no more than 15 minutes after it is issued, and a refresh credential, which the sign-in service replaces each time it is used.
  - **Limits**: the backend MUST end a session after 7 days without use or 30 days after it started, whichever comes first. Use means a request that carries the session cookie. The database MUST enforce both limits, so an expired session can't be read even if application code forgets to check.
  - **Ending at the sign-in service**: when the backend ends a session for these limits, it MUST also end it at the sign-in service.
  - **Not used**: the sign-in service's own session timeouts need its paid plan, so they aren't used. Reusing an old refresh credential doesn't end the session at the sign-in service (checked 2026-11-28), so nothing relies on that. The refresh credential never leaves the backend.
- **FR-028**: *Changed 2026-11-28 by the spec owner.* The browser MUST NOT hold the sign-in service's credentials: none in browser storage, in page memory, or in any cookie a script can read.
  - **The cookie**: the browser gets only one session cookie. It is `HttpOnly`, `Secure` and `SameSite=Strict`, bound to the site's own host (the `__Host-` prefix), and holds only a random identifier with at least 128 bits. The backend stores only a hash of it.
  - **Storage on the server**: the backend MUST store the credentials encrypted, with a key that only the backend holds.
  - **Scripts**: every page MUST load scripts only from the site's own origin and MUST send a content security policy that enforces this.
- **FR-029**: These events MUST end sessions *(changed 2026-11-28)*:
  - sign-out ends every session the account has, on every device (FR-017);
  - 7 days without use, or 30 days after it started, ends that session (FR-027);
  - opening a confirmation link ends every session for the account that existed before it (FR-007);
  - setting a password from a password reset email ends every other session for the account (FR-036);
  - responding to an exposed credential ends every session (FR-034).
- **FR-030**: *Changed 2026-11-28.* The session is held in a cookie, so the backend MUST protect against cross-site request forgery. The cookie is `SameSite=Strict` (FR-028). Every request that changes state MUST carry an `Origin` header equal to the site's own origin and a JSON body, and any other request MUST be refused. The site's pages and the backend share one origin, and cross-origin calls to the backend MUST be refused.
- **FR-031**: If the backend can't verify or refresh a session's access credential for any reason, it MUST return no account data. That includes when the sign-in service's published signing keys can't be fetched. It MAY say that the service is unavailable, as long as it returns no data. If the sign-in service refuses the refresh credential, the backend MUST end the session.

**Across the feature**

- **FR-019**: A person's account information MUST be visible only to that person while signed in, and no one else can see another person's account through this feature. In this feature no one can change account information directly, not even their own; profile editing comes in feature 03. The only changes to the site's own records are the ones the audited path in FR-024 makes. The database itself MUST enforce this:
  - Requests for a signed-in person MUST read at most that person's own account row, and MUST NOT insert, change or delete any account or audit row. The only rows the backend writes for a visitor are its own session rows and per-address limit records (FR-016, FR-026, FR-028). *(Changed 2026-11-28.)*
  - They MUST NOT read any audit records, not even the person's own.
  - A request that carries no signed-in identity, an empty identity, or an identity that matches no account MUST get no rows from any table.
  - A stored session MUST be readable only with its own cookie, and only within its FR-027 limits. To end every session the account has, the verified signed-in owner MAY delete all of them. *(Added 2026-11-28.)*
- **FR-020**: Every page and state in this feature (forms, error messages, confirmation messages, the signed-in view and the "confirm your email first" message) MUST be usable by keyboard alone and with a screen reader, with labelled form fields and error messages that are announced and linked to the field they describe.
- **FR-021**: Error messages, emails and records kept by the site MUST NOT include passwords or other people's account details. Logs MUST NOT contain any email address, not even the requester's own: at sign-up the requester may be typing someone else's address. Logs identify accounts by their internal ID. Logs MUST leave out passwords, confirmation and reset secrets, access and refresh credentials, session cookie values, encryption keys and `Authorization` headers wherever they appear: request bodies, headers, URLs, responses from the sign-in service, error messages and stack traces. The sign-in service keeps its own audit log, which the site doesn't control. On the free plan that log is kept for 24 hours.
- **FR-023**: Every page and state in this feature MUST be designed for a phone first and MUST work at a screen 360 pixels wide with no sideways scrolling. Every button and link MUST be at least 44×44 pixels to tap (or spaced so that a 44×44 area around it touches no other button or link), and no information or action MUST be reachable only by hovering (Constitution Principle V).
- **FR-024**: The sign-in service holds the account store and itself runs the steps that look at other accounts: refusing a duplicate email (FR-003), opening a confirmation link (FR-007–FR-009) and sending a new confirmation email (FR-012). The site has no cross-account step of its own for these. The site keeps its own copy of each account (email, and whether and when it was confirmed) for later features. That copy is kept in step by a separate, audited path that the database itself limits (Constitution, Security & Data Constraints).
  - **What it may do**: it runs only when the sign-in service creates an account or confirms one. It may only add an unconfirmed account row for a new sign-in identity, and set the confirmation time on an unconfirmed row for the matching identity. At the moment of confirmation, it also makes the password entered at sign-up unusable in the sign-in service's account store (FR-007). That is its only write to the sign-in service's store. *(Added 2026-11-28.)*
  - **Guarantees the database enforces**: the path returns nothing to any caller. It can't delete a row. It can't change a confirmed row. It can't create a row that is already confirmed. It records every run.
  - **Audit records**: every run MUST write at least one audit record. A record holds only an event type from a fixed list, the time and the internal ID of the account concerned. It holds no email, password, secret, network address or free text. Signed-in people and the running site can't read audit records. Only operators with database administration access can read them for an investigation. Records are deleted after 90 days.
  - **Cleanup task**: the scheduled cleanup task is one of two other cross-account accesses. It MAY only:
    - delete audit records older than 90 days;
    - end sessions past their FR-027 limits (at the sign-in service too) and delete them;
    - delete per-address limit records older than 1 hour.

    It MUST NOT read email addresses, and each run MUST write an audit record. *(Changed 2026-11-28.)*
  - **Backup export**: the nightly export (FR-037) is the other. It reads the whole database, and each run MUST write an audit record. *(Added 2026-11-28.)*
  - **Review**: the pull request that adds the path MUST get the reviewer's explicit acknowledgement of the path and the cleanup task. The acknowledgement MUST be recorded in `checklists/validation.md` before this feature is released.
- **FR-033**: In hosted environments, only three things MAY reach this feature's data: the backend's own database connections, the sign-in service (for its own account store), and the audited nightly export (FR-037). Any automatic access the database host provides MUST have no access to the site's tables or to the sign-in service's account store, such as a web API it generates over the database, or its built-in roles. The hosted setup documentation MUST list every database role the host provides and say whether each one skips row-level access rules. No role that skips them may serve a request to the site's tables. An automated check MUST confirm that the host's roles and generated APIs can't reach this data, both locally and in the hosted environment.
- **FR-034**: If a credential that protects sessions or data access is exposed, it MUST be replaceable without a code change, by following steps written in the deployment documentation. These credentials are:
  - the sign-in service's access-credential signing keys;
  - the database role passwords;
  - the email delivery service's key, which the sign-in service uses to send mail;
  - the backend's session encryption key and network-address hashing key;
  - the database credential that CI uses for the backup export;
  - the backup encryption key and the off-site storage credential.

  When a signing key or the session encryption key is replaced, access credentials signed with the old key MUST be refused and every session MUST be ended. A credential that reaches a commit is treated as exposed (Constitution Principle II). The site holds no admin credential for the sign-in service. *(Changed 2026-11-28.)*
- **FR-035**: Every security requirement in this spec MUST hold both with the sign-in service's local stack and with the hosted service, and the same automated contract tests MUST check both. The settings that this spec depends on MUST have the same values locally and hosted, and an automated check MUST compare them. Those settings are the limits, the minimum password length, email confirmation, the access-credential lifetime, refresh rotation and the link lifetime. The backend's own rules (FR-016, FR-026, FR-027, FR-028, FR-030) MUST be the same in both. The free-plan settings MUST be confirmed on the hosted project before launch. *(Changed 2026-11-28.)*
- **FR-037**: *Added 2026-11-28 by the spec owner.* The database MUST be exported every night by an automated job in CI, because the free plan has no automatic backups.
  - **Contents**: the export holds everything needed to restore the site: the site's tables and the sign-in service's account store.
  - **Encryption**: it MUST be encrypted before it leaves the CI job, with a key whose private part is not stored in CI.
  - **Storage**: it MUST be stored off-site, outside the database host. It MUST NOT be kept as a CI artifact or in the repository (Constitution Principle II). Each export is kept for 30 days.
  - **Failures**: a failed export MUST notify the owner.
  - **Restore**: the restore steps MUST be written down and rehearsed before launch, in a throwaway environment that is deleted afterwards, never on a developer's machine (Constitution Principle IV).

### Threat Model

**Actors**: a visitor; a signed-in member; an attacker with no account; an attacker who holds an unconfirmed account for an address they don't own (a "squatter"); a later user of a shared device; and an attacker who has a stolen password list.

**Assets**: account email addresses and passwords, sessions (session cookies, and the access and refresh credentials the backend holds), confirmation and password reset secrets, audit records, and backup exports.

**Trust boundaries**:

- browser ↔ backend (only the session cookie, under FR-028 and FR-030);
- backend ↔ sign-in service (the backend holds every session's credentials; no admin credential);
- sign-in service ↔ database (its own account store, and the FR-024 path into the site's tables);
- backend ↔ database (the row-level rules in FR-019 limit the backend itself);
- CI ↔ database and off-site storage (the nightly export, FR-037);
- the email channel (whoever controls the inbox can open its links).

| Threat | Addressed by |
|--------|--------------|
| Finding out which emails are registered through sign-in (timing accepted, Clarifications 2026-11-28) | FR-015, FR-016, SC-006 |
| Finding out which emails are registered through sign-up or resend | FR-003, FR-012, FR-026 |
| Guessing a password, or trying stolen lists across many accounts (only limited per address; accepted, Clarifications 2026-11-28) | FR-004, FR-016, SC-012 |
| Reading or changing another person's rows | FR-019, FR-024, FR-033, SC-010 |
| Reusing a session after sign-out or on a shared device | FR-017, FR-018, FR-027, FR-028, FR-029, SC-008, SC-013 |
| Stolen credentials through scripts or other sites, or cross-site request forgery | FR-028, FR-030, FR-032 |
| Losing the data, or leaking it through backups | FR-037, SC-017 |
| Guessing or leaking a confirmation or password reset secret | FR-010, FR-032, FR-036 |
| A squatter holding an account for someone else's address (prevented, Clarifications 2026-11-28) | FR-003, FR-007, FR-011, FR-012, FR-036, SC-015 |
| Misuse of the sync path into the site's tables | FR-024 |
| Secrets or personal data in logs | FR-006, FR-021, SC-014 |
| Credential exposure | FR-034 |
| Local and hosted settings drifting apart | FR-035 |

Values in research.md that go beyond the minimums stated here are plan choices. They can change without a spec change as long as these requirements still hold.

### Key Entities

- **Account**: one per person who signs up. The sign-in service holds the email address (unique, compared regardless of case), the protected password and the confirmation state. The site keeps its own copy of the email, whether it is confirmed, when the account was created, and when the email was confirmed (FR-024). An account is either unconfirmed (account holder) or confirmed (member).
- **Email confirmation**: a single-purpose link sent to an account's email address by the sign-in service. Belongs to one account, stops working 1 hour after it is sent, and can confirm that account's email. The sign-in service stores it, not the site.
- **Password reset link**: a single-purpose link sent by the sign-in service, after confirmation or on request, that lets the address owner set the account's password (FR-036). It stops working 1 hour after it is sent. The sign-in service stores it, not the site.
- **Signed-in session**: the state of a person being signed in on a device. It is held by the site's backend, and the browser holds only its cookie. It belongs to one account, starts at sign-in or when a password is set from a reset link, and ends on the events in FR-029, at the latest 7 days without use or 30 days after it started. The backend keeps the sign-in service's short-lived access credential and refresh credential for it, encrypted (FR-027, FR-028).
- **Backup export**: one nightly, encrypted copy of the database, stored off-site for 30 days (FR-037).
- **Audit record**: one per run of the sync path or the cleanup task (FR-024). Holds an event type, a time and the internal ID of the account concerned. Kept for 90 days.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A first-time visitor can complete sign-up in under 1 minute.
- **SC-002**: 95% of confirmation emails arrive within 2 minutes of sign-up or of asking for a new one, while the site-wide email limits (FR-012) have not been reached.
- **SC-003**: A member can sign in in under 15 seconds from opening the sign-in page.
- **SC-004**: 100% of the acceptance criteria (AC1.1–AC1.5, AC2.1–AC2.6, AC3.1–AC3.3, AC4.1–AC4.2) pass when tested by a person using the site.
- **SC-005**: In testing, 0 duplicate accounts can be created for the same email, including with different letter case.
- **SC-006**: The failed sign-in message is word-for-word identical for wrong passwords and unregistered emails in 100% of test attempts.
- **SC-007**: Every page and state in this feature has zero accessibility violations under automated checks and can be completed by keyboard alone.
- **SC-008**: After sign-out, the person's email and account details appear on 0 of the routes and states in `contracts/ui-routes.md`, including the `Signed in as {email}` header on public pages, through back-button navigation, pages restored from the browser's cache, or reopening earlier URLs. Other open tabs show the signed-out state within 2 seconds.
- **SC-009**: At a screen 360 pixels wide, 100% of the pages and states in this feature show no sideways scrolling and have no button or link smaller than the FR-023 tap size, under automated checks.
- **SC-010**: Database isolation tests cover each pair of database role and table in the site's schema, for read, insert, update and delete. The roles are the signed-in member role with a subject set, the same role with no subject, an empty subject or a subject for no account, and the database host's built-in roles. The tests find 0 cross-member rows readable or changeable, and 0 operations allowed beyond those in FR-019 and FR-024.
- **SC-011**: *Withdrawn 2026-11-28* (equal sign-in failure timing; accepted risk, Clarifications 2026-11-28).
- **SC-012**: In 100% of tests, on the local stack and hosted, once one visitor network address has made 150 sign-in attempts within 5 minutes, the next attempt from that address is refused with the FR-015 message, including with the correct password. Once one address has made 30 sign-up and confirmation-email requests within 5 minutes, the next one is refused with the wait message.
- **SC-013**: After sign-out, 100% of the account's sessions on every device are refused, and every refresh credential the sign-in service issued for the account is refused there too (while it is reachable). The browser holds no credential that could be copied. *(Changed 2026-11-28.)*
- **SC-014**: In automated tests covering sign-up, confirmation, asking for a new confirmation email, sign-in, sign-out and `GET /api/me`, the site's logs contain 0 passwords, confirmation or reset secrets, access or refresh credentials, session cookie values, or email addresses. Browser storage contains 0 sign-in credentials. Responses and emails contain 0 passwords, secrets or other people's email addresses.
- **SC-015**: In 100% of tests, on the local stack and hosted, these hold. *(Added 2026-11-28.)*
  - A sign-up by person A with person B's address leaves A unable to sign in at every step, both when B opens the original link and when B opens a resent one.
  - After any confirmation link is opened, the password entered at sign-up is refused.
  - After a password is set from a reset email, every session that existed before is refused.
- **SC-016**: In 100% of tests with a controlled clock, a session unused for 7 days, or started 30 days ago, is refused. It is also ended at the sign-in service once the cleanup task has run. *(Added 2026-11-28.)*
- **SC-017**: The nightly export succeeds on at least 29 of every 30 nights. Each export is encrypted and off-site within 1 hour of starting. The rehearsed restore, in the throwaway environment, brings back the same number of accounts that the export recorded. A synthetic canary account, kept in production for this purpose only, can then sign in. *(Added 2026-11-28.)*

## Assumptions

- An account holder who hasn't confirmed their email can't sign in (FR-011). Later features therefore see only confirmed members signed in. If a later feature doesn't say otherwise, a new capability needs a confirmed email (FR-011).
- Setting a password from a password reset email is now part of this feature (FR-036), because the spec owner's squatting decision depends on it. Feature 02 in `backlog.md` (password reset) needs revisiting, since most of it is now delivered here.
- With FR-007, the password entered at sign-up only ever serves to show the "confirm your email first" message (FR-011). It never signs anyone in. The sign-up form still asks for it, because FR-001 and feature-01.md do.
- Sign-up needs only an email and a password. Profile details come in feature 03.
- Sign-up no longer tells the person whether an email is registered (FR-003). This differs from feature-01.md AC1.3, which asked for a "sign in instead" message. The same message now includes a sign-in suggestion (Clarifications 2026-11-28).
- Minimum password length is 8 characters with no required mix of character types, following common current guidance. Passwords up to 72 bytes are allowed, which is at least 64 characters for plain letters, digits and symbols. The 72-byte limit exists because common password-protection methods ignore everything after 72 bytes, so a longer password would quietly work with only its first part (FR-004). Checks against leaked passwords aren't available on the sign-in service's free plan.
- Acceptance criteria IDs follow feature-01.md, so they are not in story order: Story 1 is AC1.x, Story 2 is AC3.x and AC4.x, and Story 3 is AC2.x.
- Confirmation links stop working 1 hour after they are sent, the sign-in service's default. The newest link always works.
- A signed-in session ends on the events in FR-029, at the latest 7 days without use or 30 days after it started, enforced by the site's backend. The sign-in service's own session timeouts are on its paid plan. The site stays on the free plan and upgrades as demand grows (Clarifications 2026-11-28). Sign-out always signs out every device, so no separate "sign out of all devices" button is needed. "Remember me" options are out of scope.
- The free plan has no automatic database backups, so the site relies on its own nightly export (FR-037).
- The sign-in service sends the confirmation and password reset emails, through the site's own account at the email delivery service, connected as its custom mail server. Its built-in mail can't be used, because it delivers only to the project team's own addresses. The email delivery service has been chosen, and is named in tasks.md. Its free plan sends at most 100 emails a day, which caps new members at about 50 a day (2 emails each).
- Out of scope for this feature (covered later in `backlog.md`): password reset (02), except setting a password from a reset email (FR-036), viewing or editing a profile (03), deleting an account (04), and the admin member list (05). Changing an account's email address is also out of scope.
