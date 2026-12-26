# Email Workflow — AI-Powered Invoice Processing with UiPath

An agentic email-to-invoice review workflow built with **UiPath Studio Web**, **Maestro orchestration**, **UiPath Agents**, **Gmail**, and **Data Fabric**.

The solution is designed to receive invoice-related emails, extract invoice information, locate a matching purchase order (PO), investigate discrepancies, route exceptions for human review, and generate an email reply.

> **Project status:** Working prototype under active development. The repository contains the exported UiPath solution and agent configurations. Review the **Current limitations and next improvements** section before using it with real financial data.

---

## Overview

The workflow currently follows this path:

1. **Email trigger** — watches the Gmail Inbox for incoming messages whose subject contains `invoice`.
2. **Invoice extraction** — sends the email body text to the Data Extraction Agent, which returns invoice fields as structured JSON.
3. **Data preparation** — a JavaScript step parses the extraction result and maps invoice, vendor, and line-item fields.
4. **Purchase-order lookup** — queries the UiPath Data Fabric entity `Purchase_Orders` using the extracted PO reference.
5. **Discrepancy investigation** — when a matching PO is found, the Discrepancy Investigation Agent is asked to compare the invoice and PO and return findings, a total amount delta, a recommendation, and an escalation flag.
6. **Human review** — when the investigation output has `escalated = true`, a Quick Approval form is routed to the configured reviewer.
7. **Email generation and reply** — the Mail Generating Agent produces HTML email content, and the Gmail Reply activity sends it as a reply to the original message.

### Workflow diagram

```mermaid
flowchart TD
    A[Gmail: Invoice email received] --> B[Data Extraction Agent]
    B --> C[JavaScript: Parse and map invoice JSON]
    C --> D[Data Fabric: Find PO by PO reference]
    D --> E{Matching PO found?}
    E -- No --> X[End]
    E -- Yes --> F[Discrepancy Investigation Agent]
    F --> G{Escalation required?}
    G -- Yes --> H[Quick Approval / Human Review]
    H -- Reject --> X
    H -- Approve --> I[Mail Generating Agent]
    G -- No --> I
    I --> J[Gmail: Reply to original email]
    J --> K[End]
```

The diagram reflects the current exported workflow configuration. In particular, the current no-match branch ends the workflow; it does not yet send a missing-PO notification.

---

## Agents

### 1. Data Extraction Agent

**Input:** Plain-text email body.

**Purpose:** Extract invoice information without inventing missing values.

The agent is instructed to return JSON containing:

- Invoice number, issue date, due date, and PO reference
- Currency and vendor details
- Remit-to address and contact email
- Line-item descriptions, codes, quantities, unit rates, and amounts
- Subtotal, tax, total, and extraction notes

It is instructed to normalize dates to `YYYY-MM-DD`, represent monetary values as numbers, preserve missing values as `null`, and flag arithmetic or source-text issues.

### 2. Discrepancy Investigation Agent

**Inputs:** Extracted invoice data and the matching Data Fabric PO record.

**Purpose:** Identify and explain potential invoice-to-PO discrepancies, including:

- Total amount mismatches
- Quantity and unit-price variances
- Line-extension arithmetic errors
- Tax and freight differences
- Unmatched invoice line items
- Vendor, date, currency, and remit-to differences

The configured prompt defines three possible recommendations:

| Recommendation | Intended meaning |
|---|---|
| `approve` | No blocking discrepancy; the invoice meets the configured approval conditions. |
| `escalate` | A material discrepancy or other condition requires human review. |
| `reject` | There is direct evidence of fraud or another serious issue. |

The prompt defines a **USD 100 total-difference threshold** for escalation. This is a prompt-level business rule and should be validated against the organization's actual approval policy before production use.

### 3. Mail Generating Agent

**Input:** Discrepancy Investigation Agent output.

**Purpose:** Generate a professional HTML email reply. Its prompt emphasizes email-client compatibility, responsive layout, factual accuracy, and avoiding invented details.

---

## Technology

- **UiPath Studio Web** — workflow and solution authoring
- **UiPath Maestro** — orchestration runtime
- **UiPath Agents** — extraction, investigation, and email generation
- **Gmail connector** — incoming email trigger and reply
- **UiPath Data Fabric** — purchase-order lookup
- **JavaScript** — parsing and mapping extracted invoice JSON
- **Human-in-the-loop Quick Form** — exception review

The exported solution declares a minimum Studio version of **2025.04.0**.

**Model-version note:** The live UiPath workflow is reported by the project owner to use GPT-6.1 Terra for its autonomous agent. The committed agent JSON snapshots currently contain `gpt-5.6-terra` in their model settings. Treat the live UiPath configuration as authoritative and re-export the solution after confirming the intended model settings, so the repository and deployed workflow do not drift.

---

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
├── Automatrix.uipx
├── SolutionStorage.json
└── README.md
```

The JSON and flow files are UiPath-generated project/solution artifacts. The repository is intended to preserve the UiPath solution structure rather than present the workflow as a standalone Python or Node.js application.

---

## Prerequisites and configuration

Before running the solution in another UiPath environment, configure the following:

1. **UiPath Studio Web / Automation Cloud** with a version compatible with the exported solution.
2. **Gmail Integration Service connection** with the required mailbox permissions. Re-authenticate the connection in the target environment; do not rely on another user's connection identifiers.
3. **Data Fabric entity:** create or import an entity named `Purchase_Orders` with the fields referenced by the workflow, including `poNumber`, `vendorName`, `poDate`, `lineItems`, `subtotal`, `taxAmount`, `freightAmount`, and `totalAmount`.
4. **PO data:** populate the entity with representative purchase orders and ensure PO references use a consistent format.
5. **Human-review routing:** configure the intended reviewer and verify the selected notification channel is available in the target tenant.
6. **Agent dependencies:** select models and configure any required knowledge sources or tools in the target environment.

### Deployment notes

- Import/open the solution using UiPath Studio Web or the supported UiPath solution workflow.
- Rebind environment-specific connections and resources.
- Verify the Data Fabric entity and its field names.
- Run the workflow against test emails and test PO records before enabling it for a live mailbox.
- Start with draft-only or otherwise controlled email sending until the generated replies have been reviewed.

---

## Current limitations and next improvements

The repository contains several implementation details worth addressing before production use. These are documented here so the current behavior is not confused with the intended future behavior.

### 1. Invoice attachments are not processed yet

The Gmail trigger passes the email `Body` to the extraction agent. The current extraction prompt expects plain text. The exported flow does not show a PDF/attachment download, OCR, or document-understanding step.

**Improve by:** retrieving supported attachments, validating file type and size, extracting text with UiPath Document Understanding or an OCR/document parser, and passing the extracted text to the agent. Keep the email-body path for invoices pasted directly into messages.

### 2. Align the extraction and investigation schemas

The extraction agent emits snake_case fields such as `po_reference`, `vendor_name`, `line_items`, `unit_rate`, and `amount`. The investigation agent's prompt and input descriptions refer to a different structure, including camelCase names such as `poReference`, `vendorName`, `lineItems`, `unitPrice`, and `lineTotal`.

The JavaScript step creates a mapped object, but the current investigation-agent input is wired to the original extraction output rather than that mapped object. It also applies `JSON.stringify` to the extraction output even though that output is already a JSON string.

**Improve by:** define one canonical invoice schema and use it end-to-end. Map the extraction output once, pass the mapped object to the investigation agent, and avoid double-encoding JSON. Add schema validation before the PO lookup and investigation steps.

### 3. Verify discrepancy-agent tools and evidence sources

The investigation prompt refers to a `vendor_contracts` retrieval tool and a `Large Discrepancy` action. Those tools are not present in the checked-in agent configuration's tool list.

**Improve by:** configure the required retrieval/action tools in UiPath, or revise the prompt so it only describes capabilities that are actually connected. Require evidence references for contract-based conclusions and test the escalation action explicitly.

### 4. Handle missing and duplicate purchase orders

The current PO lookup filters by PO number. If no record is found, the workflow goes directly to End. The current flow does not visibly distinguish duplicate matches from a single match.

**Improve by:** add explicit branches for:
- No PO found — notify the sender or route to an operations queue.
- Exactly one PO found — continue to investigation.
- Multiple POs found — stop automatic processing and request human resolution.

### 5. Strengthen human approval controls

The current Quick Form is triggered by the investigation agent's `escalated` flag. The form exposes the first discrepancy, total delta, and recommendation, and has Approve and Reject outcomes.

**Improve by:** show all discrepancies, evidence, invoice/PO identifiers, and the proposed action. Make approval an explicit, auditable decision; do not let an editable recommendation field silently override the agent's result. Consider requiring a reviewer comment for overrides and rejections.

### 6. Make email sending safer

The Gmail Reply activity is configured with `saveAsDraft = false`, so the generated reply is sent rather than saved as a draft.

**Improve by:** use draft mode during testing, add a final human approval gate for external replies, and ensure the generated content is valid HTML without unnecessary nested wrappers. Log the original message ID and resulting reply/thread ID without storing sensitive message content unnecessarily.

### 7. Add robust error handling and observability

The current flow should be extended to handle malformed extraction JSON, missing fields, failed agent runs, connector errors, Data Fabric outages, and email-send failures.

**Improve by:** add retry policies for transient failures, clear failure branches, structured run logs, correlation IDs, and a dead-letter/manual-review path. Never treat a failed extraction or missing value as a successful approval.

### 8. Build a proper evaluation dataset

Evaluation folders are included in the solution, but the workflow should be tested against a broader set of realistic, anonymized cases.

**Suggested cases:**
- Exact invoice/PO match
- Total mismatch just below, equal to, and above the threshold
- Quantity and unit-price mismatch
- Missing or duplicate PO
- Missing invoice fields
- Multiple line items and currency variations
- Poor OCR or malformed invoice text
- Unauthorized remit-to change
- Agent/tool timeout and malformed agent output

Track extraction field accuracy, discrepancy precision/recall, escalation correctness, false approvals, and end-to-end completion rate.

---

## Security and privacy

This project handles email and financial-document data. Before publishing or deploying it:

- Never commit OAuth tokens, API keys, passwords, client secrets, or real invoice/PO data.
- Use UiPath-managed connections and credentials; re-authenticate connections in each environment.
- Review exported connection/resource files before making the repository public. The current Gmail connection metadata includes a mailbox identifier and resource IDs, even though the checked-in file does not contain an OAuth token.
- Use anonymized sample invoices and purchase orders for demonstrations and evaluation.
- Apply least-privilege access to Gmail, Data Fabric, and human-review resources.
- Consider whether publishing personal mailbox identifiers and tenant-specific resource IDs is appropriate for your portfolio.

---

## Roadmap

- [ ] Add invoice attachment download and OCR/document extraction
- [ ] Standardize invoice and PO schemas across all agents
- [ ] Connect and test contract retrieval and escalation tools
- [ ] Add missing-PO and duplicate-PO handling
- [ ] Expand the human-review form with evidence and audit comments
- [ ] Add draft-first email sending and explicit send approval
- [ ] Add retries, exception handling, and structured logs
- [ ] Expand agent evaluation datasets and document measured results
- [ ] Add anonymized end-to-end demo assets

---

## Disclaimer

This repository is an educational/prototype automation project. It is not a substitute for an organization's financial controls, ERP validation, legal review, or authorized payment-approval process. Do not use automated recommendations as the sole basis for releasing payments.
