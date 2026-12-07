# API Testing — REST Assured and Postman

## Purpose
Demonstrate a structured approach to REST API validation, aligned with my experience using Postman, REST Assured and SQL validation.

## Example validation checklist

| Area | Example validation |
|---|---|
| HTTP behavior | Verify expected status code and response time threshold |
| Contract | Validate required fields, data types and response structure |
| Business rules | Check calculated values and allowed state transitions |
| Negative paths | Missing, invalid and unauthorized inputs |
| Data integrity | Verify relevant persisted data using approved SQL read queries |
| Integration | Check consistency across dependent services |

## Illustrative REST Assured snippet

```java
import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.*;

import org.junit.jupiter.api.Test;

class ExampleApiTest {
    @Test
    void healthEndpointReturnsSuccess() {
        String baseUrl = System.getenv().getOrDefault(
            "API_BASE_URL", "https://example.com"
        );

        given()
            .baseUri(baseUrl)
        .when()
            .get("/")
        .then()
            .statusCode(anyOf(is(200), is(301), is(302)));
    }
}
```

This is a connectivity illustration only; replace the endpoint and expected response with a documented test API contract. Do not treat the broad status assertion as a production acceptance test.

## Postman collection ideas
- Environment variables for base URL and tokens (never commit secrets).
- Positive and negative test scenarios.
- Response schema and business-rule assertions.
- Chained requests for workflows where appropriate.
