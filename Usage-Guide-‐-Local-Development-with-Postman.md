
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
***
**Add Assertions**
Assertions validate behavior, not just responses.

Example:
```
pm.test("Status code is 200", () => {
  pm.response.to.have.status(200);
});

pm.test("Policy number is present", () => {
  const json = pm.response.json();
  pm.expect(json.policyNumber).to.exist;
});
```
***
**Use Environments**
Always use environment variables instead of hard-coded values:
```
{{base_url}}
{{policy_number}}
```
This enables resuse across:
- Mock servers
- Local runs
- CI execution

***
**Exit Criteria**
Move to the next step only when:
- Requests pass consistently
- Assertions behave as expected
- No manual tweaks are required between runs

← Next: [[Usage Guide – Mock Servers Setup]]



***
**Postman Collections and Test Execution**
<img width="2400" height="869" alt="Postman Collection and test" src="https://github.com/user-attachments/assets/4296173f-5dfe-49e8-acc7-759d6676baaa" />


**Postman Assertions**
<img width="1106" height="687" alt="Postman Assertions Example" src="https://github.com/user-attachments/assets/967811ba-e535-4552-8902-86d163c03a8a" />


**Postman Results**

<img width="1503" height="668" alt="Postman Results" src="https://github.com/user-attachments/assets/c1645656-855d-40c6-9928-5fc0f4cafa50" />


← Back to [[End-to-End Usage Guide]]
