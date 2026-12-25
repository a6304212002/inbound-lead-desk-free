# Synthetic test payloads

All addresses use reserved example domains.

| Case | Expected |
| --- | --- |
| T1 | One Leads row, status new, lead_id LD-ddcdb9cb3146 |
| T2 | No new row, submission_count 2, no second new-lead notice |
| T3 | submission_count unchanged, Activity_Log intake_replayed |
| T4 | Error_Log missing_required, no Leads row |
| T4b whitespace email | Same as T4 |
| T5 | Error_Log invalid_email |
| T6 | Error_Log honeypot_triggered, no notice |

Score rows follow the published point table. Alex scores 90 and Frank scores 85, both qualified. Dana scores 70 from company, company email domain, target country, and the pricing keyword, so Dana is qualified. Erin matches the negative keyword job and is low_fit. Gina is row_invalid.

All three free workflows (`free-1-intake.json`, `free-2-score-route.json`, and `free-3-overdue-reminder.json`) were imported into a clean self-hosted local n8n 2.50.20 (Node v24.24.0) with 0 unrecognized nodes. These checks then passed in a local mock-transport dry-run covering T1–T6, Form Trigger, free-2 scoring and routing plus an idempotency re-run, and free-3 overdue reminder plus a same-day idempotency re-run.

Live Google Sheets OAuth2, live Gmail OAuth2, and n8n Cloud have not yet been verified end-to-end with real credentials.
