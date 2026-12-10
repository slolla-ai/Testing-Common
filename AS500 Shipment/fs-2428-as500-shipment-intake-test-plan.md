# Test Plan: AS500 Automated Shipment File Email Intake, Validation & Failure Notification (FS-2428)

**Feature**: `FS-2428-as500-shipment-intake`
**Jira Epic**: [FS-2428](https://safefleet.atlassian.net/browse/FS-2428) — AS500 Automated Shipment File Email Intake, Validation, and Failure Notification
**Components under test**: px-asset-service (Shipment Intake Service, `POST /shipments/intake`, support notification), px-infrastructure (SES → S3 → Lambda mailbox intake), the existing web-app upload path (`POST /import-shipments`, unchanged except for two shared field checks), and the pre-existing "imported shipment files" listing that now must render mailbox-originated data
**Spec source**: `specs/FS-2428-as500-shipment-intake/spec.md` (fus1on-sdd repo, branch `FS-2428-as500-shipment-intake`)
**Test case sources**:
- [fs-2428-as500-shipment-intake-integration-test-cases.md](./fs-2428-as500-shipment-intake-integration-test-cases.md) — 20 cases
- [fs-2428-as500-shipment-intake-component-ui-test-cases.md](./fs-2428-as500-shipment-intake-component-ui-test-cases.md) — 4 cases
**Test levels in this plan**: Integration (manual execution) + Component UI (manual execution). No new UI code ships with this feature (see §2.2) — the UI cases validate a pre-existing screen's behavior under new data, not new functionality.
**Status**:
- Integration: all 20 cases published as Zephyr Test issues **FS-2583–FS-2602**, parented under Epic FS-2428, workflow status **Approved**.
- Component UI: all 4 cases are `Status: Approved` in the source file but **not yet created in Jira** — blocked on the "Component-UI" Test Type option not existing on the `safefleet.atlassian.net` site's Test Type field. Pending manual addition by a Jira admin; retry on request once added.

---

## 1. Purpose

Validate that AS500 shipment files submitted through the new email intake mailbox are authenticated, validated, processed, and reported to the support team correctly — and that the existing manual web-upload path continues to behave exactly as it does today, except for the one intended, spec-called-out change (two new field checks shared across both channels). This plan covers the feature's cross-component behavior (mailbox → intake service → database → notification service) and the one pre-existing UI surface this feature's new data flows into; it does **not** cover isolated unit-level validator logic or infrastructure-as-code correctness, which belong to the engineering teams' own test suites (see §2.2).

---

## 2. Scope

### 2.1 In Scope (covered by this test plan and its 24 test cases)

| Group | Area | User Story / Requirement | Jira Keys |
|---|---|---|---|
| A. Security & Trust | Sender allow-list, authentication pairing rules (SPF/DKIM/DMARC), indeterminate-result handling, malware/spam rejection, forwarded-mail acceptance, rejection-vs-run distinction | US1, US3, FR-016, FR-017, FR-018, SC-008 | FS-2583, FS-2584, FS-2585, FS-2586, FS-2587, FS-2588 |
| B. Mailbox Intake & Processing | Automatic retrieval/processing with no manual step, independent handling of multiple attachments | US1, FR-001, FR-002 | FS-2589, FS-2590 |
| C. Data Quality Validation | Missing Device IMEI/ICCID/Customer ID, invalid Shipping Date, Part Number resolution (incl. exact-match-only lookup) | US2, FR-003–FR-007 | FS-2591, FS-2592, FS-2593, FS-2594 |
| D. Support Notifications | Partial-failure notification content, whole-file-failure notification from an allow-listed sender | US3, FR-009, FR-010 | FS-2595, FS-2596 |
| E. System Identity, Regression & Capacity | System-process identity attribution, uncapped mailbox record count vs. the unchanged 100-record web cap, web-app path non-regression, the one intended validation-tightening change | US4, FR-005, FR-007, FR-008, FR-013, FR-014, FR-015, SC-003, SC-006, SC-007 | FS-2597, FS-2598, FS-2599, FS-2600 |
| F. Reliability & Failure Handling | Transport-boundary oversized-email rejection, notification-delivery failure not hiding the underlying processing failure | FR-011, FR-014 | FS-2601, FS-2602 |
| G. Imported Shipment Files Listing (Component UI) | Pre-existing listing correctly renders a mailbox run with no submitter address, keeps processing-reference consistency, displays the two new rejection reasons like any other, and handles a record count it has never seen before | FR-005, FR-007, FR-008, FR-010, FR-013, FR-014, SC-003, SC-007 | *Pending — not yet in Jira* |

### 2.2 Out of Scope for this plan (tracked as gaps — see §7)

| Area | Why excluded here | Requires |
|---|---|---|
| Live end-to-end mail path (real SES receipt → S3 → Lambda extraction → endpoint call), per quickstart Scenario 7 | This plan's cases validate the mailbox→service→database→notification chain by calling the intake endpoint directly with an S3 key, per the spec's own quickstart note that only its Scenario 7 requires live mail. No case here specifically requires exercising real AWS mail infrastructure. | A dedicated live-mail smoke test in each target environment, run separately from Jira-tracked case execution |
| Crash-recovery / resume behavior (quickstart Scenario 8): interrupting a large run mid-processing and confirming already-persisted records are skipped via `(shipment_id, imei)` on retry | Infrastructure-resilience behavior, not a black-box request/response scenario suited to this plan's Gherkin cases | A dedicated resilience/chaos test against px-asset-service |
| Monitor-only enforcement mode (`ALLOWLIST_ENFORCE=false`), per quickstart Scenario 9b | A configuration-flag behavior orthogonal to the accept/reject cases already covered; not requested in scope for this generation pass | A follow-up case set once monitor-only mode is prioritized for QA coverage |
| Notification body-bounding for a large rejected-record count (inline-threshold, "total count accurate, body bounded, no oversized attachment") | This plan's notification cases (FS-2595, FS-2596) verify *content correctness*, not the size-bounding behavior described in `contracts/intake-notification.md` | A dedicated case once the inline-failure-row threshold is finalized in configuration |
| CSV-injection inertness check (a rejected-record field beginning with `=` opened safely in Excel) | A specific security hardening check called out in the spec's quickstart checklist, not a functional behavior scenario | A dedicated security/hardening verification, likely alongside the security-review process |
| Database migration correctness (de-duplicating pre-existing `(shipment_id, imei)` pairs before adding the `UNIQUE` constraint) | Migration-level verification against px-asset-service's schema history, not an externally observable request/response behavior | Engineering's own migration test against a seeded-duplicate fixture (data-model.md) |
| `cdk synth` / Jest assertions on synthesized CloudFormation (px-infrastructure) | Infrastructure-as-code correctness, verified by that repo's own build, not by black-box scenario testing | px-infrastructure's own `npm test` / `cdk synth` gate |
| Exact ownership and route of the "imported shipment files" listing (Component Location) | The feature specification and its Cross-Repo Implementation table do not name the owning application — flagged as `[MISSING: ... PENDING COMPLETION BY TEST CASE VALIDATOR]` in the Component UI test case file | Confirmation from engineering before Group G execution; see §7 |

This split mirrors the test-case files' own stated Purpose: this plan validates the mailbox-to-notification chain and one pre-existing UI surface's handling of new data — not infrastructure provisioning, migration mechanics, or resilience/chaos behavior, which sit with the owning engineering teams' own test suites.

---

## 3. Test Approach

- **Method**: Manual execution against the 24 Gherkin scenarios across the two test-case files. Every Integration scenario is `Automation Recommendation: Candidate` except the two marked `Do Not Automate` (FS-2587 — forwarded-mail DKIM acceptance, which depends on real mail-forwarding infrastructure; FS-2601 — oversized-email transport rejection, which depends on the mail transport's own size limit). All 4 Component UI scenarios are `Candidate`.
- **Technique**: Black-box, behavior-driven (Given/When/Then), asserting only observable outcomes — the intake endpoint's accepted/rejected behavior, database run/record state, notification content, and (for Group G) on-screen listing content — never internal validator or Lambda implementation details.
- **Shared background — Integration**: every scenario assumes the AS500 intake mailbox is enabled for the environment under test, the sender allow-list contains only the Houston Shipment Team's known sending domain(s), the part-number-to-asset-type mapping includes `50695-MX` and at least one other TrackRR variant, and the environment's configured support notification address is known (`fus1on-itg@clariencetechnologies.com` in production, `devsupport@fleetilla.com` in dev, qa, local, test and perf).
- **Shared background — Component UI**: every scenario assumes the existing "imported shipment files" listing is accessible, loads without errors, and is being viewed by an internal user (e.g., a member of the support team).
- **Test data / stubbed conditions**: Per the spec's own quickstart guidance, scenarios 1–6 and 8 (and by extension most of this plan's Integration cases) can be exercised by calling `POST /shipments/intake` directly with a prepared S3 key rather than sending real email — testers should prepare CSV fixtures matching each scenario's stated condition (missing field, unresolvable Part Number, oversized file, etc.) rather than attempting to organically trigger every case through live mail.
- **Execution record**: Each Integration scenario is tracked as its own Zephyr Test issue in Jira project **FS**, parented under Epic FS-2428, so pass/fail/notes are logged per scenario. Component UI scenarios will be tracked the same way once created.
- **Order of execution**: Recommended to follow the grouping in §2.1 — Security & Trust first (the trust boundary everything else depends on), then Mailbox Intake & Processing, then Data Quality Validation, then Support Notifications, then System Identity/Regression/Capacity, then Reliability, then the Component UI listing group last (since it depends on runs already existing from the earlier groups to display).

---

## 4. Environments & Platforms

- **Region**: AWS **us-west-2** for SES inbound and the intake S3 bucket, per the spec's confirmed deploy region.
- **Database**: PostgreSQL 14, migrations applied through the new intake migration (including the `source_channel` column and the `(shipment_id, imei)` uniqueness constraint).
- **Configuration**: Intake keys present in `px-asset-service-<env>.properties` for the environment under test — bucket/prefix, chunk size, ITG recipient, inline-failure threshold, and the endpoint's enable/disable toggle. Confirm the `shipment.intake.itg-recipient` value matches the environment under test before executing Group D.
- **Browsers (Group G only)**: Chrome (desktop) and Edge (desktop), consistent with this platform's other internal admin-console screens — pending confirmation of which application actually hosts the listing (see §7).
- **Roles**: An internal user role able to view the "imported shipment files" listing (support/admin) for Group G. All other groups are service-to-service and do not require a UI role.
- **Test data setup required**:
  - A test sender domain that can be added to and removed from `px-shipment-intake-allowed-senders` for Group A, with controllable SPF/DKIM/DMARC outcomes (including an ability to produce a genuinely indeterminate authentication result for FS-2585).
  - A mailbox rule or manual-forward path capable of preserving an unmodified body (for FS-2587) and a distribution list that appends a footer (for the negative counterpart noted in quickstart Scenario 9a, not separately ticketed in this plan).
  - CSV fixtures for each Data Quality Validation condition (missing Device IMEI/ICCID/Customer ID, invalid Shipping Date, an unmapped Part Number, `50695-MX`, and at least one other already-supported TrackRR part number, plus a case/whitespace-variant Part Number).
  - A shipment file with well over 100 records, for FS-2598 and (once created) the Group G record-count case.
  - Access to inspect the support notification mailbox for the environment under test, to verify FS-2595/FS-2596 content.

---

## 5. Entry / Exit Criteria

**Entry criteria**
- px-asset-service and px-infrastructure builds under test include the intake endpoint (`POST /shipments/intake`), the mailbox intake Lambda, the sender allow-list/authentication/content-scan trust boundary, the new field validations, and the support notification path.
- The database migration (source channel column, `(shipment_id, imei)` uniqueness) has been applied to the test environment.
- Test data per §4 is available, including a controllable sender domain and prepared CSV fixtures.
- All 20 Group A–F Zephyr Test issues (FS-2583–FS-2602) exist under Epic FS-2428 at workflow status `Approved` — confirmed.
- Group G's 4 Zephyr Test issues exist under Epic FS-2428 — **pending**; do not begin Group G execution until they are created (see §7).

**Exit criteria**
- Every in-scope Integration test case (Groups A–F) has been executed at least once and its result recorded in Jira.
- No open blocking defect against Group A (Security & Trust) or Group C (Data Quality Validation) — these back the epic's two P1 user stories (US1's trust boundary and US2's core data-quality value).
- Any failure in Group E's regression sub-cases (FS-2599, FS-2600) is triaged against the spec's Clarifications before being called a defect — a previously-valid record now being rejected for a missing Customer ID or invalid Shipping Date is the one **intended** behavioral change, not a regression.
- Group G is executed once its Jira issues exist; sign-off may proceed without it only if explicitly waived, since it covers a real (if narrow) regression-risk surface introduced by this feature (see §2.1).
- Gaps in §2.2/§7 are explicitly acknowledged (not silently treated as "tested") in the close-out report — in particular, that live-mail infrastructure, crash-recovery/resume, monitor-only mode, notification body-bounding, and CSV-injection inertness have not been verified by this plan.

---

## 6. Test Case Groups & Traceability

| # | Jira Key | Scenario | Traceability |
|---|---|---|---|
| 1 | [FS-2583](https://safefleet.atlassian.net/browse/FS-2583) | A sender identity that mixes authentication pairings is rejected as a spoofing attempt | FR-016, FR-018 |
| 2 | [FS-2584](https://safefleet.atlassian.net/browse/FS-2584) | Email from a sender not on the allow-list is silently rejected | US1-AC3, EC-2, FR-016, FR-018, SC-008 |
| 3 | [FS-2585](https://safefleet.atlassian.net/browse/FS-2585) | An authentication result that cannot be determined is treated as a rejection, not a pass | EC-4, FR-016, FR-018 |
| 4 | [FS-2586](https://safefleet.atlassian.net/browse/FS-2586) | A message flagged as malware or spam is rejected without being processed | US1-AC4, EC-3, FR-017, SC-008 |
| 5 | [FS-2587](https://safefleet.atlassian.net/browse/FS-2587) | A forwarded submission is still accepted through the aligned-DKIM authentication pairing | FR-016 |
| 6 | [FS-2588](https://safefleet.atlassian.net/browse/FS-2588) | A rejected message never produces a notification to anyone | US3-AC6, FR-018 |
| 7 | [FS-2589](https://safefleet.atlassian.net/browse/FS-2589) | A fully valid mailbox file is automatically retrieved, processed, and reported as a success | US1-AC1, US1-AC2, FR-001, FR-002, FR-012, SC-001 |
| 8 | [FS-2590](https://safefleet.atlassian.net/browse/FS-2590) | Each attachment on a multi-attachment email is processed as its own independent run | EC-5 |
| 9 | [FS-2591](https://safefleet.atlassian.net/browse/FS-2591) | Records missing a Device IMEI, ICCID, or Customer ID are rejected while valid records still process | US2-AC1, FR-003, FR-004, FR-005 |
| 10 | [FS-2592](https://safefleet.atlassian.net/browse/FS-2592) | A record with a Shipping Date that is present but not a valid date is rejected | US2-AC3, FR-007 |
| 11 | [FS-2593](https://safefleet.atlassian.net/browse/FS-2593) | Part Number resolution correctly accepts known part numbers and rejects unknown ones | US2-AC2, US2-AC4, FR-006 |
| 12 | [FS-2594](https://safefleet.atlassian.net/browse/FS-2594) | A Part Number that differs from a mapped value only in case or surrounding spacing is not normalized and is rejected | EC-6, FR-006 |
| 13 | [FS-2595](https://safefleet.atlassian.net/browse/FS-2595) | A partially failed run still processes its valid records and reports every rejection reason | US3-AC2, US3-AC3, FR-009, FR-010 |
| 14 | [FS-2596](https://safefleet.atlassian.net/browse/FS-2596) | A message that cannot be processed at all still triggers a failure notification when the sender is allow-listed | EC-1, FR-009, FR-018 |
| 15 | [FS-2597](https://safefleet.atlassian.net/browse/FS-2597) | Mailbox-originated imports are attributed to the system-process identity rather than a human user | FR-013 |
| 16 | [FS-2598](https://safefleet.atlassian.net/browse/FS-2598) | A mailbox file with more than 100 records processes in full while the existing upload path still enforces its 100-record limit | US4-AC2, EC-8, FR-014, SC-007 |
| 17 | [FS-2599](https://safefleet.atlassian.net/browse/FS-2599) | The existing manual upload path processes a previously-valid file unchanged and never notifies the support team | US4-AC1, US4-AC2, FR-008, FR-015, SC-006 |
| 18 | [FS-2600](https://safefleet.atlassian.net/browse/FS-2600) | The manual upload path now rejects a previously-accepted record that lacks a Customer ID or carries an invalid Shipping Date | FR-005, FR-007, SC-003 |
| 19 | [FS-2601](https://safefleet.atlassian.net/browse/FS-2601) | An oversized email submission is rejected by the mail transport itself and never reaches the system | EC-9, FR-014 |
| 20 | [FS-2602](https://safefleet.atlassian.net/browse/FS-2602) | A failure to deliver the outcome notification does not abort or hide the underlying processing failure | EC-7, FR-011 |
| 21 | *Pending* | A mailbox-originated run with no submitter address still appears correctly in the listing | FR-010, FR-013 |
| 22 | *Pending* | A run's processing reference in the listing matches the identifier used in its outcome notification | FR-010 |
| 23 | *Pending* | A web-app run rejected only by the new Customer ID or Shipping Date checks displays exactly like any other partially-rejected run | FR-005, FR-007, FR-008, SC-003 |
| 24 | *Pending* | A mailbox run with far more records than the old web-app cap still renders correctly | FR-014, SC-007 |

**Coverage by user story**: US1 — 5 cases · US2 — 4 cases · US3 — 3 cases · US4 — 3 cases (2 regression + 1 intended-change) · Group G / no single-story mapping — 4 cases (cross-cutting UI display of Group A–F outcomes).

---

## 7. Risks, Assumptions & Known Gaps

- **Group G's owning application is unconfirmed.** The feature specification and its Cross-Repo Implementation table name no UI repository — this feature ships no new UI code. The "imported shipment files" listing referenced in the spec's Assumptions exists somewhere today, but neither `spec.md` nor this plan can confirm which application. The Component UI test case file records this as a `[MISSING: ... PENDING COMPLETION BY TEST CASE VALIDATOR]` placeholder on `Component Location`. **Do not execute Group G until this is confirmed** — attempting to guess the screen risks testing the wrong application.
- **Group G cases don't yet exist in Jira.** They're blocked on the Test Type field missing a "Component-UI" option on `safefleet.atlassian.net`. Once a Jira admin adds it, request the publisher tool be re-run to create FS-#### equivalents for these 4 cases before Group G execution begins.
- **Live-mail infrastructure (SES → S3 → Lambda) has no dedicated case in this plan.** Every Integration case here is written to be exercised via a direct call to `POST /shipments/intake`, per the spec's own quickstart guidance that only its Scenario 7 requires live mail. A separate live-mail smoke test is recommended per environment before go-live, especially to catch SES configuration issues (MX record, receipt rule, `ScanEnabled`) that a direct-endpoint-call test cannot exercise.
- **Crash-recovery/resume behavior (quickstart Scenario 8) is untested by this plan.** No case here interrupts a run mid-processing to confirm the `(shipment_id, imei)` skip-if-exists behavior on retry. This is a real coverage gap for a feature whose uncapped record count (FR-014) makes long-running jobs more likely to be interrupted.
- **Notification body-bounding for large rejected-record counts is untested.** FS-2595/FS-2596 verify notification *content* correctness but not the inline-threshold/attachment-size-bounding behavior `contracts/intake-notification.md` calls out as a required design constraint.
- **The FR-016 sending domain(s) may not yet be confirmed in the target environment.** The spec's own Assumptions flag that the Houston Shipment Team's sending domain, and whether it publishes a DMARC policy, was an open rollout item (research.md R10.6, items O1/O2) at ratification time — confirm the allow-list is seeded with a real, working test domain before executing Group A, not a placeholder.
- **FR-005/FR-007 regression risk is two-directional.** Group E deliberately contains both a "must not change" case (FS-2599) and a "must now reject" case (FS-2600) against the same web-app path — testers should not assume a Group E failure is automatically the intended change; confirm which of the two behaviors is expected before triaging.
- **Provenance**: this plan and its underlying test cases were generated with AI assistance from `spec.md`; human review and approval (already applied — all cases are `Status: Approved`) preceded Jira publication, per the QA pipeline's human-in-the-loop design.

---

## 8. Roles & Responsibilities

- **Owning team**: Telemetricians
- **Test execution & result logging**: QA / manual testers assigned in Jira against FS-2583–FS-2602 (and Group G once created)
- **Fix version**: `TM`
- **Test category**: Release Validation
- **Provenance**: Test cases and this plan are AI Influenced / Assisted (generated from `spec.md`, human review and approval applied before Jira publication)

---

## 9. Deliverables

1. [fs-2428-as500-shipment-intake-integration-test-cases.md](./fs-2428-as500-shipment-intake-integration-test-cases.md) — 20 Gherkin-based manual Integration test cases (source of truth for scenario content; mirrored at `specs/FS-2428-as500-shipment-intake/tests/integration-test-cases.md` in the fus1on-sdd repo)
2. [fs-2428-as500-shipment-intake-component-ui-test-cases.md](./fs-2428-as500-shipment-intake-component-ui-test-cases.md) — 4 Gherkin-based manual Component UI test cases (mirrored at `specs/FS-2428-as500-shipment-intake/tests/component-ui-test-cases.md`)
3. This test plan (`fs-2428-as500-shipment-intake-test-plan.md`)
4. 20 Zephyr Test issues in Jira project FS, parented to [FS-2428](https://safefleet.atlassian.net/browse/FS-2428): **FS-2583–FS-2602**
5. 4 additional Zephyr Test issues for Group G, pending the Test Type configuration fix noted in §7
6. A close-out note recording pass/fail per case and an explicit statement of the §2.2/§7 gaps — especially live-mail infrastructure, crash-recovery/resume, and notification body-bounding — at sign-off time
