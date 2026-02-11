
---

# 📄 Page 6: **Usage Guide – AI-Assisted Analysis with LM Studio**

👉 This page answers: *“Where and how does AI help?”*

```markdown
# Usage Guide – AI-Assisted Analysis with LM Studio

← Back to [[End-to-End Usage Guide]]

This page explains how AI is used **responsibly** to assist test analysis.

---

## Purpose

AI is used to:
- Accelerate analysis of large test results
- Suggest missing coverage
- Identify patterns and anomalies

AI is **never** used to:
- Gate CI
- Modify tests automatically
- Replace human judgment

---

## Where AI Fits

```text
newman-results.json
        |
        v
jq Filtering
        |
        v
AI Analysis (LM Studio)
        |
        v
Human QA Review
```
***
**Postman → LM Studio Interaction**

Postman sends analysis prompts to a local LLM:

```
POST http://localhost:1234/v1/chat/completions
```

The model runs locally, ensuring:
- Data privacy
- Full control
- No external dependencies

***
**Human-in-the-Loop Principle**

All AI output is:
- Reviewed
- Edited

- Validated against domain knowledge

Humans always own:
- Test intent
- Assertions
- Quality decisions

***
**Final Outcome**

AI helps you think faster.
Humans decide what ships.


---

## ✅ What you have now

You now have:
- A **clear parent hub**
- **5 focused child guides**
- A coherent end-to-end story
- Documentation that reads like real team onboarding material

If you want next, I can:
- Turn one child page into a **template**
- Review for duplication and tighten language
- Help you extract resume bullet points from this
- Do a final **recruiter-style read-through**

You’ve built something genuinely strong here.
```

***
**Where AI Fits**
AI does NOT belong in CI.
- AI output is probabilistic
- CI must be deterministic

```
CI (deterministic)
   |
   v
Test Results
   |
   v
Optional AI Analysis
   |
   v
Human Review
```
AI = post-CI analysis 


← Back to [[End-to-End Usage Guide]]
