# Quickstart

1. Import `sheets/inbound-lead-desk-free-sheets.xlsx` into Google Sheets, or create tabs from the CSV files. Keep the column names unchanged.
2. In n8n, import `workflows/free-1-intake.json`, `workflows/free-2-score-route.json`, and `workflows/free-3-overdue-reminder.json`.
3. Connect Google Sheets and Gmail credentials on each service node. The exported files do not include credentials.
4. Replace these placeholders:
   - `YOUR_SPREADSHEET_ID` in the Set nodes
   - `YOUR_NOTIFY_EMAIL` in Free 1 and Free 2
   - `YOUR_REMINDER_EMAIL` in Free 3
5. Free 1 webhook responses use Respond to Webhook. The production URL is your own `YOUR_WEBHOOK_URL`. If you leave the webhook without authentication, anyone who knows the URL can submit data.
6. Run Free 1 with the payloads in `test-data/synthetic-test-payloads.json`.
7. Run Free 2, then Free 3, with the sample Leads rows.
8. Code nodes use JavaScript. Date checks use the timezone in the Set node, default `Asia/Taipei`. Set the Schedule Trigger to the same timezone.

Not yet tested in a clean n8n environment. Import into a test instance before activating.
