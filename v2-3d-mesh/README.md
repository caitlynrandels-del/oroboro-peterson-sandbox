# v2 — 3-D NaCl polarity mesh

Addendum to the v1 consolidation. This pass built a 3-D lattice (east / north from the map, vertical axis as time, arranged in a salt-crystal pattern) and ran the existing polarity-mesh charge rule on it.

**Speculative modeling only. No conclusions about guilt or innocence. A habeas denial is not a finding of guilt.**

The stock Oroboro mesh code defines charges and connections, not 3-D geographic positions. The lattice layout was constructed for this modeling run. Positions are only as precise as the public location descriptions used as inputs.

## Report

- `Oroboro_3D_Mesh_Addendum_2026-11-28.md` and `.html`
- `pdf-pages/view.html` — SVG page images of the 7-page addendum (PDF binary not stored; connector is text-only)

The same addendum is also section 11 of the 44-page v1 state summary.

## Scripts

- `scripts/mesh3d.py` — 3-D lattice and mesh construction
- `scripts/analyze3d.py` — analysis of frustrated edges, loops, and clusters
- `scripts/make_3d_figs.py` — figures
- `scripts/addendum3d.py`, `scripts/build_3d_addendum.py` — addendum text / build

## Data and figures

- `data/peterson_3d_analysis.json`, `data/peterson_3d_result.json`
- `maps/` — SVG-wrapped figures and `view.html`

This pass did not resolve new disputes and did not add new conflicts beyond those already visible in v1. The two open knots (drift claims; cement-debris accounts) appear as neighboring or looped cells in the lattice.
