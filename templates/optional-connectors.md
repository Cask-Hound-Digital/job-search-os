# Optional Connectors

The core job-search system works without these. Add them only when the user wants the extra visibility or monitoring.

## Dedicated job-search email

Recommended setup:

- Use a separate mailbox for job-search mail when possible.
- Connect only that mailbox to Muse.
- Forward application confirmations, rejections, recruiter replies, and interview invites to it, or use it as the application contact email if the user prefers.
- Let Muse scan for interview requests, rejections, and recruiter replies.
- Keep sending approval explicit. Monitoring is not permission to send.

Good boundaries:

- Do not connect a personal inbox just to monitor job mail if a separate mailbox can do the job.
- Do not store passwords in files or chat. Use the connector or secure credential flow.
- Treat sign-in codes and password resets as sensitive. Muse retrieves them only under the user's explicit rule for that task.

## Notion tracker mirror

Recommended setup:

- Create a private Notion database named Job Search Tracker.
- Fields: Company, Role, Status, Applied date, Last activity, Posting link, Location, Compensation, Next step, Notes.
- Muse syncs from its local tracker to Notion on a schedule or after tracker updates.
- Muse's local tracker remains the source of truth unless the user chooses otherwise.
- Tell the user plainly if Notion edits will be overwritten by sync.

Privacy:

- Keep the database private.
- Do not publish application details, compensation notes, or recruiter names.
- Remove access when the search ends if the database was shared with anyone.
