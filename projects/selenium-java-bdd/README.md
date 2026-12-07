# Selenium + Java + Cucumber — BDD Framework Design

## Purpose
Show how I organize UI automation around readable Gherkin scenarios, reusable step definitions and Page Object Model.

## Suggested layers

```text
src/test/
├── java/
│   ├── runners/
│   ├── stepdefinitions/
│   ├── pages/
│   ├── hooks/
│   └── driver/
└── resources/
    └── features/
```

## Example feature

```gherkin
Feature: Shopping cart

  Scenario: Add an available item to the cart
    Given the shopper is viewing an available product
    When the shopper adds the product to the cart
    Then the cart should show the selected product
```

## Framework principles
- Centralize WebDriver lifecycle and browser configuration.
- Use explicit waits for state-based synchronization.
- Keep step definitions thin and delegate UI behavior to page objects.
- Avoid duplicated locators and hard-coded test data.
- Attach screenshots and useful diagnostics on failure.
- Separate environment configuration from test logic.

## Quality considerations
Include positive, negative, boundary, accessibility and cross-browser checks based on product risk.

**Portfolio note:** The feature and architecture are illustrative. They are not copied from an employer's repository.
