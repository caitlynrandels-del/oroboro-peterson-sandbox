# v1 — consolidation (pass 1 and overlay pass 2)

First consolidation of the public Scott Peterson material under the Oroboro hub: trial evidence, later scientific claims, Amber Frey phone and recording evidence, and boat / trailer / tarp / vehicle details.

**Speculative modeling only. No conclusions about guilt or innocence. A habeas denial is not a finding of guilt.**

## Report

- `Oroboro_State_Summary_2026-11-28.md` and `.html` — full report
- `style.css` — styles for the HTML
- `pdf-pages/view.html` — SVG page images of the report

**About the PDF:** the file at this path is the current 44-page report. It was rebuilt after the first pass to add section 11, the 3-D mesh write-up. The original PDF binary is not in this repository (the GitHub connector is text-only). The Markdown / HTML sources and the `pdftocairo -svg` page images are what you can open here.

## Scripts

Copied from the local first-pass materials, unchanged:

- `scripts/peterson_pass.py` — recursive pass over the claim nodes
- `scripts/nodes_p.py`, `scripts/edges_p.py` — node register and signed edges
- `scripts/overlay_p.py` — overlay pass
- `scripts/compare_passes.py` — pass 1 vs pass 2 comparison
- `scripts/make_geo_map.py`, `scripts/make_hub_map.py`, `scripts/make_overlay_maps.py` — map figures
- `scripts/verify_quotes.py`, `scripts/relay_driver.js` — quote check and relay pipeline driver
- `build_report.py` — report builder (in this folder)

These scripts import Oroboro components from other local checkouts (for example `oro_native`, `oroboro-relay`). They are archived here as used; they are not a runnable bundle by themselves, and no existing repository was changed to make them so.

## Data and maps

- `data/peterson_pass_result.json`, `data/peterson_pass2_result.json`, `data/pass_comparison.json` — pass outputs
- `data/geo_measurements.json`, `data/overlay_measurements.json`
- `data/osm_coast.json` — OpenStreetMap coastline extract (see root [SOURCES.md](../SOURCES.md); © OpenStreetMap contributors, ODbL)
- `maps/` — Bay map, hub map, and overlay figures, stored as SVG wrappers around the original PNGs, plus `view.html`

## Not included

- The local `sources/` folder of downloaded court and news PDFs (~102 MB). URLs are in [SOURCES.md](../SOURCES.md).
- `__pycache__` and other runtime artifacts
- Census TIGER zip binaries (linked in SOURCES.md)
