### This document maps the requested use cases to the current state of the project, detailing what is ready, what needs adjustment, and what still needs to be implemented.

## Admin User

### 1. Create a Program

- **Details:** Implemented via `POST /programs`.

### 2. Edit a Program

- **Details:** No endpoint exists to modify program details (e.g., `PUT` or `PATCH /programs/{id}`).

### 3. List All Active Programs

- **Details:** `GET /programs` Implement filtering logic to return only programs where `current_date` is between `start_date` and `end_date`.

### 4. List All Activities for a Program (Filtered by Month)

- **Details:** Endpoint exists to list activities from *all* users for a specific program. Current endpoints are scoped to a specific user (via `x_slack_user_id`).
- **Required:** Create an endpoint (likely Admin-only) to fetch all activities for a program, with a query parameter for month filtering.

### 5. List User Activities for a Program (Filtered by Month)

- **Details:** `GET /programs/{program_id}/activities` exists but lacks month filtering.
- **Adjustment Needed:** Add a query parameter (e.g., `?reference-date=MM-YYYY`) to filter the results.

---

## User

### 1. List All Active Programs

- **Details:** Same as Admin - needs filtering logic to show only currently active programs.

### 2. Register Activity for a Program

- **Details:** Implemented via `POST /programs/{program_id}/activities`.

### 3. List Activities of a Program

- **Details:** Implemented via `GET /programs/{program_id}/activities`.
- **Adjustment Needed:** Add a query parameter (e.g., `?reference-date=MM-YYYY`) to filter the results.

### 4. List All Registered Activities

- **Details:** Implemented via `GET /activities`.
- **Adjustment Needed:** Add a query parameter (e.g., `?reference-date=MM-YYYY`) to filter the results.

### 5. Edit an Activity

- **Details:** No endpoint exists to modify an activity.

### 6. Delete an Activity

- **Details:** No endpoint exists to delete an activity.

---

## Schedule / Admin

### 1. Verify Challenge Completion & Record Achievement

- **Details:** No logic exists to automatically check if a user has completed the monthly challenge or to store such achievements.

### 2. Send General Message (Monthly Challenge Completers)

- **Details:** No notification system or scheduler exists to summarize and message users who completed the challenge.

### 3. Retroactive Completion Check & Congratulation

- **Details:** Logic to check if a retroactive activity entry completes a past challenge and triggers a congratulatory message is missing.