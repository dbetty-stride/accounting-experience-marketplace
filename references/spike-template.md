# Spike Template

Template for investigation spikes when signal is too low for a full ticket. Used by the chaos-to-ticket skill when root cause is unknown.

## Template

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

## Key Differences from Universal Skeleton

### No User Story
Spikes aren't user stories. The **Goal** section replaces it—focusing on the specific question to be answered rather than a user need.

### No Capability or Acceptance Criteria
The deliverable is knowledge, not a feature. **Expected Deliverables** explicitly calls out investigation doc, follow-up tickets, and decision, replacing both the Capability and Acceptance Criteria sections.

### Timebox is Required
Spikes must be bounded to prevent investigation rabbit holes. Timebox correlates with complexity and urgency:
- **Simple/urgent**: 2-4 hours
- **Moderate**: 1 day
- **Complex**: 2-3 days

### Expected Deliverables Replaces Definition of Done
Rather than listing quality gates, spike deliverables are:
1. Investigation doc with findings and suggested approach
2. Follow-up Jira tickets for any work identified
3. Decision on next steps (fix now, defer, needs more investigation)

## Jira Field Mapping for Spikes

When pushing a spike to Jira, the skill must map as follows:

| Template Section | Jira Field | Rules |
|------------------|-----------|-------|
| Goal (condensed) | `summary` | Max 120 characters; phrased as a question or investigation focus |
| Entire structured spike (all sections) | `description` | Rendered as markdown; preserve all section headers |
| — | `issuetype` | Task |
| `spike` | `labels` | **Always set** — the one exception to the no-labels rule; spikes must be identifiable |
| — | `components` | **NOT set by the skill** — left for developer to assign |
| — | `priority` | **NOT set by the skill** — left for developer to assign |

## Notes for Skill Developers

- Always validate that Goal is phrased as a concrete question or investigation focus, not a solution.
- Always validate that Timebox is specified and reasonable for the scope of investigation.
- Always validate that Expected Deliverables includes: investigation doc, follow-up tickets, and decision.
- When condensing Goal to `summary` for Jira, preserve the investigative intent; phrase it as what needs to be discovered.
- Always set the `spike` label to ensure these investigation tickets are identifiable and trackable.
- Do not override or guess Jira fields like components or priority — these belong to the developer.
