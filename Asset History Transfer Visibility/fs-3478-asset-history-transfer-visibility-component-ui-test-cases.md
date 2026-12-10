Test Type: Component UI

Feature: Reports Asset History - account access check and Wabash transfer visibility window with "History available from" note

Purpose:\
Validate that the px-web-app Reports → Asset History screen (table, paging, map playback, breadcrumbs and geofence names) shows each user only the trailer history FS-3478 allows: unchanged history for a user's own and leased trailers and for super administrators (Stage 1 access check), complete history for Wabash master-account users, history only since the trailer arrived for non-master Wabash users with the note "History available from {date}" (Stage 2 Wabash rule), a normal empty result when nothing is visible, and today's behaviour when either switch is off.

Base URLs (optional):\
app_ui: {It must be updated by the test reviewer}

Component Location:\
microservice: px-web-app

```gherkin
  Background:
    Given app_ui page is accessible
    And page loads without errors
    And the environment's Wabash organization key is configured ({166} in dev, {127} in QA and production)
    And the following test users exist:
      | user    | access                                                          |
      | U-super | platform super administrator                                    |
      | U-X     | user of non-Wabash organization {X}                             |
      | U-L     | lessee user whose organization has a leased trailer {T-L}       |
      | U-M     | user with an access level on the Wabash master account           |
      | U-A     | non-master Wabash user of account {A} only                       |
      | U-B     | non-master Wabash user of account {B} only                       |
      | U-AB    | non-master Wabash user with access to both accounts {A} and {B}  |
    And each test trailer has history records on both sides of every transfer used in the scenario
    And history results for each Stage 1 trailer were captured as a baseline with both switches off before release
```

## [px-web-app][FS-3478-asset-history-transfer-visibility] - Own trailer history is unchanged when the access check is enforced

```gherkin
  Scenario: A user's own trailer returns the same history under ENFORCE as before release
    Given the access check mode is "ENFORCE"
    And user U-X is signed in with an account of organization {X} selected
    And user navigates to /reports/asset-history
    When user selects trailer {T-X} from account {X} with date range {range} and generates the report
    Then the {Asset History} table lists the same records as the baseline for {T-X} and {range}
    And the {total records} count equals the baseline count
    And no "History available from" note is displayed
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: US1-AC5, US5-AC2, FR-001, SC-007

---

## [px-web-app][FS-3478-asset-history-transfer-visibility] - Access check OFF and LOG_ONLY modes leave own trailer history unchanged

```gherkin
  Scenario Outline: Own trailer history matches the baseline when the access check is <mode>
    Given the access check mode is "<mode>"
    And user U-X is signed in with an account of organization {X} selected
    And user navigates to /reports/asset-history
    When user selects trailer {T-X} with date range {range} and generates the report
    Then the {Asset History} table lists the same records as the baseline for {T-X} and {range}
    And no error message is displayed

    Examples:
      | mode     |
      | OFF      |
      | LOG_ONLY |
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: US1-AC4, FR-003, FR-020

---

## [px-web-app][FS-3478-asset-history-transfer-visibility] - Lessee keeps the leased trailer's history

```gherkin
  Scenario: A lessee user sees the leased trailer's history exactly as before release
    Given the access check mode is "ENFORCE"
    And leased trailer {T-L} sits in the lessee account of user U-L
    And user U-L is signed in and navigates to /reports/asset-history
    When user selects trailer {T-L} with date range {range} and generates the report
    Then the {Asset History} table lists the same records as the baseline for {T-L} and {range}
    And the {total records} count equals the baseline count
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: US1-AC2, FR-001, SC-007

---

@FS-3576
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Super administrator sees full history for any organization's trailer

```gherkin
  Scenario Outline: A super administrator sees complete history for a <trailer_kind> trailer
    Given the access check mode is "ENFORCE"
    And the Wabash rule is enabled
    And user U-super is signed in and navigates to /reports/asset-history
    When user selects trailer <trailer> with date range {range} and generates the report
    Then the {Asset History} table lists the same records as the baseline for <trailer> and {range}
    And no "History available from" note is displayed

    Examples:
      | trailer_kind                    | trailer |
      | non-Wabash                      | {T-X}   |
      | Wabash transferred Master → A   | {T-W1}  |
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.35

Traceability: US1-AC3, FR-001, SC-007

---

## [px-web-app][FS-3478-asset-history-transfer-visibility] - Usual error and no history when the access or visibility decision cannot be made

```gherkin
  Scenario Outline: The screen fails closed when the <decision> cannot be made
    Given the access check mode is "ENFORCE"
    And the Wabash rule is enabled
    And the service that makes the <decision> is unavailable in the test environment
    And user <user> is signed in and navigates to /reports/asset-history
    When user selects trailer <trailer> with date range {range} and generates the report
    Then the usual history error message {usual_error_message} is displayed
    And the {Asset History} table shows no history records
    And the map shows no playback points or breadcrumbs

    Examples:
      | decision                  | user | trailer |
      | Stage 1 access decision   | U-X  | {T-X}   |
      | Wabash visibility window  | U-A  | {T-W1}  |
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: FR-019

---

## [px-web-app][FS-3478-asset-history-transfer-visibility] - Asset History results load no slower than before release

```gherkin
  Scenario: Report load time for the same trailer and range does not exceed the baseline
    Given the access check mode is "ENFORCE"
    And the Wabash rule is enabled
    And the baseline load time for trailer {T-W1} and date range {range} was measured before release
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with date range {range} and generates the report
    Then the {Asset History} table finishes loading within the baseline load time
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: SC-008

---

@FS-3577
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Non-master Wabash user sees only records since the trailer arrived

```gherkin
  Scenario: User of account A sees history of a Master → A trailer only from the transfer time
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with a date range from {range_start} before {T} to {range_end} after {T} and generates the report
    Then every record in the {Asset History} table has a time at or after {T}
    And no record from before {T} is listed
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.6

Traceability: US3-AC1, FR-011, FR-014, SC-005

---

@FS-3578
## [px-web-app][FS-3478-asset-history-transfer-visibility] - "History available from" note shows the start of a shortened history

```gherkin
  Scenario: The note shows the transfer date in the user's display format above the table
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And the web app "History available from" note flag is on
    And user U-A is signed in with display date format {display_format} and navigates to /reports/asset-history
    When user selects trailer {T-W1} with a date range starting before {T} and generates the report
    Then a bordered note is displayed above the {Asset History} table with the text "Note: History available from {T formatted in display_format}"
    And "Note:" is shown in bold
```

Automation Recommendation: Candidate

Status: Closed

EMTE: 0.5

Traceability: US3-AC7, FR-017

---

@FS-3579
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Note is shown even when the selected range has no records

```gherkin
  Scenario: The shortened-history note stays visible when the result set is empty
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And trailer {T-W1} has no history records between {empty_start} and {empty_end}, both after {T}
    And the web app "History available from" note flag is on
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with date range {empty_start} to {empty_end} and generates the report
    Then the note "Note: History available from {T}" is displayed
    And the {Asset History} table shows "No data found."
```

Automation Recommendation: Candidate

Status: Closed

EMTE: 0.5

Traceability: FR-017

---

@FS-3580
## [px-web-app][FS-3478-asset-history-transfer-visibility] - A date range starting before the transfer only narrows the result

```gherkin
  Scenario: Records returned are inside both the entered range and the allowed window
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with a date range from {range_start} before {T} to {range_end} after {T} and generates the report
    Then every record in the {Asset History} table falls between {T} and {range_end}
    And no record before {T} or after {range_end} is listed
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: US3-AC4, FR-014, SC-005

---

@FS-3581
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Date range entirely before the transfer returns a normal empty result

```gherkin
  Scenario: A range wholly outside the visibility window shows no data and no error
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And trailer {T-W1} has history records between {old_start} and {old_end}, both before {T}
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with date range {old_start} to {old_end} and generates the report
    Then the {Asset History} table shows "No data found."
    And no error message is displayed
    And nothing on the screen reveals that records exist in the requested range
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: FR-014, FR-018

---

@FS-3582
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Paged history never shows pre-transfer records and totals match the pages

```gherkin
  Scenario: Walking every page of a history spanning the transfer
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And trailer {T-W1} has more records after {T} than fit on one page of the {Asset History} table
    And user U-A is signed in and navigates to /reports/asset-history
    When user generates the report for {T-W1} with a range spanning {T} and opens every page of the {Asset History} table
    Then no page lists a record with a time before {T}
    And the {total records} count equals the sum of the records listed on all pages
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: US3-AC5, FR-002, SC-005

---

@FS-3583
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Map playback and breadcrumbs show only points inside the window

```gherkin
  Scenario: The map draws no location from before the trailer arrived
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And trailer {T-W1} reported locations {pre_transfer_location} before {T} and {post_transfer_location} after {T}
    And user U-A is signed in and navigates to /reports/asset-history
    When user generates the report for {T-W1} with a range spanning {T} and starts {map playback}
    Then the map breadcrumbs and playback include {post_transfer_location}
    And the map breadcrumbs and playback do not include {pre_transfer_location}
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: FR-016, SC-005

---

@FS-3584
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Geofence names on history rows come only from inside the window

```gherkin
  Scenario: No geofence visited before the transfer appears on the user's history rows
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was inside geofence {G-before} only before {T} and inside geofence {G-after} only after {T}
    And trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And user U-A is signed in and navigates to /reports/asset-history
    When user generates the report for {T-W1} with a range spanning {T}
    Then the {Geofence} column shows {G-after} on rows after {T}
    And {G-before} does not appear anywhere in the {Asset History} table
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: FR-016, SC-005

---

@FS-3585
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Former account user sees nothing after the trailer leaves

```gherkin
  Scenario: After A → B, the user of account A gets an empty result, not an error
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} moved from the Wabash master account to account {A} at {T1} and from {A} to {B} at {T2}
    And user U-A is signed in and navigates to /reports/asset-history
    When user requests the history of trailer {T-W1} with a range covering {T1} to {T2}
    Then the {Asset History} table shows "No data found."
    And no "History available from" note is displayed
    And no error message is displayed
    And the map shows no playback points or breadcrumbs
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: US3-AC2, FR-011, FR-018

---

@FS-3586
## [px-web-app][FS-3478-asset-history-transfer-visibility] - New account user sees history only from the A → B transfer

```gherkin
  Scenario: The user of account B sees records from the A → B time onward
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} moved from the Wabash master account to account {A} at {T1} and from {A} to {B} at {T2}
    And user U-B is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with a range from before {T1} to after {T2} and generates the report
    Then every record in the {Asset History} table has a time at or after {T2}
    And the note "Note: History available from {T2}" is displayed
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.25

Traceability: FR-011, SC-005

---

@FS-3587
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Back-and-forth transfer shows only the period since the last arrival

```gherkin
  Scenario: After A → B → A, the user of account A sees records only since the B → A transfer
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} moved Master → {A} at {T1}, {A} → {B} at {T2} and {B} → {A} at {T3}
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with a range from before {T1} to after {T3} and generates the report
    Then every record in the {Asset History} table has a time at or after {T3}
    And no record from the first period in {A} between {T1} and {T2} is listed
    And the note "Note: History available from {T3}" is displayed
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: US3-AC3, FR-011, SC-005

---

@FS-3588
## [px-web-app][FS-3478-asset-history-transfer-visibility] - User with several Wabash accounts keeps history across moves between their own accounts

```gherkin
  Scenario: A move between two accounts the user can access does not shorten their history
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} moved from the Wabash master account to account {A} at {T1} and from {A} to {B} at {T2}
    And user U-AB has access to both {A} and {B}
    And user U-AB is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with a range from before {T1} to after {T2} and generates the report
    Then the {Asset History} table lists records from {T1} onward, including the period in {A} between {T1} and {T2}
    And no record before {T1} is listed
    And the note "Note: History available from {T1}" is displayed
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: FR-012, SC-005

---

@FS-3589
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Transfer boundary is applied in UTC and includes the record at the transfer moment

```gherkin
  Scenario: A record stamped exactly at a midnight UTC transfer belongs to the new account for a user in another time zone
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {date} 00:00:00 UTC
    And trailer {T-W1} has a history record stamped exactly {date} 00:00:00 UTC and one stamped one second earlier
    And user U-A has display time zone "America/Los_Angeles"
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with a date range covering {date} and generates the report
    Then the {Asset History} table includes the record stamped {date} 00:00:00 UTC, shown in America/Los_Angeles time
    And the record stamped one second before the transfer is not listed
    And the note "Note: History available from {date}" shows the UTC date {date}, not the America/Los_Angeles local date
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: US3-AC6, FR-014, SC-005

---

@FS-3590
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Late-arriving data is judged by when it happened

```gherkin
  Scenario: A record received after the transfer but recorded before it is not shown to the new account
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And a history record with event time {T_minus} before {T} was received by the platform at {received_at} after {T}
    And a history record with event time {T_plus} after {T} exists
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with a range spanning {T} and generates the report
    Then the record with event time {T_plus} is listed
    And the record with event time {T_minus} is not listed
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: FR-014

---

@FS-3591
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Never-transferred Wabash trailer shows full history with no note

```gherkin
  Scenario: A trailer that never moved into the user's account from elsewhere is unaffected by the rule
    Given the Wabash rule is enabled
    And Wabash trailer {T-W0} has been in account {A} for its whole recorded history
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W0} with date range {range} and generates the report
    Then the {Asset History} table lists the same records as the baseline for {T-W0} and {range}
    And no "History available from" note is displayed
```

Automation Recommendation: Candidate

Status: Closed

EMTE: 0.5

Traceability: US5-AC1, FR-013, SC-007

---

@FS-3592
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Transfer rebuilt from before release shortens history from its rebuilt time

```gherkin
  Scenario: A past transfer rebuilt from asset change history applies the window like a new transfer
    Given the Wabash rule is enabled
    And past transfers have been rebuilt and the approximate-time list has been reviewed by the Product Owner
    And Wabash trailer {T-W2} was moved from the Wabash master account to account {A} before release, with rebuilt transfer time {T_rebuilt}
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W2} with a range from before {T_rebuilt} to after {T_rebuilt} and generates the report
    Then every record in the {Asset History} table has a time at or after {T_rebuilt}
    And the note "Note: History available from {T_rebuilt}" is displayed
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: US2-AC4, FR-007

---

@FS-3593
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Wabash master-account users see a transferred trailer's complete history

```gherkin
  Scenario Outline: A master-account user with the <role> access level sees every stored record
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And trailer {T-W1} has {stored_total} stored records in date range {range} spanning {T}
    And user U-M has the <role> access level on the Wabash master account
    And user U-M is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with date range {range} and generates the report
    Then the {total records} count equals {stored_total}
    And records from before and after {T} are listed
    And no "History available from" note is displayed

    Examples:
      | role      |
      | Admin     |
      | Read Only |
      | With TVL  |
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: US4-AC1, FR-010, SC-006

---

@FS-3594
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Master-account user sees former account periods after several transfers

```gherkin
  Scenario: After Master → A → B, a master-account user still sees account A's period
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} moved from the Wabash master account to account {A} at {T1} and from {A} to {B} at {T2}
    And user U-M is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with a range from before {T1} to after {T2} and generates the report
    Then the {Asset History} table lists records before {T1}, between {T1} and {T2}, and after {T2}
    And the {total records} count equals the stored total for that range
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: US4-AC2, FR-010, SC-006

---

@FS-3595
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Non-Wabash trailer moved between its organization's accounts is unaffected

```gherkin
  Scenario: A non-Wabash user sees a transferred trailer's history as before release, with no note
    Given the access check mode is "ENFORCE"
    And the Wabash rule is enabled
    And non-Wabash trailer {T-X2} was transferred from account {X1} to account {X2} of organization {X} at {T}
    And user U-X has access to account {X2}
    And user U-X is signed in and navigates to /reports/asset-history
    When user selects trailer {T-X2} with a range spanning {T} and generates the report
    Then the {Asset History} table lists the same records as the baseline, including records before {T}
    And no "History available from" note is displayed
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: US2-AC2, US5-AC2, FR-009, SC-007

---

@FS-3596
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Switching the Wabash rule off restores full history

```gherkin
  Scenario: With the Wabash rule off, the user of account A sees pre-transfer history again
    Given the Wabash rule is disabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with a range spanning {T} and generates the report
    Then the {Asset History} table lists records before and after {T}, matching the baseline
    And no "History available from" note is displayed
```

Automation Recommendation: Do Not Automate

Status: Closed

EMTE: 0.5

Traceability: US5-AC3, FR-015, FR-020

---

@FS-3597
## [px-web-app][FS-3478-asset-history-transfer-visibility] - Note stays hidden when the web app note flag is off

```gherkin
  Scenario: A shortened history shows no note when the environment flag is off
    Given the Wabash rule is enabled
    And Wabash trailer {T-W1} was transferred from the Wabash master account to account {A} at {T}
    And the web app "History available from" note flag is off
    And user U-A is signed in and navigates to /reports/asset-history
    When user selects trailer {T-W1} with a range spanning {T} and generates the report
    Then no "History available from" note is displayed
    And the {Asset History} table lists only records at or after {T}
```

Automation Recommendation: Candidate

Status: Closed

EMTE: 0.5

Traceability: FR-017

---
