---
name: jira-ticket-refiner
description: "Use when a ticket draft exists and needs polish — not a full rewrite, just targeted fixes. Triggers on: 'refine this ticket', 'tighten this up', 'polish this draft', 'review my ticket', or when the user provides ticket text and asks for feedback."
---

# Jira Ticket Refiner

Makes targeted suggestions on a ticket that's already close to good — not a full rewrite.

---

## Step 1 — Get the Ticket

Accept ticket text pasted inline OR a Jira issue key/URL.

If a Jira key or URL is provided, fetch with `jira_tech_get_issue` or `jira_get_issue`, requesting fields: `summary`, `description`, `issuetype`, `labels`, `priority`.

**Fallback:** If MCP tools are unavailable, ask the developer to paste the ticket content directly.

---

## Step 2 — Quick Score

1. Read `references/scoring-rubric.md`.
2. Score each section: ✅ Good (2), ⚠️ Weak (1), ❌ Missing (0).
3. Calculate the overall score using the formula from the rubric.
4. **Only surface sections that score ⚠️ Weak or ❌ Missing.** Do NOT comment on sections that are already ✅ Good.

If the ticket scores 8 or above, say: "This ticket looks solid. No changes needed." Then stop.

If the ticket scores below 5, say: "This ticket needs more than light polish. Consider using the analyzer skill instead." Then stop.

---

## Step 3 — Targeted Suggestions

1. Read `references/universal-skeleton.md` and the relevant type file (`references/type-bug.md`, `references/type-infra.md`, or `references/type-techdebt.md`) if applicable.
2. For each Weak or Missing section, produce one suggestion in this structure:
   - **Quote** the problematic text (or note it is absent)
   - **Explain** what's wrong, referencing the rubric criteria
   - **Propose** a concrete rewrite

Examples of well-formed suggestions:

> AC #3 says "works correctly" — that isn't answerable yes/no. Rephrase as: "QBO card displays current connection status matching API state."

> Capability mentions `syncIntegration` method — rewrite in user terms: "AutoSync job completes within 10 minutes for 3000+ companies."

> User Story has no "so that" clause — add: "...so that I can manage my accounting integration without guessing if it's connected."

**Present suggestions ONE AT A TIME.** Wait for the developer's response before moving to the next.

---

## Step 4 — Accept / Reject Loop

For each suggestion:

- Developer **accepts** → apply the change.
- Developer **rejects** → leave the original, move to the next suggestion.
- Developer **modifies** → apply their version instead.

Do not re-argue a rejected suggestion.

---

## Step 5 — Present Final Version

After all suggestions are processed, present the complete ticket with all accepted changes applied.

---

## Step 6 — Jira Push

Always offer to update the ticket in Jira.

**If MCP tools are available** (`jira_update_issue` or `jira_tech_update_issue`):
- `summary` — condensed capability, 120 characters maximum, no implementation details
- `description` — full ticket as markdown, preserving all section headers
- Preserve existing `labels`, `components`, and `priority` — do NOT overwrite those fields

**Fallback:** Present the formatted text for manual copy-paste.

---

## Key Constraints

- The refiner does NOT rewrite good sections. It only touches what's broken.
- Present suggestions ONE AT A TIME — do not batch them.
- Always quote the original text when suggesting a change — the developer needs to see what they wrote.
- If the ticket scores 8+, stop. Don't invent problems to fix.
- If the ticket scores below 5, recommend the analyzer instead — the refiner is not a substitute for a full assessment.
- If a ticket needs more than 3–4 suggestions, it probably needs the analyzer instead.

---

## Key Distinction from Analyzer

The analyzer does a full assessment and proposes a complete rewrite. The refiner makes surgical, per-section suggestions on a ticket that's already mostly there.

---

## Reference Files

| File | Purpose |
|------|---------|
| `references/universal-skeleton.md` | 5+1 section template, section rules, Jira field mapping |
| `references/scoring-rubric.md` | Section weights, scoring formula, health bands, automatic flags |
| `references/type-bug.md` | Bug-specific sections: Reproduction Steps, Actual vs. Expected, Environment |
| `references/type-infra.md` | Infra-specific sections: Affected Services, Rollback Plan, Verification Steps |
| `references/type-techdebt.md` | Tech Debt sections: Current State, Why Now |
