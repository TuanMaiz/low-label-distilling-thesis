# 2026-11-18/19 — Geo-ER arms G, A, S, B over three seeds; train-gold analysis on all three datasets

Branch `feat/soft-target-arm`. Geo-ER plan 261111: contract and amendment A1
signed off by the researcher 2026-11-18 (A1 revised the same day: arms on the
NVIDIA L4, one session per seed, because no G4 was available). Geo-ER and
Companies records are not republished; outputs are git-ignored.

## Geo-ER runs

- **OOF (2026-11-18):** 3 folds on a Colab L4 (OOF only selects pairs and is
  not compared). Merged: 2,500 rows.
- **Detection:** 131 of 2,500 pairs flagged (teacher 2/3: 30; OOF disagreement:
  112; overlap 11). Evidence check for C at this count: about USD 2.75.
- **Bundles** (built on Colab and rebuilt locally, identical): B 2,369 rows
  (`14ce818d…`), S 131 soft targets, mean 0.56, teacher match 72 / non-match 59
  (`40aedbc9…`).
- **Arms:** G, A, S, B at seeds 42, 43, 44, all on the NVIDIA L4, one session per
  seed (4 runs in parallel each). fp16, recipe unchanged. Test set built from the
  raw files before launch. All 12 bundles verified (checksums, contents, 999
  validation and 1,502 test pairs, 0 invalid, no merged models). Unpacked in
  `outputs/uncertainty_refinement/geo-er-qwen-l4/`.

## Geo-ER results (match F1)

| Arm | Test (1,502), mean ± sd | Seeds 42 / 43 / 44 | Validation (999) |
|---|---|---|---|
| G | 93.9 ± 0.3 | 94.0 / 94.1 / 93.5 | 94.6 |
| A | 93.1 ± 0.5 | 93.7 / 92.8 / 92.8 | 93.5 |
| S | 92.6 ± 0.3 | 92.4 / 93.0 / 92.4 | 92.8 |
| B | 91.9 ± 0.1 | 92.0 / 91.8 / 91.9 | 92.0 |

Pooled over the three seeds (resample pairs, average ΔF1; 2,000 resamples, seed 0):

| | Test Δ [95% CI], p | Per seed (test) | Validation Δ, p |
|---|---|---|---|
| A − G | −0.81 [−2.17, +0.49], p 0.20 | −0.3 / −1.4 / −0.7 | −1.16, p 0.08 |
| S − A | −0.42 [−1.13, +0.25], p 0.23 | −1.2 (p 0.03) / +0.3 / −0.3 | −0.62, p 0.30 |
| S − G | −1.23 [−2.70, +0.11], p 0.07 | −1.5 / −1.1 / −1.1 | −1.78, p 0.02 |
| B − A | **−1.12 [−2.14, −0.16], p 0.02** | −1.6 / −0.9 / −0.8 | −1.44, p 0.05 |
| S − B | +0.70 [−0.16, +1.54], p 0.10 | +0.4 / +1.2 / +0.5 | +0.82, p 0.18 |

Reading: a gap exists (A < G in all seeds, not significant); S does not close it
(slightly below A, not significant); B hurts significantly; S beats B in every seed.

## Across the three datasets

| | WDC (1 seed, mixed cards) | Companies (3 seeds) | Geo-ER (3 seeds) |
|---|---|---|---|
| A − G | +0.7 (no gap) | −1.1 | −0.8 |
| S − A | +0.4 | **+1.1 (p 0.04)** | −0.4 (n.s.) |
| B − A | −1.4 | +2.0 (1 seed) | **−1.1 (p 0.02)** |
| S − B | +1.8 (p 0.01) | −0.1 (1 seed) | +0.7 (p 0.10) |

S closed the gap on one of the two datasets that have one (Companies, not
Geo-ER), never hurt significantly, and beat B on two of three datasets where B
hurt significantly. Supported claim: **soft labels are the safe treatment**;
"soft labels close the gap" is not supported in general.

## Train-gold analysis (final analysis; all three datasets)

"Teacher wrong" = the teacher's 3-pass majority label disagrees with the
benchmark gold train label. Gold is itself imperfect: Companies gold treats
parent/subsidiary pairs inconsistently (D23), and some Geo-ER nearby-place
labels are borderline. Output: `outputs/uncertainty_refinement/train-gold-analysis/summary.json`.

**Detection.**

| | WDC | Companies | Geo-ER |
|---|---|---|---|
| Teacher wrong, flagged | 17.7% (28/158) | 47.7% (42/88) | 37.4% (49/131) |
| Teacher wrong, unflagged | 2.2% | 5.2% | 3.3% |
| Share of all wrong labels flagged | 35% | 30% | 38% |
| Flagged wrong: false match / missed match | 7 / 21 | 3 / 39 | 36 / 13 |

Flagged pairs are 8–11× more likely to be wrong, but about two thirds of wrong
labels are unflagged and untouched by any treatment, which caps the possible
gain. Companies' teacher errs strict (missed matches); Geo-ER's errs lenient
(false matches, mostly nearby places).

**Student reliability on flagged pairs** (correct labels among flagged pairs):

| | Teacher | OOF student at 0.5 |
|---|---|---|
| WDC | 130 / 158 | 35 / 158 |
| Companies | 46 / 88 | 43 / 88 |
| Geo-ER | 82 / 131 | 66 / 131 |

Only on Companies is the student about as accurate as the teacher on flagged
pairs, so mixing its opinion in carries information there.

**Soft targets at the label level** (mean |target − gold|):

| | Wrong labels: hard → soft | Correct labels: hard → soft | All flagged: hard → soft |
|---|---|---|---|
| WDC | 1 → 0.60 | 0 → 0.44 | 0.18 → 0.47 |
| Companies | 1 → 0.63 | 0 → 0.39 | 0.48 → 0.50 |
| Geo-ER | 1 → 0.67 | 0 → 0.32 | 0.37 → 0.45 |

Soft targets are not closer to gold on average on any dataset, Companies
included: they remove about a third of the error on wrong labels (they cannot
cross 0.5) and add error on correct ones. S's gain on Companies therefore comes
from lowering confidence where the teacher is close to a coin flip, not from
correcting labels.

**B** removed (correct / wrong): WDC 130 / 28, Companies 46 / 42, Geo-ER 82 / 49.
B helps only where the flagged set is about half wrong (Companies).

## Interpretation

How much S helps depends on how often flagged labels are wrong and whether the
student is a reliable second opinion on them; both held on Companies only. This
fits all three datasets: S never hurts significantly, helps where the flagged
set is very noisy, and avoids B's losses where most flagged labels are right.

**Caution.** This analysis uses train gold. Nothing in it may tune S (e.g. a
per-dataset β); any variant inspired by it (e.g. weighting by student
reliability) is post-hoc and needs fresh confirmation.

## Open

- WDC is the weakest column: one seed, A/G on the V100, S on a T4.
- Two other compact models (original 3 × 3 design): scope unconfirmed since D18;
  ask the supervisor.
- Arm C on each dataset (WDC C2 about USD 3.3, Companies about 1.85, Geo-ER about
  2.75): keep or drop, to decide.
- Companies B seeds 43/44.
- Delete `thesis-private/` from Drive (D26).
