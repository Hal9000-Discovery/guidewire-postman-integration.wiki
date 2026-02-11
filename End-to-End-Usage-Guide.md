# End-to-End Usage Guide: Postman → CI/CD → AI-Assisted Analysis

This guide explains the **complete workflow** supported by this repository — from designing API tests in Postman, through CI/CD execution, to AI-assisted analysis of test results.

The goal is to demonstrate a **realistic, production-style QA workflow** that balances:
- Deterministic automation
- CI/CD best practices
- Responsible use of AI as a decision-support tool

---

## What This Guide Covers

At a high level, the workflow consists of:

```text
Postman
(API Test Design)
   |
   v
Mock Servers
(PolicyCenter / BillingCenter)
   |
   v
Git Commit & Pull Request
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
AI-Assisted Analysis
(LM Studio)
   |
   v
Human QA Decisions
```

Each phase is explained in detail in the pages below.

***
**Detailed Guides**

Use these pages for step-by-step instructions:

- [[Usage Guide – Local Development with Postman]]
- [[Usage Guide – Mock Servers Setup]]
- [[Usage Guide – CI/CD with GitHub Actions]]
- [[Usage Guide – Newman Execution & Reports]]
- [[Usage Guide – AI-Assisted Analysis with LM Studio]]

***
**Key Principles**

- API tests are designed and validated locally before automation
- Mock servers provide deterministic, contract-based responses
- CI/CD executes tests consistently using Newman
- AI is used only for analysis and insight, never for gating
- Final quality decisions always remain human-owned

***
Intended Audience

This guide is intended for:
- QA Engineers
- SDETs
- Guidewire testers
- Teams learning API-first and AI-assisted testing workflows
← Continue with [[Usage Guide – Local Development with Postman]]