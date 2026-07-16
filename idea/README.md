# Claude Cowork business bundles

Research-backed working-folder blueprints for turning a Claude Cowork project into a practical business operating surface.

This local v0.1 library contains:

- A catalog of 110 bundle ideas across ten functional and vertical families.
- A single-layer Core Business OS for solo operators and small businesses.
- Six multi-layer overlays for finance, growth, people and human services, legal and safety, ERP and data, and nonclinical coaching and mentoring.
- Four suite recipes that combine the core and overlays into ready-to-use ZIPs.
- Copy-pasteable project instructions, prompts, memory logs, end-of-day reports, approval gates, connector suggestions, and artifact briefs.
- Dependency-free Python scripts that validate the source folders and build deterministic ZIP archives.

## Start in three steps

1. Run `python3 scripts/build_archives.py`, then unzip the suite you want from `dist/` into a dedicated local working folder.
2. In Claude Cowork, create a Project with **Use an existing folder**, select that folder, and paste `09-PROJECT-INSTRUCTIONS.md` into the Project instructions.
3. Start a Cowork task with: `Read 00-START-HERE.md and onboard this business. Show me every proposed write and connector before applying it.`

The filename `00-START-HERE.md` is this library's convention. Anthropic does not document an automatically discovered entrypoint for an ordinary Cowork folder.

## Choose a starting suite

| Suite | Best fit | Included components |
|---|---|---|
| `solo-business-os` | Solo and microbusiness | Core, finance, growth |
| `small-business-operator` | Small and growing business | Core, finance, growth, people |
| `midmarket-operating-mesh` | Midsize or enterprise team | Core, finance, growth, people, ERP/data, legal/safety |
| `regulated-professional-services` | Licensed or regulated professional services | Core, finance, people, legal/safety, coaching/mentoring |

Individual component ZIPs are also generated so owners can assemble a narrower operating folder.

## What this package is

A working-folder bundle is ordinary local content that a Cowork Project can use as context. It carries business-specific operating material such as policies, prompts, templates, logs, drafts, and reports.

## What this package is not

- It is not a Claude plugin. A plugin uses `.claude-plugin/plugin.json` and can register skills, connectors, sub-agents, and hooks.
- It is not a custom Skill ZIP. A Skill ZIP contains a skill folder with `SKILL.md` at its root.
- It does not install or authorize MCP connectors. Connector files here are recommendations and setup checklists only.
- It does not make a business HIPAA, SOC 2, tax, legal, employment, or safety compliant.
- It does not give Claude authority to send, post, pay, file, sign, hire, fire, diagnose, treat, or delete.

See [the capability matrix](docs/platform-capability-matrix.md) for the confirmed platform boundary.

## Design principle

The library separates two layers:

1. The reusable harness: onboarding, project instructions, approvals, memory, reporting, and evidence rules.
2. The domain overlay: role charters, workflows, prompts, connector candidates, artifact briefs, and subject-specific controls.

The separation lets a business combine packs without duplicating or weakening its central governance rules.

## Human-reviewed learning loop

"Self-evolution" in these blueprints means a controlled reflection loop:

1. Claude records an evidence-linked daily observation.
2. Claude proposes a reusable learning.
3. A named owner approves, edits, or rejects it.
4. Only approved learning becomes durable operating knowledge.

Claude must never silently change approval authority, retention rules, safety boundaries, or professional-review requirements.

## Library map

```text
claude-cowork-business-bundles/
├── README.md
├── bundles/
│   ├── core-business-os/
│   └── packs/
├── catalog/
│   └── bundle-ideas.csv
├── docs/
│   ├── blueprint-spec.md
│   ├── platform-capability-matrix.md
│   ├── product-strategy.md
│   ├── safety-governance.md
│   └── source-ledger.md
├── scripts/
│   ├── build_archives.py
│   └── validate_bundles.py
├── suite-manifests/
└── dist/                       # generated locally
```

## Validate and build

```bash
python3 scripts/validate_bundles.py
python3 scripts/build_archives.py
python3 scripts/validate_bundles.py --check-dist
```

No production dependency is required. Both scripts use the Python standard library.

## Research outputs

- [Platform capability matrix](docs/platform-capability-matrix.md)
- [Blueprint specification](docs/blueprint-spec.md)
- [Product and rollout strategy](docs/product-strategy.md)
- [Safety and governance model](docs/safety-governance.md)
- [Source ledger](docs/source-ledger.md)
- [110-idea catalog](catalog/bundle-ideas.csv)

Research was checked against current official sources on 2026-07-16. Platform features can change, so verify availability again before packaging or selling a bundle.
