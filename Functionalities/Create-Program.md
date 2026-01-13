Feature: Create Program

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

* The admin executes a Slack command:

```
/create-program
```

* The bot prompts for the required program information.
* The backend validates: whether an active program already exists for the channel.
* The program is persisted in the backend.
* The bot confirms the program creation in the Slack channel.

---

### Business Rules

- Only **one active program per Slack channel** is allowed.
- The cycle type in the MVP is **monthly**.
- Future versions may support:
- Weekly cycles
- Fixed-date cycles
- Different challenge types (e.g., fitness, reading, learning)

---

### Related Use Cases

- Admin can create new programs.
- Admin can view program details.
- Users can list active programs.

---

### Related Endpoints

* `POST /programs` - create a new program
* `GET /list-programs`: list active programs