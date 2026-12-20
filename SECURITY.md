# Security

Keep vulnerabilities, personal information and credentials out of public issues, PRs and logs. If private vulnerability reporting is available in the repository Security tab, use it. Otherwise ask the maintainer for a private channel without disclosing details. No dedicated reporting address has been confirmed.

Privately include affected revisions, impact and minimal reproduction steps using synthetic data. If a credential leaks, alert its owner promptly for revocation and rotation.

Use service-owned credentials and least privilege. Never commit secrets. Validate inputs and tool arguments, enforce authorization outside the model and require human approval for sensitive operations.
