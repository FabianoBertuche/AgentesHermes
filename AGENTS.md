# Hermes Profiles — Agent Guide

This file helps AI agents understand how to interact with this repository.

## Repository Structure

```
hermes-profiles/
├── skills/                          ← Shared skill pool (actual files, 54 skills)
│   ├── artifact-pyramids/           ← Core output-format skill
│   ├── sdd-authoring/  sdd-review/  sdd-verification/  sdd-work-decomposition/
│   ├── implementation-planning/     verification-methodology/
│   ├── ux-methodology/  brand-designer/  data-scientist/
│   ├── executive-methodology/  financial-modeling/  operational-design/
│   ├── architecture/                ← adr-authoring/, arc42-context/, architect-pyramid/, c4-diagramming/
│   ├── product-methodology/  product-strategy/  strategy-frameworks/  go-to-market/
│   ├── platform-engineering/  site-reliability-engineering/  security-audit-methodology/
│   └── … (33 more — see README.md for the full inventory)
├── profiles/                        ← Agent profiles (symlinks to skills) — 39 total
│   ├── C-Suite:
│   │   ├── ceo/  cto/  cfo/  coo/  cpo/  cmo/  clo/  chro/  chief-of-staff/
│   ├── SDD pipeline:
│   │   ├── spec-driven-development/ ← Spec authoring → hands off to Planner
│   │   ├── implementation-planner/  ← Turn approved spec into execution sequence
│   │   ├── verifier/                ← Pass/fail gate against the spec baseline
│   ├── Engineering & Architecture:
│   │   ├── technical-architect/  platform-engineer/  site-reliability-engineer/
│   │   ├── backend-engineer/  frontend-engineer/  data-architect/  data-engineer/
│   │   ├── ml-engineer/  qa-engineer/  security-engineer/  debugger/
│   ├── Product & Design:
│   │   ├── product-manager/  ux-designer/  brand-designer/  data-scientist/
│   ├── Editorial & Knowledge:
│   │   ├── writer/  editor/  copy-editor/  technical-writer/  curator/  researcher/
│   ├── Orchestration, Review & Ops:
│   │   ├── orchestrator/  kanban-strategist/  oss-contributor/  seo-specialist/  reviewer/  wonderer/
│   ├── … (all 39 profiles — see README.md for the full inventory)
├── .github/ISSUE_TEMPLATE/
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## How Profiles Work

Each profile is a directory containing:

| File | Purpose |
|---|---|
| `SOUL.md` | Identity document — first principles, methodology, output contract |
| `profile.yaml` | Metadata — description, required/recommended skills |
| `README.md` | Human-facing usage guide |
| `AGENTS.md` | Agent-facing trigger patterns and handoff protocol |

Profiles do NOT contain skill files directly. Each profile's `skills/`
directory contains **relative symlinks** back to the shared `skills/`
pool at the repo root. This means one copy of each skill serves every
profile.

## Skill Conventions

Skills in the shared pool follow progressive disclosure:
- `SKILL.md` is a thin index with trigger conditions and loading instructions
- Methodology detail lives in `references/` loaded on demand via `skill_view(name, file_path=path)`
- Skills should work on a vanilla Hermes install — no dependencies on council, cashew, or agent-specific infrastructure

## Symlink Rules

- All symlinks must be **relative**, not absolute
- From `profiles/<name>/skills/`, target is `../../../skills/<skill-name>`
- From `profiles/<name>/skills/<category>/`, target is `../../../../skills/<category>/<skill-name>` (or make the category itself a symlink)
- Symlinks are tracked by git (mode 120000). They recreate correctly on `git clone` (macOS/Linux).

## Contribution Workflow

1. Branch from `main`
2. Add or modify profile files
3. If adding a new skill, place the skill directory in `skills/` first, then symlink from the profile
4. Ensure all symlinks resolve — check with `test -e`
5. Open a PR with a clear description of what the profile does and what skills it needs

## Verifying a Profile

Before submitting a PR, check:

- [ ] `SOUL.md` exists — first principles, output contract
- [ ] `profile.yaml` exists — valid YAML, required skills listed
- [ ] `README.md` exists — installation, quick start, skill reference
- [ ] `AGENTS.md` exists — trigger patterns, loading order, handoff
- [ ] All symlinks in `skills/` resolve to real files in the shared pool
- [ ] No absolute paths in symlinks
- [ ] No duplicate skill files — use symlinks to the shared pool

## Related Repositories

- https://github.com/magnus919/hermes-profiles — this repo
- https://github.com/groktopus/artifact-pyramids — artifact pyramid specification
- https://github.com/architecture-decision-record/architecture-decision-record — ADR community standards
