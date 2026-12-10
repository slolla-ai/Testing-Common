Test Type: Component UI

Feature: Users - Delete User Dialog Reports the True Outcome of a User Change

Purpose:\
Validate that the Delete User dialog, and the user create and edit views that share the same replication, show a success confirmation only when the change took effect everywhere, and otherwise keep the administrator on the dialog with a message that names every area that refused the change and why, per FS-2462 (the fix for the FS-3094 production analysis). Each scenario stubs the backing user-service response so the component is validated in isolation; the full cross-service journeys are covered by the E2E UI file fs-3094-delete-user-e2e-ui-test-cases.md and are not repeated here.

Base URLs (optional):\
app_ui: {It must be updated by the test reviewer}

Component Location:\
microservice: px-web-app

```gherkin
  Background:
    Given app_ui page is accessible
    And page loads without errors
    And a super admin is signed in and viewing the Users page for {test_org}
    And the backing user-service responses for create, update and delete are stubbed for each scenario
```

## [px-web-app][FS-3094] - A refused delete keeps the dialog open and names the refusing area and its obstacle

```gherkin
  Scenario Outline: Delete User dialog displays the specific refusal returned for the user
    Given user opens the Delete User dialog {delete_user_dialog} for {target_user}
    And user types "CONFIRM DELETE" into the confirmation input {confirm_input}
    And the delete request for {target_user} is stubbed to be refused by "<refusing_area>" because of "<obstacle>"
    When user clicks the Delete button {delete_button}
    Then the Delete User dialog remains open
    And an error message {delete_error_message} is displayed that names "<refusing_area>" and "<obstacle>"
    And the error message is not the generic text "User Deletion is not working right now, please contact customer support at techsupport@roadreadysystem.com, 877-537-3820 for help."
    And the success notification "User successfully deleted." is not displayed

    Examples:
      | refusing_area | obstacle                                |
      | {area_1}      | membership of an alert group            |
      | {area_2}      | report recipient on a scheduled report  |
      | {area_3}      | an asset currently assigned to the user |
```

Automation Recommendation: Candidate

Status: Open

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: US1-AC2, US2-AC4, FR-002, FR-004, FR-005, SC-002, SC-005

---

## [px-web-app][FS-3094] - When several areas refuse a delete, the dialog lists every obstacle in one message

```gherkin
  Scenario: Delete User dialog shows all refusals from a single response
    Given user opens the Delete User dialog {delete_user_dialog} for {target_user}
    And user types "CONFIRM DELETE" into the confirmation input {confirm_input}
    And the delete request for {target_user} is stubbed to be refused by more than one area in a single response:
      | refusing_area | obstacle           |
      | {area_1}      | {obstacle_1}       |
      | {area_2}      | {obstacle_2}       |
      | {area_3}      | {obstacle_3}       |
    When user clicks the Delete button {delete_button}
    Then the Delete User dialog remains open
    And the error message {delete_error_message} reflects the following states:
      | field        | validation_type        |
      | {obstacle_1} | visible with its area  |
      | {obstacle_2} | visible with its area  |
      | {obstacle_3} | visible with its area  |
    And the success notification "User successfully deleted." is not displayed
```

Automation Recommendation: Candidate

Status: Open

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: US1-AC2, EC-7, FR-005, FR-006

---

## [px-web-app][FS-3094] - A delete that cannot reach an area, or gets no answer within 30 seconds, is never shown as a success

```gherkin
  Scenario Outline: Delete User dialog does not report success when the outcome is not yet complete
    Given user opens the Delete User dialog {delete_user_dialog} for {target_user}
    And user types "CONFIRM DELETE" into the confirmation input {confirm_input}
    And the delete request for {target_user} is stubbed to "<stubbed_condition>"
    When user clicks the Delete button {delete_button}
    Then within 30 seconds the Delete User dialog shows a message {delete_error_message} stating the deletion did not complete
    And the success notification "User successfully deleted." is not displayed
    And the Delete User dialog remains open

    Examples:
      | stubbed_condition                                          |
      | report that an area is temporarily unreachable             |
      | report that an area timed out                              |
      | return no response until after 30 seconds have passed      |
```

Automation Recommendation: Candidate

Status: Open

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: US1-AC4, EC-4, FR-002, SC-008

---

## [px-web-app][FS-3094] - A delete accepted by every area shows the success notification and closes the dialog

```gherkin
  Scenario: Delete User dialog confirms a completed deletion
    Given user opens the Delete User dialog {delete_user_dialog} for {target_user}
    And user types "CONFIRM DELETE" into the confirmation input {confirm_input}
    And the delete request for {target_user} is stubbed to succeed in every area
    When user clicks the Delete button {delete_button}
    Then the success notification "User successfully deleted." is displayed within 30 seconds
    And the Delete User dialog is closed
    And no error message {delete_error_message} is displayed
```

Automation Recommendation: Candidate

Status: Open

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: US1-AC1, FR-002, SC-008

---

## [px-web-app][FS-3094] - A user's created-record history is not presented as a reason the delete was refused

```gherkin
  Scenario: Delete User dialog for a user who created records shows success when nothing else blocks the delete
    Given {creator_user} has created at least one account, one organization and one other user
    And user opens the Delete User dialog {delete_user_dialog} for {creator_user}
    And user types "CONFIRM DELETE" into the confirmation input {confirm_input}
    And the delete request for {creator_user} is stubbed to succeed in every area
    When user clicks the Delete button {delete_button}
    Then the success notification "User successfully deleted." is displayed
    And no message on the Delete User dialog mentions records created by {creator_user}
```

Automation Recommendation: Candidate

Status: Open

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: US2-AC1, FR-010, SC-003

---

## [px-web-app][FS-3094] - Retrying a refused delete clears the earlier refusal before showing the new outcome

```gherkin
  Scenario: Delete User dialog replaces a stale refusal on the next attempt
    Given user opens the Delete User dialog {delete_user_dialog} for {target_user}
    And user types "CONFIRM DELETE" into the confirmation input {confirm_input}
    And the first delete request for {target_user} was refused and its error message {delete_error_message} is displayed
    And the next delete request for {target_user} is stubbed to succeed in every area
    When user clicks the Delete button {delete_button} again
    Then the earlier error message {delete_error_message} is no longer displayed
    And the success notification "User successfully deleted." is displayed
```

Automation Recommendation: Candidate

Status: Open

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: FR-002, FR-005

---

## [px-web-app][FS-3094] - A record whose creator was deleted displays no creator instead of an error

```gherkin
  Scenario Outline: Record view shows an empty creator for a record created by a deleted user
    Given the "<record_type>" {created_record} is stubbed with its own data and no creator
    When user opens {created_record} in {record_view}
    Then {created_record} is displayed with all of its own data
    And the creator field {creator_field} is shown empty
    And no error message or broken reference is displayed on {record_view}

    Examples:
      | record_type  |
      | account      |
      | organization |
      | user         |
```

Automation Recommendation: Candidate

Status: Open

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: US2-AC2, US2-AC3, FR-011

---

## [px-web-app][FS-3094] - Creating a user that an area refuses is reported as not completed

```gherkin
  Scenario: Add User view does not report success when the create is refused
    Given user opens the Add User view {add_user_view}
    And user has completed the required fields for {new_user}
    And the create request for {new_user} is stubbed to be refused by {refusing_area} because of {obstacle}
    When user submits {add_user_view}
    Then a message {add_user_error_message} is displayed stating the creation did not complete and naming {refusing_area} and {obstacle}
    And no success notification for the creation of {new_user} is displayed
```

Automation Recommendation: Candidate

Status: Open

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: US4-AC1, FR-002, FR-005

---

## [px-web-app][FS-3094] - Editing a user that an area refuses is reported as not completed and the previous details stay shown

```gherkin
  Scenario: Edit User view does not report success when the edit is refused
    Given user opens the edit view {edit_user_view} for {target_user}
    And user changes {user_detail_field} from {previous_value} to {new_value}
    And the update request for {target_user} is stubbed to be refused by {refusing_area} because of {obstacle}
    When user saves {edit_user_view}
    Then a message {edit_user_error_message} is displayed stating the edit did not complete and naming {refusing_area} and {obstacle}
    And no success notification for the edit of {target_user} is displayed
    And {user_detail_field} shows {previous_value} after the view is reloaded
```

Automation Recommendation: Candidate

Status: Open

EMTE: {It must be updated by the test reviewer — value in decimal hours, e.g. 0.5}

Traceability: US4-AC2, FR-002, FR-005

---
