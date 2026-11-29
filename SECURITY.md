# Security and privacy

RSA Watch locates RSA dependencies; it does not test exploitability or provide a security certification. Its only intended assessment mutation is creating one local report. Its instructions prohibit Daybreak, other security tools/agents, credential or private-key collection, active probing, project execution, cloud writes, remediation, and publication.

The host agent enforces permissions, if any. This repository cannot ensure secret exclusion, prevent prompt injection, control model routing/retention, or disable host telemetry. Use a sanitized authorized checkout and review tool activity. Never publish a readiness report without checking it for private information.

## Reporting an issue

For a non-sensitive instruction or classification bug, open an issue with a minimal **synthetic** reproduction, expected behavior, actual behavior, and host/version. Do not include real secrets, private reports, customer identifiers, or malicious links to live systems.

For sensitive issues, use GitHub's private vulnerability reporting feature **if it has been enabled** on `chrisfusillo/rsa-watch`. If unavailable, ask the maintainer for a private contact channel without including sensitive details. There is no promised response deadline or bug-bounty program.

v0.1.0 is the initial instruction-only version. Review fixes on the maintained branch before adopting them. If a scan crosses its boundary, stop it, retain a redacted local record, and review the host's processing/retention settings; report redaction does not undo data already read by the model.
