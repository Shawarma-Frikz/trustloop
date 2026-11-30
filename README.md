# TrustLoop

Browser-extension analysis of review text on a supported product-review page.

## What it is — and is not

Estimates whether review text looks organic or manipulated, one review at a time.
It does not verify purchases, identify reviewers, prove fraud, or rate products.

## Components

| Path | Role |
|---|---|
| `extension/` | Manifest V3 browser extension and page adapters |
| `backend/` | Spring Boot public API |
| `scoring-service/` | Python model service, internal only |
| `contracts/v1/` | Frozen request/response schemas and fixtures |
| `docs/` | Product, model, architecture, delivery baseline, design |

## Local run

1. Scoring service — see `scoring-service/README.md`
2. Backend — see `backend/README.md`
3. Extension — load `extension/dist` unpacked in Chrome

## Test harness

Run the complete checks for the current project state from the repository root in PowerShell (Python 3.12+, JDK 21+, Maven 3.9+, and Node 24+):

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\test-project.ps1
```

This rebuilds the dataset splits, baseline candidate, calibration/evaluation
report, and local experimental artifact bundle, then runs all four component suites. The
binary bundle is ignored by Git because of the source corpus licence. The original Phase 0-only harness remains at
`scripts/test-phase0.ps1`. CI runs the component suites on every pull request and
on pushes to `main` via
`.github/workflows/phase-0-harness.yml`. The runner stops at the first failing
command.

## Status

**Current gate: Phase 0 is OPEN.** Phase 1 implementation work has started and is substantially present, but that does not mean the Phase 0 exit gate has passed or that Phase 1 is complete. The roadmap is gate-based: a phase advances only when its exit evidence is complete and reviewed.

The remaining Phase 0 closeout items are: two independent annotators complete the English and French calibration batches and record a separate Cohen's kappa (at least 0.60) and adjudication for each language; named owners are assigned to high-impact risks and the risk register is reviewed; a pull-request CI run is confirmed green; and the team completes and records the phase review, including its explanation of the data flow and score meaning. The approved corpus archive has already been acquired and its hash pinned; do not treat that as still pending.

The live Amazon feasibility spike was a **no-go** in the tested unsigned session. The recorded synthetic-fixture fallback supports local development, but it does not establish dependable live Amazon extraction. To move model evaluation forward, local English (250) and French (175) review-body sheets have been prepared from the academic-use MARC corpus; both still need calibrated independent human labels. The current production model decision remains **`UNKNOWN` for both languages**: the English hotel-corpus candidate has no completed in-domain gate, and French has no separately trained candidate. Neither language returns a numeric model score. See the [language decision record](docs/evidence/model-decision-v1.md) and [active sample plan](docs/dataset/sample-plan-v1.2.md).

**Next gate:** close Phase 0 using the checklist before describing the project as having passed M1 (“Frozen”). Then track Phase 1 against its own exit condition; the existing code is evidence of work in progress, not proof that its end-to-end, model, privacy, performance, and test requirements are all complete. See the [Phase 0 closeout checklist](docs/evidence/phase-0-closeout.md), [dataset closeout](docs/dataset/README.md), [Amazon spike evidence](docs/evidence/spike-amazon.md), and [delivery plan](docs/delivery-plan.md).

## Documentation

Start at `docs/README.md`.
The build roadmap is `docs/playbook/TrustLoop-Complete-Build-Playbook-v1.0.pdf`.
Phase gates are in `docs/delivery-plan.md`.
The visual system is `docs/design/TrustLoop-Graphic-Charter-v1.0.pdf`.
