# Build with me: the spec files

These are the files GitHub's Spec Kit wrote while I built a membership website, one episode at a time, on the iCodedThat YouTube channel.

**There is no code in this repository, on purpose.** You generate the code yourself, with your own AI coding tool. I use Claude Code. There are two reasons:

- **Code goes stale.** You might find this a year from now. Code I posted today would be missing a year of security patches. Generate it yourself and you start from today's versions. Keeping it patched after that is your job, and your AI tool can help with that.
- **You might pick a different technology than I did.** That's your decision to make, not mine.

Your code won't match mine, and that's fine. If it passes the checks in the spec, it's right.

## How this repository is laid out

There's one folder per episode, under `episodes/`. **Each folder is complete on its own.** It holds every file as it stood at the end of that episode, so you never have to combine two folders. A later episode's folder repeats the earlier files and adds what that episode created. Each episode folder has its own README that says exactly what's new.

| Episode | Video | Feature | Spec Kit commands covered | Folder |
|---|---|---|---|---|
| C01 | [Spec Driven Development: Make Claude Code Build It Right](https://youtu.be/SpluH7HP0OE) | Member accounts: from an empty folder to a finished plan | constitution, specify, clarify, plan | [`episodes/C01-spec-kit-part-1`](episodes/C01-spec-kit-part-1) |
| C02 | [GitHub Spec Kit Tutorial Part 2: Build a Members Area](https://youtu.be/w9b609PH9T0) *(out December 8)* | Member accounts: from the plan to working, checked code | tasks, analyze, checklist, implement, converge | [`episodes/C02-membership`](episodes/C02-membership) |

Every Tuesday after C02 builds one small feature from the backlog, and gets its own folder here.

Each episode also has a release on GitHub with a zip of its folder, if you'd rather download than clone.

## What each file is

Inside an episode folder:

| File | Made by | What it's for |
|---|---|---|
| `constitution.md` | `/speckit.constitution` | The project's standing rules. Every later step checks its work against them. |
| `specs/<feature>/spec.md` | `/speckit.specify`, then `/speckit.clarify` | What to build and why: user stories, requirements, and the acceptance criteria that say when it's done. No technology choices. Clarify's questions and answers are written into it. |
| `specs/<feature>/plan.md` | `/speckit.plan` | How to build it: the stack, the structure, and a check of the plan against the constitution. |
| `specs/<feature>/research.md` | `/speckit.plan` | The decisions behind the plan, and the options it turned down. |
| `specs/<feature>/data-model.md` | `/speckit.plan` | The data the feature stores, and the rules for it. |
| `specs/<feature>/contracts/` | `/speckit.plan` | The interfaces between the parts: routes, the API, and what the sign-in provider must do. |
| `specs/<feature>/quickstart.md` | `/speckit.plan` | How to set it up and check it works, step by step. |
| `specs/<feature>/checklists/` | `/speckit.specify`, `/speckit.checklist` | Quality checks on the spec itself ("unit tests for English"). |
| `specs/<feature>/tasks.md` | `/speckit.tasks` | The plan broken into small, ordered build steps. *From C02 on.* |
| `specs/<feature>/analyze-report.md` | `/speckit.analyze` | Where the spec, plan and tasks disagreed, and what was fixed. *From C02 on.* |
| `notes/` | Me, not Spec Kit | The interview I gave Claude Code before running specify, the backlog of features in build order, and the first feature's description. It's my own habit, not part of Spec Kit. |

## How to use these files

1. Install Spec Kit in a new project: see [github/spec-kit](https://github.com/github/spec-kit). Set it up for your AI tool.
2. Pick the episode you want to start from.
3. Copy its `constitution.md` to `.specify/memory/constitution.md` in your project. That folder's name starts with a dot, so your file browser may hide it.
4. Copy its `specs/` folder into the root of your project.
5. Run the next Spec Kit command after that episode. After C01, that's `/speckit.tasks`. After C02, the feature is built. Run `/speckit.implement` to generate your own code from the same files.
6. Check your build against the acceptance criteria in `spec.md`.

The constitution, spec and plan don't name a database host or a sign-in provider, so you can choose your own. From C02 on, `tasks.md` names the ones I chose. If yours are different, run `/speckit.tasks` again with your choice.

Never put keys or passwords in these files or in your repository. Keep them in a secrets manager.

## Versions

C01's files were made with Spec Kit 1.3.4, and C02 on uses 1.4.5. Each episode's README says which version made it. Spec Kit changes quickly, so a newer version may word things differently or have different commands. For example, tasks-to-issues moved out of Spec Kit's core into its GitHub extension.

## Ground rules

- **Issues and pull requests are turned off.** This is a record of what was made in each episode, so it doesn't change after the episode is out. Questions are welcome in the video's comments.
- **License: [CC BY 4.0](LICENSE).** You can use, change and share these files, including in commercial work, as long as you say where they came from. For example: "Based on the iCodedThat Build with me spec files (icodedthat.com)."
