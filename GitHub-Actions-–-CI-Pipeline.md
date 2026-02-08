# GitHub Actions – CI Pipeline

GitHub Actions is used to automate API test execution.

---

## CI Goals

- Automated regression testing
- Consistent execution
- Artifact generation
- No AI gating

---

## CI Workflow Overview

Steps include:

1. Checkout repository
2. Install Newman
3. Execute Postman collections
4. Export test results
5. Upload artifacts

AI is intentionally excluded from pass/fail logic.
