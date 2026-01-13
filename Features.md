# Features


## 1. Feature: Create Program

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

The admin executes a Slack command:

```
/create-program
```

2. The bot prompts for the required program information.
3. The backend validates:
- Whether an active program already exists for the channel.
4. The program is persisted in the backend.
5. The bot confirms the program creation in the Slack channel.

---

### Business Rules

- ❗ Only **one active program per Slack channel** is allowed.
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

- `POST /programs`  
→ Create a new program
- `GET /list-programs`  
→ List active programs

---

## 2. Feature: Register Activities

### Purpose
Allow **participants** to register activities associated with an **active program**, directly from the program’s Slack channel.

---

### Functional Description

- Each activity registration generates an **Event**.
- Events are linked to:
- The user
- The program
- The active cycle
- Activities can only be registered **within the program’s Slack channel**.

---

### Actors
- **Program Participant**

---

### Main Flow (MVP)

The user mentions the bot in the program channel:

```
@bot register activity
```

2. The bot identifies:
- The user
- The Slack channel
- The active program
3. The backend validates:
- The user is enrolled in the program.
- The program is active.
4. The activity is stored as an event.
5. The bot confirms the registration in the channel.

---

### Business Rules

- ❗ Activities must be registered **inside the program’s Slack channel**.
- ❗ The user must be **enrolled in the program**.
- Each registration counts as **one occurrence** in the current cycle.
- Duplicate or spam registrations must be prevented.

---

### Related Use Cases

- Users can register activities.
- Users can view their activity history.
- Programs may have goals linked to them.

---

### Related Endpoints

- `POST /activities`  
→ Register an activity
- `GET /list-activities`  
→ List activities by user or program

---

## 3. Feature: Automated Notifications

### Purpose
Automatically **close program cycles** and **celebrate users who achieved program goals**, posting notifications to the Slack channel.

---

### Functional Description

- At the end of each cycle (monthly in the MVP), the system:
- Evaluates registered activities.
- Identifies users who reached the required goal (e.g., 12 activities).
- Generates **Reward/Celebration** records.
- The Slack bot posts celebration messages automatically.

---

### Actors
- **System (Scheduled Job)**
- **Program Participants**

---

### Main Flow (MVP)

1. A scheduled backend job runs at the end of the cycle.
2. The system queries the activity records.
3. For each user:
- Counts total activities within the cycle.
4. Users who meet the goal:
- Are marked as rewarded.
5. The bot posts a celebration message in the Slack channel.
6. (Future) Integration with **Kudos** or an internal rewards system.

---

### Business Rules

- The MVP cycle is **monthly**.
- Rewards are granted after **12 registered activities**.
- Notifications must be:
- Automatic
- Transparent
- Visible to all channel members
- A user can only be rewarded **once per cycle**.

---

### Related Use Cases

- The system notifies a summary of achieved goals.
- Users are celebrated for completing challenges.
- Admins can track rewards via a dashboard.

---

### Related Endpoints

- `GET /programs/{id}/summary`  
→ Program cycle summary
- `POST /notifications/celebrate` *(internal / job-triggered)*  
→ Send celebration notifications

---

## Conceptual Model (Summary)

| Entity       | Description |
|--------------|-------------|
| User         | Program participant |
| Program      | Activity challenge |
| Event        | Activity registration |
| Reward       | Celebration and prize eligibility |

> **Note:** The term **Challenge** is recommended instead of “Program” for semantic clarity and future extensibility to other activity types.

---

## MVP Notes

- All user interactions occur via the **Slack Bot**.
- The backend centralizes business rules and persistence.
- The architecture is designed to support:
- New challenge types
- Gamification
- Authenticated user areas
- Dashboards and reporting
- Internal reward systems

---
