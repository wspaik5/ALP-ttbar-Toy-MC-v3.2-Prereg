# ALP-ttbar Toy MC v3.2 — Pre-Registration

**λ_pos Robustness Under Toy Pile-Up**

DOI: [10.5281/zenodo.24650330](https://doi.org/10.5281/zenodo.24650330)
Predecessor: [10.5281/zenodo.24627125](https://doi.org/10.5281/zenodo.24627125) (v3.1 post-registration)
Date: 2026-11-30
Author: W. S. Paik (Independent Researcher, Auckland, New Zealand)

## Summary

v3.1 found that trimming with the position-only tag λ_pos gave an upper-limit (UL)
proxy only 3.74% higher than full-tag trimming (A3, R_UL = 1.0374). Whether λ_pos is
more robust when reconstruction degrades was left as a hypothesis (v3.1 §7.8).

v3.2 tests it with a preregistered toy pile-up (PU) overlay, applied after the frozen
simulator, that degrades **both** the vertex-position measurement used by λ_pos and the
fit quality used by the full tag:

- σ_z,PU² = σ_z² · (1 + 1.25 · s · μ_PU/200), with z_m re-smeared consistently
- Δχ²_3D,PU = max(0, Δχ²_3D(σ_z,PU) + τ·N(0,1)), τ² = τ0² · s · μ_PU/200,
  τ0 = median μ=0 Δχ²_3D of base conversions (same seed)

Scan: μ_PU ∈ {0, 50, 100, 200} × strength s ∈ {0.5, 1, 2} (10 configurations per seed),
50 seeds (i = 50–99), configuration E3 (f = 0.25), m_a = 17 MeV, k = 1%.

## Predictions

| ID | Tier | Criterion (s = 1, μ_PU = 200 unless stated) |
|----|------|---------------------------------------------|
| G1 | Gate | μ_PU = 0 closure: per-seed exact match with v3.1; mean R_UL(0) = 1.0374 |
| P1 | Core | D_full(200) > 1 |
| P2 | Core | D_pos(200) > 1 |
| P3 | Core | D_full(200) − D_pos(200) > 0.01 |
| P4 | Secondary | R_UL(0) ≥ R_UL(50) ≥ R_UL(100) ≥ R_UL(200) |
| P5 | Secondary | P3 criterion holds at s = 0.5 and s = 2 |
| P6 | Diagnostic | upper-tail overlap(200) < 10% |
| P7 | Diagnostic | Δχ²_z ratio(200) > 2.0 |
| P8 | Diagnostic | R_UL(200, s = 2) < 1 |

D_full = UL_full(μ)/UL_full(0), D_pos = UL_pos(μ)/UL_pos(0), R_UL = UL_pos/UL_full;
all evaluated on 50-seed means (seed-level SDs reported for every mean). P3/P5 margin:
the difference is rounded to 10 decimals, so a gap of exactly 0.01 is REFUTED.

Decision rules: the registered run computes μ_PU = 0 first and checks G1 seed by seed;
μ_PU > 0 runs only if G1 passes, otherwise every prediction is NOT EVALUATED. A
non-finite metric gives NOT EVALUABLE (distinct from REFUTED; written as null in JSON).
Overall verdict, written to the scorecard CSV and results JSON: SUPPORTED if P1–P3
confirmed; PARTIAL if P3 confirmed but P1 or P2 refuted; NOT SUPPORTED if P3 refuted;
INDETERMINATE if any of P1–P3 is NOT EVALUABLE.

## Pre-freeze checks (disclosed)

- G1 closure on registered seeds at μ_PU = 0 only: PASS (exact per-seed match with v3.1).
- Smoke test on unregistered seed i = 0, all 10 configurations: PASS (pass/fail only, no metrics displayed).
- Decision-logic tests on synthetic inputs only: G1 fails on a mean-preserving per-seed
  perturbation, a missing seed and a non-finite seed; a G1 failure stops the run before
  μ_PU > 0 (end-to-end test with an altered reference file); gap = 0.01 → REFUTED;
  non-finite metric → NOT EVALUABLE.
- f = 0.25 and B = 3.8 T are set explicitly by the runner, overriding environment values.

## Contents

```
├── ALP-ttbar_Toy-MC_v3.2_Pre-Registration_Lambda-pos-Robustness-Under-Toy-Pile-Up_2026-11-30.pdf
├── README.md
├── run_v32_prereg.py                 (runner: full run, --closure, --smoke)
├── pileup_v32.py                     (toy pile-up overlay, non-frozen)
├── generate_v32_prereg.py            (PDF generator)
├── v31_reference_inv_a_per_seed.csv  (v3.1 per-seed reference for G1)
└── frozen/                           (MD5-verified, unchanged since v3.0)
    ├── endcap_sim.py                 (MD5: 7daa81b2723a1c13df68ee69b428c2d0)
    ├── mtag_v24.py                   (MD5: 39451a2189d71ec4a9d5990eacb54c6e)
    └── mtag_v22.py                   (MD5: a687701efe4476a999e27b32341c8c39)
```

## Running

```bash
pip install numpy scipy reportlab matplotlib
python run_v32_prereg.py --closure   # G1 check
python run_v32_prereg.py             # registered run (~5 min on 2 cores)
```

The registered run writes `v32_prereg_results.json`, `v32_prereg_per_seed.csv` and
`v32_prereg_prediction_scorecard.csv`. PDF generation requires the DejaVu Sans fonts.

## PDF SHA-256

Regenerating the PDF locally may give a different hash (embedded timestamps, font paths).

```
278b10b0718f1d7a38f9c5076092ef20304c62fcc5631772488640d3985cbed8
```
