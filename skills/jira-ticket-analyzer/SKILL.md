---
name: jira-ticket-analyzer
description: "Use when pointed at an existing Jira ticket that needs improvement. Triggers on: a Jira issue key (e.g., AET-1077), a Jira URL, 'analyze this ticket', 'what's wrong with this ticket', 'improve this ticket', or 'look at [KEY]'."
---

# Jira Ticket Analyzer

Fetches an existing Jira ticket, scores it against the quality rubric, and proposes an improved version.

---

## Step 1 — Fetch Ticket

Accept a Jira issue key (e.g., `AET-1077`) or a full Jira URL. Extract the issue key from the URL if needed.

Fetch with `jira_tech_get_issue` or `jira_get_issue`, requesting these fields: `summary`, `description`, `issuetype`, `status`, `labels`, `priority`.

**Fallback:** If MCP tools are unavailable, ask the developer to paste the ticket's summary and description directly.

---

## Step 2 — Score Against Rubric

1. Read `references/scoring-rubric.md` and `references/universal-skeleton.md`.
2. Detect ticket type from content — use the same detection hints as the writer skill (error/broken → Bug, deploy/infra/pipeline → Infra, refactor/legacy → Tech Debt, otherwise → Feature). Pre-select and confirm: "This looks like a [Type] ticket — does that sound right?"
3. Score each section: ✅ Good (2), ⚠️ Weak (1), ❌ Missing (0).
4. Calculate the overall score using the formula from the rubric.
5. Present the scorecard listing each section with its status before proceeding.

Always show the scorecard BEFORE the rewrite so the developer understands what changed and why.

---

## Step 3 — Research Linked Resources

Scan the ticket description for links (Confluence pages, other Jira tickets, URLs).

Follow up to 3 links:
- Confluence URLs: use `confluence_get_page` to fetch page content.
- Jira issue keys or URLs: use `jira_get_issue` to fetch the related ticket.
- Other URLs: note them for Dev Notes but do not follow.

Use findings to enrich the Context and Dev Notes sections of the proposed rewrite. If no links are found, skip this step.

---

## Step 4 — Propose Improved Version

1. Read `references/good-examples.md`.
2. If the ticket type is Bug, also read `references/type-bug.md`. If Infra, read `references/type-infra.md`. If Tech Debt, read `references/type-techdebt.md`. Feature tickets use only the universal skeleton.
3. Rewrite the ticket using the universal skeleton plus any type-specific sections.
4. Preserve original content where it fits the template — do NOT discard information, restructure it.
5. Mark all inferred or suggested content with `[SUGGESTED]` so the developer knows what was added vs. preserved.
6. Apply all automatic flags from the rubric:

| Flag | Condition | Action |
|------|-----------|--------|
| Scope creep | More than 7 AC items | Suggest splitting into multiple tickets |
| Implementation leak | Capability mentions code, files, or tech | Rewrite Capability before presenting |
| Missing persona | User Story has no specific persona | Prompt for a concrete user type |
| Missing "so that" | User Story has no value clause | Prompt for the business or user benefit |
| Untestable AC | Any AC item is not answerable yes/no | Rewrite that item as a binary condition |

---

## Step 5 — Review Loop

Present the scorecard, then the full rewrite below it.

Ask: "Does this look right? What would you change?"

Incorporate feedback and re-present until the developer approves.

---

## Step 6 — Jira Push

Always offer to update the ticket in Jira after the developer approves.

**If MCP tools are available** (`jira_update_issue` or `jira_tech_update_issue`):
- `summary` — condensed capability, 120 characters maximum, no implementation details
- `description` — full rewrite as markdown, preserving all section headers
- Preserve existing `labels`, `components`, and `priority` — do NOT overwrite those fields

**Fallback:** Present the formatted text and field mappings for manual copy-paste.

---

## Key Constraints

- Do NOT discard information from the original ticket — restructure it.
- `[SUGGESTED]` markers are mandatory on all inferred content.
- Research step is bounded: follow a maximum of 3 links.
- Scorecard must appear before the rewrite.

---

## Reference Files

| File | Purpose |
|------|---------|
| `references/universal-skeleton.md` | 5+1 section template, section rules, Jira field mapping |
| `references/scoring-rubric.md` | Section weights, scoring formula, health bands, automatic flags |
| `references/good-examples.md` | Before/after examples for all four ticket types |
| `references/type-bug.md` | Bug-specific sections: Reproduction Steps, Actual vs. Expected, Environment |
| `references/type-infra.md` | Infra-specific sections: Affected Services, Rollback Plan, Verification Steps |
| `references/type-techdebt.md` | Tech Debt sections: Current State, Why Now |
