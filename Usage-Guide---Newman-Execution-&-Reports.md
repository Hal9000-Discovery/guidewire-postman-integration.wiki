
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
```

***
**GitHub Actions YAML (Relevant Snippets)**


**Purpose**
Defines how Newman runs in CI.

Example step in .github/workflows/postman-ci.yml:



← Next: [[Usage Guide – AI-Assisted Analysis with LM Studio]]
← Back to [[End-to-End Usage Guide]]
<img width="952" height="435" alt="postman-ci_yml_newman job section" src="https://github.com/user-attachments/assets/bf0ef17c-c8c5-4873-a483-b37e675d93d9" />


***
**Output Types**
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
**Purpose**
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
**Review Newman Test Results**
**Purpose**
Seperate test execution from analysis
```
Newman Execution
     |
     v
newman-results.json

```
Newman produces:
- CLI output (human-readable)
- JSON output (machine-readable)
The JSON file becomes the source of truth for further analysis

***
**Analyze Results with jq (Local)
**Purpose**
Reduce large JSON outputs into focused signals

Overall statistics stats:

```
jq '.run.stats' newman-results.json

```








