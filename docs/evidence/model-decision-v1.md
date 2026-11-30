# Phase 1.2 baseline model decision

**Status:** an experimental English candidate was trained on the verified
Ott 2011 positive-polarity hotel-review corpus. It is a public-corpus baseline,
not an in-domain Amazon model, and is not enabled for serving.

## Current per-language production decision (2026-11-29)

| Language | Decision | Evidence and meaning |
|---|---|---|
| English (`en`) | `UNKNOWN` | The experimental hotel-corpus candidate is not validated for Amazon. A single-pass AI exploratory annotation exists for the 250-review held-out sample, but it is not independent ground truth and was not used to calculate the gate. No numeric result is served. |
| French (`fr`) | `UNKNOWN` | No separately trained French candidate exists. A single-pass AI exploratory annotation exists for the 175-review held-out sample, but it is not independent ground truth and was not used to calculate the gate. No numeric result is served. |

**Current release decision:** neither English nor French is enabled for `MODEL` or
`SIGNALS_ONLY`; both resolve to `UNKNOWN`. This is the final support outcome on
the evidence currently available, not a claim that either model failed its
numeric gate. The exploratory annotation and its boundaries are recorded in
[the language-support decision evidence](language-support-decision-v1.md).

The internal scoring endpoint returns `UNKNOWN` with `UNSUPPORTED_LANGUAGE`
for adequate-length input while no language has an approved model. Inputs below
the minimum evidence length return `INSUFFICIENT_TEXT`. Actual transport, timeout,
or service faults continue to use `SCORING_UNAVAILABLE` or `SCORING_TIMEOUT`.
This keeps the stable product state distinct from an operational outage.

To change a language to `MODEL`, complete the required independent annotator
calibration, annotate its prepared in-domain sample under the approved codebook,
apply that language's unchanged gate, and record all
required metrics, confidence intervals, calibration, stability, determinism, and
latency evidence. If the gate does not pass, use `SIGNALS_ONLY` only after its
descriptive signals are independently validated; otherwise retain `UNKNOWN`.
English and French decisions are independent. The 30-item invented calibration
sets check annotator agreement only; they are not model evaluation data.

- **EN — `UNKNOWN`:** candidate trained with selected `C=0.01`; dev-only tuning
  F1 for manipulated was 0.8736 on 80 rows. This is a tuning score on an out-of-
  domain public hotel corpus, not a gate result. The frozen manual Amazon gate has
  not been evaluated.
- **FR — `UNKNOWN`:** no verified French training source or independently labeled
  French manual sample is available; D23 requires both a separate French model
  and a passing frozen French gate before support.

The archive contained 1,600 rows. The manifest filters to 800 positive-polarity
Ott 2011 rows and excludes 800 negative-polarity rows from the later collection.
The deterministic split is 560 train, 80 dev, 80 calibration, and 80 test rows;
all splits are English, with 280/40/40/40 from each of the MTurk and TripAdvisor
source groups. Near-duplicate removal dropped zero rows. The trainer read only
train/dev and refit on their 640 combined rows; it did not open calibration or test.

The current checkout contains no runnable candidate bundle under
`scoring-service/artifacts/`, no processed training splits, and no training source
files under `data/raw/`. The committed model card and public-corpus aggregate
report describe historical transfer experiments; they are not predictions on
the held-out Amazon sample. Rebuilding the candidate requires restoring the
approved source corpus and splits. These are product decisions, not model
predictions. The candidate remains unserved until eligible held-out evaluation,
calibration, and the per-language acceptance gate are complete.
