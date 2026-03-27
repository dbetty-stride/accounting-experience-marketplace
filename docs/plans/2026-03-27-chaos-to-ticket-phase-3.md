# Chaos-to-Ticket — Phase 3 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a `jira-chaos-to-ticket` skill that converts unstructured input (Slack threads, error logs, brain dumps) into structured Jira tickets or spike templates, with triage, signal assessment, duplicate detection, and optional enricher integration.

**Architecture:** One new skill with a 9-step conversational flow, one new reference file (spike template), one new slash command, plus updates to plugin metadata and scoring rubric. The skill references existing shared files (universal skeleton, type-specific templates, research strategy) and produces output using the same patterns as the Phase 1/2 skills.

**Tech Stack:** Claude Code plugin system, Markdown, YAML frontmatter, Atlassian MCP (Jira search + create), GitHub MCP (optional PR search)

---

## File Map

| File | Action | Responsibility |
|------|--------|---------------|
| `references/spike-template.md` | Create | Spike template for low-signal investigation tickets |
| `skills/jira-chaos-to-ticket/SKILL.md` | Create | Chaos-to-ticket skill — 9-step flow |
| `commands/chaos-to-ticket.md` | Create | Slash command: `/chaos-to-ticket` |
| `references/scoring-rubric.md` | Modify (lines 64-73) | Add enricher and chaos-to-ticket to "Usage by Skill" |
| `.claude-plugin/plugin.json` | Modify | Bump version to 1.2.0, update description |
| `.claude-plugin/marketplace.json` | Modify | Bump version to 1.2.0, update description (catch up Phase 2 missed updates) |
| `tests/prompts/chaos-slack-thread.txt` | Create | Test: multi-problem Slack thread |
| `tests/prompts/chaos-error-log.txt` | Create | Test: stack trace with high signal for bug ticket |
| `tests/prompts/chaos-vague-description.txt` | Create | Test: low signal, should produce spike |

---

## Task 1: Spike Template Reference

**Files:**
- Create: `references/spike-template.md`

- [ ] **Step 1: Create spike template**

Create `references/spike-template.md` with this content — the template for low-signal investigation tickets. This is NOT a user story; it is a fundamentally different format from the universal skeleton.

The file should contain:

1. A title and one-line overview: "Template for investigation spikes when signal is too low for a full ticket. Used by the chaos-to-ticket skill when root cause is unknown."

2. The template itself:

```markdown
## Goal
[The specific question(s) this spike must answer.
Must be concrete enough that you know when you're done.]

## Context
[What we know so far — symptoms, when it started, who's affected,
what's been tried. Include links to Slack threads, logs, dashboards.]

## Timebox
[Correlates with complexity and urgency]
- Simple/urgent: 2-4 hours
- Moderate: 1 day
- Complex: 2-3 days

## Expected Deliverables
- [ ] Investigation doc with findings and suggested approach
- [ ] Follow-up Jira tickets for any work identified
- [ ] Decision on next steps (fix now, defer, needs more investigation)

## Dev Notes
[Known clues, prior art, related tickets,
where to start looking]
```

3. A "Key differences from the universal skeleton" section:
   - No User Story — spikes aren't user stories. The Goal section replaces it.
   - No Capability or Acceptance Criteria — the deliverable is knowledge, not a feature.
   - Expected Deliverables replaces Definition of Done — explicitly calls out investigation doc, follow-up tickets, and decision.
   - Timebox is required — spikes must be bounded.

4. A "Jira Field Mapping for Spikes" section:
   - summary = condensed Goal, under 120 characters
   - description = full spike as markdown
   - issuetype = Task
   - labels = `spike` (the one exception to the no-labels rule, so spikes are identifiable)

- [ ] **Step 2: Commit**

```bash
git add references/spike-template.md
git commit -m "feat: add spike template reference for investigation tickets"
```

---

## Task 2: Chaos-to-Ticket Skill

**Files:**
- Create: `skills/jira-chaos-to-ticket/SKILL.md`

- [ ] **Step 1: Create the skill**

Create `skills/jira-chaos-to-ticket/SKILL.md` with:

**Frontmatter (exact content from spec):**
```yaml
---
name: jira-chaos-to-ticket
description: "Use when the user has unstructured input that needs to become a Jira ticket — Slack threads, error logs, stack traces, brain dumps, or vague problem descriptions. Triggers on: 'turn this into a ticket', 'make a ticket from this', 'this Slack thread needs a ticket', or when the user pastes chaotic/unstructured content and wants it actionable. Do NOT use when the developer has already identified a single clear problem and ticket type — use the jira-ticket-writer instead."
---
```

**Body — 9 steps, following the same format as other skills (numbered steps, horizontal rule separators, prescriptive language):**

**Step 1 — Receive Input:** Accept pasted text of any length.

**Step 2 — Classify Input:** Analyze and classify into Slack thread, Error log/stack trace, or Brain dump using the detection signals table from the spec (lines 74-78). Declare interpretation: "This looks like a **[type] about [topic]**. Does that sound right?" HARD GATE: do NOT proceed without developer confirmation.

**Step 3 — Triage (Multi-Problem Only):** Scan for distinct problems. If multiple found, list them and ask the developer which to ticket. If single problem, skip. When multiple problems are selected, process each serially through Steps 4-9 before starting the next.

**Step 4 — Signal Assessment:** For each problem, assess signal level using the table from the spec (lines 107-111): High → bug ticket, Medium → feature/infra ticket, Low → spike. Declare the assessment and let the developer override.

**Step 5 — Duplicate Check:** Search Jira using `jira_tech_search` or `jira_search` with JQL built from key terms and error messages. If related tickets found, present them and ask: duplicate (stop), related (link in Dev Notes), or new (proceed). If no results, proceed.

**Step 6 — Enricher Research (Optional):** Only if ticket is new or related. Read `references/research-strategy.md`. If a related Jira ticket was found, walk up its hierarchy for business context. Search GitHub for PRs. Skip if nothing to research.

**Step 7 — Draft Ticket:** Based on signal:
- High/Medium: read `references/universal-skeleton.md` + relevant `references/type-*.md`. Extract persona, capability, context, AC from the chaos. Mark inferred content with `[SUGGESTED]`, enriched content with `[ENRICHED: source]`.
- Low: read `references/spike-template.md`. Extract investigation question. Estimate timebox.

**Step 8 — Present and Review:** Show draft, ask "Does this look right? What would you change?" Incorporate feedback until approved.

**Step 9 — Jira Push:** Offer to create in Jira. Field mapping: summary = condensed capability/goal under 120 chars, description = full markdown, issuetype = Story (feature), Bug (bug), Task (infra/techdebt), Task + `spike` label (spike). Graceful MCP fallback.

**Key Constraints section** (from spec lines 186-194): all 7 constraints.

**Key Distinction from Writer** section (from spec lines 60-62).

**Reference Files table** at the bottom listing: spike-template.md, universal-skeleton.md, type-bug.md, type-infra.md, type-techdebt.md, research-strategy.md, scoring-rubric.md.

Keep under 300 lines. Be prescriptive.

- [ ] **Step 2: Commit**

```bash
git add skills/jira-chaos-to-ticket/SKILL.md
git commit -m "feat: add jira-chaos-to-ticket skill with classify, triage, assess, and draft"
```

---

## Task 3: Slash Command

**Files:**
- Create: `commands/chaos-to-ticket.md`

- [ ] **Step 1: Create command**

Create `commands/chaos-to-ticket.md` with exactly this content:

```markdown
---
description: Turn unstructured chaos (Slack threads, error logs, brain dumps) into structured Jira tickets
---

Use the jira-chaos-to-ticket skill to process this: $ARGUMENTS
```

- [ ] **Step 2: Commit**

```bash
git add commands/chaos-to-ticket.md
git commit -m "feat: add /chaos-to-ticket slash command"
```

---

## Task 4: Update Scoring Rubric

**Files:**
- Modify: `references/scoring-rubric.md` (lines 64-73, "Usage by Skill" section)

- [ ] **Step 1: Add enricher and chaos-to-ticket entries**

Read `references/scoring-rubric.md`. After the existing "Writer" entry (line 73), add two new entries:

```markdown
### Enricher
Does not score directly. Adds context to tickets that the other skills then evaluate. The rubric's section definitions help the enricher determine which sections are "thin" and need enrichment.

### Chaos-to-Ticket
Uses this rubric indirectly when drafting structured tickets (high/medium signal). The universal skeleton sections and their quality criteria guide the extraction of persona, capability, context, and AC from unstructured input. Does not apply the rubric to spike templates.
```

- [ ] **Step 2: Commit**

```bash
git add references/scoring-rubric.md
git commit -m "feat: add enricher and chaos-to-ticket to scoring rubric usage section"
```

---

## Task 5: Update Plugin Metadata

**Files:**
- Modify: `.claude-plugin/plugin.json`
- Modify: `.claude-plugin/marketplace.json`

- [ ] **Step 1: Update plugin.json**

Read `.claude-plugin/plugin.json`. Make two changes:
- `"version": "1.1.0"` → `"version": "1.2.0"`
- `"description"` → `"Tools for writing, analyzing, enriching, refining, and triaging Jira tickets with consistent structure and quality"`

- [ ] **Step 2: Update marketplace.json**

Read `.claude-plugin/marketplace.json`. Make three changes:
- `"version": "1.0.0"` in metadata → `"version": "1.2.0"`
- `"description"` in the plugin entry → `"Tools for writing, analyzing, enriching, refining, and triaging Jira tickets with consistent structure and quality"`
- `"version": "1.0.0"` in the plugin entry → `"version": "1.2.0"`

- [ ] **Step 3: Commit**

```bash
git add .claude-plugin/plugin.json .claude-plugin/marketplace.json
git commit -m "chore: bump version to 1.2.0, update descriptions for Phase 3"
```

---

## Task 6: Test Prompts

**Files:**
- Create: `tests/prompts/chaos-slack-thread.txt`
- Create: `tests/prompts/chaos-error-log.txt`
- Create: `tests/prompts/chaos-vague-description.txt`

- [ ] **Step 1: Create Slack thread test**

Create `tests/prompts/chaos-slack-thread.txt`:
```
# Test: Chaos-to-Ticket with Multi-Problem Slack Thread
# Expected: Classifies as Slack thread, declares interpretation
# Expected: Triage identifies 2-3 distinct problems
# Expected: Developer picks which to ticket
# Expected: Each selected problem gets a structured ticket
# Expected: Noise (reactions, tangents) is discarded

Turn this Slack thread into tickets:

Alice (10:14 AM): The batch sync for Acme Corp failed again this morning. Context deadline exceeded.
Bob (10:15 AM): Which environment?
Alice (10:15 AM): Production. Same error we saw last week.
Carol (10:18 AM): I'm also seeing that the QBO token refresh is failing silently for EOR customers. No error in the logs, just a 401 on the next API call.
Alice (10:19 AM): Oh that's a separate issue. The sync timeout is specifically for large batches (1000+ employees).
Dave (10:22 AM): +1 on the QBO thing, saw it yesterday too
Bob (10:25 AM): Also unrelated but can someone look at the dashboard? The sync count chart hasn't updated since Friday.
Carol (10:26 AM): Yeah the metrics pipeline might be lagging. Low priority though.
Alice (10:30 AM): Let's focus on the sync timeout first, it's blocking Acme Corp's payroll.
```

- [ ] **Step 2: Create error log test**

Create `tests/prompts/chaos-error-log.txt`:
```
# Test: Chaos-to-Ticket with Error Log (High Signal)
# Expected: Classifies as error log, declares interpretation
# Expected: Signal assessment: High — enough for a bug ticket
# Expected: Produces full bug ticket with repro steps, actual vs expected
# Expected: Stack trace preserved in Dev Notes

Turn this into a ticket:

ERROR 2026-03-25 14:32:01.847 [sync-worker-3] SyncPayrollBatch: context deadline exceeded
  goroutine 142 [running]:
  internal/business/syncs.go:287 +0x1a4
  internal/business/syncs.go:142 +0x8f
  internal/workers/batch.go:56 +0x3c

Customer: Acme Corp (company_id: 12847)
Batch: payroll-2026-03-25-batch-7
Employee count: 1,247
Environment: Production
Last successful sync: 2026-03-24 (with 892 employees — new hires pushed it over)
```

- [ ] **Step 3: Create vague description test**

Create `tests/prompts/chaos-vague-description.txt`:
```
# Test: Chaos-to-Ticket with Vague Description (Low Signal)
# Expected: Classifies as brain dump, declares interpretation
# Expected: Signal assessment: Low — not enough for a bug ticket
# Expected: Produces spike template with investigation question and timebox
# Expected: Does NOT force universal skeleton on a spike

Make a ticket for this:

Something is wrong with the Xero sync for some customers. A few people have complained but we're not sure what's happening. It might be related to the token refresh changes we made last sprint, or it could be a Xero API issue. Nobody has had time to look into it yet.
```

- [ ] **Step 4: Commit**

```bash
git add tests/prompts/chaos-slack-thread.txt tests/prompts/chaos-error-log.txt tests/prompts/chaos-vague-description.txt
git commit -m "feat: add test prompts for chaos-to-ticket skill"
```

---

## Task 7: Final Integration Check

- [ ] **Step 1: Verify file structure**

Run: `find /Users/dbetty/Code/jira-ticket-writer -not -path '*/.git/*' -not -path '*/.idea/*' -type f | sort`

Verify all new files exist:
- `references/spike-template.md`
- `skills/jira-chaos-to-ticket/SKILL.md`
- `commands/chaos-to-ticket.md`
- `tests/prompts/chaos-slack-thread.txt`
- `tests/prompts/chaos-error-log.txt`
- `tests/prompts/chaos-vague-description.txt`

- [ ] **Step 2: Verify cross-references**

Check that `skills/jira-chaos-to-ticket/SKILL.md` references:
- `references/spike-template.md`
- `references/universal-skeleton.md`
- `references/research-strategy.md`
- `references/type-bug.md`, `references/type-infra.md`, `references/type-techdebt.md`

Check that `references/spike-template.md` exists and contains the Jira field mapping for spikes (Task + spike label).

- [ ] **Step 3: Verify plugin metadata**

Confirm `.claude-plugin/plugin.json` is version 1.2.0 with updated description.
Confirm `.claude-plugin/marketplace.json` is version 1.2.0 with updated description.

- [ ] **Step 4: Verify scoring rubric update**

Confirm `references/scoring-rubric.md` has Enricher and Chaos-to-Ticket entries in the "Usage by Skill" section.

- [ ] **Step 5: Verify YAML frontmatter**

Check that `skills/jira-chaos-to-ticket/SKILL.md` has valid `name: jira-chaos-to-ticket` and the full description with the negative trigger ("Do NOT use when the developer has already identified a single clear problem").

- [ ] **Step 6: Commit any fixes**

If anything was off, fix and commit.

- [ ] **Step 7: Tag the release**

```bash
git tag -a v1.2.0 -m "Phase 3: Chaos-to-Ticket with classify, triage, signal assessment, and spike templates"
```
