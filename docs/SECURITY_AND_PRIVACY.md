# Security and Privacy

**Status:** Current preview is described as non-data-collecting; verify this against the complete deployed implementation before launch.

## Current boundaries

- The inspected home page directs admissions enquiries to the existing official CIA website.
- The preview note states that the Worker path does not collect application data.
- No student authentication, admissions database or payment workflow is claimed.

## Requirements for future data collection

Before adding forms, accounts or student records:
- Obtain CIA approval for the purpose and data fields.
- Publish an approved privacy notice at the point of collection.
- Collect only necessary information and validate it server-side.
- Define authorized staff roles and least-privilege access.
- Protect data in transit and at rest.
- Define retention, correction, export and deletion processes.
- Prevent personal data from entering analytics, logs or public assets.
- Establish incident response and vendor responsibilities.

## Secrets and deployment

- Never commit API keys, passwords, tokens or production credentials.
- Keep Worker and hosting secrets in the relevant platform's secret store.
- Document variable names and purpose, never secret values.
- Review external links, security headers and deployment permissions before release.

## Responsible disclosure

Until a dedicated security contact is approved, report suspected vulnerabilities privately to the repository maintainer through the repository's GitHub security reporting channel. Do not publish exploit details or student information in public issues.
