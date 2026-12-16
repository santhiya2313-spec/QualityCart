# Test Plan - QualityCart E-Commerce Website

## 1. Introduction
This document describes the strategy, scope, and approach for manually testing the QualityCart demo e-commerce application.

## 2. Application Under Test
- **Application:** QualityCart E-Commerce Website (demo application)
- **Testing type:** Manual functional, UI and basic security testing
- **Environment:** Chrome (primary), Firefox and Edge (compatibility); desktop and mobile viewport

## 3. Scope
**In scope:** Registration and Login, Product Search and Filters, Product Details, Shopping Cart, Checkout, Payment validation, Order Confirmation, UI/Responsiveness, basic Security checks, Navigation.

**Out of scope:** Performance/load testing, automation, penetration testing, real payment gateway integration.

## 4. Test Approach
1. Understand application requirements.
2. Prepare test scenarios.
3. Create detailed test cases (50 in this project).
4. Execute test cases against the demo application.
5. Record actual results and attach evidence.
6. Report defects with severity and priority.
7. Prepare a test execution summary.

## 5. Test Design Techniques
Equivalence partitioning, boundary value analysis, error guessing, positive and negative testing.

## 6. Entry Criteria
- Application is available.
- Test scenarios are prepared.
- Test environment is ready.

## 7. Exit Criteria
- Planned test cases have been executed.
- Critical defects are documented.
- Test execution summary is prepared.

## 8. Defect Management
| Severity | Meaning |
|---|---|
| High | Blocks a key flow or causes security/data risk |
| Medium | Feature works partially or has a workaround |
| Low | Cosmetic or minor issue |

Defect lifecycle: New > Assigned > In Progress > Fixed > Retest > Closed / Reopened.

## 9. Deliverables
Test plan, test cases, bug reports, execution report, test summary dashboard, evidence screenshots.

## 10. Risks
- Demo application may change during testing.
- Limited browser/device coverage.

## 11. Note on Data
Test cases start as **Not Executed**. Bug reports, execution results, dashboards and screenshots in this repository are **illustrative sample data** and must be replaced with real results after actual test execution.
