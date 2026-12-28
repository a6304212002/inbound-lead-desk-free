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

Free 1 (`free-1-intake.json`): Tested on self-hosted n8n 3.0.0, 3.4.1, 3.6.8 and 3.7.6 (real import and mock-transport runs). Imports on self-hosted n8n 2.50.20 (import only; 3.x recommended). n8n Cloud and live Google OAuth2 have not been verified. It imported with 0 unrecognized nodes and completed valid, duplicate, and invalid intake cases against local mock Google Sheets and Gmail endpoints. Free 2 (`free-2-score-route.json`) was imported on self-hosted n8n 3.7.6 and 2.50.20 with 0 unrecognized nodes, and on 3.7.6 it scored three sample leads whose last row was low_fit and still sent one digest listing every qualified lead. Free 3 was imported into a clean self-hosted local n8n 2.50.20 instance running Node v24.24.0, with 0 unrecognized nodes, and passed a local mock-transport dry-run covering the overdue reminder plus a same-day idempotency re-run.

Live Google Sheets OAuth2, live Gmail OAuth2, and n8n Cloud have not yet been verified end-to-end with real credentials. Import into a test instance before activating.
