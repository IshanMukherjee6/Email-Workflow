# Security Policy

## Scope

This repository contains an exported UiPath automation solution that interacts with email and invoice / purchase-order information.

## Reporting a security concern

Please do not publish credentials, private invoice samples, mailbox contents, or exploitable details in a public issue. Contact the repository owner privately through the GitHub profile.

## Data handling

- Do not commit OAuth access or refresh tokens, API keys, passwords, private keys, or exported credential files.
- Do not commit real invoice documents, purchase orders, customer data, or message bodies.
- Use synthetic or anonymized data for demonstrations and evaluation datasets.
- Use least-privilege Gmail, Data Fabric, and human-review permissions.
- Re-authenticate UiPath connections in each target environment rather than relying on exported connection identifiers.
- Review solution exports for mailbox addresses, tenant IDs, folder IDs, connection IDs, and other environment-specific metadata before publishing.

## If a credential is exposed

1. Revoke or rotate it at the issuing provider immediately.
2. Review recent access and activity for unexpected use.
3. Remove the secret from the current repository state.
4. If it was committed previously, remember that deleting it from the latest commit does not erase Git history. Follow GitHub's sensitive-data removal guidance where history rewriting is required.
5. Re-deploy/re-authenticate the UiPath connection using the rotated credential.

## Safe demonstrations

Use a dedicated test mailbox, synthetic invoices, test PO records, and controlled recipients. Do not use automated recommendations as the sole authorization for payment release.
