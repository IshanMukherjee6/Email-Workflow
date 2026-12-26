# v1.0.0 Portfolio Release Notes

## Release status

**Prepared for portfolio publication; security review still required before creating the public v1.0.0 release.**

This is a portfolio/demo release of the working UiPath prototype, not a production deployment approval.

## Included

- Gmail Inbox trigger for invoice-related messages
- Invoice extraction agent
- JavaScript parsing and PO-reference mapping
- UiPath Data Fabric purchase-order lookup
- Discrepancy investigation agent
- Quick Form human review for escalations
- Mail generation agent and Gmail reply
- Documentation for architecture, testing, setup, and security

## Validation reported by the project owner

The owner reports successful end-to-end testing, including receiving generated email replies. This release note does not claim independent execution or validation by a third party.

## Before publishing the GitHub Release

- [ ] Review and sanitize mailbox address, tenant IDs, folder IDs, and connection/resource IDs in exported metadata, including historical commits where appropriate.
- [ ] Confirm no OAuth tokens, API keys, passwords, or real invoice/customer data exist in repository files or Git history.
- [ ] Confirm the live agent model and update/re-export the UiPath solution snapshot if the checked-in export is intended to represent the deployed model configuration.
- [ ] Run and record negative-path tests (incorrect totals, missing PO, rejected approval, malformed extraction, and connector failure).
- [ ] Confirm screenshots/demo video contain only synthetic or anonymized data.

## Scope and limitations

The workflow is an educational/portfolio prototype. The current flow processes the email body text; PDF/image attachment extraction is not shown in the checked-in workflow. A missing PO currently follows the no-match end branch. The Gmail reply activity is configured to send rather than save a draft.

Do not use automated recommendations as the sole authorization for payment release. Real business deployment requires organization-specific security, accounting controls, auditability, and operational validation.
