# Tools, plugins, and connector plan

Recommendations here do not install or authorize anything. Verify the current Claude directory, vendor identity, licensing, data route, scopes, and admin policy during setup.

## Official plugin starting points

Anthropic's official knowledge-work repository includes patterns for productivity, small business, finance, sales, customer support, marketing, human resources, operations, legal, data, product management, engineering, design, enterprise search, and bio-research.

For a small owner, start by evaluating:

1. `productivity` for calendars, tasks, and daily work.
2. `small-business` for cross-functional owner workflows.
3. One domain plugin only after the first workflow proves useful.

Do not copy plugin content into this folder. Install or customize official plugins through Claude's supported plugin surface.

## Connector readiness card

Complete this for every proposed connector:

- Business outcome unlocked:
- Provider and official documentation:
- Current Claude directory status:
- Remote MCP, plugin-local MCP, or file export:
- Read tools required:
- Write tools required:
- OAuth scopes requested:
- Data classes exposed:
- Public-internet data route:
- Retention and residency concerns:
- Accountable owner:
- Test dataset:
- Rollback or disconnect method:
- Decision: rejected, pilot, approved-read, approved-write
- Review date:

## Default order

1. Connector-free sample or pasted data.
2. Narrow reviewed export.
3. One read-only connector.
4. A write-capable connector only when the reversible business value justifies it.

## Confirmed official examples

Current Anthropic documentation and official plugins show examples including Google Workspace, Microsoft 365, Slack, Notion, Asana, Linear, Jira, Monday, ClickUp, QuickBooks, PayPal, HubSpot, Canva, DocuSign, Stripe, Square, Snowflake, Databricks, and BigQuery.

This list is evidence of official examples, not a guarantee that every connector is available for every plan, region, organization, or date.

## Local and unsupported systems

For an ERP, database, desktop application, or niche SaaS without a reviewed remote connector:

- Prefer a narrowly scoped read-only export for the first pilot.
- Validate field definitions, completeness, and freshness.
- Do not invent a remote MCP URL or API behavior.
- If a custom connector is later built, treat it as a separate security and vendor-review project.
