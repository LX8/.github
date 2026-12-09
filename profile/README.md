# Lx8 Labs

**Bringing science close to people — free interactive 3D playgrounds, honest open-source checkers, and private local-first software that stays on your own computer.**  
Berlin, Germany · [Start Here Guide](https://lx8labs.com/guide/) · [lx8labs.com](https://lx8labs.com) · [Investors & Partners](https://lx8labs.com/investors/) · [LinkedIn (Lx8 Labs)](https://www.linkedin.com/company/lx8labs) · [Founder LinkedIn](https://www.linkedin.com/in/lx8-alexei) · [YouTube](https://www.youtube.com/@lx8labs) · [ORCID 0009-0009-0139-3700](https://orcid.org/0009-0009-0139-3700)

---

## Start Here (In 30 Seconds)

| Who you are | Best place to click first |
| :--- | :--- |
| **Curious student, teacher, or kid** | Explore **[lx8labs.com/guide/](https://lx8labs.com/guide/)** (simple glossary), read **[Our Story & Legends](https://lx8labs.com/story/)**, play with **39 3D algorithms** at **[lx8labs.com/algorithms/](https://lx8labs.com/algorithms/)**, or explore how gravity bends light at **[lx8labs.com/theory/](https://lx8labs.com/theory/)** — 100% free, zero signup, EN / PT-BR / DE. |
| **Developer or engineer** | Install our free zero-dependency open-source tools below via Homebrew, or read about our local-first beta apps ([aimem](https://lx8labs.com/aimem/), [Curupira](https://lx8labs.com/curupira/), [Tupã Artesão / Tatapy](https://lx8labs.com/tupaide/), [Uirapuru](https://lx8labs.com/events/)). |
| **Researcher or partner** | Browse our permanent Zenodo papers and honest `[PROVEN]` vs `[OPEN PROBLEM]` audits at **[lx8labs.com/research/](https://lx8labs.com/research/)** and **[lx8labs.com/investors/](https://lx8labs.com/investors/)**. |

---

## Our Story & the Legends Behind Our Names

Lx8 Labs grows out of founder **Alexei Ferreira**'s path from Linux and DevOps systems in São Paulo (**2013**, with the `LX8` GitHub organization dating to **April 2014**) to platform engineering for fintechs, moving to **Berlin in 2020**, pivoting to inspectable local-first AI (**2023–2025**), and launching the Berlin studio and open physics corpus in **2026** *(no corporate founding year is claimed ahead of registration)*. Read the complete timeline and founder story at **[lx8labs.com/story/](https://lx8labs.com/story/)** and **[lx8labs.com/about/](https://lx8labs.com/about/)**.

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
| [**tupa-epistemic-verifier**](https://github.com/LX8/tupa-epistemic-verifier) | A free offline science fact-checker & zero-Mathlib Lean `4.34.1` theorem suite (`192/192` kernel-checked theorems across `7` modules, `0` `sorry`, `0` custom axioms, full [Research Attributions](https://github.com/LX8/tupa-epistemic-verifier/blob/main/lean/RESEARCH_ATTRIBUTIONS.md) & [Open-Questions Catalog](https://github.com/LX8/tupa-epistemic-verifier/blob/main/lean/OPEN_QUESTIONS_AND_SOLUTIONS_CATALOG.md)) in zero-dependency Rust & WebAssembly — catching **`172/172`** planted mutants (`56/56` release tests, `22/22` WASM exports). | `v0.18.0` · `GPL-3.0` · [DOI](https://doi.org/10.5281/zenodo.24907898) · CI Green |
| [**aimem-open-spec**](https://github.com/LX8/aimem-open-spec) | The open specification for private, local-first AI memory (`aimem.envelope.v1`). Defines how AI helpers share one encrypted notebook on your own disk, require falsifiable evidence before trusting a claim, and block secret leaks before write. | `v0.1.0` · `GPL-3.0` · [DOI](https://doi.org/10.5281/zenodo.24476260) · CI Green |

<details>
<summary><strong>Under the hood — Full technical capabilities of <code>tupa-epistemic-verifier v0.18.0</code> (192 Lean 4.34.1 Theorems · Waves 1–78)</strong></summary>

- **Formal proofs, Lean 4 Lake suite & truth maintenance:** Standalone zero-Mathlib Lean `4.34.1` package (`192/192` kernel-checked theorems across `7` modules, `43` zero-axiom, `0` `sorry`, `0` custom axioms; `0/6` open Clay Millennium solved & `0/155` open questions closed), Lean 4 & Clay Millennium statement-fidelity auditing (`audit-lean`, `audit-lean-statement`, `audit-cmi-statement`), IP-safe [`upstream-contributions/`](https://github.com/LX8/tupa-epistemic-verifier/tree/main/upstream-contributions) packs for `leanprover/lean4`, `physlib`, `mathlib4` & multi-ITP peers, `LogSumExp` proper scoring, Tsallis-$q$ bounded scores, Vovk/CTW compression, and Doyle non-monotonic JTMS.
- **3D biomolecular & biophysical auditing (6-disease DNDi/TB validated):** 3D ANM/pfANM collectivity, Hinsen hinges & apo↔holo transition overlap (`audit-anm`), allosteric RIN small-world/GNM DCCM/Brandes hubs & Sethi pathways (`audit-allostery`), OPM/PPM membrane bilayer positioning (`audit-membrane`), folding stability ($\Delta\Delta G_{\text{fold}}$) & alanine scanning (`audit-stability`), protein electrostatics/pI/3D macrodipole/SAP developability (`audit-electrostatics`), reference-free PPI biophysics (`audit-ppi`), blind 3D LIGSITE/SiteMap pockets (`audit-pocket`), GNM elastic-network dynamics (`audit-dynamics`), Plaxco `RCO`/Halle–Lin `WCN`/`pLDDT` quality (`audit-quality`), Kabsch–Sander DSSP/SASA/BUNS (`audit-hbond`), PLIF/pocket BSA/$\pi$-stack/halogen/covalent warheads (`audit-interactions`), Engh & Huber + MolProbity `Cβ`/`χ1`/disulfides/CheckMyMetal BVS + `altLoc` co-conformer pairing (`audit-chemistry`), legacy PDB v3.3 IRLS ensembles (`audit-ensemble`), parallel W3C RO-Crate `SHA-256` shards (`audit-shard`).
- **Verification metrics:** `56/56` release tests, `8/8` verification engines · `172/172` adversarial mutants killed ($S_{\mathrm{Mayo}} = 1.0000$), `10/10` upstream Lean trust-boundary fixtures caught, `22/22` live WASM C-ABI exports, zero external crates.

</details>

### Quick Install via Homebrew

```bash
brew tap LX8/tap && brew install tupa-epistemic-verifier aimem-open-spec
```

---

## Independent Research, Interactive Book & Private Local Apps

- **[How We Know: A Connected History of Physics, Mathematics and Information](https://howweknow.lx8labs.com/)** — Free interactive book, 5 browser labs, and 20-episode [@lx8labs](https://www.youtube.com/@lx8labs) video series.
- **Reproducible Scientific Verification Corpus:** [doi:10.5281/zenodo.20359705](https://doi.org/10.5281/zenodo.20359705) — deterministic numerical verification, calibration, and anti-hallucination test suites.
- **Millennium Problems Severe-Testing Audit (v1.2.0, Nov 2026):** [doi:10.5281/zenodo.24465984](https://doi.org/10.5281/zenodo.24465984) — zero-dependency Rust audit (`1/7` solved / `6/7` open lock, `S_Mayo = 1.0000`).
- **83-Element WEP / Damour–Donoghue Null-Test Audit (v1.0.0, Nov 2026):** [doi:10.5281/zenodo.24473531](https://doi.org/10.5281/zenodo.24473531) — primary-source Weak Equivalence Principle coverage audit (`CONSISTENT-NOT-CONFIRMING`).
- **Private Local-First Apps (Beta):** [aimem](https://lx8labs.com/aimem/) (one encrypted local notebook shared by 15+ AI tools via MCP), [Curupira](https://lx8labs.com/curupira/) (proactive macOS/Android security shield that protects private files before danger spreads), and [Tupã Artesão](https://lx8labs.com/tupaide/) (sub-second native macOS code editor).

🌐 [lx8labs.com](https://lx8labs.com) · 🧭 [Start Here Guide](https://lx8labs.com/guide/) · 💼 [linkedin.com/company/lx8labs](https://www.linkedin.com/company/lx8labs) · ▶️ [youtube.com/@lx8labs](https://www.youtube.com/@lx8labs) · ✉️ `hi@lx8labs.com` · Berlin, Germany
