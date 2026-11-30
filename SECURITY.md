# Security Policy — LX8 Labs

LX8 Labs takes security, privacy, and deterministic verification seriously across all public and private repositories in the `LX8` organization.

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues, pull requests, or discussions.

Instead, report vulnerabilities confidentially via:

- **Email:** `hi@lx8labs.com` (preferred languages: `en`, `de`, `pt`)
- **RFC 9116 Policy:** [https://lx8labs.com/.well-known/security.txt](https://lx8labs.com/.well-known/security.txt)
- **GitHub Private Vulnerability Reporting:** use the repository's *Security → Advisories → Report a vulnerability* workflow when enabled.

### What to Include

- Repository name, commit SHA or release tag, and affected file(s)
- Minimal reproduction steps or proof-of-concept test case
- Expected vs. observed security boundary behavior (e.g., secret leakage, sandbox bypass, verification-gate bypass, memory-safety issue)
- Any suggested remediation or mitigation

## Response Expectations

- **Initial acknowledgment:** within 5 business days
- **Triage & verification:** reproducible security findings are verified with a planted-defect regression test before closure
- **Coordinated disclosure:** we follow responsible, coordinated disclosure aligned with RFC 9116 and EU Cyber Resilience Act (CRA) principles

## Scope & Zero-PII Guarantee

- Public repositories under `LX8` (`tupa-epistemic-verifier`, `aimem-open-spec`, `pharos`) are local-first, zero-telemetry projects.
- Never include real personal data, private keys, API tokens, or customer records in bug reports or reproduction fixtures.
