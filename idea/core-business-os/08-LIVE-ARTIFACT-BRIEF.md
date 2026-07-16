# Live artifact brief

Cowork Desktop can create persistent local dashboards that refresh from approved connectors or local files. Treat connector refresh as ongoing access, not a one-time read.

## Candidate artifact

- Name: Business pulse cockpit
- Audience: Owner and approved operators
- Decision supported: What needs attention now?
- Sources: [Complete after connector review]
- Refresh mode: manual first
- Write-capable connectors: none

## Required views

1. Today's three outcomes.
2. Cash and receivables signal from approved non-sensitive summary data.
3. Sales or demand trend with the metric definition.
4. Customer or service exceptions.
5. Deadlines and commitments.
6. Approvals waiting.
7. Data-freshness and source-health panel.

## Quality rules

- Show source and refresh time for every metric.
- Mark missing or stale data instead of estimating it.
- Separate facts, calculations, and recommendations.
- Provide accessible labels and keyboard-friendly controls.
- Do not include restricted data.
- Use read-only connectors where possible.
- Require owner approval before adding a source or changing scope.

## Build prompt

```text
Create a live artifact only after this brief and every source are approved. Start from sample or redacted data. Include a visible source-and-freshness panel, missing-data states, metric definitions, and a manual refresh. Use no write-capable connector. Show the proposed data flow before building.
```
