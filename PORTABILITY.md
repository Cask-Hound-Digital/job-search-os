# Portability: Using Job Search OS With Other AI Assistants

Job Search OS was built and tested with Muse. The workflow is designed to be portable, but Dotz, Grokbot, Duet, and other AI assistants have not been tested with this package.

Use this file before adapting `SETUP_INSTRUCTIONS.md` to another assistant.

## Muse account note

A paid Muse account is not required for the Muse reference setup. The reference workflow was built and tested with a free Muse account. Free usage limits can affect scan frequency and drafting volume. Other assistants have their own limits and pricing.

## Role scope

Job Search OS is optimized for tech and marketing roles, especially digital, web, growth, product marketing, GTM, marketing technology, and AI transformation roles. It can be adapted to other roles and industries. Keep the verification, tracking, approval, and closeout rules. Replace the target titles, remit screens, boards and lists, proof points, and interview-prep topics for the user's field.

## What the assistant needs

The full workflow works best when the assistant can:

- Search or browse the web and read employer career pages.
- Keep long-term memory or a persistent profile file.
- Store files such as resumes, JD text, tracker records, and application packages.
- Create and edit documents.
- Run scheduled checks or reminders.
- Ask for approval before applying, sending, or spending money or credits.
- Connect optional tools such as email, calendar, LinkedIn, or Notion when the user wants them.

If the assistant cannot do one of these, the workflow can still help, but that part becomes manual. Say so plainly instead of pretending coverage exists.

## Mapping steps

1. Replace Muse with your assistant's name in the setup instructions.
2. Map Muse memory to the assistant's long-term memory, project notes, or a profile file.
3. Map scheduled checks to the assistant's scheduler, reminders, or recurring tasks. If there is no scheduler, use calendar reminders and run the checks manually.
4. Map browser checks to the assistant's web search or browsing tool. Employer-site verification still matters. A search snippet is not verification.
5. Map email monitoring to the assistant's email connector, or forward job-search mail to a mailbox the assistant can read.
6. Map Notion sync to the assistant's Notion connector, a spreadsheet, or a local tracker file.
7. Keep the approval gates. Do not let a weaker tool apply, send, or spend credits without the user's explicit rule.
8. Keep the tracker as the source of truth. If the assistant cannot maintain files reliably, use a spreadsheet or Notion database and treat that as the record.

## What not to claim

- Do not claim the package was tested on Dotz, Grokbot, Duet, or another assistant unless you actually test it there.
- Do not claim a scan ran if the tool cannot schedule or log runs.
- Do not claim a role is verified if the assistant only saw a job-board snippet.
- Do not claim outreach was sent from a draft, a note, or an assistant's intention.

## Test plan for another assistant

Run one small test before trusting the full setup:

1. Complete onboarding with a sample resume.
2. Ask the assistant to find three roles and verify each on the employer site.
3. Ask it to dedupe against a sample tracker.
4. Ask it to prepare one application package without submitting.
5. Ask it to draft one outreach note and record send status as unconfirmed.
6. Check whether it can remember the rules in a later conversation.

If it passes those steps, expand to scheduled checks and optional connectors.
