# Security Policy

GateDock is a security-sensitive project (SSO, IAM, and an API gateway). Please report vulnerabilities privately. Do not open a public GitHub issue, discussion, or pull request for a security bug.

## Supported versions

GateDock is pre-1.0. Security fixes are provided for:

- the latest release
- `main`

## Reporting a vulnerability

1. Open the **Security** tab of the affected GateDock repository.
2. Choose **Report a vulnerability** (GitHub private vulnerability reporting).
3. Include the affected component, version or commit, impact, and steps to reproduce. Redact secrets, tokens, cookies, and personal data.

If private reporting is unavailable, email **kevin@ferrero.bz**.

We will:

- acknowledge the report within **3 business days**
- triage it within **7 days**
- coordinate disclosure **after a fix** is available

Please give us a chance to investigate and ship a fix before any public disclosure.

## Scope

In scope:

- Gateway
- authentication
- IAM
- audit
- Web Console
- Core Docked Apps

Out of scope:

- third-party Docked Apps
- deployments not run by the GateDock project
