---
description: Fill in and submit a web form field-by-field
argument-hint: "[url or description of the form]"
---

> If you need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

# Fill Form

Fill out a web form with values the user provides (or that you infer from
context), then optionally submit it.

## Instructions

1. Navigate to the form's URL if not already there (`browser_navigate`).
2. `browser_snapshot` to identify the form fields and their refs.
3. Confirm the values to enter with the user, especially for anything
   sensitive (payment details, personal data, credentials).
4. Call `browser_fill_form` with all fields batched in one call rather than
   typing into each field individually.
5. `browser_snapshot` again to confirm the values landed correctly.
6. **Ask before submitting** — clicking a submit button can have real
   side effects (purchases, account changes, irreversible signups). Only
   click submit after explicit confirmation.
