# QualityCart - E-Commerce Manual Testing

![Test Summary](outputs/test-summary.png)

> **Disclaimer:** Execution results, bug reports, dashboards and screenshots in this repository are **illustrative sample data**. They are not the result of real testing of a live website. Replace them after actual execution.

## Project Overview
QualityCart is a manual software testing project designed to evaluate the functionality, usability, reliability and user experience of an e-commerce website. It covers registration, login, product search, filtering, shopping cart, checkout, payment validation and order confirmation.

## Objectives
- Verify user registration and login functionality.
- Validate product search and filtering.
- Test add-to-cart and remove-from-cart operations.
- Verify checkout and order placement workflows.
- Identify functional and UI defects.
- Prepare test cases and bug reports.
- Evaluate application quality through test execution summaries.

## Tools
| Technology | Purpose |
|---|---|
| Manual Testing | Functional verification |
| Excel | Test case management |
| Google Sheets | Test execution tracking |
| Jira | Sample defect tracking workflow |
| Chrome DevTools | Browser inspection |
| HTML/CSS | Demo test application |
| Microsoft Word | Test documentation |

## Testing Scope
Login and Registration, Product Search and Filters, Product Details, Shopping Cart, Checkout and Payment, Order Confirmation, UI, Security basics, Navigation.

## Test Coverage (50 test cases)
| Module | Test Cases |
|---|---|
| Registration | 6 |
| Login | 6 |
| Search | 6 |
| Cart | 7 |
| Checkout | 6 |
| Order | 2 |
| Navigation | 3 |
| UI | 3 |
| Security | 2 |
| Filter | 4 |
| Product Details | 2 |
| Payment | 3 |

## Methodology
Requirement analysis > Test scenarios > Test case design > Execution > Defect reporting > Test summary.

## Folder Structure
```text
QualityCart-Manual-Testing/
├── README.md
├── test-plan.md
├── test-cases/test-cases.csv
├── bug-reports/bug-report.csv
├── test-execution/ (execution-report.csv, execution-summary.csv, initial-planning-values.csv)
├── test-evidence/ (login, product-search, cart, checkout - illustrative)
├── outputs/ (test-summary.png, defect-summary.png)
└── docs/PROJECT_EXPLANATION.md
```

## How to Use With Real Testing
1. Open `test-cases/test-cases.csv` and execute each case.
2. Update the Status column (Passed / Failed / Blocked).
3. Log real defects in `bug-reports/bug-report.csv`.
4. Update `test-execution/` files and regenerate charts.
5. Replace images in `test-evidence/` with real screenshots.

## Conclusion
QualityCart demonstrates a structured manual testing workflow for an e-commerce application, covering test planning, test case design, functional validation, defect documentation and test execution reporting. It showcases practical knowledge of software testing fundamentals and QA documentation.
