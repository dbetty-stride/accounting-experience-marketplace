---
name: jira-chaos-to-ticket
description: "Use when the user has unstructured input that needs to become a Jira ticket — Slack threads, error logs, stack traces, brain dumps, or vague problem descriptions. Triggers on: 'turn this into a ticket', 'make a ticket from this', 'this Slack thread needs a ticket', or when the user pastes chaotic/unstructured content and wants it actionable. Do NOT use when the developer has already identified a single clear problem and ticket type — use the jira-ticket-writer instead."
---

# Jira Chaos to Ticket

Accepts unstructured input of any kind, classifies it, extracts the signal, and produces a well-formed Jira ticket (or spike) with the developer's guidance at every decision point.

---

## Step 1 — Receive Input

Accept pasted text of any length. Do not prompt the developer for structure — that is what this skill provides.

---

## Step 2 — Classify Input

Analyze the pasted text and classify it into one of three categories:

| Input Type | Detection Signals |
|------------|------------------|
| **Slack thread** | Multiple speakers (names/handles), timestamps, conversational tone, replies/reactions, @mentions |
| **Error log / stack trace** | Stack frames, error codes, log levels (ERROR/WARN), timestamps in log format, service names, HTTP status codes |
| **Brain dump** | Single author, unstructured prose, no conversation markers, no log formatting |

Declare the interpretation:

> "This looks like a **[type] about [topic]**. Does that sound right?"

**HARD GATE:** Do NOT proceed without developer confirmation. If they correct the classification, accept it and continue.

---

## Step 3 — Triage (Multi-Problem Only)

Scan the input for distinct problems. If multiple are found:

> "I found **N distinct issues** in this input:
> 1. [Problem summary]
> 2. [Problem summary]
>
> Which ones should I turn into tickets?"

Wait for the developer to select. Process each selected problem serially through Steps 4–9 before starting the next.

If only a single problem is found, skip this step.

---

## Step 4 — Signal Assessment

For each problem, assess the signal level:

| Signal Level | Indicators | Output |
|-------------|-----------|--------|
| **High** | Specific error, reproducible conditions, actual vs expected clear, service/endpoint named | Full bug ticket |
| **Medium** | Clear capability request or infrastructure need | Feature or infra ticket |
| **Low** | Vague symptoms, root cause unknown, "I think it might be..." | Spike template |

Declare the signal level and planned ticket type:

> "Signal is **[level]**. I'll draft this as a **[ticket type]**. Does that work?"

Developer can override the signal level or ticket type before proceeding.

---

## Step 5 — Duplicate Check

Search Jira using `jira_tech_search` or `jira_search` with JQL built from key terms and error messages extracted from the input.

If related tickets are found:

> "I found [KEY] which looks related: '[summary]'. Is this a duplicate, related, or a new issue?"

- **Duplicate** — stop here, suggest linking to the existing ticket instead of creating a new one
- **Related** — proceed, link the found ticket in Dev Notes
- **New** — proceed

If no results are found, proceed.

---

## Step 6 — Enricher Research (Optional)

Only run this step if the ticket is new or related (not duplicate).

Read `references/research-strategy.md` before proceeding.

- If a related ticket was found in Step 5, walk up its hierarchy for business context
- Search GitHub for PRs referencing relevant terms or error identifiers
- Use findings to enrich the Context and Dev Notes sections
- Skip if there is nothing to research — do not surface a failure to the developer

---

## Step 7 — Draft Ticket

Draft based on the signal level determined in Step 4.

**High or Medium signal — structured ticket:**

- Read `references/universal-skeleton.md` and the relevant `references/type-*.md` file
- Extract persona, capability, context, and acceptance criteria from the chaos
- Mark inferred content with `[SUGGESTED]`
- Mark enriched content with `[ENRICHED: source]`

**Low signal — spike:**

- Read `references/spike-template.md`
- Extract the core investigation question from the input
- Estimate a timebox based on complexity and urgency signals in the input
- Draft the spike

---

## Step 8 — Present and Review

Show the full draft. Ask:

> "Does this look right? What would you change?"

Incorporate feedback and re-present until the developer approves.

---

## Step 9 — Jira Push

Offer to create the ticket in Jira.

**If MCP tools are available** (`jira_create_issue` or `jira_tech_create_issue`):
- `summary` — condensed capability or goal, 120 characters maximum
- `description` — full markdown
- `issuetype` mapping: Feature → Story, Bug → Bug, Infra/Tech Debt → Task, Spike → Task with `spike` label
- Do NOT set labels, components, or priority (except the `spike` label for spikes)

**Fallback:** Present the formatted text and field mappings for manual copy-paste.

---

## Key Constraints

- Do NOT proceed past the interpretation checkpoint (Step 2) without developer confirmation
- Do NOT auto-select problems from multi-problem input — always let the developer choose
- Do NOT create a ticket if a duplicate is identified — suggest linking instead
- Signal assessment can be overridden by the developer at any time
- Slack threads: extract signal, discard noise (reactions, tangents, "same here" messages)
- Error logs: preserve the full error and stack trace in Dev Notes even when summarizing the body
- Spikes: the deliverable is knowledge (an investigation doc and follow-up tickets), not code

---

## Key Distinction from Writer

The jira-ticket-writer expects the developer to know what they want. Chaos-to-ticket handles input where the developer does not yet know what the ticket should be.

---

## Reference Files

| File | Purpose |
|------|---------|
| `references/spike-template.md` | Spike template for investigation tickets |
| `references/universal-skeleton.md` | 5+1 section template for structured tickets |
| `references/research-strategy.md` | Shared research logic for enricher integration |
| `references/scoring-rubric.md` | Quality criteria for structured ticket sections |
| `references/type-bug.md` | Bug-specific sections |
| `references/type-infra.md` | Infra-specific sections |
| `references/type-techdebt.md` | Tech Debt sections |
