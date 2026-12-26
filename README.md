# Email Workflow — AI-Powered Invoice Processing with UiPath

An agentic email-to-invoice review workflow built with **UiPath Studio Web**, **Maestro orchestration**, **UiPath Agents**, **Gmail**, and **Data Fabric**.

The workflow receives invoice-related emails, extracts invoice information, looks up the referenced purchase order (PO), investigates differences, routes escalations for human review, and generates a reply in the original email thread.

> **Project status:** Working prototype. The owner has successfully tested the end-to-end workflow, including receiving generated email replies. The test plan in [docs/TESTING.md](docs/TESTING.md) describes additional edge cases to validate; it does not imply that the demonstrated workflow is broken.

## At a glance

| Component | Responsibility |
|---|---|
| Gmail trigger | Detects new Inbox messages with `invoice` in the subject |
| Data Extraction Agent | Extracts invoice fields from the email body text |
| JavaScript step | Parses extraction JSON and prepares fields used by the PO lookup |
| UiPath Data Fabric | Finds matching records in `Purchase_Orders` |
| Discrepancy Investigation Agent | Compares invoice data with the matching PO and recommends an action |
| Quick Form | Requests human review when the agent flags an escalation |
| Mail Generating Agent | Creates the email reply content |
| Gmail Reply | Replies to the original email thread |

## Workflow

```mermaid
flowchart TD
    A[Gmail: Invoice email received] --> B[Data Extraction Agent]
    B --> C[JavaScript: Parse invoice JSON]
    C --> D[Data Fabric: Query Purchase_Orders by PO reference]
    D --> E{Any matching PO records?}
    E -- No --> X[End]
    E -- Yes --> F[Discrepancy Investigation Agent]
    F --> G{Escalation flag true?}
    G -- Yes --> H[Quick Approval form]
    H -- Reject --> X
    H -- Approve --> I[Mail Generating Agent]
    G -- No --> I
    I --> J[Gmail: Reply to original email]
    J --> K[End]
```

### Current branch behavior

- The Gmail trigger watches the Inbox and filters for subjects containing `invoice`.
- The Data Extraction Agent receives the email `Body` as plain text.
- The JavaScript step parses `invoiceData` and creates a mapped object. The PO lookup uses the extracted `po_reference`.
- The Discrepancy Investigation Agent receives the original extraction JSON string and the Data Fabric query result. Its input description explicitly allows field names to vary. The mapped JavaScript object is not the value currently wired into this agent input; this is a design detail to preserve and test, not by itself proof of a defect.
- If no PO record is found, the current flow ends. It does not currently send a missing-PO notification.
- If the investigation output has `escalated = true`, the Quick Form is shown. **Approve** continues to email generation; **Reject** ends the flow.
- If the escalation flag is false, the flow proceeds directly to email generation.
- The Gmail Reply activity currently has `saveAsDraft = false`, so the reply is sent rather than saved as a draft.

## Agents

### 1. Data Extraction Agent

**Input:** Plain-text email body.

**Purpose:** Extract invoice information into a predictable JSON structure for downstream processing.

The configured extraction schema includes:

- Invoice number, issue date, due date, PO reference, and currency
- Vendor name, address, remit-to address, and contact email
- Line-item descriptions, SKU/code, quantity, unit rate, and amount
- Subtotal, tax, total, and extraction notes

The prompt instructs the agent to use `null` for missing or unreadable values, normalize dates to `YYYY-MM-DD`, return monetary values as numbers, preserve source values, and flag arithmetic or text-quality issues.

### 2. Discrepancy Investigation Agent

**Inputs:** Extracted invoice JSON string and matching PO data.

**Purpose:** Compare invoice and PO details and return structured findings.

The configured output includes:

- `discrepancies` — field, invoice value, PO value, severity, explanation, evidence, and applicable delta
- `totalAmountDelta` — absolute difference between invoice and PO totals
- `recommendation` — `approve`, `escalate`, or `reject`
- `escalated` — escalation status used by the workflow decision

The prompt defines a **USD 100 total-difference threshold** and additional rules for line items, tax, freight, vendor details, and evidence. Treat this as a prototype business rule, not a universal accounting policy.

The prompt refers to a `vendor_contracts` retrieval capability and a `Large Discrepancy` action. The exported agent JSON alone does not establish whether those capabilities are provisioned in the live UiPath tenant. Verify the actual connected tools/resources in Studio before relying on contract lookups or escalation actions.

### 3. Mail Generating Agent

**Input:** Discrepancy Investigation Agent output.

**Purpose:** Generate a professional HTML email reply. Its system instructions emphasize valid HTML, email-client compatibility, responsive layout, factual accuracy, and avoiding invented details.

### Model version note

The checked-in agent export currently serializes `gpt-5.6-terra` in the settings for the extraction, investigation, and mail-generating agent artifacts. The project owner has separately confirmed that the **live Mail Generating Agent is configured to GPT-6.1 Terra** in UiPath.

This is a difference between the exported snapshot and the live configuration, not a claim about which model is currently running. Treat the deployed UiPath configuration as authoritative. Re-export the solution after model changes if you want the repository snapshot to match the live environment.

## Technology

- **UiPath Studio Web** — workflow and solution authoring
- **UiPath Maestro** — orchestration
- **UiPath Agents** — extraction, investigation, and email generation
- **Gmail connector** — incoming email trigger and reply
- **UiPath Data Fabric** — purchase-order lookup
- **JavaScript** — parsing and mapping extracted invoice JSON
- **Quick Form** — human-in-the-loop escalation review

The exported solution declares a minimum Studio version of **2025.04.0**.

## Repository structure

```text
Email-Workflow/
├── Data Extraction Agent/
│   ├── agent.json
│   ├── entry-points.json
│   ├── evals/
│   └── project.uiproj
├── Discrepancy Investigation Agent/
│   ├── agent.json
│   ├── entry-points.json
│   ├── evals/
│   └── project.uiproj
├── Flow/
│   ├── new.flow
│   ├── new.bpmn
│   ├── entry-points.json
│   ├── bindings_v2.json
│   ├── evals/
│   └── project.uiproj
├── resources/
│   └── solution_folder/
├── userProfile/
├── docs/
│   └── TESTING.md
├── Automatrix.uipx
├── SolutionStorage.json
└── README.md
```

The JSON, BPMN, and flow files are UiPath-generated solution artifacts. Keep their folder structure intact when importing or re-opening the solution.

## Prerequisites and environment setup

To run the solution in another UiPath environment:

1. Use a compatible UiPath Studio Web / Automation Cloud environment.
2. Configure and authenticate a Gmail Integration Service connection with the required mailbox permissions.
3. Create or import a Data Fabric entity named `Purchase_Orders`.
4. Ensure the entity contains the fields used by the query and investigation, including `poNumber`, `vendorName`, `poDate`, `lineItems`, `subtotal`, `taxAmount`, `freightAmount`, and `totalAmount`.
5. Populate the entity with representative PO records. Keep PO reference formats consistent.
6. Reconfigure the human-review assignee and supported notification channels for the target tenant.
7. Verify the agent models, connected tools, and any knowledge sources in the target environment.

### Deployment checklist

- Import/open the solution using the supported UiPath solution workflow.
- Rebind environment-specific connections and resources; do not assume exported connection IDs will work in another tenant.
- Verify Data Fabric entity names, fields, and sample records.
- Run controlled test emails before enabling a live mailbox.
- Confirm the Quick Form recipient and Approve/Reject behavior.
- Confirm whether replies should be sent automatically or held as drafts during the rollout.

## Testing

The repository includes a scenario-based validation plan in **[docs/TESTING.md](docs/TESTING.md)**. It covers matching invoices, threshold boundaries, quantity and price differences, missing/duplicate POs, extraction uncertainty, rejection routing, connector failures, and suggested quality metrics.

The owner has reported successful end-to-end tests. The additional cases are intended to broaden coverage and measure reliability; they are not assertions that these cases have already failed.

## Known limitations and improvement opportunities

These are opportunities to extend the current working prototype, not a statement that its demonstrated path is non-functional.

1. **Attachments:** The current trigger passes the email body to the extraction agent. Add attachment retrieval and document extraction if PDF/image invoices need to be supported.
2. **No-match handling:** A missing PO currently ends the flow. Consider a notification or manual-review queue.
3. **Duplicate matches:** Define explicit handling when a PO reference returns multiple records.
4. **Tool availability:** Confirm the live availability of the contract retrieval and escalation tools mentioned in the investigation prompt.
5. **Approval context:** Consider showing every discrepancy, its evidence, invoice/PO values, and reviewer comments in the Quick Form.
6. **Email rollout safety:** Consider draft-first testing and a controlled release before enabling automatic external replies.
7. **Resilience:** Add explicit handling for malformed agent output, missing fields, transient connector failures, and duplicate email events.
8. **Evaluation:** Expand the evaluation datasets and track extraction accuracy, PO-match accuracy, discrepancy precision/recall, escalation accuracy, false approvals, and end-to-end completion rate.

## Security and privacy

This workflow processes email and financial-document information.

- Never commit OAuth tokens, API keys, passwords, private keys, or real invoice/PO content.
- Use UiPath-managed connections and credentials; re-authenticate connections in each environment.
- Review exported connection and user-profile metadata before publishing. The current export includes a mailbox identifier and tenant/resource IDs, but the connection descriptor inspected for this README uses `AuthenticateAfterDeployment` and does not contain an OAuth token.
- Use anonymized invoices and PO records in demonstrations and evaluation sets.
- Apply least-privilege permissions to Gmail, Data Fabric, and human-review resources.
- See [SECURITY.md](SECURITY.md) for reporting and handling guidance.

## Roadmap

- [ ] Add PDF/image attachment extraction where required
- [ ] Add missing-PO and duplicate-PO handling
- [ ] Verify and document live contract retrieval / escalation tool bindings
- [ ] Expand human-review context and audit comments
- [ ] Add controlled draft-first email rollout
- [ ] Improve retries, exception paths, and execution observability
- [ ] Expand evaluation datasets and record measured results
- [ ] Keep exported model/resource configuration synchronized with the deployed solution

## Disclaimer

This repository is an educational/prototype automation project. It is not a substitute for an organization's financial controls, ERP validation, legal review, or authorized payment-approval process. Do not use automated recommendations as the sole basis for releasing payments.
