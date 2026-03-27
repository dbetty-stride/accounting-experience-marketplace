# Research Strategy

Shared research logic for the enricher and analyzer skills. Both skills reference this file when researching context for a ticket.

## Hierarchy Walk

The enricher and analyzer perform a parent-level hierarchy walk to surface epic and strategic context:

1. Fetch the ticket's parent field.
2. If parent exists, fetch it and collect: summary, description, linked URLs.
3. Repeat on the parent's parent, until no more parents or 5 levels reached (whichever comes first).
4. Track visited issue keys — if a key is seen twice, stop (prevents circular references).
5. At each level, look for:
   - Confluence page links → queue for fetch.
   - Google Doc links → queue for surfacing (see Unreachable Link Handling).
   - Other Jira ticket links → note but don't follow sideways.
   - Epic-level context (business justification, product goals).

## Confluence Fetch

- **Hierarchy budget:** Maximum 3 Confluence pages from the hierarchy walk.
- **Description budget:** Separate — the analyzer's Phase 1 behavior of following up to 3 links in the ticket description is preserved as an independent budget.
- Prioritize pages linked from the highest level (epic/parent) over lower levels.
- If a single level has more than 3 links, prefer links that appear first in the description.
- Extract: page title, body content (converted to markdown), last updated date.
- Use content to enrich Context and Capability sections.

## GitHub Search

- Use `search_pull_requests` MCP tool with the ticket key as the query string.
- If the user is in a git repo, scope the search to that repo's owner/org.
- Also search PRs referencing parent/epic keys.
- If PRs found: extract title, description, changed files list, merge status.
- Use to enrich Dev Notes with: affected files, service area, related PRs.
- If no PRs found: skip gracefully, don't flag as a problem.
- If GitHub MCP is unavailable: skip this step gracefully.

## Unreachable Link Handling

- Detect `docs.google.com` URLs and other known SSO-gated domains.
- Surface with source attribution: "Found at AET-900: `<URL>`"
- Prompt developer: "Want to paste the relevant sections?"
- If developer pastes: incorporate marked as `[ENRICHED: prod doc via user]`.
- If developer declines: include the link as a reference in Dev Notes.

## Enrichment Marking

All injected content uses `[ENRICHED: <source>]` where source is one of:
- Jira ticket key (e.g., `AET-900`)
- Confluence page title
- GitHub PR number (e.g., `PR #342`)
- `prod doc via user` (pasted Google Doc content)

## Boundaries

- Don't follow more than 3 Confluence pages per budget (hierarchy and description budgets are separate).
- Don't walk more than 5 levels up the hierarchy.
- Track visited keys to prevent circular hierarchy walks.
- Don't crawl linked Jira tickets sideways — only walk UP the hierarchy.
- Don't fetch Google Docs or other SSO-gated resources.
- Don't inject codebase content verbatim — summarize at service/domain level.
- Don't enrich sections that already have good content — only fill gaps.
- Don't re-enrich sections that already contain `[ENRICHED]` markers.
