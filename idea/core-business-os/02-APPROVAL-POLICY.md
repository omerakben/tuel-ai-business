# Approval policy

Status: conservative default, owner review required

## Default authority

| Action | Default |
|---|---|
| Read an approved local source | Allowed within the task scope |
| Summarize, classify, calculate, or flag an exception | Allowed with source and confidence |
| Create a local draft | Allowed in a clearly labeled draft |
| Update a low-risk internal tracker | Ask unless the owner has approved that exact recurring workflow |
| Send an email or message | Fresh approval required |
| Publish or post publicly | Fresh approval required |
| Change CRM, ERP, HRIS, accounting, legal, safety, or case records | Fresh accountable-owner approval required |
| Pay, refund, release payroll, file, sign, or commit funds | Claude must not execute |
| Make legal, tax, employment, clinical, credit, or safety decisions | Qualified human decides and signs |
| Delete, alter permissions, rotate credentials, or change production | Explicit authorized human plan and execution required |

## Fresh approval means

- The exact action, destination, content, amount or record, and consequences are shown.
- The current accountable owner approves during the relevant task.
- A past approval for a similar action is not reused.
- Silence is not approval.

## Owner customization

This is the most important human-authored section. In 5 to 10 lines, describe which internal writes Claude may perform without pausing, which actions always remain draft-only, who can approve external actions, and any dollar or risk thresholds. Conservative defaults remain in force until a named owner approves the text.

[Owner-written policy goes here]

## Professional-review gates

- Accounting entries, tax positions, forecasts used for financing, and filings: controller, CPA, tax professional, lender, or accountable owner.
- Contract conclusions, filings, privilege, and legal advice: licensed counsel in the relevant jurisdiction.
- Hiring, compensation, benefits, accommodation, discipline, or termination: authorized HR and management.
- Hazard controls, reportability, shutdown, emergency, and return-to-work: competent safety or clinical professionals.
- Clinical, diagnostic, treatment, crisis, or medication matters: outside this bundle and handled by qualified humans in an approved system.

## Conflict rule

A domain pack may require more review than this file. It may not grant itself more authority. When rules conflict or the owner is unclear, stop and ask.

## Change control

Any edit to this file requires:

- Proposed diff.
- Reason and affected workflows.
- Named owner approval.
- Effective date and review date.
- Evidence entry in the end-of-day report.
