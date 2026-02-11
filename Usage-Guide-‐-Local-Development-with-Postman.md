
---

# 📄 Page 2: **Usage Guide – Local Development with Postman**

👉 This page answers: *“What do I do first, locally?”*

```markdown
# Usage Guide – Local Development with Postman

← Back to [[End-to-End Usage Guide]]

This page explains how to **design, execute, and validate API tests locally** using Postman before introducing CI/CD or AI.

---

## Purpose

Local development is where:
- API requests are created
- Assertions are written
- Test logic is validated

Nothing should enter CI until it works here.

---

## Create or Update a Postman Collection

Organize requests by functionality and risk.

Example structure:

```text
PolicyCenter_API_Tests
├── 01_HealthChecks
├── 02_Policies
├── 03_Coverages
├── 04_NegativeScenarios
└── 99_AI_Assistants
```


← Back to [[End-to-End Usage Guide]]
