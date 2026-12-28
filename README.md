# Inbound Lead Desk for n8n

Open guide and free workflows for handling **your own inbound leads** in n8n and Google Sheets: intake, validation, deduplication, rule-based scoring, and overdue follow-up reminders.

No scraping. This project only processes enquiries sent to you through your own forms, webhooks, or spreadsheets.

## Get the free files

Use either method. Both give you the same MIT files from `https://github.com/a6304212002/inbound-lead-desk-free`.

1. Clone with Git:

```bash
git clone https://github.com/a6304212002/inbound-lead-desk-free.git
```

2. Or, if you do not use Git, open https://github.com/a6304212002/inbound-lead-desk-free, click **Code**, then **Download ZIP**. Unzip the archive and use the files inside.

After you have the files, follow `QUICKSTART.md`.

**Need owner assignment, Slack alerts, reply drafts, or a weekly digest?**  
The paid packs are a one-time purchase on Gumroad: [Inbound Lead Desk for n8n](https://grokbotuser62.gumroad.com/l/inbound-lead-desk-n8n). Standard is `$29` and Pro is `$49`. Each edition is an independent ZIP download.

## Free templates

| Template | File | What it does |
| --- | --- | --- |
| Free 1, Inbound Lead Intake | `workflows/free-1-intake.json` | Accepts a website webhook or the n8n Form Trigger, validates the submission, deduplicates by normalized email, writes Google Sheets, and emails the owner about a new lead |
| Free 2, Score and Route | `workflows/free-2-score-route.json` | Scores `new` leads with editable rules, routes them to qualified, review, or low_fit, and sends one qualified digest |
| Free 3, Overdue Reminder | `workflows/free-3-overdue-reminder.json` | On weekday mornings, finds open leads past follow-up, sends one internal reminder digest, and skips leads already reminded that local date |

Sheet templates are in `sheets/`. Setup steps are in `QUICKSTART.md`.

Free 1 webhook responses use the last node's JSON, such as `{ "ok": true, "result": "created" }`, plus the matching duplicate, replayed, or rejected result. The n8n Form Trigger is a separate intake path. If you leave the webhook without authentication, anyone who knows the URL can submit data.

## How the free workflows fit together

```mermaid
flowchart LR
  subgraph intake["free-1-intake.json"]
    WH["Website webhook"]
    FT["n8n Form Trigger"]
    ND["Normalize and dedupe"]
    WH --> ND
    FT --> ND
  end

  subgraph sheet["Google Sheet, 3 tabs"]
    L["Leads"]
    A["Activity_Log"]
    E["Error_Log"]
  end

  subgraph score["free-2-score-route.json"]
    S2["Hourly schedule or manual run"]
    SC["Rule scoring and routing"]
    QD["Qualified digest by Gmail"]
    S2 --> SC --> QD
  end

  subgraph remind["free-3-overdue-reminder.json"]
    S3["Weekday schedule"]
    OC["Overdue check and same-day idempotency"]
    RD["Reminder digest by Gmail"]
    S3 --> OC --> RD
  end

  ND --> L
  ND --> A
  ND --> E
  ND --> GM1["Gmail: new lead or incomplete submission"]
  SC --> L
  SC --> A
  SC --> E
  OC --> L
  OC --> A
  OC --> E
```

Free 1 writes new or updated leads. Free 2 reads rows with status `new`. Free 3 reads open rows and records the local reminder date after a successful digest.

## Free vs Standard vs Pro

| Capability | Free MIT | Standard `$29` | Pro `$49` |
| --- | --- | --- | --- |
| Workflow count | 3 | 4 | 6 |
| Google Sheets tabs | 3: Leads, Activity_Log, Error_Log | 5: those tabs plus Owner_Routing and Config | 5: those tabs plus Owner_Routing and Config |
| Intake and dedupe | Webhook + Form Trigger | Webhook + Form Trigger | Webhook + Form Trigger |
| Scoring and routing | Yes, rules in the Set node | Yes, rules in Config | Yes, rules in Config |
| Owner assignment | No | Yes, `Owner_Routing` tab | Yes, `Owner_Routing` tab, with country match and open-lead share |
| Overdue follow-up reminders | Yes, includes status `new` | Yes, status `scored` or `assigned` | Yes, plus optional per-owner digest |
| Slack notifications | No | Yes, on intake | Yes, on intake and the weekly digest |
| Optional AI fit reason and reply draft | No | No | Yes, bring your own LLM key, default off |
| Weekly operations digest | No | No | Yes |
| License | MIT | Single-company commercial license | Single-company commercial license |

The paid packs keep the same `ild-1` column names, so a sheet started from the free templates can move to Standard or Pro without renaming columns. Paid files, commercial licenses, and ZIP archives are not part of this repository.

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
- Free 1 (`free-1-intake.json`): Tested on self-hosted n8n 3.0.0, 3.4.1, 3.6.8 and 3.7.6 (real import and mock-transport runs). Imports on self-hosted n8n 2.50.20 (import only; 3.x recommended). n8n Cloud and live Google OAuth2 have not been verified. The run used local mock Google Sheets and Gmail endpoints, covered a valid new lead, a duplicate lead, and an invalid lead, and created the owner notification through the Gmail node without delivering mail to a real mailbox. Free 2 (`free-2-score-route.json`) was imported and executed on self-hosted n8n 3.7.6 with the same mock transport: three sample leads were scored, the last lead was low_fit, and the qualified digest still listed every qualified lead. A batch that repeats the same invalid lead writes one Error_Log row, and a second run of that batch writes no new Error_Log row. Free 3 remains documented against the earlier n8n 2.50.20 mock dry-run. Free 2 and Free 3 have not been verified on n8n Cloud or with live Google OAuth2 either. Import them into a test instance before activating.

## Full pack

A separate paid pack adds owner assignment with follow-up deadlines. The six-workflow edition also adds reply drafts and a weekly summary, using the same sheet structure. Those files are not part of this repository.

Buy Standard or Pro here: [https://grokbotuser62.gumroad.com/l/inbound-lead-desk-n8n](https://grokbotuser62.gumroad.com/l/inbound-lead-desk-n8n).

## Related tools

Other free starters:

- [Invoice Inbox Ledger for n8n (free starter)](https://github.com/a6304212002/invoice-inbox-ledger-free): free n8n workflows that archive invoice and receipt emails, keep a Google Sheets ledger, and send a monthly missing-invoice reminder.
- [AI Coding Guardrails Kit (free starter)](https://github.com/a6304212002/agent-guardrails-starter): free MIT starter with plain-text AI coding guardrail rules and a zero-dependency Python pre-commit checker.
- [Release Gate & Rollback Kit (free starter)](https://github.com/a6304212002/release-gate-starter): free offline MIT starter for a local pre-release check and a short rollback plan template.
- [Support Inbox Desk for n8n (free starter)](https://github.com/a6304212002/support-inbox-desk-free): free self-hosted n8n starter that triages support mail with deterministic rules, writes a ticket row, and creates a Gmail draft for review.

Paid kits and APIs:

- [Invoice Inbox Ledger for n8n](https://grokbotuser62.gumroad.com/l/invoice-inbox-ledger-n8n): paid Standard and Pro packs with vendor rules, Drive watch-folder intake, and monthly summaries.
- [AI Coding Guardrails Kit](https://grokbotuser62.gumroad.com/l/ai-coding-guardrails-kit): paid Standard and Pro packs with larger rule libraries, a CLI runner, and setup guides.
- [Release Gate & Rollback Kit](https://grokbotuser62.gumroad.com/l/release-gate-rollback-kit): paid kits with fuller release checklists, rollback plans, and gate scripts.
- [Support Inbox Desk for n8n](https://grokbotuser62.gumroad.com/l/support-inbox-desk-n8n): paid Standard and Pro packages for support ticket triage, including a daily open-ticket digest.
- [Email DNS Audit API](https://rapidapi.com/lopsidedbrittlestar/api/email-domain-security-dns-audit-api): checks a domain's email authentication and DNS security records.
- [OpenAPI Breaking-Change Diff API](https://rapidapi.com/lopsidedbrittlestar/api/openapi-breaking-change-diff-api): compares two OpenAPI specs and reports breaking changes.

Ops and reliability starters:

- [On-Call & Incident Command Kit (free starter)](https://github.com/a6304212002/incident-command-starter): free MIT starter with a first 10 minutes response card, a short severity table, a blank postmortem template, and one synthetic timeline.
- [Database Incident Runbook Kit (free starter)](https://github.com/a6304212002/db-incident-starter): free MIT starter with a first-10-minutes triage card and one small read-only quick-health SQL check each for PostgreSQL and MySQL.
- [Git Disaster Recovery Kit (free starter)](https://github.com/a6304212002/git-recovery-starter): free MIT starter with a read-only snapshot script and a recovery command card for the first hour after losing work in Git.

## Support

Contact the seller through the Gumroad product page or your Gumroad receipt.

## License

All files in this repository, including the three free workflow JSON files, the sheet templates, the documentation, and the synthetic test data, are released under the MIT License. See LICENSE.
The paid Inbound Lead Desk packs are not included in this repository and are licensed separately under their commercial license terms.

## Related Field Guides & Companion Kits

- [Invoice Inbox Ledger for n8n (free starter)](https://github.com/a6304212002/invoice-inbox-ledger-free)
- [Support Inbox Desk for n8n (free starter)](https://github.com/a6304212002/support-inbox-desk-free)
- [All field guides](https://github.com/a6304212002/dev-incident-tools/tree/main/guides)
- [n8n Operations Trio (companion kit bundle)](https://grokbotuser62.gumroad.com/l/n8n-operations-trio?utm_source=github&utm_medium=readme&utm_campaign=inbound_lead_desk_free)
