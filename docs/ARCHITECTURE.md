# Architecture Notes

This document describes the checked-in UiPath export. It is intentionally descriptive: it does not change the workflow or agent configurations.

## Runtime sequence

1. **Email Received** — Gmail Inbox polling trigger. Its exported filter checks whether the subject contains `invoice`.
2. **Data Extraction Agent** — receives `$vars.emailReceived1.output.Body` as `InvoiceText`.
3. **Script** — parses `$vars.dataExtractionAgent1.output.invoiceData`, then creates a mapped object with invoice, vendor, and line-item sections.
4. **Query entity records** — reads the `Purchase_Orders` Data Fabric entity, filtering `poNumber` against the extracted `invoice.po_reference`.
5. **Decision** — checks whether the query result count is zero. The zero-match path ends; the non-zero path continues.
6. **Discrepancy Investigation Agent** — receives the original extraction agent's `invoiceData` output and the Data Fabric query output, each passed as JSON text.
7. **Decision 2** — checks whether `discrepancyInvestigationAgent1.output.escalated == true`.
8. **Quick Form** — on escalation, presents the configured approval form. Approve continues to email generation; Reject ends the workflow.
9. **Mail generating Agent** — receives the discrepancy investigation output and generates email content.
10. **Reply to Email** — replies to the triggering Gmail message using its message ID.

## Important implementation details

- The JavaScript mapping step currently feeds the PO lookup by extracting the PO reference. The investigation agent is wired to the original extraction output, not the mapped script result.
- The investigation agent's input description says field names may vary, and its prompt instructs it to reason over the structure it receives. Whether this is sufficient should be measured with representative tests, rather than inferred from field-name differences alone.
- The no-match branch currently ends the flow.
- The human-review branch uses the Quick Form outcome: Approve continues; Reject ends.
- The reply activity is configured with `saveAsDraft = false`.
- The exported BPMN/flow artifacts contain connection and tenant-specific resource references. Rebind these when deploying to another environment.

## Exported versus live configuration

UiPath exports are snapshots. Model selections, connection bindings, and provisioned tools can change in the live tenant after an export. The checked-in agent JSON currently records `gpt-5.6-terra` for its agent artifacts. The project owner has stated that the live Mail Generating Agent is configured with GPT-6.1 Terra. Re-export from UiPath when synchronizing the repository with the current deployment.

Do not infer the live model or connected-tool state solely from an older repository export.
