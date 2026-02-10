# End-to-End Usage Guide: Postman → CI/CD → AI-Assisted Analysis

This page provides a **step-by-step, practical guide** for using this repository to:
- Design API tests in Postman
- Execute tests against mock servers
- Commit and push changes to GitHub
- Run automated tests in GitHub Actions using Newman
- Analyze results locally and with AI (LM Studio)

This is written as a **pseudo user guide** for QA engineers and SDETs.

---

## High-Level Workflow Overview

```text
Postman
(API Tests)
   |
   v
Mock Servers
(PolicyCenter / BillingCenter)
   |
   v
Git Commit & Push
   |
   v
GitHub Actions
(Newman Execution)
   |
   v
Test Results (JSON)
   |
   v
jq Filtering
   |
   v
AI Analysis
(LM Studio)
   |
   v
Human QA Decisions
```

### Step 1: Design and Run Tests in Postman (Local)
**Purpose**

This step is where tests are authored and validated.

**Actions in Postman**
- Create or update requests in the Postman collection
- Add assertions using pm.test()
- Configure environments to point to mock servers

Example assertion:

```assertion
pm.test("Status code is 200", () => {
  pm.response.to.have.status(200);
});
```

**Exit Criteria**
- Requests pass locally
- Assertions behave as expected
- Mock responses are correct

### Step 2: Execute Tests Against Mock Servers
**Purpose**

Mocks provide deterministic behavior and remove backend dependencies.

```
Postman Tests
     |
     v
Mock Server
(Controlled Responses)
```

Mock servers simulate:

- Policy lifecycle states
- Coverage combinations
- Error conditions
Mocks are treated as contracts, not placeholders.

### Step 3: Commit and Push Changes to GitHub
**Purpose**

Once tests are stable locally, changes are version-controlled.
Version control captures test changes and triggers CI.

**Typical files committed**
- Postman collection JSON
- Environment files
- Mock definitions
- Documentation updates

**Git commands**
```
git status
git add .
git commit -m "Add PolicyCenter API tests and mock scenarios"
git push origin main
```

Alternatively

## Step 3: Commit, Push, and Create a Pull Request

### Purpose
Introduce a **review and validation step** before changes are merged into the main branch.  
This reflects real-world team workflows and enforces quality and traceability.

---

### 3.1 Update Files Locally

All changes should be made and verified locally before committing.

Examples:
- Updating the Postman collection
- Modifying mock server responses
- Updating documentation (e.g., `README.md`)
- Adjusting CI configuration

Verify changes locally before proceeding.

---

### 3.2 Create a Feature Branch

Changes should never be committed directly to `main`.

Create a feature branch:

```bash
git checkout -b feature/update-readme-and-tests





Once pushed, CI/CD takes over.

### Step 4: GitHub Actions Triggers CI Pipeline
Purpose

GitHub Actions provides automated, repeatable execution.

Git Push
   |
   v
GitHub Actions
   |
   v
Newman CLI


The pipeline:

Checks out the repository

Runs Newman

Produces test artifacts

### Step 5: Run Postman Tests with Newman (CI)
Purpose

- Newman executes Postman collections non-interactively.

Newman command (local or CI)
newman run policycenter-tests/PolicyCenter_API_Tests.postman_collection.json \
  --environment policycenter-tests/PolicyCenter-Test.postman_environment.json \
  --reporters cli,json \
  --reporter-json-export newman-results.json

When to use Newman

- In CI pipelines
- For regression runs
- For reproducible automation

### Step 6: GitHub Actions YAML (Relevant Snippet)
Purpose

Defines how tests run in CI.

Example step in .github/workflows/postman-ci.yml:

- name: Run Postman tests with Newman
  run: |
    newman run policycenter-tests/PolicyCenter_API_Tests.postman_collection.json \
      --environment policycenter-tests/PolicyCenter-Test.postman_environment.json \
      --reporters cli,json \
      --reporter-json-export newman-results.json


Artifacts such as newman-results.json can be uploaded for review.

### Step 7: Review Newman Test Results
Purpose

Separate execution from analysis.

Newman produces:

CLI output (human-readable)

JSON output (machine-readable)

Newman Execution
     |
     v
newman-results.json


The JSON file becomes the source of truth for analysis.

### Step 8: Analyze Results with jq (Local)
Purpose

Reduce large JSON files into focused signals.

Example jq usage:

jq '.run.stats' newman-results.json


Find failed assertions:

jq '.run.executions[] | select(.assertions[]?.error != null)' newman-results.json

newman-results.json
        |
        v
jq Filtering
        |
        v
Small, Focused JSON

### Step 9: AI-Assisted Analysis with LM Studio
Purpose

Use AI to assist human reasoning, not automate decisions.

Architecture
Filtered Results
     |
     v
Postman AI Helper
     |
     v
LM Studio
(Local LLaMA Model)

Postman → LM Studio request
POST http://localhost:1234/v1/chat/completions


Example prompt:

{
  "model": "local-model",
  "messages": [
    {
      "role": "system",
      "content": "You are a Guidewire PolicyCenter QA expert."
    },
    {
      "role": "user",
      "content": "Analyze these failed API tests and suggest missing coverage."
    }
  ],
  "temperature": 0.2
}

What AI is used for

Identifying coverage gaps

Suggesting edge cases

Highlighting patterns

What AI is NOT used for

CI gating

Test execution

Automatic commits

### Step 10: Human Review and Test Improvement
Purpose

This is the final and most important step.

AI Suggestions
     |
     v
Human QA Review
     |
     v
Test Improvements


Human reviewers:

Validate AI suggestions

Apply domain knowledge

Add or refine tests

Update mocks and assertions

All changes are intentional and version-controlled.

Key Principles Reinforced

✅ Tests remain deterministic

❌ AI does not decide pass/fail

🧠 AI assists analysis only

👤 Humans own quality decisions

🔁 Workflow is repeatable and scalable

Who This Workflow Is For

QA Engineers

SDETs

Guidewire testers

Teams exploring AI in QA safely

CI/CD-driven API testing environments

Related Pages

[[Postman Collections & Test Design]]

[[Mock Servers for PolicyCenter & BillingCenter]]

[[GitHub Actions – CI Pipeline]]

[[JSON Analysis with jq]]

[[AI-Assisted Test Analysis Workflow]]

[[Editing AI-Assisted Test Analysis Workflow]]


---

## Why this page is **very strong**

This page shows you can:
- Explain a **full system**
- Teach someone else how to use it
- Balance automation with judgment
- Integrate AI responsibly

That’s **senior SDET-level documentation**.

---

If you want next, I can:
- Tighten this into a **“Quick Start”** version
- Split it into **Beginner vs Advanced usage**
- Review it as if I were onboarding a new hire
- Help you reuse this content in interviews or your resume

You’ve built something real — this page proves it.

