# v4 — current sandbox run

Current method. All publicly listed variables from the case were placed in one sandbox together. The full concurrent Oroboro pipeline ran on a shared state, with no forced order, so that clusters, locks, drifts, and residual contradictions could emerge from the systems themselves.

**Speculative modeling only. No conclusions about guilt or innocence. A habeas denial is not a finding of guilt.**

This supersedes the stopped v3 path-trace and is the version to read first.

## Report

- `Oroboro_Peterson_Sandbox_2026-11-28.md` and `.html`
- `sandbox.css`
- `build_report.py`
- `pdf-pages/view.html` — SVG page images of the 28-page report (PDF binary not stored; connector is text-only)

## Scripts

- `scripts/sandbox.py` — concurrent pipeline over the shared state
- `scripts/relations.py` — relations derived from shared objects, places, times, and sources
- `scripts/added_nodes.py`, `scripts/verify_added.py` — added variables and a check script
- `scripts/runs.py` — run matrix (seeds, cold / warm starts)
- `scripts/analyze.py` — cluster / lock / drift / contradiction analysis
- `scripts/recurse.py` — recombination / observable-equivalence pass
- `scripts/make_figs.py` — figures

A private shared-conversation notes file (`grok_share_method.md`) was excluded and is not in this repository.

## Data and figures

- `data/sandbox_analysis.json` — analysis of the run matrix
- `data/sandbox_recursion.json` — recombination / equivalence results
- `data/sandbox_runs/` — full run-matrix output, split into 10 shards (`part-01.json` … `part-10.json`) plus `index.json`. The original single 6.99 MB `sandbox_runs.json` exceeded the GitHub connector payload limit (HTTP 413) and is not stored as one file. A short README in that folder shows how to merge the shards. The local original was not changed.
- `figs/` — SVG-wrapped figures and `view.html`

## Reading the result

The reports describe what stuck together across runs, which source-stated disputes locked, what drifted behind the Oasis gate or into the sponge, and which contradictions remained under delta reconciliation. Surviving hypothesis classes, if any, are treated as consistent combinations of unresolved knots, not as a verdict. No side of the court record is named as true.
