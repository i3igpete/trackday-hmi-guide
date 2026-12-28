# Trackday HMI Guide

Evidence-backed trackday telemetry HMI guide, including literature reviews, competitive analysis, and interactive 1280 × 480 mockups.

## Contents

- **[TRACKDAY_GAUGE_HUMAN_FACTORS.md](TRACKDAY_GAUGE_HUMAN_FACTORS.md)** — **17** scannable **Design Principles** (each with *Source reasoning* and *iDrive implementation*; inline **`BAD` vs `GOOD` SVG diagrams** for `p01`–`p16`), MIL-STD-1472H & FAA HF-STD-001B character-height reference, SAE J1757-1 parked-car optical validation checklist, unified `Warn`/`Critical` threshold table, and a **13 aftermarket + 7 OEM competitive review matrix** (including cluster-duplication audit, `kchan438/supralink` with extracted screenshots, Mercedes-AMG, Porsche 718, Ferrari-style dual-axis cross, Koenigsegg, Nissan GT-R R35 MFD, Ford Mustang S650, and Chevrolet Corvette C8).
- **[`previews/trackday-gauges.html`](previews/trackday-gauges.html)** (**[Live interactive demo](https://i3igpete.github.io/trackday-hmi-guide/previews/trackday-gauges.html)**) — Standalone chrome-free `1280 × 480` **Trackday all-in-one** mockup with uniform **`100–300°F`** temp bars (`40 × 5°F` segments), **5 gauge styles** (*Solid bar*, *Segmented bar + ticks*, *Semicircle fill + ticks*, *Semicircle chevron + ticks*, *Semicircle + rectangular orange needle*), mutually exclusive **Scale labels** (*Endpoints only*, *Major ticks ≥16 px*, *Warn / Crit boundaries*), **3 unified `1.5 g` neutral-ring G layouts** (*Clean rings*, *Cardinal peaks (Porsche/AMG/C8)*, *Dual-axis bar cross (Ferrari-style)*), **4 G-tracer styles** (*Line*, *Fading dots*, *Swept ribbon*, *Area slice decaying wedge*), variable persistence (`0.5 s`, `2 s`, `5 s` default, `10 s`, `12 s`), 4th-tile switch (`Oil Pressure` vs. `Diff Temp`), and `Warmup` / `Operating` / `Warn & Critical` / `Stale` / `No data` states.
- **[`previews/principles/`](previews/principles)** — 16 lightweight inline SVGs (`p01`–`p16`) comparing bad and good patterns.
- **[`tokens.json`](tokens.json)** — Machine-readable single source of truth for palette hex tokens, `Warn` / `Critical` starting thresholds, and G-meter `0.90 g` / `1.00 g` reference boundaries.
- **[SIGNAL_SOURCE_CATALOG.md](SIGNAL_SOURCE_CATALOG.md)** — Reference inventory of SupraLink diagnostic/CDS/Vehicle-service sources, cross-project alignments, and open evidence gaps (e.g., `DME 4436` abs-vs-gauge check).

## Key References

- **Liu & Shen (2025)** — timed dashboard reading form study (*Frontiers in Psychology*, 16:1635951)
- **NHTSA DOT HS 812 360 (2016)** — driver-vehicle interface guidance
- **MIL-STD-1472H §§5.17.18.2 / 5.17.18.6** — visual-angle character sizing
- **Wickens & Carswell (1995)** — Proximity Compatibility Principle (*Human Factors*, 37(3), 473–494)
- **SAE J1757-1 (AUG2021 PropDft)** — vehicular display optical metrology & high-ambient contrast
- **FAA HF-STD-001B (§5.6)** — Computer-Human Interface criteria (update throttling, scale/axis integrity, achromatic-first coding, exception-based status, contrast & non-blinking text)

## Disclaimer

This repository contains **design research and illustrative mockups only**. It is **not** production UI artwork, a safety certification, a compliance assessment, or vehicle-validated engine limits. Always verify thresholds against your vehicle, oil viscosity, sensors, and cooling system, and keep all display configuration parked-only.

Third-party screenshots referenced in the guide are linked from their public repositories rather than copied here. No copyrighted standards or journal PDFs are redistributed in this repo.

## Licensing

This repository uses a **dual license** so documentation remains open while apps can freely adopt UI code and tokens:

- **Documentation & diagrams** (`*.md`, `previews/principles/*.svg`): **[CC BY-SA 4.0](LICENSE-DOCS)**
- **Mockup code & data tokens** (`previews/trackday-gauges.html`, `tokens.json`): **[MIT](LICENSE-CODE)**

See [CONTRIBUTING.md](CONTRIBUTING.md) if you want to submit new studies, vehicle optical test photos, or mockup improvements.
