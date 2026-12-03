<!--
SYNC IMPACT REPORT
- Version change: 1.0.0 → 1.1.0 (MINOR: one new principle added; nothing removed or redefined)
- Modified principles: none renamed or redefined (I–IV unchanged)
- Added sections:
  - Principle V. Mobile First (phone-first design, works at 360px with no horizontal
    scrolling, tap targets at least 44×44 CSS px, no hover-only interactions)
  - Development Workflow & Quality Gates: new gate 5 for the Principle V checks
- Removed sections: none
- Templates: not modified by this command (they read the constitution at runtime)
- Deferred TODOs: none
  - Note: the 44×44 CSS px tap target size is a concrete value picked for "big enough to tap"
    (it goes further than the WCAG 2.2 AA minimum of 24×24). Change it if a different size
    is wanted.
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

### V. Mobile First

Every page MUST be designed for a phone first and then widened for larger screens.

- Base styles target the narrowest screen. Larger layouts are added with `min-width` media
  queries, not by shrinking a desktop layout.
- Every page and state MUST work at a viewport 360 CSS pixels wide with no horizontal
  scrolling: no content cut off, overlapping, or wider than the viewport. Wide content such as
  tables MUST reflow or scroll inside its own container.
- Every button, link, and other interactive control MUST have a tap target at least
  44×44 CSS pixels, or enough spacing that the 44×44 area around it touches no other target.
- Interactions MUST NOT depend on hover. Menus, tooltips, and anything else revealed on hover
  MUST also open by tap and by keyboard focus. No information or action is available only on
  hover.
- Automated checks MUST load every route at a 360px-wide viewport in CI and fail if the page
  scrolls horizontally or a tap target is smaller than the minimum.

Rationale: many members will use the site on a phone. A design that starts on a phone keeps
working there, while a desktop design shrunk down usually breaks.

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
5. Mobile checks at a 360px viewport: no horizontal scrolling and no undersized tap targets
   on every route (Principle V).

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

**Version**: 1.1.0 | **Ratified**: 2026-11-10 | **Last Amended**: 2026-11-28
