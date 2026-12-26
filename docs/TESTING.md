# Testing and Validation Plan

This document describes how to validate the Email Workflow without changing its exported UiPath workflow files.

> The workflow owner has reported successful end-to-end tests, including receiving generated email replies. The cases below extend that validation; they are not claims that the current implementation has failed these cases.

## Test safely

- Use a dedicated test mailbox and synthetic invoices.
- Use test purchase orders in a non-production Data Fabric entity.
- Keep external email sending disabled or use a controlled recipient during tests.
- Record the UiPath execution/run ID, test case, expected result, actual result, and any reviewer decision.
- Do not put real invoice text, personal data, access tokens, or mailbox contents in GitHub test artifacts.

## Functional test matrix

| Scenario | Input setup | Expected behavior to verify |
|---|---|---|
| Matching invoice | Invoice and PO agree on vendor, reference, lines, tax, and total | Correct PO is selected; no unsupported discrepancy is invented; expected email path completes. |
| Total variance below threshold | Difference is below the configured USD 100 threshold | Confirm the recommendation follows the configured policy and other discrepancies are still considered. |
| Total variance at threshold | Difference is exactly USD 100 | Confirm boundary behavior; the investigation prompt says escalation is mandatory when the difference is greater than USD 100. |
| Total variance above threshold | Difference exceeds USD 100 | Human-review escalation is triggered as configured. |
| Quantity mismatch | Invoice quantity differs from the PO | Finding identifies the correct line, values, and evidence; routing follows policy. |
| Unit-price mismatch | Invoice unit price differs from the PO | Agent checks available supporting evidence and does not claim an unavailable contract lookup. |
| Tax/freight mismatch | Tax or freight differs while line items match | Difference is explained and recommendation follows the configured tolerance. |
| Missing PO | PO reference does not exist | Verify the current no-match path and decide whether a notification/manual-review path is required. |
| Duplicate PO match | More than one record has the same PO reference | Verify that the workflow does not silently compare against an arbitrary record. |
| Missing extraction field | Invoice omits a date, currency, total, or PO reference | Missing data is represented safely; it must not be treated as a successful approval. |
| Poor source text | Garbled or incomplete invoice body | Extraction notes flag uncertainty; downstream processing handles it safely. |
| Explicit rejection case | Synthetic test case with a policy-defined rejection condition | Confirm rejection cannot accidentally reach the automatic external-email path. |
| Approval rejection | Reviewer selects Reject | Confirm the workflow ends without sending the generated reply. |
| Agent/connector failure | Simulate or safely induce a transient failure in a test environment | Failure is visible and does not become a false success or approval. |
| Email send failure | Use a controlled test recipient and safe failure simulation | Run status makes the send failure visible; retries do not create duplicate replies. |

## Metrics worth recording

- **Extraction field accuracy:** correctly extracted non-null fields / fields checked.
- **PO match accuracy:** correct PO selected / PO-match test cases.
- **Discrepancy precision:** valid reported discrepancies / all reported discrepancies.
- **Discrepancy recall:** valid discrepancies found / all known discrepancies in the test set.
- **Escalation accuracy:** correctly escalated cases / cases requiring escalation.
- **False-approval count:** cases approved despite a blocking discrepancy. Target: zero in the test set.
- **End-to-end completion rate:** successful runs / eligible test runs.
- **Email correctness:** replies sent to the intended test thread with accurate, appropriate content.

## Release gate

Before using a live mailbox, review the test results with the workflow owner. Resolve any false approvals, incorrect PO matches, unintended external replies, or unhandled failure paths first. Document the model name/version and relevant UiPath connection/resource configuration used for the tested release.
