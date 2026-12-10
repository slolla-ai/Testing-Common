# Test Plan: Delete User Fix — Truthful, All-or-Nothing User Deletion (FS-3094 / FS-2462)

**Feature**: Delete User Fix — `FS-3094` (production analysis) fixed by `FS-2462-user-delete-consistency`
**Jira Epic**: [FS-2462](https://safefleet.atlassian.net/browse/FS-2462) — Cross-Schema User Record Consistency
**Related analysis**: [FS-3094](https://safefleet.atlassian.net/browse/FS-3094) (linked as Relates)
**Components under test**: px-web-app (Users page, Delete User dialog, Add User and edit views), px-user-service, px-account-service, px-asset-service, px-pipeline-service and px-auth0-service (the areas a user change is replicated to)
**Spec source**: `specs/FS-2462-user-delete-consistency/spec.md` (fus1on-sdd repo, branch `FS-2462-user-delete-consistency`; spec status **Draft**)
**Test case sources**:
- [fs-3094-delete-user-e2e-ui-test-cases.md](./fs-3094-delete-user-e2e-ui-test-cases.md): 9 cases
- [fs-3094-delete-user-component-ui-test-cases.md](./fs-3094-delete-user-component-ui-test-cases.md): 9 cases

**Test levels in this plan**: E2E UI (manual execution) + Component UI (component-level, stubbed backend).
**Status**:
- E2E UI: all 9 cases published as Zephyr Test issues **FS-3516 to FS-3524**, parented under FS-2462, linked to FS-3094. Approved 2026-11-24; all 9 now **Closed** in Jira with EMTE entered (total 5.25 hours). See §6.1 for execution notes.
- Component UI: all 9 cases are `Status: Open` with EMTE pending. They need test-reviewer approval and EMTE values before they are published to Jira.

---

## 1. Purpose

Validate that when a super admin deletes (or creates or edits) a user, the outcome they are shown matches what actually happened across the platform. A change either takes effect in every area, including removing the person's ability to sign in on a delete, or it is refused with every obstacle named and the user left exactly as before. The plan also confirms that a user's historical activity (records they created) no longer blocks deletion, and that those records survive with no identifiable creator.

The FS-3094 production analysis is the reason for the work: of 35 deletions observed over 2 days, 27 left the platform inconsistent while the administrator was told the deletion succeeded.

---

## 2. Scope

### 2.1 In Scope (covered by this test plan and its 18 test cases)

| Group | Area | User Story / Requirement | Jira Keys |
|---|---|---|---|
| A. Truthful refusal (E2E) | Delete refused because of created records (before the FS-2462 schema fix) or current memberships; specific, actionable message; user retained and still able to sign in | US1-AC2, US1-AC3, FR-002 to FR-006, SC-004, SC-005 | FS-3516, FS-3517, FS-3522 |
| B. Complete deletion (E2E) | User with no history removed everywhere and can no longer sign in; every access level removed; no reappearance | US1-AC1, FR-001, SC-008 | FS-3519, FS-3520 |
| C. Deleting users with history (E2E) | Creator deleted once the fix is in place; created account, user and organization survive with no creator | US2-AC1 to US2-AC3, FR-010, FR-011, SC-003 | FS-3521 |
| D. Isolation and recovery (E2E) | Another user's access level is not removed by a key collision; a half-deleted user can be finished by retrying; outcome identical for any super admin | FR-001, FR-007, EC-1, EC-2 | FS-3518, FS-3523, FS-3524 |
| E. Delete User dialog (Component UI) | Dialog shows a named refusal instead of the generic error, lists every refusing area in one message, never reports success for an unreachable/timed-out area or after 30 seconds, shows success and closes on a completed delete, does not cite created records, clears a stale refusal on retry | US1-AC1, US1-AC2, US1-AC4, US2-AC1, US2-AC4, EC-4, EC-7, FR-002, FR-004 to FR-006, FR-010, SC-002, SC-003, SC-005, SC-008 | *Pending, not yet in Jira* |
| F. Creator display, create and edit (Component UI) | Record views show an empty creator rather than an error; Add User and edit views report a refused create or edit as not completed | US2-AC2, US2-AC3, US4-AC1, US4-AC2, FR-011 | *Pending, not yet in Jira* |

### 2.2 Out of Scope for this plan (tracked as gaps, see §7)

| Area | Why excluded here | Requires |
|---|---|---|
| Consistency check and reconciliation for operations (US3, FR-012 to FR-014a, SC-005a, SC-006, SC-007) | An operations tool and alerting path, not a super admin UI behavior | Integration / operations test cases once the check's interface is designed |
| Audit history completeness and timestamps (US5, FR-015 to FR-019, SC-009, SC-010) | Database-level history capture per record type, not visible on the Users page | Integration test cases against each record type's history store |
| Removal of orphaned saved settings (FR-014a) | No UI surface; verified through the consistency check | Integration test case |
| Concurrent edits by two administrators (FR-009a, EC-6) | Needs controlled timing across two sessions; not reproducible reliably by hand | Integration test case |
| Automatic completion of a temporarily failed change (FR-008, FR-009, US3-AC4) | Background retry behavior, not a UI outcome | Integration test case |
| CRM contact removal | Explicitly out of scope in the spec; behavior unchanged | None |
| Last remaining organization administrator | Explicitly out of scope in the spec (Edge Cases) | None |

---

## 3. Test Approach

- **Method**: E2E UI cases are executed manually against a non-production environment with real services. Component UI cases are executed against the px-web-app components with the user-service responses stubbed, so each scenario controls exactly which areas accept or refuse the change.
- **Technique**: Black-box and behavior-driven (Given/When/Then). Assertions are limited to what a super admin can observe: the dialog message, the success notification, the Users list, the ability to sign in, and access levels.
- **Automation**: 7 of 9 E2E cases and all 9 Component UI cases are `Candidate`. FS-3518 (access-level key collision) and FS-3523 (half-deleted user) are `Do Not Automate` because they need hand-prepared data states.
- **Shared background (E2E)**: a super admin who can delete users, a test organization with a Users page, and target users who each have an active sign-in identity and at least one access level.
- **Shared background (Component UI)**: a super admin signed in on the Users page, with create, update and delete responses stubbed per scenario. Delete scenarios type the existing confirmation phrase `CONFIRM DELETE` before pressing Delete.
- **Order of execution**: Component UI first (fast, isolates the message behavior), then E2E Group B (happy path), Group A (refusals), Group C (requires the FS-2462 schema change deployed), and Group D last.

---

## 4. Environments & Platforms

- **Environment**: non-production (dev / qa / test). No case runs against production.
- **Deployment states**: Group A cases FS-3516 and FS-3517 require the FS-2462 nullable audit-column change **not yet** deployed; FS-3521 requires it **deployed**. Schedule these on separate environments, or before and after the deployment.
- **Browsers**: Chrome (desktop) and Edge (desktop).
- **Roles**: at least two super admin accounts (FS-3524), plus prepared target users per scenario.
- **Test data setup required**:
  - A user who created at least one account, one user and one organization (FS-3516, FS-3517, FS-3521).
  - Users holding an alert group membership, a report recipient entry, an assigned asset, and all three (FS-3522).
  - A user with several access levels (FS-3520).
  - A user whose user key equals another user's access-level grant ID (FS-3518).
  - A half-deleted user with no sign-in identity and no access levels, still listed (FS-3523).
  - For Component UI: stub responses for success, single-area refusal, multi-area refusal, unreachable area, timeout and no response within 30 seconds.

---

## 5. Entry / Exit Criteria

**Entry criteria**
- The FS-2462 changes are deployed to the target environment in the state each group needs (see §4).
- px-web-app shows the refusal returned by the backend instead of the fixed generic message (needed for Group E; see §7).
- Test data per §4 is prepared.
- E2E Zephyr Test issues FS-3516 to FS-3524 exist under FS-2462 (confirmed; all now Closed).
- Component UI cases are reviewed, set to `Approved` with EMTE values, and published to Jira (pending).

**Exit criteria**
- Every in-scope case has been executed at least once and its result recorded in Jira.
- No open blocking defect against Group A or Group E. These back US1 (truthful outcome), the P1 story.
- No case finds a user who cannot sign in after a refused delete (SC-004).
- No case finds a success notification for a change that did not complete everywhere (SC-002).

---

## 6. Test Case Groups & Traceability

| Group | Test case | Level | Key | Traceability | Automation |
|---|---|---|---|---|---|
| A | Refused delete for a user who created records leaves them intact and able to sign in | E2E UI | FS-3516 | US1-AC2, US1-AC3, FR-002, FR-003, FR-005, SC-004, SC-008 | Candidate |
| A | Refused delete shows an actionable message instead of a generic error | E2E UI | FS-3517 | US1-AC2, FR-004, FR-005, SC-005 | Candidate |
| A | Membership blocks the delete, every blocker named, user can still sign in | E2E UI | FS-3522 | US1-AC2, US1-AC3, US2-AC4, FR-005, FR-006 | Candidate |
| B | User with no history is deleted everywhere and cannot sign in | E2E UI | FS-3519 | US1-AC1, FR-001, SC-008 | Candidate |
| B | User with several access levels is deleted completely and does not reappear | E2E UI | FS-3520 | US1-AC1, FR-001 | Candidate |
| C | User who created records can be deleted once the structural fix is in place | E2E UI | FS-3521 | US2-AC1 to US2-AC3, FR-010, FR-011, SC-003 | Candidate |
| D | Deleting a user does not remove another user's access level | E2E UI | FS-3518 | FR-001 | Do Not Automate |
| D | Retrying the delete of a half-deleted user completes it | E2E UI | FS-3523 | EC-1, EC-2, FR-007 | Do Not Automate |
| D | Delete outcome is the same whichever super admin performs it | E2E UI | FS-3524 | no clear traceability | Candidate |
| E | Refused delete keeps the dialog open and names the refusing area and obstacle | Component UI | Pending | US1-AC2, US2-AC4, FR-002, FR-004, FR-005, SC-002, SC-005 | Candidate |
| E | Several refusing areas listed in one message | Component UI | Pending | US1-AC2, EC-7, FR-005, FR-006 | Candidate |
| E | Unreachable area, timeout or no answer within 30 seconds is never shown as success | Component UI | Pending | US1-AC4, EC-4, FR-002, SC-008 | Candidate |
| E | Delete accepted everywhere shows success and closes the dialog | Component UI | Pending | US1-AC1, FR-002, SC-008 | Candidate |
| E | Created-record history is not presented as a refusal reason | Component UI | Pending | US2-AC1, FR-010, SC-003 | Candidate |
| E | Retrying a refused delete clears the earlier refusal | Component UI | Pending | FR-002, FR-005 | Candidate |
| F | Record whose creator was deleted displays no creator instead of an error | Component UI | Pending | US2-AC2, US2-AC3, FR-011 | Candidate |
| F | Refused user create is reported as not completed | Component UI | Pending | US4-AC1, FR-002, FR-005 | Candidate |
| F | Refused user edit is reported as not completed and previous details stay shown | Component UI | Pending | US4-AC2, FR-002, FR-005 | Candidate |

### 6.1 E2E UI execution status (from Jira)

| Key | Jira status | EMTE (hours) | Execution note in Jira summary |
|---|---|---|---|
| FS-3516 | Closed | 0.5 | Tested in Prod |
| FS-3517 | Closed | 0.25 | |
| FS-3518 | Closed | 0.75 | N/A, Dev testing |
| FS-3519 | Closed | 0.25 | |
| FS-3520 | Closed | 0.5 | |
| FS-3521 | Closed | 0.75 | |
| FS-3522 | Closed | 1.0 | N/A, no separate membership |
| FS-3523 | Closed | 0.5 | |
| FS-3524 | Closed | 0.75 | |
| **Total** | **9 of 9 Closed** | **5.25** | |

FS-3518 and FS-3522 were closed as N/A rather than executed as written. FS-3522's note says there is no separate membership, which also affects the membership examples in the first Component UI case (Group E); the reviewer should confirm those examples before approving it.

**Requirement coverage summary**: US1 and US2 (both P1) are covered at both levels. US4 is covered at Component UI level only (AC1, AC2). US3 and US5 have no UI surface and are out of scope for this plan (§2.2).

---

## 7. Risks, Assumptions & Known Gaps

- **px-web-app is not in the spec's Cross-Repo Implementation table.** The spec's Assumptions say surfacing the failure "may require changes in the web application and its backing API" and that those repos are not in scope as specified. Today `DeleteUserDialogComponent` (px-web-app) replaces every error with the fixed text "User Deletion is not working right now, please contact customer support…". That is what the local px-web-app clone shows (last commit 2026-07-08). FS-3517, which checks for a specific message instead of a generic error, has since been Closed in Jira, so the deployed app may already have been updated. Confirm against the current px-web-app before running the Group E refusal cases.
- **Exact refusal wording is not defined.** The spec requires the message to name the area and obstacle in actionable language but gives no exact text. The Component UI cases use placeholders (`{delete_error_message}`, `{obstacle}`) that the reviewer must fill in once the wording is agreed.
- **Element identifiers are pending.** Component UI cases reference `{delete_user_dialog}`, `{confirm_input}`, `{delete_button}`, `{add_user_view}`, `{edit_user_view}`, `{record_view}` and `{creator_field}`. Stable `data-testid` values should be agreed before automation.
- **The spec is still in Draft** and its component list is marked provisional. Re-check the cases if the spec is amended at plan time.
- **Deployment-state dependency.** FS-3516/FS-3517 and FS-3521 need opposite states of the FS-2462 schema change. Executing them on the same environment in the wrong order invalidates the results.
- **Operations and audit gaps.** No case in this plan proves the consistency check (US3) or audit history (US5). Sign-off on this plan alone does not sign off FS-2462.
- **Provenance**: the Component UI cases and this plan were generated with AI assistance from `spec.md` and the existing px-web-app components. Human review is required before Jira publication.

---

## 8. Roles & Responsibilities

- **Owning team**: Avengers
- **Test execution & result logging**: QA / manual testers assigned in Jira against FS-3516 to FS-3524 (and the Component UI issues once created)
- **Fix version**: `AV-11.30.26`
- **Provenance**: AI Influenced / Assisted, with human review before Jira publication

---

## 9. Deliverables

1. [fs-3094-delete-user-e2e-ui-test-cases.md](./fs-3094-delete-user-e2e-ui-test-cases.md): 9 Gherkin E2E UI test cases (mirrored at `specs/FS-3094/tests/e2e-ui-test-cases.md`)
2. [fs-3094-delete-user-component-ui-test-cases.md](./fs-3094-delete-user-component-ui-test-cases.md): 9 Gherkin Component UI test cases (mirrored at `specs/FS-3094/tests/component-ui-test-cases.md`)
3. This test plan (`fs-3094-delete-user-test-plan.md`, with a Word copy `fs-3094-delete-user-test-plan.docx`)
4. 9 Zephyr Test issues in Jira project FS, parented to FS-2462: **FS-3516 to FS-3524** (all Closed)
5. 9 additional Zephyr Test issues for Groups E and F, after review and approval
6. A close-out note recording pass/fail per case and stating the §2.2 / §7 gaps, especially the px-web-app scope question and the US3/US5 coverage gap
