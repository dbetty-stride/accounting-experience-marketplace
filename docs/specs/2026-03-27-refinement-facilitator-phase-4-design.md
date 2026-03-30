# Refinement Facilitator — Phase 4 Design

## Overview

Phase 4 adds a `jira-refinement-facilitator` skill that helps teams align on ticket requirements without painful meetings. Two modes: prep (pre-meeting analysis that does 80% of the work) and live (guided section-by-section walkthrough during the meeting).

This skill directly addresses three objections to refinement:
- **Time** → prep does the heavy lifting, meeting is 5-15 minutes per ticket
- **Bureaucracy** → lightweight, just answering focused questions, not a ceremony
- **Bad experiences** → structured walkthrough prevents bikeshedding, disagreements are captured not debated

## Design Principles

- **The meeting is confirmation, not creation** — prep mode does the analysis so the team just reviews and approves
- **Section-by-section, no tangents** — live mode walks through one section at a time and moves on
- **Capture disagreements, don't resolve them** — when the team splits, record both positions as an open question and keep moving
- **5-15 minutes per ticket** — if it takes longer, the ticket probably needs to be split

## Plugin Structure Changes

### New Files

| File | Purpose |
|------|---------|
| `skills/jira-refinement-facilitator/SKILL.md` | Refinement facilitator skill — prep and live modes |
| `references/refinement-guide.md` | Facilitation logic: pacing rules, disagreement capture, section walkthrough order |
| `commands/refine-session.md` | Slash command: `/refine-session` |
| `tests/prompts/refinement-prep-single.txt` | Test: prep mode with one ticket |
| `tests/prompts/refinement-prep-batch.txt` | Test: prep mode with multiple tickets |
| `tests/prompts/refinement-live.txt` | Test: live mode walkthrough |

### Command Content: refine-session.md

```markdown
---
description: Facilitate team ticket refinement — prep analysis or live guided session
---

Use the jira-refinement-facilitator skill to facilitate refinement: $ARGUMENTS
```

### Modified Files

| File | Change |
|------|--------|
| `.claude-plugin/plugin.json` | Bump version to 1.3.0, add "facilitating refinement" to description |
| `.claude-plugin/marketplace.json` | Bump version to 1.3.0, update description |

### Unchanged Files

All existing skills (writer, analyzer, refiner, enricher, chaos-to-ticket), all existing references, existing commands, and existing test prompts remain unchanged.

## Skill Design: jira-refinement-facilitator

### YAML Frontmatter

```yaml
---
name: jira-refinement-facilitator
description: "Use when a ticket or set of tickets needs group refinement — aligning the team on requirements, acceptance criteria, and scope. Triggers on: 'refine this with the team', 'prep for refinement', 'facilitate refinement', 'let's refine these tickets', or before a sprint planning session. Two modes: prep (pre-meeting analysis) and live (guided team walkthrough)."
---
```

### Mode Detection

| Signal | Mode |
|--------|------|
| Developer says "prep", "before the meeting", or provides multiple ticket keys | **Prep** |
| Developer says "let's refine this", "we're in a meeting", or provides a single ticket | **Live** |
| Ambiguous | Ask: "Are you prepping for a meeting, or is the team here now?" |

### Prep Mode

**Input:** One or more Jira ticket keys (e.g., "prep AET-1137 AET-1138 AET-1140")

**Per-ticket process:**
1. Fetch the ticket via MCP
2. Run the analyzer's scoring (scorecard per section using `references/scoring-rubric.md`)
3. Run the enricher's research (hierarchy walk, Confluence, GitHub per `references/research-strategy.md`)
4. Produce a draft using `references/universal-skeleton.md` + type-specific sections
5. Identify **questions for the team** — gaps that require group input, not just research

**Questions for the team** are gaps the skill found that require human judgment:
- "No acceptance criteria exist. What does 'done' look like for this?"
- "The ticket mentions both QBO and Xero — is this one ticket or should it be split?"
- "No persona specified. Who is the end user?"
- "Scope unclear: does this include error handling for token refresh failures, or just the happy path?"

**Per-ticket output format:**

```
## AET-1137 — Update List Connections endpoint

**Score: 5/10** — Has gaps

**Questions for the team (3):**
1. [Question — what the skill couldn't resolve alone]
2. [Question]
3. [Question]

**Proposed draft:** [full ticket using universal skeleton]
```

**Multi-ticket refinement agenda:**

When multiple tickets are provided, produce a prioritized agenda:
- Ordered by score (worst first — those need the most discussion)
- Tickets scoring 8+ are flagged: "Looks ready — quick confirmation only"
- Estimated time per ticket based on score: 8+ = 2 min, 5-7 = 10 min, 1-4 = 15 min
- Total estimated session time shown at the top

### Live Mode

**Input:** A single ticket key. If prep was run beforehand, pick up where prep left off (use the same draft and questions). If no prep, do a quick fetch + score first.

**Section-by-section walkthrough:**

Walk through each section of the universal skeleton in order. For each section:

1. **Present** what exists (from the original ticket, the prep draft, or enriched content)
2. **Ask** a focused question: "Does this look right, or should it change?"
3. **Capture** the team's response
4. **Move on** — don't linger

Example flow:
```
Section: User Story
Current: "As a CSO agent, I want to see integration names..."
→ "Does this user story capture the right persona and value? Any changes?"
Team: "Looks good" → keep, move on
Team: "Should be 'support engineer' not 'CSO agent'" → update, move on
```

**If the team decides this should be a spike:** Switch to `references/spike-template.md` and walk through Goal, Context, Timebox, Expected Deliverables, and Dev Notes instead.

**Handling disagreements:**

When the team disagrees, do NOT try to resolve it:
- Capture both positions
- Mark as open question: `⚠️ Open question: [topic]. [Position A] vs [Position B]. Needs decision from [owner if known].`
- Move to the next section

**Pacing:**

Read `references/refinement-guide.md` for pacing rules:
- If the team spends more than 3 minutes on a section, prompt: "We've been on this section for a bit. Want to capture what we have and move on?"
- Target: 5-15 minutes per ticket total
- If the ticket has more than 7 AC items after walkthrough, suggest splitting

**End of session:**

After all sections are walked through:
1. Present the complete refined ticket
2. List any open questions that still need resolution
3. Ask: "Does this look good to commit?"
4. Offer to update in Jira

### Integration with Existing Skills

| Existing Skill/Reference | How the Facilitator Uses It |
|--------------------------|---------------------------|
| Analyzer (scoring logic) | Prep mode scores each section to produce the scorecard |
| Enricher (research logic) | Prep mode walks the hierarchy and fetches Confluence/GitHub context |
| `references/universal-skeleton.md` | Section-by-section walkthrough follows the skeleton's ordering |
| `references/scoring-rubric.md` | Both modes use the rubric to score and identify gaps |
| `references/research-strategy.md` | Prep mode follows the research strategy for context gathering |
| `references/spike-template.md` | If team decides a ticket should be a spike, switches to this template |
| Type-specific references | Applied based on detected ticket type |

The facilitator is a **coordinator**, not a creator. It orchestrates existing references and patterns.

### Reference File Loading

| Mode | Step | Files Loaded |
|------|------|-------------|
| Prep | Scoring (step 2) | `references/scoring-rubric.md`, `references/universal-skeleton.md` |
| Prep | Research (step 3) | `references/research-strategy.md` |
| Prep | Drafting (step 4) | `references/universal-skeleton.md` + relevant `references/type-*.md` |
| Live | Walkthrough | `references/refinement-guide.md`, `references/universal-skeleton.md` |
| Live | If spike | `references/spike-template.md` |

### Key Constraints

- Prep mode produces output that can be shared (e.g., pasted into Slack or a meeting doc) before the meeting
- Live mode walks through ONE section at a time — never present the whole ticket and ask "thoughts?"
- Disagreements are captured, not resolved. The skill does not take sides.
- If a section takes more than 3 minutes, prompt to move on
- If the ticket ends up with more than 7 AC items, suggest splitting
- The skill does NOT score the ticket during live mode — scoring is for prep. Live mode is about team alignment, not quality assessment.
- Open questions from live mode are listed at the end, not buried in the ticket

### Jira Push

Same pattern as all other skills:
- summary = condensed capability or goal, under 120 characters
- description = full refined ticket as markdown, including any open questions
- Preserve existing labels, components, priority
- Graceful MCP fallback

## Refinement Guide (Shared Reference)

Stored in `references/refinement-guide.md`. Contains facilitation logic that the skill references during live mode.

### Section Walkthrough Order

Follow the universal skeleton ordering:
1. User Story — persona, capability, value
2. Context — why now
3. Capability — what the user needs (implementation-free)
4. Acceptance Criteria — testable conditions
5. Definition of Done — quality gates
6. Dev Notes — implementation context (optional)
7. Type-specific sections (if applicable)

### Pacing Rules

- Target 5-15 minutes per ticket
- 3-minute section warning: "We've been on this section for a bit. Want to capture what we have and move on?"
- If the team agrees to move on, capture the current state and note it may need revisiting
- Don't rush sections where the team is making productive progress — the 3-minute prompt is a nudge, not a hard cutoff

### Disagreement Capture Format

```
⚠️ Open question: [topic]
- Position A: [description] (raised by [name if known])
- Position B: [description] (raised by [name if known])
- Needs decision from: [owner if known, otherwise "team"]
```

### Questions for the Team (Prep Output)

Questions should be:
- Specific enough to answer in 1-2 minutes
- Not answerable by research (those should have been resolved during prep)
- Framed as choices when possible ("Should this include X, or is that a separate ticket?")
- Ordered by importance (most critical gaps first)

### Anti-Patterns to Avoid

- Don't let the team redesign the architecture during refinement — that's a separate conversation
- Don't let one person dominate — if the driver notices this, prompt: "Anyone else have thoughts on this section?"
- Don't re-score the ticket during live mode — the team is here to align, not to grade
- Don't force consensus on open questions — capture and move on

## Routing Rule Update

The routing rule is extended:
- User wants to **facilitate team refinement** or mentions "refinement", "sprint planning prep", "let's refine" → refinement-facilitator
- User pastes **unstructured chaos** → chaos-to-ticket
- User mentions **context, research, enrichment** → enricher
- User wants **scoring and a rewrite** → analyzer
- User wants **targeted fixes** → refiner
- User wants to **write a ticket from known requirements** → writer

### Disambiguation: facilitator vs. refiner

The refiner makes surgical suggestions on a single ticket. The facilitator guides a team through aligning on requirements. If the developer is alone and has a draft that needs polish → refiner. If the team is together (or prepping for a meeting) → facilitator.

## Test Scenarios

### refinement-prep-single.txt

A single ticket key for prep mode. Expected:
- Skill runs in prep mode
- Fetches ticket, scores it, runs enricher research
- Produces scorecard + draft + questions for the team
- Output is shareable (could be pasted into Slack)

### refinement-prep-batch.txt

Three ticket keys for prep mode. Expected:
- Skill processes all three tickets
- Produces a prioritized refinement agenda (worst-scored first)
- Tickets scoring 8+ flagged as "quick confirmation only"
- Total estimated session time shown

### refinement-live.txt

A single ticket key for live mode. Expected:
- Skill walks through sections one at a time
- Pauses after each section for team input
- If disagreement is simulated, captures it as open question
- Presents complete refined ticket at the end with open questions listed

## Future Considerations

- **Sprint-level analytics**: A future enhancement could score all tickets in a sprint and produce a "refinement health" report — how many are ready vs. need work.
- **Recurring refinement sessions**: Integration with sprint cadence so the skill auto-preps tickets assigned to the next sprint.
- **Team velocity context**: If the team tracks velocity, the facilitator could flag tickets that seem too large based on historical data.
