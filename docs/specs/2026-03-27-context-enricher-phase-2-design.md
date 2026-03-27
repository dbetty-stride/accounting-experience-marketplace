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
| `commands/enrich-ticket.md` | Slash command: `/enrich-ticket AET-1137` |
| `tests/prompts/enrich-sparse-ticket.txt` | Test: ticket with hierarchy and linked docs |
| `tests/prompts/enrich-no-hierarchy.txt` | Test: orphan ticket with no parents or links |

### Modified Files

| File | Change |
|------|--------|
| `skills/jira-ticket-analyzer/SKILL.md` | Wire research strategy into Step 3 (Research) |

### Unchanged Files

All other existing files remain unchanged: writer skill, refiner skill, universal skeleton, scoring rubric, type-specific references, good examples, existing test prompts, plugin.json, README, LICENSE.

## Skill Design: jira-ticket-enricher

### Trigger Description (YAML frontmatter)

`"Use when a Jira ticket needs more context — missing business justification, unclear scope, or no codebase pointers. Triggers on: 'enrich this ticket', 'add context to [KEY]', 'fill in the gaps on [KEY]', or when a developer wants to make a ticket understandable to someone who didn't write it."`

### Flow

1. **Fetch ticket** — accept Jira key or URL, fetch via MCP. Fallback: ask developer to paste.
2. **Walk up Jira hierarchy** — follow parent links until no more parents. At each level, collect summary, description, and linked URLs (Confluence pages, Google Docs, other).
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
   - Only fill sections that are missing or thin — leave good content alone
7. **Present enriched ticket** for developer review
8. **Offer to update in Jira** — same pattern as other skills (graceful MCP fallback)

### Key Constraints

- The enricher **adds context** — it does not critique structure or enforce the template. That's the analyzer's job.
- If a section already has good content, leave it alone.
- All injected content must be marked with `[ENRICHED: source]`.
- Prompt for Google Doc paste — don't silently skip unreachable links.
- If the hierarchy has no useful context and GitHub has no PRs, report "No additional context found in the hierarchy or GitHub. This ticket may need manual enrichment." Don't fail or produce empty enrichments.

## Analyzer Enhancement

### Current Behavior (Phase 1)

Step 3 (Research): Follow up to 3 links found in the ticket description. Use findings to enrich Context and Dev Notes sections of the proposed rewrite.

### Enhanced Behavior (Phase 2)

Step 3 (Research) becomes:
1. Walk up the Jira hierarchy (same logic as enricher, per `references/research-strategy.md`)
2. Fetch reachable Confluence pages (up to 3 total across all levels)
3. Search GitHub for PRs referencing ticket key and parent/epic keys
4. Detect unreachable links (Google Docs) — prompt developer to paste if willing
5. Also follow up to 3 links in the ticket description itself (existing behavior preserved)
6. Use all findings to inform the rewrite — enriched content marked with `[ENRICHED: source]`

The analyzer still does everything it did in Phase 1 (score, rewrite, enforce template, automatic flags). It now has more context to work with when filling gaps rather than just flagging them as missing.

## Research Strategy (Shared Reference)

Both skills reference `references/research-strategy.md` which defines:

### Hierarchy Walk

1. Fetch the ticket's parent field
2. If parent exists, fetch it and collect: summary, description, linked URLs
3. Repeat on the parent's parent, until no more parents
4. At each level, look for:
   - Confluence page links → queue for fetch
   - Google Doc links → queue for surfacing
   - Other Jira ticket links → note but don't follow sideways
   - Epic-level context (business justification, product goals)

### Confluence Fetch

- Maximum 3 pages total across the entire hierarchy
- Prioritize pages linked from the highest level (epic/parent) over lower levels
- Extract: page title, body content (converted to markdown), last updated date
- Use content to enrich Context and Capability sections

### GitHub Search

- Search PRs where title or branch contains the ticket key (e.g., `AET-1137`)
- Also search PRs referencing parent/epic keys
- If PRs found: extract title, description, changed files list, merge status
- Use to enrich Dev Notes with: affected files, service area, related PRs
- If no PRs found: skip gracefully, don't flag as a problem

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

- Don't follow more than 3 Confluence pages (token budget)
- Don't crawl linked Jira tickets sideways — only walk UP the hierarchy
- Don't fetch Google Docs or other SSO-gated resources
- Don't inject codebase content verbatim — summarize at service/domain level
- Don't enrich sections that already have good content — only fill gaps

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

## Future Considerations

- **Slack integration**: Phase 2 considered but deferred. A future "Chaos-to-Ticket" skill could convert Slack threads into structured tickets, addressing the second problem identified during brainstorming.
- **Refinement Facilitator**: A future skill for guided group ticket refinement, addressing the third problem identified during brainstorming. Could build on the enricher's research to pre-populate context before a refinement session.
- **Google Workspace MCP**: If a Google Docs MCP becomes available, the enricher could fetch doc content directly instead of prompting for paste.
