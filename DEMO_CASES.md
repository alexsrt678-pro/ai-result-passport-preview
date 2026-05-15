# AI Result Passport — Demo Cases

These cases describe the public behavior of AI Result Passport. They are written for external reviewers and focus on the visible result format: object, passed checks, review needs, status, and next step.

## Case 1 - AI Agent For Incoming Customer Requests

**Input situation**

A support team uses an AI agent to triage incoming customer requests. One request contains a billing question, a possible cancellation risk, and an unclear priority.

**Operator result**

1. Object: Incoming customer request handled by an AI support agent
2. Passed: customer intent was identified; billing topic was detected; follow-up path was created
3. Requires control: cancellation risk and priority need human confirmation
4. Status: RECHECK
5. Next step: ask a support lead to confirm priority and assign the request to billing support

**Status**

RECHECK

**Next step**

Confirm the priority and route the request to the right support owner.

**Why this matters**

The AI agent output becomes reviewable instead of staying as a loose chat response. A manager can see what was handled and what still needs attention.

## Case 2 - AI-Generated Weekly Sales Report

**Input situation**

An AI assistant drafts a weekly sales report from team notes, pipeline changes, and regional updates.

**Operator result**

1. Object: AI-generated weekly sales report for the sales team
2. Passed: source notes were received; report draft was created; key sections were summarized
3. Requires control: revenue totals and forecast claims need review before sharing
4. Status: READY_FOR_REVIEW
5. Next step: review the numbers and approve the report for distribution

**Status**

READY_FOR_REVIEW

**Next step**

Check the revenue totals, confirm forecast language, and approve the report.

**Why this matters**

The report is no longer just generated text. It has a visible review status and a clear approval path.

## Case 3 - Multiple AI Assistants Requiring Passporting

**Input situation**

A company uses several AI assistants across support, sales, and operations. Each assistant creates useful outputs, but the team needs one way to understand result status and follow-up actions.

**Operator result**

1. Object: Cross-team AI assistant output set
2. Passed: outputs were collected; each result received a public summary; checkpoint candidates were identified
3. Requires control: owners must confirm which results should become official records
4. Status: PARTIAL
5. Next step: select the outputs that should become searchable checkpoints

**Status**

PARTIAL

**Next step**

Choose which AI outputs should be saved as searchable checkpoints.

**Why this matters**

Teams can compare AI-generated results using the same public passport format, even when the outputs come from different assistants.
