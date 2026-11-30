# Per-language support decision

**Decision date:** 2026-11-29  
**Status:** `UNKNOWN` for both languages; no language has passed its frozen gate.  
**Frozen acceptance criteria:** `scoring-service/evaluation/gate-v2.json`  
**Candidate evaluation frame:** MARC 2015–2019 held-out test partitions, selected under `docs/dataset/sample-plan-v1.2.md`

## Release decision

| Language | Release mode | Decision | Basis |
|---|---|---|---|
| English (`en`) | `UNKNOWN` | Do not serve `MODEL` or `SIGNALS_ONLY` | The hotel-review candidate has no eligible Amazon-domain gate result. Descriptive signals have no separate validation evidence. |
| French (`fr`) | `UNKNOWN` | Do not serve `MODEL` or `SIGNALS_ONLY` | There is no separately trained French candidate and no eligible French gate result. Descriptive signals have no separate validation evidence. |

This is not a measured gate failure. It means the evidence required to evaluate either language is not available. Thresholds were not changed after review-text selection.

## Source review

The internet search found no directly compatible, already-labeled English/French Amazon review-authenticity dataset whose labels are demonstrably equivalent to TrustLoop codebook v1.1.

- The Multilingual Amazon Reviews Corpus (MARC) provides real English and French Amazon reviews, but its published labels are star ratings/sentiment, not authenticity or manipulation labels. Its research-use terms also constrain local use; see [Amazon Science's corpus description](https://www.amazon.science/publications/the-multilingual-amazon-reviews-corpus) and the [official corpus paper](https://aclanthology.org/2020.emnlp-main.369/).
- DecOp is a published human-collected corpus of truthful and deceitful first-person opinions, with 5,000 examples across five domains and two languages. Its published binary truthful/deceitful task and sampling frame have not been shown to match TrustLoop's three-way text-pattern codebook or Amazon-review target; it is a candidate for a separately justified comparison, not a drop-in calibration set. See [the ACL Anthology paper](https://aclanthology.org/2020.lrec-1.178/).
- MAiDE-UP includes real human-written hotel reviews, but its paired fake-review class is AI-generated. It is unsuitable for a requirement to avoid AI-generated examples and is hotel-domain data. See [the NAACL Findings paper](https://aclanthology.org/2025.naacl-findings.88.pdf).
- Ott et al.'s Deceptive Opinion Spam Corpus is an established human-written deceptive/truthful hotel-review resource, but is English-only and hotel-domain, so it cannot by itself close bilingual Amazon-domain validation. See [the ACL Anthology paper](https://aclanthology.org/P11-1032/).

No found source can replace the planned independent calibration and eligible in-domain evaluation without changing the frozen task. No such substitution was made.

## Required evidence to reopen a MODEL decision

For each language separately: complete valid independent calibration; obtain an eligible labeled in-domain evaluation sample; run that language's candidate deterministically; calculate all frozen gate metrics and required confidence intervals; and record the outcome. A language that does not pass remains `UNKNOWN` unless `SIGNALS_ONLY` has its own validation. Never serve a `MODEL` score for a language that has not passed.
