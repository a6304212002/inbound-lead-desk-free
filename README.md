# Inbound Lead Desk for n8n

Open guide and free workflows for handling **your own inbound leads** in n8n and Google Sheets: intake, validation, deduplication, rule-based scoring, and overdue follow-up reminders.

No scraping. This project only processes enquiries sent to you through your own forms, webhooks, or spreadsheets.

## Free templates

| Template | What it does |
| --- | --- |
| Free 1, Inbound Lead Intake | Validates, deduplicates, and logs form leads |
| Free 2, Score and Route | Scores new leads with editable rules and routes them |
| Free 3, Overdue Reminder | Reminds internal owners about leads with no follow-up |

Workflow files are in `workflows/`. Sheet templates are in `sheets/`.

## Sheet structure

| Tab | Purpose | Key |
| --- | --- | --- |
| Leads | One row per lead | lead_id; deduplication by email_normalized |
| Activity_Log | Event history and idempotency keys | idempotency_key |
| Error_Log | Incomplete submissions and service failures | error_id |

The paid packs also use Owner_Routing and Config. Those tabs are described in `docs/sheet-schema.md` and are not included here.

## Self-hosted test guide

1. Start n8n locally or on your server.
2. Create a Google Sheet from the CSV or XLSX templates in `sheets/`.
3. Import a free workflow JSON file.
4. Connect Google Sheets and Gmail credentials.
5. Replace `YOUR_SPREADSHEET_ID`, `YOUR_NOTIFY_EMAIL`, and `YOUR_REMINDER_EMAIL`.
6. Send the synthetic payloads in `test-data/`. Sample data uses reserved example.com, example.org, and example.net domains.
7. Check the expected results listed next to each payload.

See `QUICKSTART.md` for the short path.

## Deduplication rules

- Same normalized email: update the existing row, do not create a new one.
- Same source_event_id: ignore the replay.
- Reminders: one reminder per lead per local date.

Gmail dot and plus-tag variants are treated as different emails.

## Known limitations

- Simultaneous identical submissions can still create two rows because Google Sheets has no transaction lock.
- Scores are based on your rules and do not predict closed deals.
- If a reminder digest is sent but marking the row fails, the lead may be reminded again the next day.
- Code nodes use JavaScript and do not load external modules.
- These free workflows have not yet been run end to end with real credentials in a clean n8n environment. Import them into a test instance before activating.

## Full pack

A separate paid pack adds owner assignment with follow-up deadlines. The six-workflow edition also adds reply drafts and a weekly summary, using the same sheet structure. Those files are not part of this repository.

## License

All files in this repository, including the three free workflow JSON files, the sheet templates, the documentation, and the synthetic test data, are released under the MIT License. See LICENSE.
The paid Inbound Lead Desk packs are not included in this repository and are licensed separately under their commercial license terms.
