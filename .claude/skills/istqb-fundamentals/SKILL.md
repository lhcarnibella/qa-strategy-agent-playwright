---
name: 'istqb-fundamentals'
description: 'Reference knowledge from ISTQB CTFL syllabus (test design techniques, risk-based prioritization) to inform test case generation and test strategy design.'
---

# ISTQB Fundamentals — Reference Skill

## When to Use This Skill

- Designing test cases from requirements, user stories, or acceptance criteria using systematic techniques
- Applying equivalence partitioning, boundary value analysis, decision tables, or state transition testing to derive test conditions
- Prioritizing test scenarios based on risk (likelihood × impact) rather than gut feeling
- Clarifying ISTQB terminology (severity vs. priority, test basis, test oracle, test condition vs. test case) during test planning or review
- Supplementing systematic test design with experience-based techniques (error guessing) for edge cases not obvious from the test basis
- Reviewing an existing test strategy or test case set for technique coverage and terminology consistency

## Do NOT Use For

- Generating a complete test plan document (scope, entry/exit criteria, staffing, schedule) — this skill covers test *design* techniques and terminology, not full test management planning.
- Managing regression suites, bug tracking, or defect lifecycle — this skill is about deriving and prioritizing test cases, not ongoing test asset management.
- Replacing a functional analysis step — this skill assumes a test basis (requirements, user story, or design) already exists; it does not extract or validate requirements itself.
- As a substitute for judgment — the techniques here support systematic test design; they don't remove the need to understand the specific feature and its actual risk profile.

## Quick Start

Reference this skill's path directly in a prompt or agent definition when generating or reviewing test cases:

> "Consult the ISTQB Fundamentals skill at `[path]/SKILL.md` for test design techniques and terminology. Apply these consistently when generating test cases and assigning priority levels."

The skill content below is organized as: key terminology first, then the four systematic test design techniques, then risk-based prioritization, then the experience-based technique (error guessing) as a complement to the systematic ones.

## Key Terminology (Glossary)

**Severity vs. Priority** — the most commonly confused pair. **Severity** measures the technical impact of a defect on the system (how badly it breaks something), independent of business context. **Priority** measures how urgently it needs to be fixed, based on business impact and timing. A cosmetic typo on a legal disclaimer can be low severity but high priority (regulatory risk); a crash in a rarely-used admin feature can be high severity but low priority. Never conflate the two — a test strategy's priority ranking (P1-P4) should be justified by business impact and likelihood, not just technical severity.

**Test Condition vs. Test Case** — a test condition is *what* to test (e.g., "the system rejects transfers exceeding the limit"), derived directly from the test basis. A test case is the concrete, executable realization of that condition (specific input values, specific steps, a specific expected result). Always derive conditions from the source material first, then design cases from each condition — don't jump straight to writing case rows without this intermediate step, since it's what keeps every case traceable back to something real.

**Test Oracle** — the source of truth used to determine whether a test's actual result is correct: a documented business rule, a formula (e.g., the interest calculation formula), a regulatory requirement, or a reference system. If a test case has no identifiable oracle, its "Expected" result cannot be legitimately asserted — this is exactly why this project marks such cases `[INFERENCE-BASED]` or `[BLOCKED]` rather than guessing at an oracle.

**Test Basis** — the body of knowledge a test is derived from: requirements, user stories, designs, or (in this project's case) Figma screenshots and context-docs/. A test with no traceable test basis is not a valid test case in this project's model — it's invention, and invention is prohibited by design.

**Regression Testing** — re-testing a feature after a change to confirm previously-working behavior wasn't broken. Distinct from re-testing after a bug fix (confirmation testing, which verifies the specific fix worked). This project's pipeline is oriented toward first-time test design of a new feature, not regression suite management — but the distinction matters if a Strategy Builder run is later triggered by a change to an already-tested feature.



## Equivalence Partitioning

Divides input data into partitions where all values are expected to be treated the same way by the system. One representative value per partition is sufficient — testing multiple values from the same partition adds no coverage value.

**Application to test case generation:**
- For each input field, identify valid partitions (e.g., "amount between $1 and $50,000") and invalid partitions (e.g., "amount ≤ 0", "amount > $50,000").
- One test case per partition is the minimum baseline — not one per possible value.
- Explicitly distinguish partitions in the test case Notes column (e.g., "Valid partition: mid-range amount" vs. "Invalid partition: exceeds limit").

## Boundary Value Analysis (BVA)

Tests the edges of equivalence partitions, since defects cluster at boundaries far more often than in the middle of a valid range. For a boundary at value N, the standard set is: N-1 (just below), N (exactly at), N+1 (just above).

**Application to test case generation:**
- For every confirmed numeric limit (e.g., a transfer cap, a minimum deposit amount, a field's max length), generate the N-1 / N / N+1 triplet as three distinct test cases, not one vague "boundary test."
- State explicitly which side of the boundary is expected to pass and which to fail — don't assume it's obvious from context.
- If the boundary itself is ambiguous (e.g., "must be in the future" without stating if the current period counts), this is a real gap to escalate — not something to guess and test anyway.

## Decision Tables

Used when a feature's behavior depends on a **combination** of multiple conditions, not a single input in isolation. Each column of the table represents one combination of condition values (true/false, or discrete states) and its resulting expected action.

**Application to test case generation:**
- Use when a test strategy involves multiple business rules interacting (e.g., "card duplicate detection" depending on account scope AND matching criteria AND token determinism — exactly the kind of multi-condition gap seen in the credit-card validation run).
- Each meaningful combination becomes its own test case row — don't collapse multiple conditions into one vague case.
- If the full combination space is large, prioritize combinations by risk (see Risk-Based Prioritization below) rather than testing every mathematical permutation.

## State Transition Testing

Used when a feature has distinct states and defined transitions between them (e.g., an order: Draft → Submitted → Approved → Shipped). Tests target valid transitions, invalid transitions (which should be rejected), and the system's behavior in each state.

**Application to test case generation:**
- Applicable whenever the functional analysis describes an entity with a lifecycle (a deposit's status, a card's active/inactive state, an approval workflow).
- Generate test cases for: each valid transition, at least one invalid/forbidden transition attempt, and behavior of the entity while sitting in each state (not just during transitions).
- If the states or valid transitions aren't clearly defined in the source material, this is a Missing Information / clarification item — not something to infer from typical patterns.

## Risk-Based Prioritization

Test effort should be allocated according to risk, not treated uniformly. Risk is typically assessed as a combination of **likelihood** (how probable a failure is) and **impact** (how severe the consequence would be if it occurred).

**Application to test strategy design:**
- When assigning priority levels (P1–P4 or similar) to test scenarios, state the reasoning explicitly — don't just label something "high priority" without saying why.
- High-impact + high-likelihood scenarios go first, regardless of how "interesting" or complex they are to test (e.g., a compliance-adjacent gap like undefined CVV handling outranks a cosmetic UI detail, even though the UI detail might be faster to verify).
- Low-likelihood, low-impact scenarios can be explicitly deprioritized or marked out of scope — this should be stated as a deliberate strategy decision, not silently omitted.
- Risk assessment should be revisited when new information changes the picture (e.g., learning that raw card data reaches the backend raises the priority of server-side validation testing, even if it wasn't originally flagged as high-risk).


## Error Guessing (Experience-Based Technique)

Unlike the systematic techniques above (which derive test conditions methodically from the test basis), error guessing draws on tester experience and knowledge of common defect patterns to anticipate where problems are likely to occur — typical mistakes developers make, edge cases often missed, and failure modes seen in similar systems before.

**Application to test case generation:**
- Use as a *supplement* to systematic techniques, never as a replacement — error guessing catches what structured techniques might miss, but it doesn't have the same traceability guarantee, since it's based on pattern recognition rather than a documented rule.
- Typical categories to consider: race conditions on concurrent operations, boundary conditions the test basis didn't explicitly mention, unexpected input encoding (unicode, emoji, extremely long strings), state left inconsistent after a failed operation, and duplicate/idempotency issues on retried actions.
- When a test case originates from error guessing rather than a traced requirement, label it clearly as such in the Notes column (e.g., "Error-guessing case: probes for orphaned records after an induced timeout") — this keeps the traceability discipline intact even for experience-based cases, distinguishing them from requirement-derived ones.
- This technique is exactly what produced some of the strongest findings in this project's validation run — cases like concurrent card additions racing on the same account, or double-submit behavior — none of which were explicitly requested, but all of which surfaced from applying general QA pattern knowledge to the specific feature.