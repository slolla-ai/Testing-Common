# Test Plan: Bulk Device Upload — DMS Bulk Device Commands & Firmware Queuing at Scale (FS-1865)

**Feature**: `FS-1865-dms-bulk-command-queuing`
**Jira Epic**: [FS-1865](https://safefleet.atlassian.net/browse/FS-1865) — DMS Bulk Device Commands & Firmware Queuing at Scale (status **Done**)
**Components under test**: dms-web-app (bulk device selection, bulk command and firmware submission, command and firmware history views, notifications)
**Spec source**: `specs/FS-1865-dms-bulk-command-queuing/spec.md` (fus1on-sdd; closed 2026-10-13 on the owner's production confirmation)
**Test case source**: [fs-1865-dms-bulk-command-queuing-component-ui-test-cases.md](./fs-1865-dms-bulk-command-queuing-component-ui-test-cases.md): 19 cases
**Test level in this plan**: Component UI (manual execution)
**Status**: all 19 Component UI cases are Zephyr Test issues under FS-1865 and all are **Closed**. Four were closed with an N/A or environment note (§6). **No EMTE has been entered in Jira** for any of them.

---

## 1. Purpose

Validate that a DMS user (tech support or firmware engineer) can submit one large bulk job, either a device command or a firmware (FOTA) update, beyond the old 2,000-device per-request cap and up to the configured ceiling (default 10,000), and can then follow it through the UI: immediate acceptance with a job reference, live progress that advances batch by batch without manual action, a status for each lifecycle state, a completion notification that survives logging out, cancellation that keeps partial results, and a per-device outcome breakdown.

---

## 2. Scope

### 2.1 In Scope (covered by this test plan and its 19 test cases)

| Group | Area | Requirements | Jira Keys |
|---|---|---|---|
| A. Submission and limits | Above the old 2,000 cap accepted with a job reference; above the ceiling rejected with a clear message; 10,001+ selection blocked; legacy client-side validation skipped for bulk selections | US1-AC1 to AC3, EC-1, FR-002, FR-003, SC-001, SC-002 | FS-2271, FS-2272, FS-2162, FS-2171 |
| B. Progress and status | Live progress counts, automatic advance between batches, progress bar updates, stalled batch advancing on max-wait timeout, counts reconcile to the total, status for each lifecycle state | US2-AC1, US2-AC2, US3-AC1, FR-002, FR-010, FR-011, FR-018 | FS-2273, FS-2274, FS-2166, FS-2169, FS-2282, FS-2275 |
| C. Notification and cancellation | Completion notification retrievable after logout; cancelling an in-progress job keeps partial results | US3-AC2, US3-AC3, EC-7, EC-9, FR-012, FR-018, SC-005 | FS-2276, FS-2277 |
| D. Outcomes and invalid devices | All-invalid job completes with "nothing dispatched"; per-device breakdown; reason for a failed or invalid device; unsupported device reported invalid without failing the job; FOTA versus command outcome rendering | US5-AC1, US5-AC2, EC-2, EC-5, FR-015, SC-007 | FS-2278, FS-2279, FS-2280, FS-2281, FS-2170 |
| E. Device selection grid | Individual select button; Select All / Clear All | No spec traceability recorded in Jira | FS-2512, FS-2513 |

### 2.2 Out of Scope for this plan

| Area | Why excluded here | Where it is covered |
|---|---|---|
| End-to-end journeys (default-limit submission, 10,000-device ceiling, notification across logout/login, cancel while Processing, per-device validation failures, session expiry during acceptance, overlapping jobs from two users, notification bell link) | E2E UI level, not a single component | E2E UI Test issues FS-2160, FS-2161, FS-2163 to FS-2165, FS-2167, FS-2168, FS-2172 (all Closed) |
| Backend batching, async validation, max-wait timeout, ceiling enforcement, small-job synchronous validation, FOTA processing | Service behavior | Older BDD Test issues FS-2142 and FS-2144 to FS-2151 (Closed, no Test Type set) |
| Earlier manual UI checks | Superseded by the Component UI cases above | Manual UI Test issues FS-2143 and FS-2152 to FS-2159 (Closed, no Test Type set) |

---

## 3. Test Approach

- **Method**: manual execution. FS-2271 to FS-2282 are marked `Do not automate`; FS-2162, FS-2166 and FS-2169 to FS-2171 are `Candidate`; FS-2512 and FS-2513 have no automation value set.
- **Format**: FS-2271 to FS-2282 are written in Gherkin. FS-2162 and FS-2166 to FS-2171 are one-line descriptions. FS-2512 and FS-2513 use Summary, Objective, Preconditions and Steps sections. All are kept as written in Jira.
- **Shared background (Gherkin cases)**: the DMS user is signed in with permission to submit commands and firmware to their authorized devices, on the submission or command-history screen.
- **Order of execution**: Group E (selection) first, then A (submission), B (progress), C (notification and cancellation), and D (outcomes) once jobs have completed.

---

## 4. Environments & Platforms

- **Environment**: QA / test, with the FS-1865 changes deployed. Note FS-2279: per-device outcomes showed "expired" in QA.
- **Browsers**: Chrome and Edge (desktop).
- **Roles**: a DMS user with bulk command and firmware permissions.
- **Test data**: a fleet with well over 2,000 devices (and enough to exceed the 10,000 ceiling for FS-2272 and FS-2162), including devices that do not support the chosen command or firmware and devices that will fail, so invalid and failed outcomes appear.

---

## 5. Entry / Exit Criteria

**Entry criteria**
- FS-1865 deployed to the test environment.
- Test data per §4 prepared.

**Exit criteria (met)**
- All 19 Component UI cases executed and Closed in Jira.
- Epic FS-1865 is Done and the spec was closed on production confirmation (2026-10-13).

---

## 6. Test Case Execution Status

| Key | Test case | Group | Jira status | Note in Jira summary |
|---|---|---|---|---|
| FS-2271 | Bulk submission above the 2,000-device cap is accepted with a job reference | A | Closed | |
| FS-2272 | Submission above the configured ceiling is rejected with a clear message | A | Closed | |
| FS-2162 | UI behavior when selecting more than the maximum (10,001+) | A | Closed | |
| FS-2171 | UI skips legacy client-side validation for bulk selections | A | Closed | |
| FS-2273 | Live progress counts are visible on an in-progress job | B | Closed | |
| FS-2274 | Progress advances automatically between batches | B | Closed | |
| FS-2166 | Live progress bar updates as batches complete | B | Closed | |
| FS-2169 | Status updates when a batch stalls and advances via max-wait timeout | B | Closed | |
| FS-2282 | Live progress counts reconcile to the total targeted devices | B | Closed | |
| FS-2275 | Job status indicator reflects each lifecycle state | B | Closed | |
| FS-2276 | Completion notification retrievable after logout | C | Closed | |
| FS-2277 | Cancelling an in-progress job stops it and keeps partial results | C | Closed | |
| FS-2278 | All-invalid job completes with "nothing dispatched" | D | Closed | N/A |
| FS-2279 | Per-device outcome breakdown for a completed job | D | Closed | Showing "expired" as tested in QA |
| FS-2280 | Reason or category shown for a failed or invalid device | D | Closed | N/A |
| FS-2281 | Unsupported device reported invalid without failing the job | D | Closed | |
| FS-2170 | Job-type-specific outcomes (FOTA versus Command) | D | Closed | N/A |
| FS-2512 | Select button works | E | Closed | |
| FS-2513 | Select All / Clear All works | E | Closed | |
| **Total** | **19** | | **19 of 19 Closed** | **3 N/A, 1 environment note** |

---

## 7. Risks, Assumptions & Known Gaps

- **EMTE missing.** None of the 19 cases has EMTE entered in Jira, and the Gherkin cases still carry the placeholder "EMTE: {It must be updated by the test reviewer}". Effort for this feature cannot be reported until it is entered.
- **N/A closures.** FS-2278, FS-2280 and FS-2170 were closed as N/A, so the all-invalid outcome, the failure reason display and FOTA-versus-command rendering were not verified as written.
- **QA environment artifact.** FS-2279 recorded per-device outcomes showing "expired" in QA. Confirm whether that is expected in QA only or needs a defect.
- **Untyped legacy tests.** 18 older Test issues (FS-2142 to FS-2159) have no Test Type set, and FS-2142 to FS-2144 have no parent. They are listed in §2.2 only for completeness.
- **Superseded local file.** `Bulk device upload component-ui-test-cases.md` (committed 2026-08-06) holds the first 12 cases with Status Approved. The new file reflects their Closed state in Jira and adds the other 7.

---

## 8. Roles & Responsibilities

- **Owning team**: Telemetricians
- **Fix versions**: `TM`, `TM-07.31.26` (FS-2512, FS-2513)
- **Test execution & result logging**: QA, against the Jira Test issues listed in §6

---

## 9. Deliverables

1. [fs-1865-dms-bulk-command-queuing-component-ui-test-cases.md](./fs-1865-dms-bulk-command-queuing-component-ui-test-cases.md): the 19 Component UI test cases, copied from Jira
2. This test plan (`fs-1865-dms-bulk-command-queuing-test-plan.md`, with a Word copy `fs-1865-dms-bulk-command-queuing-test-plan.docx`)
3. 19 Component UI Test issues in Jira project FS, parented to FS-1865 (all Closed)
