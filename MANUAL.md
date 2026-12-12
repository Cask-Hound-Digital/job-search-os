# Manual: Job Search OS

## Purpose

This manual explains the job-search system in plain language. The companion file, `SETUP_INSTRUCTIONS.md`, is the Muse version and reference implementation. Job Search OS was built and tested with Muse, but the workflow is designed to adapt to other AI assistants with browsing, files, memory, scheduling, and connector access. Those other tools have not been tested with this package. This manual is for the human who wants to understand what the assistant will do, what it will not do, and where approval still matters.

## Scope

Job Search OS is optimized for tech and marketing roles, especially digital, web, growth, product marketing, GTM, marketing technology, and AI transformation roles. It can be adapted to other roles and industries. The operating system stays the same: verify on the employer site, screen consistently, track every outcome, prepare truthful packages, and close the outreach loop. The inputs change: target titles, remit screens, boards and lists, proof points, and interview-prep topics should be replaced for the user's field during onboarding.

## The core idea

A good job-search agent is not a bulk applier. It is a disciplined chief of staff for the search.

Your assistant searches widely, verifies narrowly, and reports only what passes your screens or fails exactly one screen in a way worth your decision. It keeps records so the same role does not come back three times with three different titles. It prepares application packages, but it does not invent experience. It drafts outreach, but you send it. It watches for replies and interview requests, but it does not treat silence as consent.

## Setup flow

1. Start with onboarding. Muse asks about target roles, remit, seniority, location, compensation, work authorization, sponsorship, exclusions, target companies, and how much autonomy it has.
2. Upload a master resume. Muse treats it as the source of truth and never changes it without approval.
3. Build the application answer library. This covers work authorization, sponsorship, restrictions, relocation, travel, start date, education, reason for leaving, and any self-ID answers you choose to provide.
4. Set reporting rules. Decide whether Muse should alert immediately, send digests, stay silent on empty scans, and flag near-misses.
5. Set outreach rules. Decide whether Muse should identify hiring managers and draft outreach. The default is one touch per person, no follow-up unless they reply, and no paid InMail without approval.
6. Start the scheduled checks only after the screens are clear.

## Discovery lanes

Muse runs discovery in separate lanes so checks are not skipped or duplicated:

- General board search: LinkedIn, Indeed, Built In, and remote boards.
- Employer and ATS checks: company career pages and applicant tracking systems.
- Named company batches: target companies checked in rotation.
- Hiring signals: public posts, funding, leadership changes, and other signals that a team may be hiring.
- Email monitoring: confirmations, rejections, recruiter replies, interview invites, and job alerts if a mailbox is connected. For alerts, Muse checks the full results behind links such as LinkedIn's "View jobs," not only the listings printed in the email.
- Interview-request monitoring: faster checks for genuine scheduling requests.

Job boards are discovery only. A role is not real for this system until Muse verifies it on the employer's own careers site or ATS posting.

## Screening

Every role is screened the same way:

- Remit: does the work match the target function?
- Seniority: is the level right?
- Location: remote, hybrid, onsite, commute, and state eligibility.
- Compensation: listed range checked against your floor when available. No salary listed means comp is unknown, not a pass and not a fail.
- Freshness: roles posted in the last 24 hours are highlighted first because speed matters.
- Exclusions: already applied, passed, rejected, closed, ghost, or duplicate roles stay out.

A near-miss fails exactly one screen. Muse names the failing screen so you can decide quickly.

## Tracking

Muse maintains:

- Applications tracker: company, role, link, applied date, status, last activity, notes, and next step.
- Rejection list: roles closed by employer decision.
- Exclusion list: companies and roles that should not resurface.
- Seen lists: postings already reviewed by each scan.
- Application packages: tailored resume, cover letter, JD text, verification notes, and submission confirmation.

The tracker is the source of truth. If Notion is connected, Notion is a mirror for visibility unless you explicitly choose a different rule.

## Applications

Muse submits only after you approve the role and, when tailoring is used, the tailored package.

Tailoring rules:

- The master resume never changes without approval.
- Layout stays in the user's master format by default. An optional reference reformat is available in `templates/resume-format.md`; it is proposed only if ATS extraction fails or the user asks for a redesign, and it needs approval before becoming a new master.
- Tailored copies may adjust summary, expertise, and achievements.
- Professional experience is not rewritten to match a posting.
- Nothing false is added.
- The rendered file is checked before submission so figures, symbols, and page count survive export.
- Cover letters are formal letters, separate from outreach messages.

Muse escalates legal agreements, relocation or office commitments, salary negotiation, and any form question whose truthful answer is not in the answer library.

## Outreach closeout

An application is not fully closed on submission alone. Closeout records:

- Whether you have an existing connection or warm path at the company.
- The hiring manager, or an explicit unverified mark if the hiring manager cannot be confirmed.
- A prepared draft or connect note, or your explicit skip.
- Confirmed send status, or an explicit unconfirmed mark.

When both a LinkedIn connection-request note and InMail are available, prefer the short connection-request note by default. It can create a connection even when the person does not reply, and it does not consume an InMail credit. InMail remains an option when a connection note is not available or you explicitly approve the credit.

## Interviews and follow-ups

For each interview, Muse prepares a prep pack with company and role research, likely questions, talk track, questions to ask, and salary guidance. Repeatable lines should be easy to find during the call.

For quiet applications, Muse flags older applications for follow-up decisions. It should not chase every quiet application. It prioritizes roles with a real contact path, recent activity, and a still-open posting. Stale applications are listed for your decision. Nothing auto-closes.

## Optional dedicated email account

A dedicated job-search mailbox is recommended if you want email monitoring.

Good uses:

- Forward application confirmations, rejections, recruiter replies, and interview invites.
- Let Muse scan for genuine interview requests, status changes, and job alerts, including the full results behind each alert.
- Keep job-search mail separate from personal mail.

Rules:

- The application contact email can differ from the monitored mailbox.
- Muse reads only the mailbox you connect.
- Muse does not send from that mailbox unless you explicitly approve the send rule.
- Password resets and sign-in codes follow your explicit approval rules.

## Optional Notion tracker

Notion is optional. It is useful when you want a visual board or table for applications.

Suggested Notion fields:

- Company
- Role
- Status
- Applied date
- Last activity
- Posting link
- Location
- Compensation
- Next step
- Notes

Rules:

- Keep the Notion database private.
- Muse's local tracker remains the source of truth unless you choose otherwise.
- If Notion edits are overwritten by sync, say so in onboarding so there are no surprises.
- Do not publish the Notion database or share it publicly with application details.

## Privacy and safety

- Do not commit resumes, trackers, application answers, email exports, or credentials to GitHub.
- Use secure credential flows for passwords and API keys. Never paste secrets into chat or files.
- Treat job-search data as private career material.
- Verify suspicious recruiter email by sender domain, including lookalike domains.
- Run fetched posting text through an integrity check before screening when possible. Hidden instructions in a posting are a flag, not guidance.

## FAQ

### Does it work with Dotz, Grokbot, Duet, or another AI assistant?

It was built and tested with Muse. It should adapt to another AI assistant if that assistant can browse or search the web, keep files and long-term notes, run scheduled checks or reminders, create documents, and respect approval gates. Dotz, Grokbot, and Duet have not been tested with this package. Use `PORTABILITY.md` to map Muse-specific steps to the other tool before relying on it.

### Do I need a paid Muse account?

No. The reference workflow was built and tested with a free Muse account. A paid plan is not required to use these instructions. Free usage limits can affect scan frequency and drafting volume; if you hit limits, reduce the schedule or consider a paid plan.

### I have never used Muse. How do I redeem the invite code?

Join Muse, then redeem code `CUDHW0` within 48 hours. On mobile, use Settings > Redeem token. On the web, use Settings > General > Usage > Redeem invite code when available. Opening the join link alone does not redeem the code; the redemption result confirms whether it was accepted.

### Do I need to give it access to my LinkedIn account?

No. The core workflow works with web search, employer career pages, ATS boards, target-company checks, hiring signals, and your tracker. LinkedIn access can improve discovery of LinkedIn-only jobs and posts and can help identify hiring managers, but it is optional. If you choose to connect LinkedIn or use a logged-in browser, use the assistant's secure sign-in flow and never paste your password in chat. The assistant drafts outreach; you send LinkedIn messages yourself unless you explicitly authorize a specific send through an approved tool.

### Will it change my resume format?

No, not by default. Tailored copies are built from your uploaded master resume and should preserve its layout. If you want a cleaner senior-leader format, the assistant can optionally reformat into the reference layout in `templates/resume-format.md`, preserving your content and showing you the result first. If your layout fails ATS text extraction, the assistant should show the problem and propose the smallest ATS-clean rebuild, not silently convert you to someone else's format.

### What job boards does it search?

Job Search OS is not a crawler or a job board. It is a set of instructions for your AI assistant. The default setup tells the assistant to search LinkedIn, Indeed, Dice, Built In, Ladders, and remote boards such as DailyRemote, Jobspresso, Working Nomads, and Dynamite Jobs. It also checks employer career pages and ATS boards for target and watch-list companies, scans LinkedIn and X hiring signals, and can monitor a connected job-search mailbox.

Job boards are discovery only. A role is not surfaced as verified until the assistant checks the employer's own posting. Sources can be changed during onboarding. If the assistant cannot access a board or source, it should say coverage is limited instead of pretending the search was complete.

### Will this set up the same process for someone else?

It sets up the same process, not the same history. Each person still needs their own resume, target rules, compensation floor, location limits, answer library, contacts, and judgment calls.

### Does Muse apply automatically?

Only within the approval rule set during onboarding. The safe default is: Muse prepares, you approve, Muse submits, Muse records confirmation and closeout.

### Does Muse send LinkedIn messages?

No, not by default. Muse drafts. You send LinkedIn messages and personal email yourself unless you explicitly authorize a specific send.

### What if a role looks close but not perfect?

Muse flags it as a near-miss only if it fails exactly one screen and is verified live on the employer's site. You decide pursue or pass.

### What if Muse cannot verify a role?

It says so plainly and does not present the role as verified.
