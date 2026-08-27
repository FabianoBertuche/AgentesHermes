# Spec-Driven Development Specialist

A Hermes Agent profile for AI-native, specification-driven software development.

This profile is a specialist agent that owns the spec-authoring stage of the SDD lifecycle: writing formal Functional Specifications and Baseline specs (acceptance criteria, edge cases, non-functional requirements) that become the Ground Truth for the pipeline. Its authority ends once the spec is approved and handed off to the Planner, who turns it into an execution sequence and whose output the Verifier later judges against it.

## Pipeline

```
INCEPTION → SPECIFY → REVIEW → (HANDOFF)          ← owned by this profile
                                   ↓
                       PLAN → IMPLEMENT → VERIFY  ← owned by Planner / Verifier
```

Handoff: once the Specification is internally complete and unambiguous, it is handed to the Planner. The Planner produces the execution plan; the Verifier later judges the result against my acceptance criteria. I do not run the downstream stages, and no phase-gate reviews belong to this profile — verifying downstream artifacts is the Verifier's job.

## Skills

This profile ships with:

| Skill | Purpose |
|-------|---------|
| `sdd-authoring` | Writing formal specifications (SPEC.md) — Gherkin, acceptance criteria, quality gates |
| `artifact-pyramids` | Progressive disclosure output format — L1 summary → L2 analysis → L3 dossiers |

Work decomposition, execution sequencing, verification, and phase-gate review are no longer part of this profile — they belong to the Planner and Verifier respectively.

## Usage

### As a dedicated agent:
```
hermes --profile spec-driven-development
```

### As a specialist delegate:
Delegate specific SDD phases from an orchestrator workflow. See `AGENTS.md` for delegation patterns.

## Philosophy

This profile is opinionated. It does not implement from vague prompts. It writes a spec rigorous enough to be handed off and judged against. Every acceptance criterion produces a binary verdict. The spec is the single source of truth — no downstream artifact is valid unless it traces back to a spec requirement.

See `SOUL.md` for full first principles.
