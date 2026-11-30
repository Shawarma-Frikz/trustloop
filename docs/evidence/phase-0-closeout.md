# Phase 0 closeout checklist

**Gate status: OPEN — local engineering work is substantially complete, but the
formal exit conditions have not all been met.** Phase 1 code exists because
implementation proceeded before the Phase 0 checks were closed. That code does
not retroactively satisfy those checks. Do not report M1 (“Frozen”) as reached
until every required exit item has valid evidence.

The remaining blockers are valid independent calibration and adjudication, a
compatible eligible labeled evaluation set and model result for each language,
accountable risk owners and a risk review, a green hosted pull-request CI run,
and a recorded project gate review. The live Amazon spike is a recorded no-go
with a fixture fallback; it is not a passing live-site validation. Automated
work cannot be represented as independent annotation or project-owner
acceptance.

| Exit item | Status | Evidence / remaining work |
|---|---|---|
| Monorepo and three component skeletons | Present; builds passed | `backend/`, `scoring-service/`, `extension/`, `contracts/v1/`; backend Maven verify and extension build passed. |
| Course backend package layout | Present | Spring sources use `com.trustloop.api`; compare with the course specification if it names a different package. |
| Contract v1 and shared fixtures | Present; tests passed | Backend and extension contract tests passed; standalone `contracts/tests/test_contract.py` passed. |
| Dataset licenses, codebook, sample plan, and frozen gates | Written; calibration pending | Prepared English/French items are invented examples and are not empirical reviews. The local annotator sheets are blank. A web search found no directly compatible, already-labeled English/French review-authenticity corpus matching codebook v1.1; see the language-support decision. MARC has real Amazon reviews but sentiment/star labels, while DecOp is a deception corpus whose labels/domains are not established as equivalent to this codebook. No kappa or calibration pass is claimed. |
| Approved corpus acquisition and hash | Complete | The approved Ott 2011 archive is acquired and hash-pinned in the dataset manifest; the raw archive remains outside version control. See [dataset closeout](../dataset/README.md). |
| Amazon feasibility decision | No-go; fixture fallback recorded | See [Amazon spike evidence](spike-amazon.md). The spike is documented, but live extraction was not validated. Synthetic fixtures support development only. If the course requires live-site scanning, get professor approval for an alternate site and run a new spike. |
| Graphic charter and Figma prompt | Repository artifacts present | See [`docs/design/`](../design/README.md) and decision D20. Record a waiver only if a required artifact is not accepted for the course. |
| Test harness and pull-request CI | Local checks partially passed; hosted PR result failed | On 2026-11-29, backend `mvn -B verify` passed (23 tests); extension typecheck and tests passed (55 tests across 7 files); contracts passed (1 test); scoring-service tests excluding the ASGI module passed (43 tests), and targeted manifest tests passed (12 tests). Full scoring-service pytest hangs in this Windows Python 3.14 environment during ASGI event-loop socketpair setup. Standard extension build is blocked by a OneDrive `dist` reparse point; a temporary-output bundle build succeeded. Latest hosted `phase-0-harness` run inspected (run `42772489465`, main SHA `635e6f0a64078abc9c65dca61931164cb81d8b11`) failed in scoring-service. The local missing-archive CI condition was fixed, but a new hosted green pull-request run is not available yet. |
| Risk review and high-impact owners | Open | The register is in `docs/delivery-plan.md`. No accountable project risk owners or project-level risk acceptance were invented. |
| Data flow and score meaning explained | Technical explanation available; review unrecorded | Architecture documents describe transient text processing and that the score concerns text-pattern likelihood, not truth or real-world prevalence. No team review or sign-off is claimed. |
| Phase 0 gate review and decision | Open | The evidence does not justify a Phase 0 pass. Do not mark M1 reached. |

## Exact closeout sequence

1. Obtain or construct a legitimate evaluation source whose labels and sampling frame are compatible with codebook v1.1, with lawful use for this project. Current web alternatives do not directly meet that requirement.
2. Complete independent calibration and adjudication for both languages, then independently label the frozen in-domain evaluation samples. Record per-language metrics and apply the already frozen gates. Until then both production language decisions remain `UNKNOWN`.
3. Resolve the environment-specific scoring ASGI test hang and obtain a green hosted pull-request CI run.
4. Have accountable project owners accept the high-impact risks and record the project gate review. Automated review can prepare material but cannot truthfully claim owner acceptance.
5. Recheck all exit rows and record the gate decision. Only then change this status to **CLOSED** and mark M1 reached.

The failed live Amazon spike does not become a pass through this sequence: retain the no-go and fixture-fallback limitation. If live-site scanning is a course requirement, resolve that separately with professor approval and a new passing spike before claiming dependable live extraction.

## Historical local harness results (2026-10-30)

| Command | Result |
|---|---|
| Extension `npm run typecheck` | Passed |
| Extension `npm test` | Passed: 30 tests across 3 files |
| Extension `npm run build` | Passed |
| Backend `mvn -B verify` | Passed: 5 tests, no failures |
| Scoring service `python -m pytest -q` | Passed: 27 tests (one upstream deprecation warning) |
| Contract `python -m pytest -q` | Passed: 1 test, using the existing scoring-service virtualenv's Python and installed `jsonschema` dependency |

CI is configured to run these four suites on pull requests and pushes to `main`.
The local results above are historical local evidence, not hosted CI evidence.
Confirm and record a green pull-request workflow before treating hosted CI as
verified.
