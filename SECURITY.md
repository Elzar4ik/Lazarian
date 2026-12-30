# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| 3.0.x | Yes |
| < 3.0.0 | No |

This policy describes the private application, not a downloadable product. Security is a design goal, not an assurance that all risks are eliminated.

## Security architecture and threat model

Lazarian is designed for a single-owner Windows workstation and authorized agents.

1. **Independent authority.** LazarianGuard runs as a Session 0 Windows service. Runtime state and configuration are ACL-restricted; managed operators do not determine their own authorization.
2. **Fail-closed STOP.** Managed MCP requests must pass authorization checks. STOP blocks managed actions (also observation) and terminates managed Desktop Commander sessions. Restart defaults to STOP; automatic operator availability is opt-in.
3. **Owner priority.** Physical input pauses operator actions (OWNER_PAUSED). An owner-controlled auto-resume timer is disabled by default; persistent STOP is not automatically cleared.
4. **Trusted administration.** Sensitive settings, enrollment and tunnel management require a verified trusted desktop client and STOP. Enrollment windows close on departure from STOP. The implementation uses restricted IPC and verified process identity; deployment-specific details are withheld.
5. **Owner mobile control.** WebAuthn passkeys require user verification for sensitive remote commands. Emergency STOP is intentionally accessible to the authorized owner.
6. **Least privilege.** Standard privileges are the default. Separate observation and control channels limit what managed operators may do.

## Known Limitations

1. **Managed scope only.** STOP governs the Lazarian-managed operator channels and managed execution sessions. It is not a general sandbox for arbitrary local processes, external remote-control applications or the entire operating system. Secure the workstation and do not run untrusted software.
2. **Elevated mode.** Full (Admin) weakens Windows ACL isolation. Standard mode is recommended, and elevated operation should be explicitly authorized for a specific task.
3. **Operator identity in AUTO.** In v3.0.0, REPORT_OPERATOR and RENEW_AUTO_LEASE verify the calling process identity using Named Pipe PID/cmdline information. Identity mismatch is rejected as OPERATOR_IDENTITY_MISMATCH. Neither command can override STOP or OWNER_PAUSED. Trusted local components and OS security still matter.
4. **Origin stability.** Ephemeral HTTPS origins are intended for testing. WebAuthn credentials depend on their registered relying party/origin; daily operation requires an appropriately secured stable origin.
5. **Verification scope.** Historical QA and private release checks do not constitute an independent security audit or a guarantee against all vulnerabilities.

## Reporting a vulnerability

Do not publish exploit details in an issue. If private vulnerability reporting is enabled, report via the repository's Security tab; otherwise request a private reporting channel from the maintainer. Include the affected version, component, impact and expected versus observed behavior without credentials or personal data.

[Project overview](README.md) · [Release record](docs/GITHUB_RELEASE_v3.0.0.md)
