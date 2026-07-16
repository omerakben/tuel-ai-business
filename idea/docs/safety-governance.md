# Safety and governance model

These blueprints are operational aids, not professional advice or compliance certifications.

## Action levels

| Level | Claude may do | Required boundary |
|---|---|---|
| A: Observe | Read approved sources, classify, extract, reconcile, summarize, calculate, and flag exceptions. | Source links, confidence, timestamp, narrow folder or connector scope. |
| B: Draft | Create local drafts, checklists, dashboards, proposed entries, and recommendations. | Save only to a draft or review queue; no external action. |
| C: Low-risk internal write | Update a non-sensitive tracker or reviewed knowledge record. | Prior workflow authorization, reversible change, version history, named owner. |
| D: Consequential action | Send externally, publish, pay, refund, file, sign, change a customer record, or make a commitment. | Fresh approval from the accountable human for that exact action. |
| E: Licensed or executive judgment | Decide a legal position, tax treatment, clinical issue, safety determination, credit decision, public disclosure, or risk acceptance. | Qualified human makes and signs the decision. Claude may prepare evidence only. |
| F: Destructive or security-sensitive | Delete, rotate credentials, grant access, change production, run security testing, or make an irreversible edit. | Explicit scope, backup, rollback, audit evidence, and authorized human execution. |

## Never autonomous

- Payments, bank transfers, refunds, payroll release, financing commitments, or tax filing.
- Hiring, ranking, rejection, promotion, compensation, discipline, benefit, leave, or termination decisions.
- Legal advice, contract execution, court filing, privilege waiver, or final regulatory interpretation.
- Diagnosis, treatment, crisis assessment, medication guidance, clinical documentation, or safety-to-work decisions.
- Safety shutdowns, emergency commands, or regulatory incident classifications.
- Credit, insurance, eligibility, or public-company materiality decisions.
- Public posting, mass communication, or binding customer promises.
- Credential changes, access grants, production mutations, or penetration testing.
- Destruction of records, evidence, legal-hold material, or approved memory.
- Silent changes to role authority, approval rules, data classification, retention, or escalation policy.

## Default connector policy

1. Start with no connectors and prove value from a sample or narrowly scoped export.
2. Add one read-only connector for the highest-value workflow.
3. Review provider identity, OAuth scopes, data route, retention, and tool behavior.
4. Test against non-sensitive data.
5. Require per-task approval for write-capable tools.
6. Reassess after vendor, plugin, MCP, or organizational changes.

Do not use computer control for banking, healthcare portals, privileged legal systems, production administration, or other sensitive interfaces.

## Data classification

| Class | Examples | Default handling |
|---|---|---|
| Public | Published website content, approved public collateral | May be used with normal citation rules. |
| Internal | SOPs, ordinary plans, non-sensitive metrics | Dedicated Project and approved connectors. |
| Confidential | Customer data, pricing, vendor terms, employee operational data | Least privilege, explicit purpose, access review, no general memory. |
| Restricted | Credentials, bank data, SSNs, payroll details, PHI, privileged legal material, intimate coaching notes | Exclude from general Cowork folders unless a separately approved environment and policy explicitly permit it. |

## Regulated-domain boundaries

### Finance and accounting

Claude may organize, reconcile, calculate scenarios, and prepare review packages. A bookkeeper, controller, CPA, tax professional, lender, or accountable owner reviews entries, filings, funding statements, and decisions.

### Legal

Claude may extract clauses, compare approved playbooks, build chronologies, and prepare issue lists. Jurisdiction-specific conclusions, privilege decisions, filings, signatures, and advice remain with licensed counsel.

### Employment and human services

Claude may coordinate intake, documents, schedules, training, and policy lookup. It must not independently rank or decide employment, benefits, accommodation, discipline, or eligibility outcomes.

### Health and mental health

Cowork is not currently available under Anthropic's HIPAA-ready Enterprise configuration. Do not process PHI in these bundles. Coaching and mentoring packs are nonclinical and exclude diagnosis, treatment, crisis response, medication, and intimate narrative storage.

### Occupational safety

Claude may organize approved procedures, inspections, training, incidents, and evidence. Competent humans determine hazards, controls, reportability, emergency actions, and return-to-work decisions.

## Memory promotion gate

Daily logs are observations, not business truth.

To become approved knowledge, a proposed learning must have:

- A source and evidence path.
- A named owner.
- A confidence level.
- An effective date.
- A review date.
- A sensitivity and retention class.
- Explicit status: approved, revised, rejected, or superseded.

Never put secrets, bank details, SSNs, raw PHI, privileged legal material, individual HR case content, or intimate coaching narratives into a shared memory log.

## Enterprise monitoring note

Local Markdown ledgers support day-to-day evidence, but they are not a substitute for an enterprise audit log. Anthropic currently documents OpenTelemetry monitoring for Team and Enterprise Cowork activity and also states that Cowork is not captured in the Compliance API. Telemetry can include sensitive prompts, tool parameters, emails, and file paths, so filter and protect it at the collector.
