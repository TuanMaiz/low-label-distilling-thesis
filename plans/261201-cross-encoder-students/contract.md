# Contract (DRAFT, not signed): cross-encoder students RoBERTa-base and DeBERTa-v3-base

Status: **draft 2026-12-01, waiting for the researcher's sign-off.** Nothing here runs until it is signed.
Decisions: D27 (no arm C), D28 (two cross-encoder students, no "cross-encoder does best" claim),
D29 (arms G, A, S only), D30 (WDC description cap 128 tokens, cross-encoders only).

## Scope

- One **job** = one student × one dataset → 2 students × 3 datasets = 6 jobs.
- Each job: per-student OOF (3 folds + merge) → detection + S bundle → arms G, A, S × seeds 42, 43, 44.
- Per job: 3 OOF trainings + 9 arm trainings = 12 trainings. Total 72.
- The reranker (Qwen3-Reranker-0.6B) results are unchanged; nothing in this contract retrains it.

## Students

| | RoBERTa-base | DeBERTa-v3-base |
|---|---|---|
| Hugging Face id | `FacebookAI/roberta-base` | `microsoft/deberta-v3-base` |
| Config (Companies, Geo-ER / WDC) | `roberta_base.json` / `roberta_base_wdc.json` | `deberta_v3_base.json` / `deberta_v3_base_wdc.json` |
| Fine-tuning | full | full |
| Precision | fp16 | **fp32** (DeBERTa-v3 is unstable in fp16) |

## Recipe (both students, all datasets)

- Batch 16, validation batch 64, learning rate 3e-5, weight decay 0.01, warmup 10%, linear decay.
- Up to 10 epochs, early stopping patience 3 on validation macro-F1; threshold chosen on validation macro-F1.
- Loss: 2-class cross-entropy (hard labels and soft targets alike).
- Input: the two records as two segments, 512 tokens, `longest_first` as a safety net.
  WDC: description capped at 128 tokens per record (D30); truncation statistics stored per run.

## OOF and arm S (per student)

- The fold files are the existing ones (`<dataset>/oof/majority-3fold`); only the predictions are new.
- OOF fold training uses seed 42; OOF is used for detection only and is not compared.
- Detection: teacher 2/3 vote OR this student's OOF disagreement. Soft target on detected pairs:
  `0.5 · teacher + 0.5 · p_OOF(match)` (same rule and β as the reranker).
- Bundle: `<dataset>/refinement/soft-target-S-<student>/`; its manifest names the student; builder refuses
  OOF predictions from another student.

## Hardware (decided 2026-12-01)

- Provider and GPU model: whichever is available first (Colab or vast.ai); not fixed in advance.
- **Same-card rule (D26), per student × dataset:** arms G, A, S at all three seeds run on one GPU
  model and one PyTorch version. The runner records `runtime.json` and refuses a different card;
  the GPU name is checked again in every downloaded zip. Different jobs may use different cards.
- OOF only selects pairs and is not compared, so it may run on another card (`oof/runtime.json`).
- Precision is fixed per student (RoBERTa fp16, DeBERTa fp32), whatever the card.
- **Private data (Companies, Geo-ER):** datacenter hosts only; the instance is destroyed after the
  results are downloaded. WDC may also run on individual hosts.

## Rules

- Test once per frozen arm: the runner never overwrites test predictions.
- Train gold: only arm G trains on it; it is never used for OOF, detection or S.
- Results zipped without weights (`--package-weights` to keep `best_model`).
- Code: `experiments/student_jobs.py`, `tests/test_student_jobs.py`.

## Sign-off

- [ ] Recipe above
- [x] Hardware: first available provider; one GPU model per student × dataset for the arms (2026-12-01)
- [x] Private data: datacenter hosts, instance destroyed after download (2026-12-01)
- Signed: ______ date: ______
