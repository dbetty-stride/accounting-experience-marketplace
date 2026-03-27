# Context Enricher — Phase 2 Design

## Overview

Phase 2 adds a Context Enricher capability to the jira-ticket-writer plugin. The enricher solves the "developer wrote this ticket for themselves" problem by researching up the Jira hierarchy, fetching linked Confluence pages, searching GitHub for related PRs, and prompting developers to paste unreachable Google Docs content.

Two deliverables:
1. A new `jira-ticket-enricher` skill for explicitly adding context to a ticket
2. An enhancement to the existing `jira-ticket-analyzer` skill that wires in the same research capability

Both skills share research logic defined in `references/research-strategy.md`.

## Design Principles

- **Enough to orient, not enough to overwhelm** — inject service/domain-level context, not verbatim codebase dumps
- **Only fill gaps** — don't touch sections that already have good content
- **Traceability** — all injected content marked with `[ENRICHED: source]` so developers can verify
- **Graceful degradation** — if hierarchy is shallow, GitHub has no PRs, or docs are behind SSO, the skill still produces useful output

## Plugin Structure Changes

### New Files

| File | Purpose |
|------|---------|
| `skills/jira-ticket-enricher/SKILL.md` | Enricher skill — research and inject context |
| `references/research-strategy.md` | Shared research logic for enricher and analyzer |
| `commands/enrich-ticket.md` | Slash command: `/enrich-ticket AET-1137` (see content below) |
| `tests/prompts/enrich-sparse-ticket.txt` | Test: ticket with hierarchy and linked docs |
| `tests/prompts/enrich-no-hierarchy.txt` | Test: orphan ticket with no parents or links |
| `tests/prompts/analyze-ticket-with-hierarchy.txt` | Test: enhanced analyzer with hierarchy research |

### Command Content: enrich-ticket.md

```markdown
---
description: Add context to a Jira ticket from hierarchy, docs, and PRs
---

Use the jira-ticket-enricher skill to enrich this ticket: $ARGUMENTS
```

### Modified Files

| File | Change |
|------|--------|
| `skills/jira-ticket-analyzer/SKILL.md` | Wire research strategy into Step 3 (Research) |

| `.claude-plugin/plugin.json` | Bump version to 1.1.0, add "enriching" to description |

### Unchanged Files

All other existing files remain unchanged: writer skill, refiner skill, universal skeleton, scoring rubric, type-specific references, good examples, existing test prompts, README, LICENSE.

## Skill Design: jira-ticket-enricher

### Trigger Description (YAML frontmatter)

`"Use when a Jira ticket needs more context — missing business justification, unclear scope, or no codebase pointers. Triggers on: 'enrich this ticket', 'add context to [KEY]', 'fill in the gaps on [KEY]', or when a developer wants to make a ticket understandable to someone who didn't write it."`

### Flow

1. **Fetch ticket** — accept Jira key or URL, fetch via MCP. Fallback: ask developer to paste.
2. **Walk up Jira hierarchy** — follow parent links until no more parents (max 5 levels to bound MCP calls). Track visited issue keys to prevent circular references. At each level, collect summary, description, and linked URLs (Confluence pages, Google Docs, other).
3. **Fetch reachable resources:**
   - Confluence pages via MCP (up to 3 total, prioritize highest-level links)
   - Note unreachable links (Google Docs, SSO-gated URLs) with their source ticket
4. **Search GitHub:**
   - Search PRs referencing the ticket key in title, branch name, or body
   - Also search PRs referencing parent/epic keys
   - If found: extract title, description, changed files, merge status
   - If not found: skip gracefully
5. **Handle unreachable links:**
   - For each Google Doc detected: "I found a linked doc at `<URL>` from `AET-900`. I can't access it directly. Want to paste the relevant sections so I can incorporate them?"
   - If developer pastes: incorporate marked as `[ENRICHED: prod doc via user]`
   - If developer declines: include the link as a reference in Dev Notes
6. **Inject findings into ticket sections:**
   - Context ← business reason from hierarchy, Confluence, or prod doc
   - Capability ← user need from prod doc or epic description
   - Dev Notes ← service/domain mapping, linked PRs, affected area
   - All additions marked with `[ENRICHED: source]`
   - Only fill sections that are missing or thin (empty, or under 1 sentence) — leave good content alone
   - If a section already contains `[ENRICHED]` markers from a prior run, treat it as having content and do not re-enrich
7. **Present enriched ticket** for developer review
8. **Offer to update in Jira** — same pattern as other skills (graceful MCP fallback)

### Key Constraints

- The enricher **adds context** — it does not critique structure or enforce the template. That's the analyzer's job.
- If a section already has good content, leave it alone.
- All injected content must be marked with `[ENRICHED: source]`.
- Prompt for Google Doc paste — don't silently skip unreachable links.
- If the hierarchy has no useful context and GitHub has no PRs, report "No additional context found in the hierarchy or GitHub. This ticket may need manual enrichment." Don't fail or produce empty enrichments.
- A section is "thin" if it is empty or contains fewer than 1 sentence. Sections with `[ENRICHED]` markers from a prior run are treated as having content.

## Analyzer Enhancement

### Current Behavior (Phase 1)

Step 3 (Research): Follow up to 3 links found in the ticket description. Use findings to enrich Context and Dev Notes sections of the proposed rewrite.

### Enhanced Behavior (Phase 2)

Step 3 (Research) is replaced in its entirety with the following 6 sub-steps (sub-step 5 preserves the original Phase 1 link-following behavior):
1. Walk up the Jira hierarchy (same logic as enricher, per `references/research-strategy.md`)
2. Fetch reachable Confluence pages from the hierarchy (up to 3 pages, hierarchy budget)
3. Search GitHub for PRs referencing ticket key and parent/epic keys
4. Detect unreachable links (Google Docs) — prompt developer to paste if willing
5. Follow up to 3 links in the ticket description itself (separate budget from hierarchy, existing Phase 1 behavior preserved)
6. Use all findings to inform the rewrite

The analyzer still does everything it did in Phase 1 (score, rewrite, enforce template, automatic flags). It now has more context to work with when filling gaps rather than just flagging them as missing.

### Marker Rules for Enhanced Analyzer

The analyzer uses two markers with distinct meanings:
- `[SUGGESTED]` — content rewritten from the original ticket (Phase 1 behavior, unchanged)
- `[ENRICHED: source]` — content injected from external research (hierarchy, Confluence, GitHub, pasted docs)

If a suggested rewrite incorporates enriched context, use `[ENRICHED: source]` since provenance is the more important signal. A developer needs to know "where did this come from?" more than "was this rewritten?"

### Routing Rule Update

Phase 1 routing rule is extended to include the enricher:
- User mentions **context, research, enrichment, or "fill in the gaps"** → enricher
- User wants **scoring and a rewrite** ("analyze", "improve", "what's wrong with") → analyzer
- User wants **targeted fixes on a close draft** ("refine", "tighten", "polish") → refiner
- Ambiguous with a Jira key → default to analyzer (it now includes enrichment anyway)

## Research Strategy (Shared Reference)

Both skills reference `references/research-strategy.md` which defines:

### Hierarchy Walk

1. Fetch the ticket's parent field
2. If parent exists, fetch it and collect: summary, description, linked URLs
3. Repeat on the parent's parent, until no more parents or 5 levels reached (whichever comes first)
4. Track visited issue keys — if a key is seen twice, stop (prevents circular references)
5. At each level, look for:
   - Confluence page links → queue for fetch
   - Google Doc links → queue for surfacing
   - Other Jira ticket links → note but don't follow sideways
   - Epic-level context (business justification, product goals)

### Confluence Fetch

- **Hierarchy budget:** Maximum 3 Confluence pages from the hierarchy walk
- **Description budget:** Separate — the analyzer's Phase 1 behavior of following up to 3 links in the ticket description is preserved as an independent budget
- Prioritize pages linked from the highest level (epic/parent) over lower levels
- If a single level has more than 3 links, prefer links that appear first in the description
- Extract: page title, body content (converted to markdown), last updated date
- Use content to enrich Context and Capability sections

### GitHub Search

- Use `search_pull_requests` MCP tool with the ticket key as the query string
- If the user is in a git repo, scope the search to that repo's owner/org
- Also search PRs referencing parent/epic keys
- If PRs found: extract title, description, changed files list, merge status
- Use to enrich Dev Notes with: affected files, service area, related PRs
- If no PRs found: skip gracefully, don't flag as a problem
- If GitHub MCP is unavailable: skip this step gracefully

### Unreachable Link Handling

- Detect `docs.google.com` URLs and other known SSO-gated domains
- Surface with source attribution: "Found at AET-900: `<URL>`"
- Prompt developer: "Want to paste the relevant sections?"
- If developer pastes: incorporate marked as `[ENRICHED: prod doc via user]`
- If developer declines: include the link as a reference in Dev Notes

### Enrichment Marking

All injected content uses `[ENRICHED: <source>]` where source is one of:
- Jira ticket key (e.g., `AET-900`)
- Confluence page title
- GitHub PR number (e.g., `PR #342`)
- `prod doc via user` (pasted Google Doc content)

### Boundaries

- Don't follow more than 3 Confluence pages per budget (hierarchy and description budgets are separate)
- Don't walk more than 5 levels up the hierarchy
- Track visited keys to prevent circular hierarchy walks
- Don't crawl linked Jira tickets sideways — only walk UP the hierarchy
- Don't fetch Google Docs or other SSO-gated resources
- Don't inject codebase content verbatim — summarize at service/domain level
- Don't enrich sections that already have good content — only fill gaps
- Don't re-enrich sections that already contain `[ENRICHED]` markers

## Test Scenarios

### enrich-sparse-ticket.txt

A ticket key pointing to a ticket with a parent and an epic. The epic has a linked Confluence page. Expected:
- Enricher walks up to the epic
- Fetches the Confluence page
- Injects business context into the ticket's Context section
- Marks content with `[ENRICHED: <epic key>]` and `[ENRICHED: <Confluence page title>]`

### enrich-no-hierarchy.txt

An orphan ticket key with no parents and no links in the description. Expected:
- Enricher attempts hierarchy walk, finds no parents
- Searches GitHub, finds no PRs
- Reports "No additional context found" without failing
- Does not produce empty or meaningless enrichments

### analyze-ticket-with-hierarchy.txt

A ticket key pointing to a ticket with parents and linked Confluence pages. Expected:
- Enhanced analyzer walks up the hierarchy during research step
- Fetches Confluence pages from hierarchy (hierarchy budget)
- Also follows links in the ticket description (description budget, separate)
- Uses hierarchy context to inform the rewrite
- Marks enriched content with `[ENRICHED: source]` and rewritten content with `[SUGGESTED]`
- Scorecard and rewrite quality are at least as good as Phase 1

## Future Considerations

- **Slack integration**: Phase 2 considered but deferred. A future "Chaos-to-Ticket" skill could convert Slack threads into structured tickets, addressing the second problem identified during brainstorming.
- **Refinement Facilitator**: A future skill for guided group ticket refinement, addressing the third problem identified during brainstorming. Could build on the enricher's research to pre-populate context before a refinement session.
- **Google Workspace MCP**: If a Google Docs MCP becomes available, the enricher could fetch doc content directly instead of prompting for paste.
