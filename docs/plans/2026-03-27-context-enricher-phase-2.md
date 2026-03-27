# Context Enricher — Phase 2 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a Context Enricher capability that walks the Jira hierarchy, fetches Confluence pages, searches GitHub PRs, and handles unreachable Google Docs to inject missing context into tickets.

**Architecture:** One new skill (enricher), one new shared reference file (research strategy), and an enhancement to the existing analyzer skill. Both the enricher and enhanced analyzer reference `research-strategy.md` for their research logic. A new slash command and three test prompts round out the deliverables.

**Tech Stack:** Claude Code plugin system, Markdown, YAML frontmatter, Atlassian MCP (Jira + Confluence), GitHub MCP (optional)

---

## File Map

| File | Action | Responsibility |
|------|--------|---------------|
| `references/research-strategy.md` | Create | Shared research logic: hierarchy walk, Confluence fetch, GitHub search, unreachable link handling, enrichment marking, boundaries |
| `skills/jira-ticket-enricher/SKILL.md` | Create | Enricher skill — fetch ticket, research, inject context, present, push |
| `commands/enrich-ticket.md` | Create | Slash command: `/enrich-ticket AET-1137` |
| `skills/jira-ticket-analyzer/SKILL.md` | Modify (lines 34-43) | Replace Step 3 with enhanced research using research-strategy.md; add marker rules |
| `.claude-plugin/plugin.json` | Modify | Bump version to 1.1.0, update description |
| `tests/prompts/enrich-sparse-ticket.txt` | Create | Test: ticket with hierarchy and Confluence docs |
| `tests/prompts/enrich-no-hierarchy.txt` | Create | Test: orphan ticket with no parents |
| `tests/prompts/analyze-ticket-with-hierarchy.txt` | Create | Test: enhanced analyzer with hierarchy research |

---

## Task 1: Research Strategy Reference

**Files:**
- Create: `references/research-strategy.md`

- [ ] **Step 1: Create research strategy reference**

Create `references/research-strategy.md` containing these sections, all drawn directly from the spec (lines 130-190):

**Hierarchy Walk:**
1. Fetch the ticket's parent field
2. If parent exists, fetch it and collect: summary, description, linked URLs
3. Repeat on the parent's parent, until no more parents or 5 levels reached (whichever comes first)
4. Track visited issue keys — if a key is seen twice, stop (prevents circular references)
5. At each level, look for: Confluence page links (queue for fetch), Google Doc links (queue for surfacing), other Jira ticket links (note but don't follow sideways), epic-level context (business justification, product goals)

**Confluence Fetch:**
- Hierarchy budget: maximum 3 Confluence pages from the hierarchy walk
- Description budget: separate — the analyzer's Phase 1 behavior of following up to 3 links in the ticket description is preserved as an independent budget
- Prioritize pages linked from the highest level (epic/parent) over lower levels
- If a single level has more than 3 links, prefer links that appear first in the description
- Extract: page title, body content (converted to markdown), last updated date
- Use content to enrich Context and Capability sections

**GitHub Search:**
- Use `search_pull_requests` MCP tool with the ticket key as the query string
- If the user is in a git repo, scope the search to that repo's owner/org
- Also search PRs referencing parent/epic keys
- If PRs found: extract title, description, changed files list, merge status
- Use to enrich Dev Notes with: affected files, service area, related PRs
- If no PRs found: skip gracefully, don't flag as a problem
- If GitHub MCP is unavailable: skip this step gracefully

**Unreachable Link Handling:**
- Detect `docs.google.com` URLs and other known SSO-gated domains
- Surface with source attribution: "Found at AET-900: `<URL>`"
- Prompt developer: "Want to paste the relevant sections?"
- If developer pastes: incorporate marked as `[ENRICHED: prod doc via user]`
- If developer declines: include the link as a reference in Dev Notes

**Enrichment Marking:**
All injected content uses `[ENRICHED: <source>]` where source is one of:
- Jira ticket key (e.g., `AET-900`)
- Confluence page title
- GitHub PR number (e.g., `PR #342`)
- `prod doc via user` (pasted Google Doc content)

**Boundaries:**
- Don't follow more than 3 Confluence pages per budget (hierarchy and description budgets are separate)
- Don't walk more than 5 levels up the hierarchy
- Track visited keys to prevent circular hierarchy walks
- Don't crawl linked Jira tickets sideways — only walk UP the hierarchy
- Don't fetch Google Docs or other SSO-gated resources
- Don't inject codebase content verbatim — summarize at service/domain level
- Don't enrich sections that already have good content — only fill gaps
- Don't re-enrich sections that already contain `[ENRICHED]` markers

- [ ] **Step 2: Commit**

```bash
git add references/research-strategy.md
git commit -m "feat: add shared research strategy reference for enricher and analyzer"
```

---

## Task 2: Enricher Skill

**Files:**
- Create: `skills/jira-ticket-enricher/SKILL.md`

- [ ] **Step 1: Create enricher SKILL.md**

Create `skills/jira-ticket-enricher/SKILL.md` with:

**Frontmatter:**
```yaml
---
name: jira-ticket-enricher
description: "Use when a Jira ticket needs more context — missing business justification, unclear scope, or no codebase pointers. Triggers on: 'enrich this ticket', 'add context to [KEY]', 'fill in the gaps on [KEY]', or when a developer wants to make a ticket understandable to someone who didn't write it."
---
```

**Body structure — 8 steps matching the spec (lines 61-85):**

1. **Fetch Ticket** — accept Jira key or URL. Use `jira_tech_get_issue` or `jira_get_issue` with fields: summary, description, issuetype, status, labels, priority, parent, issuelinks. Fallback: ask developer to paste.

2. **Walk Up Jira Hierarchy** — read `references/research-strategy.md`. Follow parent links until no more parents (max 5 levels). Track visited keys. At each level collect: summary, description, linked URLs.

3. **Fetch Reachable Resources** — Confluence pages via MCP (up to 3, hierarchy budget, prioritize highest-level). Note unreachable links (Google Docs) with source ticket.

4. **Search GitHub** — use `search_pull_requests` with ticket key. Also search parent/epic keys. Extract PR title, description, changed files, merge status. Skip gracefully if no results or no GitHub MCP.

5. **Handle Unreachable Links** — for each Google Doc: prompt developer to paste. If they paste, mark as `[ENRICHED: prod doc via user]`. If they decline, include link in Dev Notes.

6. **Inject Findings** — Context ← business reason from hierarchy/Confluence/prod doc. Capability ← user need from prod doc or epic. Dev Notes ← service/domain mapping, linked PRs, affected area. All marked with `[ENRICHED: source]`. Only fill sections that are missing or thin (empty or under 1 sentence). Don't re-enrich sections with existing `[ENRICHED]` markers.

7. **Present Enriched Ticket** — show the full ticket with enrichments for developer review. Ask: "Does this look right? What would you change?"

8. **Offer to Update in Jira** — same pattern as other skills. summary = condensed capability under 120 chars, description = full markdown. Preserve labels/components/priority. Graceful MCP fallback.

**Key Constraints section (from spec lines 87-94):**
- The enricher adds context — it does NOT critique structure or enforce the template
- Leave good content alone
- All injected content must have `[ENRICHED: source]` markers
- Prompt for Google Doc paste — don't silently skip
- If no context found: "No additional context found in the hierarchy or GitHub. This ticket may need manual enrichment."
- "Thin" = empty or under 1 sentence. Sections with `[ENRICHED]` markers = has content.

**Reference Files table** at the bottom listing: research-strategy.md, universal-skeleton.md, scoring-rubric.md, type-bug.md, type-infra.md, type-techdebt.md.

Keep under 250 lines. Be prescriptive ("Do X" not "The skill should do X"). Reference files by relative path.

- [ ] **Step 2: Commit**

```bash
git add skills/jira-ticket-enricher/SKILL.md
git commit -m "feat: add jira-ticket-enricher skill with hierarchy walk and context injection"
```

---

## Task 3: Enrich-Ticket Slash Command

**Files:**
- Create: `commands/enrich-ticket.md`

- [ ] **Step 1: Create command**

Create `commands/enrich-ticket.md` with exactly this content:

```markdown
---
description: Add context to a Jira ticket from hierarchy, docs, and PRs
---

Use the jira-ticket-enricher skill to enrich this ticket: $ARGUMENTS
```

- [ ] **Step 2: Commit**

```bash
git add commands/enrich-ticket.md
git commit -m "feat: add /enrich-ticket slash command"
```

---

## Task 4: Enhance Analyzer with Research Strategy

**Files:**
- Modify: `skills/jira-ticket-analyzer/SKILL.md` (lines 34-43 — Step 3)

- [ ] **Step 1: Replace Step 3 in the analyzer**

Replace the existing Step 3 ("Research Linked Resources", lines 34-43) in its entirety with an enhanced version that:

1. Adds an instruction to read `references/research-strategy.md`
2. Replaces the 3-link scan with 6 sub-steps:
   - Walk up the Jira hierarchy (per research-strategy.md). Request parent and issuelinks fields during fetch in Step 1.
   - Fetch reachable Confluence pages from hierarchy (up to 3, hierarchy budget)
   - Search GitHub for PRs referencing ticket key and parent/epic keys
   - Detect unreachable links (Google Docs) — prompt developer to paste
   - Follow up to 3 links in the ticket description (separate description budget, preserving Phase 1 behavior)
   - Use all findings to inform the rewrite

- [ ] **Step 2: Add Marker Rules section after Step 3**

Insert a new section between Step 3 and Step 4 titled "Marker Rules" that defines:
- `[SUGGESTED]` — content rewritten from the original ticket (Phase 1 behavior, unchanged)
- `[ENRICHED: source]` — content injected from external research (hierarchy, Confluence, GitHub, pasted docs)
- Rule: if a suggested rewrite incorporates enriched context, use `[ENRICHED: source]` since provenance is the more important signal

- [ ] **Step 3: Update Key Constraints section**

Update the Key Constraints section (lines 89-94) to add:
- Research uses two separate Confluence budgets: hierarchy (3 pages) and description (3 links)
- `[ENRICHED: source]` markers are used for content from external research; `[SUGGESTED]` for rewritten content

- [ ] **Step 4: Update Reference Files table**

Add `references/research-strategy.md` to the Reference Files table at the bottom with purpose: "Shared research logic: hierarchy walk, Confluence fetch, GitHub search, enrichment marking, boundaries"

- [ ] **Step 5: Update Step 1 to request parent and issuelinks fields**

In Step 1 (Fetch Ticket, line 16), update the fields list from `summary, description, issuetype, status, labels, priority` to `summary, description, issuetype, status, labels, priority, parent, issuelinks` so the hierarchy walk has the data it needs.

- [ ] **Step 6: Commit**

```bash
git add skills/jira-ticket-analyzer/SKILL.md
git commit -m "feat: enhance analyzer with hierarchy research and enrichment markers"
```

---

## Task 5: Update Plugin Metadata

**Files:**
- Modify: `.claude-plugin/plugin.json`

- [ ] **Step 1: Bump version and update description**

Update `.claude-plugin/plugin.json`:
- Change `"version": "1.0.0"` to `"version": "1.1.0"`
- Change `"description"` to: `"Tools for writing, analyzing, enriching, and refining Jira tickets with consistent structure and quality"`

- [ ] **Step 2: Commit**

```bash
git add .claude-plugin/plugin.json
git commit -m "chore: bump version to 1.1.0, add enriching to description"
```

---

## Task 6: Test Prompts

**Files:**
- Create: `tests/prompts/enrich-sparse-ticket.txt`
- Create: `tests/prompts/enrich-no-hierarchy.txt`
- Create: `tests/prompts/analyze-ticket-with-hierarchy.txt`

- [ ] **Step 1: Create sparse ticket enrichment test**

Create `tests/prompts/enrich-sparse-ticket.txt`:
```
# Test: Enricher with Hierarchy — Sparse Ticket
# Expected: Walks up to parent/epic, fetches Confluence pages
# Expected: Injects business context into Context section
# Expected: Marks all enriched content with [ENRICHED: source]
# Expected: Prompts for Google Doc paste if found in hierarchy

Enrich this ticket: AET-1137
```

- [ ] **Step 2: Create orphan ticket enrichment test**

Create `tests/prompts/enrich-no-hierarchy.txt`:
```
# Test: Enricher with No Hierarchy — Orphan Ticket
# Expected: Attempts hierarchy walk, finds no parents
# Expected: Searches GitHub, may find no PRs
# Expected: Reports "No additional context found" without failing
# Expected: Does NOT produce empty enrichments or crash

Enrich this ticket:

Summary: Fix the sync timeout issue
Description: The sync is timing out for some customers. Need to investigate and fix.
```

- [ ] **Step 3: Create enhanced analyzer test**

Create `tests/prompts/analyze-ticket-with-hierarchy.txt`:
```
# Test: Enhanced Analyzer with Hierarchy Research
# Expected: Walks up hierarchy during research step
# Expected: Fetches Confluence pages from hierarchy (hierarchy budget)
# Expected: Also follows links in ticket description (description budget, separate)
# Expected: Uses [ENRICHED: source] for external research, [SUGGESTED] for rewrites
# Expected: Scorecard and rewrite quality at least as good as Phase 1

Analyze this ticket: AET-1137
```

- [ ] **Step 4: Commit**

```bash
git add tests/prompts/
git commit -m "feat: add test prompts for enricher and enhanced analyzer"
```

---

## Task 7: Final Integration Check

- [ ] **Step 1: Verify file structure**

Run: `find /Users/dbetty/Code/jira-ticket-writer -not -path '*/.git/*' -not -path '*/.idea/*' -type f | sort`

Verify all new files exist:
- `references/research-strategy.md`
- `skills/jira-ticket-enricher/SKILL.md`
- `commands/enrich-ticket.md`
- `tests/prompts/enrich-sparse-ticket.txt`
- `tests/prompts/enrich-no-hierarchy.txt`
- `tests/prompts/analyze-ticket-with-hierarchy.txt`

- [ ] **Step 2: Verify cross-references**

Check that `references/research-strategy.md` is referenced by both:
- `skills/jira-ticket-enricher/SKILL.md`
- `skills/jira-ticket-analyzer/SKILL.md`

Check that the enricher SKILL.md has valid YAML frontmatter with correct `name` and `description`.

- [ ] **Step 3: Verify plugin.json**

Confirm version is `1.1.0` and description includes "enriching".

- [ ] **Step 4: Verify analyzer Step 3 replacement**

Read the analyzer SKILL.md and confirm:
- Step 3 now references `research-strategy.md`
- Step 3 has 6 sub-steps (hierarchy walk, Confluence hierarchy budget, GitHub search, unreachable links, description links, use findings)
- Marker Rules section exists between Step 3 and Step 4
- Step 1 requests `parent` and `issuelinks` fields
- Key Constraints mentions both Confluence budgets
- Reference Files table includes `research-strategy.md`

- [ ] **Step 5: Commit any fixes**

If anything was off, fix and commit.

- [ ] **Step 6: Tag the release**

```bash
git tag -a v1.1.0 -m "Phase 2: Context Enricher with hierarchy walk, Confluence fetch, GitHub search"
```
