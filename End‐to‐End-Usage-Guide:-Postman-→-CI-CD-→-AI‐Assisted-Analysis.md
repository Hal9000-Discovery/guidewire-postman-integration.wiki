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
