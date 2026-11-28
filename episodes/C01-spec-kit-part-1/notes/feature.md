# Feature: Membership Website for Learning to Build with AI

## Summary

A website for anyone who wants to learn to build with AI. Visitors can browse a library of videos and guides. Visitors who sign up for a free account become members. Members can download starter files, manage their own profile and get an email when new content is added. There is one admin, the site owner, who adds content and sees who has joined.

## Users

| Role | Who they are | What they can do |
|------|--------------|------------------|
| **Visitor** | Anyone who isn't signed in | Browse the library of videos and guides, sign up, sign in |
| **Member** | Someone with a free account who has confirmed their email | Everything a visitor can do, plus download starter files, edit their own profile, get new-content emails, sign out, delete their account |
| **Admin** | The site owner (one person only) | Add content, see the list of members |

## User Stories

1. As a visitor, I want to browse the videos and guides so I can see what's on offer before signing up.
2. As a visitor, I want to sign up for a free account so I can get member features.
3. As a member, I want to sign in and out so I can get to my account and leave it securely.
4. As a member, I want to reset my password from an email link so I can get back in if I forget it.
5. As a member, I want to edit my profile so my details stay current.
6. As a member, I want to download starter files so I can follow along with the guides.
7. As a member, I want an email when new content is added so I don't miss anything.
8. As a member, I want to delete my account so I can leave the site for good.
9. As the admin, I want to add videos and guides so the library grows.
10. As the admin, I want to see who has joined so I know how the community is growing.

## Acceptance Criteria

Each criterion is written to be tested by a person using the site.

### 1. Browse the library

- **AC1.1:** A visitor who isn't signed in opens the library and sees the list of videos and guides.
- **AC1.2:** A visitor who isn't signed in opens a video or guide from the library and can view it.
- **AC1.3:** A signed-in member sees the same library as a visitor.

### 2. Sign up

- **AC2.1:** A visitor enters an email that isn't registered and a password, and submits the sign-up form. An account is created and a confirmation email is sent to that address.
- **AC2.2:** A visitor tries to sign up with an email that's already registered. No second account is created, and the visitor sees a message that suggests signing in or resetting the password.
- **AC2.3:** After AC2.2, the admin member list shows that email only once.

### 3. Email confirmation

- **AC3.1:** A new account holder opens the link in the confirmation email. The account is marked as confirmed.
- **AC3.2:** An account holder who hasn't confirmed their email signs in and tries to download a starter file. They're told to confirm their email first, and the download doesn't happen.
- **AC3.3:** An account holder who hasn't confirmed their email can ask for a new confirmation email, and it arrives.
- **AC3.4:** An account holder who hasn't confirmed their email doesn't get new-content emails.

### 4. Sign in and sign out

- **AC4.1:** A member enters the correct email and password and is signed in.
- **AC4.2:** A member enters a wrong password, or an email that isn't registered. Sign-in fails, and the message doesn't say which of the two was wrong.
- **AC4.3:** A signed-in member signs out. Trying to download a starter file then asks them to sign in.

### 5. Password reset

- **AC5.1:** On the sign-in page, a person asks for a password reset for a registered email. A reset email with a link arrives at that address.
- **AC5.2:** A person asks for a reset for an email that isn't registered. They see the same message as in AC5.1, and no email is sent.
- **AC5.3:** A member opens the reset link from the email and sets a new password. They can then sign in with the new password, and the old password no longer works.
- **AC5.4:** A member opens a reset link that has already been used. They're told the link is no longer valid and are offered a new one.
- **AC5.5:** A member opens a reset link after it has expired. They're told the link is no longer valid and are offered a new one.

### 6. Profile

- **AC6.1:** A signed-in member opens their profile and sees their own details.
- **AC6.2:** A signed-in member changes their profile details and saves. The changes are still there after they sign out and back in.
- **AC6.3:** A signed-in member tries to open another member's profile, for example by changing the web address. They're refused and see none of the other member's details.
- **AC6.4:** A signed-in member tries to change another member's profile. They're refused, and the other profile doesn't change.
- **AC6.5:** A visitor who isn't signed in tries to open any member's profile. They're refused and asked to sign in.

### 7. Download starter files

- **AC7.1:** A signed-in, confirmed member clicks a starter file download, and the file downloads.
- **AC7.2:** A visitor who isn't signed in clicks a starter file download. They're asked to sign in, and nothing downloads.
- **AC7.3:** A visitor who isn't signed in opens a starter file's direct download address. Nothing downloads.
- **AC7.4:** After the visitor in AC7.2 signs in, they can download the file they asked for.

### 8. New-content email

- **AC8.1:** The admin publishes a new video or guide. Every confirmed member gets an email that names the new item and links to it.
- **AC8.2:** Account holders who haven't confirmed their email, and deleted accounts, don't get the email.
- **AC8.3:** Each member gets one email for each new item, not duplicates.

### 9. Delete account

- **AC9.1:** A signed-in member chooses to delete their account and is asked to confirm before anything happens.
- **AC9.2:** If the member cancels at the confirmation step, the account stays as it was.
- **AC9.3:** After the member confirms, they're signed out and can no longer sign in with that email and password.
- **AC9.4:** A deleted member no longer appears in the admin member list.
- **AC9.5:** A deleted member doesn't get any more new-content emails.
- **AC9.6:** A deleted member's email can be used to sign up again as a new account, with none of the old profile details.

### 10. Admin: add content

- **AC10.1:** The admin adds a video or guide with a title, a description and any starter files. It appears in the library.
- **AC10.2:** Anyone who isn't the admin, whether a visitor or a member, can't open the add-content page or add content.

### 11. Admin: see who has joined

- **AC11.1:** The admin opens the member list and sees each member's email, the date they joined and whether they've confirmed their email.
- **AC11.2:** A new sign-up appears in the member list.
- **AC11.3:** Anyone who isn't the admin can't open the member list.

## Edge Cases Covered

| Edge case | Covered by |
|-----------|-----------|
| The same email signs up twice | AC2.2, AC2.3 |
| A forgotten password | AC5.1–AC5.5 |
| An email that's never confirmed | AC3.2–AC3.4, AC8.2 |
| A member tries to open another member's profile | AC6.3–AC6.5 |
| A member deletes their account | AC9.1–AC9.6 |
| A download is attempted without signing in | AC7.2–AC7.4 |

## Assumptions

These defaults were chosen where the interview didn't settle the point. Change them if they're wrong.

- Visitors can view videos and guides in full. Only starter file downloads need an account.
- A reset link works once and expires after a short time.
- Deleting an account removes the member's personal data straight away.
- Only confirmed members can download starter files and get new-content emails.

## Open Questions

- Can members turn off new-content emails? If so, a criterion is needed such as: "A member who turns off emails gets no new-content emails."
- Can members change the email address on their account?
- Does the admin need to edit or remove content, or block members? These are out of scope for now.

## Out of Scope

- Paid tiers or payments
- More than one admin
- Comments, community features or member-to-member contact
- Public member profiles
