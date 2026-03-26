# Jira Ticket Writer Plugin — Phase 1 Design

## Overview

A Claude Code plugin that helps developers write well-structured Jira tickets and improve existing ones. The plugin enforces a consistent user-story format, scores tickets against a quality rubric, and optionally pushes results to Jira via MCP.

Phase 1 covers the core plugin structure, shared references, and three skills: writer, analyzer, and refiner. Phase 1 handles single tickets only — when splitting is suggested, the skill recommends it but does not execute multi-ticket creation.

## Plugin Metadata

`.claude-plugin/plugin.json`:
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

## Design Principles

- **Maximum context, minimum words** — tickets should be readable in under 2 minutes without sacrificing the information a developer needs to start working
- **Implementation-free user sections** — the User Story, Context, and Capability sections describe what and why, never how
- **Agent-readable by default** — structured markdown headers, testable acceptance criteria, and consistent section ordering make tickets consumable by both humans and AI agents
- **Flexible output** — produce text by default, push to Jira if Atlassian MCP tools are available

## Plugin Structure

```
jira-ticket-writer/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── jira-ticket-writer/
│   │   └── SKILL.md
│   ├── jira-ticket-analyzer/
│   │   └── SKILL.md
│   └── jira-ticket-refiner/
│       └── SKILL.md
├── references/
│   ├── universal-skeleton.md
│   ├── type-bug.md
│   ├── type-infra.md
│   ├── type-techdebt.md
│   ├── good-examples.md
│   └── scoring-rubric.md
├── tests/
│   └── prompts/
│       ├── vague-ticket-input.txt        # Expected: triggers Interview mode
│       ├── existing-bad-ticket.txt       # Expected: scores below 5, full rewrite
│       └── good-brain-dump.txt           # Expected: triggers Draft-and-Critique, minimal gaps
├── docs/
│   └── specs/
│       └── (this file)
├── README.md
└── LICENSE
```

## Universal Ticket Template

Every ticket, regardless of type, must include these sections:

```markdown
## User Story
As a [persona], I [want to], [so that].

## Context
[2-3 sentences. Why does this matter now? What's the surrounding situation?]

## Capability
[What the user needs, expressed in their terms — implementation-free language only.]

## Acceptance Criteria
- [ ] [Specific, testable yes/no condition]

## Definition of Done
- [ ] [Quality gate — e.g., "Tests pass", "Reviewed by peer", "Deployed to staging"]

## Dev Notes (optional)
[Tricky implementation details, known gotchas, relevant prior art,
file paths, feature flags, links to relevant code/docs/Slack threads.
This is the one section where implementation language is welcome.]
```

### Section Rules

- **User Story**: Must specify a persona (user, developer, accountant, etc.). Must include a "so that" value statement connecting the capability to a larger goal.
- **Context**: Brief — 2-3 sentences maximum. Answers "why now?" not "what is this?"
- **Capability**: Implementation-free. If it mentions file names, function names, or UI elements, it needs rewriting.
- **Acceptance Criteria**: Each item must be answerable with yes or no. 3-7 items is the sweet spot.
- **Definition of Done**: Quality gates, not feature completeness. Think: reviewed, tested, deployed, documented.
- **Dev Notes**: Optional. Developer-to-developer context. Implementation language is welcome here.

### Type-Specific Additional Sections

These sections append after Dev Notes based on ticket type:

**Bug:**
```markdown
## Reproduction Steps
1. [Step]
2. [Step]

## Actual vs. Expected Behavior
| | Behavior |
|---|---|
| **Actual** | [What happens] |
| **Expected** | [What should happen] |

## Environment
[Environment details, logs, links to monitoring dashboards]
```

**Infrastructure/Ops:**
```markdown
## Affected Services
- [Service name]

## Rollback Plan
[How to undo this if something goes wrong]

## Verification Steps
1. [How to confirm the change worked]
```

**Tech Debt/Refactoring:**
```markdown
## Current State
[What exists today and what's wrong with it]

## Why Now
[Business justification — why this refactor at this time]
```

## Skill Designs

### Skill Trigger Descriptions (YAML frontmatter)

These are the exact `description` fields for skill discovery:

- **jira-ticket-writer**: `"Use when creating new Jira tickets, writing user stories, or drafting tickets. Triggers on: 'write a ticket', 'create a ticket for', 'draft a Jira ticket', 'I need a ticket for', or when the user provides raw context (brain dump, notes) and wants it structured as a ticket."`
- **jira-ticket-analyzer**: `"Use when pointed at an existing Jira ticket that needs improvement. Triggers on: a Jira issue key (e.g., AET-1077), a Jira URL, 'analyze this ticket', 'what's wrong with this ticket', 'improve this ticket', or 'look at [KEY]'."`
- **jira-ticket-refiner**: `"Use when a ticket draft exists and needs polish — not a full rewrite, just targeted fixes. Triggers on: 'refine this ticket', 'tighten this up', 'polish this draft', 'review my ticket', or when the user provides ticket text and asks for feedback."`

**Routing rule:** Skill selection is based on user intent (trigger phrases), not ticket score. If a user says "improve AET-1077" → analyzer. If a user says "refine this draft" → refiner. If ambiguous, default to analyzer for existing Jira tickets, refiner for text provided inline.

### Reference File Loading

Each skill loads shared reference files at specific steps:

| Skill | Step | Files Loaded |
|-------|------|-------------|
| Writer | Before drafting (step 3) | `universal-skeleton.md` + relevant `type-*.md` (skip for Feature type — no additional sections) |
| Writer | During gap check (step 4) | `scoring-rubric.md` |
| Analyzer | Before scoring (step 2) | `universal-skeleton.md`, `scoring-rubric.md` |
| Analyzer | During rewrite (step 5) | Relevant `type-*.md`, `good-examples.md` |
| Refiner | Before scoring (step 2) | `scoring-rubric.md` |
| Refiner | During suggestions (step 3) | `universal-skeleton.md`, relevant `type-*.md` |

### Skill 1: jira-ticket-writer

**Two entry paths based on input richness:**

| Input | Mode | Behavior |
|-------|------|----------|
| Thin (just an idea) | Interview | 3-5 targeted questions, then draft |
| Rich (brain dump, notes, Slack thread) | Draft-and-Critique | Structure it, flag gaps, suggest fills |

**Input richness heuristic:** If the user provides fewer than 3 sentences and no structured content (bullet points, links, code references, pasted text), use Interview mode. Otherwise, use Draft-and-Critique.

**Ticket type detection:** Ask the user. Present options: Feature, Bug, Infrastructure/Ops, Tech Debt. If the input strongly implies a type (e.g., mentions "error" or "broken" → Bug), pre-select it but let the user confirm. Feature tickets use only the universal skeleton with no additional type-specific sections.

**Interview mode questions (adapted by type):**
1. Who benefits from this? *(persona)*
2. What do they need to be able to do? *(capability)*
3. Why does this matter now? *(context + value statement)*
4. How would you know this is done? *(acceptance criteria seeds)*
5. Anything a developer should watch out for? *(dev notes)*

**Flow:**
1. Detect input richness — interview or draft-and-critique
2. Detect ticket type — ask user, pre-select if obvious
3. Load `universal-skeleton.md` + relevant `type-*.md`. Apply template.
4. Gap check — load `scoring-rubric.md`, score each section, present inline warnings for any section scoring ⚠️ Weak or ❌ Missing
5. Present draft to developer
6. Developer edits/approves — present the full draft, ask "Does this look right? What would you change?" Incorporate feedback and re-present.
7. Always offer to push to Jira. If MCP tools are unavailable, the attempt will fail gracefully and the developer copies the text manually.

### Skill 2: jira-ticket-analyzer

**Flow:**
1. Fetch ticket via Jira MCP tools. If MCP tools are unavailable, ask the developer to paste the ticket content.
2. Load `scoring-rubric.md` and `universal-skeleton.md`. Score against template.
3. Research linked resources — follow up to 3 links in the ticket description (Confluence pages, related Jira tickets). Use the content to enrich the Context and Dev Notes sections of the proposed rewrite.
4. Present scorecard: ✅ Present / ⚠️ Weak / ❌ Missing
5. Load relevant `type-*.md` and `good-examples.md`. Propose improved version with changes highlighted, suggestions marked as `[SUGGESTED]`.
6. Developer reviews/edits — present the full rewrite, ask "Does this look right? What would you change?" Incorporate feedback and re-present.
7. Always offer to update ticket in Jira (graceful fallback if no MCP).

### Skill 3: jira-ticket-refiner

**Flow:**
1. Receive ticket text or Jira key. If Jira key provided, fetch via MCP (fallback: ask for paste).
2. Load `scoring-rubric.md`. Quick score — identify which sections need work.
3. Load `universal-skeleton.md` and relevant `type-*.md`. Present targeted suggestions only (not a full rewrite):
   - "AC #3 isn't testable — rephrase as..."
   - "Capability mentions a file name — rewrite as..."
   - "Missing Dev Notes — any gotchas?"
4. Developer accepts/rejects each suggestion
5. Apply accepted changes, present final version
6. Always offer to update in Jira (graceful fallback if no MCP).

**Key distinction:** The analyzer does a full assessment and proposes a rewrite. The refiner makes surgical suggestions on a ticket that's already close.

## Scoring Rubric

### Section Scoring

| Section | Weight | ✅ Good | ⚠️ Weak | ❌ Missing |
|---------|--------|---------|---------|-----------|
| User Story | High | Names a persona, states capability and value | Has a persona but vague capability or missing "so that" | No user story |
| Context | Medium | 2-3 sentences explaining why now | Too long (wall of text) or too vague ("we need this") | No context |
| Capability | High | Implementation-free, describes what user can do | Mentions code/UI specifics, or restates the summary | No capability section |
| Acceptance Criteria | High | 3-7 testable yes/no conditions | Vague ("works correctly"), untestable, or only 1 item | No AC |
| Definition of Done | Medium | Quality gates (reviewed, tested, deployed) | Restates AC, or only says "code merged" | No DoD |
| Dev Notes | Low | Relevant gotchas, links, prior art | Present but unhelpful ("be careful") | N/A — optional |
| Type-specific | Medium | Present and filled for the ticket type | Present but incomplete | Missing when type calls for them |

### Scoring Formula

Each section scores: 0 (missing), 1 (weak), or 2 (good). Multiply by weight factor:
- High weight = 2x (User Story, Capability, Acceptance Criteria)
- Medium weight = 1.5x (Context, Definition of Done, Type-specific)
- Low weight = 1x (Dev Notes)

Dev Notes is excluded from the denominator since it is optional — its score is a bonus that can push a borderline ticket up.

Maximum possible score (required sections only): (3 × 2 × 2) + (3 × 1.5 × 2) = 12 + 9 = 21. Dev Notes bonus: up to 2 points. Normalize to 1-10 scale: `min(10, round(raw_score / 21 * 9) + 1)`. A ticket perfect in all required sections scores 10 regardless of Dev Notes.

### Overall Ticket Health

| Score | Meaning | Action |
|-------|---------|--------|
| 8-10 | Ready to work on | No changes needed |
| 5-7 | Has gaps | Refiner can fix — targeted suggestions |
| 1-4 | Needs significant rework | Analyzer should propose a rewrite |

### Automatic Flags

The skills always call these out:
- More than 7 acceptance criteria → suggest splitting into multiple tickets
- Implementation language in Capability section → rewrite suggestion
- No persona in User Story → prompt for one
- "So that" clause missing → prompt for value statement
- AC items that aren't yes/no testable → rewrite suggestion

## Jira Integration

### Output Pattern

All three skills follow the same output pattern:
1. Present the ticket as formatted text in the terminal
2. Always offer to create (writer) or update (analyzer/refiner) the ticket in Jira
3. If MCP tools are unavailable, the attempt fails gracefully — present the text for manual copy

### Field Mapping

When pushing to Jira, the ticket maps to Jira fields as follows:

| Ticket Section | Jira Field |
|---------------|-----------|
| Capability (condensed) | `summary` — a concise one-sentence description of the capability, under 120 characters |
| Everything from `## User Story` through `## Dev Notes` | `description` — as markdown, preserving all section headers |
| Ticket type (feature/bug/infra/techdebt) | `issuetype` — mapped to project's available issue types |
| Labels, components, priority | Not set by the skill — left for the developer to fill in Jira |

The entire structured ticket goes into the Jira `description` field as markdown. The `summary` field gets a concise version of the capability (not the full user story sentence).

### Section Length Guidelines

- **Context**: 2-3 sentences
- **Capability**: 1-3 sentences
- **Acceptance Criteria**: 3-7 items
- **Dev Notes**: as needed, but aim for bullet points not prose

## Future Considerations

- **AI agent consumption**: The structured format with consistent headers and testable AC is designed to be parseable by AI agents that may work tickets in the future. No changes needed to the template — it's agent-friendly by design.
- **Team-specific configuration**: Persona lists, project defaults, and custom DoD standards could be externalized into a config file in future phases.
- **Batch analysis**: A future skill could score an entire sprint's worth of tickets and produce a quality report.
