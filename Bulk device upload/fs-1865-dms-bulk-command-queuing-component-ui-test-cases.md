Test Type: Component UI

Feature: DMS Bulk Device Commands & Firmware Queuing at Scale - Bulk Device Upload (FS-1865)

Purpose:\
Validate that the DMS web UI submits bulk device command and firmware (FOTA) jobs beyond the old 2,000-device cap up to the configured ceiling, shows job status and live progress, delivers completion notifications, supports cancellation, exposes per-device outcomes on the command and firmware history views, and lets the user select devices in the bulk selection grid.

Source:\
The 19 Component UI Test issues for Epic FS-1865 in Jira (FS-2271 to FS-2282, FS-2162, FS-2166, FS-2169 to FS-2171, FS-2512, FS-2513). Their text is copied here unchanged from Jira as of 2026-12-10.

Component Location:\
microservice: dms-web-app

Base URLs (optional):\
app_ui: {It must be updated by the test reviewer}

---

## FS-2271 - Bulk submission above today's 2000-device cap is accepted with a job reference

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario: DMS user submits a bulk command well above today's per-request cap and receives immediate acknowledgement
Given user navigates to {bulk-command-submission-page}
And user has selected {5000} valid devices for a single command
When user submits the bulk command
Then the submission is accepted without any prompt to split the selection into smaller submissions
And the command-history view displays a new job entry with a unique job reference and an initial status of "{Pending}"
```

Traceability: US1-AC1, US1-AC2, FR-002, SC-001, SC-002  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2271](https://safefleet.atlassian.net/browse/FS-2271)

---

## FS-2272 - Submission above the configured job ceiling is rejected with a clear message

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario: DMS user submits a job larger than the maximum supported job size
Given user navigates to {bulk-command-submission-page}
And user has selected a number of devices exceeding the configured maximum job size of {10,000}
When user submits the bulk command
Then a validation message is displayed with text "{message stating the maximum supported job size and how to proceed}"
And the submission is not accepted and no job entry is created in the command-history view
```

Traceability: US1-AC3, EC-1, FR-003  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2272](https://safefleet.atlassian.net/browse/FS-2272)

---

## FS-2273 - Live progress counts are visible on an in-progress bulk job

Test Steps:

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario: DMS user views live progress counts for a running job
Given a bulk job {job_reference} is in progress and spans multiple batches
When user expands the job entry with {data-testid="job-history-row"} in the command-history view
Then the expanded view displays current counts for pending, succeeded, failed, and invalid devices
And the displayed counts refresh automatically without any user action
```

Traceability: US3-AC1, FR-011  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2273](https://safefleet.atlassian.net/browse/FS-2273)

---

## FS-2274 - Progress advances automatically between batches without a manual trigger

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario: DMS user observes a running job advance through processing without initiating any batch-release action
Given a bulk job {job_reference} is in progress with more devices still pending than have reached a terminal outcome
When user views the expanded job entry over time without performing any action
Then the command-history view presents no control for the DMS user to manually release the next set of devices
And the progress counts for succeeded and timed-out devices increase over time until the job reaches a terminal state, with no DMS user action between batches
```

Traceability: US2-AC1, US2-AC2  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2274](https://safefleet.atlassian.net/browse/FS-2274)

---

## FS-2275 - Job status indicator reflects each lifecycle state

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario Outline: DMS user views a job's status indicator for each lifecycle state
Given a bulk job {job_reference} is in {job_status} state
When user views the job entry in the command-history view
Then the job entry displays a status indicator with text "{job_status}"

Examples:
| job_status |
| Pending    |
| Validating |
| Processing |
| Completed  |
| Cancelled  |
```

Traceability: FR-002, FR-010, FR-018  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2275](https://safefleet.atlassian.net/browse/FS-2275)

---

## FS-2276 - Completion notification is delivered and retrievable after the submitter has logged out

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario: Submitter logs back in after a job completes while they were logged out
Given a bulk job {job_reference} reaches a terminal state while the submitting DMS user is logged out
When the DMS user logs back into app_ui
Then a persisted in-app notification is visible summarizing the job's final outcome with totals by result
And the job's result remains retrievable from the command-history view
```

Traceability: US3-AC2, US3-AC3, EC-7, FR-012, SC-005  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2276](https://safefleet.atlassian.net/browse/FS-2276)

---

## FS-2277 - Cancellation control on an in-progress job stops it and retains partial results

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario: DMS user cancels an in-flight bulk job
Given a bulk job {job_reference} is in a non-terminal state
When the DMS user selects the cancel control with {data-testid="job-cancel-button"} on the job entry
Then the job entry's status indicator updates to "{Cancelled}"
And the expanded view retains and displays the partial counts for devices that already reached a terminal outcome
```

Traceability: EC-9, FR-018  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2277](https://safefleet.atlassian.net/browse/FS-2277)

---

## FS-2278 - A job with every device invalid completes immediately with a clear "nothing dispatched" outcome-N/A

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario: All targeted devices fail validation for a submitted job
Given a bulk job {job_reference} was submitted where every targeted device fails validation
When validation of the job completes
Then the job entry's status indicator updates to "{Completed}" without any batch ever being dispatched
And the completion notification and job detail state "{nothing dispatched - all invalid}"
```

Traceability: EC-2  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2278](https://safefleet.atlassian.net/browse/FS-2278)

---

## FS-2279 - Per-device outcome breakdown is available for a completed job- it is showing expired as it is tested in QA

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario: DMS user opens a completed job's detail to review per-device results
Given a bulk job {job_reference} has reached a "{Completed}" state
When the DMS user opens the job's detail view
Then a per-device breakdown is displayed listing each targeted device's individual result of succeeded, failed, invalid, or timed out
```

Traceability: US5-AC1, SC-007  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2279](https://safefleet.atlassian.net/browse/FS-2279)

---

## FS-2280 - Reason or category is shown for a failed or invalid device-N/A

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario: DMS user inspects a non-succeeded device for follow-up context
Given the per-device breakdown for job {job_reference} includes a device with a result of "{failed}" or "{invalid}"
When the DMS user inspects that device's entry
Then a reason or category is displayed alongside the device's result to support follow-up
```

Traceability: US5-AC2  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2280](https://safefleet.atlassian.net/browse/FS-2280)

---

## FS-2281 - Device unsupported by the requested command or firmware is reported invalid without failing the job

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario: A targeted device does not support the requested command or firmware
Given a completed job {job_reference} targeted a device for which the requested command or firmware does not apply
When the DMS user inspects that device's entry in the per-device breakdown
Then the device is shown with a result of Failed or Cancelled 
And the job entry's overall status indicator is unaffected by this device's outcome
```

Traceability: EC-5, FR-015  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2281](https://safefleet.atlassian.net/browse/FS-2281)

---

## FS-2282 - Live progress counts always reconcile to the job's total targeted device count

```gherkin
Background:
Given app_ui page is accessible
And page loads without errors
And the DMS user is authenticated with permissions to submit commands/firmware to their authorized devices
And the DMS user has navigated to the command/firmware submission or command-history screen
```

```gherkin
Scenario: DMS user verifies displayed counts account for every targeted device
Given a bulk job {job_reference} is in progress
When the DMS user views its live progress counts
Then the sum of the displayed pending, succeeded, failed, timed-out, and cancelled counts equals the job's total targeted device count
```

Traceability: FR-011  
EMTE: {It must be updated by the test reviewer}

Automation Recommendation: Do not automate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2282](https://safefleet.atlassian.net/browse/FS-2282)

---

## FS-2162 - Verify UI behavior when selecting more than the maximum allowed devices (10,001+)

Attempt to submit a job for 10,001 devices. Ensure "Submit" is disabled and error message is shown. Traceability: FS-1865.

Automation Recommendation: Candidate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2162](https://safefleet.atlassian.net/browse/FS-2162)

---

## FS-2166 - Verify live progress bar updates as batches complete

Monitor a multi-batch job. Ensure progress bar and device counts update live without refresh. Traceability: FS-1922.

Automation Recommendation: Candidate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2166](https://safefleet.atlassian.net/browse/FS-2166)

---

## FS-2169 - Verify UI status updates when a batch stalls and advances via timeout (Max-Wait)

Verify that the UI progress bar and device details correctly reflect a batch advancing due to max-wait timeout. Traceability: FS-1921, FS-1922.

Automation Recommendation: Candidate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2169](https://safefleet.atlassian.net/browse/FS-2169)

---

## FS-2170 - Verify UI correctly renders job-type-specific outcomes (FOTA vs Command)-N/A

Verify that the detail views for Command and Firmware jobs show the correct status labels (e.g., ACK/NACK vs Downloaded/Installed). Traceability: FS-1922.

Automation Recommendation: Candidate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2170](https://safefleet.atlassian.net/browse/FS-2170)

---

## FS-2171 - Verify the UI skips legacy client-side validation for bulk-criteria selections

Verify that the UI bypasses the individual asset-validation loop when the selection count exceeds the sync-validation threshold. Traceability: FS-1923.

Automation Recommendation: Candidate\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2171](https://safefleet.atlassian.net/browse/FS-2171)

---

## FS-2512 - Verify if the select button is working fine.

**Summary**

Verify the functional behavior, selection state persistence, and UI responsiveness of the individual device select checkbox/button within the DMS Bulk Device Selection grid.

**Objective**

Ensure that users (Tech Support & Firmware Engineers) can accurately select and deselect individual target devices across multi-page fleet device tables prior to initiating bulk command dispatches or firmware (FOTA) updates under **FS-1865**.

**Acceptance Criteria**

- Clicking an unselected device's select button toggles its state to selected and updates the active selection count indicator.
- Clicking a selected device's select button toggles its state to unselected and decrements the selection count indicator.
- Device selection state persists correctly during pagination and column filtering/sorting operations.
- Selecting a device updates the bulk action toolbar, enabling action controls when at least one device is selected.

**Test Steps & Expected Results**

1. **Navigate to DMS Device Selection Table:** Log into the DMS Web App with appropriate DMS user permissions and navigate to the Fleet Device Management grid.
  - Expected Result: The device table renders successfully with individual selection controls for each device row.
2. **Select Individual Device:** Click the select checkbox/button on a single device row.
  - Expected Result: The checkbox reflects a checked state, the device row is highlighted, and the selected device counter increments by 1.
3. **Verify Bulk Action Toolbar Activation:** Observe the state of the bulk command/firmware action controls.
  - Expected Result: The bulk command and firmware deployment action buttons become active/enabled.
4. **Deselect Device:** Click the select checkbox/button on the currently selected device row.
  - Expected Result: The checkbox returns to an unchecked state, row highlighting is removed, the selected device counter decrements by 1, and bulk action buttons disable if selection count reaches 0.
5. **Verify Selection Persistence Across Pagination:** Select specific devices on Page 1, navigate to Page 2, select additional devices, and return to Page 1.
  - Expected Result: Previously selected devices on Page 1 retain their selected state, and the total selection counter reflects the aggregated count across all pages.

Automation Recommendation: Not set in Jira\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2512](https://safefleet.atlassian.net/browse/FS-2512)

---

## FS-2513 - Verify if select All/clear All  button is working fine

**Summary**

Verify the functionality, state management, and performance of the **Select All** and **Clear All** controls within the DMS Bulk Device Selection grid for large-scale device command and firmware dispatches.

**Objective**

Validate that the **Select All** master checkbox and **Clear All** button correctly select and deselect all filtered/visible devices (up to the system ceiling of **10,000 devices**), display indeterminate states when partial selections exist, correctly clear all selected items when **Clear All** is clicked, and accurately compute selected device counts for downstream asynchronous batch processing under **FS-1865**.

**Acceptance Criteria**

- Clicking **Select All** when no devices are selected checks all devices in the current view/filtered set and updates the master checkbox to checked.
- Clicking **Select All** when all devices are selected unchecks all devices and updates the master checkbox to unchecked.
- Deselecting a single device when all devices were selected converts the master checkbox to an indeterminate/partially-selected state.
- Clicking the **Clear All** button at any time (whether fully or partially selected) deselects all currently selected devices, resets the selected device counter to 0, and disables bulk action controls.
- **Select All** and **Clear All** operations perform within UI responsiveness benchmarks even when selecting or clearing up to **10,000 devices**.

**Test Steps & Expected Results**

1. **Navigate to DMS Device Selection Table:** Log into the DMS Web App and load a dataset containing a large number of fleet devices (e.g., >1,000 devices).
  - Expected Result: Fleet device grid loads with master **Select All** checkbox in the header row and **Clear All** button in the action toolbar.
2. **Execute Select All:** Click the master **Select All** checkbox in the table header.
  - Expected Result: All visible device rows show checked selection controls, the header checkbox transitions to fully checked, and the selected counter accurately displays the total count.
3. **Verify Indeterminate State:** Manually uncheck a single device row from the fully selected list.
  - Expected Result: The master **Select All** header checkbox transitions to an indeterminate state (dash icon), and total count decrements by 1.
4. **Execute Deselect All via Header Checkbox:** Click the master **Select All** checkbox while in an indeterminate or fully selected state.
  - Expected Result: All devices are deselected, header checkbox unchecks, selected counter resets to 0, and bulk action controls are disabled.
5. **Execute Clear All Button:** Select a subset or all devices, then click the dedicated **Clear All** button.
  - Expected Result: All selections are immediately cleared, the master checkbox transitions to unchecked, selected counter resets to 0, and bulk action controls are disabled.
6. **Verify Select All and Clear All with Applied Filters:** Apply a filter (e.g., Device Model = NGG TrackRR or Status = Active), click **Select All**, verify count, then click **Clear All**.
  - Expected Result: **Select All** selects only matching filtered devices, and **Clear All** resets the selection set and counter for the filtered cohort cleanly.

Automation Recommendation: Not set in Jira\
Status: Closed\
EMTE: not entered in Jira\
Jira: [FS-2513](https://safefleet.atlassian.net/browse/FS-2513)

---
