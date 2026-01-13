
## Feature: Create Program

### Purpose
Allow an **administrator** to create a new **Program (Challenge)** and associate it with a **specific Slack channel**, where participants will interact and register activities.

---

### Functional Description

- A **Program** represents an active challenge (e.g., *Jaya in Motion – January*).
- Each **Slack channel can have only one active program**.
- A program defines:
  - Name
  - Description
  - Slack channel
  - Cycle type (MVP: monthly)
  - Reward rules (e.g., 12 activities per cycle)

---

### Actors
- **Jaya Admin** (or a user with administrative permissions)

---

### Main Flow (MVP)

1. The admin executes a Slack command: