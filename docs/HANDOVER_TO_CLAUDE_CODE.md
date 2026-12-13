# SINNARA project handover for Claude Code

**Prepared:** 13 December 2026  
**Purpose:** Resume the project from its current GitHub state after work moved from Claude Code to Codex and is now returning to Claude Code.

This document is a current-state handover, not a replacement for the product foundation. Read it first, then use the linked repository files for detail. The latest code and cloud workflow are the implementation truth. Older planning documents describe intentions and sometimes conflict with the current founder instructions.

## Current state at a glance

| Item | Current verified state |
| --- | --- |
| Repository | https://github.com/samerhbeeb27-ux/SINNARA |
| Working branch | phase-1-cloud-prototype |
| Branch head checked for this handover | 39e8746951a5ead3bea4b9e0c20600cc55db2bbb |
| Main branch | 807f6c73c54ef8fa3eb7153209644507bff40bab; planning documents only |
| Pull request | https://github.com/samerhbeeb27-ux/SINNARA/pull/1 |
| Pull request state | Open and draft. It has not been merged. |
| Public prototype URL | https://sinnara.pages.dev/ |
| Hosting direction | Cloudflare Pages static preview |
| Most recent verified cloud workflow | Run 44115155636 passed both build/test and hosted-site jobs on 17 November 2026 |
| Deployment commit | Not proven by the hosted checks. Cloudflare's deployment dashboard is authoritative. |
| Live status as of this handover | The latest automated hosted check passed on 17 November. Recheck the current site and Cloudflare deployment before claiming its present status. |
| Real vacancy inventory | Empty by design |
| Spend and integrations | Zero-spend prototype. No live Supabase, Gemini, payment, messaging, or analytics integration is implemented. |

The repository is public. Everything committed to it can be read by anyone, including draft records and documentation.

## Founder instructions that Claude Code must follow

These instructions reflect the founder's latest direction in this work. They supersede conflicting directions in the older Claude foundation documents.

1. **Do not build or develop on the founder's local device.** Do not clone the app onto that device, install packages, run a local build or server, or start a local database. Use GitHub's connected tools or web editor for source changes and GitHub Actions for cloud builds and tests. Keep Cloudflare as the current public preview host.
2. Keep the project at **zero budget**. Do not enable paid plans, incur charges, add a payment method, or create paid infrastructure. Verify current free-tier limits and commercial-use terms before recommending a service.
3. Do not merge the draft PR, change main, switch hosting, or publish a production service without an explicit request.
4. Do not publish a third party's job advert unless there is a valid permission or licence for that use, or the employer has submitted it. Prefer linking to the original application source. A social repost does not prove employer identity or permission.
5. Do not contact employers, job seekers, companies, partners, or the media. The founder must explicitly request external outreach. The named Sudanese companies are target segments, not existing partners.
6. Never put API keys, candidate CVs, private permission evidence, personal contact details, or confidential notes in this public repository. Do not send real CV data to an AI provider until its current data-use terms, geographic availability, consent, and privacy controls have been checked.
7. Work in small, reviewable steps. Read current source, decisions, and tests before changing them. Keep product facts separate from assumptions, proposals, and research claims. If a manual action is needed from the founder, **write that action in bold**.
8. Keep the product language straightforward, warm, and human. Avoid generic AI phrases, excessive formality, long dash punctuation, and repetitive three-part lists. The UI direction is black/near-black text, warm light surfaces, restrained green, and clear Arabic RTL support.
9. Make the product fit Sudan's real constraints: mobile-first use, low bandwidth, shared-device privacy, clear Arabic and English, reliable job freshness, explicit application links, and no invented assumptions about pay, safety, housing, relocation, transport, or deadlines.

The founder said Claude Code now has access to the available plugins. Use GitHub, Cloudflare, Supabase, or other connected tools when useful, but verify that the specific account and project are connected in the active Claude session. Plugin availability does not mean a project is authenticated or that an action is authorized.

## What SINNARA is trying to become

SINNARA (Arabic name: **سنارة**) is intended to help people in Sudan find credible work opportunities and understand which ones fit their experience and direction. The longer-term ambition is career intelligence, not simply a list of job adverts: discover opportunities, explain requirements and fit, help users prepare, and direct them to the original application channel.

The near-term product should be useful before asking a job seeker to create an account. Trustworthy, fresh opportunities and a low-friction application handoff matter more than a large feature list. Sudan is the first market; the underlying data and software should remain extendable beyond Sudan.

The founder specifically wants to reach beyond international NGOs. Potential employer groups named in prior discussion include DAL, CTC, Mamoun Elbriar, Mega Food, Cofftea, Giad, Morouj, and Capo. These are prospects to validate, not confirmed customers or partnerships. The founder also asked for a careful competitive study of SudanJob.net and its employer pricing. A claim that an advert costs USD 300 was raised as hearsay; do not repeat it as a verified price without current primary evidence.

Prior project materials were shared in earlier conversations under these names:
- SINNARA_FULL_PROJECT_HANDOVER_TO_NEW_CHAT.md
- Sudanese Academic Research Platform - Report.pdf

They are not present in the current repository tree. Check whether Claude Code can access the founder's copies before relying on them. Do not add them to this public repository without the founder's approval.

## What changed since the earlier Claude Code work

The project moved from a detailed architecture/planning repository to a functioning, publicly reachable prototype and a first data-quality gate.

- The founder created a separate Cloudflare Pages project and completed the setup steps. The prototype is reachable at sinnara.pages.dev; do not ask them to repeat the initial account/project setup unless Cloudflare shows a concrete problem.
- The founder explicitly clarified that they do not want development on their local device. The previous Claude foundation prompt authorizes local installs, local Supabase, and local terminal work; that authorization is obsolete.
- Work continued in the existing GitHub branch phase-1-cloud-prototype. It is deliberately separate from main and represented by draft PR #1.
- Phase 1 created a bilingual, static Next.js prototype with fictional vacancies.
- Phase 2A added an empty reviewed-inventory contract, validation rules, build gating, tests, and operating documentation. It does not connect real vacancies to the public UI.
- The latest cloud workflow for the Phase 2A code passed on 17 November 2026. The linked run tested the branch build and the deployed English/Arabic prototype. This is the last recorded check; refresh it before relying on it as current.
- The founder's project goal remains phased delivery at zero budget. Do not jump from this prototype into production accounts, CV collection, AI processing, or paid employer tools.

## What currently exists in the code

The current implementation is a static Next.js app using React and TypeScript. Dependencies are pinned in package.json and package-lock.json. Node is pinned to major version 22. The current UI is hand-styled with CSS; the older foundation's Tailwind and shadcn suggestions are not installed requirements.

Routes:
- /: language chooser
- /en/: English prototype
- /ar/: Arabic prototype with right-to-left layout

The prototype has fictional vacancy cards, search, location and field filters, detail views, saved jobs, and a temporary sample profile with a direct skills comparison. It includes empty, closed, error, loading, offline-loaded-page, keyboard and responsive states. Saved vacancy IDs may be stored in browser storage, with an in-memory fallback. The sample profile is in memory and clears on a full reload or language change.

The prototype has no login, real candidate profile, CV upload, real employer, actual application submission, real vacancy feed, AI call, or live matching. A click simulates an application handoff. The skill comparison is a direct intersection of selected skills; it is not an AI score or evidence of hiring likelihood. The vacancies, employer names, deadlines, and open/closed states are fictional demo data.

Important files:
- src/components/job-explorer.tsx and src/components/job-card.tsx: browsing and job detail UI.
- src/lib/jobs.ts: fictional UI fixtures.
- src/app/globals.css: current visual system and responsive/RTL rules.
- src/lib/vacancy-inventory.ts: Phase 2A runtime validation and publication rules.
- data/vacancies.json: real reviewed inventory; intentionally empty.
- scripts/validate-inventory.ts: build-time inventory validator.
- tests/prototype.spec.ts, tests/hosting.spec.ts, tests/inventory.spec.ts: browser and inventory checks.
- .github/workflows/prototype.yml: hosted build and hosted-site checks.
- vercel.json: disables automatic Vercel Git deployment for this prototype branch.
- docs/CLOUD_PREVIEW_SETUP.md: Cloudflare project/build settings.
- docs/HOSTED_PREVIEW.md and docs/PHASE_1_VALIDATION.md: hosted validation history and limitations.
- docs/VACANCY_OPERATIONS.md: Phase 2A editor workflow, rules, privacy boundary, and next slice.
- docs/decisions/phase-1-cloud-prototype.md: the current scope decision. It overrides older foundation plans for this phase.

Cloud build settings recorded for the static preview: build command npm ci && npm run build, output directory out, repository root, Node 22. The Cloudflare dashboard remains the source of truth for the actual project's settings.

## Phase 2A: what the inventory gate does

Every build validates data/vacancies.json. An approved record must have bilingual content, a public HTTPS source URL, an application URL, a recorded permission basis and opaque evidence reference, reviewer reference, and explicit-offset timestamps. The rules also validate deadline and salary consistency.

The validator:
- Rejects malformed records, duplicate IDs, duplicate source/reference pairs, unsafe URL shapes, invalid dates, and inconsistent salary fields.
- Withholds expired vacancies and vacancies whose source has not been rechecked within seven days. The seven-day threshold is an initial editorial policy, not a researched market fact.
- Flags probable repeated roles at the same employer and city for review. A documented distinction between genuine separate openings can clear that warning; exact source duplicates remain blocked.
- Builds a public-field projection and strips internal review/permission metadata from that projection.
- Fails the build closed if any inventory errors or unresolved duplicate warnings remain.

These checks validate structure and stated editorial decisions. They do not verify that permission evidence is genuine, that an employer is real, that a link is safe after redirects, or that a source still contains the same advert. Because the repository is public, stripping fields from the generated projection does not make private evidence safe to commit. Only an opaque reference may be stored here; the evidence itself must remain private.

The generated projection is not currently served by the website. The empty real inventory is intentional. The six fictional UI fixtures are stored separately and remain visible for demonstration.

## Hosting and verification

The current site is designed as a static export for Cloudflare Pages. GitHub Actions uses a standard hosted Ubuntu runner, pinned GitHub Action revisions, and npm ci. No local app server, paid runner, build cache, or deployment token is required for the test workflow. The workflow on the current PR runs:
- TypeScript type checking.
- Inventory validation as part of the build.
- Static Next.js export.
- Playwright browser checks.
- A separate hosted-site check against the approved sinnara.pages.dev hostname.

The tests passing on 17 November do not certify complete WCAG conformance, prove commercial viability, confirm every current Cloudflare setting, or prove which exact commit is currently deployed. The site has noindex headers, but it is publicly accessible; noindex is not access control. Keep all demo data fictional.

## Current architecture choices and stale foundation notes

The repository contains the September foundation series in docs/foundation, historical DOCX copies in docs/archive, and a current phase decision in docs/decisions/phase-1-cloud-prototype.md.

The foundation is still useful for product intent and future security, data, ingestion, and AI design. It is not evidence that those systems exist. Several foundation details are stale or conflict with current decisions:
- Some early architecture notes propose Vercel; the current prototype preview is Cloudflare Pages, and automatic Vercel deployment is disabled on this branch.
- Some notes assume an English-only MVP; the actual prototype is English and Arabic.
- Some Claude instructions explicitly authorize local terminal work, dependencies, and Supabase. The founder's later no-local-device requirement overrides that.
- Foundation documents name specific Gemini models and September 2026 free-tier assumptions. Treat model names, availability, quotas, data terms, and Sudan access as unverified until checked against current official sources.
- The foundation describes Supabase Postgres/Auth/Storage, candidate documents, AI extraction, and richer matching as intended architecture. None is connected in this prototype. Before adding a backend, inspect the current app and make a small architecture decision for the required dynamic behavior, pricing, security, and Cloudflare compatibility.

The key product/technical principles worth carrying forward are: source provenance first; deterministic code owns dates, permissions, filters, duplicate detection and eligibility; AI output remains untrusted until validated; user-facing recommendations should be explainable; private candidate documents require private storage and access controls; and the product should fail safely rather than invent facts.

## Sudan market and business context to carry forward

The initial audience described in the foundation is Sudanese job seekers, especially recent graduates and early-career professionals. The founder wants the inventory and outreach strategy to include large local employers alongside NGOs and INGOs. Keep these as research and product hypotheses until current evidence supports them.

The current repository does not contain a verified competitor report, employer interviews, signed listings, market-size estimate, or validated willingness-to-pay study. Earlier conversation asked for a detailed review of SudanJob.net, its pricing, history, UX, users, and gaps, then a zero-budget strategy. If Claude cannot find the earlier report or evidence in the founder's shared files, conduct fresh, source-backed research before relying on specific company prices, market size, launch dates, user feedback, or legal conclusions.

The intended first growth approach is free and useful opportunity discovery: curate permission-cleared opportunities, make them easy to share, build trust through source/freshness labels, and test what job seekers actually need. Employer-paid ads, featured placement, employer pages, recruitment data, or career services are future revenue hypotheses. No price, customer, revenue, or conversion rate has been validated. Do not implement billing before the founder has evidence of employer demand and gives an explicit request.

Expansion ideas in the foundation include internships, consultancies, temporary and seasonal work, fellowships, scholarships, training, volunteering, remote contracts, and eventually regional markets. Keep the first version narrow enough to maintain reliable information. Growth claims and recommendations about Sudan's economy, law, internet access, hiring, and competing platforms are time-sensitive; verify them using current, preferably primary sources and label inferences.

## Suggested next phase

Phase 2A's stated next slice is Phase 2B: connect a reviewed inventory to a public listing view and provide a safe editor/preview process, including source labels and the original application link. Before integrating real listings, decide how the live product handles expiry and freshness.

A static build can remove an expired vacancy only when the site is rebuilt. There is no runtime expiry check, daily scheduler, or automatic source recheck today. Choose a small design that fits the zero-budget and no-local-development constraints. Evaluate whether the static model remains suitable or whether a server/data service is needed; review current Cloudflare and Supabase terms, limits, secrets, RLS, and access patterns before committing.

Keep the Phase 2B work small and gated:
1. Decide how approved vacancies reach the listing UI, while keeping them distinct from fictional fixtures.
2. Ensure source, permission review, freshness, closing time, and official application path are visible and correct.
3. Ensure expiry is enforced at the time users see a listing, not only when data was last built.
4. Start with a small permission-cleared sample; do not scrape or copy adverts.
5. Keep the current demo usable if the real inventory is empty or unavailable.
6. Revisit user testing with native Arabic speakers, early-career and experienced job seekers, 360px mobile, low-end devices, and weak connections. No such user-study evidence is recorded in the current repo.
7. Only after this foundation, scope accounts and profiles. Before CV upload or AI, settle consent, deletion/export, private storage, shared-device sign-out, retention, server-side keys, provider terms, and safe failure behavior.

Do not start all these phases at once. Select a single reviewable increment after checking the branch and the founder's latest instruction.

## How to verify without using the founder's device

Use the connected GitHub account on the intended repository and branch. Make a small branch change through GitHub. The PR workflow runs TypeScript validation, inventory validation, static build, and browser checks on GitHub-hosted runners. The hosted job checks the public prototype. Review the workflow result and, for the currently deployed revision, check Cloudflare's deployment dashboard.

Current package commands, for cloud CI only:
- npm run typecheck
- npm run build
- npm test

Do not run those on the founder's machine. The latest recorded verification is the successful GitHub Actions run linked above. If changing only documentation, do not claim that a product change was retested; report whatever the hosted workflow actually runs.

## Source files to read first

1. docs/decisions/phase-1-cloud-prototype.md
2. docs/VACANCY_OPERATIONS.md
3. docs/HOSTED_PREVIEW.md
4. docs/PHASE_1_VALIDATION.md
5. docs/foundation/01-mvp-product-blueprint.md for product intent
6. docs/foundation/02-technical-architecture.md for intended backend boundaries
7. docs/foundation/05-job-intelligence-ingestion.md for provenance and ingestion concepts
8. docs/foundation/06-ux-product-experience.md for UX intent
9. docs/foundation/07-growth-marketing-distribution.md for organic growth hypotheses
10. docs/foundation/08-security-privacy-trust.md before any personal data, storage, auth, or AI work
11. docs/foundation/11-master-claude-instructions.md and docs/foundation/13-phase-1-implementation-prompt.md only as historical reference; their local-execution permission is superseded by the founder's no-local rule.

Use current implementation, executable checks, and accepted decisions ahead of older documents when they disagree. Keep this handover updated as code and decisions change.