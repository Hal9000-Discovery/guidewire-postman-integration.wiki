
---

# 📄 Page 5: **Usage Guide – Newman Execution & Reports**

👉 This page answers: *“How are tests actually run and reported?”*

```markdown
# Usage Guide – Newman Execution & Reports

← Back to [[End-to-End Usage Guide]]

This page explains how Newman runs Postman collections and produces test results.

---

## What Newman Does

Newman:
- Runs Postman collections non-interactively
- Produces machine-readable output
- Integrates with CI pipelines

---

## Newman Command Example

```bash
newman run PolicyCenter_API_Tests.postman_collection.json \
  --environment PolicyCenter-Test.postman_environment.json \
  --reporters cli,json \
  --reporter-json-export newman-results.json
---


***
** Output Types
- CLI output → quick human feedback
- JSON output → analysis and tooling

```
Newman Execution
     |
     v
newman-results.json
```
***
**Why JSON Matters**

The JSON file becomes:
- The source of truth
- Input for jq
- Input for AI-assisted analysis

***
** Run Postman Tests with Newman
# Purpose
Newman executes Postman collections non-interactively.

**Newman Command (Local or CI)**

```
newman run policycenter-tests/PolicyCenter_API_Tests.postman_collection.json \
  --environment policycenter-tests/PolicyCenter-Test.postman_environment.json \
  --reporters cli,json \
  --reporter-json-export newman-results.json
```

**When to Use Newman**
- CI pipelines
- Regression testing
- Repeatable, scriptable runs

***
**GitHub Actions YAML (Relevant Snippets)
# Purpose




← Next: [[Usage Guide – AI-Assisted Analysis with LM Studio]]
← Back to [[End-to-End Usage Guide]]
