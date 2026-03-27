# Chaos-to-Ticket — Phase 3 Design

## Overview

Phase 3 adds a `chaos-to-ticket` skill that converts unstructured input — Slack threads, error logs, stack traces, and brain dumps — into structured Jira tickets or spike templates. The skill classifies the input, triages multi-problem inputs, assesses signal level, checks for duplicates, and optionally enriches with hierarchy context before drafting.

## Design Principles

- **Interpret, then confirm** — the skill declares what it thinks the input is and waits for developer confirmation before proceeding
- **Triage, don't guess** — when multiple problems are present, list them and let the developer choose which to ticket
- **Signal drives output** — high signal produces a full bug ticket, medium signal a feature/infra ticket, low signal a spike template
- **Avoid duplicates** — search Jira for related tickets before creating new ones

## Plugin Structure Changes

### New Files

| File | Purpose |
|------|---------|
| `skills/jira-chaos-to-ticket/SKILL.md` | Chaos-to-ticket skill — classify, triage, assess, draft |
| `references/spike-template.md` | Spike template for low-signal investigation tickets |
| `commands/chaos-to-ticket.md` | Slash command: `/chaos-to-ticket` |
| `tests/prompts/chaos-slack-thread.txt` | Test: multi-problem Slack thread |
| `tests/prompts/chaos-error-log.txt` | Test: stack trace with enough signal for a bug ticket |
| `tests/prompts/chaos-vague-description.txt` | Test: low signal, should produce spike |

### Command Content: chaos-to-ticket.md

```markdown
---
description: Turn unstructured chaos (Slack threads, error logs, brain dumps) into structured Jira tickets
---

Use the jira-chaos-to-ticket skill to process this: $ARGUMENTS
```

### Modified Files

| File | Change |
|------|--------|
| `.claude-plugin/plugin.json` | Bump version to 1.2.0, update description to include chaos-to-ticket |
| `.claude-plugin/marketplace.json` | Bump version to 1.2.0, update description (also catch up Phase 2 updates that were missed) |
| `references/scoring-rubric.md` | Add chaos-to-ticket and enricher to the "Usage by Skill" section |

### Unchanged Files

All existing skills (writer, analyzer, refiner, enricher), references (universal skeleton, research strategy, type-specific templates, good examples), existing commands, and existing test prompts remain unchanged.

## Skill Design: jira-chaos-to-ticket

### YAML Frontmatter

```yaml
---
name: jira-chaos-to-ticket
description: "Use when the user has unstructured input that needs to become a Jira ticket — Slack threads, error logs, stack traces, brain dumps, or vague problem descriptions. Triggers on: 'turn this into a ticket', 'make a ticket from this', 'this Slack thread needs a ticket', or when the user pastes chaotic/unstructured content and wants it actionable. Do NOT use when the developer has already identified a single clear problem and ticket type — use the jira-ticket-writer instead."
---
```

### Key Distinction from Writer Skill

The writer expects the developer to know what they want — they either answer interview questions or provide a coherent brain dump. Chaos-to-ticket handles input where the developer doesn't yet know what the ticket should be. The skill figures that out.

### Flow

#### Step 1 — Receive Input

Accept pasted text of any length. The developer may paste a Slack thread, error log, stack trace, brain dump, or any combination.

#### Step 2 — Classify Input

Analyze the input and classify it into one of three categories:

| Input Type | Detection Signals |
|-----------|------------------|
| **Slack thread** | Multiple speakers (names/handles), timestamps, conversational tone, replies/reactions, @mentions |
| **Error log / stack trace** | Stack frames, error codes, log levels (ERROR/WARN), timestamps in log format, service names, HTTP status codes |
| **Brain dump** | Single author, unstructured prose, no conversation markers, no log formatting |

Declare the interpretation to the developer:

> "This looks like a **[type] about [topic]**. Does that sound right?"

**Do NOT proceed past this checkpoint without developer confirmation.** If the developer corrects the classification, accept their correction and proceed accordingly.

#### Step 3 — Triage (Multi-Problem Only)

Scan for distinct problems — different error messages, different features discussed, topic shifts in a conversation.

If multiple problems found, present them:

> "I found **N distinct issues** in this input:
> 1. [Problem summary]
> 2. [Problem summary]
> 3. [Problem summary]
>
> Which ones should I turn into tickets?"

Developer selects one, some, or all. Process each selected problem independently through the remaining steps.

If only one problem found, skip triage and proceed.

#### Step 4 — Signal Assessment

For each selected problem, assess whether there's enough signal for a full ticket or whether a spike is needed:

| Signal Level | Indicators | Output |
|-------------|-----------|--------|
| **High** | Specific error, reproducible conditions described, actual vs expected behavior clear, affected service/endpoint named | Full bug ticket (universal skeleton + bug-specific sections) |
| **Medium** | Clear capability request or infrastructure need, but not a bug | Feature or infra ticket (universal skeleton + type-specific sections) |
| **Low** | Vague symptoms, root cause unknown, "I think it might be...", multiple possible explanations | Spike template |

Declare the signal level and planned ticket type. The developer can override (e.g., "no, make it a spike — we're not sure about the root cause yet").

#### Step 5 — Duplicate Check

Before drafting, search Jira for related tickets using keywords and error messages extracted from the chaos. Use `jira_tech_search` or `jira_search` with a JQL query built from the key terms.

If related tickets found:

> "I found [KEY] which looks related: '[summary]'. Is this a duplicate, related, or a new issue?"

Developer decides:
- **Duplicate** → stop, suggest linking to or commenting on the existing ticket instead
- **Related** → proceed to drafting, include the related ticket in Dev Notes
- **New** → proceed to drafting

If no related tickets found, proceed to drafting.

#### Step 6 — Enricher Research (Optional)

Only triggered if the ticket is new or related (not duplicate).

Follow the research strategy from `references/research-strategy.md`:
- If a related Jira ticket was found, walk up its hierarchy for business context
- Search GitHub for PRs referencing relevant terms
- Use findings to enrich Context and Dev Notes sections

This step is optional — if there's nothing to research (no related tickets, no service identifiers), skip it.

#### Step 7 — Draft Ticket

Based on the signal assessment:

**High or Medium signal → structured ticket:**
- Read `references/universal-skeleton.md`
- Read relevant `references/type-*.md` (bug, infra, techdebt) if applicable
- Extract persona, capability, context, AC from the chaos
- Draft the ticket using the template
- Mark inferred content with `[SUGGESTED]`
- Mark enriched content with `[ENRICHED: source]`

**Low signal → spike template:**
- Read `references/spike-template.md`
- Extract the investigation question from the chaos
- Estimate timebox based on complexity and urgency
- Draft the spike

#### Step 8 — Present and Review

Present the draft ticket(s) to the developer. Ask: "Does this look right? What would you change?"

Incorporate feedback and re-present until approved.

#### Step 9 — Jira Push

Always offer to create the ticket(s) in Jira.
- summary = condensed capability or goal, under 120 characters
- description = full ticket as markdown
- issuetype = mapped from ticket type: Feature → Story, Bug → Bug, Infra/Tech Debt → Task, Spike → Task with `spike` label (the one exception to the no-labels rule, so spikes are identifiable)
- Labels, components, priority are NOT set — left for the developer
- Graceful MCP fallback if tools unavailable

### Reference File Loading

| Step | Files Loaded |
|------|-------------|
| Step 6 (Enricher Research) | `references/research-strategy.md` |
| Step 7 (Draft — structured ticket) | `references/universal-skeleton.md` + relevant `references/type-*.md` |
| Step 7 (Draft — spike) | `references/spike-template.md` |

### Multi-Problem Flow

When triage identifies multiple problems and the developer selects more than one, process each problem serially through Steps 4-9 (assess, duplicate check, enrich, draft, review, push) before starting the next one. This matches the one-at-a-time pattern used by the refiner.

### Key Constraints

- Do NOT proceed past the interpretation checkpoint (Step 2) without developer confirmation
- Do NOT auto-select problems from a multi-problem input — always let the developer choose via triage
- Do NOT create a ticket if a duplicate is identified — suggest linking to the existing ticket instead
- Signal assessment can be overridden by the developer at any time
- For Slack threads: extract the signal, discard the noise (reactions, tangents, "same here", unrelated questions)
- For error logs: preserve the full error/stack trace in Dev Notes even when summarizing for the ticket body
- For spikes: the deliverable is knowledge (investigation doc + follow-up tickets), not code

## Spike Template

Stored in `references/spike-template.md`. Used when signal level is low.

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

### Key differences from the universal skeleton:
- No User Story — spikes aren't user stories. The Goal section replaces it.
- No Capability or Acceptance Criteria — the deliverable is knowledge, not a feature.
- Expected Deliverables replaces Definition of Done — explicitly calls out investigation doc, follow-up tickets, and decision.
- Timebox is required — spikes must be bounded.

## Routing Rule Update

The Phase 2 routing rule is extended:
- User pastes **unstructured chaos** (Slack thread, error log, vague description) and wants it actionable → chaos-to-ticket
- User mentions **context, research, enrichment** → enricher
- User wants **scoring and a rewrite** → analyzer
- User wants **targeted fixes** → refiner
- User wants to **write a ticket from known requirements** → writer

### Disambiguation: chaos-to-ticket vs. writer

The writer's Draft-and-Critique mode also accepts pasted text. The key distinction:
- If the input is a **single-author description of a known problem** and the developer already knows what the ticket should be → **writer**
- If the input contains **multiple authors, multiple problems, error logs, or the developer explicitly doesn't know what the ticket should be** → **chaos-to-ticket**
- If the developer says "turn this into a ticket" with a Slack thread → **chaos-to-ticket**
- If the developer says "write a ticket for this" with a coherent description → **writer**

## Test Scenarios

### chaos-slack-thread.txt

A pasted Slack thread with 3+ speakers discussing multiple problems. Expected:
- Skill classifies as Slack thread, declares interpretation
- Triage step identifies 2-3 distinct problems
- Developer picks one or more
- Each selected problem gets a structured ticket

### chaos-error-log.txt

A stack trace with enough context to identify the error, affected service, and reproduction conditions. Expected:
- Skill classifies as error log, declares interpretation
- Signal assessment: High — enough for a bug ticket
- Produces a full bug ticket with reproduction steps, actual vs expected, environment
- Error/stack trace preserved in Dev Notes

### chaos-vague-description.txt

A vague 2-sentence description of a problem with unknown root cause. Expected:
- Skill classifies as brain dump, declares interpretation
- Signal assessment: Low — not enough for a bug ticket
- Produces a spike template with investigation question and timebox
- Does NOT force the universal skeleton on a spike

## Future Considerations

- **Slack MCP integration**: If a Slack MCP becomes available, the skill could fetch threads directly by URL instead of requiring paste.
- **Refinement Facilitator**: The remaining brainstorming idea — a group facilitation skill for team ticket refinement. Could build on chaos-to-ticket as a starting point for refinement sessions.
