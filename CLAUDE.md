# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Business-planning and product-design workspace for TUEL AI: downloadable "business folder" products that turn Claude Cowork/Desktop into an operator for a specific small business. Everything here is markdown, CSV, and JSON — there is no application code, no build system, and no tests.

The README inside `idea/` describes a target library layout with `scripts/validate_bundles.py`, `scripts/build_archives.py`, `bundles/packs/`, `suite-manifests/`, and `dist/`. None of those exist in this repo yet. Do not try to run those commands; treat them as the planned structure the docs are specifying.

## Repository map

- `TUELAImastergoalprompt.md` — the A→Z build spec for the eventual `tuel-ai` product repo (blueprint standard, onboarding agent, operating agent, flagship `salon` blueprint). Written to be executed in a fresh repo forked from `anthropics/knowledge-work-plugins`, not in this one. Defines the canonical vocabulary: blueprint, onboarding agent, operating agent, business memory, skill, schedule.
- `idea/` — the "Claude Cowork business bundles" v0.1 research library:
  - `docs/platform-capability-matrix.md` — ground truth for what Cowork can and cannot do, checked against Anthropic docs 2026-07-16. Consult this before making any platform claim.
  - `docs/blueprint-spec.md` — the bundle format: numbered-file layout, `bundle.json` manifest, role lenses, workflow/artifact/connector/memory contracts, versioning rules.
  - `docs/safety-governance.md` — action levels A–F, the never-autonomous list, data classification, regulated-domain boundaries, memory promotion gate.
  - `docs/product-strategy.md` — positioning, 15-product lineup, four build phases (folders → skills → plugins → verticals).
  - `docs/source-ledger.md` — every external claim's source. Platform claims cite Anthropic; risk taxonomies cite government/standards bodies.
  - `core-business-os/` — the single-layer reference bundle: nine numbered files (`00-START-HERE.md` … `09-PROJECT-INSTRUCTIONS.md`) plus `bundle.json`. This is the pattern every other bundle copies.
  - `catalog/bundle-ideas.csv` — 110 product ideas (number, slug, family, tiers, primary job).
  - `cowork-business-folders-catalog.md` — an earlier catalog + build spec combining customer-facing copy with internal build notes.

## One unresolved design tension

The documents disagree on packaging. `cowork-business-folders-catalog.md` says every business folder is a Claude plugin (`.claude-plugin/plugin.json`, skills, agents, hooks). `idea/README.md`, `docs/platform-capability-matrix.md`, and `core-business-os/00-START-HERE.md` say the opposite: bundles are ordinary working folders, not plugins, not Skill ZIPs, and a `skills/` directory inside a folder registers nothing. The capability matrix treats working-folder ZIP, Skill ZIP, and plugin ZIP as three deliverable types that must stay separate. When editing or extending, follow the working-folder framing (it is the position of the newer `docs/` set) and do not blur the three package types — or ask which framing applies.

## Rules the content itself enforces

These come from the specs and apply to any bundle or blueprint content written here:

- Never commit real or invented customer/financial data. Business-memory files ship as empty, friendly stubs.
- Draft-first is absolute: no bundle text may authorize sending, posting, paying, filing, signing, deleting, or deciding without a named human's fresh approval. The full list is in `docs/safety-governance.md` ("Never autonomous").
- Owner-facing text is jargon-free. "Connector", "MCP", and "schema" are banned in owner-facing files — write "connect your Gmail" instead.
- Connector mentions are recommendations, labeled `confirmed-official-example`, `candidate-remote-mcp`, or `local-or-export-fallback`. A recommendation never claims installation, authorization, or compliance.
- Domain packs may make Core Business OS controls stricter, never weaker.
- No PHI/HIPAA workflows: Cowork is not available in HIPAA-ready Enterprise configurations, so healthcare content stays de-identified and nonclinical.
- Platform capability claims must trace to a source in `docs/source-ledger.md`; the matrix was last verified 2026-07-16 and should be re-checked before packaging or selling anything.

## Conventions

- Core bundle files are numbered `00`–`09`; domain overlays mount as `NN-DOMAIN/` (10 finance, 20 growth, 30 people, 40 legal/safety, 50 ERP/data, 60 coaching) with the internal layout `00-PACK-GUIDE.md`, `10-ROLES/`, `20-WORKFLOWS/`, `30-PROMPTS/`, `40-INTEGRATIONS/`, `50-TEMPLATES/`, `90-CONTROLS/`.
- Every source component carries a `bundle.json` manifest (see `docs/blueprint-spec.md` for required fields). The manifest is a repository convention — Cowork does not read it.
- Bump a component's `version` for material workflow or control changes; never silently change an installed customer's approval or retention policy in an upgrade.
- `00-START-HERE.md` as entrypoint, `bundle.json`, and the numbered folders are this library's conventions, not Anthropic-defined protocol files. Keep the disclaimers that say so.
