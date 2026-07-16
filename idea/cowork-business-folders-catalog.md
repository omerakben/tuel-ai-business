# Claude Cowork business folders — blueprint catalog

Version 0.1 — July 16, 2026
Prepared for Ozzy (akbenof@gmail.com)

This document is both a customer-facing catalog (sections 1–7) and an internal build spec (sections 8–9). Customer-facing text is written to be lifted directly into READMEs and marketing pages. Build notes inside each blueprint are marked "Build notes" and stay internal.

---

## 1. The gap these folders close

The problem is not that businesses reject AI. It's that they can't get from "we pay for it" to "it runs part of the business."

The numbers, all from 2025–2026 surveys: 76% of small businesses say they use AI, but only 14% have integrated it into core operations (Goldman Sachs 10,000 Small Businesses, Feb 2026, n=1,256). 51% are stuck "testing or researching" (Reimagine Main Street/PayPal, 2025). 50% of SMBs say they don't know which AI tools to use (Bipartisan Policy Center). Among micro-firms not planning to adopt, 82% cite "relevance" — they can't see how it applies to their business (Census BTOS via SBA). The strict Census measure of AI actually used in producing goods and services sits at 17–20% in 2026, against the 70%+ self-reported figures. The distance between those two numbers is this product's market.

Anthropic's own usage study of 1.2M Cowork sessions (May 2026) shows what work Cowork already absorbs: business process and operations tasks are 33.4% of all sessions, content creation 16.4%. Half of Cowork usage is "the work around the work" — compiling, reformatting, reporting, chasing. That is exactly the work the surveys say owners want off their plate: 84% would automate marketing content, 59% customer service inquiries, 53% say AI cash-flow forecasting would solve a critical pain (Reimagine Main Street, 2025).

So the design thesis: a business owner should never face an empty Cowork window. A business folder is a set of decisions already made — which workflows, which prompts, which connectors, which reports, which schedule. The owner's job shrinks to three steps: install, answer a short interview, turn on the schedule.

## 2. What a business folder is

Technically, every folder in this catalog is a Claude plugin: a directory (distributable as a .zip) that Cowork and Claude Desktop can install. The format is documented in Anthropic's plugin reference and already works in Cowork today, including manual zip upload (200 MB uncompressed, 5,000 files per plugin) and custom marketplaces from a GitHub repo. Team/Enterprise orgs can push folders to every seat with "required" or "installed by default" states.

The standard anatomy:

```
folder-name/
├── .claude-plugin/
│   └── plugin.json          # name, description, version — the manifest
├── README.md                # owner-facing: what it does, 3-step start
├── skills/                  # the workflows, one directory per skill
│   └── <skill-name>/
│       ├── SKILL.md         # instructions + when-to-trigger frontmatter
│       └── templates/       # report shells, checklists, letter templates
├── agents/                  # role definitions (bookkeeper.md, ar-chaser.md …)
├── .mcp.json                # connector suggestions (QuickBooks, HubSpot …)
├── hooks/
│   └── hooks.json           # optional: session-start memory loading (Cowork-only)
└── templates/
    └── memory/              # seed files the setup skill copies into the workspace
```

Two layers matter, and keeping them separate is the core design decision:

The plugin layer is read-only capability. Skills, agents, templates. It updates when you ship a new version. Nothing user-specific lives here — a CLAUDE.md at plugin root is ignored by the loader anyway, so all context must ship inside skills.

The workspace layer is the living folder on the customer's machine (or in their cloud session) that the setup skill creates on first run. This is where the business profile, daily memory logs, and end-of-day reports accumulate. The plugin writes to it; the customer owns it. It survives plugin updates, it's plain markdown they can open and edit, and it's what makes the system learn their business rather than reset every session.

```
<customer's Cowork folder>/
├── _memory/
│   ├── business-profile.md   # written by the setup interview, updated by retros
│   ├── people.md             # staff, clients, vendors Claude should know
│   ├── decisions.md          # append-only log of choices the owner made
│   ├── daily/                # one log per working day
│   │   └── 2026-07-16.md
│   └── weekly/               # compacted summaries, written by the Friday retro
├── _reports/                 # EOD reports, owner dashboards, month-end packs
└── <working files>
```

Nesting works at three levels: skills nest templates inside themselves; a folder nests skills, agents, and memory seeds; and a marketplace (one GitHub repo or one uploaded set) nests many folders. A "bundle" in the customer's language is a marketplace pack — several folders installed together, sharing one `_memory/` tree with per-folder namespaces (`_memory/books/`, `_memory/marketing/`) so they never collide.

Platform constraints the designs below respect: hooks and sub-agents run only in Cowork (grayed out in plain chat); background monitors are documented as CLI-only, so no blueprint depends on them; Cowork's built-in project memory is desktop-local and opaque, which is why the memory system here is plain files instead; plugin-shipped agents ignore `hooks`, `mcpServers`, and `permissionMode` frontmatter for security, so connector wiring lives in `.mcp.json` at the folder root.

## 3. The standard 3-step start

Every folder in the catalog ships the same onboarding contract, so a customer who learns one folder has learned them all.

Step 1 — Install. From the marketplace, or upload the zip under Customize → Plugins. Cowork prompts to authenticate any bundled connectors.

Step 2 — Run `/folder-name:setup`. A 10–15 question interview, one question at a time: what the business does, who works there, which tools hold the money/customers/documents, what a good week looks like, what the owner never wants Claude to do without asking. The skill writes `_memory/business-profile.md`, seeds the memory tree, and ends by proposing the two scheduled tasks with exact prompts ready to paste.

Step 3 — Turn on the schedule. Two scheduled tasks (Cowork's scheduled tasks are in beta on all paid plans; each run is a fresh session that reads `_memory/` first): a morning brief and an end-of-day log. Everything else is on-demand.

That's the whole promise: install, interview, schedule. First useful output inside 20 minutes.

## 4. The shared core: `business-os`

Every bundle depends on one base folder. It carries the memory system and the self-evolution loop so vertical folders stay lean.

Who it's for: everyone; it installs first in every pack.

```
business-os/
├── .claude-plugin/plugin.json
├── skills/
│   ├── setup/                # the master interview; writes business-profile.md
│   ├── morning-brief/        # reads memory + calendar/inbox connectors → one-page day plan
│   ├── eod-log/              # the daily memory log + end-of-day report
│   ├── weekly-retro/         # Friday: compacts daily logs → weekly/, updates profile
│   ├── remember/             # "remember this" → routes a fact to the right memory file
│   ├── decision-log/         # records a decision with context and revisit date
│   ├── dashboard/            # builds/updates a self-contained HTML owner dashboard artifact
│   └── new-folder-advisor/   # asks what hurts, recommends which folders to add
├── agents/
│   ├── archivist.md          # owns memory hygiene; the only agent allowed to edit _memory/
│   └── skeptic.md            # verification agent other folders call before showing numbers
└── templates/memory/         # the _memory/ seed tree from section 2
```

The end-of-day loop, since it's the feature Ozzy's brief centers on: `/business-os:eod-log` runs at a scheduled time or on demand. It reviews the session history and working folders for the day, then writes two artifacts. First, `_memory/daily/<date>.md` — what happened, decisions taken, open loops, and a "learned" section (new facts about the business, corrections the owner made, preferences expressed). Second, `_reports/eod-<date>.md` (optionally HTML) — the owner-facing version: money in/out flags, tasks closed, tomorrow's top three, anything waiting on the owner. The "learned" section is what makes the system compound: the weekly retro promotes stable facts from daily logs into `business-profile.md` and `people.md`, then archives the dailies. Memory stays under a token budget by design — profile capped around 2,000 words, dailies pruned after promotion — so sessions start fast and stay accurate.

Why files instead of Cowork's built-in memory: project memory is scoped to one desktop project, stored locally, not inspectable, and doesn't transfer between chat and Cowork. Markdown files are portable across devices and sessions, versionable, auditable by the owner, and shippable to a new employee. The archivist agent enforces one rule: nothing enters long-term memory that the owner didn't do, say, or approve.

Automations: morning brief (weekdays, reads memory + Gmail/Calendar/Slack if connected), EOD log (weekdays), weekly retro (Friday). Connectors suggested at setup: Google Workspace or Microsoft 365, Slack.

Build notes: this folder is the dependency contract — vertical folders call `business-os:remember` and `business-os:skeptic` by namespaced skill/agent name and read the same `_memory/` tree. Version it conservatively; breaking the memory schema breaks every folder. Ship a `memory-migrate` skill from v0.2 on.

## 5. Flagship folders

Eight folders, built deep. Each follows the section 2 anatomy and the section 3 onboarding contract; entries below list only what's specific to the folder. Connectors marked "verified" exist in the Claude connector directory as of July 2026 (checked against the registry directly).

### 5.1 `books-and-close` — bookkeeping and month-end

Who it's for: owners who do their own books in QuickBooks or Xero, bookkeepers with a client list, and controllers at companies that close in spreadsheets. The pain is documented and large: US small businesses carrying receivables are owed an average of $17,500, owners spend about 5 hours a week chasing unpaid invoices (Xero), 50% of finance teams take more than five business days to close the month, and 94% still close in Excel (Ledge, 2025). Accounting firms report document-chasing as the top bottleneck (65.2%, Financial Cents).

```
books-and-close/
├── skills/
│   ├── setup/               # chart-of-accounts walk-through, close-day preferences
│   ├── weekly-books/        # categorize the week, flag anomalies, list missing docs
│   ├── chase-invoices/      # AR aging → drafted reminder emails, escalating tone by age
│   ├── bill-run/            # AP due this week, approval list, payment schedule draft
│   ├── month-end-close/     # runs the close checklist; one section per sitting
│   ├── reconcile-helper/    # walks a bank rec, isolates unmatched items
│   ├── owner-report/        # monthly P&L/cash narrative in plain language
│   └── tax-pack/            # year-end: 1099 list, W-9 gaps, CPA handoff folder
├── agents/
│   ├── bookkeeper.md        # main role; conservative, cites the source transaction
│   ├── ar-chaser.md         # drafts collections sequences; never sends without approval
│   └── close-checker.md     # re-verifies every close step against source reports
└── templates/               # close checklist, rec worksheet, owner report shell
```

Connectors: Intuit QuickBooks (verified, first-party), Xero (verified), Stripe (verified), PayPal (verified), Square (verified), plus Gmail for the chase sequences. Read-only by default: the setup skill records an explicit owner decision before any skill is allowed to create or modify a transaction.

Automations: Monday "state of the books" (uncategorized count, AR over 30/60/90, bills due), 1st-of-month close kickoff that opens the checklist and books time on the calendar, EOD log notes any money facts learned.

What memory learns: recurring-transaction categorizations the owner confirmed, each customer's real payment behavior (who pays at 45 days regardless of terms), vendor quirks, the close calendar, which reports the owner actually reads.

First three wins: "run /chase-invoices and show me the drafts" (day one, visible cash impact), "categorize last week and tell me what you're unsure about", "draft last month's owner report."

Build notes: this is the trust-building folder, so the close-checker agent runs on every numeric output before display, and every figure carries its source (report name, date pulled). QuickBooks' first-party connector exposes P&L, cash-flow, and transaction-import tools; Xero's exposes financial position and receivables. Where a connector is missing, skills accept CSV exports and say exactly which report to export.

### 5.2 `cash-and-capital` — cash flow, forecasting, and financing

Who it's for: owners who sweat payroll dates, and anyone preparing to borrow. 53% of small businesses say AI cash-flow forecasting would solve a critical pain point (Reimagine Main Street, 2025). On the borrowing side: 37% of small employers sought financing in the last year, only 41% of applicants got the full amount (Fed Small Business Credit Survey), and the SBA guaranteed a record 84,400 loans in FY2025 — roughly 1,600 loan packages assembled per week, each needing the same document stack.

```
cash-and-capital/
├── skills/
│   ├── setup/                 # cash accounts, payroll cadence, debt schedule intake
│   ├── cash-forecast/         # builds/refreshes the 13-week cash flow from books data
│   ├── scenario/              # "what if we hire in September" — driver-based variants
│   ├── budget-vs-actual/      # monthly variance narrative, only material items
│   ├── loan-package/          # assembles the SBA 7(a)/bank stack from a checklist
│   ├── lender-report/         # recurring covenant/lender reporting from the same data
│   └── price-check/           # margin and break-even math when pricing changes
├── agents/
│   ├── analyst.md             # builds the models; shows assumptions before results
│   └── loan-packager.md       # tracks the document checklist, drafts the narrative
└── templates/                 # 13-week model (xlsx), SBA checklist, variance shell
```

The loan-package skill encodes the actual SBA 7(a) stack: Form 1919, Form 413 personal financial statement, three years of business and personal returns, interim financials under 60 days old, debt schedule, two-year projection, plus leases and formation documents. It tracks what's collected, drafts the business plan narrative from the memory tree (the business profile already contains most of it), and produces a gap list the owner can clear in one sitting.

Connectors: QuickBooks or Xero (verified), Stripe/Square/PayPal for revenue feeds (verified), Google Drive for the document stack.

Automations: weekly forecast refresh with a one-line verdict ("13-week low point is Aug 21, $4.2k, driven by the insurance renewal"), monthly variance report three days after close.

What memory learns: seasonal patterns the owner confirms, the real collection curve, fixed-cost calendar, lender requirements and dates, every assumption the owner overrode.

First three wins: a 13-week forecast from the last 90 days of transactions, "what happens to cash if the biggest customer pays 30 days late," a loan-readiness gap list.

Build notes: the skeptic agent from business-os is mandatory here — projections state their assumptions, and the folder never presents a forecast without the "assumptions" block. Include the finance-advice caveat pattern (Claude is not a financial advisor) in owner-facing report footers.

### 5.3 `marketing-engine` — content, campaigns, and reporting

Who it's for: the owner-marketer and the small agency. Marketing is the proven beachhead: it's the top SMB AI use case (43%, QuickBooks 2025), and writing copy for emails and social is the single most common task (37%, Constant Contact). The pain is time: 42% of small businesses have under an hour a day for marketing, and only 18% feel confident what they do works. Agencies burn ~137 billable hours a month on client reporting alone (AgencyAnalytics, from 3.8M reports).

```
marketing-engine/
├── skills/
│   ├── setup/               # brand voice interview, channels, cadence, no-go topics
│   ├── content-week/        # one sitting → newsletter + social batch + blog draft
│   ├── newsletter/          # drafts in the saved voice, subject-line variants
│   ├── social-batch/        # a week of posts per channel, scheduled-ready
│   ├── seo-refresh/         # updates old posts, internal links, title tests
│   ├── campaign-brief/      # one-page brief template for any promo or launch
│   ├── ads-hygiene/         # weekly search-terms review, negatives, budget pacing
│   ├── marketing-report/    # monthly performance report (client-ready for agencies)
│   └── voice-tune/          # re-learns voice from pieces the owner marks "sounds like us"
├── agents/
│   ├── copywriter.md        # writes in the stored voice file, never in default AI voice
│   ├── strategist.md        # plans calendars against business goals from memory
│   └── reporter.md          # assembles metrics narratives; numbers verified first
└── templates/               # editorial calendar, brief, report shells (md + html)
```

Connectors: HubSpot (verified), Mailchimp (verified, first-party Intuit), Klaviyo (verified), Canva (verified), Shopify for store data (verified), Ahrefs for SEO (verified), Supermetrics or Windsor.ai for cross-channel ad metrics (verified). Setup asks which stack the customer runs and enables only those.

Automations: Monday content-week kickoff producing the week's drafts for approval, monthly report on the 2nd, quarterly voice-tune reminder.

What memory learns: the voice file (phrases to use, phrases banned), what actually got engagement, campaign history so nothing repeats, client-specific preferences for agencies (one memory namespace per client).

First three wins: this week's newsletter in the owner's voice, a month of social drafts from one product description, last month's report assembled from connected analytics.

Build notes: voice quality is the whole product here. The setup interview collects 3–5 writing samples and builds an explicit voice file; the copywriter agent hard-requires it. Agency mode is the same folder with a `clients/` namespace switch in setup — worth shipping in v1 since agencies are the natural multipliers (they install it once per client).

### 5.4 `ops-and-erp` — orders, inventory, and purchasing

Who it's for: product businesses running NetSuite, Odoo, SAP Business One, or Dynamics 365 Business Central, and any operation where the planner lives in spreadsheets. The evidence that planning happens outside the ERP: 81.1% of S&OP professionals plan in spreadsheets and only 6.6% in the ERP itself (2025, n=164); 86% of SMBs key invoices manually; roughly 39% of invoices contain errors. Microsoft reports about half its Business Central customers have already tried its Payables or Sales Order agents — order entry and invoice matching are the workflows the market itself has voted most automatable.

```
ops-and-erp/
├── skills/
│   ├── setup/                # systems map, SKU categories, reorder policies, SLAs
│   ├── order-desk/           # stuck orders: credit holds, backorders, fulfillment gaps
│   ├── po-chaser/            # open POs vs promised dates → supplier chase drafts
│   ├── invoice-match/        # three-way-match exceptions, one triage list
│   ├── inventory-review/     # cycle-count variances, excess & obsolete candidates
│   ├── demand-notes/         # forecast vs actual by category, consensus-meeting pack
│   ├── sop-writer/           # turns a described process into a runnable SOP
│   └── ops-report/           # weekly operations one-pager
├── agents/
│   ├── planner.md            # buyer-planner role; flags before it acts
│   ├── expediter.md          # supplier communications, escalation ladders
│   └── auditor.md            # re-checks quantities and totals against source records
└── templates/                # SOP shell, cycle-count sheet, S&OP pack, chase letters
```

Connectors: NetSuite (verified — record CRUD, saved searches, report tools), Snowflake/Databricks/BigQuery when data lives in a warehouse (verified), Gmail/Outlook for supplier chases. Odoo, SAP B1, and Business Central lack first-party connectors in the directory as of this writing; skills fall back to scheduled CSV exports and state exactly which saved report to export.

Automations: daily stuck-order sweep before the shipping cutoff, Monday PO-chase batch, month-end inventory review aligned with the books-and-close calendar when both folders are installed.

What memory learns: supplier lead-time reality vs quoted, seasonal demand shapes the planner confirms, exception-handling decisions ("under $50 variance, write it off"), the escalation ladder per supplier.

First three wins: today's stuck-order list with recommended actions, chase drafts for every PO past promise date, an E&O candidate list with dollar values.

Build notes: the auditor agent is non-negotiable for anything with quantities or money. NetSuite's connector includes write tools (`ns_createRecord`, `ns_updateRecord`) — ship with writes disabled and a setup-time opt-in per record type, mirroring the books-and-close pattern.

### 5.5 `data-desk` — pipelines, warehouse, and reporting (ETL/ELT)

Who it's for: two customers with the same job title gap. The one-person data team at a mid-sized company (Fivetran/Airbyte + dbt + a warehouse + Power BI or Metabase), and the SMB that has no pipeline at all — where "the data stack" is SaaS exports pasted into Excel. For the first: 61% of data engineers spend at least half their time on data issues (Soda), organizations average 67 data incidents a month with 15 hours to resolve each (Monte Carlo), and 74% of the time stakeholders spot bad numbers before the data team does. For the second: an estimated 60% of US businesses still run operations on spreadsheets.

```
data-desk/
├── skills/
│   ├── setup/               # stack inventory, key metrics dictionary, owners per table
│   ├── incident-triage/     # dashboard's wrong → trace lineage, isolate, draft comms
│   ├── pipeline-doc/        # generates/refreshes runbooks and dbt model docs
│   ├── metric-answer/       # plain-language question → verified SQL → sourced answer
│   ├── dashboard-build/     # KPI dashboard as a self-contained HTML artifact
│   ├── cost-audit/          # warehouse + connector spend review (MAR audit pattern)
│   ├── etl-lite/            # for the no-stack SMB: repeatable clean-merge-report jobs
│   └── weekly-metrics/      # the Monday numbers email, same format every week
├── agents/
│   ├── data-engineer.md     # writes SQL/dbt; tests before presenting
│   ├── analyst.md           # turns questions into queries, explains in plain language
│   └── validator.md         # re-runs every query independently before display
└── templates/               # incident postmortem, runbook shell, metrics dictionary
```

Connectors: Snowflake, Databricks, BigQuery (all verified, first-party). For the no-stack customer, `etl-lite` works from uploaded exports and the file system: define a job once ("every Monday: merge the POS export with the payroll export, produce the labor-cost sheet"), rerun it forever — ELT semantics without infrastructure.

Automations: Monday weekly-metrics run, monthly cost audit, dashboard refresh on schedule.

What memory learns: the metrics dictionary (what "active customer" means here), which numbers the CEO watches, known data quirks ("store 4's POS clock runs 7 minutes fast"), incident history so repeat causes surface.

First three wins: one dashboard built from the warehouse in an afternoon, a metrics dictionary the whole company can read, an incident postmortem that took 20 minutes instead of a meeting.

Build notes: the validator agent gives independent re-execution of every query before anything is displayed — 71% of data teams fear hallucinated outputs reaching stakeholders (dbt, 2026), so make verification the visible differentiator. The dashboard-build skill should follow the persisted-artifact pattern so dashboards live in the customer's artifact gallery, not buried in a session.

### 5.6 `law-office` — small-firm practice support

Who it's for: solo and small firms (and a variant for in-house counsel). The economics problem: lawyers bill about 3.0 hours of an 8-hour day (38% utilization), and after realization and collection keep roughly 2.4 (Clio Legal Trends). The rest is intake, drafting, chasing, and admin. In-house, contract review averages 92 minutes per contract and 9 in 10 legal teams struggle to locate specific executed contracts (CLOC/WorldCC).

```
law-office/
├── skills/
│   ├── setup/               # practice areas, jurisdictions, fee structures, templates in
│   ├── intake/              # new-matter interview → conflict-check memo → file opening
│   ├── engagement-letter/   # from the firm's own template, scope + fee filled
│   ├── draft-assist/        # first drafts from firm templates (letters, motions shells)
│   ├── time-capture/        # reconstructs the day's billable narrative from activity
│   ├── prebill-review/      # flags write-down risks, drafts client-ready narratives
│   ├── deadline-check/      # dockets dates from documents; always double-verified
│   ├── contract-triage/     # in-house: NDA/vendor redlines against the firm playbook
│   └── matter-summary/      # status memo per matter for client updates
├── agents/
│   ├── paralegal.md         # drafting and organization; never gives legal conclusions
│   ├── conflicts-clerk.md   # runs name permutations against the matter memory
│   └── citations-checker.md # verifies every citation and date before output
└── templates/               # engagement letter, intake form, conflict memo, playbook shell
```

Connectors: DocuSign (verified), CoCounsel/Thomson Reuters for research (verified), Midpage legal research (verified), Ironclad for in-house contract search (verified), Google Drive/Box for matter files. Clio has no first-party connector in the directory as of this writing; intake and time entries export/import via CSV until one lands.

Automations: morning docket check (deadlines within 14 days, by matter), Friday unbilled-time sweep, monthly matter-status batch for active clients.

What memory learns: the conflicts index (every party name ever touched, permutations included), each client's communication preferences, the firm's actual template language, judge/opposing-counsel notes the lawyer dictates.

First three wins: an intake-to-engagement-letter run in 15 minutes, yesterday reconstructed into draft time entries, a contract redlined against the firm's own playbook.

Build notes: this folder needs the strongest guardrails in the catalog. Anthropic's own Legal marketplace (13 plugins including a legal-clinic plugin built within ABA Formal Opinion 512) is the reference for tone: assistive drafting, no legal advice, lawyer reviews everything. Deadline outputs must always carry a "verify against the court's own calendar" line — a missed statute of limitations is a malpractice event. The citations-checker agent runs on anything with a case cite.

### 5.7 `client-practice` — therapy, coaching, and mentoring

Who it's for: therapists in private practice, business/executive coaches, and mentoring program managers. The documentation load is the defining pain: roughly 35% of behavioral-health working hours go to documentation, a 30-client week produces 8+ hours of notes, and 77% of therapists report mental fatigue — the highest of any specialty surveyed (Tebra). Coaches average 12.4 active clients and their growth pressure is volume, not price (ICF, 2025). No-shows run 20–30% and SMS reminders cut them in half.

```
client-practice/
├── skills/
│   ├── setup/               # modality, note format (SOAP/DAP/session), payer mix, consent
│   ├── session-prep/        # pre-session brief: last notes, open action items, themes
│   ├── note-draft/          # dictation or bullets → structured note in the chosen format
│   ├── treatment-plan/      # plan updates on payer clocks, golden-thread consistency
│   ├── superbill/           # out-of-network statement generation
│   ├── client-progress/     # progress summary across sessions for reviews
│   ├── practice-week/       # scheduling gaps, reminder drafts, waitlist moves
│   ├── program-report/      # coaching/mentoring: engagement report for the sponsor
│   └── match-and-nudge/     # mentoring: pair matching and check-in nudges
├── agents/
│   ├── practice-assistant.md # admin only; explicitly out of clinical decision-making
│   └── records-clerk.md      # note filing, format consistency, retention rules
└── templates/               # SOAP/DAP shells, intake packet, coaching agreement,
                             # engagement report, mentoring match rubric
```

Connectors: Google Calendar (verified), Gmail (verified), Stripe/Square for payments (verified). SimplePractice and TherapyNotes have no first-party connectors; the folder is built file-first on purpose — notes draft locally, and the clinician pastes into their EHR, keeping the EHR as the system of record.

Automations: morning session-prep batch for today's calendar, Friday unfinished-notes sweep, monthly program report for coaches with corporate sponsors.

What memory learns: per-client context the practitioner chooses to store (goals, preferred language, action-item history), note-style preferences, payer documentation quirks. Client memory is namespaced per client and separable — deletable on request, exportable if the client leaves.

First three wins: today's sessions prepped in five minutes, a session note from 60 seconds of dictation, the month's sponsor report assembled from session logs.

Build notes: privacy is the product decision here. Setup asks explicitly what client information may be stored in memory and defaults to initials-only identifiers. State plainly in the README that the folder is not a HIPAA-covered EHR and PHI handling follows the practitioner's own compliance posture; that honesty is also the sales pitch to the coaching segment (no HIPAA constraint, full memory). Mental-health coaching language must stay administrative — the practice-assistant agent's definition excludes clinical judgment by construction.

### 5.8 `safety-and-compliance` — EHS, incidents, and audits

Who it's for: the safety manager (or the operations manager wearing that hat) in construction, manufacturing, logistics, and field services. The reporting gap is the headline: 90% of incidents, hazards, and near-misses go unreported, with about half of that blamed on reporting friction (Benchmark Gensuite, 2026). Over a third of organizations still run safety on spreadsheets, and 76% of EHS professionals expect AI to cut their admin burden meaningfully.

```
safety-and-compliance/
├── skills/
│   ├── setup/               # industry, applicable standards, sites, incident history in
│   ├── incident-intake/     # guided incident/near-miss capture → OSHA 301-shaped record
│   ├── osha-log/            # maintains the 300 log; 300A prep and posting reminders
│   ├── investigate/         # root-cause walk (5-why/fishbone) → CAPA entries
│   ├── capa-tracker/        # open corrective actions, owners, due dates
│   ├── inspection/          # site inspection checklists; photos → findings → actions
│   ├── toolbox-talk/        # weekly talk drafts on rotation, attendance sheet included
│   ├── training-matrix/     # who needs what by role, expirations flagged
│   └── audit-pack/          # assembles the binder: logs, talks, training, CAPAs
├── agents/
│   ├── safety-officer.md    # runs programs; deadline-literal (8-hour/24-hour rules)
│   └── compliance-checker.md# verifies recordability calls and log math
└── templates/               # 300/300A/301 shells, JHA, inspection checklists,
                             # toolbox talk library seed, CAPA register
```

Connectors: Gmail/Outlook and Slack for report intake and nudges (verified), Google Drive for the audit binder. SafetyCulture and the enterprise EHS platforms have no first-party connectors yet; the folder's file-first design is the fallback and, for the spreadsheet-third of the market, the upgrade.

Automations: weekly toolbox-talk delivery with attendance sheet, monthly CAPA aging review, the annual clock (300A certification Feb 1, posting through Apr 30, ITA e-submission window Jan 2–Mar 2) as scheduled reminders with the work pre-drafted.

What memory learns: site-specific hazards and their recurring causes, which CAPAs actually closed vs rolled, training cycles, inspector history and prior citations.

First three wins: an incident captured to a compliant record in 10 minutes from a foreman's voice note, this year's 300 log rebuilt from scattered records, next week's toolbox talk drafted with the sign-in sheet.

Build notes: recordability determinations (OSHA 300 vs first-aid-only) are consequential judgment calls — the compliance-checker agent flags every borderline case for human decision rather than deciding. Statutory deadlines (fatality 8 hours, hospitalization/amputation 24) appear verbatim in incident-intake output. This vertical has near-zero Cowork competition and high spreadsheet incumbency; it's a strong differentiation candidate.

## 6. Expansion folders

Fifteen more, specified to one paragraph each. Same anatomy, same 3-step start, same memory contract. Each is buildable to v1 in days once the flagship patterns exist.

`people-desk` (HR and hiring). Screens resumes against a scorecard, drafts offer letters, builds onboarding checklists, answers policy questions from the handbook, preps performance reviews. Recruiters spend 38% of their day on interview scheduling alone, and employers average 15 payroll corrections per pay period at ~$291 each — the folder targets both. Skills: setup, job-post, screen-batch, interview-kit, offer-draft, onboarding-plan, policy-answer, people-report. Connectors: Gusto (verified), Google Calendar, Gmail. Automations: weekly pipeline digest, day-one onboarding packet per start date. Anthropic's own HR plugin covers the enterprise HRBP; this one is built for the 40-person company where "HR" is the office manager.

`case-desk` (human services and case management). For social services agencies and nonprofit program staff: intake and eligibility screening, case-note drafting from visit dictation, service-plan updates, court-report shells, and the monthly funder outcome report. Caseworkers spend over half their time on paperwork and about 20% with clients; a mid-size nonprofit files ~100 bespoke funder reports a year. File-first (HMIS and Bonterra-class systems have no connectors); strict per-client memory namespacing like client-practice. Automations: end-of-visit note prompts, monthly outcomes assembly per funder template.

`sales-desk` (pipeline and outreach). Prospect research, call prep, CRM hygiene sweeps, follow-up drafting, weekly pipeline review pack. Reps spend 60% of time not selling; CRM data decays ~34% a year. Connectors: HubSpot (verified), Apollo and Clay (in the ecosystem as partner plugins), Gmail. Anthropic's Sales plugin and partner plugins (Apollo, Common Room) already cover parts; the folder's difference is the memory tree — deal history and lost-reason patterns persist and feed the weekly review. Automations: Monday pipeline pack, stale-deal nudges.

`support-desk` (customer service). Ticket triage rules, response drafting in the company's tone, KB article generation from resolved tickets, weekly CSAT/backlog review. 63% of consumers would switch after one bad experience; benchmark load is ~21 tickets/agent/day. Connectors: Intercom (partner plugin exists), HubSpot, Gmail, Slack. Memory learns the actual resolution playbook: every escalation the owner handles becomes a KB draft. Automations: morning queue triage, Friday KB harvest.

`storefront` (e-commerce). Listing and A+ content drafting, restock math from sales velocity, review-response batches, per-SKU margin checks, weekly ads hygiene. Shopify has 6.81M active stores; Amazon ~1.9M active sellers; only 58% are profitable in year one, with ad and shipping costs the squeeze. Connectors: Shopify (verified), Helium 10 for Amazon sellers (verified), Klaviyo, Stripe. Automations: Monday trading report (sales, margin, stock-outs, ad spend), reorder-point alerts.

`field-service` (trades and construction). Quote and estimate drafting, job scheduling notes, invoice and payment-chase sequences, change-order paperwork, lien-waiver tracking, review responses. 82% of contractors wait 30+ days for payment; industry DSO averages 83 days — the chase sequences alone justify the install. Connectors: QuickBooks (verified), Gmail, Google Calendar; Jobber/ServiceTitan lack connectors, so CSV fallbacks. Automations: morning job sheet, weekly unpaid-invoice escalation run.

`property-desk` (real estate). Listing descriptions from property facts, CMA narrative drafts, transaction checklist tracking, client nurture sequences; for property managers, owner statements and maintenance triage. 46% of Realtors already use AI-generated content but half see "no noticeable difference" — voice and workflow fit is the gap. Connectors: Gmail, Google Calendar, DocuSign (verified). Automations: new-listing content batch, transaction-deadline watch.

`table-service` (restaurants and hospitality). Weekly schedule drafting against forecasted covers, invoice and food-cost tracking from supplier PDFs, menu-engineering math, review responses, event/catering proposals. Connectors: Square (verified), Gmail. File-first for POS exports (Toast has no connector). Automations: Monday cost snapshot, daily review sweep. Thin SaaS penetration and high spreadsheet use make this a strong "no stack required" vertical.

`grants-and-giving` (nonprofit fundraising). Grant drafting from a reusable capabilities library (a foundation grant takes 15–20 hours, federal 100+; ~1 in 10 wins), same-week thank-you letters (repeat-donor retention is 43.6% vs 14.0% first-time), lapsed-donor lists, appeal drafting, board fundraising dashboards. 82% of nonprofits use AI only informally; 60% lack the expertise to assess tools. Connectors: Gmail, Google Drive; DonorPerfect/Bloomerang via CSV. Automations: weekly gift-acknowledgment run, grant-deadline calendar.

`agency-os` (client-services firms). The meta-folder for agencies, bookkeeping firms, MSPs, law firms — anyone running many clients through the same workflows: client onboarding checklists, per-client memory namespaces, status updates, scope-creep flags, the monthly report batch. Multiplies every other folder: an agency installs marketing-engine or books-and-close once, agency-os makes it per-client. Automations: Monday client-status batch, report-day orchestration.

`growth-advisor` (growth expertise and mentoring-in-a-box). The strategy folder: quarterly goal setting, a weekly accountability check-in ("you said X mattered; you spent the week on Y"), unit-economics reviews, pricing experiments, a decision-sparring skill that argues both sides before the owner commits. Built on the memory tree more than on connectors — it's the folder that reads everything the others learned. 73% of small businesses say more training and implementation resources would help them use AI (Goldman); this folder is that resource, resident. Automations: Friday accountability note, quarterly planning session.

`founder-cos` (chief of staff). Inbox triage to a daily decision list, meeting prep from memory, board-update drafting, investor-report assembly, travel and calendar logistics. Connectors: Gmail, Google Calendar, Slack, Drive (all verified). The EOD report becomes the founder's own operating log. Automations: morning brief (already in business-os) extended with a "decisions waiting on you" section, Sunday week-planning note.

`compliance-desk` (SOC 2, ISO 27001, GDPR). Control-evidence collection checklists, policy drafting and annual review cycles, vendor security-questionnaire answering from an approved answer library, audit-prep gap lists. Vanta already ships a partner plugin; this folder serves companies not yet on a compliance platform. Automations: quarterly access-review reminders, evidence-collection calendar.

`product-studio` (product and light engineering). Spec and PRD drafting, user-research synthesis, roadmap narratives, release notes, bug triage summaries. Anthropic's Product Management and Engineering plugins cover the enterprise versions well; this folder trims to the 5-person product team and wires into the shared memory tree. Connectors: Linear, Jira, Figma (all in the ecosystem). Automations: Monday roadmap digest, release-notes-on-release.

`front-desk` (general admin). The catch-all first install for the smallest businesses: inbox triage and drafting, appointment scheduling, document filing conventions, form-filling, follow-up lists. No vertical assumptions, minimal setup, the lowest-friction entry point — and its EOD reports teach the owner what a business folder is before they buy vertical ones. Connectors: Gmail or Outlook, Calendar. Automations: morning brief, EOD log.

## 7. Bundle packs

Folders are designed to compose. business-os is required in every pack; each vertical folder namespaces its memory under `_memory/<folder>/` and registers its scheduled tasks against the shared calendar so a pack never double-books the owner's attention (one morning brief, one EOD report, merged).

| Pack | Folders | Buyer |
|---|---|---|
| Main Street | business-os + front-desk + books-and-close + marketing-engine | local service business, retail |
| Practice | business-os + client-practice + books-and-close + front-desk | therapists, coaches, consultants |
| Firm | business-os + law-office + books-and-close + agency-os | solo/small law |
| Agency | business-os + agency-os + marketing-engine + sales-desk | marketing/creative agencies |
| Builder | business-os + field-service + books-and-close + safety-and-compliance | trades, construction |
| Shop | business-os + storefront + marketing-engine + support-desk | e-commerce |
| Warehouse | business-os + ops-and-erp + data-desk + safety-and-compliance | product/manufacturing SMB |
| Capital | business-os + books-and-close + cash-and-capital + growth-advisor | owners preparing to borrow or scale |
| Mission | business-os + grants-and-giving + case-desk + people-desk | nonprofits |
| HQ | business-os + founder-cos + people-desk + compliance-desk + data-desk | 20–200 person company leadership |

Distribution matches the three install paths from section 2: a public GitHub marketplace repo (one repo, every folder, packs documented in the README), direct zip downloads per pack for customers who won't touch GitHub, and org-marketplace zips for Team/Enterprise buyers who want folders pushed to every seat.

## 8. The self-evolution loop, specified

This is the mechanism that makes a folder worth more in month six than in week one. Four moving parts, all plain markdown, all owner-inspectable.

Daily log (`_memory/daily/<date>.md`). Written by the EOD skill. Fixed schema: `## Done`, `## Decisions`, `## Open loops`, `## Learned`, `## Tomorrow`. The Learned section is restricted to three source types — things the owner did, said, or explicitly approved. Claude's own inferences go in as questions ("Acme has paid at ~45 days three months running; treat as expected behavior? y/n"), not as facts.

End-of-day report (`_reports/eod-<date>.md`). The owner-facing rendering of the same day: money flags, work completed, what's waiting on the owner, tomorrow's top three. Short enough to read on a phone. This is the daily proof-of-value that keeps the schedule turned on.

Weekly retro (Friday, scheduled). Reads the week's dailies, writes `_memory/weekly/<week>.md`, and promotes: stable facts move into `business-profile.md` or `people.md`, resolved questions into `decisions.md`, and the processed dailies get archived. Promotion is shown to the owner as a diff — "here's what I want to remember permanently; edit or approve." This step is also the token-budget mechanism: session startup reads profile + people + current week only, roughly 3,000 words, never the whole history.

Profile (`business-profile.md`, capped ~2,000 words). The distillation every skill reads first. Sections: what the business is, who's who, systems of record, standing preferences, current goals, hard rules ("never email client X without approval"). The setup interview writes v1; retros keep it current; the owner can edit it in any text editor.

Failure modes and their countermeasures: memory bloat (the cap plus promotion-and-archive), wrong facts compounding (owner-approved promotion diffs; the archivist agent as sole writer), stale goals (each goal carries a revisit date; retros flag expired ones), and multi-folder collisions (per-folder namespaces; business-os owns the shared files).

## 9. Build spec and roadmap (internal)

Naming and conventions. Folder names are lowercase-hyphen nouns ≤64 chars (platform rule). Skills use verb-first names (`chase-invoices`, not `invoice-management`). Every folder ships: `setup`, at least one same-day-win skill, one report skill, and the two scheduled-task prompts. Every agent that touches money, quantities, deadlines, or citations pairs with a verifier agent. plugin.json carries explicit `version` (semver) — org-marketplace GitHub sync only auto-updates on version bumps.

Quality bar per folder before release: `claude plugin validate` passes; every skill run against three synthetic businesses (a 3-person, a 25-person, a 100-person profile); every numeric output shows its source; README written to the 3-step contract; anti-AI writing rules applied to all customer-visible prose (no folder ships copy that sounds like a press release).

Build order. Phase 1: business-os + books-and-close + marketing-engine — the memory contract plus the two highest-demand verticals (bookkeeping aspiration, marketing beachhead). Phase 2: cash-and-capital, front-desk, agency-os — the Capital and Main Street packs become sellable, and agency-os unlocks multipliers. Phase 3: client-practice, law-office, field-service, safety-and-compliance — the differentiated verticals with weak incumbent coverage. Phase 4: the rest, prioritized by pack demand.

What Anthropic already ships, and the positioning. The Knowledge Work marketplace covers horizontal enterprise functions (Finance with SOX testing, HR, Legal in-house, Data, Ops), and a Small Business plugin exists with QuickBooks/PayPal/HubSpot/DocuSign workflows. The open ground this catalog claims: vertical depth (law office vs "legal", therapy practice vs nothing, EHS vs nothing), the persistent file-based memory loop (no Anthropic plugin ships one; their Productivity plugin gestures at it), pack composition for whole-business coverage, and the SMB-without-a-stack customer served file-first. Watch the official marketplaces quarterly; when Anthropic ships a competing horizontal, the response is more vertical depth, not a feature race.

Known risks and open questions. (1) Cowork's folder-instructions/CLAUDE.md behavior isn't officially documented for local folders — the designs avoid depending on it, but re-test each release. (2) Scheduled tasks are beta; each run is a fresh session, which the memory tree is designed for, but cadence limits may change. (3) Connector gaps decide vertical viability — no Clio, no Jobber, no Toast, no SimplePractice today; every affected folder has a CSV/file-first fallback, and each gap is also a partnership target. (4) Regulated-vertical liability language (law, therapy, safety) needs one legal review pass before public distribution. (5) Monetization is out of scope for v0.1 of this catalog; the marketplace format supports free/paid mixing via private repos and org distribution.

## 10. Sources

Platform and ecosystem: Anthropic support articles on plugins ([Use plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude), [org plugin management](https://support.claude.com/en/articles/13837433-manage-plugins-for-your-organization), [directory browsing](https://support.claude.com/en/articles/14328846-browse-skills-connectors-and-plugins-in-one-directory), [projects and memory](https://support.claude.com/en/articles/14116274), [scheduled tasks](https://support.claude.com/en/articles/13854387), [Cowork get-started](https://support.claude.com/en/articles/13345190)); [Claude Code plugin docs](https://code.claude.com/docs/en/plugins) and [plugins reference](https://code.claude.com/docs/en/plugins-reference); [official plugins repo](https://github.com/anthropics/claude-plugins-official); [knowledge-work plugins repo](https://github.com/anthropics/knowledge-work-plugins); Anthropic posts: [How people are using Claude Cowork](https://claude.com/blog/how-people-are-using-claude-cowork), [Cowork best practices](https://claude.com/blog/best-practices-for-getting-started-with-claude-cowork), [Claude for Small Business](https://www.anthropic.com/news/claude-for-small-business), [Cowork plugins across the enterprise](https://claude.com/blog/cowork-plugins-across-enterprise). Connector availability verified directly against the Claude connector registry, July 16, 2026.

Market and workflow research (selected): Goldman Sachs 10,000 Small Businesses survey (Feb 2026); [Reimagine Main Street/PayPal](https://newsroom.paypal-corp.com/2025-06-10-Beyond-Efficiency-Small-Businesses-Look-to-AI-for-Competitive-Edge,-New-Survey-Shows); [Bipartisan Policy Center](https://bipartisanpolicy.org/report/small-businesses-matter-navigating-the-ai-frontier/); [SBA/Census BTOS analysis](https://advocacy.sba.gov/wp-content/uploads/2025/09/Research-Spotlight-AI-in-Business-Small-Firms-Closing-In_-092425.pdf); [QuickBooks small-business surveys](https://quickbooks.intuit.com/r/small-business-data/april-2025-survey/); [Intuit late-payments report](https://quickbooks.intuit.com/r/small-business-data/small-business-late-payments-report-2025/); [Ledge close benchmarks](https://www.ledge.co/content/month-end-close-benchmarks-for-2025); [Financial Cents workflow report](https://financial-cents.com/resources/articles/2024-report-state-of-accounting-workflow-automation/); [Fed Small Business Credit Survey](https://www.fedsmallbusiness.org/reports/survey/2025/2025-report-on-employer-firms); [SBA FY2025 lending](https://www.sba.gov/article/2025/09/30/trump-sba-delivers-record-capital-small-businesses-fy25); [Constant Contact small-business marketing](https://news.constantcontact.com/2025-09-03-The-State-of-Small-Business-Marketing-Effort-is-Up-While-Confidence-Has-Declined); [AgencyAnalytics reporting benchmarks](https://agencyanalytics.com/blog/client-reporting-benchmarks); [S&OP spreadsheet survey](https://abcsupplychain.com/sales-operations-planning-survey/); [AP statistics](https://www.docuclipper.com/blog/accounts-payable-statistics/); [Monte Carlo data-quality survey](https://montecarlo.ai/blog-data-quality-survey); [dbt State of Analytics Engineering](https://www.getdbt.com/blog/state-of-analytics-engineering-2025-summary); [Clio Legal Trends](https://www.clio.com/resources/legal-trends/benchmarks/); [Juro contract statistics](https://juro.com/learn/contract-management-statistics); [SHRM recruiting benchmarks](https://www.shrm.org/content/dam/en/shrm/research/2025-recruiting-benchmarking-report.pdf); [social-work paperwork time](https://nctinc.com/blog/how-much-time-do-social-workers-spend-on-paperwork/); [Benchmark Gensuite EHS report](https://benchmarkgensuite.com/ehs-blog/2026-ehs-benchmarking-report-insights/); [therapist documentation time](https://reframepractice.com/guides/therapist-documentation-time); [Tebra clinician survey via same]; [ICF coaching study](https://coachingfederation.org/blog/coaching-industry-continues-global-growth-with-5-34-billion-usd-revenue-new-research-reveals/); [construction payment statistics](https://www.docjoist.com/reports/construction-payment-statistics); [NAR technology survey](https://www.housingwire.com/articles/nar-2025-technology-survey-realtor-tech-usage-trends/); [Jungle Scout seller report](https://www.junglescout.com/resources/reports/amazon-seller-report-2025/); [Bloomerang donor retention](https://bloomerang.com/blog/donor-retention); [Instrumentl grant statistics](https://www.instrumentl.com/blog/grant-statistics-and-trends); [Salesforce State of Sales](https://www.salesforce.com/sales/state-of-sales/sales-statistics/); [Zendesk CX Trends](https://www.zendesk.com/newsroom/articles/2025-cx-trends-report/).

Caveats carried over from research: vendor customer counts are self-reported; loose self-report AI-adoption surveys (58–77%) and the strict Census measure (17–20%) are both cited deliberately; the marketplace-label-to-GitHub-repo mapping for Anthropic's Legal and Life Sciences marketplaces is inferred from repo names, not officially documented.




