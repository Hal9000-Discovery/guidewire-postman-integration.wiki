# AI-Assisted API Testing with Postman, Guidewire & Local LLMs

This Wiki documents a **mock-driven API automation framework** for **Guidewire PolicyCenter**, built using **Postman**, **Newman**, **Docker**, and **GitHub Actions**, and **augmented with local AI** via **LM Studio** and a locally hosted **LLaMA** model.

The core goal of this project is to demonstrate how **deterministic API testing** can be safely enhanced with **AI-assisted analysis**—without allowing AI to gate CI/CD pipelines or introduce non-deterministic behavior into automated test execution.

This repository reflects **real-world QA/SDET practices**, with a strong emphasis on:
- API correctness
- Contract validation
- Policy lifecycle awareness
- CI/CD readiness
- Responsible, local-first AI usage

---

## Key Principles

- ✅ Automated tests must remain **deterministic**
- ❌ AI must **not** decide pass/fail outcomes
- 🧠 AI is used to **assist human analysis**, not replace it
- 🔒 All AI analysis is performed **locally** (no cloud dependency)
- 🎭 Mock servers are preferred over live systems

---

## High-Level Architecture Overview

