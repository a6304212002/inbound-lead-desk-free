# Quickstart

Get the free files first, using either method:

1. Clone with Git:

```bash
git clone https://github.com/a6304212002/inbound-lead-desk-free.git
```

2. Or, if you do not use Git, open https://github.com/a6304212002/inbound-lead-desk-free, click **Code**, then **Download ZIP**. Unzip the archive and work from the unzipped folder.

Then continue with these steps:

1. Import `sheets/inbound-lead-desk-free-sheets.xlsx` into Google Sheets, or create tabs from the CSV files. Keep the column names unchanged.
2. In n8n, import `workflows/free-1-intake.json`, `workflows/free-2-score-route.json`, and `workflows/free-3-overdue-reminder.json`.
3. Connect Google Sheets and Gmail credentials on each service node. The exported files do not include credentials.
4. Replace these placeholders:
   - `YOUR_SPREADSHEET_ID` in the Set nodes
   - `YOUR_NOTIFY_EMAIL` in Free 1 and Free 2
   - `YOUR_REMINDER_EMAIL` in Free 3
5. Free 1 webhook responses use the last node's JSON, `{ "ok": true, "result": "created" }` and the matching duplicate, replayed, or rejected result. The production URL is your own `YOUR_WEBHOOK_URL`. If you leave the webhook without authentication, anyone who knows the URL can submit data. The n8n Form Trigger is a separate intake path and does not use a Respond to Webhook node.
6. Run Free 1 with the payloads in `test-data/synthetic-test-payloads.json`.
7. Run Free 2, then Free 3, with the sample Leads rows.
8. Code nodes use JavaScript. Date checks use the timezone in the Set node, default `Asia/Taipei`. Set the Schedule Trigger to the same timezone.

All three free workflows (`free-1-intake.json`, `free-2-score-route.json`, and `free-3-overdue-reminder.json`) were imported into a clean self-hosted local n8n 2.50.20 instance running Node v24.24.0, with 0 unrecognized nodes. They then passed a local mock-transport dry-run covering T1–T6, Form Trigger, free-2 scoring and routing plus an idempotency re-run, and free-3 overdue reminder plus a same-day idempotency re-run. `free-1-intake.json` was then updated for n8n 3.x (Gmail nodes at typeVersion 2.3, unused code removed): it was tested on self-hosted n8n 3.7.6 (import plus mock runs for a new lead, a duplicate lead, and an incomplete submission) and still imports on n8n 2.50.20.

Live Google Sheets OAuth2, live Gmail OAuth2, and n8n Cloud have not yet been verified end-to-end with real credentials. Import into a test instance before activating.
