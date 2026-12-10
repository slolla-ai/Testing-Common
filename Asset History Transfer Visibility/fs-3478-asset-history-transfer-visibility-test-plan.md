# Test Plan: Asset History Visibility After Account Transfers — Wabash (Phase 1) (FS-3478)

**Feature**: `FS-3478-asset-history-transfer-visibility`
**Jira Epic**: [FS-3478](https://safefleet.atlassian.net/browse/FS-3478) — Asset History Visibility After Account Transfers — Wabash (Phase 1). Stories: FS-3480 (px-asset-service), FS-3481 (px-asset-macro), FS-3482 (px-web-app), FS-3483 (px-app-config), FS-3484 (release gates)
**Components under test**: px-web-app Reports → Asset History (`/reports/asset-history`: table, paging, map playback, breadcrumbs, geofence names, "History available from" note), with behaviour supplied by px-asset-macro (access check, Wabash window), px-asset-service (transfer records, visibility decision), px-web-app-api (passes `meta.visibleFrom` through) and px-app-config (switches, Wabash organization key)
**Spec source**: `specs/FS-3478-asset-history-transfer-visibility/spec.md` (fus1on-sdd, tag `ratified/FS-3478-asset-history-transfer-visibility`, ratified 2026-11-23 by Rajesh Dodani); `contracts/web-app-history-note.md`, `contracts/app-config-keys.md`, `quickstart.md`. The `@v2` re-ratification (2026-11-26) adds only the px-web-app-api pass-through of `meta.visibleFrom` (T059–T060); it changes no test case here.
**Test case source**: [fs-3478-asset-history-transfer-visibility-component-ui-test-cases.md](./fs-3478-asset-history-transfer-visibility-component-ui-test-cases.md) — 27 cases
**Test levels in this plan**: Component UI, manual execution. API, database and log-level checks are owned by the development team's automated suites and the quickstart (see §2.2).
**Status**: All 27 cases are **Closed**. 22 were published to Jira as Zephyr Test issues **FS-3576 to FS-3597**, parented to FS-3478, and all 22 are **Closed** in Jira (closed 2026-12-10) with EMTE entered (10.7 hours in total). The other 5 (cases 1, 2, 3, 5 and 6) were closed in review and not published to Jira. See §6.1. Review history: [FS-3478 Test Case Review](https://claude.ai/artifact/XgEN7qctCNQMyMmuzTztZD) and the [FS-3478 test plan & manual UI test cases review doc](https://claude.ai/artifact/9fShytxS1kASYWzUgxHNuZ).

---

## 1. Purpose

Validate that Reports → Asset History shows each user only the trailer history FS-3478 allows. Stage 1: every customer's users get history only for trailers in their own accounts, while their own trailers, lessees' leased trailers and super administrators see exactly what they saw before. Stage 2: a non-master Wabash user sees a trailer's history only since it last arrived in their account(s) from one they cannot access, with the note "History available from {date}"; Wabash master-account users keep the complete history; nothing visible gives a normal empty result. Both switches restore today's behaviour when off.

---

## 2. Scope

### 2.1 In Scope (covered by this test plan and its 27 test cases)

| Group | Area | User Story / Requirement | Cases |
|---|---|---|---|
| A. Stage 1 access check | Own trailer unchanged under ENFORCE, OFF and LOG_ONLY; lessee leased trailer; super admin; fail closed; response time | US1-AC2–AC5, US5-AC2, FR-001, FR-003, FR-019, FR-020, SC-007, SC-008 | 1–6 |
| B. Wabash non-master window | Records only since arrival, note text and placement, note on empty result, range narrows only, range outside window, paging totals, map/breadcrumbs, geofence names, former and new account, back-and-forth, several accounts, UTC boundary, late data, never-transferred trailer, rebuilt past transfer | US3-AC1–AC7, US5-AC1, US2-AC4, FR-002, FR-007, FR-011–FR-014, FR-016–FR-018, SC-005 | 7–22 |
| C. Wabash master account | Admin, Read Only, With TVL see all stored records; former account periods after Master → A → B | US4-AC1, US4-AC2, FR-010, SC-006 | 23–24 |
| D. Other customers and switches | Non-Wabash transferred trailer unchanged; Wabash rule off; web app note flag off | US2-AC2, US5-AC2, US5-AC3, FR-009, FR-015, FR-017, FR-020 | 25–27 |

### 2.2 Out of Scope for this plan (tracked as gaps — see §7)

| Area | Why excluded here | Requires |
|---|---|---|
| Cross-customer request by trailer identifier returns empty (US1-AC1, SC-001) | The web app never offers another customer's trailers; only reachable by calling the API directly | API check on all six px-asset-macro routes (quickstart Stage 1 step 3) |
| LOG_ONLY would-deny log entry with user, trailer and view (US1-AC4, FR-003) | Log output only | quickstart Stage 1 step 2; Elastic export |
| One-week LOG_ONLY review in production (FR-004, SC-002) | Release gate, not a test | FS-3484 release gate; quickstart Stage 1 step 8 |
| Lessor gets empty asset history for leased-out trailers (US1-AC2) | No web-app screen offers lessors asset history | API check; lessors use the light-events API (FS-3096) |
| Scheduled Asset History report output unchanged (US1-AC3) | Runs as super admin in px-report-service; output file, not this screen | quickstart Stage 1 step 6 |
| Transfer records per method, never failing a transfer, nightly repair, kill switch (US2-AC1, US2-AC3, FR-005, FR-006, FR-008, SC-003) | Database rows and logs; no new screen (FR-008) | px-asset-service integration tests; quickstart Stage 2 steps 1–4 |
| Backfill idempotency and PO approximate-transfer list (FR-007, SC-004) | Database procedure and PO review | quickstart Stage 2 steps 5–6; FS-3484 gate |
| Asset → History tab (table and download) and Idle Assets history (FR-016) | Not reachable in the web app today (research R10) | API tests on px-asset-macro routes |
| px-report-service dev Wabash key 41 → 166 | Configuration change | px-app-config PR review |
| Wabash TaaS stakeholder acceptance (SC-009) | Business sign-off in production | Product Owner |
| E2E | Not requested for this run | — |
| Reports and alerts, other organizations' transfer rule, transfers between organizations, light-events API | Out of scope for the feature (spec Assumptions) | Later Epics |

---

## 3. Test Approach

- **Method**: Manual execution of all 27 Gherkin scenarios in the Component UI test case file. 4 are `Automation Recommendation: Candidate` (cases 8, 9, 21, 27: note rendering and a never-transferred trailer), 23 are `Do Not Automate` (need a transfer at a known time, a switch change with service restart, or a before/after baseline).
- **Technique**: Black-box, behaviour-driven (Given/When/Then). Results are checked only through what the user sees on Reports → Asset History: table rows, total count, paging, map playback and breadcrumbs, geofence names, the note, "No data found." and error messages.
- **Baseline**: before Stage 1 is enabled in QA, capture the Asset History result (records and total count) and load time for every trailer and range used in cases 1–6, 21 and 25–26, with both switches off. Those cases compare against it.
- **Shared background**: app_ui is accessible and loads without errors; Wabash organization key is configured (dev 166, QA and production 127); test users U-super, U-X, U-L, U-M, U-A, U-B and U-AB exist; test trailers have history on both sides of every transfer used.
- **Execution record**: Each scenario becomes its own Zephyr Test issue in Jira project FS under Epic FS-3478 once approved.
- **Order of execution** (follows decision D11 and FR-020):
  1. Baseline capture with `asset-history.access-check.mode=OFF` and `asset-history.wabash-rule.enabled=false` (case 2 OFF row).
  2. Group A under `LOG_ONLY` (case 2) then `ENFORCE` (cases 1, 3–6). Restart px-asset-macro after each change.
  3. Stage 2 only after Stage 1 is enforced: run the backfill, set `asset-history.wabash-rule.enabled=true`, restart px-asset-service, then Groups B and C.
  4. Group D last: case 25, then switch the Wabash rule off for case 26 and the web app note flag off for case 27.

---

## 4. Environments & Platforms

- **Environment**: QA (Wabash organization 127) first; dev (166) acceptable for early runs. Production read-only for post-release checks.
- **Browser**: px-web-app in a supported desktop browser. Display time zone set per user; case 19 uses America/Los_Angeles.
- **Configuration**: `asset-history.access-check.mode` (px-asset-macro), `asset-history.wabash-rule.enabled` (px-asset-service) and the web app note flag in `environment.*.ts`. Property changes need a service restart.
- **Test data setup required**:
  - Users per the Background table, including U-M with Admin, Read Only and With TVL access levels on the Wabash master account (case 23).
  - Wabash trailer T-W1 transferred Master → A at a recorded time T, later A → B and B → A for cases 15–17, with history records on each side, more than one page after T (case 12), distinct locations (case 13) and distinct geofences (case 14) before and after T.
  - A transfer at exactly 00:00:00 UTC with records at that second and one second earlier (case 19).
  - A record with event time before T received after T, via message replay (case 20).
  - Wabash trailer T-W0 never transferred (case 21); T-W2 transferred before release and rebuilt by the backfill (case 22).
  - Non-Wabash trailers: T-X owned by X, T-X2 moved between X's accounts (case 25), T-L leased to U-L's organization (case 3).
  - A way to make the access or visibility decision fail in QA, such as an invalid px-asset-service URL (case 5).

---

## 5. Entry / Exit Criteria

**Entry criteria**
- px-asset-macro (FS-3481), px-asset-service (FS-3480), px-web-app (FS-3482), px-web-app-api and px-app-config (FS-3483) builds for FS-3478 are deployed to QA with both switches off.
- FS-3096 is merged in the shared asset history code (dependency PC-2).
- Baseline results per §3 are captured.
- Test data per §4 is available.
- The 22 published cases exist as Zephyr Test issues FS-3576 to FS-3597 with EMTE entered (met).

**Exit criteria**
- Every in-scope case has been executed at least once and its result recorded in Jira.
- Groups A and D pass before Stage 1 and Stage 2 are respectively enabled in production.
- SC-005: zero records outside a non-master user's window on any page, at the boundary, on the map and in geofence names (cases 7, 10–19).
- SC-006 and SC-007: 100% match of stored totals and baselines in cases 1–4, 21, 23–26.
- No open Severity 1 or 2 defect against FS-3480 to FS-3483.
- The §2.2 and §7 gaps are acknowledged in the close-out note, not treated as tested.

---

## 6. Test Case Groups & Traceability

| # | Scenario | Group | Automation | Traceability |
|---|---|---|---|---|
| 1 | Own trailer history is unchanged when the access check is enforced | A | Do Not Automate | US1-AC5, US5-AC2, FR-001, SC-007 |
| 2 | Access check OFF and LOG_ONLY modes leave own trailer history unchanged | A | Do Not Automate | US1-AC4, FR-003, FR-020 |
| 3 | Lessee keeps the leased trailer's history | A | Do Not Automate | US1-AC2, FR-001, SC-007 |
| 4 | Super administrator sees full history for any organization's trailer | A | Do Not Automate | US1-AC3, FR-001, SC-007 |
| 5 | Usual error and no history when the access or visibility decision cannot be made | A | Do Not Automate | FR-019 |
| 6 | Asset History results load no slower than before release | A | Do Not Automate | SC-008 |
| 7 | Non-master Wabash user sees only records since the trailer arrived | B | Do Not Automate | US3-AC1, FR-011, FR-014, SC-005 |
| 8 | "History available from" note shows the start of a shortened history | B | Candidate | US3-AC7, FR-017 |
| 9 | Note is shown even when the selected range has no records | B | Candidate | FR-017 |
| 10 | A date range starting before the transfer only narrows the result | B | Do Not Automate | US3-AC4, FR-014, SC-005 |
| 11 | Date range entirely before the transfer returns a normal empty result | B | Do Not Automate | FR-014, FR-018 |
| 12 | Paged history never shows pre-transfer records and totals match the pages | B | Do Not Automate | US3-AC5, FR-002, SC-005 |
| 13 | Map playback and breadcrumbs show only points inside the window | B | Do Not Automate | FR-016, SC-005 |
| 14 | Geofence names on history rows come only from inside the window | B | Do Not Automate | FR-016, SC-005 |
| 15 | Former account user sees nothing after the trailer leaves | B | Do Not Automate | US3-AC2, FR-011, FR-018 |
| 16 | New account user sees history only from the A → B transfer | B | Do Not Automate | FR-011, SC-005 |
| 17 | Back-and-forth transfer shows only the period since the last arrival | B | Do Not Automate | US3-AC3, FR-011, SC-005 |
| 18 | User with several Wabash accounts keeps history across moves between their own accounts | B | Do Not Automate | FR-012, SC-005 |
| 19 | Transfer boundary is applied in UTC and includes the record at the transfer moment | B | Do Not Automate | US3-AC6, FR-014, SC-005 |
| 20 | Late-arriving data is judged by when it happened | B | Do Not Automate | FR-014 |
| 21 | Never-transferred Wabash trailer shows full history with no note | B | Candidate | US5-AC1, FR-013, SC-007 |
| 22 | Transfer rebuilt from before release shortens history from its rebuilt time | B | Do Not Automate | US2-AC4, FR-007 |
| 23 | Wabash master-account users see a transferred trailer's complete history | C | Do Not Automate | US4-AC1, FR-010, SC-006 |
| 24 | Master-account user sees former account periods after several transfers | C | Do Not Automate | US4-AC2, FR-010, SC-006 |
| 25 | Non-Wabash trailer moved between its organization's accounts is unaffected | D | Do Not Automate | US2-AC2, US5-AC2, FR-009, SC-007 |
| 26 | Switching the Wabash rule off restores full history | D | Do Not Automate | US5-AC3, FR-015, FR-020 |
| 27 | Note stays hidden when the web app note flag is off | D | Candidate | FR-017 |

### 6.1 Execution status (from Jira, 2026-12-10)

| # | Jira key | Jira status | EMTE (hours) | Execution note in Jira summary |
|---|---|---|---|---|
| 1, 2, 3, 5, 6 | not published | Closed in review | | Not created in Jira |
| 4 | FS-3576 | Closed | 0.35 | |
| 7 | FS-3577 | Closed | 0.6 | |
| 8 | FS-3578 | Closed | 0.5 | |
| 9 | FS-3579 | Closed | 0.5 | |
| 10 | FS-3580 | Closed | 0.5 | |
| 11 | FS-3581 | Closed | 0.5 | |
| 12 | FS-3582 | Closed | 0.5 | |
| 13 | FS-3583 | Closed | 0.5 | |
| 14 | FS-3584 | Closed | 0.5 | |
| 15 | FS-3585 | Closed | 0.5 | N/A, cannot search the trailer in Asset History |
| 16 | FS-3586 | Closed | 0.25 | |
| 17 | FS-3587 | Closed | 0.5 | |
| 18 | FS-3588 | Closed | 0.5 | |
| 19 | FS-3589 | Closed | 0.5 | |
| 20 | FS-3590 | Closed | 0.5 | |
| 21 | FS-3591 | Closed | 0.5 | |
| 22 | FS-3592 | Closed | 0.5 | N/A, no asset transferred before release |
| 23 | FS-3593 | Closed | 0.5 | |
| 24 | FS-3594 | Closed | 0.5 | |
| 25 | FS-3595 | Closed | 0.5 | |
| 26 | FS-3596 | Closed | 0.5 | |
| 27 | FS-3597 | Closed | 0.5 | Dev tested |
| **Total** | **22 in Jira** | **22 of 22 Closed** | **10.7** | **2 N/A, 1 dev tested** |

Fix version `AV-12.31.26`, component Avengers. Cases 15 (FS-3585) and 22 (FS-3592) were closed as N/A rather than executed as written, and case 27 (FS-3597) was verified by development rather than QA.

**Coverage by acceptance scenario**: US1-AC2–AC5 (cases 1–4) · US2-AC2, US2-AC4 (cases 22, 25; UI-visible effects only) · US3-AC1–AC7 (cases 7, 8, 10, 12, 15, 17, 19) · US4-AC1–AC2 (cases 23, 24) · US5-AC1–AC3 (cases 1, 21, 25, 26). Edge cases and FRs without an acceptance scenario (FR-012, FR-013, FR-016, FR-017, FR-018, FR-019) have cases 5, 9, 11, 13, 14, 16, 18, 20, 27. Acceptance scenarios with no UI case: US1-AC1 (direct API call), US2-AC1 and US2-AC3 (database), listed in §2.2.

---

## 7. Risks, Assumptions & Known Gaps

- **Known gap accepted by the PO**: the scheduled Asset History report runs as a super administrator, so non-master Wabash users can still get pre-transfer history through it until the reports Epic. Do not raise a defect for it.
- **Switch changes need a restart.** Properties are bound with plain `@Value`; forgetting the restart gives false passes or failures in cases 2, 5 and 26.
- **Access caching.** Changes to a user's own access follow today's caching (up to a few hours). Set up user access well before execution; a transfer takes effect within about a minute.
- **Approximate rebuilt transfers.** Transfers before 2026-01-30 carry approximate times. Use a trailer from the PO-reviewed list for case 22 and expect its boundary may be off by the approximation.
- **Bulk ingest exception.** Bulk ingest that disables triggers can change an account without a transfer record (task T003 gate). Do not use such trailers as test data.
- **"No data found." on Stage 1 deny.** The web app never offers other customers' trailers, so the empty Stage 1 result is not visible through normal screens; it is covered only by API checks.
- **Note date at a midnight UTC transfer.** The spec does not state which calendar date the note shows for a user whose time zone is behind UTC. Case 19 asserts only the records; open question in the review doc.
- **Assumptions**: route `reports/asset-history` and the note text "Note: History available from {date}" come from `contracts/web-app-history-note.md`; "No data found." is the existing empty state; `{usual_error_message}`, the `app_ui` base URL and element identifiers stay as placeholders for the test reviewer.
- **Provenance**: this plan and its test cases were generated with AI assistance from the ratified spec and contracts; human review and approval is required before Jira publication.

---

## 8. Roles & Responsibilities

- **Approvers**: QA Lead, Engineering Lead (Rajesh Dodani ratified the spec), Product Owner (sign-off table in the review doc)
- **Test execution & result logging**: QA / manual testers, against Jira Test issues FS-3576 to FS-3597 (all Closed)
- **Test data setup**: QA, with development support for transfers at exact times, message replay (case 20), backfill (case 22) and switch changes — owner to be confirmed
- **Provenance**: Test cases and this plan are AI Influenced / Assisted (generated from `spec.md`; human review and approval applied before Jira publication)

---

## 9. Deliverables

1. [fs-3478-asset-history-transfer-visibility-component-ui-test-cases.md](./fs-3478-asset-history-transfer-visibility-component-ui-test-cases.md) — 27 Gherkin-based manual Component UI test cases
2. This test plan (`fs-3478-asset-history-transfer-visibility-test-plan.md`)
3. Review and approval: [FS-3478 Test Case Review](https://claude.ai/artifact/XgEN7qctCNQMyMmuzTztZD) (per-case decisions and EMTE; local copy `fs-3478-asset-history-transfer-visibility-test-case-review.html`) and the [FS-3478 test plan & manual UI test cases review doc](https://claude.ai/artifact/9fShytxS1kASYWzUgxHNuZ) (plan sign-off)
4. 22 Zephyr Test issues in Jira project FS under [FS-3478](https://safefleet.atlassian.net/browse/FS-3478): **FS-3576 to FS-3597** (all Closed)
5. A close-out note recording pass/fail per case and the §2.2/§7 gaps at sign-off time
