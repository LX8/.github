# Lx8 Labs

**Small, fast, honest local-first software & open verification research.**  
Berlin, Germany · [lx8labs.com](https://lx8labs.com) · [Investors & Partners](https://lx8labs.com/investors/) · [LinkedIn (Lx8 Labs)](https://www.linkedin.com/company/lx8labs) · [Founder LinkedIn](https://www.linkedin.com/in/lx8-alexei) · [YouTube](https://www.youtube.com/@lx8labs) · [ORCID 0009-0009-0139-3700](https://orcid.org/0009-0009-0139-3700)

---

## Open-Source Repositories (`GPL-3.0-or-later`)

| Repository | Focus | Release & Status |
| :--- | :--- | :--- |
| [**tupa-epistemic-verifier**](https://github.com/LX8/tupa-epistemic-verifier) | Zero-dependency Rust / WebAssembly epistemic & biophysical verification engine: `LogSumExp` proper scoring, Tsallis-$q$ bounded scores, Vovk/CTW compression, Doyle non-monotonic JTMS, 3D ANM/pfANM collectivity, Hinsen hinges & apo↔holo conformational transition overlap (`audit-anm`), allosteric RIN small-world/GNM DCCM/Brandes hubs & Sethi pathways (`audit-allostery`), OPM/PPM transmembrane bilayer positioning (`audit-membrane`), folding stability ($\Delta\Delta G_{\text{fold}}$) & alanine scanning (`audit-stability`), protein electrostatics/pI/3D macrodipole/SAP developability (`audit-electrostatics`), reference-free PPI biophysics (`audit-ppi`), blind 3D LIGSITE/SiteMap binding-pocket & druggability auditing (`audit-pocket`), GNM elastic-network dynamics / Fiedler hinges / Flory $R_g$ shape (`audit-dynamics`), Plaxco `RCO`/Halle–Lin `WCN`/B-factor Z-score & floating-`pLDDT` quality (`audit-quality`), Kabsch–Sander DSSP/SASA/BUNS (`audit-hbond`), PLIF/pocket BSA/$\pi$-stack/halogen/covalent warheads (`audit-interactions`), Engh & Huber backbone + MolProbity `Cβ`/`χ1`/disulfides/CheckMyMetal BVS (`audit-chemistry`), legacy PDB v3.3 IRLS ensembles (`audit-ensemble`), parallel W3C RO-Crate `SHA-256` shards, Lean 4 & Clay Millennium statement-fidelity auditing (`audit-lean` / `audit-lean-statement`), and `22/22` live WASM C-ABI exports (`46/46` tests, `115/115` structural + `12/12` CMI mutants `S_Mayo = 1.0000`). | `v0.17.0` · `GPL-3.0` · [DOI](https://doi.org/10.5281/zenodo.24476043) · CI Green |
| [**aimem-open-spec**](https://github.com/LX8/aimem-open-spec) | Open local AI memory standard (`aimem.envelope.v1`), fail-closed Popperian falsifier & DLP gate, adaptive `FP32/Q8/Q4` quantization (`4×–8×`), and reproducible token/energy-savings benchmark. | `v0.1.0` · `GPL-3.0` · [DOI](https://doi.org/10.5281/zenodo.24476260) · CI Green |

## Independent Research, Interactive Book & Sovereign Software

- **[How We Know: A Connected History of Physics, Mathematics and Information](https://howweknow.lx8labs.com/)** — Interactive book, 5 browser labs, and 20-episode [@lx8labs](https://www.youtube.com/@lx8labs) video series.
- **Reproducible Scientific Verification Corpus:** [doi:10.5281/zenodo.20359705](https://doi.org/10.5281/zenodo.20359705) — deterministic numerical verification, calibration, and anti-hallucination test suites.
- **Millennium Problems Severe-Testing Audit (v1.2.0, Nov 2026):** [doi:10.5281/zenodo.24465984](https://doi.org/10.5281/zenodo.24465984) — zero-dependency Rust severe-testing audit (`1/7` solved / `6/7` open lock, `S_Mayo = 1.0000`).
- **83-Element WEP / Damour–Donoghue Null-Test Audit (v1.0.0, Nov 2026):** [doi:10.5281/zenodo.24473531](https://doi.org/10.5281/zenodo.24473531) — primary-source Weak Equivalence Principle coverage audit & reproducible composition-charge suite (`CONSISTENT-NOT-CONFIRMING`).
- **Sovereign Local Tooling (Beta):** [aimem](https://lx8labs.com/aimem/) (hybrid vector + `FTS5` SQLCipher memory engine & 20-tool MCP server), [Curupira](https://lx8labs.com/curupira/) (proactive macOS/Android security guardian that protects and shields before danger occurs — layered AI-context/sandbox shields, evidence-preserving scans, and owner-confirmed containment), and [Tupã](https://lx8labs.com/products/) (local-first personal workspace).

🌐 [lx8labs.com](https://lx8labs.com) · 💼 [linkedin.com/company/lx8labs](https://www.linkedin.com/company/lx8labs) · ▶️ [youtube.com/@lx8labs](https://www.youtube.com/@lx8labs) · ✉️ `hi@lx8labs.com` · Berlin, Germany

### Quick Install via Homebrew

```bash
brew tap LX8/tap && brew install tupa-epistemic-verifier aimem-open-spec
```
