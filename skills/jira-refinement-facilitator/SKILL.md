---
name: jira-refinement-facilitator
description: "Use when a ticket or set of tickets needs group refinement — aligning the team on requirements, acceptance criteria, and scope. Triggers on: 'refine this with the team', 'prep for refinement', 'facilitate refinement', 'let's refine these tickets', or before a sprint planning session. Two modes: prep (pre-meeting analysis) and live (guided team walkthrough)."
---

# Jira Refinement Facilitator

Facilitates team ticket refinement with two modes — prep (pre-meeting analysis) and live (guided team walkthrough).

---

## Step 1 — Detect Mode

Determine the operating mode before proceeding.

| Signal | Mode |
|--------|------|
| "prep", "before the meeting", "prepare for refinement" | Prep |
| "let's refine this now", "we're in a meeting", "the team is here" | Live |
| Ticket key(s) with no mode keyword | Ask: "Are you prepping for a meeting, or is the team here now?" |

---

## Step 2 — Prep Mode

Perform the following steps for each ticket provided.

**1. Fetch ticket** using `jira_tech_get_issue` or `jira_get_issue`, requesting fields: `summary`, `description`, `issuetype`, `status`, `labels`, `priority`, `parent`, `issuelinks`.

**2. Score the ticket.** Read `references/scoring-rubric.md` and `references/universal-skeleton.md`. Score each section to produce a scorecard.

**3. Research.** Read `references/research-strategy.md`. Walk the hierarchy (max 5 levels), fetch Confluence pages (up to 3, hierarchy budget), search GitHub for linked PRs, and detect unreachable links.

**4. Produce draft.** Apply `references/universal-skeleton.md` and the relevant `references/type-*.md` file for the issue type.

**5. Identify team questions.** List gaps that require group input — things that cannot be resolved through research alone.

**6. Present and confirm.** Show prep output (format below). Ask: "Does this capture the right gaps? Any questions you'd add or remove?" Incorporate feedback.

### Per-ticket output format

```
## [KEY] — [Summary]

**Score: X/10** — [Health band]

**Questions for the team (N):**
1. [Question]

**Proposed draft:** [full ticket]
```

### Multi-ticket refinement agenda

- Order tickets by score, worst first.
- Tickets scoring 8+: flag as "Looks ready — quick confirmation only."
- Estimated time per ticket: 8+ = 2 min, 5–7 = 10 min, 1–4 = 15 min.
- Show total estimated session time at the top of the agenda.

---

## Step 3 — Live Mode

Accept a single ticket key. If prep output exists from this session, use it. Otherwise do a quick fetch and assess — not a formal scorecard.

Read `references/refinement-guide.md`. Walk through each section of the universal skeleton in order:

1. Present what currently exists in the section.
2. Ask a focused question: "Does this look right, or should it change?"
3. Capture the team's response.
4. Move to the next section.

**Spike switch.** If the team decides the ticket is a spike, switch to `references/spike-template.md` and continue the walkthrough using that structure.

**Disagreement handling.** If the team holds two competing positions on a section, capture both as an open question using the format defined in `references/refinement-guide.md`. Do not attempt to resolve disagreements — that is not this skill's job.

**Pacing.** After 3 or more back-and-forth exchanges without resolution on a single section, prompt:

> "We've been on this section for a bit. Want to capture what we have and move on?"

### End of session

1. Present the complete refined ticket.
2. List all open questions in a numbered block at the end.
3. Ask: "Does this look good to commit?"
4. Offer to push to Jira (see Step 4).

---

## Step 4 — Jira Push

Offer to push the approved ticket back to Jira after either mode completes.

**If MCP tools are available** (`jira_update_issue` or `jira_tech_update_issue`):
- `summary` — condensed capability or goal, 120 characters maximum
- `description` — full markdown, open questions included
- Preserve existing `labels`, `components`, and `priority` — do NOT overwrite those fields

**Fallback:** Present formatted text and field mappings for manual copy-paste.

---

## Key Constraints

- Prep output must be shareable — formatted so it can be pasted into Slack or a meeting doc.
- Live mode walks through ONE section at a time. Do not skip ahead.
- Disagreements are captured, not resolved.
- After 3 or more exchanges without resolution on a section, prompt to move on.
- If more than 7 acceptance criteria are present, suggest splitting the ticket — recommend only, do not create multiple tickets.
- Live mode does NOT produce a formal scorecard. Assessment is internal only.
- If splitting is suggested, recommend it explicitly but do not execute it.
- Open questions are listed at the end of the output, not buried inside the ticket body.

---

## Key Distinction from Refiner

**Refiner:** surgical suggestions on a single ticket for a developer working alone.

**Facilitator:** guided team walkthrough to align on requirements together.

---

## Reference Files

| File | Purpose |
|------|---------|
| `references/refinement-guide.md` | Facilitation logic: walkthrough order, pacing, disagreement capture, anti-patterns |
| `references/scoring-rubric.md` | Section weights, scoring formula, health bands |
| `references/research-strategy.md` | Hierarchy walk, Confluence fetch, GitHub search |
| `references/universal-skeleton.md` | 5+1 section template and ordering |
| `references/spike-template.md` | Spike template if team decides to switch |
| `references/type-bug.md` | Bug-specific sections |
| `references/type-infra.md` | Infra-specific sections |
| `references/type-techdebt.md` | Tech Debt sections |
