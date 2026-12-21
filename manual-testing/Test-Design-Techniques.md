
# Test Design Techniques

## 1. Document Information

| Field | Details |
|---|---|
| Document ID | TDT-001 |
| Project Name | E-Commerce QA Testing Project |
| Application | SauceDemo (Swag Labs) |
| Version | 1.0 |
| Prepared By | Chamal Lakshan |
| Role | QA Tester |
| Testing Phase | Manual Testing |
| Status | Designed |

## 2. Introduction

This document describes the test design
techniques selected for manual testing
of the SauceDemo e-commerce application.

Application URL:
https://www.saucedemo.com/

The purpose is to identify representative
test data, improve requirement coverage,
and support effective test case development.

## 3. Reference Documents

- Application-Overview.md
- Test-Plan.md
- Requirements.md
- Test-Scenarios.xlsx

## 4. Selected Test Design Techniques

| Technique | Category |
|---|---|
| Equivalence Partitioning | Black-box |
| Boundary Value Analysis | Black-box |
| Decision Table Testing | Black-box |
| State Transition Testing | Black-box |
| Error Guessing | Experience-based |

## 5. Equivalence Partitioning

### 5.1 Description

Equivalence Partitioning divides input data
into groups that are expected to be processed
in a similar manner by the application.

Representative values are selected from
valid and invalid partitions.

### 5.2 Application: Login Module

Requirements: FR-001 to FR-006

Scenarios: TS-001 to TS-006

| ID | Partition | Username | Password | Expected Result |
|---|---|---|---|---|
| EP-001 | Valid active user | standard_user | secret_sauce | Login successful |
| EP-002 | Invalid username | invalid_user | secret_sauce | Login rejected |
| EP-003 | Invalid password | standard_user | wrong_password | Login rejected |
| EP-004 | Empty username | Empty | secret_sauce | Validation error |
| EP-005 | Empty password | standard_user | Empty | Validation error |
| EP-006 | Locked account | locked_out_user | secret_sauce | Access denied |

## 6. Boundary Value Analysis

### 6.1 Description

Boundary Value Analysis focuses on values
at and near the boundaries of ordered
input partitions.

### 6.2 Illustrative Example

Assume a hypothetical password length
requirement of 8 to 16 characters.

| Value | Boundary | Expected Result |
|---|---|---|
| 7 | Minimum - 1 | Reject |
| 8 | Minimum | Accept |
| 9 | Minimum + 1 | Accept |
| 15 | Maximum - 1 | Accept |
| 16 | Maximum | Accept |
| 17 | Maximum + 1 | Reject |

This example is for learning purposes only.
It is not a confirmed SauceDemo requirement.

### 6.3 Application: Checkout Information

Requirements: FR-021, FR-022, FR-023

Scenarios: TS-021, TS-022, TS-023

| ID | Field | Test Data | Length | Expected Behavior |
|---|---|---|---|---|
| BVA-001 | First Name | Empty | 0 | Validation error |
| BVA-002 | First Name | A | 1 | Explore acceptance |
| BVA-003 | First Name | Ab | 2 | Explore acceptance |
| BVA-004 | Last Name | Empty | 0 | Validation error |
| BVA-005 | Last Name | B | 1 | Explore acceptance |
| BVA-006 | Last Name | Bc | 2 | Explore acceptance |
| BVA-007 | Postal Code | Empty | 0 | Validation error |
| BVA-008 | Postal Code | 1 | 1 | Explore acceptance |
| BVA-009 | Postal Code | 12 | 2 | Explore acceptance |

All other required fields should contain
valid sample data during each check.

### 6.4 Limitations

Official minimum and maximum field lengths
and supported postal code formats have
not been confirmed.

Short input checks are exploratory boundary
probes. Acceptance or rejection alone does
not establish a defect without an agreed
expected behavior.

Related clarification questions:
RQ-001 and RQ-002.

## 7. Decision Table Testing

### 7.1 Description

Decision Table Testing identifies combinations
of conditions and their corresponding
expected system actions.

### 7.2 Application: Login Module

Requirements: FR-001, FR-002, FR-003, FR-006

| Conditions / Actions | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| Valid username | Yes | Yes | No | Yes |
| Valid password | Yes | No | - | Yes |
| Active account | Yes | - | - | No |
| Allow login | Yes | No | No | No |
| Reject login | No | Yes | Yes | Yes |

A dash indicates that the condition is
irrelevant to the decision in that rule.

Empty input validations are covered
separately.

### 7.3 Application: Checkout Information

Requirements: FR-020 to FR-023

Scenarios: TS-020 to TS-023

| ID | First Name | Last Name | Postal Code | Expected Action |
|---|---|---|---|---|
| DT-001 | Filled | Filled | Filled | Continue |
| DT-002 | Filled | Filled | Empty | Reject |
| DT-003 | Filled | Empty | Filled | Reject |
| DT-004 | Filled | Empty | Empty | Reject |
| DT-005 | Empty | Filled | Filled | Reject |
| DT-006 | Empty | Filled | Empty | Reject |
| DT-007 | Empty | Empty | Filled | Reject |
| DT-008 | Empty | Empty | Empty | Reject |

Filled fields contain otherwise valid
sample data.

The exact validation message and validation
order will be checked during test execution.

## 8. State Transition Testing

### 8.1 Description

State Transition Testing verifies how
the application moves between different
states in response to events or actions.

### 8.2 Application: Authentication

| ID | Current State | Event | Expected State | Requirement |
|---|---|---|---|---|
| ST-001 | Logged Out | Valid login | Logged In | FR-001 |
| ST-002 | Logged Out | Invalid username | Logged Out | FR-002 |
| ST-003 | Logged Out | Invalid password | Logged Out | FR-003 |
| ST-004 | Logged In | Logout | Logged Out | FR-031 |
| ST-005 | Logged Out | Access protected page | Logged Out | FR-032 |

### 8.3 Application: Shopping Cart

| ID | Current State | Event | Expected State | Requirement |
|---|---|---|---|---|
| ST-006 | Empty cart | Add first item | One item | FR-014 |
| ST-007 | One item | Add second item | Two items | FR-016 |
| ST-008 | Two items | Remove one item | One item | FR-015 |
| ST-009 | One item | Remove last item | Empty cart | FR-016 |
| ST-010 | Cart with items | Complete order | Empty cart | FR-030 |

## 9. Error Guessing

### 9.1 Description

Error Guessing is an experience-based
technique used to identify potential
defects based on common software errors,
tester knowledge, and application behavior.

### 9.2 Identified Test Conditions

| ID | Module | Test Condition |
|---|---|---|
| EG-001 | Login | Submit both fields empty |
| EG-002 | Login | Enter username with spaces |
| EG-003 | Login | Enter uppercase username |
| EG-004 | Login | Double-click Login |
| EG-005 | Shopping Cart | Refresh after adding items |
| EG-006 | Shopping Cart | Rapidly add and remove items |
| EG-007 | Checkout | Attempt checkout with an empty cart |
| EG-008 | Checkout | Enter spaces-only first name |
| EG-009 | Checkout | Enter letters in postal code |
| EG-010 | Checkout | Enter a long customer name |
| EG-011 | Order Confirmation | Double-click Finish |
| EG-012 | Session | Press browser Back after logout |
| EG-013 | Session | Access inventory without login |
| EG-014 | Product Sorting | Change sorting after adding items |
| EG-015 | Order Confirmation | Refresh confirmation page |

Unconfirmed expected behaviors will be
recorded as exploratory observations.

## 10. Technique and Requirement Mapping

| Technique | Module | Requirement References |
|---|---|---|
| Equivalence Partitioning | Login | FR-001 to FR-006 |
| Boundary Value Analysis | Checkout | FR-021 to FR-023 |
| Decision Table Testing | Login | FR-001, FR-002, FR-003, FR-006 |
| Decision Table Testing | Checkout | FR-020 to FR-023 |
| State Transition Testing | Authentication | FR-001, FR-002, FR-003, FR-031, FR-032 |
| State Transition Testing | Shopping Cart | FR-014, FR-015, FR-016, FR-030 |
| Error Guessing | Multiple modules | Applicable requirements and open clarifications |

## 11. Test Design Approach

- Select representative valid and invalid inputs.
- Identify relevant input boundaries.
- Evaluate combinations of business conditions.
- Verify valid and invalid state transitions.
- Explore potential defect conditions.
- Map applicable conditions to requirements.
- Avoid unnecessary duplicate test cases.
- Prioritize high-risk functionality.
- Record unresolved expected behaviors.

## 12. Assumptions and Limitations

- This is an independent educational QA project.
- Formal SauceDemo requirements are unavailable.
- Requirements and expected behaviors are inferred.
- Hypothetical examples are not official requirements.
- Unconfirmed input boundaries require clarification.
- Only public demo credentials and sample data
  will be used.
- No test execution results are recorded
  in this document.
- Exploratory observations are not automatically
  classified as confirmed defects.

## 13. Conclusion

The selected test design techniques provide
a structured foundation for developing
effective manual test cases.

These techniques will be applied during
test case development and subsequent
test execution to improve coverage and
identify potential defects.
