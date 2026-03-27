---
name: jira-ticket-enricher
description: "Use when a Jira ticket needs more context — missing business justification, unclear scope, or no codebase pointers. Triggers on: 'enrich this ticket', 'add context to [KEY]', 'fill in the gaps on [KEY]', or when a developer wants to make a ticket understandable to someone who didn't write it."
---

# Jira Ticket Enricher

Fetches an existing Jira ticket, walks its hierarchy and linked resources, and injects missing context without altering content that is already present.

---

## Step 1 — Fetch Ticket

Accept a Jira issue key (e.g., `AET-1077`) or a full Jira URL. Extract the issue key from the URL if needed.

Fetch with `jira_tech_get_issue` or `jira_get_issue`, requesting these fields: `summary`, `description`, `issuetype`, `status`, `labels`, `priority`, `parent`, `issuelinks`.

**Fallback:** If MCP tools are unavailable, ask the developer to paste the ticket's summary and description directly.

---

## Step 2 — Walk Up Jira Hierarchy

Read `references/research-strategy.md` before proceeding — it defines the shared logic for hierarchy walking, Confluence fetching, and enrichment marking.

Starting from the fetched ticket, follow `parent` links upward. Stop when there are no more parents or after 5 levels, whichever comes first. Track all visited issue keys to prevent circular references.

At each level collect:
- `summary` and `description`
- All linked URLs, noting type: Confluence, Google Docs, or other

---

## Step 3 — Fetch Reachable Resources

Fetch up to 3 Confluence pages total across the entire hierarchy (hierarchy budget). Prioritize pages linked from the highest level reached.

For each page fetched, use `confluence_get_page` via MCP.

For each link that cannot be fetched (Google Docs, SSO-gated URLs, or other inaccessible URLs), record the link and its source ticket key for use in Step 5.

---

## Step 4 — Search GitHub

Search for pull requests referencing the ticket key using the `search_pull_requests` MCP tool. Also search using any parent or epic keys collected in Step 2.

If PRs are found: extract title, description, changed files, and merge status.

If no PRs are found or the GitHub MCP is unavailable: skip this step gracefully — do not surface an error to the developer.

---

## Step 5 — Handle Unreachable Links

For each Google Doc URL detected in any step, prompt the developer:

> "I found a linked doc at `<URL>` from `<SOURCE-KEY>`. I can't access it directly. Want to paste the relevant sections so I can incorporate them?"

- If the developer pastes content: incorporate it, marking additions as `[ENRICHED: prod doc via user]`.
- If the developer declines: include the link as a reference in Dev Notes.

Do not silently skip unreachable links.

---

## Step 6 — Inject Findings

Only fill sections that are missing or thin. A section is thin if it is empty or contains fewer than 1 sentence. If a section already contains `[ENRICHED]` markers from a prior run, treat it as having content and do not re-enrich it.

Apply findings to these targets:

| Target section | Source |
|----------------|--------|
| Context | Business reason from hierarchy, Confluence, or prod doc |
| Capability | User need from prod doc or epic description |
| Dev Notes | Service/domain mapping, linked PRs, affected area |

Mark every injected addition with `[ENRICHED: <source>]`, where `<source>` identifies where the information came from (e.g., `[ENRICHED: AET-900 epic description]`, `[ENRICHED: Confluence: Page Title]`, `[ENRICHED: PR #42]`).

If no context is found after exhausting all sources:

> "No additional context found in the hierarchy or GitHub. This ticket may need manual enrichment."

---

## Step 7 — Present Enriched Ticket

Show the full ticket with all enrichments inline.

Ask: "Does this look right? What would you change?"

Incorporate feedback and re-present until the developer approves.

---

## Step 8 — Offer to Update in Jira

Offer to push the approved enrichments back to Jira.

**If MCP tools are available** (`jira_update_issue` or `jira_tech_update_issue`):
- `summary` — condensed capability, 120 characters maximum
- `description` — full markdown, all section headers preserved
- Preserve existing `labels`, `components`, and `priority` — do NOT overwrite those fields

**Fallback:** Present the formatted text and field mappings for manual copy-paste.

---

## Key Constraints

- The enricher **adds context** — it does NOT critique structure or enforce the template. That is the analyzer's job.
- Leave good content alone. Only touch sections that are missing or thin.
- All injected content must carry `[ENRICHED: source]` markers.
- Prompt for Google Doc paste — do not silently skip unreachable links.
- Sections with `[ENRICHED]` markers from a prior run are treated as having content and must not be re-enriched.
- If no context is found: "No additional context found in the hierarchy or GitHub. This ticket may need manual enrichment."

---

## Reference Files

| File | Purpose |
|------|---------|
| `references/research-strategy.md` | Shared research logic: hierarchy walk, Confluence fetch, GitHub search, enrichment marking, boundaries |
| `references/universal-skeleton.md` | 5+1 section template, section rules, Jira field mapping |
| `references/scoring-rubric.md` | Section weights, scoring formula, health bands, automatic flags |
| `references/type-bug.md` | Bug-specific sections |
| `references/type-infra.md` | Infra-specific sections |
| `references/type-techdebt.md` | Tech Debt sections |
