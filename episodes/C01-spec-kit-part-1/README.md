# C01: Spec Kit, part 1. From an empty folder to a finished plan

**Video:** [Spec Driven Development: Make Claude Code Build It Right](https://youtu.be/SpluH7HP0OE)
**Feature:** 001, member accounts. A visitor can sign up, confirm their email, sign in and sign out.
**Spec Kit:** 1.3.4. **Commands covered:** constitution, specify, clarify, plan.
**Where it stopped:** a finished plan, and no code yet. No tasks either. Those come in C02.

## What's in this folder

| File | Made by | In the video |
|---|---|---|
| `constitution.md` | `/speckit.constitution` | The four standing rules. Members see only their own data, enforced in the database. No secrets in the repository. Every page passes accessibility checks. Anyone can run it from one documented setup. |
| `specs/001-member-accounts/spec.md` | `/speckit.specify`, then `/speckit.clarify` | The member-accounts spec, with clarify's answers written into it (see its Clarifications section). |
| `specs/001-member-accounts/checklists/requirements.md` | `/speckit.specify` | Spec Kit's own quality check of the spec. |
| `specs/001-member-accounts/plan.md` | `/speckit.plan` | The plan: a React front end, a Postgres database with row-level security, and a hosted sign-in service, all named generically on purpose. |
| `specs/001-member-accounts/research.md` | `/speckit.plan` | The decisions behind the plan. |
| `specs/001-member-accounts/data-model.md` | `/speckit.plan` | One account per person, tied to the sign-in provider's user ID, with no password column. |
| `specs/001-member-accounts/contracts/` | `/speckit.plan` | The account API, the pages and routes, and what any sign-in provider must do. |
| `specs/001-member-accounts/quickstart.md` | `/speckit.plan` | How to set it up and check each acceptance criterion by hand. |
| `notes/feature.md` | Me, from the interview | The whole membership site as the interview described it: sign-up, profiles, a library, downloads, emails and an admin area. Too much for one spec. |
| `notes/backlog.md` | Me | That list split into small features, in build order. Member accounts come first. |
| `notes/feature-01.md` | Me | The first feature on its own. This is what was handed to `/speckit.specify`. |

The files in `notes/` are my own habit, not part of Spec Kit.

## Use it

Copy `constitution.md` to `.specify/memory/constitution.md` in a project with Spec Kit installed, and copy `specs/` into the project root. Then run `/speckit.tasks`, which is where C02 picks up.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use, change and share these files, including in commercial work, as long as you say where they came from: "Based on the iCodedThat Build with me spec files (icodedthat.com)." Full repository: https://github.com/keithwillis/build-with-me-specs
