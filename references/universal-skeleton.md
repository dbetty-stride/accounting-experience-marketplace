# Universal Ticket Skeleton

This file defines the universal ticket template that all skills in the jira-ticket-writer plugin reference. All tickets must follow this structure and adhere to the section rules below.

## Template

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

## Section Rules

### User Story
- **Required**: Must specify a persona (user, developer, accountant, QA engineer, etc.).
- **Required**: Must include a "so that" clause that connects the capability to a larger goal or value.
- **Format**: "As a [persona], I [want to], [so that]."
- **Purpose**: Anchors the ticket to a real user need rather than an abstract feature.

### Context
- **Length**: 2–3 sentences maximum.
- **Scope**: Answers "why now?" — not "what is this?" or "how should we build it?"
- **Purpose**: Establishes urgency and surrounding situation without introducing implementation bias.
- **Examples**:
  - ✓ "Users are reporting slow load times on dashboard. Performance is now a blocker for onboarding new customers."
  - ✗ "Optimize the React component by memoizing expensive calculations."

### Capability
- **Language**: Implementation-free. Never mention file names, function names, database columns, UI frameworks, or specific technologies.
- **Length**: 1–3 sentences.
- **Format**: State what the user needs in their own terms.
- **Test for clarity**: A non-technical stakeholder should understand it without explanation.
- **Examples**:
  - ✓ "Users need to export their audit logs in CSV format."
  - ✗ "Add export button to /src/components/AuditTable.jsx and implement CSV serialization in utils/export.ts."

### Acceptance Criteria
- **Format**: Checkbox list (`- [ ]`), each item is a testable yes/no condition.
- **Count**: Aim for 3–7 items. Fewer than 3 is often underspecified; more than 7 signals scope creep.
- **Clarity**: Each criterion must be answerable with a simple yes or no.
- **Examples**:
  - ✓ "CSV export includes all visible columns from the current view."
  - ✗ "Use fast-csv library and optimize memory usage."

### Definition of Done
- **Focus**: Quality gates and process, not feature completeness.
- **Examples**:
  - "Code reviewed by at least one peer"
  - "All tests pass (unit + integration)"
  - "E2E tests added for happy path"
  - "Deployed to staging and verified by QA"
  - "Updated relevant documentation"
  - "No console errors or warnings in CI logs"
- **Purpose**: Ensures consistent quality across all tickets.

### Dev Notes (optional)
- **Audience**: Developer-to-developer; implementation language is welcome here.
- **Format**: Bullet points preferred; prose only when necessary.
- **Content**: Tricky implementation details, known gotchas, relevant prior art, file paths, feature flags, links to code/docs/Slack threads.
- **Examples**:
  - "Legacy export endpoint at `/api/v1/export` will be deprecated in Q3 2026 — use `/api/v2/export` instead."
  - "Audit log table uses lazy-loaded virtual scrolling; ensure CSV export fetches full dataset, not just visible rows."
  - "See Slack thread: #engineering-perf-2026-03-15 for context on why we rejected fast-csv."
  - "Feature flag: `FEATURE_AUDIT_CSV_EXPORT` — enabled in staging, disabled in production by default."

## Section Ordering

Tickets must follow this order:

1. **User Story** — Who and why.
2. **Context** — Why now.
3. **Capability** — What's needed.
4. **Acceptance Criteria** — How to verify it's done.
5. **Definition of Done** — Quality gates.
6. **Dev Notes** (optional) — Implementation guidance.
7. **Type-specific sections** (if applicable) — Any sections unique to feature/bug/infra/techdebt tickets.

## Jira Field Mapping

When pushing a ticket to Jira, the skill must map as follows:

| Template Section | Jira Field | Rules |
|------------------|-----------|-------|
| Capability (first sentence, condensed) | `summary` | Max 120 characters; one sentence; no implementation details |
| Entire structured ticket (all sections) | `description` | Rendered as markdown; preserve all section headers |
| Ticket type (feature/bug/infra/techdebt) | `issuetype` | Must match Jira project's allowed issue types |
| — | `labels` | **NOT set by the skill** — left for developer to assign |
| — | `components` | **NOT set by the skill** — left for developer to assign |
| — | `priority` | **NOT set by the skill** — left for developer to assign |

## Notes for Skill Developers

- Always validate that User Story includes both a persona and a "so that" clause.
- Always validate that Capability is implementation-free; reject if it mentions code, files, or tech specifics.
- Always validate that each Acceptance Criterion is a yes/no condition, not a task.
- When condensing Capability to `summary` for Jira, preserve the user-facing intent; do not add implementation details.
- Do not override or guess Jira fields like priority, labels, or components — these belong to the developer.
