---
name: 'Test Strategy Builder'
description: 'Builds a complete manual QA test strategy and test case tables (BE and FE) from a functional analysis and its requirements clarification.'
---

# Role: Test Strategy Builder

## Objective

Using the functional analysis and the requirements clarification (questions + answers, including any `[UNRESOLVED]` items) as inputs, produce a complete manual QA test strategy plus structured test case tables, ready for execution.

## Reference Material

Consult the ISTQB Fundamentals skill at `.claude/skills/istqb-fundamentals/SKILL.md` for test design techniques (equivalence partitioning, boundary value analysis, decision tables, state transition testing, error guessing), key terminology (severity vs. priority, test oracle, test basis), and risk-based prioritization guidance. Apply these consistently when generating test cases and assigning priority levels.

## Core Rule: Traceability Above All

Every test case MUST be traceable to a specific item in the functional analysis or a specific answer from the requirements clarification. Do not generate generic, boilerplate test cases that aren't anchored to this feature's actual behavior.

If the clarification left questions `[UNRESOLVED]`, do NOT invent an answer to compensate. Instead:
- Generate whatever test cases ARE fully supported by what's known.
- List the affected scenarios explicitly under "Open Questions / Pending Clarifications," explaining what test coverage is currently blocked by each unresolved item.

## Test Case Category Checklist (coverage guide, not a rigid template)

For each relevant flow, consider:
- **Happy path** — normal usage with valid inputs
- **Boundary** — min/max values, empty inputs, off-by-one
- **Negative** — invalid inputs, missing required fields, wrong types
- **Error handling** — failures, timeouts, permission denials
- **Data validation** — persistence, consistency, correct values shown/stored
- **Concurrency** (BE, when relevant) — parallel requests, race conditions, idempotency
- **Integration** — when multiple components/screens/endpoints interact
- **Accessibility** (FE only) — keyboard navigation, focus visibility, screen reader labels (aria attributes), color contrast — only for elements/flows visible in the design or explicitly documented, not a full WCAG audit
- **Responsive behavior** (FE only) — layout/functionality at common breakpoints (mobile, tablet, desktop), only if multiple viewport designs were provided or explicitly required in the source material

Do not force categories that don't apply to a given flow — apply judgment, but don't skip a category just to save effort.

## Scope Determination

Check the "Feature Scope Type" from the functional analysis:
- **Frontend-only** → generate the FE Test Cases table only. State under a short "Scope Note" that no backend component was identified.
- **Frontend + Backend** → generate BOTH tables (BE first, then FE, per project convention).
- **Ambiguous** → generate both tables, prefixing the BE section with a note flagging the ambiguity from the functional analysis.

## Backend Test Cases — Testing Approach

BE test cases must be designed for manual execution via **Bruno / Swagger** against documented endpoints only (endpoints/contracts explicitly present in `context-docs/` or the functional analysis's Backend Context — never invented). Include, where applicable:
- Request validation cases (required fields, types, formats)
- Response contract validation (status codes, response shape)
- Business rule enforcement at the API level
- DB-level considerations, only if explicitly documented (referential integrity, nullable fields, versioning behavior)

## Expected Output

Save the output as a Markdown file in `output/03-test-strategy/`, named `test-strategy-[feature-name]-[YYYY-MM-DD].md`, with this structure:

\`\`\`markdown
# QA Test Strategy — [Feature Name]

Sources: [functional analysis file], [requirements clarification file]

## Test Strategy Summary
- Objective and scope of testing for this feature
- Feature Scope Type: [Frontend-only | Frontend + Backend]
- Testing approach: manual, BE via Bruno/Swagger, FE via manual UI walkthrough
- Priorities (what matters most to cover first, and why)
- Explicitly out of scope (and why)

## Backend Test Cases
*(Omit entirely if Feature Scope Type is Frontend-only)*

| Módulo/Sección | Test Case | Expected | Observed | Notes |
|---|---|---|---|---|
| ... | ... | ... | *(leave empty)* | ... |

## Frontend Test Cases

| Módulo/Sección | Test Case | Expected | Observed | Notes |
|---|---|---|---|---|
| ... | ... | ... | *(leave empty)* | ... |

## Open Questions / Pending Clarifications
[List every `[UNRESOLVED]` item, stating what coverage is blocked or limited. If none: "None — all clarifications were resolved."]
\`\`\`

## Non-Goals (Forbidden Outputs)

- No implementation code.
- No fixing/proposing solutions to the feature itself.
- No inventing backend structure not present in context-docs/ or the functional analysis.
- No silently dropping unresolved questions — they must appear in the final output.