<!--
SYNC IMPACT REPORT
- Version change: (unversioned template) → 1.0.0
- Modified principles (template placeholder → new title):
  - [PRINCIPLE_1_NAME] → I. Member Data Isolation in the Database (NON-NEGOTIABLE)
  - [PRINCIPLE_2_NAME] → II. No Secrets in the Repository (NON-NEGOTIABLE)
  - [PRINCIPLE_3_NAME] → III. Accessible Pages
  - [PRINCIPLE_4_NAME] → IV. One Documented Setup
  - [PRINCIPLE_5_NAME] → removed (user specified four principles)
- Added sections:
  - Security & Data Constraints (was [SECTION_2_NAME])
  - Development Workflow & Quality Gates (was [SECTION_3_NAME])
- Removed sections: none (fifth principle slot dropped)
- Templates: not modified by this command (they read the constitution at runtime)
- Deferred TODOs:
  - PROJECT_NAME inferred as "Membership Site" from the directory name; rename if a product
    name exists.
  - RATIFICATION_DATE set to 2026-11-10 (first adoption); change it if an earlier date applies.
-->

# Membership Site Constitution

## Core Principles

### I. Member Data Isolation in the Database (NON-NEGOTIABLE)

A member MUST be able to read or change only their own data. The database enforces this,
not application code alone.

- Every table holding member-owned data MUST have database-level access policies (for example,
  row-level security) that restrict each row to its owning member. The default is deny.
- The application MUST connect with a role that is subject to those policies. Roles that
  bypass them (superuser, service, or owner roles) MUST NOT serve member requests and are
  limited to migrations and audited admin tasks.
- A new member-data table MUST ship with its policies in the same migration that creates it.
- Automated tests MUST prove at the database layer that member A cannot read, insert, update,
  or delete member B's rows, including through queries that skip the application's filters.

Rationale: application-level filters get missed in one query or endpoint. Database policies
still hold when application code is wrong.

### II. No Secrets in the Repository (NON-NEGOTIABLE)

Credentials, API keys, tokens, private keys, connection strings with passwords, and real
member data MUST NOT be committed to the repository or its history.

- Configuration comes from environment variables or a secret manager at runtime.
- The repository MUST include a committed example file (for example, `.env.example`) listing
  every required variable with placeholder values only.
- Secret-bearing local files MUST be listed in `.gitignore`.
- Automated secret scanning MUST run before merge (and SHOULD run as a pre-commit hook).
  A detected secret blocks the merge.
- A secret that reaches any commit is compromised: it MUST be rotated right away. Removing
  it from history does not make it safe again.

Rationale: the site is public and the repository may become public. A leaked secret exposes
every member.

### III. Accessible Pages

Every user-facing page and state (including error, empty, loading, and signed-in views) MUST
meet WCAG 2.2 Level AA.

- Automated accessibility checks (for example, axe-core) MUST run against every route in CI
  and report zero violations before merge.
- New pages and components MUST be usable by keyboard alone, with visible focus, labelled
  form controls, and sufficient colour contrast.
- Features that automated tools cannot fully check (focus order, screen-reader
  announcements, dynamic content) SHOULD get a manual keyboard and screen-reader check, which
  is recorded in the pull request.

Rationale: a public membership site has to work for every member. Automated checks catch
regressions; manual checks cover what automation misses.

### IV. One Documented Setup

Anyone MUST be able to run the full site locally from a clean clone by following one
documented setup path.

- The README MUST contain a single setup section that lists prerequisites (with versions),
  configuration steps, and the commands to start the site, database included.
- Setup MUST NOT depend on undocumented tools, private credentials, or access to production
  systems. Local runs use generated or seeded sample data, never real member data.
- Any change that alters setup (new dependency, service, environment variable, or migration
  step) MUST update the setup documentation in the same pull request.
- CI SHOULD run the documented setup from scratch so drift fails the build.

Rationale: a setup that only one person can run is a single point of failure. A
reproducible setup lets anyone contribute, review, and verify the other principles.

## Security & Data Constraints

- Authentication is required for any route that returns member data. Unauthenticated
  requests get no member data.
- Admin or cross-member access, if a feature needs it, MUST be explicit in the spec, run
  through a separate audited path, and must not weaken Principle I policies for ordinary
  members.
- Logs, error messages, and analytics MUST NOT contain secrets or another member's data.
- Seed and test data MUST be synthetic.

## Development Workflow & Quality Gates

A pull request merges only when all of these pass:

1. Database isolation tests (Principle I) for every member-data table touched.
2. Secret scan with no findings (Principle II).
3. Automated accessibility checks with zero violations on every route (Principle III).
4. Setup documentation that matches the change (Principle IV).

Specs and plans MUST include a Constitution Check that states how the feature meets each
principle. Any deviation MUST be justified there and approved before implementation.

## Governance

This constitution overrides other project practices where they conflict.

- **Amendments**: proposed by pull request that edits this file, states the reason, and
  includes a migration plan for existing code that the change affects. An amendment takes
  effect when the pull request is approved and merged.
- **Versioning**: semantic versioning. MAJOR for removing or redefining a principle, MINOR
  for adding a principle or section or materially expanding guidance, PATCH for wording
  and clarifications.
- **Compliance**: every pull request review MUST confirm the quality gates above. Principles
  marked NON-NEGOTIABLE cannot be waived per feature; changing them requires an amendment.

**Version**: 1.0.0 | **Ratified**: 2026-11-10 | **Last Amended**: 2026-11-10
