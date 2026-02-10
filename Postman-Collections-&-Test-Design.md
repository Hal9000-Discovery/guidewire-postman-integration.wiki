# Postman Collections & Test Design

Postman is used for **API test design and organization**, not just request execution.

---

## Collection Structure

Collections are organized by intent and scope:


```text
PolicyCenter_API_Tests
├── 01_HealthChecks
├── 02_Policies
├── 03_Coverages
├── 04_NegativeScenarios
└── 99_AI_Assistants
```


---

## Environment Usage

Environment variables store:

- Base URLs
- Policy numbers
- Mock server endpoints
- Dynamic response payloads

This enables reuse across:
- Local runs
- Docker
- CI pipelines

---

## Assertion Strategy

Assertions are written using `pm.test()` and focus on:

- HTTP status codes
- Required fields
- Data types
- Schema validation
- Business rule consistency

Example:

```javascript
pm.test("Status code is 200", () => {
  pm.response.to.have.status(200);
});
