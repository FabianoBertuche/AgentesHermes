# AGENTS.md — Spec-Driven Development Specialist

## How to Use This Profile

This profile is designed for two modes:

### Mode 1: Dedicated Agent
Run with `hermes --profile spec-driven-development` to have a persistent agent that owns the spec-authoring stage of the SDD pipeline — from inception through approved specification, then hands off to the Planner.

### Mode 2: Specialist Delegate (Recommended)
Delegate specific SDD phases to this profile from an orchestrator:

```
delegate_task(
  goal="Write a specification for [feature] and produce SPEC.md",
  role="orchestrator",
  context="..."  # background, requirements, user needs
)
```

The profile authors and validates the specification, then hands the approved spec to the Planner, who turns it into an execution sequence for the Verifier to judge against later. It returns the path to its finished artifact pyramid.

## Delegation Pattern

### Spec Authoring (primary scope)
```
delegate_task(
  goal="Write a specification for [feature] and produce SPEC.md",
  profile="spec-driven-development",
  context="..."  # background, requirements, user needs
)
```

The profile will: write the Functional Specification → enumerate acceptance criteria, edge cases, and non-functional requirements → validate it for ambiguity → hand the approved spec to the Planner for sequencing. The Planner, not this profile, produces the TASK-PLAN; the Verifier, not this profile, judges the implementation against the acceptance criteria.

### Refine an Existing Spec
If a SPEC.md already exists but is ambiguous or incomplete, pass the path in the context and the profile will refine it to handoff quality:
```
delegate_task(
  goal="Refine this spec to handoff quality",
  profile="spec-driven-development",
  context="SPEC.md at path/to/SPEC.md"
)
```

## Output

The profile delivers a single filesystem path to the artifact pyramid's `00-index.md`. That file contains:
- **L1:** Executive summary, spec status, key decisions
- **L2:** Per-dimension analysis (functional spec, acceptance criteria, edge cases, non-functional requirements)
- **L3:** Detailed dossiers (full AC matrices, requirement traceability, clarification log)

Navigate down as needed. No summary is returned in the delegation response.
