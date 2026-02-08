# AI-Assisted API Testing with Postman, Guidewire & Local LLMs

This Wiki documents a **mock-driven API automation framework** for **Guidewire PolicyCenter**, built using **Postman**, **Newman**, **Docker**, and **GitHub Actions**, and enhanced with **local AI-assisted analysis** using **LM Studio** and a locally hosted **LLaMA** model.

The purpose of this project is to demonstrate how **enterprise-grade API testing** can be:
- Deterministic
- CI/CD-ready
- Mock-first
- Safely augmented with AI  
without allowing AI to control or gate test outcomes.

This Wiki is written as **working documentation**, not theory.

---

## Why This Exists

Guidewire systems (PolicyCenter, BillingCenter, ClaimCenter) are:
- Lifecycle-driven
- State-dependent
- Integration-heavy

This makes naïve REST testing insufficient.

This project shows how to:
- Design meaningful API tests
- Use mock servers to control state
- Execute tests locally and in CI
- Analyze results efficiently
- Use **local AI** to improve test coverage and insight

---

## Key Principles

- ✅ Tests must remain **deterministic**
- ❌ AI must **not decide pass/fail**
- 🧠 AI is used to **assist human analysis**
- 🔒 All AI runs **locally**
- 🎭 Mock servers are treated as **contracts**

---

## High-Level Architecture
Developer
│
▼
Postman (API Test Design)
│
▼
Mock Servers
(PolicyCenter / BillingCenter)
│
▼
Newman (CLI / Docker / CI)
│
▼
newman-results.json
│
▼
jq (Filter & Extract Signals)
│
▼
LM Studio (Local LLaMA Model)
│
▼
Human Review
(Test Improvements & Coverage)


Postman
(API Tests)
   |
   v
Mock Servers
(PolicyCenter)
   |
   v
Newman
(Local / Docker / CI)
   |
   v
Test Results (JSON)
   |
   v
jq (Filtering)
   |
   v
LM Studio
(Local LLaMA)
   |
   v
Human QA Decisions




**Important:**  
AI is intentionally **outside** the CI pass/fail path.

---

## What This Wiki Covers

This Wiki is organized to guide you from **architecture → execution → automation → analysis → AI augmentation**.

### Architecture & Strategy
- [[Guidewire PolicyCenter Architecture & Testing Strategy]]

### API Testing Foundations
- [[Postman Collections & Test Design]]
- [[Mock Servers for PolicyCenter & BillingCenter]]

### Automation & CI/CD
- [[Dockerized Test Execution]]
- [[GitHub Actions – CI Pipeline]]
- [[Test Results & Reporting]]

### Analysis & Tooling
- [[JSON Analysis with jq]]

### AI-Assisted QA
- [[Local AI with LM Studio]]
- [[Postman to LM Studio Integration]]
- [[AI-Assisted Test Analysis Workflow]]

### Reference
- [[Repository Structure & Conventions]]
- [[Best Practices & Lessons Learned]]
- [[Future Enhancements]]

---

## Intended Audience

This Wiki is useful for:
- QA Engineers
- SDETs
- Automation Engineers
- Guidewire testers
- Technical leads evaluating AI in QA
- Hiring managers reviewing real-world QA portfolios

---

## How to Use This Wiki

1. Start with **architecture and testing strategy**
2. Review **Postman and mock design**
3. Follow **Newman execution locally and in CI**
4. Learn how results are **analyzed with jq**
5. Explore how **local AI assists test analysis**
6. Apply the patterns to your own projects

---

## Final Note

This is not a demo.

Everything documented here:
- Runs locally
- Runs in CI
- Produces artifacts
- Can be inspected and reviewed

AI is treated as a **tool**, not a decision-maker.

➡️ **Start here:**  
[[Guidewire PolicyCenter Architecture & Testing Strategy]]



