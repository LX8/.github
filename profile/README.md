# Lx8 Labs

**Bringing science close to people — free interactive 3D playgrounds, honest open-source checkers, and private local-first software that stays on your own computer.**  
Brazil (Founder in Berlin) · [Start Here Guide](https://lx8labs.com/guide/) · [lx8labs.com](https://lx8labs.com) · [Investors & Partners](https://lx8labs.com/investors/) · [LinkedIn (Lx8 Labs)](https://www.linkedin.com/company/lx8labs) · [Founder LinkedIn](https://www.linkedin.com/in/lx8-alexei) · [YouTube](https://www.youtube.com/@lx8labs) · [ORCID 0009-0009-0139-3700](https://orcid.org/0009-0009-0139-3700)

> **Zero-Weapons & Life-Protection Covenant:** Lx8 Labs builds strictly for peaceful science, human well-being, environmental stewardship, and lawful public benefit. None of our proprietary software, commercial licenses, or services may ever be used for weapons (conventional, autonomous, cyber, or CBRN), violence, crime, mass surveillance, or harm to people, life, or the environment.

---

## Start Here (In 30 Seconds)

| Who you are | Best place to click first |
| :--- | :--- |
| **Curious student, teacher, or kid** | Explore **[lx8labs.com/guide/](https://lx8labs.com/guide/)** (simple glossary), read **[Our Story & Legends](https://lx8labs.com/story/)**, play with **39 3D algorithms** at **[lx8labs.com/algorithms/](https://lx8labs.com/algorithms/)**, or explore how gravity bends light at **[lx8labs.com/theory/](https://lx8labs.com/theory/)** — 100% free, zero signup, EN / PT-BR / DE. |
| **Developer or engineer** | Install our free zero-dependency open-source tools below via Homebrew, or read about our local-first beta apps ([aimem](https://lx8labs.com/aimem/), [Curupira](https://lx8labs.com/curupira/), [Tupã Artesão / Tatapy](https://lx8labs.com/tupaide/), [Uirapuru](https://lx8labs.com/events/)). |
| **Researcher or partner** | Browse our permanent Zenodo papers and honest `[PROVEN]` vs `[OPEN PROBLEM]` audits at **[lx8labs.com/research/](https://lx8labs.com/research/)** and **[lx8labs.com/investors/](https://lx8labs.com/investors/)**. |

---

## Our Story & the Legends Behind Our Names

Lx8 Labs is based in **Brazil** and grows out of founder **Alexei Ferreira**'s path from Linux and DevOps systems in São Paulo (**2013**, with the `LX8` GitHub organization dating to **April 2014**) to platform engineering for fintechs, moving to **Berlin in 2020** (where he currently resides), pivoting to inspectable local-first AI (**2023–2025**), and launching the open verification tools and physics corpus in **2026**. Read the complete timeline and founder story at **[lx8labs.com/story/](https://lx8labs.com/story/)** and **[lx8labs.com/about/](https://lx8labs.com/about/)**.

Rather than naming software after generic acronyms, our family honors **authenticated Brazilian, Amazonian, and Tupi-Guaraní legends** — always paired with plain-language descriptions, primary ethnographic citations, and open cultural stewardship:

- **Tupã** (*Mbyá-Guaraní cosmology — León Cadogan, Ayvu Rapyta, 1959*): Pre-contact regent of the wide seas, rain, storm-lightning, and cooling temperance of the heart.
- **Curupira** (*Padre José de Anchieta, 1560; Luís da Câmara Cascudo*): Brazil's oldest recorded forest guardian, whose backward-facing feet leave misleading tracks to confound harm — inspiring our proactive user-space security guard.
- **Tatapy (`Tupã Artesão`)** (*Mbyá-Guaraní tata "fire" + py "hearth/base"*): The ancestral hearth and live forge where code, physics simulations, and engineering artifacts are built locally.
- **Uirapuru (`LX8 Events`)** (*Amazonian folklore — Câmara Cascudo; Cyphorhinus arada*): The enchanted musician-wren whose flute-like song makes the entire forest fall silent to listen — guiding our live-events and cultural operations platform.
- **aimem**: Intentionally neutral lowercase ASCII for the open, local-first AI memory protocol (`aimem-open-spec`) shared across 15+ AI tools.

---

## Open-Source Repositories (`GPL-3.0-or-later`)

| Repository | What it does (in plain words) | Release & Proof |
| :--- | :--- | :--- |
| [**tupa-epistemic-verifier**](https://github.com/LX8/tupa-epistemic-verifier) | A free offline science fact-checker (`tev`), anti-"leanslop" Lean 4 CI verifier (`audit-lean-project` + `Challenge.lean` lock + reusable GitHub Action `action.yml`), AlphaFold-Next (`AF3 v3.0.5` / `AFDB v6` / `AF-Kinome` / `ipSAE2`) & `tev explain` 3D biology auditor, and zero-Mathlib Lean `4.34.1` theorem suite (`200/200` kernel-checked theorems across `8` modules, `0` `sorry`, `0` custom axioms, full [Research Attributions](https://github.com/LX8/tupa-epistemic-verifier/blob/main/lean/RESEARCH_ATTRIBUTIONS.md) & [Open-Questions Catalog](https://github.com/LX8/tupa-epistemic-verifier/blob/main/lean/OPEN_QUESTIONS_AND_SOLUTIONS_CATALOG.md)) in zero-dependency Rust & WebAssembly — catching **`214/214`** planted mutants (`63/63` release tests, `10/10` engines, `26/26` WASM exports). | `v0.20.0` · `GPL-3.0` · [DOI](https://doi.org/10.5281/zenodo.24476043) · CI Green |
| [**aimem-open-spec**](https://github.com/LX8/aimem-open-spec) | The open specification for private, local-first AI memory (`aimem.envelope.v1`). Defines how AI helpers share one encrypted notebook on your own disk, require falsifiable evidence before trusting a claim, and block secret leaks before write. | `v0.1.0` · `GPL-3.0` · [DOI](https://doi.org/10.5281/zenodo.24476260) · CI Green |

<details>
<summary><strong>Under the hood — Full technical capabilities of <code>tupa-epistemic-verifier v0.20.0</code> (200 Lean 4.34.1 Theorems · 214/214 Mutants · AlphaFold-Next &amp; Anti-Leanslop CI Action)</strong></summary>

- **Formal proofs, Anti-"Leanslop" Lean 4 CI & truth maintenance:** Whole-project recursive Lean 4 anti-"leanslop" scanner & `Challenge.lean` cryptographic signature lock (`audit-lean-project --challenge`, reusable GitHub Action `LX8/tupa-epistemic-verifier@v0.20.0`, empirically tested live on `lsernau/grh-lean`'s entry boundary in `14.88 ms`), standalone zero-Mathlib Lean `4.34.1` package (`200/200` kernel-checked theorems across `8` modules including `AlphaFoldCofoldingInvariants.lean`, `0` `sorry`, `0` custom axioms; `0/6` open Clay Millennium solved & `0/155` open questions closed), Lean 4 & Clay Millennium statement-fidelity auditing (`audit-lean`, `audit-lean-statement`, `audit-cmi-statement`), IP-safe [`upstream-contributions/`](https://github.com/LX8/tupa-epistemic-verifier/tree/main/upstream-contributions) packs for `leanprover/lean4`, `physlib`, `mathlib4` & multi-ITP peers, `LogSumExp` proper scoring, Tsallis-$q$ bounded scores, Vovk/CTW compression, and Doyle non-monotonic JTMS.
- **AlphaFold-Next (`AF3 v3.0.5`, `AFDB v6`, `AF-Kinome`, Dunbrack `ipSAE2`) & 3D biomolecular auditing (6-disease DNDi/TB validated):** `tev explain` / `tev af3` co-folding & directional PAE `ipSAE2` interface auditing, commercial license firewalls (`AF3`/`AF-Kinome` vs MIT `Boltz-2.1` / Apache-2.0 `OpenFold3`), 3D ANM/pfANM collectivity, Hinsen hinges & apo↔holo transition overlap (`audit-anm`), allosteric RIN small-world/GNM DCCM/Brandes hubs & Sethi pathways (`audit-allostery`), OPM/PPM membrane bilayer positioning (`audit-membrane`), folding stability ($\Delta\Delta G_{\text{fold}}$) & alanine scanning (`audit-stability`), protein electrostatics/pI/3D macrodipole/SAP developability (`audit-electrostatics`), reference-free PPI biophysics (`audit-ppi`), blind 3D LIGSITE/SiteMap pockets (`audit-pocket`), GNM elastic-network dynamics (`audit-dynamics`), Plaxco `RCO`/Halle–Lin `WCN`/`pLDDT` quality (`audit-quality`), Kabsch–Sander DSSP/SASA/BUNS (`audit-hbond`), PLIF/pocket BSA/$\pi$-stack/halogen/covalent warheads (`audit-interactions`), Engh & Huber + MolProbity `Cβ`/`χ1`/disulfides/CheckMyMetal BVS + `altLoc` co-conformer pairing (`audit-chemistry`), legacy PDB v3.3 IRLS ensembles (`audit-ensemble`), parallel W3C RO-Crate `SHA-256` shards (`audit-shard`).
- **Verification metrics:** `63/63` release tests, `10/10` verification engines · `214/214` adversarial mutants killed ($S_{\mathrm{Mayo}} = 1.0000$), `10/10` upstream Lean trust-boundary fixtures caught, `26/26` live WASM C-ABI exports, FSFE **REUSE 3.3** compliant, zero external crates, `0` `unsafe`.

</details>

### Quick Install via Homebrew

```bash
brew tap LX8/tap && brew install tupa-epistemic-verifier aimem-open-spec
```

---

## Independent Research, Interactive Book & Private Local Apps

- **[How We Know: A Connected History of Physics, Mathematics and Information](https://howweknow.lx8labs.com/)** — public interactive book, 5 browser labs, and 20-episode [@lx8labs](https://www.youtube.com/@lx8labs) video series.
- **Reproducible Scientific Verification Corpus:** [doi:10.5281/zenodo.20359705](https://doi.org/10.5281/zenodo.20359705) — deterministic numerical verification, calibration, and anti-hallucination test suites.
- **Millennium Problems Severe-Testing Audit (v1.2.0, Nov 2026):** [doi:10.5281/zenodo.24465984](https://doi.org/10.5281/zenodo.24465984) — zero-dependency Rust audit (`1/7` solved / `6/7` open lock, `S_Mayo = 1.0000`).
- **83-Element WEP / Damour–Donoghue Null-Test Audit (v1.0.0, Nov 2026):** [doi:10.5281/zenodo.24473531](https://doi.org/10.5281/zenodo.24473531) — primary-source Weak Equivalence Principle coverage audit (`CONSISTENT-NOT-CONFIRMING`).
- **Private Local-First Apps & Ecosystem (Proprietary — Zero Weapons / Zero Harm):** [aimem](https://lx8labs.com/aimem/) (one encrypted local notebook shared by 15+ AI tools via MCP), [Curupira](https://lx8labs.com/curupira/) (proactive macOS/Android security shield that watches over devices without spying), [Tupã Artesão / Tatapy](https://lx8labs.com/tupaide/) (sub-second native macOS Rust/Slint/Metal IDE & physics forge), **Uirapuru** (live events & verified newsroom desk), **MatterMem** (local physical-asset inventory), **Tupã Flora-Box M3** (closed-loop modular indoor farm, `94%` water savings), **Tupã Eco-House** (offline 48V DC HEMS physics verifier), and **Tupã Folha M1** (zero-DRM E Ink tablet design).

🌐 [lx8labs.com](https://lx8labs.com) · 🧭 [Start Here Guide](https://lx8labs.com/guide/) · 💼 [linkedin.com/company/lx8labs](https://www.linkedin.com/company/lx8labs) · ▶️ [youtube.com/@lx8labs](https://www.youtube.com/@lx8labs) · ✉️ `hi@lx8labs.com` · Brazil (Founder in Berlin)
