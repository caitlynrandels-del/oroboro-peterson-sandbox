# oroboro-peterson-sandbox

Speculative armchair Oroboro sandbox run on public Scott Peterson case material (2004 trial evidence, later scientific claims, Amber Frey phone and recording evidence, boat / trailer / tarp / vehicle details, and a 3-D mesh). The work applies the Oroboro hub — Genesis, Nexus, Transcriber, Dictator, Levy, Oasis, the NaCl polarity mesh, PrinciplesGate, AdaptOrDie, delta reconciliation, damper / homeostasis, and the sponge — to sourced public records.

**Speculative modeling only. No conclusions about guilt or innocence. A habeas denial is not a finding of guilt.**

This is a new, standalone repository. It does not modify any existing Oroboro code or repository.

## Related repositories

- Main Oroboro repository: [caitlynrandels-del/Oroboro](https://github.com/caitlynrandels-del/Oroboro)
- Unified system index: [caitlynrandels-del/Oroboro-Unified-System](https://github.com/caitlynrandels-del/Oroboro-Unified-System)
- Relay pipeline used by some runs: [caitlynrandels-del/oroboro-relay](https://github.com/caitlynrandels-del/oroboro-relay)

## Version history

| Folder | What it is |
| --- | --- |
| [v1-consolidation/](v1-consolidation/) | First consolidation: pass 1 and overlay pass 2 on the public record, Bay and hub maps, and the state-summary report. The report PDF (shown here as SVG page images) is the current 44-page file, rebuilt to include the 3-D mesh section. |
| [v2-3d-mesh/](v2-3d-mesh/) | 3-D NaCl polarity-mesh addendum: mesh scripts, analysis JSON, and figures placing claims on a spatial/temporal lattice. |
| [v3-path-trace-3d-topo-INCOMPLETE/](v3-path-trace-3d-topo-INCOMPLETE/) | Path-tracing run on real NOAA / USGS topography. **Stopped by the user before completion.** Archived only as a halted version, not the current method. |
| [v4-sandbox-current/](v4-sandbox-current/) | Current method: all public variables entered one sandbox together; the full concurrent Oroboro pipeline ran on a shared state. This is the version to read first. |

## How to read the reports

The connected GitHub interface stores text only, so original PDF binaries and PNG figures are not in this repository.

- Each version folder has the Markdown and HTML sources of its report.
- `pdf-pages/view.html` is a page-image viewer. Each page was converted with `pdftocairo -svg`.
- Map and figure PNGs were wrapped as SVG files with an embedded base64 PNG (the pixels were not vector-traced). Each maps or figs folder also has a `view.html` gallery.

## Sources

Court opinions, orders, exhibits, news reports, and open map / bathymetry data are **linked, not rehosted.** See [SOURCES.md](SOURCES.md). Downloaded court and news PDFs and raw DEM rasters are excluded.

## Scope and limits

- Publicly available material only.
- Advocacy-hosted copies of records are flagged in SOURCES.md and in the report appendices.
- The 3-D lattice positions used in v2 were constructed for this modeling run; the stock Oroboro mesh code defines charges and connections, not geographic coordinates.
- v3 was stopped and should not be treated as a finished path-trace.
- Nothing in this repository is a legal argument, a finding of fact, or a conclusion about guilt or innocence.
- The v4 run-matrix JSON is stored as shards under `v4-sandbox-current/data/sandbox_runs/` because the single 6.99 MB file exceeded the connector upload limit.

## Copyright / License
Copyright (c) 2026 Caitlyn Connor Randels. All rights reserved.

Viewing and interacting with the site at https://ccrandels.com/ is permitted. Copying, modifying, redistributing, or reusing the code, design, data, or concepts (including Oroboro, Orb logic, Unified System, and RMF) without written permission is prohibited.
