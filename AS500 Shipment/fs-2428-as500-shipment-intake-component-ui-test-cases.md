Test Type: Component UI

Feature: Imported Shipment Files Listing - Displaying AS500 Mailbox-Originated Runs

Purpose:
Confirm the existing "imported shipment files" listing — unmodified by this feature — correctly and safely displays the new data shapes this feature introduces (a mailbox-originated run with no submitter contact address, and an uncapped record count), and continues to display the new validation-driven rejections without any change to how it renders existing web-app runs. This feature adds no new UI code (its Cross-Repo Implementation names no UI repository); these cases exist because a pre-existing screen is being fed data it has never received before.

Component Location:
microservice: [MISSING: the feature specification (spec.md) and its Cross-Repo Implementation table do not name the application that owns the existing "imported shipment files" listing referenced in the spec's Assumptions — PENDING COMPLETION BY TEST CASE VALIDATOR]

```gherkin
Background:
Given the existing "imported shipment files" listing is accessible
And the page loads without errors
And an internal user (for example, a member of the support team) is viewing it
```

## [px-asset-service][FS-2428-as500-shipment-intake] - A mailbox-originated run with no submitter address still appears correctly in the listing

```gherkin
Scenario: Listing displays a mailbox run by its processing reference despite having no submitter contact address
Given a shipment run was submitted through the AS500 intake mailbox and has no submitter contact email
When the internal user looks up that run in the imported shipment files listing by its processing reference
Then the run appears in the listing with its file name, status, and processing reference
And no error, blank row, or broken field is shown on account of the missing submitter contact address
```

Automation Recommendation: Candidate

Status: Approved

EMTE: 0.5

Traceability: FR-010, FR-013

---

## [px-asset-service][FS-2428-as500-shipment-intake] - A run's processing reference in the listing matches the identifier used in its outcome notification

```gherkin
Scenario: Processing reference is consistent between the listing and the notification
Given a mailbox-originated run has completed and generated an outcome notification
When the internal user opens that notification and then looks up the same processing reference in the imported shipment files listing
Then the listing shows a run whose processing reference matches the one in the notification
And the internal user can identify it as the same run without ambiguity
```

Automation Recommendation: Candidate

Status: Approved

EMTE: 0.5

Traceability: FR-010

---

## [px-asset-service][FS-2428-as500-shipment-intake] - A web-app run rejected only by the new Customer ID or Shipping Date checks displays exactly like any other partially-rejected run

```gherkin
Scenario Outline: Listing renders a newly-introduced rejection reason the same way it renders any other rejection
Given a shipment file submitted through the existing web-app upload path contains one record with {new_defect}, which this feature is the first to reject
When the internal user views that run in the imported shipment files listing
Then the run's status is shown as "completed with errors", the same way any other run containing a rejected record is shown
And nothing about the listing's rendering breaks or changes on account of this being a newly-introduced rejection reason

Examples:
| new_defect                     |
| a missing Customer ID          |
| an invalid Shipping Date value |
```

Automation Recommendation: Candidate

Status: Approved

EMTE: 0.75

Traceability: FR-005, FR-007, FR-008, SC-003

---

## [px-asset-service][FS-2428-as500-shipment-intake] - A mailbox run with far more records than the old web-app cap still renders correctly

```gherkin
Scenario: Listing handles a record count the screen has never encountered before
Given a mailbox-originated run completed with well over 100 records, more than the existing web-app upload path has ever allowed in a single run
When the internal user opens that run in the imported shipment files listing
Then the run's summary information is displayed without truncation, timeout, or a rendering error
```

Automation Recommendation: Candidate

Status: Approved

EMTE: 0.75

Traceability: FR-014, SC-007

---
