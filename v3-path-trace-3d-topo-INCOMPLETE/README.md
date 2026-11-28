# v3 — path trace on 3-D topography (INCOMPLETE)

**This version was stopped by the user before completion.** It is archived only so the partial work is not lost. Do not treat it as the current method. The current method is [v4-sandbox-current](../v4-sandbox-current/).

The user instructed that the path-tracing / 3-D topography work, and the GitHub repository planned for that version, be stopped immediately. No repository was created for it at that time. What exists here is whatever had already been written to disk (reports, scripts, figures, and point-sample / metadata files). Those outputs may look finished; the line of work was still halted by instruction.

**Speculative modeling only. No conclusions about guilt or innocence. A habeas denial is not a finding of guilt.**

## What is here

- `Oroboro_Peterson_PathTrace_3DTopo_2026-11-28.md` and `.html` — draft report that was on disk when the work was stopped
- `build_pathtrace.py` (also under `scripts/`) — report builder
- `scripts/topo_pass.py`, `scripts/topo_dem.py`, `scripts/make_topo_figs.py`
- `pdf-pages/view.html` — SVG page images of the draft PDF (binary not stored)
- `maps/` — SVG-wrapped figures and `view.html`
- `topo/` — catalog JSON, subset metadata, point samples, pass log, pass result, and a short NOAA metadata HTML page

## What is not here

- Raw DEM rasters larger than about 5 MB, including:
  - `ncei19_n38x00_w122x50_2022v1.tif` (~213 MB)
  - `cudem19_ex.tif` and `sfbay_navd88v2.tif` (~10 MB each)
- `cudem_subset.npy` (binary elevation subset; the connector is text-only). Subset metadata and point samples are kept.
- Downloaded court / news PDFs (see [SOURCES.md](../SOURCES.md))

Source URLs for the NOAA CUDEM tile, the NCEI and USGS ImageServers, OpenStreetMap, and Census TIGER water layers are listed in the root SOURCES.md.
