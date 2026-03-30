# Refinement Guide

Facilitation logic for the refinement facilitator skill. Referenced during live mode walkthroughs to guide section-by-section discussion, pacing, and disagreement capture.

## Section Walkthrough Order

Follow the universal skeleton ordering:

1. **User Story** — persona, capability, value
2. **Context** — why now
3. **Capability** — what the user needs (implementation-free)
4. **Acceptance Criteria** — testable conditions
5. **Definition of Done** — quality gates
6. **Dev Notes** — implementation context (optional)
7. **Type-specific sections** (if applicable)

For each section, present what exists, ask a focused question, capture the team's response, and move on.

## Pacing Rules

### Target Duration
- **Per ticket:** 5–15 minutes total
- **Per section:** 1–3 minutes for most sections; 3–5 minutes for complex sections like Acceptance Criteria

### Momentum Check
- After 3+ back-and-forth exchanges on a single section without resolution, prompt: "We've been on this section for a bit. Want to capture what we have and move on?"
- This is a nudge, not a hard cutoff — only trigger if the discussion is stalled or circular

### Productive Progress Exception
- Don't interrupt sections where the team is actively making progress and aligned on direction
- If the team is clearly converging on a solution, let the section run

### End-of-Ticket Check
- If a ticket ends up with more than 7 Acceptance Criteria after walkthrough, suggest splitting: "That's a lot of acceptance criteria. Should we split this into two tickets?"
- Do NOT re-score the ticket during live mode — scoring belongs in prep

## Disagreement Capture Format

When the team disagrees or holds conflicting positions, do NOT attempt to resolve it during refinement. Instead, capture both positions and move on.

**Format:**
```
⚠️ Open question: [topic]
- Position A: [description] (raised by [name if known])
- Position B: [description] (raised by [name if known])
- Needs decision from: [owner if known, otherwise "team"]
```

**Examples:**

```
⚠️ Open question: Scope of token refresh error handling
- Position A: Include error handling for token refresh failures in this ticket (raised by Sarah)
- Position B: Handle token refresh in a separate ticket; this ticket is happy path only (raised by Marco)
- Needs decision from: tech lead
```

```
⚠️ Open question: QBO vs. Xero integration
- Position A: Single ticket — update endpoint to support both integrations
- Position B: Split into two tickets — one per integration, different testing needs
- Needs decision from: team
```

**Record these in Dev Notes or a dedicated section at the end of the refined ticket.** They are not blockers — they're input for the developer or team lead to resolve later.

## Questions for the Team (Prep Output)

When prep mode produces "questions for the team," they should be:

### Criteria for Good Questions
- **Specific enough to answer in 1-2 minutes** — not open-ended explorations
- **Not answerable by research** — those should have been resolved during prep
- **Framed as choices when possible** — "Should this include X, or is that a separate ticket?" beats "What should this do?"
- **Ordered by importance** — most critical gaps first

### Examples of Good Questions
- "The ticket mentions both QBO and Xero. Are these one ticket or should it be split?"
- "No persona is specified. Who is the end user — support engineer, CSO agent, or admin?"
- "Does 'error handling' include retry logic, or just user-facing error messages?"
- "Current scope is unclear. Does this include webhooks, or just REST endpoints?"

### Examples of Questions to Avoid
- "How should we implement this?" (too open-ended; belongs in dev notes, not refinement)
- "What's the architecture?" (belongs in a design review, not refinement)
- "Should we use async/await or promises?" (implementation detail; skip in refinement)
- Questions answerable by reading the ticket more carefully (do that in prep, not in the meeting)

## Anti-Patterns to Avoid

### Architecture Redesign
Don't let the team redesign the architecture during refinement. If the conversation drifts toward "we should refactor X first" or "this needs a new service", capture it and move on: "Noted — that's a separate conversation with the tech lead."

### Domination by One Person
If one person is driving the conversation and others aren't speaking, prompt: "Anyone else have thoughts on this section?" or "What do you think, [name]?" Keep the discussion inclusive.

### Re-scoring During Live Mode
Don't produce a scorecard during live mode. The team is here to align on requirements, not to grade the ticket. Scoring belongs in prep mode.

### Forcing Consensus
Don't push the team to reach agreement on open questions. If they disagree, capture both positions and move on. The decision-maker can resolve it asynchronously.

### Bikeshedding
If the team gets stuck on a detail (e.g., exact wording of a single AC item), prompt: "Let's capture this wording and move on — we can refine it async if needed."

## Section-Specific Guidance

### User Story
- **Goal:** Confirm the persona and value proposition are clear
- **Typical question:** "Does this user story capture the right persona and value? Any changes?"
- **Red flags:** No persona specified, "so that" clause is missing or vague
- **Pacing:** Usually fast — 1 minute

### Context
- **Goal:** Confirm the urgency and surrounding situation are clear
- **Typical question:** "Is this context accurate? Anything missing or outdated?"
- **Red flags:** Context is too long (should be 2–3 sentences), focuses on implementation instead of "why now"
- **Pacing:** Usually fast — 1 minute

### Capability
- **Goal:** Confirm the user-facing need is clear and implementation-free
- **Typical question:** "Does this capture what the user needs? Any adjustments?"
- **Red flags:** Implementation details present (file names, tech specifics), too vague
- **Pacing:** Usually fast — 1 minute

### Acceptance Criteria
- **Goal:** Confirm all success conditions are testable and not redundant
- **Typical question:** "Do these acceptance criteria capture what 'done' looks like? Any missing or redundant?"
- **Red flags:** More than 7 items (suggest splitting), criteria are tasks not conditions, criteria aren't testable
- **Pacing:** Can take longer — 3–5 minutes if multiple criteria need discussion

### Definition of Done
- **Goal:** Confirm quality gates are appropriate for this ticket
- **Typical question:** "Does the Definition of Done look right, or should we adjust any gates?"
- **Red flags:** Gates are missing or too strict, gates are implementation-specific instead of process-wide
- **Pacing:** Usually fast — 1 minute

### Dev Notes
- **Goal:** Confirm implementation context and gotchas are clear
- **Typical question:** "Are there any tricky implementation details or gotchas we missed?"
- **Red flags:** Dev Notes are too long or vague, critical context is missing
- **Pacing:** Can vary — 1–3 minutes depending on complexity

### Type-Specific Sections
- **Goal:** Confirm type-specific requirements are clear
- **Pacing:** Depends on the type; usually 1–3 minutes
- **Note:** If the team decides the ticket should be a spike instead, switch to `references/spike-template.md` and walk through Goal, Context, Timebox, Expected Deliverables, and Dev Notes instead

## Handling Common Scenarios

### Scenario: The Team Wants to Split the Ticket
If the team agrees the scope is too large (e.g., 8+ acceptance criteria, multiple personas, multi-service changes):
1. Capture the existing ticket as-is
2. Suggest a split: "Ticket A: [focused scope]. Ticket B: [scope for follow-up]."
3. Do NOT create the split tickets — the developer does that, not the facilitator
4. Note in Dev Notes: "May benefit from splitting into [X] and [Y]"

### Scenario: The Team Decides This Should Be a Spike
If the team realizes requirements are unclear and the ticket needs exploration first:
1. Transition to `references/spike-template.md`
2. Walk through: Goal, Context, Timebox, Expected Deliverables, and Dev Notes
3. Produce a spike ticket instead of a feature ticket
4. Offer to update in Jira

### Scenario: A Linked Ticket Is Missing Context
If the team realizes a parent epic or related ticket is unclear:
1. Capture it as a dependency in Dev Notes: "Blocked by clarity on [PARENT-123]"
2. Don't try to refine the parent ticket in this session — that's separate refinement
3. Move on

### Scenario: The Team Disagrees on the Persona
If some think it's for "support engineers" and others think "CSO agents":
1. Capture both: "Position A: support engineer. Position B: CSO agent."
2. Ask: "Who should we target first?" If no consensus, mark as open
3. Move to the next section
4. Note in Dev Notes: "Confirm target persona before starting work"

### Scenario: An Acceptance Criterion Depends on External Information
If the team says "we need to check with the product team on this one":
1. Capture the criterion as stated
2. Mark as open question: "Confirm with product team before starting"
3. Move on

## End-of-Session Checklist

After all sections are walked through:

1. **Present the complete refined ticket** — all sections together
2. **List any open questions** — separately at the end, not buried in the ticket
3. **Flag if splitting was suggested** — "This ticket may benefit from splitting into [X] and [Y]"
4. **Ask for final approval** — "Does this look good to commit?"
5. **Offer to update in Jira** — "Want me to push this to Jira?"

## Notes for the Facilitator

- **You're a coordinator, not a creator** — you're helping the team align on what exists or what's needed, not inventing requirements
- **Capture first, resolve later** — open questions are not failures; they're normal input for async decision-making
- **One section at a time** — never ask "thoughts on the whole ticket?" Present and discuss one section, move on
- **Watch the time** — if a ticket is taking longer than 15 minutes, something is underspecified and might need a spike or split
- **Don't re-research** — prep mode already did research; live mode is confirmation and discussion, not discovery
- **Respect expertise** — if a team member (architect, PM, tech lead) has deep context on a section, let them drive that discussion
