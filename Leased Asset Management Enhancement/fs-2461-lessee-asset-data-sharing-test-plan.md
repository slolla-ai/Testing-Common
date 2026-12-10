# Test Plan: Leased Asset Management Enhancement — Lessee Asset Upload with Data Sharing and Asset Matching Validation (FS-2461)

**Feature**: `FS-2461-lessee-asset-data-sharing`
**Jira Epic**: [FS-2461](https://safefleet.atlassian.net/browse/FS-2461) — Lessee Asset Upload Enhancement with Data Sharing and Asset Matching Validation
**Components under test**: px-web-app (Asset Settings → Leased Assets list, Import and Import Results views), backed by px-web-app-api and px-asset-service
**Spec source**: `specs/FS-2461-lessee-asset-data-sharing/spec.md` (fus1on-sdd, branch `FS-2461-lessee-asset-data-sharing`, last amended 2026-10-09, re-ratified `@v2` 2026-10-08)
**Test case source**: [fs-2461-lessee-asset-data-sharing-component-ui-test-cases.md](./fs-2461-lessee-asset-data-sharing-component-ui-test-cases.md): 38 cases
**Zephyr test cycle**: [FS-2461 cycle summary](https://safefleet.atlassian.net/jira/software/projects/FS/apps/628ce3d4-ed20-4ac9-91aa-6c6ab21a770a/1f1570b7-1896-4331-a997-66cd076264f1/cycle-summary-pr)
**Test level in this plan**: Component UI (manual execution)
**Status**: all 38 cases are Zephyr Test issues **FS-3097 to FS-3134**, parented to Epic FS-2461, and all are **Closed**. EMTE is 0.25 hours each (9.5 hours in total). Fix version `AV-10.31.26`, component Avengers.

---

## 1. Purpose

Validate that a lessor using Asset Settings → Leased Assets sees each leased asset's Data Sharing state correctly (**Yes**, **No** or **Mismatch**), with the records needing attention first, telemetry withheld whenever data is not shared, and an Import flow that uses the new `AssetName, VIN, DataSharing` template and reports results truthfully.

FS-2461 is the enhancement that took over the Leased Assets list's telemetry from FS-2324 (FS-2324 User Story 2 was dropped on 2026-10-09 in favour of this feature).

---

## 2. Scope

### 2.1 In Scope (covered by this test plan and its 38 test cases)

| Group | Area | Requirements | Jira Keys |
|---|---|---|---|
| A. Page states and columns | Nothing-selected state, no-records state pointing to Import, the five columns | FR-008, FR-021, FR-022, FR-024 | FS-3097, FS-3098, FS-3099 |
| B. Filter and ordering | Default Mismatch + Yes filter, Mismatch first across pages, adding and removing No, single-value filter, column sort and Clear sort, reset on changing organization | US3-AC1, AC1a to AC1c, FR-008a, FR-008b, FR-008c, FR-009, SC-005 | FS-3100, FS-3101, FS-3102, FS-3108, FS-3109, FS-3110, FS-3111 |
| C. Telemetry | Yes records show location and battery; No and Mismatch records hide them; Last Reported in the viewer's timezone | US3-AC1d, FR-010, FR-013b, SC-006 | FS-3103, FS-3104, FS-3115 |
| D. Lessee-driven Mismatch | Rename and rename back (auto-heal), VIN change / move / delete, deactivation does not cause Mismatch, re-import fixes a Mismatch without a duplicate, no notification | US2-AC1 to AC5, FR-005, FR-005a, FR-006, FR-006a, FR-006b, FR-014, SC-003, SC-007, SC-009 | FS-3105, FS-3106, FS-3107, FS-3131, FS-3134 |
| E. Search, paging, export, read-only | Search by asset name or VIN, rows per page, export matches the screen, Data Sharing not editable in the table | FR-011, FR-023, SC-008, Q35 | FS-3112, FS-3113, FS-3114, FS-3116 |
| F. Import view | Expected file stated, template has DataSharing, browse or drag and drop, wrong file type refused, cancel changes nothing, legacy IsDelete file rejected | US1-AC3, FR-003, FR-003a, FR-025, SC-002 | FS-3117, FS-3118, FS-3119, FS-3120, FS-3121, FS-3122 |
| G. Import Results | Yes and No rows shown correctly, summary counts, failures first with what was uploaded and why, failed rows not added, all-matched message, Exception Report matches the table, No row for an unleased trailer added as No, back returns to the list | US1-AC1, AC2, US4-AC1 to AC8, FR-007, FR-007a, FR-015, FR-016, FR-016a, FR-025a, SC-004 | FS-3123, FS-3124, FS-3125, FS-3126, FS-3127, FS-3128, FS-3129, FS-3130, FS-3132 |
| H. Access | Who can see the Leased Assets page | US3-AC3 to AC5, FR-012, FR-017, FR-017a, SC-010 | FS-3133 |

### 2.2 Out of Scope for this plan

| Area | Why excluded here | Where it is covered |
|---|---|---|
| Telemetry relay to external systems (FR-013a) | API behavior, not the Leased Assets screen | E2E API Test issues FS-3468 to FS-3474 (Approved, not yet Closed) |
| Billing of No and Mismatch records (FR-010 billing part, SC-006 billing) | Billing run is in px-asset-service, not visible on this screen | Integration / billing verification under FS-2324 |
| Pre-FS-2120 record name backfill (FR-005b) | Implementation deferred (task T063), not yet built | Add a case once T063 ships |
| Cross-organization E2E journeys | Separate test level | E2E UI cases in `specs/FS-2461-lessee-asset-data-sharing/tests/e2e-ui-test-cases.md` (11 cases, Status Open, not in Jira) |

---

## 3. Test Approach

- **Method**: manual execution of the 38 cases in the Zephyr test cycle. All 38 are marked `Do not automate` in Jira.
- **Format**: each case is written as Preconditions, optional Test Data (run once per row), Test Steps and Expected Result, as stored in Jira.
- **Shared preconditions**: the tester can open the web app, is logged in as a Lessor Organization Admin, the tester's organization leases trailers to a lessee organization whose trailers report location and battery data, and the tester has opened Asset Settings → Leased Assets.
- **Order of execution**: Group A first (page states), then F and G (import, which creates the records the list needs), then B, C and E on the populated list, then D (needs a lessee user to change trailers), and H last.

---

## 4. Environments & Platforms

- **Environment**: non-production (test), where the FS-2461 changes and the 2026-10-08 / 2026-10-09 follow-up fixes are deployed (px-asset-service PRs 16257, 16780, 17026, 17031, 17057; px-web-app PRs 16279, 16781, 17037; px-web-app-api PR 16258).
- **Browsers**: Chrome and Edge (desktop).
- **Roles**: Lessor Organization Admin, Super Admin, a user without either role (FS-3133), and a lessee organization user who can edit trailers (Group D).
- **Test data**: a lessee organization with Yes, No and Mismatch records spanning more than one page; one with no leased assets; import files using the `AssetName, VIN, DataSharing` template with matching, non-matching and missing-VIN rows; a legacy `IsDelete` file; a file of an unsupported type.

---

## 5. Entry / Exit Criteria

**Entry criteria**
- FS-2461 and its follow-up fixes deployed to the test environment.
- Test data per §4 prepared.
- FS-3097 to FS-3134 present in the Zephyr test cycle.

**Exit criteria (met)**
- All 38 cases executed and Closed in Jira.
- No open blocking defect against Groups B, C or D (the P1 behaviors: Data Sharing state and Mismatch).

---

## 6. Test Case Execution Status

| Group | Cases | Jira status | EMTE (hours) |
|---|---|---|---|
| A. Page states and columns | 3 | Closed | 0.75 |
| B. Filter and ordering | 7 | Closed | 1.75 |
| C. Telemetry | 3 | Closed | 0.75 |
| D. Lessee-driven Mismatch | 5 | Closed | 1.25 |
| E. Search, paging, export, read-only | 4 | Closed | 1.0 |
| F. Import view | 6 | Closed | 1.5 |
| G. Import Results | 9 | Closed | 2.25 |
| H. Access | 1 | Closed | 0.25 |
| **Total** | **38** | **38 of 38 Closed** | **9.5** |

Per-case results and evidence are recorded in the Zephyr test cycle linked above.

---

## 7. Risks, Assumptions & Known Gaps

- **FR-005b is untested.** Records created before FS-2120 can read Mismatch even when nothing was renamed; the fix (a one-time name backfill, task T063) is deferred. Expect such records in environments with old data, and do not log them as new defects.
- **Spec amendment pending sign-off.** The 2026-10-09 amendment (FR-005b, FR-013b) is marked "pending Lead sign-off" in the spec. FS-3115 already tests FR-013b's timezone behavior.
- **Relay coverage is not closed.** FR-013a (no location relayed outside the platform for No or Mismatch) is covered only by E2E API cases FS-3468 to FS-3474, still Approved rather than Closed.
- **E2E UI cases are not in Jira.** The 11 E2E UI cases on the feature branch are Status Open and have not been published.
- **All cases are manual.** Every case is `Do not automate`; regression of this screen depends on re-running the cycle by hand.

---

## 8. Roles & Responsibilities

- **Owning team**: Avengers
- **Fix version**: `AV-10.31.26`
- **Test execution & result logging**: QA, in the Zephyr test cycle for FS-2461

---

## 9. Deliverables

1. [fs-2461-lessee-asset-data-sharing-component-ui-test-cases.md](./fs-2461-lessee-asset-data-sharing-component-ui-test-cases.md): the 38 Component UI test cases, copied from Jira
2. This test plan (`fs-2461-lessee-asset-data-sharing-test-plan.md`, with a Word copy `fs-2461-lessee-asset-data-sharing-test-plan.docx`)
3. 38 Zephyr Test issues in Jira project FS, parented to FS-2461: **FS-3097 to FS-3134** (all Closed)
4. The Zephyr test cycle with per-case results
