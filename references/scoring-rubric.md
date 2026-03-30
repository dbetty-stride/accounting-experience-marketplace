# Jira Ticket Quality Scoring Rubric

This rubric is the standard used by all three skills—Analyzer, Refiner, and Writer—to evaluate ticket quality. It provides transparent, consistent scoring across User Stories, Bug reports, Infrastructure work, and Tech Debt items.

## Section Scoring Table

| Section | Weight | ✅ Good (2) | ⚠️ Weak (1) | ❌ Missing (0) |
|---------|--------|-------------|-------------|----------------|
| User Story | High | Names a persona, states capability and value | Has a persona but vague capability or missing "so that" | No user story |
| Context | Medium | 2-3 sentences explaining why now | Too long (wall of text) or too vague ("we need this") | No context |
| Capability | High | Implementation-free, describes what user can do | Mentions code/UI specifics, or restates the summary | No capability section |
| Acceptance Criteria | High | 3-7 testable yes/no conditions | Vague ("works correctly"), untestable, or only 1 item | No AC |
| Definition of Done | Medium | Quality gates (reviewed, tested, deployed) | Restates AC, or only says "code merged" | No DoD |
| Dev Notes | Low | Relevant gotchas, links, prior art | Present but unhelpful ("be careful") | N/A — optional |
| Type-specific | Medium | Present and filled for the ticket type | Present but incomplete | Missing when type calls for them |

## Scoring Formula

Each section receives a score of 0 (missing), 1 (weak), or 2 (good), then multiplied by its weight factor:

- **High weight = 2×** (User Story, Capability, Acceptance Criteria)
- **Medium weight = 1.5×** (Context, Definition of Done, Type-specific)
- **Low weight = 1×** (Dev Notes)

**Dev Notes is optional** — its score is excluded from the denominator but can contribute as a bonus to push borderline tickets up.

### Maximum Score Calculation

**Required sections only:**
- 3 high-weight sections × 2 (good) × 2 (multiplier) = 12 points
- 3 medium-weight sections × 2 (good) × 1.5 (multiplier) = 9 points
- **Total = 21 points**

**Dev Notes bonus:** up to 2 points (optional, not in denominator)

### Normalization to 1–10 Scale

```
score = min(10, round(raw_score / 21 * 9) + 1)
```

**Interpretation:**
- A ticket perfect in all required sections (raw_score = 21) scores **10**, regardless of Dev Notes.
- A ticket scoring 0/21 on required sections scores **1**.

## Overall Ticket Health

| Score | Meaning | Action |
|-------|---------|--------|
| 8-10 | Ready to work on | No changes needed |
| 5-7 | Has gaps | Refiner can fix — targeted suggestions |
| 1-4 | Needs significant rework | Analyzer should propose a rewrite |

## Automatic Flags

The skills always call out these issues, which warrant immediate attention:

- **More than 7 acceptance criteria** → Suggest splitting into multiple tickets
- **Implementation language in Capability section** → Request rewrite; separate "what" from "how"
- **No persona in User Story** → Prompt for specific user type (e.g., "Backend Developer", "End User")
- **"So that" clause missing** → Prompt for value statement; explain the business or user benefit
- **AC items that aren't yes/no testable** → Rewrite suggestion; make each criterion binary and verifiable

## Usage by Skill

### Analyzer
Uses this rubric to score incoming tickets and identify gaps. Proposes rewrites for tickets scoring 1–4; flags automatic issues for all tickets.

### Refiner
Uses this rubric to prioritize fixes. For tickets scoring 5–7, proposes targeted improvements. Checks automatic flags and addresses them first.

### Writer
Uses this rubric as a template when generating new tickets. Ensures all high and medium weight sections are present and "good" before outputting.

### Enricher
Does not score directly. Adds context to tickets that the other skills then evaluate. The rubric's section definitions help the enricher determine which sections are "thin" and need enrichment.

### Chaos-to-Ticket
Uses this rubric indirectly when drafting structured tickets (high/medium signal). The universal skeleton sections and their quality criteria guide the extraction of persona, capability, context, and AC from unstructured input. Does not apply the rubric to spike templates.

### Facilitator
Prep mode reads this rubric to score each section and produce a scorecard with gap analysis. Live mode does not produce a formal scorecard — it uses section definitions internally to guide the walkthrough, presenting sections to the team for discussion rather than grading.

## Examples

### Example 1: Well-Scored Ticket (Score: 10)
- **User Story (2):** "As a Backend Developer, I want to cache query results so that endpoint response time improves below 200ms."
- **Context (2):** "Customer reported slow dashboard load; current queries take 800ms. Caching strategy reduces DB load."
- **Capability (2):** "Implement transparent caching layer for read-only queries without changing API contract."
- **Acceptance Criteria (2):** ✓ Cache hit rate >80% ✓ TTL configurable per query ✓ Stale data detected and invalidated ✓ Metrics exposed
- **Definition of Done (2):** ✓ Reviewed and approved ✓ Tested in staging ✓ Performance benchmarks documented ✓ Deployed to production
- **Type-specific (2):** (e.g., if Feature: Sprint commitment, rollback plan)
- **Dev Notes (2):** Relevant links to prior caching work

**Calculation:** (2×2 + 2×2 + 2×2) + (2×1.5 + 2×1.5 + 2×1.5) + (2×1) = 12 + 9 + 2 = 23 → `min(10, round(23/21*9)+1)` = **10**

### Example 2: Borderline Ticket (Score: 6)
- **User Story (1):** "As a user, we need better error handling" (vague persona, no "so that")
- **Context (2):** "Users confused by cryptic errors; support tickets up 30%."
- **Capability (1):** "Add error handling" (too vague, mentions no implementation detail)
- **Acceptance Criteria (2):** Clear; all testable
- **Definition of Done (1):** "Code merged" only
- **Type-specific (1):** Incomplete
- **Dev Notes (0):** None

**Calculation:** (1×2 + 1×2 + 1×2) + (2×1.5 + 1×1.5 + 1×1.5) + (0×1) = 6 + 6 + 0 = 12 → `round(12/21*9)+1` = **6**

### Example 3: Needs Rework (Score: 2)
- **User Story (0):** Missing
- **Context (0):** Missing
- **Capability (1):** "Update the login form to use OAuth" (implementation-specific, not capability)
- **Acceptance Criteria (2):** Present and clear
- **Definition of Done (0):** Missing
- **Type-specific (0):** Missing
- **Dev Notes (0):** None

**Calculation:** (0×2 + 0×2 + 1×2) + (0×1.5 + 0×1.5 + 0×1.5) + (0×1) = 2 + 0 + 0 = 2 → `round(2/21*9)+1` = **1**, clamped to **1**. (Analyzer should propose rewrite.)
