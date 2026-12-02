# Job Search OS

<p align="center">
  <img src="docs/assets/job-search-os-hero.gif" alt="Job Search OS animated hero: a radar finds a match and moves it through verify, screen, package, and close loop" width="100%">
</p>

**Stop spraying applications. Run the search like a system.**

Job Search OS is an AI agent playbook for people who want leverage in a job hunt without giving up judgment, privacy, or truthfulness. Your assistant searches widely, verifies narrowly, tracks everything, prepares application packages for approval, drafts outreach, and stays silent when there is nothing worth your time.

Built and tested with Muse. Designed to adapt to other AI assistants with browsing, files, memory, scheduling, and connector access, such as Dotz, Grokbot, or Duet. Those tools have not been tested with this package. See [PORTABILITY.md](PORTABILITY.md).

A paid Muse account is not required. The reference workflow was built and tested with a free Muse account. Free usage limits can affect how much scanning and drafting your assistant can do in a period; if you hit limits, reduce scan frequency or consider a paid plan.

New to Muse? Join at https://muse.ai/join and redeem code `CUDHW0` in Settings within 48 hours of joining. The invite shared with this repo says both people get 1 billion Muse tokens when redemption succeeds; Muse's invite and redemption screens show current eligibility and terms.

## Who this is for

Job Search OS is optimized for tech and marketing roles, especially digital, web, growth, product marketing, GTM, marketing technology, and AI transformation roles. The workflow can be adapted to other roles and industries, but the examples, sources, and screening language lean tech and marketing. For another field, replace the target titles, remit screens, boards and lists, proof points, and interview-prep topics during onboarding.

## Start here

1. Read [MANUAL.md](MANUAL.md) for the human version.
2. Give [SETUP_INSTRUCTIONS.md](SETUP_INSTRUCTIONS.md) to Muse, or adapt it with [PORTABILITY.md](PORTABILITY.md) for another AI assistant.
3. Complete the onboarding interview before any scanning starts.
4. Upload your master resume when your assistant asks for it.
5. Approve your target roles, location rules, compensation screen, and outreach rules.
6. Optional: connect a dedicated job-search email account and a private Notion tracker.

## The problem it solves

Most AI job-search setups fail in one of two ways. They either spray applications with weak targeting, or they find roles and forget what happened next.

Job Search OS takes the opposite approach:

- **Verify first.** Job boards are discovery only. A role counts only after the assistant checks the employer's own posting.
- **Screen honestly.** Remit, seniority, location, compensation, freshness, and exclusions are checked the same way every time.
- **Name near-misses.** A role that fails exactly one screen is flagged with the failing screen named. You decide pursue or pass.
- **Track everything.** Applications, rejections, exclusions, seen postings, packages, outreach, and next steps stay in one record.
- **Close the loop.** Submission is not the finish line. Closeout records the connection check, hiring-manager path, draft or skip, and confirmed send status.
- **Stay quiet.** Empty scans stay silent. Your attention is reserved for matches, near-misses, replies, rejections, and interview requests.

## What a good digest looks like

```text
1 genuine match, posted 6 hours ago
Company: Example Co
Role: Director, Digital Experience
Location: Remote US
Comp: $210K-$260K
Why it passed: web platform ownership, CMS migration, conversion, analytics
Next step: approve tailoring or pass
```

No mystery scores. No recycled roles. No pretending a job-board snippet is verification.

## What your assistant does

- Searches job boards, employer career sites, ATS boards, target companies, and hiring signals.
- Verifies every promising role on the employer's own careers site before surfacing it.
- Dedupes against applications, rejections, exclusions, and roles you already passed on.
- Highlights roles posted in the last 24 hours first.
- Maintains the applications tracker, rejection list, exclusion list, seen lists, and application packages.
- Prepares tailored resumes and cover letters only within truthful limits and only for approval.
- Drafts hiring-manager outreach. You send LinkedIn messages and personal email yourself unless you explicitly authorize a specific send.
- Builds interview prep packs and follow-up drafts.
- Verifies scheduled checks actually ran before claiming coverage.

## Safety rails

- Your assistant never applies, contacts a person, or sends a message without the approval rule you set during onboarding.
- Your assistant never invents resume facts, application answers, employer contact details, or send confirmations.
- A draft is not a send. Outreach is complete only when send status is confirmed or explicitly marked unconfirmed.
- Legal agreements, relocation or office commitments, salary negotiation, and unknown form answers are escalated to you.
- Keep job-search data private. Do not publish your tracker, resume, application answers, or email exports.

## Optional superpowers

The core system works without extra accounts. Two optional connectors make it easier to live with:

- **Dedicated job-search email:** monitor a separate mailbox for application confirmations, rejections, recruiter replies, and interview invites. A separate mailbox is cleaner than connecting a personal inbox.
- **Notion tracker mirror:** mirror the local applications tracker to a private Notion database so you can scan status, dates, links, and next steps visually. The local tracker remains the source of truth unless you choose otherwise.

See [templates/optional-connectors.md](templates/optional-connectors.md).

## Repository contents

- [MANUAL.md](MANUAL.md): the readable guide for humans.
- [SETUP_INSTRUCTIONS.md](SETUP_INSTRUCTIONS.md): the Muse setup file and reference implementation.
- [PORTABILITY.md](PORTABILITY.md): how to adapt the workflow to Dotz, Grokbot, Duet, or another AI assistant.
- [RESOURCES.md](RESOURCES.md): job-search resources reviewed for incorporation, with links.
- [templates/](templates/): tracker schema, answer-library template, outreach templates, optional resume reformat template, and optional connector setup notes.
- [docs/index.html](docs/index.html): a simple informational page for GitHub Pages.

## FAQ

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

## Support the project

If Job Search OS saves you time or helps you run a cleaner search, you can support the work here:

<a href="https://www.buymeacoffee.com/roadrashtx"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="48"></a>

New to Muse? You can also support the project by joining Muse with the invite shared here: join at https://muse.ai/join and redeem code `CUDHW0` in Settings within 48 hours of joining. The invite says both people get 1 billion Muse tokens when redemption succeeds; Muse's invite and redemption screens show current eligibility and terms. On mobile, use Settings > Redeem token. On the web, use Settings > General > Usage > Redeem invite code when available.

<a href="https://cask-hound-digital.github.io/job-search-os/#support"><img src="docs/assets/muse-support-poster.jpg" alt="Watch the short Muse support video on the Job Search OS page" width="100%"></a>

## License

Choose a license before reusing or adapting this material. MIT is a good default if you want friends to reuse and adapt it freely.
