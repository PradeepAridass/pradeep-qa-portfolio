# QA Artifacts — Sample Deliverables

These examples demonstrate test planning and documentation practices. Adapt them to the product's actual requirements and risks.

## 1. Sample test strategy

**Objective:** Validate a web commerce release across critical customer journeys and supporting services.

**Scope**
- Authentication and session handling
- Product catalogue and availability
- Cart and checkout
- Payment and confirmation
- API integration and persisted data
- Cross-browser and responsive behavior

**Test types**
- Functional and exploratory testing
- Smoke and risk-based regression
- API and integration testing
- Database validation
- Compatibility testing
- Performance checks for identified critical paths

**Entry criteria**
- Testable build deployed to the agreed environment
- Requirements and acceptance criteria reviewed
- Test data and dependencies available

**Exit criteria**
- Critical and high-severity defects resolved or formally accepted
- Critical regression scenarios pass
- Test evidence and known risks documented
- Release stakeholders receive a clear quality summary

## 2. Risk-based coverage matrix

| Risk | Impact | Example coverage |
|---|---|---|
| Checkout failure | High | End-to-end purchase, API and payment-state checks |
| Incorrect price | High | UI/API comparison and database validation |
| Inventory mismatch | High | Availability, concurrent updates and boundary cases |
| Session expiry | Medium | Timeout, re-authentication and cart persistence |
| Responsive layout issue | Medium | Supported viewport and browser coverage |

## 3. Sample test cases

| ID | Scenario | Expected result |
|---|---|---|
| WEB-001 | Add an available item to cart | Correct item and quantity appear in cart |
| WEB-002 | Submit checkout with required data missing | Field-level validation is displayed |
| WEB-003 | Attempt checkout with unavailable inventory | User receives a clear availability message |
| API-001 | Retrieve a valid product | Contract and business fields match expectations |
| API-002 | Submit an invalid request | Appropriate client error and useful response are returned |
| DB-001 | Verify order after successful checkout | Persisted order values match the confirmed transaction |

## 4. Defect report template

- **Title:**
- **Environment / build:**
- **Preconditions:**
- **Steps to reproduce:**
- **Expected result:**
- **Actual result:**
- **Severity / priority:**
- **Evidence:** Attach only non-sensitive, approved evidence.
- **Frequency:**
