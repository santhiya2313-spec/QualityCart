# QualityCart - Project Explanation (Interview Preparation)

> Be honest in interviews: say this is a **practice/portfolio project using a demo application and sample data**, and that you can walk through how you would execute it for real.

## 1. 30-Second Pitch
"QualityCart is a manual testing portfolio project for an e-commerce site. I wrote a test plan, designed 50 test cases across registration, login, search, filters, cart, checkout, payment, order and UI/security, documented sample defects in a Jira-style format, and built an execution summary with charts."

## 2. What I Did
- Analysed typical e-commerce requirements and wrote the test plan.
- Designed positive, negative, boundary and UI test cases.
- Prepared a bug report template (ID, steps, expected/actual, severity, priority, status).
- Created an execution report and dashboard to show quality metrics.

## 3. Key Concepts
- **Severity vs Priority:** Severity = technical impact; Priority = urgency to fix. Example: typo on home page = low severity, high priority; crash in rarely used report = high severity, low priority.
- **Test case vs scenario:** Scenario = what to test; case = detailed steps, data, expected result.
- **Boundary value analysis:** Test at edges, e.g. quantity 0, 1, max, max+1.
- **Equivalence partitioning:** Group inputs into valid/invalid classes and test one of each.
- **Smoke vs sanity vs regression:** Smoke = build is stable enough; Sanity = quick check after a fix; Regression = old features still work.
- **Bug life cycle:** New > Assigned > In Progress > Fixed > Retest > Closed/Reopened.
- **STLC:** Requirement analysis, test planning, test design, environment setup, execution, closure.

## 4. Likely Interview Questions
1. **How did you decide your test cases?** Used requirement analysis, equivalence partitioning, boundary values and error guessing; covered positive and negative flows.
2. **Which modules are highest risk?** Checkout and payment, because they involve money and personal data; hence High priority cases there.
3. **Give a sample defect.** BUG006 (sample): expired card accepted - High severity because invalid payment passes validation.
4. **What would you do if a developer rejects your bug?** Re-check steps, attach evidence/video, confirm against the requirement, discuss calmly.
5. **How do you know when to stop testing?** Exit criteria met: planned cases executed, critical defects documented/fixed, summary approved.
6. **How would you improve this project?** Execute on a real demo site, add exploratory sessions, add traceability matrix, then automate regression with Selenium/Playwright.
7. **What does the dashboard show?** Status distribution, results by module, defects by severity/module (sample data).

## 5. Test Execution Numbers (SAMPLE)
50 total, 37 passed, 10 failed, 3 blocked; 78.7% pass rate of executed cases. These are illustrative numbers.

## 6. Learning Outcomes
Test documentation, defect reporting, test metrics, e-commerce domain understanding, and communication of quality status.
