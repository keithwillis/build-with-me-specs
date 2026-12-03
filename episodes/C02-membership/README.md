# C02: Spec Kit, part 2. From the plan to working, checked code

**Video:** [GitHub Spec Kit Tutorial Part 2: Build a Members Area](https://youtu.be/w9b609PH9T0) *(out Tuesday, December 8)*
**Feature:** 001, member accounts, the same feature as C01.
**Spec Kit:** 1.4.5. **Commands covered:** tasks, analyze, checklist, implement, converge.
**Where it stopped:** the feature built and checked against its spec. What was still open is listed in `tasks.md`
(the unticked tasks) and in `checklists/validation.md`.

## What's new since C01

| File | Made by | In the video |
|---|---|---|
| `specs/001-member-accounts/tasks.md` | `/speckit.tasks`, then `/speckit.implement` and `/speckit.converge` | The plan broken into 173 small, ordered build steps. 145 are ticked done; the rest need a person or the hosted project. The last phase, Convergence, is what converge added after the build. It names the database host and sign-in provider I chose. |
| `specs/001-member-accounts/analyze-report.md` | `/speckit.analyze` | 30 places where the spec, plan and tasks disagreed, before the fixes, and what was changed for each one. |
| `specs/001-member-accounts/checklists/security.md` | `/speckit.checklist` | A security checklist of the requirements themselves: sign-in, sessions, and who can read which rows. |
| `specs/001-member-accounts/checklists/validation.md` | `/speckit.implement` | The record the pull request needs: the automated results, the manual checks, and what the reviewer must acknowledge. |
| `constitution.md` | `/speckit.constitution` | Now version 1.1.0, with a fifth principle, Mobile First, and a fifth merge gate. |
| `specs/001-member-accounts/` (the rest) | analyze, checklist and converge | The spec, plan, research, data model, contracts and quickstart, with the fixes those steps made. |

The files in `notes/` haven't changed since C01. They are my own habit, not part of Spec Kit.

## What's in this folder

Everything from C01 (see [C01's README](../C01-spec-kit-part-1/README.md)), plus what C02 adds. This folder is
complete on its own: you don't need C01's folder as well.

## Use it

Copy `constitution.md` to `.specify/memory/constitution.md` in a project with Spec Kit installed, and copy `specs/`
into the project root. Then run `/speckit.implement` to generate your own code. If you use a different database host
or sign-in provider from the one named in `tasks.md`, run `/speckit.tasks` again with yours first.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use, change and share these files, including in commercial work, as long as you say where they came from: "Based on the iCodedThat Build with me spec files (icodedthat.com)." Full repository: https://github.com/keithwillis/build-with-me-specs
