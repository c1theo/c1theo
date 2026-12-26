# Theo Coleman - Founder & CTO, [BespokeWorks AI](https://bespokeworks.ai)

**Research & Engineering Lab:** [BespokeWorks AI Ltd](https://bespokeworks.ai) | Birmingham, United Kingdom  
**Focus:** Exact Computer-Assisted Proofs, Zero-Drift Combinatorial Optimization, Scientific & Clinical AI, Econometrics, and Reproducible Open Benchmarks.

---

## Selected Independently Verified Milestones

### 1. Pure Mathematics: 15 Certified Bounds on Terence Tao's [`teorth/optimizationproblems`](https://github.com/teorth/optimizationproblems) (9 MERGED, 6 OPEN)
All certificates are verified by **dual independent, zero-float, pure Python stdlib verifiers** (AST-audited against floating-point arithmetic) plus 80/85-digit `mpmath` cross-checks and 12-24 hostile negative controls:

| Constant | Mathematical Problem | Certified Record | Certificate Archive | Upstream PR |
|---|---|---|---|---|
| **$C_{47a}$** | Centered 2D Square Hardy-Littlewood Maximal Constant | $> 1.708561680189499838^*$ (`20,642` boxes) | [`c47a-maximal-constant-certificate`](https://github.com/c1theo/c47a-maximal-constant-certificate) | [**#1457 (MERGED)**](https://github.com/teorth/optimizationproblems/pull/1457) |
| **$C_{93a}$** | 1D Positive Sign Uncertainty Constant | $\le 3032264037608396357881 / 10^{22}$ | [`c93a-sign-uncertainty-certificate`](https://github.com/c1theo/c93a-sign-uncertainty-certificate) | [**#1474 (MERGED)**](https://github.com/teorth/optimizationproblems/pull/1474) |
| **$C_{70a}$** | Reverse Brunn-Minkowski & Even Slicing ($L_{\mathrm{sym}}$) | $< 6943 / 4000 = 1.73575^*$ ($L_{\mathrm{sym}} < 0.29699^*$) | [`c70a-reverse-brunn-minkowski-certificate`](https://github.com/c1theo/c70a-reverse-brunn-minkowski-certificate) | [**#1488 (MERGED)**](https://github.com/teorth/optimizationproblems/pull/1488) |
| **$C_{20c}$** | KLS Constant & Isotropic Poincare ($C_P^{\mathrm{iso}}$) | $< 588867 / 10^5 = 5.88867^*$ | [`c20c-kls-constant-certificate`](https://github.com/c1theo/c20c-kls-constant-certificate) | [**#1489 (MERGED)**](https://github.com/teorth/optimizationproblems/pull/1489) |
| **$C_{10c}$** | Spencer Discrepancy Constant | $\le 269666009 / 10^8 = 2.69666009^*$ | [`c10c-spencer-discrepancy-certificate`](https://github.com/c1theo/c10c-spencer-discrepancy-certificate) | [**#1492 (MERGED)**](https://github.com/teorth/optimizationproblems/pull/1492) |
| **$C_{1c}$** | Barnard-Steinerberger Autocorrelation Constant | $\le 4107533 / 10^7 = 0.4107533^*$ | [`c1c-barnard-steinerberger-certificate`](https://github.com/c1theo/c1c-barnard-steinerberger-certificate) | [**#1495 (MERGED)**](https://github.com/teorth/optimizationproblems/pull/1495) |
| **$C_{97a}$** | Reciprocal Fourier Extremal Constant ($A = 4$) | $\ge 25000000000 / 29375438713 = 0.8510511194148169^*$ | [`c97a-reciprocal-fourier-certificate`](https://github.com/c1theo/c97a-reciprocal-fourier-certificate) | [**#1497 (MERGED)**](https://github.com/teorth/optimizationproblems/pull/1497) |
| **$C_{22a}$** | Tight Knot Ropelength Constant (Uniform) | $\ge 3069 / 500 = 6.138^*$ | [`c22a-tight-knot-certificate`](https://github.com/c1theo/c22a-tight-knot-certificate) | [**#1529 (MERGED)**](https://github.com/teorth/optimizationproblems/pull/1529) |
| **$C_{108a}$** | Granville-Lumley Constant $c_+$ (Two-Anchor CRT) | $\ge 108197291841 / 10^{11} = 1.08197291841^*$ | [`c108a-granville-lumley-certificate`](https://github.com/c1theo/c108a-granville-lumley-certificate) | [**#1530 (MERGED)**](https://github.com/teorth/optimizationproblems/pull/1530) |
| **$C_{10b}$** | Complex Grothendieck Constant $K_G^{\mathbb{C}}$ | $\le 140489643 / 10^8$ | [`c10b-complex-grothendieck-certificate`](https://github.com/c1theo/c10b-complex-grothendieck-certificate) | [#1482 (Open)](https://github.com/teorth/optimizationproblems/pull/1482) |
| **$C_{50a}$** | Quantum Max Cut Approximation Constant | $\ge 78227 / 125000 = 0.625816^*$ | [`c50a-quantum-maxcut-certificate`](https://github.com/c1theo/c50a-quantum-maxcut-certificate) | [#1486 (Open)](https://github.com/teorth/optimizationproblems/pull/1486) |
| **$C_{59a}$** | Bohr Radius for the Bidisc ($K_2$, degree 24) | $\ge 60565055887 / 200000000000 = 0.302825279435^*$ | [`c59a-bidisc-bohr-certificate`](https://github.com/c1theo/c59a-bidisc-bohr-certificate) | [#1499 (Open)](https://github.com/teorth/optimizationproblems/pull/1499) |
| **$C_{86a}$** | Schur-Siegel-Smyth Trace Constant | $\ge 180222470189 / 10^{11} = 1.80222470189^*$ | [`c86a-sss-trace-certificate`](https://github.com/c1theo/c86a-sss-trace-certificate) | [#1502 (Open)](https://github.com/teorth/optimizationproblems/pull/1502) |
| **$C_{89e}$** | Ramsey Multiplicity of $K_8$ (4,096 Blocks) | $\le 0.630579272482605 \cdot 2^{-27}$ | [`c89e-ramsey-multiplicity-k8`](https://github.com/c1theo/c89e-ramsey-multiplicity-k8) | [#1526 (Open)](https://github.com/teorth/optimizationproblems/pull/1526) |
| **$C_{81a}$** | Brun's Constant Upper Bound ($W_5$ Sieve) | $< 415163 / 200000 = 2.075815^*$ | [`c81a-brun-hypoexponential-certificate`](https://github.com/c1theo/c81a-brun-hypoexponential-certificate) | [#1533 (Open)](https://github.com/teorth/optimizationproblems/pull/1533) |

### 2. Official Academic Leaderboards & Scientific AI
- **[`bespokeworks-benchmark-records`](https://github.com/c1theo/bespokeworks-benchmark-records):** Permanent `CC-BY-4.0` Master Research Index hosting **46 open technical preprints**, witness archives, and cryptographic `SHA-256` verification manifests across pure math, OR, materials science, clinical AI, drug discovery, econometrics, and physics.
- **LBNL / Materials Project `Matbench v0.1` ([`BW-MAT-PRISM`](https://github.com/c1theo/BW-MAT-PRISM) | Official PR [`materialsproject/matbench#462`](https://github.com/materialsproject/matbench/pull/462), `6/6` CI PASS):** Strictly composition-only multi-paradigm ensemble achieving Top-4 global standing across all 4 composition tasks (`matbench_expt_is_metal` `0.9796` `#2`, `matbench_steels` `77.76 MPa` `#3`, `matbench_glass` `0.9575` `#3`, `matbench_expt_gap` `0.3100 eV` `#4`) with zero DFT lookups and full probability ROC-AUC gate compliance.
- **Stanford `RelBench v3.1.0` ([Leaderboard](https://star-project.stanford.edu/relbench/leaderboard/)):** Officially accepted **Solo `#1 / 10` Worldwide** on **Recommendation (`18.88%` MAP, Issue [#454](https://github.com/snap-stanford/relbench/issues/454))**, plus audited clean v4-clean submission (Issue [#456](https://github.com/snap-stanford/relbench/issues/456), CI-GREEN: **Classification `80.60%` `#1 / 32`**, **Regression `25.98%` `#2 / 23`**, `13` Solo `#1` records, `0.0` future-corruption drift).
- **Harvard-Stanford `TDC ADMET` ([`BW-MOL-PRISM`](https://github.com/c1theo/BW-MOL-PRISM) | [`mims-harvard/TDC#421`](https://github.com/mims-harvard/TDC/issues/421) | ChemRxiv DOI `10.26434/chemrxiv.15014528/v1`):** Surpassing live `#1` scores across `cyp3a4_substrate_carbonmangels`, `vdss_lombardo`, and `clearance_microsome_az` with zero scaffold overlap.
- **Clinical AI (*Frontiers of Intelligence*):** [`BW-ECG-PRISM`](https://github.com/c1theo/BW-ECG-PRISM) (PhysioNet `PTB-XL v1.0.3` `0.9367` 3-taxonomy AUROC, `-72%` ECE), `BW-MEDVISION-PRISM` (*Nature Scientific Data* `MedMNIST v2` `0.9521` 8-modality Mean AUC, `7/8` wins), `BW-MedDroid-v9-Gold` (on-device `Q4_K_M` GGUF clinical second opinion, `95%` `validate()`, `80%` anti-sycophancy), and [`BW-GLYCO`](https://github.com/c1theo/BW-GLYCO).
- **Kaggle *Wakes in the Wild* (Wind-Turbine Physics):** **Live Solo `#1` Worldwide (`0.64895`)**, beating baseline FLORIS by `-0.27159`.

### 3. Econometrics, Legal AI & Quantitative Finance *(Deen Aslam & Theo Coleman)*
- **[`BW-MACRO-PRISM`](https://github.com/c1theo/BW-MACRO-PRISM):** Federal Reserve `FRED-MD` (`#1` at all 4 horizons, `0.8750` pooled RMSFE), `FRED-QD` (`#1` Real US GDP at `h=2Q/4Q`), and IJF `Tourism` (`314,709` real-time OOS forecasts, `0.0` future-corruption drift).
- **[`BW-CREDIT-RISK-PRISM`](https://github.com/c1theo/BW-CREDIT-RISK-PRISM):** `#1` across `4/4` official credit & bankruptcy benchmarks (`N=48,322`, `0.8738` macro ROC-AUC, `0.000%` FCA monotonicity violations across `457,429` probes).
- **[`BW-CAUSAL-ECON-PRISM`](https://github.com/c1theo/BW-CAUSAL-ECON-PRISM):** `#1` OOS `sqrt-PEHE` and Policy Regret on `IHDP` and `ACIC 2016`, `99.22%` bias reduction on `LaLonde NSW + PSID-1`, and conformal ITE intervals across `11,984` `US Twins`.
- **[`BW-CONTRACT-PRISM`](https://github.com/c1theo/BW-CONTRACT-PRISM):** On-premise 125M model achieving `72.69%` AUPR, `49.12%` P@80R, and `19.23%` P@90R (`115,481/115,481` verbatim-grounded spans) on official Atticus Project `CUAD v1`.

### 4. Native C++20 Operations Research, Combinatorial & Graph Verification Suites
- **[`BW-MIP-PRISM`](https://github.com/c1theo/BW-MIP-PRISM)** (ZIB `MIPLIB 2017` `45` instances, `#1` `44/45` feasible / `7.444s` Berthold PI) | **[`BW-MAPF-PRISM`](https://github.com/c1theo/BW-MAPF-PRISM)** (Monash `MovingAI MAPF`, `+33.7%` delay cut vs LNS up to `1,000` agents) | **[`BW-MAXCUT-PRISM`](https://github.com/c1theo/BW-MAXCUT-PRISM)** (All `71` Stanford `Gset` graphs, `17W-0L` on giants)
- **[`BW-RCPSP-PRISM`](https://github.com/c1theo/BW-RCPSP-PRISM)** (`180` TUM `PSPLIB` J60/J120, `0L` vs all 3 baselines, `108/180` BKS / `104` `OPT*`) | **[`BW-PART-PRISM`](https://github.com/c1theo/BW-PART-PRISM)** (`25` Chris Walshaw meshes) | **[`BW-COLOR-PRISM`](https://github.com/c1theo/BW-COLOR-PRISM)** (`45` DIMACS graphs) | **[`BW-MIS-PRISM`](https://github.com/c1theo/BW-MIS-PRISM)** (`50` BHOSLIB/DIMACS/Walshaw/SNAP graphs)
- **[`BW-OR-PRISM`](https://github.com/c1theo/BW-OR-PRISM)** (19-registry combinatorial & non-convex physics suite) | **[`BW-TGB-PRISM`](https://github.com/c1theo/BW-TGB-PRISM)** (NeurIPS Temporal Graph Benchmarks, `28.3M` edges, `0.0` future-corruption drift)
- **Zero-Drift Packing & Pathfinding Archives:** [`BW-PRISM-MAPF-Tracker-Records`](https://github.com/c1theo/BW-PRISM-MAPF-Tracker-Records) (`1,065` MovingAI records) and [`BW-PRISM-CIRCLE-Packomania-Records`](https://github.com/c1theo/BW-PRISM-CIRCLE-Packomania-Records) (`559` 50-digit-certified equal circle packing records).

---

*Website: [https://bespokeworks.ai](https://bespokeworks.ai) | Contact: `theo@bespokeworks.ai`*
