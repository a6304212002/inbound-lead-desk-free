# Sheet schema ild-1

All column names are lowercase snake_case. Do not add, rename, or remove columns if you plan to move from the free templates to a paid pack.

## Leads

lead_id, email_normalized, email_raw, full_name, company, phone, country, company_size, message, source, utm_source, utm_campaign, consent, first_seen_at, last_seen_at, submission_count, status, score, score_reasons, route, scored_at, ai_fit_reason, owner_id, owner_email, assigned_at, followup_due_at, last_contacted_at, last_reminder_date, reminder_count, reply_draft_id, reply_draft_created_at, outcome, notes, updated_at, schema_version

`lead_id` is `LD-` plus the first 12 hex characters of the SHA-256 of `email_normalized`.

Status values: new, scored, assigned, contacted, replied, closed.
Route values: qualified, review, low_fit.
Outcome values: won, lost, no_response, or blank.

## Activity_Log

activity_id, occurred_at, idempotency_key, lead_id, workflow, event_type, detail, execution_id

## Error_Log

error_id, occurred_at, workflow, node, lead_key, error_code, error_summary, retryable, payload_excerpt, resolved, execution_id

## Paid pack tabs

Owner_Routing: owner_id, owner_name, owner_email, slack_user_id, routes, countries, languages, priority, max_open_leads, active, is_fallback

Config: key, value, description

The free templates keep the same settings in Edit Fields nodes. The paid packs read Config and fall back to those defaults if Config cannot be read.
