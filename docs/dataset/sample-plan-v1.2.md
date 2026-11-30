# Held-out manual evaluation sample - plan v1.2

**Frozen:** 2026-11-29, before review bodies were inspected or annotator labels
were collected. This version replaces the v1.1 live-page sampling frame because
the authorized anonymous Amazon spike found no accessible review bodies. The
metric thresholds are unchanged; `scoring-service/evaluation/gate-v2.json` binds
those thresholds to this revised sample frame. Do not evaluate or change the
thresholds after seeing labels.

## Purpose and scope

This is the primary per-language held-out manual evaluation for the TrustLoop
text-pattern model. It uses the English and French test partitions of the
Multilingual Amazon Reviews Corpus (MARC; Keung et al., 2020), an archived Amazon
product-review corpus collected 2015-11-01 through 2019-11-01. The official AWS
hosting is deprecated; the local files were obtained from a Hugging Face mirror
of the corpus. Amazon's original terms permit academic research only, prohibit
resale, republication, and commercial use, and prohibit linking reviews to
personal information or attempting to identify authors. Use only for this
coursework, keep all review text local and ignored by Git, and do not redistribute
the sample or quote reviews in project materials.

This sample evaluates review text from the stated historical corpus frame. It
does not establish current Amazon prevalence, live-page extraction quality, or
coverage of all Amazon products. Product IDs are used only as page-cluster keys
for sampling and confidence intervals; they are replaced with opaque local IDs
before annotators see the sheets.

The sample is evaluation-only. It must never be used for training, feature
selection, threshold tuning, or model calibration. The corpus's star ratings,
review titles, reviewer IDs, and source review IDs are excluded from sampling
signals and annotation files. Human labels are based on review body text only.

## Frozen frame and selection

- Source: MARC `test` partition only, English (`en`) and French (`fr`).
- Product categories fixed before body inspection: `beauty`, `electronics`,
  `home`, and `kitchen` in both languages.
- The sampling frame is every product group in those categories in each selected
  language's test partition. The corpus row order is preserved as the input order.
- Eligibility: `review_body` contains at least 20 whitespace-delimited words.
  Apply NFKC and collapse whitespace for counting; retain the original body text
  for annotation. Do not inspect semantics to decide eligibility.
- Use Python's `random.Random(20261129)` to shuffle eligible row positions
  without replacement, processing groups in fixed order: English then French;
  within each language: beauty, electronics, home, kitchen. Select subject to the quotas
  below, with no product page contributing more than 25% of that language's
  complete sample. Require at least three distinct product groups in every
  category. Do not use rating, reviewer, title, corpus label, or model output to
  select or order items.
- Target sizes and fixed category quotas:

| Language | beauty | electronics | home | kitchen | Total |
|---|---:|---:|---:|---:|---:|
| English | 63 | 63 | 62 | 62 | 250 |
| French | 44 | 44 | 44 | 43 | 175 |

If a category cannot meet its quota under the page cap and three-product minimum,
do not substitute a category or change the seed after inspecting review text.
Record the shortfall and leave that language's gate inconclusive. `uncertain`
labels remain in the selected sample and are excluded from binary gate metrics;
report their count and the resulting binary denominators. Keep natural label
balance. If fewer than 200 English or 150 French items receive adjudicated binary
labels, that language's gate is inconclusive and its production decision remains
`UNKNOWN` or validated `SIGNALS_ONLY`.

## Annotation and gate procedure

Before annotators see these reviews, complete the two-annotator invented-text
calibration for that language and meet the codebook's separate kappa threshold.
Then two annotators independently label every review body using codebook v1.1,
blind to each other's work, source category, star rating, reviewer identity, and
model outputs. Compute three-label Cohen's kappa separately by language. Each
language requires kappa >= 0.60; adjudicate every disagreement in a third pass.
If calibration agreement fails, stop and repeat calibration on a fresh batch
before opening the evaluation sheets.

Evaluate each language independently using the unchanged thresholds and metrics
in `gate-v2.json`, including 95% page-cluster confidence intervals, AUROC, AUPRC,
F1, ECE, Brier score, explanation stability, determinism, and reference latency.
The sample can result in a gate failure or an inconclusive result; do not redraw
or supplement it based on observed labels or model performance. `MODEL` is
permitted only after that language passes every required gate. Otherwise use
`SIGNALS_ONLY` only if its descriptive signals have been validated, else
`UNKNOWN`.

## Local data and evidence

The review text, annotation sheets, opaque-ID mapping, and source product mapping
stay under ignored `data/eval/manual-heldout-en/` and
`data/eval/manual-heldout-fr/`. Never add them to version control. Keep source
archive hashes, selected row counts, page-cluster counts, seed, per-category
eligibility/sample counts, collection date, and annotation agreement in local
provenance; commit only aggregate counts and gate metrics, with no review text,
review IDs, reviewer IDs, product IDs, or page URLs.

## Source reference

Keung, Phillip, Yichao Lu, György Szarvas, and Noah A. Smith. 2020. “The
Multilingual Amazon Reviews Corpus.” EMNLP 2020. The source corpus description
and current availability status are listed by [AWS Open Data Registry](https://registry.opendata.aws/amazon-reviews-ml/);
the source's [academic-research-only license](https://github.com/awslabs/open-data-docs/blob/main/docs/amazon-reviews-ml/license.txt)
governs local use. Dataset description and citation: [ACL Anthology](https://aclanthology.org/2020.emnlp-main.369/).
