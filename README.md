# Swag Labs QA Test Repository

This repository turns the CS469 Unit 3 Swag Labs test plan into a working QA project. It includes the formal test plan, structured test artifacts, Playwright end-to-end smoke tests, and a GitHub Actions workflow.

## Application Under Test

- Application: Swag Labs / Sauce Demo
- Default URL: `https://www.saucedemo.com`
- Test user: `standard_user`
- Test password: `secret_sauce`

The base URL can be changed with the `BASE_URL` environment variable.

## Repository Contents

- `docs/test-plan.md` - formatted test plan from the submitted Word document.
- `data/test-cases.csv` - high-level manual test cases.
- `data/traceability-matrix.csv` - feature-to-test coverage map.
- `tests/e2e/swag-labs.spec.ts` - automated Playwright smoke/regression tests.
- `playwright.config.ts` - Playwright browser and reporting configuration.
- `.github/workflows/playwright.yml` - CI workflow for GitHub Actions.

## Quick Start

```bash
npm install
npx playwright install
npm test
```

To run tests against a local or alternate Swag Labs URL:

```bash
$env:BASE_URL = "http://localhost:3000"
npm test
```

## Test Strategy

The automation focuses on high-risk user workflows:

- Valid and invalid login
- Inventory sorting
- Cart add and remove behavior
- Required checkout field validation
- Complete checkout
- Logout and protected-page behavior

Manual testing artifacts in `data/` cover usability, accessibility, compatibility, basic security, and performance checks that should be evaluated with human review and supporting tools.

## GitHub Actions

The included workflow installs dependencies, installs Playwright browsers, runs the test suite, and uploads the HTML report when tests fail or complete.


## Ownership and verified coverage

This is a QA project for Sauce Labs’ public demo application; Justin Spratt did not build the Swag Labs storefront. The work demonstrated here is the test strategy, cases, traceability, and automation.

Seven automated tests cover eight case IDs (TC-004 and TC-005 share one test). Checkout verifies first name, last name, and postal code errors; logout verifies protected inventory access is rejected. The latest local portfolio run used Chromium. Firefox and WebKit are configured, but their execution must be verified separately before claiming cross-browser results. Manual accessibility, security, compatibility, and performance cases are planned coverage, not completed audits.
