# Jira Ticket Writer Plugin — Phase 1 Design

## Overview

A Claude Code plugin that helps developers write well-structured Jira tickets and improve existing ones. The plugin enforces a consistent user-story format, scores tickets against a quality rubric, and optionally pushes results to Jira via MCP.

Phase 1 covers the core plugin structure, shared references, and three skills: writer, analyzer, and refiner.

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
│       ├── vague-ticket-input.txt
│       ├── existing-bad-ticket.txt
│       └── good-brain-dump.txt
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

## Context
[Environment, logs, links to monitoring dashboards]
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

### Skill 1: jira-ticket-writer

**Trigger:** Creating new Jira tickets, writing user stories, drafting tickets from scratch or raw context.

**Two entry paths based on input richness:**

| Input | Mode | Behavior |
|-------|------|----------|
| Thin (just an idea) | Interview | 3-5 targeted questions, then draft |
| Rich (brain dump, notes, Slack thread) | Draft-and-Critique | Structure it, flag gaps, suggest fills |

**Interview mode questions (adapted by type):**
1. Who benefits from this? *(persona)*
2. What do they need to be able to do? *(capability)*
3. Why does this matter now? *(context + value statement)*
4. How would you know this is done? *(acceptance criteria seeds)*
5. Anything a developer should watch out for? *(dev notes)*

**Flow:**
1. Detect input richness — interview or draft-and-critique
2. Detect ticket type (feature/bug/infra/techdebt)
3. Apply universal skeleton + type-specific sections
4. Gap check — flag anything missing
5. Present draft to developer
6. Developer edits/approves
7. Offer to push to Jira (if MCP available)

### Skill 2: jira-ticket-analyzer

**Trigger:** Pointing at an existing Jira ticket key or URL that needs improvement.

**Flow:**
1. Fetch ticket via Jira MCP tools
2. Score against universal skeleton (which sections exist, which are weak, which are missing)
3. Research linked resources (Confluence pages, related tickets, links in description)
4. Present scorecard: ✅ Present / ⚠️ Weak / ❌ Missing
5. Propose improved version with changes highlighted, suggestions marked
6. Developer reviews/edits
7. Offer to update ticket in Jira

### Skill 3: jira-ticket-refiner

**Trigger:** Polishing a draft ticket that's already close to good.

**Flow:**
1. Receive ticket text or Jira key
2. Quick score — what needs work?
3. Targeted suggestions only (not a full rewrite)
   - "AC #3 isn't testable — rephrase as..."
   - "Capability mentions a file name — rewrite as..."
   - "Missing Dev Notes — any gotchas?"
4. Developer accepts/rejects each suggestion
5. Apply accepted changes
6. Offer to update in Jira

**Key distinction:** The analyzer does a full assessment and proposes a rewrite. The refiner makes surgical suggestions.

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

All three skills follow the same output pattern:
1. Present the ticket as formatted text in the terminal
2. If Atlassian MCP tools are detected, offer to create (writer) or update (analyzer/refiner) the ticket in Jira
3. If MCP tools are not available, the developer copies the output into Jira manually

## Future Considerations

- **AI agent consumption**: The structured format with consistent headers and testable AC is designed to be parseable by AI agents that may work tickets in the future. No changes needed to the template — it's agent-friendly by design.
- **Team-specific configuration**: Persona lists, project defaults, and custom DoD standards could be externalized into a config file in future phases.
- **Batch analysis**: A future skill could score an entire sprint's worth of tickets and produce a quality report.
