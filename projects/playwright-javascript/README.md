# Playwright + JavaScript — UI Automation Sample

## Purpose
Demonstrate a maintainable browser automation approach using Playwright with JavaScript, aligned with the hands-on technology listed in my resume.

## Suggested structure

```text
playwright-javascript/
├── tests/
│   └── sample.spec.js
├── pages/
│   └── login.page.js
├── playwright.config.js
└── README.md
```

## Design approach
- Keep selectors and page actions inside page objects.
- Keep test intent and business assertions in test specifications.
- Prefer role, label and test-id locators over brittle XPath selectors.
- Use isolated test data and independent tests.
- Capture traces, screenshots and videos on failure where appropriate.
- Run smoke and regression suites separately in CI.

## Example test
See `sample.spec.js`. It uses placeholder selectors and a configurable base URL. Adapt it to a permitted demo application before execution.

## Run
Install Playwright in a local project with `npm init playwright@latest`, then place/adapt the example in its generated structure. Configure the application URL and selectors before running.

**Portfolio note:** This is a demonstration example, not a client application test suite.
