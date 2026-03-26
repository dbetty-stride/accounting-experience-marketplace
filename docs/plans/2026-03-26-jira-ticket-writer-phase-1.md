# Jira Ticket Writer Plugin — Phase 1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Claude Code plugin with three skills (writer, analyzer, refiner) that enforce a consistent user-story ticket format with scoring and optional Jira integration.

**Architecture:** Pure markdown plugin — no compiled code. Three SKILL.md files share reference documents (templates, rubric, examples) via relative paths. Skills guide Claude through conversational workflows that produce structured ticket text and optionally push to Jira via Atlassian MCP tools.

**Tech Stack:** Claude Code plugin system, Markdown, YAML frontmatter, Atlassian MCP (optional runtime dependency)

---

## File Map

| File | Responsibility |
|------|---------------|
| `.claude-plugin/plugin.json` | Plugin metadata — name, version, author, keywords |
| `references/universal-skeleton.md` | The 5 required ticket sections + section rules |
| `references/type-bug.md` | Bug-specific additional sections template |
| `references/type-infra.md` | Infrastructure/ops additional sections template |
| `references/type-techdebt.md` | Tech debt/refactoring additional sections template |
| `references/scoring-rubric.md` | Section scoring table, formula, health bands, automatic flags |
| `references/good-examples.md` | Before/after ticket examples for all 4 types |
| `skills/jira-ticket-writer/SKILL.md` | Writer skill — interview + draft-and-critique modes |
| `skills/jira-ticket-analyzer/SKILL.md` | Analyzer skill — fetch, score, research, rewrite |
| `skills/jira-ticket-refiner/SKILL.md` | Refiner skill — surgical suggestions on close drafts |
| `tests/prompts/vague-ticket-input.txt` | Test: thin input triggers interview mode |
| `tests/prompts/existing-bad-ticket.txt` | Test: bad ticket scores below 5, full rewrite proposed |
| `tests/prompts/good-brain-dump.txt` | Test: rich input triggers draft-and-critique, minimal gaps |
| `README.md` | Installation instructions, usage examples, plugin overview |
| `LICENSE` | MIT license |

---

## Task 1: Plugin Scaffold

**Files:**
- Create: `.claude-plugin/plugin.json`
- Create: `README.md`
- Create: `LICENSE`

- [ ] **Step 1: Create plugin metadata**

Create `.claude-plugin/plugin.json`:
```json
{
  "name": "jira-ticket-writer",
  "description": "Tools for writing, analyzing, and refining Jira tickets with consistent structure and quality",
  "version": "1.0.0",
  "author": {
    "name": "Team Elk"
  },
  "license": "MIT",
  "keywords": ["jira", "tickets", "user-stories", "agile"]
}
```

- [ ] **Step 2: Create LICENSE**

Create `LICENSE` with MIT license text, copyright 2026 Team Elk.

- [ ] **Step 3: Create README.md**

Create `README.md` with:
- Plugin name and one-line description
- Installation: `claude plugins install /path/to/jira-ticket-writer`
- Three skills listed with trigger examples
- Prerequisite note: Atlassian MCP integration is optional but enables Jira read/write

- [ ] **Step 4: Commit**

```bash
git add .claude-plugin/plugin.json README.md LICENSE
git commit -m "feat: add plugin scaffold with metadata, README, and license"
```

---

## Task 2: Universal Skeleton Reference

**Files:**
- Create: `references/universal-skeleton.md`

- [ ] **Step 1: Create universal skeleton**

Create `references/universal-skeleton.md` containing:

1. The complete template with all 6 sections (User Story, Context, Capability, AC, DoD, Dev Notes)
2. Section rules copied from the spec:
   - User Story: must specify persona, must include "so that" value statement
   - Context: 2-3 sentences max, answers "why now?"
   - Capability: implementation-free language only — flag file names, function names, UI elements
   - Acceptance Criteria: yes/no testable, 3-7 items sweet spot
   - Definition of Done: quality gates, not feature completeness
   - Dev Notes: optional, implementation language welcome here
3. Section ordering rule: User Story → Context → Capability → AC → DoD → Dev Notes → type-specific sections
4. The Jira field mapping (summary = condensed capability under 120 chars, description = full markdown)

- [ ] **Step 2: Commit**

```bash
git add references/universal-skeleton.md
git commit -m "feat: add universal ticket skeleton reference"
```

---

## Task 3: Type-Specific Reference Files

**Files:**
- Create: `references/type-bug.md`
- Create: `references/type-infra.md`
- Create: `references/type-techdebt.md`

- [ ] **Step 1: Create bug template reference**

Create `references/type-bug.md` with three additional sections:
- `## Reproduction Steps` — numbered steps to reproduce
- `## Actual vs. Expected Behavior` — table format with Actual and Expected rows
- `## Environment` — environment details, logs, monitoring dashboard links

Include a note: these sections append after Dev Notes in the ticket.

- [ ] **Step 2: Create infra/ops template reference**

Create `references/type-infra.md` with three additional sections:
- `## Affected Services` — bulleted list of service names
- `## Rollback Plan` — how to undo if something goes wrong
- `## Verification Steps` — numbered steps to confirm the change worked

- [ ] **Step 3: Create tech debt template reference**

Create `references/type-techdebt.md` with two additional sections:
- `## Current State` — what exists today and what's wrong with it
- `## Why Now` — business justification for this refactor at this time

- [ ] **Step 4: Commit**

```bash
git add references/type-bug.md references/type-infra.md references/type-techdebt.md
git commit -m "feat: add type-specific ticket template references"
```

---

## Task 4: Scoring Rubric Reference

**Files:**
- Create: `references/scoring-rubric.md`

- [ ] **Step 1: Create scoring rubric**

Create `references/scoring-rubric.md` containing:

1. **Section scoring table** — each of the 7 sections with Weight, Good/Weak/Missing criteria (directly from spec lines 224-232)

2. **Scoring formula:**
   - Each section: 0 (missing), 1 (weak), 2 (good)
   - Weight factors: High = 2x (User Story, Capability, AC), Medium = 1.5x (Context, DoD, Type-specific), Low = 1x (Dev Notes)
   - Dev Notes excluded from denominator (optional bonus)
   - Max required score: (3 × 2 × 2) + (3 × 1.5 × 2) = 21
   - Formula: `min(10, round(raw_score / 21 * 9) + 1)`

3. **Health bands:** 8-10 ready, 5-7 needs refiner, 1-4 needs analyzer rewrite

4. **Automatic flags:**
   - More than 7 AC → suggest splitting
   - Implementation language in Capability → rewrite
   - No persona in User Story → prompt
   - Missing "so that" → prompt
   - Non-testable AC items → rewrite

- [ ] **Step 2: Commit**

```bash
git add references/scoring-rubric.md
git commit -m "feat: add scoring rubric reference with formula and flags"
```

---

## Task 5: Good Examples Reference

**Files:**
- Create: `references/good-examples.md`

- [ ] **Step 1: Create before/after examples**

Create `references/good-examples.md` with four before/after pairs, one per ticket type. Use the examples developed during brainstorming (based on real AET tickets):

1. **Feature example** — based on AET-938 (QBO setup page routing). Before: two bullet points, no AC. After: full template with persona, capability, 3 AC items.

2. **Bug example** — based on AET-1134 (FX variance sync). Before: actual/expected but no repro steps. After: full template with reproduction steps, actual vs expected table, environment section.

3. **Infra/Ops example** — based on AET-1111 (S2S auth credentials). Before: two sentences + environment list. After: full template with affected services, rollback plan, verification steps.

4. **Tech Debt example** — based on AET-1135 (parallelize autosync). Before: implementation notes disguised as ticket. After: full template with current state, why now, user-focused capability.

Each example should show the before text, then the after text, with a brief note highlighting what changed and why.

- [ ] **Step 2: Commit**

```bash
git add references/good-examples.md
git commit -m "feat: add before/after ticket examples for all four types"
```

---

## Task 6: Writer Skill

**Files:**
- Create: `skills/jira-ticket-writer/SKILL.md`

- [ ] **Step 1: Create writer SKILL.md**

Create `skills/jira-ticket-writer/SKILL.md` with:

**Frontmatter:**
```yaml
---
name: jira-ticket-writer
description: "Use when creating new Jira tickets, writing user stories, or drafting tickets. Triggers on: 'write a ticket', 'create a ticket for', 'draft a Jira ticket', 'I need a ticket for', or when the user provides raw context (brain dump, notes) and wants it structured as a ticket."
---
```

**Body structure:**

1. **Overview** — one-line purpose statement
2. **Input Richness Detection** — the heuristic: fewer than 3 sentences + no structured content = Interview mode, otherwise Draft-and-Critique
3. **Interview Mode** — the 5 questions (persona, capability, context/value, AC seeds, dev notes), ask one at a time
4. **Draft-and-Critique Mode** — structure the input into the template, flag gaps
5. **Ticket Type Detection** — ask the user with pre-selection for obvious types (mentions "error"/"broken" → Bug). State that Feature type uses universal skeleton only.
6. **Drafting Instructions** — read `references/universal-skeleton.md`, read relevant `references/type-*.md` (skip for Feature). Apply template. Include section length guidelines (Context: 2-3 sentences, Capability: 1-3 sentences, AC: 3-7 items).
7. **Gap Check** — read `references/scoring-rubric.md`, score each section, present inline warnings for Weak/Missing sections
8. **Review Loop** — present draft, ask "Does this look right? What would you change?", incorporate feedback, re-present
9. **Jira Push** — always offer. If pushing: summary = condensed capability under 120 chars, description = full markdown. If MCP unavailable, present text for manual copy.

Key constraints to encode in the skill:
- Capability section MUST be implementation-free. If it mentions file names, function names, or UI elements, rewrite it.
- Every User Story MUST have a "so that" clause.
- One question at a time in Interview mode.

- [ ] **Step 2: Commit**

```bash
git add skills/jira-ticket-writer/SKILL.md
git commit -m "feat: add jira-ticket-writer skill with interview and draft-and-critique modes"
```

---

## Task 7: Analyzer Skill

**Files:**
- Create: `skills/jira-ticket-analyzer/SKILL.md`

- [ ] **Step 1: Create analyzer SKILL.md**

Create `skills/jira-ticket-analyzer/SKILL.md` with:

**Frontmatter:**
```yaml
---
name: jira-ticket-analyzer
description: "Use when pointed at an existing Jira ticket that needs improvement. Triggers on: a Jira issue key (e.g., AET-1077), a Jira URL, 'analyze this ticket', 'what's wrong with this ticket', 'improve this ticket', or 'look at [KEY]'."
---
```

**Body structure:**

1. **Overview** — fetches an existing ticket, scores it, proposes improved version
2. **Fetch** — use Jira MCP tools (`jira_get_issue` or `jira_tech_get_issue`) to fetch ticket by key or URL. Fallback: if MCP unavailable, ask developer to paste ticket content.
3. **Score** — read `references/scoring-rubric.md` and `references/universal-skeleton.md`. Score each section. Present scorecard with ✅/⚠️/❌ per section and overall numeric score.
4. **Research** — follow up to 3 links in the ticket description. Use `confluence_get_page` for Confluence links, `jira_get_issue` for related Jira tickets. Use findings to enrich Context and Dev Notes in the rewrite.
5. **Rewrite** — read relevant `references/type-*.md` and `references/good-examples.md`. Propose improved version. Mark suggested content with `[SUGGESTED]` so the developer knows what was inferred vs. preserved.
6. **Review Loop** — present rewrite, ask "Does this look right? What would you change?", incorporate feedback
7. **Jira Push** — always offer to update the ticket. Use `jira_update_issue` with description field. Preserve existing labels/components/priority.

- [ ] **Step 2: Commit**

```bash
git add skills/jira-ticket-analyzer/SKILL.md
git commit -m "feat: add jira-ticket-analyzer skill with scoring and rewrite"
```

---

## Task 8: Refiner Skill

**Files:**
- Create: `skills/jira-ticket-refiner/SKILL.md`

- [ ] **Step 1: Create refiner SKILL.md**

Create `skills/jira-ticket-refiner/SKILL.md` with:

**Frontmatter:**
```yaml
---
name: jira-ticket-refiner
description: "Use when a ticket draft exists and needs polish — not a full rewrite, just targeted fixes. Triggers on: 'refine this ticket', 'tighten this up', 'polish this draft', 'review my ticket', or when the user provides ticket text and asks for feedback."
---
```

**Body structure:**

1. **Overview** — makes surgical suggestions on a ticket that's already close, not a full rewrite
2. **Input** — accept ticket text inline or Jira key. If key provided, fetch via MCP (fallback: ask for paste).
3. **Quick Score** — read `references/scoring-rubric.md`. Score sections. Only surface sections that score Weak or Missing — don't comment on sections that are already Good.
4. **Targeted Suggestions** — read `references/universal-skeleton.md` and relevant `references/type-*.md`. For each Weak/Missing section, provide a specific suggestion:
   - Quote the problematic text
   - Explain what's wrong (referencing the rubric criteria)
   - Propose a concrete rewrite
   - Example: "AC #3 'works correctly' isn't testable — rephrase as: 'QBO card displays current connection status matching API state'"
5. **Accept/Reject** — present suggestions one at a time. Developer accepts or rejects each.
6. **Apply and Present** — apply accepted changes, present final version
7. **Jira Push** — always offer to update (graceful fallback if no MCP)

Key distinction to encode: the refiner does NOT rewrite good sections. It only touches what's broken. If the ticket scores 8+, say so and suggest no changes.

- [ ] **Step 2: Commit**

```bash
git add skills/jira-ticket-refiner/SKILL.md
git commit -m "feat: add jira-ticket-refiner skill with targeted suggestions"
```

---

## Task 9: Test Prompts

**Files:**
- Create: `tests/prompts/vague-ticket-input.txt`
- Create: `tests/prompts/existing-bad-ticket.txt`
- Create: `tests/prompts/good-brain-dump.txt`

- [ ] **Step 1: Create vague input test**

Create `tests/prompts/vague-ticket-input.txt`:
```
Write a ticket for fixing the sync thing
```

**Expected behavior:** Triggers Interview mode (fewer than 3 sentences, no structured content). Skill should ask clarifying questions starting with "Who benefits from this?"

- [ ] **Step 2: Create bad ticket test**

Create `tests/prompts/existing-bad-ticket.txt`:
```
Analyze this ticket:

Summary: Add S2S Auth Credentials to AWS for Accounting Integrations
Description: Adding S2S Internal Auth Token generation to Accounting Integrations, and will deprecate our use of Okta. This requires adding the S2S internal Auth client secrets to AWS Secrets manager for the respective environments (Staging, Tour, Production)
```

**Expected behavior:** Triggers analyzer mode. Should score below 5 (missing User Story format, no AC, no DoD, no rollback plan). Should propose a full rewrite with all required sections.

- [ ] **Step 3: Create good brain dump test**

Create `tests/prompts/good-brain-dump.txt`:
```
Write a ticket for this:

Our autosync job processes integrations sequentially and at 3000+ companies it's hitting the 1-hour timeout. We need to parallelize it using errgroup with bounded concurrency (limit 20). This affects the accounting team who relies on daily syncs completing on time. We should add atomic counters for job-level metrics and set a 2-hour activeDeadlineSeconds on the Helm cronjob. The main risk is data corruption from concurrent processing — we need to make sure that doesn't happen.
```

**Expected behavior:** Triggers Draft-and-Critique mode (rich input with multiple sentences, technical details, links). Should pre-select Tech Debt type. Should produce a structured ticket with minimal gaps (most sections derivable from input).

- [ ] **Step 4: Commit**

```bash
git add tests/prompts/
git commit -m "feat: add test prompt scenarios for writer and analyzer"
```

---

## Task 10: Final Integration Check

- [ ] **Step 1: Verify file structure matches spec**

Run: `find /Users/dbetty/Code/jira-ticket-writer -not -path '*/.git/*' -not -path '*/.idea/*' | sort`

Verify all files from the spec's directory tree exist.

- [ ] **Step 2: Verify all reference file cross-references are valid**

Check that every `references/*.md` file mentioned in the SKILL.md files actually exists at that path.

- [ ] **Step 3: Verify YAML frontmatter is valid**

Check that each SKILL.md has valid `name` and `description` fields in the `---` delimited frontmatter.

- [ ] **Step 4: Commit any fixes**

If anything was off, fix and commit.

- [ ] **Step 5: Tag the release**

```bash
git tag -a v1.0.0 -m "Phase 1: jira-ticket-writer plugin with writer, analyzer, and refiner skills"
```
