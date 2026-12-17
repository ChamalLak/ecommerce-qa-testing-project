
# Software Requirements Analysis

## 1. Document Information

| Field | Details |
|---|---|
| Document ID | RA-001 |
| Project Name | E-Commerce QA Testing Project |
| Application | SauceDemo (Swag Labs) |
| Version | 1.0 |
| Prepared By | Chamal Lakshan |
| Role | QA Tester |
| Testing Phase | Manual Testing |
| Status | Draft |

## 2. Introduction

This document identifies the functional and
non-functional requirements of the SauceDemo
e-commerce web application for manual testing.

Application URL:
https://www.saucedemo.com/

The requirements will be used as a foundation
for test scenario design, test case development,
test execution, and requirement traceability.

## 3. Requirement Sources

The requirements are derived from:

- Application familiarization
- Application user interface
- Observed application behavior
- Common e-commerce user expectations
- Application Overview document
- Manual Testing Test Plan

No official Software Requirements Specification
(SRS) has been provided for this project.

All requirements in this document are inferred
and represent proposed testing expectations.

## 4. Requirement Identification

- FR: Functional Requirement
- NFR: Non-Functional Requirement

Each requirement has a unique identifier
to support traceability.

## 5. Requirement Priority

| Priority | Description |
|---|---|
| High | Critical to the main application workflow |
| Medium | Important supporting functionality |
| Low | Limited impact on the main workflow |

Priorities are assigned for this educational
testing project based on estimated user impact.

## 6. Functional Requirements

### 6.1 Login Module

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | The system shall allow an active user to log in with valid credentials. | High |
| FR-002 | The system shall reject an invalid username and display an error message. | High |
| FR-003 | The system shall reject an invalid password and display an error message. | High |
| FR-004 | The system shall display a validation message when the username is empty. | High |
| FR-005 | The system shall display a validation message when the password is empty. | High |
| FR-006 | The system shall prevent locked users from logging in. | High |

### 6.2 Product Inventory and Details

| ID | Requirement | Priority |
|---|---|---|
| FR-007 | The system shall display available products after successful login. | High |
| FR-008 | The system shall display product names, images, descriptions, and prices. | Medium |
| FR-009 | The system shall allow users to view individual product details. | Medium |

### 6.3 Product Sorting

| ID | Requirement | Priority |
|---|---|---|
| FR-010 | The system shall allow users to sort products by name from A to Z. | Medium |
| FR-011 | The system shall allow users to sort products by name from Z to A. | Medium |
| FR-012 | The system shall allow users to sort products by price from low to high. | Medium |
| FR-013 | The system shall allow users to sort products by price from high to low. | Medium |

### 6.4 Shopping Cart

| ID | Requirement | Priority |
|---|---|---|
| FR-014 | The system shall allow users to add products to the shopping cart. | High |
| FR-015 | The system shall allow users to remove products from the shopping cart. | High |
| FR-016 | The system shall update the cart item count when products are added or removed. | High |
| FR-017 | The system shall display the selected products in the shopping cart. | High |
| FR-018 | The system shall allow users to return to the Products page using Continue Shopping. | Medium |

### 6.5 Checkout Information

| ID | Requirement | Priority |
|---|---|---|
| FR-019 | The system shall allow users with selected products to navigate to checkout. | High |
| FR-020 | The system shall allow users to continue after providing valid required customer information. | High |
| FR-021 | The system shall display a validation message when the first name is empty. | High |
| FR-022 | The system shall display a validation message when the last name is empty. | High |
| FR-023 | The system shall display a validation message when the postal code is empty. | High |

### 6.6 Checkout Overview

| ID | Requirement | Priority |
|---|---|---|
| FR-024 | The system shall display the selected products in the checkout overview. | High |
| FR-025 | The system shall calculate the item subtotal correctly. | High |
| FR-026 | The system shall display the applicable tax amount. | High |
| FR-027 | The system shall calculate the final total as the item subtotal plus tax. | High |

### 6.7 Order Confirmation

| ID | Requirement | Priority |
|---|---|---|
| FR-028 | The system shall allow users to complete an order using the Finish button. | High |
| FR-029 | The system shall display an order confirmation message after successful order completion. | High |
| FR-030 | The system shall clear the shopping cart after successful order completion. | High |

### 6.8 Logout and Session Management

| ID | Requirement | Priority |
|---|---|---|
| FR-031 | The system shall allow users to log out and return to the Login page. | High |
| FR-032 | The system shall prevent unauthenticated users from accessing protected application pages. | High |

## 7. Non-Functional Requirements

The following requirements represent proposed
quality expectations for basic manual checks.

| ID | Category | Requirement | Priority |
|---|---|---|---|
| NFR-001 | Usability | Required form fields shall have understandable labels or placeholders. | Medium |
| NFR-002 | Usability | Error messages shall clearly communicate the relevant input problem. | Medium |
| NFR-003 | UI Consistency | Product names and prices shall be consistent across inventory, cart, and checkout pages. | Medium |
| NFR-004 | Security | The password field shall mask entered password characters. | High |
| NFR-005 | Compatibility | The main user workflow shall function consistently on the selected test browsers. | Medium |

## 8. Business Rules

| ID | Business Rule |
|---|---|
| BR-001 | Authentication is required to access protected pages. |
| BR-002 | Locked users are not permitted to log in. |
| BR-003 | Cart item count represents the number of selected products. |
| BR-004 | First name, last name, and postal code are required for checkout. |
| BR-005 | Item subtotal equals the sum of selected item prices. |
| BR-006 | Final order total equals the item subtotal plus tax. |

Business rules are inferred from the application
workflow and proposed testing expectations.

## 9. Requirement Clarifications

| ID | Question | Status |
|---|---|---|
| RQ-001 | What is the maximum allowed length of customer name fields? | Open |
| RQ-002 | Which postal code formats are officially supported? | Open |
| RQ-003 | Should checkout be allowed when the cart is empty? | Open |
| RQ-004 | What tax rate and rounding rules should be applied? | Open |
| RQ-005 | What browser versions are officially supported? | Open |
| RQ-006 | What is the expected session timeout duration? | Open |

Unconfirmed requirements will not be treated
as official acceptance criteria.

Unexpected behavior related to these questions
will be documented as observations until the
expected behavior can be established.

## 10. Assumptions and Limitations

- This is an independent educational QA project.
- No official SRS document is available.
- All requirements are inferred.
- Requirement priorities are project-defined.
- Only publicly provided demo credentials and
  sample customer data will be used.
- No real payment transactions will be performed.
- Formal performance, penetration, database,
  API, and automation testing are excluded
  from this manual testing phase.
- Browser compatibility checks are limited to
  the available test environment.

## 11. Requirement Summary

| Requirement Type | Count |
|---|---|
| Functional Requirements | 32 |
| Non-Functional Requirements | 5 |
| Total Test Requirements | 37 |

Additional analysis items:

- Business Rules: 6
- Open Clarification Questions: 6

## 12. Conclusion

The identified requirements provide a structured
foundation for manual testing of the SauceDemo
application.

These requirements will be mapped to test
scenarios and test cases to support test coverage
and requirement traceability.

The document will be updated if additional
requirements or clarifications are identified.
