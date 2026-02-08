# Dockerized Test Execution

Docker is used to ensure **consistent execution environments** across local and CI runs.

---

## Why Docker

- Eliminates "works on my machine" issues
- Matches CI runtime
- Easy onboarding for new contributors

---

## Docker Execution Flow

Docker Container
├── Newman
├── Postman Collection
├── Environment JSON
└── Test Execution


Docker is used for **execution**, not development.

