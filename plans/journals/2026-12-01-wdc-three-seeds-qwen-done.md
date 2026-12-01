# 2026-12-01 — WDC arms G, A, S over three seeds; the Qwen reranker is finished

Amendment A7 (signed 2026-11-30): seeds 43/44 on the Colab T4; seed 42 reused
(G and A on the V100, S on a T4), mixed cards disclosed whenever seeds are pooled.

## Runs

- Seed 43: G, A, S (downloaded 2026-11-30). Seed 44: G (2026-11-30), A and S (2026-12-01).
- Every bundle checked: checksums, 2,500 validation and 4,500 test predictions, 0 invalid,
  seed recorded, GPU Tesla T4, fp16, adapter only. Unpacked in `outputs/uncertainty_refinement/wdc-qwen-t4/`.

## Results (match F1)

| Arm | Test, mean ± sd | Seeds 42 / 43 / 44 | Validation mean |
|---|---|---|---|
| G | 75.8 ± 1.1 | 75.9 / 76.8 / 74.6 | 82.1 |
| A | 75.4 ± 1.2 | 76.5 / 74.1 / 75.7 | 81.5 |
| S | **77.1 ± 0.3** | 76.9 / 77.0 / 77.5 | 81.8 |

Pooled over the three seeds (`analysis/pooled_comparison.py`; same resampled pairs for every
seed, 2,000 resamples, seed 0, ΔF1 averaged over seeds; per-seed exact McNemar):

| | Test Δ [95% CI], p | Per seed (test) | Validation Δ, p |
|---|---|---|---|
| A − G | −0.32 [−1.56, +0.90], p 0.62 | +0.7 / −2.7 (McN p 0.001) / +1.1 (p 0.02) | −0.57, p 0.34 |
| S − A | **+1.68 [+0.50, +2.80], p 0.005** | +0.4 / +2.9 (p < 0.001) / +1.8 (p 0.03) | +0.33, p 0.48 |
| S − G | +1.36 [−0.00, +2.72], p 0.05 | +1.0 / +0.2 / +2.9 (p < 0.001) | −0.24, p 0.73 |

Reading: on WDC there is no consistent A < G gap (the sign flips across seeds). S is above A
at every seed on test, and it varies much less across seeds (sd 0.3 vs 1.2). On validation, the
three arms are within noise. Caution: seed 42 mixes cards (V100 for G/A, T4 for S).

## Pooled method now saved

Earlier pooled numbers (Companies, Geo-ER) came from an unsaved script. Recomputed with
`analysis/pooled_comparison.py`, they differ only in the second decimal, and no conclusion changes:
Companies test S − A +1.12 [+0.01, +2.37], p 0.047 (earlier p 0.04); Geo-ER test A − G
−0.81 [−2.09, +0.45], p 0.24 (earlier [−2.17, +0.49], p 0.20); Geo-ER test S − A −0.42
[−1.11, +0.26], p 0.21 (earlier p 0.23). Outputs: `pooled-comparisons.json` in each results folder.

## Across the three datasets (Qwen, three seeds each, test)

| | WDC | Companies | Geo-ER |
|---|---|---|---|
| A − G | −0.3 (n.s., sign flips) | −1.1 (n.s.) | −0.8 (n.s.) |
| S − A | **+1.7 (p 0.005)** | **+1.1 (p 0.05)** | −0.4 (n.s.) |
| S − G | +1.4 (p 0.05) | +0.1 | −1.2 (p 0.07) |

S is significantly above A on two of three datasets and never significantly below. This
strengthens the "safe treatment" claim. The WDC gain is not explained by the train-gold analysis
(only 17.7% of WDC flagged labels are wrong, and the OOF student is right on 35 of 158), so it may
come from lowering confidence on hard pairs rather than correcting labels. Treat this as a
hypothesis, not a finding.

## Status

- **Qwen3-Reranker-0.6B: finished** on all three datasets (G, A, S × 3 seeds; B where run).
- Next: cross-encoder students (contract `plans/261201-cross-encoder-students`, recipe still unsigned).
