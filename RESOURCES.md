# Job Search Resources Reviewed for Incorporation

Job-search resources reviewed to see what other websites, repos, boards, lists, or tools were doing that could be incorporated into a disciplined AI-assisted job-search system. This list leans tech and marketing. For another field, keep the verification and tracking patterns and swap in the boards, lists, and communities that fit that field.

## How to use this list with an AI job agent

Give this file to your AI job agent and ask it to review each linked resource, compare it against your current job-search process, and report what should be incorporated, what should be skipped, and why. Ask it to verify any role on the employer's own careers site before surfacing it, dedupe against your tracker and pass list, and never adopt auto-apply or resume-invention features.

## Repos and code resources

- **job_search_agent reference repo:** https://github.com/Cask-Hound-Digital/job_search_agent
  - Reviewed for ATS sweep, tailored resume package, tracker sync, and application package storage patterns. In a single-assistant setup, the assistant performs these functions directly.
- **ai-job-search:** https://github.com/ai-job-search-dev/ai-job-search
  - Incorporated: posting-integrity guard for hidden instructions and invisible characters in fetched postings; 60-day stale-application sweep pattern; application answer library and warm-path or hiring-manager check as standard steps.
- **Mads Lorentzen ai-job-search:** https://github.com/MadsLorentzen/ai-job-search
  - Reviewed as a comparison framework. No distinct feature was adopted beyond the application-material and tracking patterns already covered by the answer library and package workflow.
- **Jobsweep:** https://github.com/ybendiks/jobsweep
  - Incorporated: employer-direct career-site sweep concept, deduped against the tracker, with paid sweep limits and run-history verification before claiming coverage.
- **JobsPipe docs:** https://docs.jobspipe.dev/
  - Reviewed for normalized multi-source job data. Not adopted as a dependency; employer-site verification remains the standard.

## Job boards, matching tools, and discovery sources

- **Jobright:** https://jobright.ai/jobs/recommend?from=homepage
  - Used for discovery and digest screening only. Match scores are not treated as a screen, and promising roles are verified on the employer's own careers site.
- **AIApply:** https://aiapply.co/
  - Reviewed in the auto-apply tool assessment. Not adopted for applications.
- **Swooped:** https://swooped.co/
  - Reviewed as a discovery source. Roles still require employer-site verification.
- **ResumeUp job board:** https://app.resumeup.ai/dashboard/jobs
  - Used as a discovery source for Workday, Greenhouse, Lever, and Ashby postings. Loose match scores are not treated as a screen.
- **Wellfound jobs:** https://wellfound.com/jobs
  - Used as a discovery source for US marketing roles, screened by remit, location, compensation, seniority, and posting recency.
- **GTM Radar:** https://christinecastro.com/gtm-radar.html
  - Used for board, digest, and Open Roles screening for marketing, GTM leadership, and AI-native GTM roles.
- **Remote Marketer job sheet:** https://docs.google.com/spreadsheets/u/2/d/1_EspIPqxIFz52XPmp05Uv5nU0vw6Byj6PRnxhMz-Nug/htmlview#gid=977055830
  - Used as a weekly discovery source, checking the latest tab only.

## Company and hiring lists

- **Grace Gong Remote-First AI hiring list:** https://www.linkedin.com/posts/gracegong_remotework-ai-hiring-activity-7530868428036005888-ld2T
  - Used to add remote-first AI companies to the target-company watch after screening.
- **Grace Gong AI jobs list:** https://www.linkedin.com/posts/gracegong_remotework-aijobs-ai-activity-7526202937862328320-ppXN
  - Used as a company-discovery source for the target-company watch.
- **Grace Gong EdTech AI hiring list:** https://www.linkedin.com/posts/gracegong_edtech-ai-hiring-activity-7529754614410240000-J606
  - Screened for target-company watch additions.
- **Grace Gong Healthcare AI hiring list:** https://www.linkedin.com/posts/gracegong_healthcare-healthtech-hiring-activity-7530885989645344769-Eugp
  - Screened with the healthcare domain rule applied from exact posting wording.
- **Anthara Fairooz remote hiring company list:** https://www.linkedin.com/posts/anthara-ai_companies-list-that-are-%F0%9D%97%9B%F0%9D%97%9C%F0%9D%97%A5%F0%9D%97%9C%F0%9D%97%A1%F0%9D%97%9A-for-share-7529378635942912001-wAps/
  - Screened for remote-first companies worth adding to the target-company watch.
- **Gina Sapien remote marketer hiring list:** https://www.linkedin.com/posts/ginasapien_here-are-19-companies-hiring-marketers-remotely-share-7525543070369665024-eTF-/
  - Screened for viable roles and monitor additions.

## Hiring-signal sources

- **LinkedIn hiring posts:** https://www.linkedin.com/
  - Used for hiring and "know anyone" post discovery, screened by remit, location, compensation, and seniority, with no outreach unless the user asks.
- **X hiring signals:** https://x.com/
  - Used only as a signal source, not as a job board: funding announcements, new CMO or VP Marketing appointments, announced website rebuilds, and digital transformation programs that can precede a posting. Signals are checked against the tracker and watch lists before anything is surfaced.

## What was incorporated

- Employer-direct verification before surfacing roles.
- Posting-integrity screening before screening or drafting from fetched posting text.
- Exact requirement wording checks before domain or location verdicts.
- Application answer library with escalation rules.
- Tailored resume workflow: master untouched, headline matched to posting title, tailoring limited to approved sections, user approval before submission, rendered-file verification, and ATS text-layer checks.
- Cover letters as formal letters distinct from outreach messages.
- Application closeout: connection or warm-path check, hiring-manager identification or explicitly unverified recipient, draft or explicit skip, and confirmed or unconfirmed send status.
- Quiet-application follow-up plus 60-day stale candidates for user confirmation.
- Non-overlapping discovery lanes: ATS and employer-site deltas, named company batches, and hiring signals.
- Scheduled-run execution verification from run history before claiming coverage.
