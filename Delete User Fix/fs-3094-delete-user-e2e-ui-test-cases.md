Test Type: E2E UI

Feature: E2E UI - Super Admin Deletes a User from the Users Page

Purpose:\
Validate that a super admin deleting a user from Users is either fully applied (user removed and unable to sign in) or truthfully refused with the actual obstacle shown, leaving the user intact and able to sign in, and never touching another user's access, per the FS-3094 production analysis and the FS-2462 fix

Base URLs:\
app_ui: {It must be updated by the test reviewer}

```gherkin
  Background:
    Given the application UI is accessible in a non-production environment
    And a super admin test user {super_admin} exists with permission to delete users
    And a test organization {test_org} exists with a Users page
    And every target user prepared for these scenarios has an active sign-in identity and at least one access level
    And the super admin is not logged in
```

@FS-3516
## [px-user-service][FS-3094] - Deleting a user who created records leaves them fully intact and able to sign in when the delete is refused

```gherkin
  Scenario: Journey variation or failure flow - delete is refused because the user created an account, user or organization
    Given the user {creator_user} in {test_org} has created at least one account, one user and one organization
    And the FS-2462 nullable audit-column change is not yet deployed to the environment
    When the super admin logs in and opens Users for {test_org}
    And the super admin deletes {creator_user} and confirms the delete dialog
    Then an error message is displayed within 30 seconds that names the obstacle as records created by {creator_user}
    And no success confirmation is shown
    And {creator_user} is still listed on Users after the page is refreshed
    And {creator_user} can still sign in to the application with their own credentials
    And {creator_user} still holds the same access levels as before the delete attempt
```

Automation Recommendation: Candidate\
Status: Created\
EMTE: 0.5\
Traceability: FS-3094 > no clear traceability; FS-2462 > US1-AC2, US1-AC3, FR-002, FR-003, FR-005, SC-004, SC-008

---

@FS-3517
## [px-user-service][FS-3094] - Refused delete shows an actionable message instead of a generic server error

```gherkin
  Scenario: Journey variation or failure flow - the database constraint refusal reaches the administrator instead of a generic error
    Given the user {creator_user} in {test_org} has created at least one account
    And the FS-2462 nullable audit-column change is not yet deployed to the environment
    When the super admin deletes {creator_user} from Users and confirms the delete dialog
    Then the delete dialog does not close silently
    And the message displayed is the specific refusal reason "{refusal_message}" and not a generic "something went wrong" or server error message
    And the super admin can tell from the message alone what is blocking the delete without contacting engineering
```

Automation Recommendation: Candidate\
Status: Created\
EMTE: 0.25\
Traceability: FS-3094 > no clear traceability; FS-2462 > US1-AC2, FR-004, FR-005, SC-005

---

@FS-3518
## [px-user-service][FS-3094] - Deleting a user does not remove another user's access level

```gherkin
  Scenario: Journey variation or failure flow - target user's key collides with another user's access-level grant
    Given the user {target_user} in {test_org} has no created records and no memberships
    And a different user {bystander_user} holds an access-level grant whose grant ID equals the user key of {target_user}
    And the tester has noted the access levels {bystander_user} holds before the test
    When the super admin deletes {target_user} from Users and confirms the delete dialog
    Then a success confirmation is displayed
    And {bystander_user} still holds exactly the same access levels as before the delete
    And {bystander_user} can still sign in and reach the pages those access levels allow
```

Automation Recommendation: Do Not Automate\
Status: Created\
EMTE: 0.75\
Traceability: FS-3094 > no clear traceability; FS-2462 > FR-001

---

@FS-3519
## [px-user-service][FS-3094] - User with no history or memberships is deleted everywhere and can no longer sign in

```gherkin
  Scenario: Successful user journey - super admin deletes a user with no created records
    Given the user {plain_user} in {test_org} has never created or edited an account, user or organization
    And {plain_user} has no alert group, report recipient or assigned asset memberships
    When the super admin logs in and opens Users for {test_org}
    And the super admin deletes {plain_user} and confirms the delete dialog
    Then a success confirmation is displayed within 30 seconds
    And {plain_user} is no longer listed on Users after the page is refreshed
    And {plain_user} cannot sign in to the application with their former credentials
```

Automation Recommendation: Candidate\
Status: Created\
EMTE: 0.25\
Traceability: FS-3094 > no clear traceability; FS-2462 > US1-AC1, FR-001, SC-008

---

@FS-3520
## [px-user-service][FS-3094] - User with several access levels is deleted completely and does not reappear

```gherkin
  Scenario: Successful user journey - all of the user's access levels are removed with the user
    Given the user {multi_access_user} in {test_org} holds {access_level_count} access levels
    And {multi_access_user} has no created records and no memberships
    When the super admin deletes {multi_access_user} from Users and confirms the delete dialog
    Then a success confirmation is displayed
    And {multi_access_user} is no longer listed on Users after the page is refreshed
    And {multi_access_user} still does not appear on Users when checked again after {N} minutes
    And {multi_access_user} is not offered anywhere access levels can be assigned in {test_org}
```

Automation Recommendation: Candidate\
Status: Created\
EMTE: 0.5\
Traceability: FS-3094 > no clear traceability; FS-2462 > US1-AC1, FR-001

---

@FS-3521
## [px-user-service][FS-3094] - User who created records can be deleted once the structural fix is in place

```gherkin
  Scenario: Successful user journey - created records survive with no identifiable creator
    Given the user {creator_user} in {test_org} has created the account {created_account}, the user {created_user} and the organization {created_org}
    And the FS-2462 nullable audit-column change is deployed to the environment
    When the super admin deletes {creator_user} from Users and confirms the delete dialog
    Then a success confirmation is displayed within 30 seconds
    And {creator_user} is no longer listed on Users and cannot sign in
    And the following records still open with all their own data intact:
      | field             | validation_type          |
      | {created_account} | visible and unchanged    |
      | {created_user}    | visible and unchanged    |
      | {created_org}     | visible and unchanged    |
    And each of those records shows no creator instead of an error or broken reference
```

Automation Recommendation: Candidate\
Status: Created\
EMTE: 0.75\
Traceability: FS-3094 > no clear traceability; FS-2462 > US2-AC1, US2-AC2, US2-AC3, FR-010, FR-011, SC-003

---

@FS-3522
## [px-user-service][FS-3094] - Membership blocks the delete, every blocker is named, and the user can still sign in

```gherkin
  Scenario Outline: Journey variation matrix - user holds current memberships
    Given the user {member_user} in {test_org} holds the memberships "<memberships>"
    When the super admin deletes {member_user} from Users and confirms the delete dialog
    Then an error message is displayed that names every one of "<memberships>" as blocking the delete
    And no success confirmation is shown
    And {member_user} is still listed on Users and can still sign in
    And {member_user} still holds every one of "<memberships>"

    Examples:
      | memberships                                            |
      | alert group                                            |
      | report recipient                                       |
      | assigned asset                                         |
      | alert group, report recipient, assigned asset          |
```

Automation Recommendation: Candidate\
Status: Created\
EMTE: 1.0\
Traceability: FS-3094 > no clear traceability; FS-2462 > US1-AC2, US1-AC3, US2-AC4, FR-005, FR-006

---

@FS-3523
## [px-user-service][FS-3094] - Retrying the delete of a half-deleted user completes it

```gherkin
  Scenario: Journey variation or failure flow - user already has no sign-in or access levels but is still listed
    Given the user {half_deleted_user} is listed on Users for {test_org}
    And {half_deleted_user} has no sign-in identity and no access levels left from an earlier failed delete
    And nothing else blocks deleting {half_deleted_user}
    When the super admin deletes {half_deleted_user} from Users and confirms the delete dialog
    Then a success confirmation is displayed
    And the missing sign-in identity and access levels are not reported as errors
    And {half_deleted_user} is no longer listed on Users after the page is refreshed
```

Automation Recommendation: Do Not Automate\
Status: Created\
EMTE: 0.5\
Traceability: FS-3094 > no clear traceability; FS-2462 > EC-1, EC-2, FR-007

---

@FS-3524
## [px-user-service][FS-3094] - Delete outcome is the same whichever super admin performs it

```gherkin
  Scenario Outline: Journey variation matrix - different super admins delete equivalent users
    Given the super admin "<admin>" is logged in
    And the user {target} in {test_org} is in the state "<target_state>"
    When "<admin>" deletes {target} from Users and confirms the delete dialog
    Then the result shown is "<expected_outcome>"

    Examples:
      | admin           | target_state                  | expected_outcome                          |
      | {super_admin_1} | no created records            | success, user removed                     |
      | {super_admin_2} | no created records            | success, user removed                     |
      | {super_admin_1} | in an alert group             | refused, alert group named, user retained |
      | {super_admin_2} | in an alert group             | refused, alert group named, user retained |
```

Automation Recommendation: Candidate\
Status: Created\
EMTE: 0.75\
Traceability: FS-3094 > no clear traceability

---
