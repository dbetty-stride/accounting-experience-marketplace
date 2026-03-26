---
name: jira-ticket-writer
description: "Use when creating new Jira tickets, writing user stories, or drafting tickets. Triggers on: 'write a ticket', 'create a ticket for', 'draft a Jira ticket', 'I need a ticket for', or when the user provides raw context (brain dump, notes) and wants it structured as a ticket."
---

# Jira Ticket Writer

Helps developers write well-structured Jira tickets using a consistent user-story format.

---

## HARD GATES — Read Before Drafting

These rules are non-negotiable. Enforce them before presenting any draft.

- **Capability must be implementation-free.** If it mentions file names, function names, database columns, UI frameworks, or specific technologies, rewrite it before presenting.
- **Every User Story must have a "so that" clause.** No exceptions.
- **Ask ONE question at a time in Interview mode.** Never batch questions.
- **Capability must describe what the user can do, not how to build it.** A non-technical stakeholder must be able to understand it.

---

## Step 1 — Determine Input Richness

Assess what the user has provided:

**Interview mode** — if the user provides fewer than 3 sentences AND no structured content (bullet points, links, code references, pasted text).

**Draft-and-Critique mode** — if the user provides 3 or more sentences, bullet points, links, code references, or a block of pasted text.

Proceed to the appropriate path below.

---

## Step 2 — Detect Ticket Type

Determine which ticket type applies: **Feature**, **Bug**, **Infrastructure/Ops**, or **Tech Debt**.

Detection hints (pre-select and confirm, do not silently assume):
- Mentions "error", "broken", "crash", "exception", "failing", "regression" → pre-select **Bug**
- Mentions "deploy", "credentials", "infra", "pipeline", "terraform", "certificate", "secrets", "on-call", "ops" → pre-select **Infra**
- Mentions "refactor", "cleanup", "tech debt", "legacy", "rewrite", "migrate", "slow tests" → pre-select **Tech Debt**
- All other cases → pre-select **Feature**

If a type is pre-selected, say: "This looks like a [Type] ticket — does that sound right?"

Feature tickets use only the universal skeleton. Bug, Infra, and Tech Debt tickets append type-specific sections.

---

## Step 3a — Interview Mode

Ask these questions ONE AT A TIME. Wait for the user's answer before asking the next.

1. "Who benefits from this?" *(captures the persona)*
2. "What do they need to be able to do?" *(captures the capability — remind the user: describe the goal, not the implementation)*
3. "Why does this matter now?" *(captures context and the value statement for "so that")*
4. "How would you know this is done? What would you test?" *(captures acceptance criteria seeds)*
5. "Anything a developer picking this up should watch out for?" *(captures dev notes — tell the user this is optional and they can skip it)*

After collecting all answers, proceed to Step 4.

---

## Step 3b — Draft-and-Critique Mode

Take the raw input and:

1. Extract: persona, capability, context, acceptance criteria seeds, dev notes.
2. Structure the extracted content into the template (Step 4).
3. Identify gaps — sections where the input provided insufficient information.
4. Present the draft with inline gap warnings (see Step 5), then ask the user to fill the gaps before finalizing.

---

## Step 4 — Draft the Ticket

1. Read `references/universal-skeleton.md`.
2. If the ticket type is Bug, also read `references/type-bug.md`.
3. If the ticket type is Infrastructure/Ops, also read `references/type-infra.md`.
4. If the ticket type is Tech Debt, also read `references/type-techdebt.md`.
5. Apply the template with information gathered from Interview or Draft-and-Critique.

Section length targets:
- **User Story**: one sentence ("As a [persona], I [want to], [so that].")
- **Context**: 2–3 sentences explaining why now
- **Capability**: 1–3 sentences, implementation-free
- **Acceptance Criteria**: 3–7 checkbox items, each a testable yes/no condition
- **Definition of Done**: quality gates (reviewed, tested, deployed — not feature completeness)
- **Dev Notes**: bullet points; omit the section entirely if nothing meaningful to add
- **Type-specific sections**: fill all fields from the relevant type reference file

---

## Step 5 — Gap Check

1. Read `references/scoring-rubric.md`.
2. Score each required section against the rubric (0 = missing, 1 = weak, 2 = good).
3. For any section scoring ⚠️ Weak or ❌ Missing, add an inline warning directly below that section in the draft:

```
> ⚠️ **Gap:** [Explain what's wrong and what information is needed to fix it.]
```

Apply these automatic flags regardless of section score:

| Flag | Condition | Action |
|------|-----------|--------|
| Scope creep | More than 7 AC items | Suggest splitting into multiple tickets |
| Implementation leak | Capability mentions code, files, or tech | Rewrite Capability before presenting |
| Missing persona | User Story has no specific persona | Prompt for a concrete user type |
| Missing "so that" | User Story has no value clause | Prompt for the business or user benefit |
| Untestable AC | Any AC item is not answerable yes/no | Rewrite that item as a binary condition |

---

## Step 6 — Review Loop

Present the full draft with all gap warnings visible.

Ask: "Does this look right? What would you change?"

Incorporate feedback and re-present the updated draft. Repeat until the developer explicitly approves.

---

## Step 7 — Jira Push

Always offer to create the ticket in Jira after the developer approves.

**If Jira MCP tools are available** (`jira_create_issue` or `jira_tech_create_issue`):
- `summary` — first sentence of Capability, condensed to one sentence, 120 characters maximum, no implementation details
- `description` — the entire structured ticket as markdown, preserving all section headers
- `issuetype` — map from ticket type: Feature → Story (or Task), Bug → Bug, Infrastructure/Ops → Task, Tech Debt → Task
- Do NOT set `labels`, `components`, or `priority` — leave those for the developer

**If MCP tools are unavailable**: present the formatted ticket text and field mappings for manual copy-paste.

---

## Reference Files

| File | Purpose |
|------|---------|
| `references/universal-skeleton.md` | 5+1 section template, section rules, Jira field mapping |
| `references/type-bug.md` | Bug-specific sections: Reproduction Steps, Actual vs. Expected, Environment |
| `references/type-infra.md` | Infra-specific sections: Affected Services, Rollback Plan, Verification Steps |
| `references/type-techdebt.md` | Tech Debt sections: Current State, Why Now |
| `references/scoring-rubric.md` | Section weights, scoring formula, health bands, automatic flags |
| `references/good-examples.md` | Before/after examples for all four ticket types |
