# Good Ticket Examples

Four before/after pairs — one per ticket type. Each "After" uses the universal skeleton plus any type-specific sections.

---

## Feature: Route to QBO Setup Page

### Before

**Summary:** Route to QBO setup page

**Description:** Update the Integrations sidebar behavior for QuickBooks Online (QBO):
- When a user clicks on "Integrations" in the sidebar, the QBO integration card should display the correct connection status (e.g., Connected / Not Connected / Error).
- When a user clicks on the QBO integration from the Integrations page, they should be navigated to the QBO setup page.

### After

**Summary:** Accountant can view QBO connection status and navigate to the QBO setup page from the Integrations sidebar

**Description:**

## User Story
As an accountant, I want to see my QuickBooks Online connection status at a glance and navigate to the QBO setup page in one click, so that I can manage my integration without hunting through menus.

## Context
The Integrations page currently shows QBO as a static card with no live status indicator. Accountants are contacting support to determine whether their QBO connection is active, which is avoidable with a small routing and status change.

## Capability
Accountants need to see whether their QBO integration is connected, disconnected, or in an error state directly on the Integrations page. Clicking the QBO card should take them straight to the QBO setup page.

## Acceptance Criteria
- [ ] The QBO card on the Integrations page displays one of three statuses: Connected, Not Connected, or Error.
- [ ] The displayed status reflects the actual current state of the QBO connection.
- [ ] Clicking the QBO card navigates the user to the QBO setup page.
- [ ] Navigation works from both the Integrations sidebar entry and the Integrations page card.

## Definition of Done
- [ ] Code reviewed by at least one peer.
- [ ] Unit tests cover each connection status variant.
- [ ] Deployed to staging and manually verified for all three status states.

### What Changed

- Added a user story with a concrete persona and a "so that" clause that explains the real user value — the original ticket had neither.
- Replaced two implementation-flavored bullet points with testable acceptance criteria a QA engineer can execute without reading the code.
- Added context explaining why the change matters now (support contact volume), giving the developer business grounding for prioritization.

---

## Bug: FX Variance Creates a Separate Sync per Employee

### Before

**Summary:** FX variance creates a separate sync per employee when Group by Employee is enabled

**Description:** When the "Group by Employee" setting is enabled, FX variance is not being included as a line item within each employee's sync. Instead, a separate sync is created for FX variance per employee.

**Actual Behavior:**
A separate sync is created in Xero containing only the FX variance line item for each employee. With 2 employees, this results in 4 syncs total instead of 2.

**Expected Behavior:**
The FX variance should appear as an additional line item within each employee's existing sync, resulting in one sync per employee.

### After

**Summary:** FX variance line item is incorrectly split into a separate sync per employee when Group by Employee is enabled

**Description:**

## User Story
As an accountant, I want FX variance to appear as a line item inside each employee's sync, so that my Xero sync count matches the number of employees and reconciliation stays predictable.

## Context
The "Group by Employee" feature is used by payroll accountants who expect one Xero sync per employee. When FX variance is present, the sync count doubles unexpectedly, breaking downstream reconciliation and confusing bookkeepers.

## Capability
When "Group by Employee" is enabled and FX variance exists, accountants need FX variance to appear as an additional line item within each employee's existing sync rather than as its own separate sync.

## Acceptance Criteria
- [ ] With "Group by Employee" enabled and 2 employees, exactly 2 syncs are created in Xero.
- [ ] Each sync contains the FX variance line item for that employee alongside the other payroll line items.
- [ ] With "Group by Employee" disabled, existing sync behavior is unchanged.
- [ ] No data loss occurs — all FX variance amounts are preserved in the output.

## Definition of Done
- [ ] Code reviewed by at least one peer.
- [ ] Regression test added covering the 2-employee + FX variance scenario.
- [ ] Deployed to staging and verified against a test Xero account.
- [ ] No existing sync tests broken.

## Reproduction Steps
1. Enable "Group by Employee" in the sync settings.
2. Create a payroll run with 2 employees that includes an FX variance amount.
3. Trigger a sync to Xero.
4. Observe the number of syncs created in Xero.

## Actual vs. Expected Behavior
| | Behavior |
|---|---|
| **Actual** | 4 syncs created in Xero — 2 payroll syncs plus 1 FX variance sync per employee. |
| **Expected** | 2 syncs created in Xero — 1 per employee, each containing the FX variance as a line item. |

## Environment
Reproducible in staging. Affects all accounts with "Group by Employee" enabled when FX variance is non-zero.

### What Changed

- Added reproduction steps so any developer can verify the bug independently without relying on the reporter's environment.
- Introduced a user story grounding the bug in accountant impact rather than describing system internals.
- Replaced the prose actual/expected description with the table format specified in the bug template, making the delta scannable at a glance.

---

## Infrastructure/Ops: Add S2S Auth Credentials to AWS

### Before

**Summary:** Add S2S Auth Credentials to AWS for Accounting Integrations

**Description:** Adding S2S Internal Auth Token generation to Accounting Integrations, and will deprecate our use of Okta. This requires adding the S2S internal Auth client secrets to AWS Secrets Manager for the respective environments (Staging, Tour, Production)

### After

**Summary:** Add S2S internal auth client secrets to AWS Secrets Manager for Accounting Integrations across all environments

**Description:**

## User Story
As a developer on the Accounting Integrations team, I want the S2S internal auth credentials stored in AWS Secrets Manager, so that the service can authenticate using the company-wide S2S standard without depending on Okta.

## Context
The company is migrating all internal service-to-service authentication from Okta to a centralized S2S token standard. Accounting Integrations must adopt S2S auth before Okta credentials are revoked. Staging, Tour, and Production each require their own secret.

## Capability
Developers need the S2S internal auth client secrets provisioned in AWS Secrets Manager for every environment so that Accounting Integrations can generate tokens using the new auth standard.

## Acceptance Criteria
- [ ] S2S client secret is present in AWS Secrets Manager for the Staging environment.
- [ ] S2S client secret is present in AWS Secrets Manager for the Tour environment.
- [ ] S2S client secret is present in AWS Secrets Manager for the Production environment.
- [ ] Accounting Integrations can successfully generate an S2S token in each environment using the stored credentials.
- [ ] Okta credentials remain in place until token generation is confirmed working in all three environments.

## Definition of Done
- [ ] Secrets verified present in all three environments by a second team member.
- [ ] Token generation tested end-to-end in Staging before Production secret is activated.
- [ ] Runbook updated to reflect the new secret paths and rotation procedure.

## Affected Services
- **Accounting Integrations** — primary consumer; will switch from Okta to S2S token generation once secrets are in place.

## Rollback Plan
Okta credentials are not removed as part of this ticket. If S2S token generation fails in any environment, revert the auth configuration to use the existing Okta credentials while the issue is investigated. No application code change is required to roll back.

## Verification Steps
1. Log into the AWS console for each environment and confirm the secret exists at the expected path.
2. Trigger a test auth request from Accounting Integrations in Staging and confirm a valid S2S token is returned.
3. Repeat step 2 for Tour and Production after Staging is confirmed working.

### What Changed

- The original ticket had no acceptance criteria; the rewrite adds one AC item per environment so the work is unambiguously complete when all three are checked off.
- Added a rollback plan clarifying that Okta credentials are intentionally left in place, which removes ambiguity about sequencing and risk.
- Provided verification steps with concrete actions rather than leaving "add the secrets" as the entire definition of success.

---

## Tech Debt: Parallelize the AIS AutoSync Job

### Before

**Summary:** Parallelize the AIS AutoSync Job

**Description:**
1. Extract the Run loop body into syncIntegration, syncPayrolls, syncAdjustments, and syncInvoices methods. Pure structural change, no behavior change.
2. Logging cleanup: Downgrade noisy per-item logs from Info to Debug, remove redundant fetch-count logs, and simplify enqueueEmail logging. Reduces log volume in production.
3. Concurrency: Process integrations in parallel using errgroup (limit 20). Adds atomic counters for job-level metrics and a 2-hour activeDeadlineSeconds timeout to the Helm cronjob.

This will help us autosync 3000+ current companies in less than 10 minutes rather than hit the hour long context.

### After

**Summary:** AutoSync job processes all companies within 10 minutes by running integrations in parallel

**Description:**

## User Story
As a developer maintaining the AutoSync pipeline, I want integrations processed concurrently rather than sequentially, so that the job completes within 10 minutes regardless of company count and no longer risks hitting the context deadline.

## Context
The AutoSync job currently processes integrations one at a time. With 3,000+ companies enrolled, the job regularly approaches the one-hour context limit, creating a reliability risk for every company synced near the end of the queue. This refactor is due now because the company count has grown to a level where sequential processing is no longer viable.

## Capability
Developers need the AutoSync job to process multiple company integrations simultaneously so that the total run time stays well under 10 minutes even as the company count continues to grow.

## Acceptance Criteria
- [ ] Integrations are processed in parallel with a concurrency limit that prevents resource exhaustion.
- [ ] A full run across 3,000+ companies completes in under 10 minutes.
- [ ] No integration results are dropped or duplicated compared to the sequential run.
- [ ] Job-level metrics (success count, failure count, duration) are visible in monitoring after the run.
- [ ] The job does not exceed its configured deadline under normal load.

## Definition of Done
- [ ] Code reviewed by at least one peer.
- [ ] Existing AutoSync test suite passes without modification.
- [ ] Data integrity verified by comparing sync output before and after the change against a known dataset.
- [ ] Deployed to staging and a full run timed to confirm the sub-10-minute target.
- [ ] Logging volume in production confirmed reduced without losing meaningful signal.

## Dev Notes
- Parallelism should use errgroup with a concurrency cap to avoid overwhelming downstream services.
- Atomic counters are needed for job-level metrics since goroutines share state.
- The Helm cronjob's `activeDeadlineSeconds` should be set to 2 hours as a hard ceiling, but success is measured by consistently finishing in under 10 minutes.
- Logging cleanup is bundled here because the high log volume at Info level currently masks meaningful errors; downgrade per-item logs to Debug as part of this change.

## Current State
The AutoSync job's main loop processes each integration sequentially in a single goroutine. With 3,000+ companies, the job takes close to 60 minutes, regularly threatening the context timeout. The loop body is monolithic, making concurrency difficult to introduce safely without first extracting it into discrete methods.

## Why Now
Company count has crossed a threshold where sequential processing is unreliable rather than merely slow. A context deadline failure silently drops syncs for all companies processed after the failure point. Deferring this refactor increases the probability of silent data loss with every new company that onboards.

### What Changed

- Replaced an implementation task list (method names, library choices, Helm YAML values) with a user story and acceptance criteria that define success in observable, testable terms — the implementation details were moved to Dev Notes where they belong.
- Added a "Why Now" section that explains the business risk (silent data loss on context deadline breach) rather than burying it in a single sentence at the bottom.
- Separated what needs to be true (AC) from how it might be built (Dev Notes), giving the developer implementation freedom while keeping the reviewer focused on outcomes.
