# Lx8 Labs

**Bringing science close to people — open-access interactive 3D playgrounds, zero-dependency open-source verification engines, and private local-first software that stays on your own computer.**  
Brazil (Founder in Berlin) · [Start Here Guide](https://lx8labs.com/guide/) · [Epistemic Verifier](https://lx8labs.com/verifier/) · [Discoveries](https://lx8labs.com/discoveries/) · [AI Model Governance](https://lx8labs.com/models/) · [lx8labs.com](https://lx8labs.com) · [Investors & Partners](https://lx8labs.com/investors/) · [LinkedIn (Lx8 Labs)](https://www.linkedin.com/company/lx8labs) · [Founder LinkedIn](https://de.linkedin.com/in/lx8-alexei) · [YouTube](https://www.youtube.com/@lx8labs) · [ORCID 0009-0009-0139-3700](https://orcid.org/0009-0009-0139-3700)

> **Peace, Love, Cooperation, Life & Environmental Covenant:** Lx8 Labs builds strictly for peace, love, human dignity, open cooperation, and the protection of the environment and all living beings. None of our proprietary software, commercial licenses, or services may ever be used by any country, agency, or company to track or harm people, for any criminal offense of any kind, for weapons or warfare, or for ecological destruction. See [ETHICS.md](../ETHICS.md) and [SECURITY.md](../SECURITY.md).

---

## Start Here (In 30 Seconds)

| Who you are | Best place to click first |
| :--- | :--- |
| **Curious student, teacher, or learner** | Explore **[lx8labs.com/guide/](https://lx8labs.com/guide/)** (simple glossary), read **[Our Story & Legends](https://lx8labs.com/story/)**, play with **39 3D algorithms** at **[lx8labs.com/algorithms/](https://lx8labs.com/algorithms/)**, or explore how gravity bends light at **[lx8labs.com/theory/](https://lx8labs.com/theory/)** — open-access in your browser, zero signup, 9 languages (EN / PT-BR / DE / 中文 / ES / FR / Guaraní / हिन्दी / العربية) — plus our open-access interactive book **[howweknow.lx8labs.com](https://howweknow.lx8labs.com)**. |
| **Developer or engineer** | Try 20 zero-upload offline checks in browser RAM at **[lx8labs.com/verifier/](https://lx8labs.com/verifier/)**, install our `AGPL-3.0-or-later` / `GPL-3.0-or-later` zero-dependency Rust tools below via Homebrew (`LX8/tap`), or explore our local-first beta apps ([aimem](https://lx8labs.com/aimem/), [Curupira](https://lx8labs.com/curupira/), [Tatapy](https://lx8labs.com/tupaide/), [Uirapuru](https://lx8labs.com/events/)). |
| **Researcher, compliance lead, or partner** | Browse 11 permanent Zenodo DOIs & `[PROVEN]` vs `[OPEN PROBLEM]` audits at **[lx8labs.com/research/](https://lx8labs.com/research/)** and **[lx8labs.com/discoveries/](https://lx8labs.com/discoveries/)**, inspect our EU AI Act / OWASP CycloneDX 1.7 posture at **[lx8labs.com/models/](https://lx8labs.com/models/)**, or review **[lx8labs.com/investors/](https://lx8labs.com/investors/)**. |

---

## Our Story & the Legends Behind Our Names

Lx8 Labs is based in **Brazil** and grows out of founder **Alexei Ferreira**'s path from Linux and DevOps systems in São Paulo (with the `LX8` GitHub organization dating to **April 2014**) to platform engineering for fintechs, moving to **Berlin in 2020** (where he currently resides), pivoting to inspectable local-first AI (**2023–2025**), and launching open verification tools and audited physics preprints in **2026**. Read the complete timeline and founder story at **[lx8labs.com/story/](https://lx8labs.com/story/)** and **[lx8labs.com/about/](https://lx8labs.com/about/)**.

Rather than naming software after generic acronyms, our family honors **authenticated Brazilian, Amazonian, and Tupi-Guaraní legends** — always paired with plain-language descriptions, primary ethnographic citations, and open cultural stewardship:

- **Tupã** (*Mbyá-Guaraní cosmology — León Cadogan, Ayvu Rapyta, 1959*): Pre-contact regent of the wide seas, rain, storm-lightning, and cooling temperance of the heart.
- **Curupira** (*Padre José de Anchieta, 1560; Luís da Câmara Cascudo*): Brazil's oldest recorded forest guardian, whose backward-facing feet leave misleading tracks to confound harm — inspiring our proactive user-space security guard.
- **Tatapy (`Tupã Artesão`)** (*Mbyá-Guaraní tata "fire" + py "hearth/base"*): The ancestral hearth and live forge where code, physics simulations, and engineering artifacts are built locally.
- **Uirapuru** (*Amazonian folklore — Câmara Cascudo; Cyphorhinus arada*): The enchanted musician-wren whose flute-like song makes the entire forest fall silent to listen — guiding our live-events operations platform.
- **aimem**: Intentionally neutral lowercase ASCII for the open, local-first AI memory protocol (`aimem-open-spec`) shared across 15+ AI tools via MCP.

---

## Open-Source Repositories (`AGPL-3.0-or-later` & `GPL-3.0-or-later`)

| Repository | What it does (in plain words) | Release & Proof |
| :--- | :--- | :--- |
| [**zero-trap**](https://github.com/LX8/zero-trap) | Offline zero-dependency Rust CLI (`426 KiB`, `#![forbid(unsafe_code)]`) + **zero-dep `64.2 KiB` browser WASM scanner & sanitizer** + 3 drop-in `SKILL.md` packs + GitHub SARIF Action. Audits `40` local AI agent & MCP config paths (`zero-trap audit-agents`, incl. Obscura & Hermes), decodes & disarms invisible Unicode Tag / Emoji Sneaky Bits / ANSI traps (`zero-trap sanitize`), and blocks MCPTox, ClickFix, reverse shells, GitHub Actions injections & live API secrets (`25` rules, `34/34` Mayo attacks + `11/11` clean controls). | `v0.4.4` · `AGPL-3.0-or-later` · [Live WASM Playground](https://lx8.github.io/zero-trap/) · `brew install LX8/tap/zero-trap` |
| [**tupa-epistemic-verifier**](https://github.com/LX8/tupa-epistemic-verifier) | Offline zero-dependency Rust & WebAssembly Science Referee (`tev`). Catches hidden AI proof shortcuts in Lean 4 repos (~15 ms), audits 3D protein models (AlphaFold 3 / AFDB v6), and checks real-world safety bounds across clean water, medicine, climate, clean energy, bridges, AI fairness, and post-quantum encryption. Self-tested with **533/533** planted error traps across **30/30** engines plus **300** standalone Lean 4 proofs ([Plain-English Proofs](https://github.com/LX8/tupa-epistemic-verifier/blob/main/lean/HUMAN_READABLE_PROOFS.md)). | `v0.21.1` · `AGPL-3.0-or-later` · [DOI](https://doi.org/10.5281/zenodo.24476043) · [Live Playground](https://lx8labs.com/verifier/) |
| [**aimem-open-spec**](https://github.com/LX8/aimem-open-spec) | The open specification for private, local-first AI memory (`aimem.envelope.v1`). Defines how AI helpers share one encrypted notebook on your own disk via Model Context Protocol (MCP), require Popperian falsifiers before trusting high-confidence claims, adaptively quantize `FP32/Q8/Q4` (`95.45%` token reduction), export W3C `RO-Crate 1.1` `SHA-256` bundles, and block secret leaks before write. | `v0.1.0` · `GPL-3.0-or-later` · [DOI](https://doi.org/10.5281/zenodo.24476260) · [Architecture](https://lx8labs.com/aimem/) |

<details>
<summary><strong>Under the hood — 30-engine verification summary (<code>tupa-epistemic-verifier v0.21.1</code>)</strong></summary>

- **Lean 4 Anti-Shortcut CI & Standalone Proofs:** Recursively scans Lean 4 repositories in ~15 ms for hidden proof shortcuts (`sorry`, custom axioms, compiler bypasses), locks `Challenge.lean` theorem signatures (available as a [GitHub Marketplace Action](https://github.com/marketplace/actions/tupa-epistemic-verifier)), and ships **300** standalone zero-Mathlib Lean 4.34.1 theorems (`0 sorry`, `0` custom axioms; strict locks: `0/6` open Clay Millennium solved, `0/155` open questions closed).
- **Medicine & 3D Biology (AlphaFold Next):** Audits AlphaFold 3 (`v3.0.5`), AFDB `v6`, AlphaFold Kinome, and Dunbrack `ipSAE2` interfaces, generates plain-English 3D protein and drug-pocket dossiers (`tev explain`), and checks chemistry, clashes, pockets, stability, membranes, allostery, and 3D motion offline.
- **Public Safety, Climate, Energy, AI & Civic Tools:** Checks WHO drinking-water and heat limits, earthquake/flood/dam resilience, maternal and pediatric triage, wind/solar microgrids and civilian nuclear safety, clinical-trial statistics (`GRIM`/Bayes/CONSORT), AI fairness and differential privacy, orbital mechanics, quantum error bounds, post-quantum `ML-KEM`, participatory civic budgets, and a 6-language offline classroom PWA.
- **Verification & Provenance:** `87/87` release tests, `30/30` engines catching `533/533` synthetic fault-injection traps ($S_{\mathrm{Mayo}} = 1.0000$), `82/82` WebAssembly C-ABI exports (`408.3 KiB` gzipped), W3C RO-Crate 1.1 `SHA-256` receipts, FSFE **REUSE 3.3** compliant, `0` external crates, `0` `unsafe`.

</details>

### Quick Install via Homebrew

```bash
brew tap LX8/tap && brew install zero-trap tupa-epistemic-verifier aimem-open-spec
```

---

## Independent Open Research & Private Local-First Apps

- **[Epistemic Verifier Playground (`lx8labs.com/verifier/`)](https://lx8labs.com/verifier/):** 20 zero-upload exact-BigInt client-side domain safety verifiers + `30/30` SSOT engine registry running strictly in browser RAM with downloadable W3C RO-Crate 1.1 `SHA-256` receipts.
- **[Priority Scientific Discoveries Catalogue (`lx8labs.com/discoveries/`)](https://lx8labs.com/discoveries/):** Pre-peer-review priority discoveries archived with permanent Zenodo DOIs ([10.5281/zenodo.24895391](https://doi.org/10.5281/zenodo.24895391) & [10.5281/zenodo.24895522](https://doi.org/10.5281/zenodo.24895522)), Bitcoin Mainnet OpenTimestamps receipts, and full disclosure of negative and withdrawn results.
- **[AI Model Governance & Compliance (`lx8labs.com/models/`)](https://lx8labs.com/models/):** Fail-closed SPDX licensing, SHA-pinned supply-chain locks, `0 KB` cloud inference egress, and NDA-gated OWASP CycloneDX 1.7 ML-BOM/CBOM packages mapped to EU AI Act Art. 11 / Annex IV.
- **Reproducible Scientific Verification Corpus:** [doi:10.5281/zenodo.20359705](https://doi.org/10.5281/zenodo.20359705) · **Millennium Severe-Testing Audit (v1.2.0):** [doi:10.5281/zenodo.24465984](https://doi.org/10.5281/zenodo.24465984) (`1/7` solved / `6/7` open lock) · **83-Element WEP Audit (v1.0.0):** [doi:10.5281/zenodo.24473531](https://doi.org/10.5281/zenodo.24473531) (`CONSISTENT-NOT-CONFIRMING`).
- **Private Local-First Commercial Apps (Proprietary — Zero Weapons / Zero Harm; controlled evaluation or commercial licensing only):** [aimem](https://lx8labs.com/aimem/) (sovereign encrypted local Rust AI memory + 20-tool MCP server shared across 15+ AI tools), [Curupira](https://lx8labs.com/curupira/) (proactive macOS/Android user-space security guardian), [Tatapy](https://lx8labs.com/tupaide/) (formerly Tupã Artesão — native macOS Rust IDE with statutory PII DLP), and [Uirapuru](https://lx8labs.com/events/) (local-first live-events operations and multi-currency settlement).

🌐 [lx8labs.com](https://lx8labs.com) · 📖 [How We Know Book](https://howweknow.lx8labs.com) · 🏔️ [Codeberg Mirror](https://codeberg.org/lx8labs) · 🧭 [Start Here Guide](https://lx8labs.com/guide/) · 🛡️ [Verifier](https://lx8labs.com/verifier/) · 🔬 [Research](https://lx8labs.com/research/) · 📋 [Model Governance](https://lx8labs.com/models/) · 💼 [linkedin.com/company/lx8labs](https://www.linkedin.com/company/lx8labs) · ▶️ [youtube.com/@lx8labs](https://www.youtube.com/@lx8labs) · ✉️ `hi@lx8labs.com` · Brazil (Founder in Berlin)
