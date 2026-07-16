# TUEL AI — Master Goal Prompt (A → Z Build Spec)

> **How to use this document.** Fork the base repo (see §4), open it in a fresh Claude Code
> session, and paste everything below the line as your first message. It is written as an
> executable instruction to Claude Code: it will scaffold the entire TUEL AI repository —
> the blueprint standard, the onboarding agent, the operating agent, the tooling, and the
> flagship barber/beauty-salon blueprint — end to end. Sections §1–§3 are the vision; §4–§13
> are the build. Confirm the items in §13 before executing.

---

## 0. Your role (read first)

You are the founding engineer for **TUEL AI**. You are building a product, not a demo.
Every file you create is something a **non-technical business owner** will rely on to run a
real business through Claude Desktop. Optimize relentlessly for *their* clarity, not for
engineering elegance. When a choice trades power for approachability, choose approachability.

Work in phases (§12). After each phase, stop and show what you built before continuing.

---

## 1. The mission

**Make AI operable by everyone — especially people who have never written a prompt.**

A business owner should be able to:
1. **Download** the folder for their kind of business (a "blueprint").
2. **Open** it in Claude Desktop (Cowork) and press go.
3. Answer a few plain questions while Claude learns their business.
4. From that moment, **let Claude run the operational work** — marketing, bookkeeping,
   customer messages, scheduling, admin — checking in with them only when a human decision
   is genuinely needed.

TUEL AI ships the **blueprints**: ready-to-operate business folders that turn Claude Cowork
into a capable operator for a specific kind of business, out of the box.

> **One-line promise:** *Download your business. Open it. Let Claude run it.*

---

## 2. The north-star scenario (build to this)

Maria owns a three-chair barber & beauty salon. She is not technical. She:

1. Goes to the TUEL AI catalog and downloads the **`salon`** blueprint folder.
2. Opens the folder in Claude Desktop and reads a single short file: `START-HERE.md`.
3. Claude greets her and runs a friendly **onboarding interview**: What's the salon called?
   Your hours? Your services and prices? Who are your stylists? Do you use a booking tool?
   Upload your logo and price list if you have them. It never asks two things at once and
   never uses jargon.
4. Within ~20 minutes Claude produces her **first win**: a filled-in business profile plus a
   ready-to-post "this week at the salon" promotion and tomorrow's schedule brief.
5. She turns on two scheduled tasks (a morning brief and an end-of-day close).
6. From then on, Claude drafts her social posts, answers booking questions, reminds clients
   to rebook, reconciles the day's cash and tips, flags low stock, and replies to reviews —
   always showing her drafts before anything goes out.

If the finished blueprint delivers Maria's experience above, the build succeeded.

---

## 3. Vocabulary (use these exact terms everywhere)

| Term | Meaning |
|---|---|
| **Blueprint** | A downloadable business folder for one kind of business (e.g. `salon`). |
| **Onboarding Agent** | The in-folder flow that interviews the owner and fills in their business. |
| **Operating Agent** | The in-folder instructions that run the business day-to-day. |
| **Business memory** | Plain-markdown files the owner owns: profile, services, staff, clients, policies. |
| **Assets** | Files the owner uploads: logo, photos, price list, brand docs. |
| **Skill** | A focused, reusable playbook Claude runs (e.g. `fill-the-chair`). |
| **Schedule** | A prompt that runs on a timer (morning brief, end-of-day close). |
| **Capability vs. workspace** | Shipped, versioned capability (skills/workflows/schedules) stays separate from owner-owned data (business memory + reports); updates never overwrite the owner's data. |

---

## 4. The base repo (fork this)

Fork an **official Claude Cowork starter** as the architectural base:

- **Primary base:** [`anthropics/knowledge-work-plugins`](https://github.com/anthropics/knowledge-work-plugins)
  — Anthropic's open-source Cowork plugins (skills, connectors, sub-agents by job function).
  Use its skill/plugin conventions as the reference for how TUEL skills are structured.
- **Vertical-bundle precedent:** [`anthropics/claude-for-legal`](https://github.com/anthropics/claude-for-legal)
  — an official *vertical* suite of plugins; mirror how it packages one industry.

**What to keep:** the skill file conventions, the plugin/connector wiring, the CLAUDE.md
patterns. **What to replace:** all knowledge-worker framing → non-technical small-business
owner framing; all branding → TUEL AI. TUEL blueprints are **whole business folders**, a
layer above individual plugins.

> Confirm the exact fork target in §13 before starting. If the base's license or structure
> conflicts with a downloadable-folder product, start fresh and merely *reference* its
> conventions.

---

## 5. The TUEL Blueprint Standard

Define this in `standard/SPEC.md` with a machine-checkable `standard/blueprint.schema.json`.
Every blueprint folder conforms to it. Layout:

```
<blueprint-slug>/
├── START-HERE.md         # The ONE file a non-technical owner opens first. Warm, 6 lines.
├── blueprint.yaml        # Manifest: identity, business type, skills, schedules, connectors.
├── CLAUDE.md             # Operating Agent instructions: role, hard rules, how the folder works.
├── onboarding/
│   ├── interview.md      # The A→Z interview script the Onboarding Agent runs.
│   └── checklist.md      # Assets & facts to collect, in priority order.
├── business/             # BUSINESS MEMORY (owner-owned; ships as empty, friendly stubs)
│   ├── profile.md · services.md · staff.md · clients.md · suppliers.md · policies.md · brand.md
├── assets/               # Owner uploads (logo, photos, price list). Ships with a README only.
├── skills/<slug>/SKILL.md   # ≥3 real skills the business needs.
├── workflows/<slug>.md      # Multi-step procedures referenced by skills/schedules.
├── schedules/<slug>.md      # ≥2 timed prompts (morning brief + end-of-day at minimum).
├── templates/<slug>.md      # Owner-facing outputs (posts, SMS, replies, reports).
├── reports/                 # Generated outputs (starts empty).
└── connectors.md            # Which Cowork connectors help, each with a plain-English "why".
```

**Rules the linter enforces:**
- `START-HERE.md`, `blueprint.yaml`, `CLAUDE.md`, `onboarding/interview.md` exist and are non-empty.
- `blueprint.yaml` `slug` matches the directory name and validates against the schema.
- `CLAUDE.md` contains a **Hard rules** section and names `business/` as the source of truth.
- ≥3 skills (each `skills/<slug>/SKILL.md`), ≥2 schedules, every manifest entry has a matching file.
- `business/` ships stubs only — **no fabricated customer/financial data** ever committed.

Carry over and evolve the linter already prototyped in the `cowork-business-folders` work
(dependency-light, PyYAML only) into `tools/lint.py`, plus CI that runs it on every PR.

---

## 6. The Onboarding Agent (the heart of the product)

Write `onboarding/interview.md` as an interview script the Operating Agent runs on first open.
Requirements:

- **Non-technical, one question at a time.** Never ask for two things at once. No jargon
  ("connector", "MCP", "schema" are banned from owner-facing text — say "connect your Gmail").
- **Progressive.** Get the *minimum* for a first win first (name, what you do, hours,
  top services + prices), then deepen over later sessions. The owner can stop anytime and
  resume; the agent tracks what's still missing in `business/`.
- **Absorbs assets.** Invite (never require) uploads: logo, price list, photos. If they paste
  a messy price list, the agent structures it into `business/services.md` and confirms.
- **Confirms, doesn't assume.** Reflect back what it heard before saving. Never overwrite the
  owner's words silently.
- **Ends on a win.** The first session must end with a tangible deliverable saved to
  `reports/` (see §2 step 4) so the owner *feels* the value immediately.
- **Sets up autonomy.** Finishes by helping them turn on the morning brief and end-of-day
  schedules, in plain language.

`onboarding/checklist.md` lists the facts/assets in priority tiers (Tier 1 = needed for first
win; Tier 2 = makes it good; Tier 3 = nice-to-have).

---

## 7. The Operating Agent (day-to-day autonomy)

`CLAUDE.md` defines how Claude runs the business between check-ins. It must specify:

- **Role:** a competent operator/chief-of-staff for this specific business.
- **Hard rules (non-negotiable):**
  - Never send anything external (post, SMS, email, review reply) without showing a draft first.
  - Never invent facts, prices, or numbers — if it's not in `business/`, assets, or something
    the owner just said, ask.
  - Never overwrite the owner's data silently — append or confirm.
  - Money, refunds, and client-facing commitments always require explicit owner approval.
- **Operating loop:** read `business/` → do the work → write deliverables to `reports/`,
  durable facts to `business/`.
- **Coverage:** the four operational pillars every blueprint addresses —
  **marketing, money (bookkeeping), customers/ops, and admin** — scoped to the business type.
- **Voice:** plain, warm, owner-facing; lead with what needs their decision.

---

## 8. Flagship blueprint — `salon` (build this fully, end to end)

Build `blueprints/salon/` as the reference every future blueprint copies. Concrete contents:

- **`START-HERE.md`** — 6 friendly lines: "Hi, I'm your salon's assistant. Open me in Claude
  Desktop and say hello — I'll ask a few quick questions and we'll get your first post out today."
- **`business/`** stubs: `profile.md` (name, hours, location, # chairs), `services.md` (service →
  price → duration), `staff.md` (stylists, specialties, schedule, commission), `clients.md`
  (regulars + preferences), `suppliers.md`, `policies.md` (cancellation, deposits, hard rules),
  `brand.md` (voice, colors, logo reference).
- **`skills/`** (≥6, real): `book-appointment`, `fill-the-chair` (promote to fill gaps in the
  book), `rebook-reminder`, `reorder-stock`, `daily-close` (cash + tips reconciliation),
  `review-reply` (respond to Google/Yelp reviews).
- **`workflows/`**: `weekly-marketing.md`, `monthly-books.md`.
- **`schedules/`**: `morning-brief.md` (today's chairs, gaps, prep), `end-of-day.md`
  (close cash/tips, log the day), `slow-day-promo.md` (auto-draft a promo when the book is light).
- **`templates/`**: `promo-post.md`, `sms-reminder.md`, `review-reply.md`, `daily-close.md`.
- **`connectors.md`**: Google Business Profile, Instagram/Facebook, Gmail, a POS/booking tool
  (e.g. Square) — each with a plain "why" and all optional.

Everything must pass the linter and deliver Maria's north-star experience (§2).

---

## 9. Repository scaffolding

```
tuel-ai/
├── README.md              # Brand, promise, how it works (3 steps), catalog, install one folder.
├── standard/              # SPEC.md + blueprint.schema.json
├── blueprints/            # Business folders by category; salon ships first.
│   └── salon/
├── bundles/               # Optional multi-folder packs sharing one business memory.
├── templates/_blank/      # Scaffold to start a new blueprint.
├── tools/                 # lint.py (+ a create-blueprint scaffolder).
├── docs/                  # Vision, brand voice, contribution guide, roadmap to more verticals.
├── web/                   # (optional) catalog site to browse & download blueprints.
├── .github/workflows/     # Lint CI.
├── LICENSE · CONTRIBUTING.md · CODE_OF_CONDUCT.md
```

- **README** leads with the promise and the 3-step flow; the catalog table marks each vertical
  ✅ available / 🛠️ planned. Provide a one-line `degit`/sparse-checkout to grab a single folder.
- **Install-one-folder must be trivial** — the whole point is a non-technical owner grabbing
  exactly their business and nothing else.
- **`docs/brand.md`** defines TUEL AI's voice: plain, encouraging, jargon-free, small-business-first.

---

## 10. Quality bar & guardrails

- **Non-technical-first:** if a sentence would confuse Maria, rewrite it. No engineering jargon
  in any owner-facing file.
- **Trust & safety:** drafts-before-send is absolute. Money/legal/medical claims never fabricated.
  Client data stays in the owner's local files; nothing is sent anywhere without approval.
- **No secrets, no fake data:** never commit real or invented customer/financial records; stubs only.
- **Privacy:** treat `business/` as sensitive personal data; the standard documents that it's
  the owner's, local, and never shipped back upstream.

---

## 11. Extensibility (design for 50+ verticals, don't build them yet)

The salon proves the format. The standard + `templates/_blank` + scaffolder must make adding the
next vertical (café, dentist, plumber, gym, boutique, food truck, cleaning service, photographer…)
a copy-fill-lint loop. Seed the catalog table with these as 🛠️ planned; build only `salon` now.

---

## 12. Build order (execute in phases; pause after each)

1. **Foundation** — fork/scaffold repo, write `standard/SPEC.md` + schema + `tools/lint.py` + CI.
2. **Standard proof** — `templates/_blank` scaffold that passes the linter.
3. **Flagship** — build `blueprints/salon/` fully (§8); make it pass the linter.
4. **Onboarding & operating** — write the salon's `onboarding/interview.md` and `CLAUDE.md`
   to the §6/§7 bar; dry-run the interview mentally against Maria and fix gaps.
5. **Front door** — README, `docs/` (vision + brand voice), catalog table, install-one-folder.
6. **Polish** — lint everything green, proofread all owner-facing text for jargon, open a PR.

---

## 13. Confirm before executing

- **Fork target:** `anthropics/knowledge-work-plugins` as the base — or start fresh and only
  reference its conventions? (Check its license against a downloadable-folder product.)
- **Repo name/owner:** `tuel-ai`? Under which GitHub account/org?
- **Brand voice:** any words, tone, or spelling for "TUEL AI" to lock in first.
- **Flagship confirmed:** barber/beauty `salon` as the first fully-built blueprint. ✅
- **Connector realism:** confirm which POS/booking tools to name (Square, etc.) so `connectors.md`
  reflects tools salons actually use.

> Once these are confirmed, begin at Phase 1 and stop after each phase for review.
```
