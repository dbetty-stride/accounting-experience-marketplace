# Accounting Experience Marketplace

A Claude Code plugin marketplace for the Accounting Experience team. Helps developers write well-structured Jira tickets, improve existing ones, triage unstructured input into actionable work, and facilitate team refinement sessions.

## Installation

```bash
/plugin marketplace add dbetty-stride/accounting-experience-marketplace
/plugin install jira-ticket-writer@team-elk-tools
```

## Commands

| Command | What It Does |
|---------|-------------|
| `/new-jira-ticket` | Create a new ticket from an idea or raw notes — guides you through writing a well-structured user story |
| `/improve-jira-ticket` | Score an existing Jira ticket against quality standards and rewrite it with proper structure, context, and acceptance criteria |
| `/polish-jira-ticket` | Make targeted fixes to a ticket that's almost ready — one suggestion at a time, accept or reject each |
| `/enrich-jira-ticket` | Pull missing context into a ticket from its parent epic, Confluence docs, and GitHub PRs |
| `/triage-to-jira-ticket` | Paste a Slack thread, error log, or vague problem description and turn it into structured ticket(s) or a spike |
| `/refine-with-team` | Run a team refinement session — prep mode analyzes tickets before the meeting, live mode walks the team through each section |

## When to Use What

- **"I need to write a ticket from scratch"** → `/new-jira-ticket`
- **"This existing ticket is bad, fix it"** → `/improve-jira-ticket`
- **"This ticket is close, just needs polish"** → `/polish-jira-ticket`
- **"This ticket is missing context, nobody else can work on it"** → `/enrich-jira-ticket`
- **"Here's a Slack thread / error log, make it a ticket"** → `/triage-to-jira-ticket`
- **"We need to align as a team on these tickets"** → `/refine-with-team`

## Prerequisites

- **Claude Code** — the CLI must be installed
- **Atlassian MCP** (optional but recommended) — enables reading/writing tickets directly in Jira and fetching Confluence pages. Without it, you can still use all commands but you'll copy/paste instead of pushing directly.
- **GitHub MCP** (optional) — enables searching for related PRs when enriching tickets

## Updating

When a new version is available:

```bash
/plugin update jira-ticket-writer@team-elk-tools
/reload-plugins
```

## Ticket Format

All tickets follow a consistent user story format:

```
As a [persona], I [want to], [so that].
```

Every ticket includes: User Story, Context, Capability, Acceptance Criteria, Definition of Done, and optional Dev Notes. Type-specific sections (bug reports, infra tasks, tech debt) are added automatically.

For investigation work with unknown root cause, a spike template is used instead of the standard format.

## License

MIT
