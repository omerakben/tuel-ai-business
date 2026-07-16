# Business bundle blueprint specification

Version 0.1.0. This is a repository convention, not an Anthropic standard.

## Goals

- Onboard an owner in three steps.
- Keep business facts separate from generic workflow instructions.
- Compose functional packs without file collisions.
- Default every consequential action to human review.
- Produce evidence-linked daily memory and end-of-day reports.
- Allow a folder blueprint to graduate later into separately packaged Skills or plugins.

## Component model

Every suite begins with `core-business-os`. Domain packs mount into distinct numbered folders.

```text
business-project/
├── 00-START-HERE.md
├── 01-BUSINESS-CONTEXT.md
├── 02-APPROVAL-POLICY.md
├── 03-OPERATING-RHYTHM.md
├── 04-TOOLS-AND-PLUGINS.md
├── 05-PROMPT-LIBRARY.md
├── 06-DAILY-MEMORY.md
├── 07-END-OF-DAY-REPORT.md
├── 08-LIVE-ARTIFACT-BRIEF.md
├── 09-PROJECT-INSTRUCTIONS.md
├── 10-FINANCE-BACK-OFFICE/
├── 20-GROWTH-CUSTOMER/
├── 30-PEOPLE-HUMAN-SERVICES/
├── 40-LEGAL-RISK-SAFETY/
├── 50-ERP-DATA-OPERATIONS/
├── 60-COACHING-MENTORING/
└── _bundle/
```

## Single-layer layout

Use the Core Business OS by itself for a solo owner or microbusiness. Its nine numbered Markdown files keep navigation visible and simple.

Strengths:

- Fast onboarding.
- Low cognitive overhead.
- Easy manual backup.
- Suitable for draft-first, owner-reviewed work.

Tradeoff:

- It should not hold multiple clients, employee cases, legal matters, entities, or regulated programs in one shared context.

## Multi-layer layout

Use overlays when a business has departments, specialists, multiple work queues, or higher control needs.

Each overlay uses:

```text
NN-DOMAIN/
├── 00-PACK-GUIDE.md
├── 10-ROLES/
├── 20-WORKFLOWS/
├── 30-PROMPTS/
├── 40-INTEGRATIONS/
├── 50-TEMPLATES/
└── 90-CONTROLS/
```

For enterprise or regulated deployment, partition sensitive work further:

```text
business-unit/
  region/
    legal-entity/
      process-or-matter/
        inputs/
        work-in-progress/
        approvals/
        outputs/
        evidence/
```

Do not combine unrelated clients, matters, employee cases, health records, coaching narratives, or legal entities merely for convenience.

## `bundle.json`

Every source component has a manifest for this library's validator and ZIP builder.

Required fields:

```json
{
  "schema_version": "1.0",
  "id": "finance-back-office",
  "kind": "cowork-project-overlay",
  "title": "Finance and back office",
  "version": "0.1.0",
  "layout": "multi-layer",
  "entrypoint": "10-FINANCE-BACK-OFFICE/00-PACK-GUIDE.md",
  "mount": "10-FINANCE-BACK-OFFICE",
  "requires": ["core-business-os"],
  "risk": "high",
  "recommended_official_plugins": ["small-business", "finance"]
}
```

The manifest helps local tooling. Cowork does not automatically interpret it.

## Common role lenses

- Operator: owns intake, routing, status, and handoff.
- Subject-matter analyst: performs domain analysis inside stated boundaries.
- Artifact builder: produces the spreadsheet, document, presentation, PDF, or dashboard.
- Evidence verifier: checks sources, calculations, dates, and completeness separately from the builder.
- Approval router: packages the decision and sends it to the named human without deciding for them.
- Memory curator: proposes evidence-linked learnings and promotes none without approval.

In an ordinary folder these are role charters, not registered Claude sub-agents. A future plugin implementation can turn selected roles into real sub-agents.

## Common workflow contract

Every consequential workflow follows:

```text
intake -> classify -> gather approved evidence -> draft -> verify -> request approval -> execute only if authorized -> record evidence -> propose learning
```

Required output fields:

- Request and scope.
- Sources and timestamps.
- Assumptions and missing information.
- Draft or recommendation.
- Independent verification result.
- Risk level and required approver.
- Final decision owner.
- Evidence path or external record identifier.
- Proposed learning and review date.

## Artifact contract

Every artifact brief states:

- Audience and decision supported.
- Source-of-truth inputs.
- Required sections or sheets.
- Calculations and assumptions.
- Accessibility and brand requirements.
- Reviewer and approval level.
- Output filename and evidence path.
- Freshness date.

Spreadsheets must expose formulas and assumptions. Reports must distinguish facts, calculations, and recommendations. Presentations must cite evidence in speaker notes or an appendix. Dashboards must identify refresh time and connector scope.

## Connector recommendation contract

Every recommendation is labeled:

- `confirmed-official-example`: present in current Anthropic documentation or an official Anthropic plugin.
- `candidate-remote-mcp`: verify current directory availability, vendor ownership, public reachability, OAuth scopes, and licensing.
- `local-or-export-fallback`: use a narrowly scoped local file or reviewed export instead of a connector.

Default to read-only scopes. A suggestion never counts as installation, authorization, security review, or compliance approval.

## Memory contract

Daily observations use:

```yaml
date:
scope:
completed:
decisions:
decision_owner:
open_risks:
exceptions:
metrics:
evidence_links:
proposed_learning:
confidence:
sensitivity:
retention_class:
review_by:
```

Durable knowledge additionally requires an owner, source, effective date, confidence, review date, and explicit approval state.

## Versioning

- Increment the component `version` for material workflow or control changes.
- Rebuild archives after every source change.
- Keep generated SHA-256 hashes with the archives.
- Do not silently change an installed customer's approval or retention policy during an upgrade.
