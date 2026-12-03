# Validation record: 001-member-accounts

For the pull request (tasks.md T148, T149). Automated results are from the implementation run on
2026-11-28/29 against the local stack (Supabase CLI 2.98.1, Postgres 17.6), on macOS with Node 24.22.

## Automated (quickstart.md "Automated validation")

| Command | Result |
|---------|--------|
| `npm run lint` (ESLint, Prettier, type checks of all five workspaces, no-hover-only) | pass |
| `npm run secrets:scan` (history and every committable file) | pass, no leaks |
| `npm run test:db` | 168 passed, 3 skipped (the hosted-only role inventory) |
| `npm run test:api` (unit, integration, credential rotation) | 10 + 94 + 4 passed |
| `npm run test:contract` (local stack) | 68 passed, 1 skipped (case 20, hosted only) |
| `npm run test:web` (validation, components, pages) | 23 + 64 passed |
| `npm run test:e2e`, `desktop-chromium` | 92 passed (three consecutive runs) |
| `npm run test:e2e`, `mobile-360` | 47 passed |
| `npm run test:e2e`, `desktop-firefox` | **not run**: Firefox could not start in the implementation environment (macOS sandbox denied its content process). CI runs it on Ubuntu. |
| `npm run test:backup` | 5 passed |

Still to do for this record:

- [ ] Every automated command from a **clean clone**, following README.md exactly (the runs above
      used the working tree).
- [ ] `desktop-firefox` green (CI).

## Manual scenarios (quickstart.md 1–18)

Not yet done. They need a person, and scenario 18 needs a screen reader. Record each result here.

| # | Result | Notes |
|---|--------|-------|
| 1–17 | | |
| 18 keyboard only | | `e2e/tests/keyboard-only.spec.ts` automates the keyboard part (scenarios 1, 5, 7, 10, 12) |
| 18 VoiceOver or NVDA | | |

## Reviewer acknowledgements (T149)

The pull request must get the reviewer's explicit acknowledgement of each of these, recorded here.
It doesn't merge without them.

| Item | Where | Acknowledged by / date |
|------|-------|------------------------|
| The audited path: the three triggers on `auth.users` (`sync_member_created`, `disable_signup_password`, `sync_member_confirmed`) and the `app_owner` cleanup policies, including ending expired sessions | spec FR-024; plan.md Constitution Check; `db/migrations/003`–`008` | |
| The backup export, run as `postgres` | plan.md "Note on the backup export"; `db/migrations/010`; `docs/backup-restore.md` | |
| The reading of Principle I for Supabase Auth's own `auth` schema | plan.md "Note on the sign-in provider's account store" | |
| The backend's session store (`web_sessions`) | data-model.md "Web session"; `db/migrations/005` | |
