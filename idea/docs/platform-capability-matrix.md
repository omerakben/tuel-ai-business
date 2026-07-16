# Claude Cowork platform capability matrix

Checked against official Anthropic documentation on 2026-07-16.

## Confirmed capabilities and design implications

| Area | Confirmed capability | Blueprint implication | Important limit |
|---|---|---|---|
| Cowork projects | Projects can have files, context, instructions, scheduled tasks, and project-scoped memory. | Put each operating bundle in a dedicated Project with narrow folder access. | There is no documented ordinary-folder ZIP schema or auto-loaded entrypoint filename. |
| Local folders | Claude Desktop can read and write connected local folders. Remote work reaches them through the open Desktop app. | A local business folder can hold context, inboxes, drafts, evidence, memory, and reports. | Local access stops when the desktop bridge is unavailable. |
| Folder instructions | Cowork supports global and folder instructions, and Claude can update folder instructions during a session. | Provide a copy-pasteable instruction file and require approval before changing it. | A Markdown file is not automatically the same as saved Project instructions. |
| Memory | Memory is supported inside Cowork Projects and is scoped to that Project. | Use project memory plus evidence-linked local logs. | General chat memory does not currently carry into ordinary Cowork sessions. |
| Skills | Custom skills package repeatable instructions, scripts, and references in a ZIP containing a skill folder and `SKILL.md`. | Ship focused workflow skills separately if the product later adds native skills. | A folder named `skills/` inside a working folder does not register a Skill. |
| Plugins | Plugins can bundle skills, connectors, sub-agents, hooks, and commands. Hooks and sub-agents run in Cowork. | A future role harness can graduate from a folder blueprint into a real plugin. | A role note in an ordinary folder does not register a sub-agent. |
| Connectors and MCP | Remote MCP connectors work across Claude surfaces and connect from Anthropic infrastructure. | Include a connector recommendation matrix and least-privilege setup checklist. | A recommendation file does not install, authorize, or certify a connector. Availability must be checked at setup. |
| Scheduled tasks | Scheduled tasks can run on recurring cadences and use enabled skills, plugins, connectors, and account files. | Include copy-pasteable morning, end-of-day, weekly, and month-end schedule recipes. | There is no schedule-file import. Remote schedules cannot depend on a disconnected local computer folder. |
| File creation | Claude can create and edit `.xlsx`, `.pptx`, `.docx`, `.pdf`, PNG, CSV, scripts, and other analysis outputs. | Every pack can specify artifact briefs and review checklists. | Generated regulated or consequential content still needs qualified human review. |
| Live artifacts | Cowork Desktop can create persistent local HTML dashboards that refresh from approved connectors and local files. | Packs can propose KPI, pipeline, close, risk, and operations cockpits. | Desktop-only. Refresh may reuse approved connectors without another prompt, so prefer read-only sources. |
| Enterprise controls | Team and Enterprise support organizational controls; Enterprise has more granular roles and group policy. | Add rollout, least-privilege, connector, plugin, and monitoring gates for larger organizations. | Team controls are less granular. Cowork activity is not currently in the Compliance API. |
| Monitoring | Team and Enterprise can stream Cowork prompts, tool calls, file paths, approvals, usage, and errors through OpenTelemetry. | Treat OTel as the enterprise evidence stream and local Markdown as an operating ledger. | Telemetry can itself contain sensitive prompts, parameters, emails, and paths and must be filtered. |

## Three deliverable types must stay separate

### Working-folder ZIP

Use for business-owned context, source documents, prompts, templates, logs, drafts, and reports. This library builds this type now.

### Skill ZIP

Use for one narrow, repeatable workflow with a valid `SKILL.md`, supporting references, examples, and optional reviewed scripts. Package and validate it separately.

### Plugin ZIP

Use when the product needs registered skills, commands, sub-agents, hooks, or MCP configuration. A plugin follows Anthropic's plugin structure and should receive a separate security and distribution review.

## Current healthcare boundary

Anthropic states that Cowork is not currently available in HIPAA-ready Enterprise configurations. These bundles must not be marketed or configured for PHI or BAA-covered clinical workflows. The healthcare ideas in the catalog are limited to de-identified or nonclinical administrative design research until Anthropic's availability changes and the customer's legal, security, and vendor review is complete.

## Current automation boundary

Use two modes:

1. Remote low-risk schedules for summaries and briefings that use account files or approved read-only connectors.
2. Local folder routines for daily logs and report files, run while Claude Desktop and the connected folder are available.

Never schedule unattended payments, refunds, filings, external sends, public posts, personnel decisions, record deletion, legal conclusions, clinical actions, or safety commands.

## Naming disclaimer

`00-START-HERE.md`, `bundle.json`, daily logs, approval matrices, and numbered folders in this library are product conventions. They are not Anthropic-defined Cowork protocol files.
