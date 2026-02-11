
---

# 📄 Page 3: **Usage Guide – Mock Servers Setup**

👉 This page answers: *“What do my tests run against?”*

```markdown
# Usage Guide – Mock Servers Setup

← Back to [[End-to-End Usage Guide]]

This page explains how mock servers are used to provide **stable, deterministic API behavior**.

---

## Purpose of Mock Servers

Mock servers are used to:
- Eliminate backend dependencies
- Simulate Guidewire PolicyCenter and BillingCenter behavior
- Test edge cases and error scenarios safely

---

## How Tests Interact with Mocks

```text
Postman Tests
     |
     v
Mock Server
(Controlled Responses)
```

Mocks behave as contracts, not placeholders.
***
**What is Mocked**
Typical mocked scenarios include:
- Policy lifecycle states
- Coverage combinations
- Validation errors
- Authorization failures

***
**Environment Configuration**
Postman environments point to mock URLs:

```
{{base_url}} = https://<mock-id>.mock.pstmn.io

```
This allows seamless switching between:
- Mock testing
- Future integration testing

***
**When to Udpate Mocks**
Update mocks when:
- API contracts change
- New negative scenarios are added
- Coverage logic evolves
← Next: [[Usage Guide – CI/CD with GitHub Actions]]


***
**Mock Server**

<img width="2300" height="759" alt="MockServer_PolicyCenter" src="https://github.com/user-attachments/assets/0864c411-ba61-41c6-ab58-1f2d9a9dc399" />



← Back to [[End-to-End Usage Guide]]
