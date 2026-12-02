# Tracker Schema Template

Use one row or record per application. Muse's local tracker is the source of truth. Notion, spreadsheets, or dashboards are mirrors unless the user chooses otherwise.

## Fields

- company
- role
- posting_url
- source
- applied_date
- status: active, interviewing, rejected, closed, passed, withdrawn
- last_activity
- last_flagged
- location
- compensation
- hiring_manager
- hiring_manager_status: verified, likely, unverified
- connection_check: none, first_degree, second_degree, warm_path, unknown
- outreach_recipient
- outreach_channel: connection_request, inmail, email, message, skipped
- outreach_status: drafted, sent, skipped, unconfirmed
- next_step
- notes

## Rules

- Never state outreach as sent from notes alone.
- Record explicit skips.
- Keep rejected, passed, and closed roles out of future digests.
- When a role closes, record whether the employer rejected the candidate, filled the role, or decided not to fill it.
