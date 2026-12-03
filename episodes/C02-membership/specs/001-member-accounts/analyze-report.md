# Specification Analysis Report: Member Accounts

**Feature**: `001-member-accounts` | **Date**: 2026-11-28 | **Command**: `/speckit-analyze`

**Documents read**: spec.md, plan.md, tasks.md, data-model.md and the constitution (v1.1.0). contracts/account-api.yaml and research.md were also checked for specific details.

This is the report as it stood **before** the fixes. The "Remediation" section at the end lists what was changed for each finding.

## Findings

| ID | Category | Severity | Location(s) | Summary | Recommendation |
|----|----------|----------|-------------|---------|----------------|
| D1 | Constitution | **CRITICAL** | constitution.md:111-113; plan.md:80; spec.md (missing) | Sign-up and confirmation reach other accounts' rows through `account_system`/`account_fn`, whose policies are `USING (true)`. The constitution says cross-member access "MUST be explicit in the spec". Only the plan describes it. The spec never mentions it, and no task records the reviewer acknowledgement the plan asks for. | Add an FR or Assumption to spec.md stating the audited pre-sign-in path. Add a task to record the reviewer's acknowledgement in the PR. |
| D2 | Constitution | HIGH | data-model.md:13, 152; plan.md:80; tasks T112 | The resend (`POST /api/confirmation-email`) is a **signed-in member request**, but it runs as `account_system` through the cross-account functions. The plan's justification covers only flows with no signed-in member. Principle I expects member requests to be limited by per-member policies. | Extend the plan's Constitution Check to cover the resend and justify it, or run the subject lookup as `app_member`. |
| I1 | Inconsistency | HIGH | data-model.md:46; research.md:122; tasks T024, T110 | `members_fn_update` has `USING (email_confirmed_at IS NULL)` and no `WITH CHECK`. Postgres reuses USING as WITH CHECK, so the new row (`email_confirmed_at = now()`) fails the policy. As written, `complete_confirmation` can never confirm an account. | Add `WITH CHECK (true)` (or a check that allows only the NULL→timestamp change). T098 should assert that this succeeds. |
| I2 | Inconsistency | HIGH | data-model.md:11, 16, 130; tasks T028, T059, T103 | Every table has `FORCE ROW LEVEL SECURITY`, and `app_owner` is "Bypasses RLS: No" with no policies granted to it. That makes `db:cleanup` (T028) a silent no-op, so FR-022's "discard pending password on expiry" and the 24 h `client_hash` and 90-day retention never happen. The T059 fixtures and T103's seeded expired token also fail when they write through `app_owner`. | Add explicit, column-limited `TO app_owner` policies for cleanup and audit them. Give fixtures a test-only seed path. Add a test that cleanup actually changes rows. |
| I3 | Inconsistency | MEDIUM | plan.md:7; tasks.md:14, T003, T005, T008-T009, T015, T034, T038-T039, T123 | The plan says every document in this feature uses generic vendor names and that vendors are chosen at deployment time. tasks.md picks Supabase and names it throughout. | Record the vendor decision in plan.md and research.md, or keep Supabase out of tasks.md until T015 passes. |
| U1 | Underspecification | MEDIUM | tasks T017, T008; contracts/account-api.yaml:168; research.md:62 | The password maximum is 128 characters, but bcrypt (`bcryptjs`, and probably the hosted provider's own hashing) uses only the first 72 bytes. Longer passwords would be silently truncated. | Add the 72-byte limit to T015's checks. Cap passwords at 72 bytes when bcrypt is used, or require argon2id. |
| U2 | Underspecification | LOW | spec.md:108, 165; tasks T017, T070 | FR-004 has no maximum length, but the contract and tasks reject passwords over 128 characters with `too_long`. | Add the maximum and its message to FR-004. |
| E1 | Coverage | MEDIUM | tasks T014, T119 | T119's no-hover-only check runs inside `npm run lint`, but the CI workflow in T014 never runs `lint`. | Add `lint` to the CI steps in T014. |
| E2 | Coverage | MEDIUM | spec.md:151 (SC-002); data-model.md:78 | `delivery_id` is stored "to measure SC-002", but no task builds that measurement. | Add a task for a delivery-latency check, or mark SC-002 as a post-launch metric. |
| E3 | Coverage | MEDIUM | tasks T023, T123 | T023 "runs in the staging pipeline", but no task creates that pipeline. The only run is the manual one in T123. | Add a task for the staging CI job, or state that T123 is the gate. |
| E4 | Coverage | MEDIUM | plan.md:94-99 | The plan asks the spec owner to take a "second look" at the FR-022 takeover risk. No task tracks that sign-off. | Add a task (before T072) to record the spec owner's decision. |
| A1 | Ambiguity | LOW | tasks T038 | "Run T030 with both adapters and confirm it passes locally": the hosted adapter needs credentials, which conflicts with Principle IV for local runs. | Run only the local adapter here and leave hosted to T123. |
| F1 | Inconsistency | LOW | plan.md:82 vs 84 | The Principle III row says "24 px targets"; Principle V and FR-023 require 44 px. | Change it to 44 px. |
| F2 | Terminology | LOW | data-model.md:22; spec.md:21-25 | The `members` table and the `app_member` role also hold and serve unconfirmed "account holders", which the spec does not call members. | Add a note in data-model.md, or rename the table. |
| F3 | Terminology | LOW | spec.md:37-78, 153 | AC numbering is out of order (Story 2 uses AC3.x/AC4.x, Story 3 uses AC2.x). Scenario US1 #6 has no AC ID, so SC-004's "AC1.1–AC4.2" leaves it out. | Give it an ID (for example AC1.6) and add it to SC-004. |

## Coverage Summary

| Requirement | Has Task? | Task IDs | Notes |
|---|---|---|---|
| FR-001 | ✅ | T063, T066, T072, T074 | |
| FR-002 | ✅ | T016, T018, T024, T062, T068 | |
| FR-003 | ✅ | T063, T068, T072 | |
| FR-004 | ✅ | T016-T018, T065, T070 | see U2 |
| FR-005 | ✅ | T046, T047, T067, T072 | |
| FR-006 | ✅ | T040, T041, T121 | see U1 |
| FR-007 | ✅ | T099, T104, T111 | blocked by I1 |
| FR-008 | ✅ | T098, T105 | |
| FR-009 | ✅ | T099, T103, T114 | |
| FR-010 | ✅ | T040, T098 | |
| FR-011 | ✅ | T030, T106, T113 | |
| FR-012 | ✅ | T062, T100, T107, T112 | see D2 |
| FR-013 | ✅ | T108, T113 | |
| FR-014 | ✅ | T084, T090 | |
| FR-015 | ✅ | T085, T086 | |
| FR-016 | ✅ | T032, T083, T015, T039 | hosted throttle depends on T015 |
| FR-017 | ✅ | T087, T091 | |
| FR-018 | ✅ | T088, T092 | |
| FR-019 | ✅ | T021, T078, T089 | |
| FR-020 | ✅ | T050-T052, T077, T097, T117, T118, T125 | |
| FR-021 | ✅ | T044, T121 | |
| FR-022 | ✅ | T064, T072, T099, T109, T111 | discarding on expiry is blocked by I2 |
| FR-023 | ✅ | T049, T058-T061, T076, T093-T096, T115, T116, T119 | see E1 |
| SC-002 | ⚠️ | none | see E2 |
| SC-005 | ✅ | T062, T068 | |
| SC-006 | ✅ | T086 | |
| SC-007 | ✅ | T077, T097, T117, T118 | |
| SC-008 | ✅ | T088 | |
| SC-009 | ✅ | T058-T061, T076, T093-T096, T115, T116, T120 | |

SC-001, SC-003 and SC-004 are left out because they are measured by people using the site, not built. The plan's p95 goal is covered by T122.

## Constrained-Field Coverage

| Field | Canonical Location | Implementing Tasks | Notes |
|---|---|---|---|
| `Account.id`, `.created_at` | data-model.md:28, 31 | T024 | ✅ |
| `Account.email_normalized` | data-model.md:29 | T018, T024, T071 | ✅ 254 characters and lower/trim match T016 |
| `Account.auth_subject` | data-model.md:30 | T024, T071 | ✅ |
| `Account.email_confirmed_at` | data-model.md:32 | T024, T089, T110 | ✅ field matches; the policy problem is I1 |
| `Email confirmation.*` (10 fields) | data-model.md:69-78 | T025, T041, T071, T110 | ✅ the `reason` values and 24 h expiry match |
| `Email confirmation.pending_password_hash` | data-model.md:73 | T025, T028, T041, T071, T110 | ✅ field matches; cleanup is broken by I2 |
| `Auth event.*` (5 fields) | data-model.md:115-119 | T026, T028, T041, T071, T110 | ✅ |
| `local_signin.*` (10 fields) | data-model.md:165-167 | T027, T032 | ✅ |

No field citations are unresolved and no task contradicts a field constraint.

**Constitution alignment issues:** D1 (critical) and D2. Principles II–V are covered. E1 weakens the no-hover check.

**Unmapped tasks:** none that matter. T015, T023, T039 and T123 are vendor checks that support research R-03 and R-13.

## Metrics

- Total requirements: 23 FRs + 6 buildable SCs = 29
- Total tasks: 125
- Coverage: 28/29 (96.6%), with SC-002 uncovered
- Ambiguity count: 1
- Duplication count: 0
- Critical issues: 1

## Remediation (applied 2026-11-28)

| ID | Fixed in | Change |
|----|----------|--------|
| D1 | spec.md, plan.md, tasks.md | New **FR-024** states the audited path (duplicate check, confirmation link, resend): outcome-only, no deletes, no changes to confirmed accounts, every use recorded, reviewer acknowledgement required. New **T127** gets and records that acknowledgement in the PR. |
| D2 | plan.md, data-model.md, tasks.md | The Constitution Check note now covers the resend and explains why it uses the audited path (`app_member` must never read confirmation rows). `issue_confirmation_for_subject` is limited to the verified subject's own rows; T098 tests this. |
| I1 | data-model.md, tasks.md | `members_fn_update` now has `WITH CHECK (true)`. T024 requires it and T098 asserts that `complete_confirmation` succeeds under the policy. |
| I2 | data-model.md, plan.md, tasks.md | Narrow `TO app_owner` cleanup policies on `email_confirmations` and `auth_events`, plus a `cleanup_run` audit event. T022 adds `db/tests/cleanup.test.ts`; T025, T026 and T028 build and run it. Fixtures (T059) use the real functions, and use the local-only `DATABASE_URL_TEST_ADMIN` (added in T003) for states the functions can't produce, such as T103's expired token. |
| I3 | plan.md, tasks.md | The plan's naming rule now covers the design documents only and says the vendors are chosen in tasks.md, subject to T015. Supabase is still named only in tasks.md. |
| U1 | spec.md, plan.md, data-model.md, contracts, tasks.md | The password maximum is 72 bytes in UTF-8 (refused, never truncated). argon2id is preferred for the pending hash. T015 checks the provider's hashing and truncation, and T017 and T040 test the byte limit. |
| U2 | spec.md, contracts | FR-004 and the edge cases state the maximum. The `field.password.too_long` message and `Credentials.password` were updated to match. |
| E1 | plan.md, tasks.md | CI (T014 and the plan's ci.yml line) runs `lint`, so T119 blocks merges. |
| E2 | plan.md, tasks.md | New **T128**: local Mailpit timing test (including retries) and a staging delivery-time script. T047 keeps retries within 60 s. T123 runs the script. |
| E3 | tasks.md | T023 names T123 as its gate. |
| E4 | plan.md, tasks.md | New **T126** (Phase 1) records the spec owner's FR-022 decision, and T072 waits on it. |
| A1 | tasks.md | T038 runs T030 with the local adapter only; the hosted run happens in T123. |
| F1 | plan.md | The Principle III row now says 44×44 px. |
| F2 | data-model.md | A note says `members` and `app_member` include unconfirmed account holders. |
| F3 | spec.md, tasks.md | US1 #6 is now **AC1.6**. SC-004 lists every AC range, and an Assumption explains the ID order. |
