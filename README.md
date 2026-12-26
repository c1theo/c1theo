# Theo Coleman - Founder & CTO, [BespokeWorks AI](https://bespokeworks.ai)

**Research & Engineering Lab:** [BespokeWorks AI Ltd](https://bespokeworks.ai) | Birmingham, United Kingdom  
**Focus:** Exact Computer-Assisted Proofs, Zero-Drift Combinatorial Optimization, Scientific & Clinical AI, and Reproducible Open Benchmarks.

---

## Selected Independently Verified Milestones

### 1. Pure Mathematics: 10 Certified Bounds on Terence Tao's [`teorth/optimizationproblems`](https://github.com/teorth/optimizationproblems)
All certificates are verified by **dual independent, zero-float, pure Python stdlib verifiers** (AST-audited against floating-point arithmetic) plus 80-digit `mpmath` cross-checks and 12-20 hostile negative controls:

| Constant | Mathematical Problem | Certified Record | Certificate Archive | Upstream PR |
|---|---|---|---|---|
| **$C_{47a}$** | Centered 2D Square Hardy-Littlewood Maximal Constant | $> 1.708561680189499838^*$ (`20,642` boxes) | [`c47a-maximal-constant-certificate`](https://github.com/c1theo/c47a-maximal-constant-certificate) | [**#1457 (MERGED)**](https://github.com/teorth/optimizationproblems/pull/1457) |
| **$C_{93a}$** | 1D Positive Sign Uncertainty Constant | $\le 3032264037608396357881 / 10^{22}$ | [`c93a-sign-uncertainty-certificate`](https://github.com/c1theo/c93a-sign-uncertainty-certificate) | [**#1474 (MERGED)**](https://github.com/teorth/optimizationproblems/pull/1474) |
| **$C_{10b}$** | Complex Grothendieck Constant $K_G^{\mathbb{C}}$ | $\le 140489643 / 10^8$ | [`c10b-complex-grothendieck-certificate`](https://github.com/c1theo/c10b-complex-grothendieck-certificate) | [#1482 (Open)](https://github.com/teorth/optimizationproblems/pull/1482) |
| **$C_{50a}$** | Quantum Max Cut Approximation Constant | $\ge 78227 / 125000 = 0.625816^*$ | [`c50a-quantum-maxcut-certificate`](https://github.com/c1theo/c50a-quantum-maxcut-certificate) | [#1486 (Open)](https://github.com/teorth/optimizationproblems/pull/1486) |
| **$C_{70a}$** | Reverse Brunn-Minkowski & Even Slicing ($L_{\mathrm{sym}}$) | $< 6943 / 4000 = 1.73575^*$ ($L_{\mathrm{sym}} < 0.29699^*$) | [`c70a-reverse-brunn-minkowski-certificate`](https://github.com/c1theo/c70a-reverse-brunn-minkowski-certificate) | [#1488 (Open)](https://github.com/teorth/optimizationproblems/pull/1488) |
| **$C_{20c}$** | KLS Constant & Isotropic Poincare ($C_P^{\mathrm{iso}}$) | $< 588867 / 10^5 = 5.88867^*$ | [`c20c-kls-constant-certificate`](https://github.com/c1theo/c20c-kls-constant-certificate) | [#1489 (Open)](https://github.com/teorth/optimizationproblems/pull/1489) |
| **$C_{10c}$** | Spencer Discrepancy Constant | $\le 269666009 / 10^8 = 2.69666009^*$ | [`c10c-spencer-discrepancy-certificate`](https://github.com/c1theo/c10c-spencer-discrepancy-certificate) | [#1492 (Open)](https://github.com/teorth/optimizationproblems/pull/1492) |
| **$C_{1c}$** | Barnard-Steinerberger Autocorrelation Constant | $\le 4107533 / 10^7 = 0.4107533^*$ | [`c1c-barnard-steinerberger-certificate`](https://github.com/c1theo/c1c-barnard-steinerberger-certificate) | [#1495 (Open)](https://github.com/teorth/optimizationproblems/pull/1495) |
| **$C_{97a}$** | Reciprocal Fourier Extremal Constant ($A = 4$) | $\ge 25000000000 / 29375438713 = 0.8510511194148169^*$ | [`c97a-reciprocal-fourier-certificate`](https://github.com/c1theo/c97a-reciprocal-fourier-certificate) | [#1497 (Open)](https://github.com/teorth/optimizationproblems/pull/1497) |
| **$C_{59a}$** | Bohr Radius for the Bidisc ($K_2$, degree 24) | $\ge 60565055887 / 200000000000 = 0.302825279435^*$ | [`c59a-bidisc-bohr-certificate`](https://github.com/c1theo/c59a-bidisc-bohr-certificate) | [#1499 (Open)](https://github.com/teorth/optimizationproblems/pull/1499) |

### 2. Open Preprints, Scientific AI & Global Leaderboards
- **[`bespokeworks-benchmark-records`](https://github.com/c1theo/bespokeworks-benchmark-records):** Permanent `CC-BY-4.0` Master Research Index hosting **25 open technical preprints**, witness archives, and cryptographic `SHA-256` verification manifests across pure math, OR, clinical AI, drug discovery, and physics.
- **[`BW-MOL-PRISM`](https://github.com/c1theo/BW-MOL-PRISM)** (`v1` ChemRxiv DOI `10.26434/chemrxiv.15014528/v1`; `v2.1` release + official submission [`mims-harvard/TDC#421`](https://github.com/mims-harvard/TDC/issues/421)): Permissive multi-paradigm molecular engine surpassing live Harvard-Stanford `TDC ADMET` `#1` scores across `cyp3a4_substrate_carbonmangels`, `vdss_lombardo`, and `clearance_microsome_az` with zero scaffold overlap.
- **[`BW-ECG-PRISM`](https://github.com/c1theo/BW-ECG-PRISM):** Patient-disjoint 100 Hz waveform-only 12-lead ECG benchmark & Fold-9 temperature calibration suite on official PhysioNet PTB-XL v1.0.3 (`0.9367` 3-taxonomy macro-AUROC, `9/9` offline replay checks).
- **[`BW-CONTRACT-PRISM`](https://github.com/c1theo/BW-CONTRACT-PRISM)** *(Deen Aslam & Theo Coleman)*: On-premise 125M model achieving `72.69%` AUPR, `49.12%` P@80R, and `19.23%` P@90R (`115,481/115,481` verbatim-grounded spans) on untouched official Atticus Project CUAD v1 `test.json`.
- **[`BW-TGB-PRISM`](https://github.com/c1theo/BW-TGB-PRISM):** Strictly causal `[per-timestamp]` C++20 streaming verification suite across 4 official NeurIPS Temporal Graph Benchmarks (`28.3M` edges, `4.17M` test queries, bit-exact `0.0` future-corruption invariance).
- **[`BW-OR-PRISM`](https://github.com/c1theo/BW-OR-PRISM):** 19-registry exact zero-drift combinatorial optimization & non-convex physical engineering verification suite (Papers `#19`, `#22`, `#26`).
- **[`BW-GLYCO`](https://github.com/c1theo/BW-GLYCO):** Zero-leakage clinical CGM forecasting (`GlucoFM-Bench` / `GlucoBench`) and autonomous Tube-ECBF digital beta-cell control on FDA-accepted UVA/Padova simulation.
- **Stanford RelBench (Official Published Leaderboard):** **Solo `#1 / 10` Worldwide** on **Recommendation (`18.88%` macro MAP)**, officially accepted on the [Stanford RelBench Leaderboard](https://star-project.stanford.edu/relbench/leaderboard/) (Issue [#454](https://github.com/snap-stanford/relbench/issues/454)).
- **Kaggle *Wakes in the Wild* (Wind-Turbine Physics):** **Live Solo `#1` Worldwide (`0.64895`)**, outperforming the baseline physical wake simulator (FLORIS) by `-0.27159`.
- **Zero-Drift Packing & Pathfinding Archives:** [`BW-PRISM-MAPF-Tracker-Records`](https://github.com/c1theo/BW-PRISM-MAPF-Tracker-Records) (`1,065` MovingAI records across `33/33` maps) and [`BW-PRISM-CIRCLE-Packomania-Records`](https://github.com/c1theo/BW-PRISM-CIRCLE-Packomania-Records) (`559` 50-digit-certified equal circle packing records).

---

*Website: [https://bespokeworks.ai](https://bespokeworks.ai) | Contact: `theo@bespokeworks.ai`*
