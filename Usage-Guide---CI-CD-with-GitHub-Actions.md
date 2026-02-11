
---

# 📄 Page 4: **Usage Guide – CI/CD with GitHub Actions**

👉 This page answers: *“How do tests run automatically?”*

```markdown
# Usage Guide – CI/CD with GitHub Actions

← Back to [[End-to-End Usage Guide]]

This page explains how API tests are executed automatically using GitHub Actions.

---

## Purpose

CI/CD ensures:
- Consistent execution
- Early failure detection
- Repeatable regression testing

---

## Triggering the Pipeline

The pipeline runs when:
- A Pull Request is merged into `main`
- (Optionally) on a schedule

```text
Git Push / Merge
       |
       v
GitHub Actions
```

***
**Role of Pull Requests**
All changes should go through:
- Feature branch
- Pull Request
- Review and approval

This applies to:
- Tests
- Mocks
- Documentation

***
**CI Responsibilities**
CI:
- Executes tests
- Collects results
- Reports failures

CI does not:
- Interpret test intent
- Make quality decisions
- Use AI

← Next: [[Usage Guide – Newman Execution & Reports]]















← Back to [[End-to-End Usage Guide]]
