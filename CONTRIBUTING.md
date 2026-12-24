# Contributing to Lx8 Labs Open-Source Projects

Thank you for contributing to **Lx8 Labs** public open-science and local-first verification repositories (`tupa-epistemic-verifier`, `aimem-open-spec`, and `homebrew-tap`).

## Core Engineering Invariants

1. **Zero external runtime dependencies:** Keep core Rust verification engines and protocol validators pure standard-library Rust (`cargo test --release` with `RUSTFLAGS="-D warnings"`, zero `unsafe`).
2. **Fail-closed negative controls (Popperian severe testing):** Every verification rule, DLP guard, or scientific invariant must ship with a planted-defect test proving rejection (`S_Mayo = 1.0000`).
3. **Zero telemetry & privacy by design:** No cloud callbacks, analytics, personal email addresses, or unredacted PII in code, fixtures, or documentation. Use `hi@lx8labs.com` for public contact metadata.
4. **Canonical naming & honesty locks:** Use **Lx8 Labs** (never uppercase `"LX8 Labs"`). Never claim solved open Clay Millennium Problems (`0/6`) or closed open questions (`0/155`), and report negative or withdrawn results transparently.
5. **Licensing & FSFE REUSE 3.3:** Public verification engines are licensed under `GPL-3.0-or-later`, documentation under `CC-BY-SA-4.0`, and metadata manifests under `CC0-1.0`. Sign off commits with Developer Certificate of Origin (`git commit -s`).

## Useful Links

- **Live Epistemic Verifier Playground (zero-upload):** [https://lx8labs.com/verifier/](https://lx8labs.com/verifier/)
- **Open-Science Discoveries Catalogue (`DISC-01..12`):** [https://lx8labs.com/discoveries/](https://lx8labs.com/discoveries/)
- **Open Research & 11 Zenodo DOIs:** [https://lx8labs.com/research/](https://lx8labs.com/research/)
- **AI Model Governance & EU AI Act Posture:** [https://lx8labs.com/models/](https://lx8labs.com/models/)
- **Security Disclosure:** [SECURITY.md](./SECURITY.md) · `hi@lx8labs.com`
