# Guidewire PolicyCenter Architecture & Testing Strategy

Guidewire PolicyCenter is a **state-driven insurance platform**.  
API behavior is tightly coupled to the **policy lifecycle**, which makes naive REST testing insufficient.

This page describes how PolicyCenter APIs are approached from a QA perspective.

---

## Policy Lifecycle Context

Typical lifecycle states include:

- Quoted
- Bound
- Issued
- Active
- Cancelled
- Expired

API responses, allowed operations, and downstream integrations depend on the current lifecycle state.

---

## Testing Strategy Overview

The testing strategy focuses on:

| Area | Purpose |
|----|----|
| Functional API Tests | Validate happy-path behavior |
| Negative Tests | Validate error handling |
| Contract Tests | Validate schema and required fields |
| Lifecycle Tests | Validate state-specific behavior |
| Integration Awareness | Ensure compatibility with downstream systems |

---

## Why Mocks Are Essential

- Deterministic test execution
- No dependency on PolicyCenter availability
- Safe testing of edge cases
- CI-friendly execution

Mocks are treated as **authoritative contracts** for API behavior.
