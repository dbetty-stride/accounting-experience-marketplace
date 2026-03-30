# Refinement Facilitator — Phase 4 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a `jira-refinement-facilitator` skill with two modes — prep (pre-meeting analysis with scorecard, draft, and questions) and live (guided section-by-section team walkthrough with disagreement capture and pacing).

**Architecture:** One new skill, one new reference file (refinement guide), one new slash command, plus updates to scoring rubric and plugin metadata. The skill reads existing shared references (scoring rubric, research strategy, universal skeleton, type-specific templates, spike template) rather than calling other skills.

**Tech Stack:** Claude Code plugin system, Markdown, YAML frontmatter, Atlassian MCP (Jira + Confluence), GitHub MCP (optional)

---

## File Map

| File | Action | Responsibility |
|------|--------|---------------|
| `references/refinement-guide.md` | Create | Facilitation logic: section walkthrough order, pacing rules, disagreement capture format, questions guidance, anti-patterns |
| `skills/jira-refinement-facilitator/SKILL.md` | Create | Facilitator skill — mode detection, prep mode, live mode |
| `commands/refinement-session.md` | Create | Slash command: `/refinement-session` |
| `references/scoring-rubric.md` | Modify (Usage by Skill section) | Add facilitator entry |
| `.claude-plugin/plugin.json` | Modify | Bump version to 1.3.0, update description |
| `.claude-plugin/marketplace.json` | Modify | Bump version to 1.3.0, update description |
| `tests/prompts/refinement-prep-single.txt` | Create | Test: prep mode with one ticket |
| `tests/prompts/refinement-prep-batch.txt` | Create | Test: prep mode with multiple tickets |
| `tests/prompts/refinement-live.txt` | Create | Test: live mode walkthrough |

---

## Task 1: Refinement Guide Reference

**Files:**
- Create: `references/refinement-guide.md`

- [ ] **Step 1: Create refinement guide**

Create `references/refinement-guide.md` containing the facilitation logic the skill references during live mode. All content comes from the spec (lines 205-249):

**Title:** "Refinement Guide" — one-line overview: "Facilitation logic for the refinement facilitator skill. Referenced during live mode walkthroughs."

**Section Walkthrough Order:**

Follow the universal skeleton ordering:
1. User Story — persona, capability, value
2. Context — why now
3. Capability — what the user needs (implementation-free)
4. Acceptance Criteria — testable conditions
5. Definition of Done — quality gates
6. Dev Notes — implementation context (optional)
7. Type-specific sections (if applicable)

**Pacing Rules:**
- Target 5-15 minutes per ticket
- After 3+ back-and-forth exchanges on a single section without resolution, prompt: "We've been on this section for a bit. Want to capture what we have and move on?"
- If the team agrees to move on, capture the current state and note it may need revisiting
- Don't interrupt sections where the team is making productive progress — the prompt is a nudge, not a hard cutoff

**Disagreement Capture Format:**

```
⚠️ Open question: [topic]
- Position A: [description] (raised by [name if known])
- Position B: [description] (raised by [name if known])
- Needs decision from: [owner if known, otherwise "team"]
```

**Questions for the Team (Prep Output):**

Questions should be:
- Specific enough to answer in 1-2 minutes
- Not answerable by research (those should have been resolved during prep)
- Framed as choices when possible ("Should this include X, or is that a separate ticket?")
- Ordered by importance (most critical gaps first)

**Anti-Patterns to Avoid:**
- Don't let the team redesign the architecture during refinement — that's a separate conversation
- Don't let one person dominate — if the driver notices this, prompt: "Anyone else have thoughts on this section?"
- Don't re-score the ticket during live mode — the team is here to align, not to grade
- Don't force consensus on open questions — capture and move on

- [ ] **Step 2: Commit**

```bash
git add references/refinement-guide.md
git commit -m "feat: add refinement guide reference with facilitation logic and pacing rules"
```

---

## Task 2: Refinement Facilitator Skill

**Files:**
- Create: `skills/jira-refinement-facilitator/SKILL.md`

- [ ] **Step 1: Create the skill**

Create `skills/jira-refinement-facilitator/SKILL.md`. This is the most complex skill in the plugin — it has two modes. Follow the existing skill format (check `skills/jira-ticket-enricher/SKILL.md` for conventions: YAML frontmatter, numbered steps, horizontal rule separators, prescriptive language).

**Frontmatter (exact content from spec):**
```yaml
---
name: jira-refinement-facilitator
description: "Use when a ticket or set of tickets needs group refinement — aligning the team on requirements, acceptance criteria, and scope. Triggers on: 'refine this with the team', 'prep for refinement', 'facilitate refinement', 'let's refine these tickets', or before a sprint planning session. Two modes: prep (pre-meeting analysis) and live (guided team walkthrough)."
---
```

**Body structure:**

**Overview:** One sentence about facilitating team ticket refinement with two modes.

**Step 1 — Detect Mode:**

Mode detection table (from spec lines 69-73):
- "prep", "before the meeting", "prepare for refinement" → Prep
- "let's refine this now", "we're in a meeting", "the team is here" → Live
- Ticket key(s) with no mode keyword → Ask: "Are you prepping for a meeting, or is the team here now?"

**Step 2 — Prep Mode (if prep):**

Per-ticket process (6 sub-steps from spec lines 79-85):
1. Fetch ticket via MCP (fields: summary, description, issuetype, status, labels, priority, parent, issuelinks)
2. Read `references/scoring-rubric.md` and `references/universal-skeleton.md`. Score each section.
3. Read `references/research-strategy.md`. Walk hierarchy (max 5 levels), fetch Confluence (up to 3, hierarchy budget), search GitHub, detect unreachable links.
4. Produce draft using `references/universal-skeleton.md` + relevant `references/type-*.md`
5. Identify questions for the team — gaps requiring group input
6. Present prep output. Ask: "Does this capture the right gaps? Any questions you'd add or remove?" Incorporate feedback.

Per-ticket output format (from spec lines 93-106): scorecard + questions + proposed draft.

Multi-ticket refinement agenda (from spec lines 108-114): prioritized by score, 8+ = "quick confirmation only", time estimates, total session time.

**Step 3 — Live Mode (if live):**

Input: single ticket key. If same-session prep exists, use it. Otherwise quick fetch + assess (not a formal scorecard).

Read `references/refinement-guide.md`. Walk through each section of the universal skeleton:
1. Present what exists
2. Ask focused question
3. Capture response
4. Move on

If team decides it's a spike: switch to `references/spike-template.md`.

Disagreement handling: capture both positions as open question using format from refinement-guide.md. Don't resolve.

Pacing: after 3+ exchanges without resolution on a section, prompt to move on.

End of session: present complete ticket, list open questions, ask "Does this look good to commit?", offer Jira push.

**Key Constraints section** (all 8 items from spec lines 186-195).

**Key Distinction from Refiner:** The refiner makes surgical suggestions on a single ticket alone. The facilitator guides a team through aligning on requirements.

**Reference Files table:**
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

Keep under 350 lines. Be prescriptive.

- [ ] **Step 2: Commit**

```bash
git add skills/jira-refinement-facilitator/SKILL.md
git commit -m "feat: add jira-refinement-facilitator skill with prep and live modes"
```

---

## Task 3: Slash Command

**Files:**
- Create: `commands/refinement-session.md`

- [ ] **Step 1: Create command**

Create `commands/refinement-session.md` with exactly this content:

```markdown
---
description: Facilitate team ticket refinement — prep analysis or live guided session
---

Use the jira-refinement-facilitator skill to facilitate refinement: $ARGUMENTS
```

- [ ] **Step 2: Commit**

```bash
git add commands/refinement-session.md
git commit -m "feat: add /refinement-session slash command"
```

---

## Task 4: Update Scoring Rubric

**Files:**
- Modify: `references/scoring-rubric.md` (Usage by Skill section)

- [ ] **Step 1: Add facilitator entry**

Read `references/scoring-rubric.md`. Find the "Usage by Skill" section — it currently has entries for Analyzer, Refiner, Writer, Enricher, and Chaos-to-Ticket. After the Chaos-to-Ticket entry, add:

```markdown
### Facilitator
Prep mode reads this rubric to score each section and produce a scorecard with gap analysis. Live mode does not produce a formal scorecard — it uses section definitions internally to guide the walkthrough, presenting sections to the team for discussion rather than grading.
```

Maintain the blank line before the "## Examples" heading.

- [ ] **Step 2: Commit**

```bash
git add references/scoring-rubric.md
git commit -m "feat: add facilitator to scoring rubric usage section"
```

---

## Task 5: Update Plugin Metadata

**Files:**
- Modify: `.claude-plugin/plugin.json`
- Modify: `.claude-plugin/marketplace.json`

- [ ] **Step 1: Update plugin.json**

Read `.claude-plugin/plugin.json`. Make two changes:
- `"version": "1.2.0"` → `"version": "1.3.0"`
- `"description"` → `"Tools for writing, analyzing, enriching, refining, triaging, and facilitating refinement of Jira tickets with consistent structure and quality"`

- [ ] **Step 2: Update marketplace.json**

Read `.claude-plugin/marketplace.json`. Make three changes:
- `"version": "1.2.0"` in metadata → `"version": "1.3.0"`
- `"description"` in the plugin entry → same as plugin.json
- `"version": "1.2.0"` in the plugin entry → `"version": "1.3.0"`

- [ ] **Step 3: Commit**

```bash
git add .claude-plugin/plugin.json .claude-plugin/marketplace.json
git commit -m "chore: bump version to 1.3.0, update descriptions for Phase 4"
```

---

## Task 6: Test Prompts

**Files:**
- Create: `tests/prompts/refinement-prep-single.txt`
- Create: `tests/prompts/refinement-prep-batch.txt`
- Create: `tests/prompts/refinement-live.txt`

- [ ] **Step 1: Create single-ticket prep test**

Create `tests/prompts/refinement-prep-single.txt`:
```
# Test: Refinement Prep Mode — Single Ticket
# Expected: Runs in prep mode (keyword "prep")
# Expected: Fetches ticket, scores it, researches hierarchy
# Expected: Produces scorecard + draft + questions for the team
# Expected: Presents output for developer review before sharing

Prep for refinement: AET-1137
```

- [ ] **Step 2: Create batch prep test**

Create `tests/prompts/refinement-prep-batch.txt`:
```
# Test: Refinement Prep Mode — Multiple Tickets
# Expected: Runs in prep mode (multiple keys)
# Expected: Processes all three tickets
# Expected: Produces prioritized refinement agenda (worst-scored first)
# Expected: Tickets scoring 8+ flagged as "quick confirmation only"
# Expected: Total estimated session time shown

Prep for refinement: AET-1137 AET-1138 AET-1077
```

- [ ] **Step 3: Create live mode test**

Create `tests/prompts/refinement-live.txt`:
```
# Test: Refinement Live Mode — Team Walkthrough
# Expected: Runs in live mode (keyword "the team is here")
# Expected: Walks through sections one at a time
# Expected: Pauses after each section for team input
# Expected: Presents complete refined ticket at end with open questions

The team is here, let's refine AET-1137
```

- [ ] **Step 4: Commit**

```bash
git add tests/prompts/refinement-prep-single.txt tests/prompts/refinement-prep-batch.txt tests/prompts/refinement-live.txt
git commit -m "feat: add test prompts for refinement facilitator"
```

---

## Task 7: Final Integration Check

- [ ] **Step 1: Verify file structure**

Run: `find /Users/dbetty/Code/jira-ticket-writer -not -path '*/.git/*' -not -path '*/.idea/*' -type f | sort`

Verify all new files exist:
- `references/refinement-guide.md`
- `skills/jira-refinement-facilitator/SKILL.md`
- `commands/refinement-session.md`
- `tests/prompts/refinement-prep-single.txt`
- `tests/prompts/refinement-prep-batch.txt`
- `tests/prompts/refinement-live.txt`

- [ ] **Step 2: Verify cross-references**

Check that `skills/jira-refinement-facilitator/SKILL.md` references:
- `references/refinement-guide.md`
- `references/scoring-rubric.md`
- `references/research-strategy.md`
- `references/universal-skeleton.md`
- `references/spike-template.md`
- `references/type-bug.md`, `references/type-infra.md`, `references/type-techdebt.md`

- [ ] **Step 3: Verify plugin metadata**

Confirm `.claude-plugin/plugin.json` is version 1.3.0 with updated description.
Confirm `.claude-plugin/marketplace.json` is version 1.3.0 with updated description.

- [ ] **Step 4: Verify scoring rubric**

Confirm `references/scoring-rubric.md` has a Facilitator entry in the "Usage by Skill" section.

- [ ] **Step 5: Verify YAML frontmatter**

Check that `skills/jira-refinement-facilitator/SKILL.md` has valid `name: jira-refinement-facilitator` and the full description.

- [ ] **Step 6: Commit any fixes**

If anything was off, fix and commit.

- [ ] **Step 7: Tag the release**

```bash
git tag -a v1.3.0 -m "Phase 4: Refinement Facilitator with prep and live modes"
```
