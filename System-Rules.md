## **Program**

- Cannot create a program with an `end_date` earlier than the `start_date`.
- Cannot create a program with the same name as an existing one.

## **Activities**

- **User Check:** Verify if the user exists; if not, create the user automatically.
- **Program Check:** Verify if the program exists.
- **Period Validity:** Verify if the program is active for the given activity date (`performed_at` must not be earlier than `start_date` or later than `end_date`).
- **One Activity Per Day:** Validate if the user already has an activity registered for that specific day in that program.
- **Default Date:** If the activity date is not provided, the system registers it with the current date.
- **Retroactive Check:** When registering an activity for a previous month, validate if the user completed the challenge with this activity.
- **No Future Activities:** Users cannot register activities for future dates.

## **User**

- Cannot create a user with the same `slack_id` as an existing user.

## **Schedule**

- Checks which users completed the challenge and records the achievement.
- Sends a general message to the users who completed the month's challenge.
- When a user registers an activity from a previous month, checks if this activity completed the challenge and sends a congratulatory message.