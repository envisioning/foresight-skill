---
name: signal-charts
description: Discover, date, source-trace, and redesign high-signal charts into Envisioning house-style SVGs backed by clean CSV data and linked primary sources.
---

# Signal Charts Skill

Turn chart roundups, research reports, and saved chart folders into a curated, versioned repository of Envisioning house-style SVGs backed by clean tabular data and linked primary sources.

## Repository Layout

All curated charts live in `research/charts/`:

```text
research/charts/
  sources.yaml              # Recurring watchlist + local inbox/
  registry.json             # Auto-generated index sorted by recency
  index.html                # Visual gallery sorted by recency
  inbox/                    # Drop saved chart images, URLs, or bookmark exports here
  renderer/
    render.mjs              # Deterministic data -> Envisioning house-style SVG
  items/
    <YYYY-MM>-<slug>/
      meta.yaml             # Provenance, dates, fair-use attribution, Signals tags
      data.csv              # Clean tabular data (source of truth)
      chart.config.json     # Chart type, axes, series styling, annotations
      chart.svg             # Generated standalone SVG
```

## Workflow (5 Stages)

### 1. Intake & Editorial Scope ("Our World in Data for Tech & AI")
- **Scope:** Envisioning is international and technology-focused. Prioritize **global** datasets on AI, compute, energy/data centers, robotics, biotech, software economics, and cross-country technology adoption.
- **Reject US-centric domestic macro/politics/housing** (e.g., US homebuyer age, US trust in government, general US payrolls) unless it measures a direct frontier-technology shift.
- **Backlog mode:** Read any files, images, or URL lists dropped into `content/charts/inbox/` or iCloud `AI Facts`.
- **Recurring scan mode:** Check the watchlist in `content/charts/sources.yaml` (Our World in Data, Epoch AI, Stanford HAI AI Index, IEA Energy & AI, OECD AI Observatory, IFR Robotics, Anthropic Research, etc.).
- Deduplicate against `content/charts/registry.json` by primary source URL and metric before ingesting.

### 2. Source-Trace, Corroborate & Date (Mandatory Gate)
- **Never republish unverified graphs.** Every chart must pass the **Corroboration Gate** before publishing:
  1. **Primary source reachability (ADR-0050):** Resolve and verify the exact primary paper, report, or dataset URL (not a generic homepage).
  2. **Fact & number corroboration:** Check the headline claim and key figures against the primary source (and, where possible, a second independent source). Flag methodology caveats (e.g., single-company telemetry, working paper, small sample).
  3. **Verification status:** Record `verification.status` (`corroborated` | `provisional` | `rejected`), `verification.corroborating_sources`, `verification.caveats`, and `verification.verified_at` in `meta.yaml`. Only `corroborated` charts publish to `envisioning.com/charts` and `/mcp`.
- Record **both** dates in `meta.yaml`:
  - `dates.data_start` / `dates.data_end` (actual observation window)
  - `dates.source_published` (when the primary source published)
  - `dates.discovered_at` / `dates.ingested_at`
- Sort and index charts by recency (`data_end`, then `source_published`).
- Reject any chart whose primary source cannot be located or whose numbers contradict the underlying dataset.

### 3. Extract & Verify Data
- **Priority 1:** Download the primary CSV/JSON/API dataset (`extraction.method: primary_dataset`).
- **Priority 2:** Transcribe tables from the primary paper/report (`transcribed_table`).
- **Priority 3:** Digitize values from the chart image (`digitized_from_image`) and note `Values digitized from source graphic` in the chart footnote.
- Save clean, tidy tabular data to `data.csv`. Verify axis bounds, units, and totals.

### 4. Render House-Style SVG (Data-as-Code)
- Write `chart.config.json` specifying `type` (`line`, `stacked-bar`, `bar`, `horizontal-bar`, `scatter`, or `small-multiples`), series colors, scale (`linear` or `log`), reference lines, and callouts.
- **Projections & forecasts (mandatory):** Whenever a chart includes projected/estimated future values, set `projectionStart` (the first forecast x-axis value) and `projectionLabel` (`PROJECTION · AS OF <MON YYYY>` matching `dates.source_published`). The renderer automatically shades the forecast zone, draws a vertical dashed "as of" boundary line, and styles forecast lines/bars as dashed/outlined.
- Run:
  ```bash
  node /Users/mz/Dev/Envisioning/research/charts/renderer/render.mjs
  ```
- This deterministically regenerates `chart.svg` for every item, rebuilds `registry.json` (sorted by recency), and rebuilds `index.html`.

### 5. Signal Synthesis, Ontology Binding & Attribution (Fair Use)
- **Signals Ontology binding:** Every chart is a quantitative evidence artifact for the broader **Signals** collection, not a standalone graphic:
  - Bind `signals.tech_ids` to canonical IDs from Envisioning's 1,599-technology registry (`tech-registry.json`), never ad-hoc free-text names.
  - Tag `signals.ontology_layers` (`L1` Strategic Intent, `L2` Human & Governance, `L3` Capabilities & Offerings, `L4` Resources/Systems/Tech, `L5` Customers & Revenue, `L6` Market & Ecosystem).
  - Link `signals.signal_refs` and `signals.implication_refs` when a chart provides empirical backing for an active Signal brief, Hindsight forecast, or org-specific implication.
  - Stage new recurring-scan hits for human triage (`Accept` / `Edit` / `Dismiss`) consistent with `signals-ontology` (`proposals/` + `rejections.jsonl`).
- Write a 1–2 sentence Envisioning-voice `takeaway` in `meta.yaml` explaining *why this matters* for Signals. Never use em-dashes (`—`) in titles, subtitles, takeaways, or footnotes.
- **Fair use rule:** Facts and underlying data are not copyrightable; creative presentation is. Always re-plot from data into Envisioning house style, write original framing, and credit **both** the primary data source (ADR-0050 reachability-checked) and the discovery/curated source in the SVG footer and `meta.yaml`.
