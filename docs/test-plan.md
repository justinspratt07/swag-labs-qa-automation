# Test Plan for the Swag Labs Web Application

Software Quality Assurance - CS469 Unit 3 Individual Project  
Prepared by: Justin Spratt  
Role: Software Test Manager  
Date: May 21, 2026

Application Under Test: Sauce Labs Swag Labs / sample-app-web

## 1.0 Test Plan Identifier

Test Plan ID: TP-SWAGLABS-CS469-U3-IP-001  
Version: 1.0  
Status: Draft for academic submission  
Application Under Test: Swag Labs, the Sauce Labs sample web application.  
Test Manager: Justin Spratt  
Prepared Date: May 21, 2026

This document defines the scope, objectives, strategy, resources, schedule, risks, and approval expectations for testing a sample web application.

## 2.0 Introduction

This test plan is written from the perspective of a software test manager responsible for validating a web application before release. The selected sample application is Swag Labs, also known as the Sauce Labs sample-app-web project. For this assignment, the public Swag Labs demo is treated as the application under test, and the plan focuses on functional, integration, usability, compatibility, performance, accessibility, and basic security testing.

Swag Labs simulates a small e-commerce workflow. A user logs in, browses inventory, sorts products, reviews product details, adds items to the cart, enters checkout information, confirms the order, and completes the purchase flow. Because it is a sample application, the test plan assumes synthetic test data, no live payment processing, and no production customer information.

## 3.0 Test Objectives and Tasks

### 3.1 Test Objectives

- Verify that the major user workflows behave according to expected e-commerce functionality.
- Confirm that login, inventory browsing, cart management, checkout information entry, order overview, and order completion work correctly across supported browsers.
- Identify functional defects, usability problems, accessibility issues, security weaknesses, and performance concerns before release.
- Provide traceable test evidence through test cases, defect reports, execution results, and a test summary report.
- Support release readiness decisions by defining clear entry criteria, exit criteria, suspension criteria, and risk mitigation actions.

### 3.2 Test Tasks

- Review available application documentation, assumptions, and expected workflows.
- Define test cases for authentication, catalog browsing, cart behavior, checkout validation, order completion, navigation, and logout.
- Prepare the test environment, including browsers, test accounts, automation tools, defect tracking, and reporting templates.
- Execute manual functional tests for positive, negative, boundary, and usability scenarios.
- Execute automated smoke and regression tests for repeatable workflows such as login, add to cart, checkout, and logout.
- Perform compatibility testing across supported browsers and common screen sizes.
- Perform basic accessibility checks using WCAG 2.2 Level A/AA criteria.
- Perform basic web security checks using OWASP Web Security Testing Guide categories as guidance.
- Log defects with severity, priority, steps to reproduce, expected result, actual result, screenshots, and environment details.
- Retest resolved defects, run regression tests, and prepare a final test summary report.

## 4.0 Scope

### 4.1 In Scope

- Login and authentication behavior for valid and invalid users.
- Inventory display, sorting, product detail navigation, and product data consistency.
- Cart actions, including adding items, removing items, quantity display, and cart persistence during the active session.
- Checkout information validation.
- Checkout overview, order total display, cancel behavior, finish behavior, and order completion confirmation.
- Navigation, menu options, logout behavior, and browser back/forward behavior.
- Regression coverage for high-risk workflows after defect fixes or application changes.
- Compatibility checks for Chrome, Edge, and Firefox on Windows 11 and common desktop resolutions.
- Basic accessibility, usability, performance, and security checks appropriate for an academic sample web application.

### 4.2 Out of Scope

- Real payment gateway authorization, settlement, refunds, fraud screening, and tax calculation.
- Warehouse, shipping carrier, inventory procurement, and back-office fulfillment integrations.
- Native mobile app testing for iOS or Android.
- Large-scale production load testing.
- Full penetration testing, source code audit, and compliance certification.
- Production customer data testing.

### 4.3 Assumptions and Constraints

- The public demo or local build is available during scheduled test execution.
- The test team has permission to test the sample application for academic and non-destructive purposes.
- Testing will avoid real credentials, real payment data, and destructive scanning activities.
- The project schedule is limited to a short academic test cycle.
- Defects found in the public sample application may not be fixed by the student test team.

## 5.0 Test Strategy

The overall strategy uses a risk-based and workflow-based approach. The highest priority tests cover the paths most likely to affect a user directly: login, product browsing, cart behavior, checkout validation, order review, and order completion. Manual testing will be used where human judgment is important, such as usability, visual layout, exploratory testing, and accessibility observations. Automated testing will be used for stable regression scenarios so that common workflows can be repeated quickly after changes.

### 5.1 Entry Criteria

- The AUT is accessible through the public demo URL or a stable local build.
- Supported browsers and test workstations are available.
- Test cases, test data, defect report format, and execution log are ready.
- Known environment limitations are documented before execution begins.
- The test manager has reviewed the scope, schedule, and risk assumptions.

### 5.2 Exit Criteria

- All planned high-priority and medium-priority test cases have been executed at least once.
- All severity 1 and severity 2 defects are either closed, deferred with approval, or documented as accepted risks.
- Regression testing has been completed after fixes to critical workflows.
- The test summary report is complete.
- Approval signatures or electronic approvals have been recorded.

### 5.3 Suspension and Resumption Criteria

Testing will be suspended if the application is unavailable for more than four business hours, login is completely blocked for all users, the test environment becomes unstable, or a critical defect prevents execution of most in-scope workflows. Testing will resume after the blocker is corrected, the environment is restored, or the test manager approves a revised execution path.

### 5.4 Test Levels and Types

| Test Type | Approach | Primary Owner |
| --- | --- | --- |
| Unit Testing | Review or execute available component-level checks for form validation, cart state updates, and UI components. | Developers / QA support |
| System Testing | Validate complete end-to-end user workflows in the integrated web application. | QA Analyst |
| Integration Testing | Confirm that login state, inventory, cart, checkout, and confirmation screens pass data correctly between pages/components. | QA Analyst |
| Regression Testing | Repeat high-priority tests after code or configuration changes to ensure existing behavior has not broken. | QA Analyst / Automation Engineer |
| Performance Testing | Measure page responsiveness and complete checkout workflow under a small controlled load. | Performance Tester |
| Security Testing | Check basic authentication, session, input validation, error handling, and HTTPS-related risks using OWASP guidance. | Security Tester / QA Analyst |
| Accessibility Testing | Check keyboard navigation, labels, focus behavior, color contrast, and error feedback using WCAG 2.2 as a guide. | QA Analyst / Accessibility Reviewer |
| User Acceptance Testing | Validate that representative users can complete main workflows without confusing steps or blocking defects. | Business/User Representative |

### 5.5 Defect Management and Severity Levels

| Severity | Definition | Expected Action |
| --- | --- | --- |
| Severity 1 - Critical | Application unavailable, login impossible for all users, checkout completion impossible, or major data loss. | Immediate fix or approved suspension. |
| Severity 2 - High | Major workflow defect with no reasonable workaround, such as incorrect cart totals or failure to remove items. | Fix before release unless formally deferred. |
| Severity 3 - Medium | Functional issue with workaround, usability problem, or noncritical validation inconsistency. | Fix if time permits; document if deferred. |
| Severity 4 - Low | Minor visual defect, wording issue, or low-impact inconsistency. | Fix during normal maintenance or document as known issue. |

## 6.0 Features to Be Tested

The feature coverage matrix is maintained in `data/traceability-matrix.csv`.

## 7.0 Features Not to Be Tested

| ID | Excluded Feature/Area | Reason |
| --- | --- | --- |
| NFT-01 | Real payment processing | The sample application does not process real credit card payments. |
| NFT-02 | Production fulfillment integration | Shipping, warehouse, and order fulfillment are not part of the sample application. |
| NFT-03 | Native mobile app behavior | Testing is limited to browser-based desktop web behavior. |
| NFT-04 | Full penetration test | Only basic security checks are planned. |
| NFT-05 | Production-scale load test | The academic test environment does not support high-volume production load testing. |
| NFT-06 | Source code review | The plan focuses on black-box and limited automation testing. |

## 8.0 Environmental Requirements

| Category | Requirement | Purpose |
| --- | --- | --- |
| Workstation | Windows 11 computer with at least 8 GB RAM, stable internet connection, and screen resolution of 1366 x 768 or higher. | Windows 11 aligns with a common student/tester environment. |
| Browsers | Latest stable Chrome, Microsoft Edge, and Firefox. | Used for cross-browser compatibility checks. |
| Application Access | Public Swag Labs demo or local sample-app-web build. | Public demo supports black-box testing; local build supports controlled testing. |
| Automation | Selenium WebDriver or Playwright; optional browser developer tools. | Supports repeatable smoke and regression tests. |
| Defect Tracking | Jira, GitHub Issues, Azure DevOps, or structured spreadsheet. | Tracks defects, status, severity, and retest results. |
| Documentation | Test plan, test cases, defect reports, execution log, traceability matrix, and test summary report. | Supports controlled handoff and accountability. |
| Test Data | Synthetic usernames, passwords, products, cart selections, and checkout information. | Avoids production or personal data exposure. |
| Security/Accessibility Tools | Browser DevTools, Lighthouse or axe DevTools, OWASP ZAP passive scan only if permitted. | Supports non-destructive basic checks. |

### 8.1 Data Requirements

- No real customer, payment, or personally identifiable information will be used.
- Checkout test data will use fictional names and postal codes.
- Test accounts will be sample or public demo accounts only.
- Defect screenshots will avoid exposing credentials or sensitive session values.
- Any automation credentials will be stored outside source code where possible.

## 9.0 Resources, Roles, and Responsibilities

| Role | Responsibilities | Assigned To |
| --- | --- | --- |
| Software Test Manager | Owns the test plan, approves scope, coordinates execution, manages risks, leads defect triage, and prepares test summary. | Justin S. |
| QA Analyst | Writes and executes manual test cases, records results, logs defects, and performs retesting. | Assigned QA resource |
| Automation Engineer | Builds automated smoke/regression scripts for repeatable workflows and maintains automation reports. | Assigned automation resource |
| Developer | Investigates defects, fixes confirmed issues, supports unit testing, and assists with root-cause analysis. | Development resource |
| Security Tester | Performs non-destructive security checks aligned with OWASP categories and documents risks. | QA/Security support |
| Accessibility Reviewer | Reviews keyboard access, focus visibility, form labels, and color contrast against WCAG 2.2 guidance. | QA/Accessibility support |
| Business/User Representative | Participates in user acceptance testing and confirms whether major workflows meet user expectations. | Stakeholder representative |
| Configuration/Environment Owner | Prepares browsers, local build if used, test data, defect tracking, and tool access. | Technical support resource |

### 9.1 Communication and Reporting

- Daily status update during execution: tests planned, tests executed, blockers, defects opened, and defects closed.
- Defect triage meeting as needed for severity 1 and severity 2 defects.
- Final test summary report at the end of execution with metrics, unresolved risks, and release recommendation.
- All major scope changes require test manager approval and updated documentation.

## 10.0 Test Schedule

| Timeframe | Activity | Deliverable | Owner |
| --- | --- | --- | --- |
| Day 1 | Finalize test plan and scope | Approved draft test plan | Test Manager |
| Day 2 | Prepare environment and test data | Environment checklist and test data set | Configuration Owner / QA Analyst |
| Days 3-4 | Write detailed test cases and traceability matrix | Test case suite and traceability matrix | QA Analyst |
| Days 5-6 | Execute functional and integration tests | Execution log and initial defect reports | QA Analyst |
| Day 7 | Execute compatibility, accessibility, and usability checks | Compatibility/accessibility notes and defects | QA Analyst / Accessibility Reviewer |
| Day 8 | Execute basic security and performance checks | Security/performance findings | Security Tester / Performance Tester |
| Days 9-10 | Retest fixes and run regression tests | Retest evidence and regression results | QA Analyst / Automation Engineer |
| Day 11 | Prepare final metrics and risk review | Metrics dashboard and open risk list | Test Manager |
| Day 12 | Finalize test summary and approvals | Test summary report and approval table | Test Manager / Stakeholders |

### 10.1 Test Deliverables

- Approved test plan
- Detailed test case document
- Requirement traceability matrix
- Test execution log
- Defect reports
- Automation scripts and results, if automation is used
- Accessibility/security/performance findings
- Final test summary report and release recommendation

## 11.0 Risks and Mitigation

| Risk ID | Risk | Impact | Mitigation |
| --- | --- | --- | --- |
| R-01 | Public demo unavailable or unstable | High | Use local sample-app-web build when feasible; document downtime and adjust schedule. |
| R-02 | Limited time for full coverage | High | Prioritize risk-based testing of login, cart, checkout, and order completion first. |
| R-03 | Browser differences cause inconsistent results | Medium | Record browser/version with every result and retest critical defects across at least two browsers. |
| R-04 | Automation setup consumes too much time | Medium | Limit automation to smoke/regression paths; continue manual execution for remaining tests. |
| R-05 | Defects cannot be fixed by student team | Medium | Document issues as known defects or accepted risks with clear reproduction steps and evidence. |
| R-06 | Security testing accidentally becomes intrusive | High | Use only non-destructive checks and avoid aggressive scans against public systems. |
| R-07 | Accessibility findings are subjective or inconsistent | Medium | Use WCAG 2.2 principles and tool-assisted checks, then document exact evidence. |
| R-08 | Test data or screenshots expose sensitive values | Low | Use synthetic data only and redact credentials from screenshots or reports. |
| R-09 | Performance results vary by network conditions | Medium | Run tests from a stable network and report environment conditions with results. |

### 11.1 Quality Metrics

| Metric | Calculation | Use |
| --- | --- | --- |
| Test case execution rate | Executed test cases / planned test cases | Shows execution progress. |
| Pass rate | Passed test cases / executed test cases | Indicates apparent functional readiness. |
| Defect density by feature | Defects grouped by feature area | Identifies risky modules such as login or checkout. |
| Open defect severity count | Open defects by severity level | Supports release readiness decision. |
| Retest pass rate | Passed retests / total retests | Shows whether fixes are successful. |
| Automation smoke result | Pass/fail result for automated core workflow | Provides quick regression feedback. |

## 12.0 Approvals

| Name | Role/Title | Signature | Date |
| --- | --- | --- | --- |
| Justin Spratt | Software Test Manager |  | 05/21/2026 |
|  | Development Representative |  |  |
|  | Business/User Representative |  |  |
|  | Course/Instructor Approval |  |  |

## References

- Hamilton, T. (2024, July 8). Test plan vs test strategy - Difference between them. Guru99. https://www.guru99.com/test-plan-v-s-test-strategy.html
- Hamilton, T. (2026, April 30). Test plan template example. Guru99. https://www.guru99.com/test-plan-for-project.html
- Open Worldwide Application Security Project. (n.d.). Web application security testing. OWASP Web Security Testing Guide. https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/
- Sauce Labs. (2024, April 5). Web app testing. Sauce Labs Docs. https://docs.saucelabs.com/web-apps/
- Sauce Labs. (2025, June 13). Selenium on Sauce Labs. Sauce Labs Docs. https://docs.saucelabs.com/web-apps/automated-testing/selenium/
- Sauce Labs. (n.d.). saucelabs/sample-app-web. GitHub. https://github.com/saucelabs/sample-app-web
- Software Testing Help. (2007, July). Test plan template [PDF]. https://www.softwaretestinghelp.com/wp-content/qa/uploads/2007/07/sample-test-plan-template.pdf
- Software Testing Help. (2022, May 5). Sample test plan document (test plan example with details of each field). https://www.softwaretestinghelp.com/test-plan-sample-softwaretesting-and-quality-assurance-templates/
- World Wide Web Consortium. (2024, December 12). Web Content Accessibility Guidelines (WCAG) 2.2. W3C Recommendation. https://www.w3.org/TR/WCAG22/

