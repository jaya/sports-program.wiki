## User Endpoints

### 1. List All Programs

**Description:** Retrieve a list of all active programs.

**Status:** [x] **Ready**

**CURL:**

```bash
curl --location 'localhost:8000/programs'

```

### 2. Register Activity

**Description:** Register a new activity for a specific program.

**Status:** [/] **Needs Adjustment**
- **Adjustment:** Change param {program_id} for {slack_channel}.
- **Adjustment:** Check if there is more than one program for the same {slack_channel}.

**CURL:**

```bash
curl --location 'localhost:8000/programs/{program_id}/activities' \\
--header 'x-slack-user-id: {slack_id}' \\
--header 'Content-Type: application/json' \\
--data '{
    "description": "Gym",
    "performed_at": "2025-11-03T22:54:02"
}'

```

### 3. List Activities for a Program

**Description:** Retrieve activities for a specific program.

**Status:** [/] **Needs Adjustment**

- **Adjustment:** Add optional `reference-date` query filter, when empty, retrieve the current month.
- **Adjustment:** Response should include Program Name (currently only IDs).
- **Adjustment:** Change param {program_id} for {slack_channel}.

**CURL:**

```bash
curl --location 'localhost:8000/programs/{slack_channel}/activities?reference-date={YYYY-MM}' \\
--header 'x-slack-user-id: {slack_id}'

```

### 4. List All Activities

**Description:** Retrieve all activities for the user across all programs.

**Status:** [/] **Needs Adjustment**

- **Adjustment:** Add optional `reference-date` query filter, when empty, retrieve the current month.

**CURL:**

```bash
curl --location 'localhost:8000/activities?reference-date={YYYY-MM}' \\
--header 'x-slack-user-id: {slack_id}'

```

### 5. Edit Activity

**Description:** Update `description` or `performed_at` of an existing activity.

**Status:** [ ] **To Be Created**

**CURL:**

```bash
curl --location --request PUT 'localhost:8000/programs/{slack_channel}/activities/{activity_id}' \\
--header 'x-slack-user-id: {slack_id}' \\
--header 'Content-Type: application/json' \\
--data '{
    "description": "Updated Gym Session",
    "performed_at": "2025-11-03T23:00:00"
}'

```

### 6. Delete Activity

**Description:** Remove an activity.

**Status:** [ ] **To Be Created**

**CURL:**

```bash
curl --location --request DELETE 'localhost:8000/programs/{slack_channel}/activities/{activity_id}' \\
--header 'x-slack-user-id: {slack_id}'

```

---

## Admin Endpoints

### 1. List All Programs (Admin View)

**Description:** Retrieve all programs (potentially including inactive ones).

**Status:** [x] **Ready** (Currently same as User endpoint)

**CURL:**

```bash
curl --location 'localhost:8000/programs'

```

### 2. Create Program

**Description:** Create a new program.

**Status:** [x] **Ready**

**CURL:**

```bash
curl --location 'localhost:8000/programs' \\
--header 'Content-Type: application/json' \\
--data '{
    "name": "Jaya Motion",
    "slack_channel": "C12345",
    "start_date": "2025-11-03T00:00:00",
    "end_date": "2026-11-03T23:59:59"
}'

```

### 3. Edit Program

**Description:** Update program details (e.g., start/end dates).

**Status:** [x] **Ready**

**CURL:**

```bash
curl --location --request PATCH 'localhost:8000/programs/{program_id}' \\
--header 'Content-Type: application/json' \\
--data '{
    "name": "Jaya Motion",
    "slack_channel": "C12345",
    "start_date": "2025-11-03T00:00:00",
    "end_date": "2026-11-03T23:59:59"
}'

```

### 4. Internal: List Program Activities

**Description:** Admin view to see activities for a program, mandatory filtering by user and date.

**Status:** [ ] **To Be Created**

**CURL:**

```bash
curl --location 'localhost:8000/internal/programs/{program_id}/activities?reference-date={YYYY-MM}&slack-id={user_id}'

```

### 5. Internal: List Achievements

**Description:** View achievements/completion status for a program, when filter empty, retrieve the current month.

**Status:** [ ] **To Be Created**

**CURL:**

```bash
curl --location 'localhost:8000/internal/programs/{program_id}/achievements?reference-date={YYYY-MM}'

```

---

## System / Schedule Endpoints

### 1. Close Cycle

**Description:** Trigger check for users who completed the monthly challenge.

**Status:** [ ] **To Be Created**

**CURL:**

```bash
curl --location --request POST 'localhost:8000/programs/{program_id}/close-cycle'

```

### 2. Notify Achievements

**Description:** Send notifications to users who completed the challenge.

**Status:** [ ] **To Be Created**

**CURL:**

```bash
curl --location --request POST 'localhost:8000/achievements/notify'

```