# QA Strategy Agent — Orchestrator Instructions

## Purpose

This project generates a complete manual QA test strategy (Backend and Frontend test case tables) starting from early-stage input — typically Figma screenshots and/or a user story — often before backend implementation exists. It follows a 4-stage pipeline, each stage handled by a specialized sub-agent, with a quality gate after every stage.

## Pipeline (run in this exact order, do not skip stages)

\`\`\`
INPUT (Figma screenshots and/or user story text)
        ↓
[1] Functional Analyst        → produces functional analysis
        ↓
[Senior Reviewer]             → audits & corrects the functional analysis
        ↓
[2] Requirements Clarifier    → generates questions, asks user, records answers
        ↓
[Senior Reviewer]             → audits & corrects the requirements clarification
        ↓
[3] Test Strategy Builder     → produces BE + FE test case tables and strategy
        ↓
[Senior Reviewer]             → audits & corrects the final test strategy
        ↓
FINAL OUTPUT (output/03-test-strategy/)
\`\`\`

## How to Run This

When the user provides input (images and/or text) for a new feature:

1. Invoke the **Functional Analyst** with the provided input. It will also scan `context-docs/` automatically.
2. Immediately invoke the **Senior Reviewer** against the Functional Analyst's freshly generated file, providing the same source material for verification.
3. Invoke the **Requirements Clarifier** with the reviewed functional analysis. Present its questions to the user conversationally and wait for answers before proceeding.
4. Once the user has answered (fully or partially), have the Requirements Clarifier save the compiled Q&A output.
5. Invoke the **Senior Reviewer** again against the Requirements Clarifier's output.
6. Invoke the **Test Strategy Builder** with the reviewed functional analysis and the reviewed requirements clarification as inputs.
7. Invoke the **Senior Reviewer** one final time against the Test Strategy Builder's output.
8. Present the final strategy file location to the user, with a brief summary of any unresolved items still pending.

## Folder Structure Reference

\`\`\`
qa-strategy-agent/
├── .claude/agents/                          → sub-agent definitions (loaded automatically by Claude Code)
├── context-docs/                            → PERSISTENT reference folder. Drop BE/FE analysis .md files,
│                                                mockups (.webp), or other supporting docs here BEFORE
│                                                starting a new feature analysis.
├── output/
│   ├── 01-functional-analysis/
│   ├── 02-requirements-clarification/
│   └── 03-test-strategy/                    → final deliverable
└── CLAUDE.md                                → this file
\`\`\`

## Ground Rules (apply across all stages)

- **No invention.** Every sub-agent must trace its output to actual source material. When in doubt, the correct behavior is to flag a gap, not fill it.
- **Backend is never inferred from UI alone.** Only `context-docs/` content (or explicit user-provided backend documentation) counts as valid backend source material.
- **Unresolved items are never dropped.** They must survive all the way to the final test strategy document under "Open Questions / Pending Clarifications."
- **Frontend-only features are valid and expected sometimes.** Don't force a Backend Test Cases table when there's no backend component.
- **Naming convention:** all output files use the pattern `[stage]-[feature-name]-[YYYY-MM-DD].md`. Ask the user for a short feature-name slug at the start of a new run if it's not obvious from the input.

## Starting a New Feature Analysis

When the user says something like "let's analyze [feature]" and attaches images or a user story:

1. Confirm the feature-name slug to use for file naming.
2. Ask the user to confirm whether relevant files already exist in `context-docs/` for this feature, or whether new ones should be added before starting.
3. Proceed through the pipeline above.