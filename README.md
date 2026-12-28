# Trackday HMI Guide

Evidence-backed trackday telemetry HMI guide, including literature reviews, competitive analysis, and interactive 1280 × 480 mockups.

## Contents

- **[TRACKDAY_GAUGE_HUMAN_FACTORS.md](TRACKDAY_GAUGE_HUMAN_FACTORS.md)** — 12 scannable **Design Principles** (each with *Source reasoning*, *iDrive implementation*, and an inline **`BAD` vs `GOOD` SVG diagram**), MIL-STD-1472H character-height table, SAE J1757-1 parked-car optical validation checklist, and a **12 aftermarket + 7 OEM competitive review matrix** (including Mercedes-AMG, Porsche 718, Ferrari-style dual-axis cross, Koenigsegg, Nissan GT-R R35 MFD, Ford Mustang S650, and Chevrolet Corvette C8).
- **[`previews/trackday-gauges.html`](previews/trackday-gauges.html)** (**[Live interactive demo](https://i3igpete.github.io/trackday-hmi-guide/previews/trackday-gauges.html)**) — Standalone `1280 × 480` **Trackday all-in-one** mockup with **5 gauge styles** (*Solid bar*, *Segmented bar + ticks*, *Semicircle fill + ticks*, *Semicircle chevron + ticks*, *Semicircle + analog needle*), mutually exclusive **Scale labels** (*Endpoints only*, *Major ticks ≥16 px*, *Warn / Crit boundaries*), **3 G layouts** (*Clean rings*, *Cardinal peaks (Porsche/AMG/C8)*, *Dual-axis bar cross (Ferrari-style)*), **5 G-tracer styles** (*Line*, *Fading dots*, *Swept ribbon*, *Peak envelope + dots*, *Area slice decaying wedge*), variable persistence, 4th-tile switch (`Oil Pressure` vs. `Diff Temp`), and `Warmup` / `Operating` / `Warn & Critical` / `Stale` / `No data` states.
- **[`previews/principles/`](previews/principles)** — 12 lightweight inline SVGs (`p01`–`p12`) comparing bad and good patterns.
- **[`tokens.json`](tokens.json)** — Machine-readable single source of truth for palette hex tokens, `Warn` / `Critical` starting thresholds, and G-meter `0.90 g` / `1.00 g` reference boundaries.
- **[SIGNAL_SOURCE_CATALOG.md](SIGNAL_SOURCE_CATALOG.md)** — Reference inventory of SupraLink diagnostic/CDS/Vehicle-service sources, cross-project alignments, and open evidence gaps (e.g., `DME 4436` abs-vs-gauge check).

## Key References

- **Liu & Shen (2025)** — timed dashboard reading form study (*Frontiers in Psychology*, 16:1635951)
- **NHTSA DOT HS 812 360 (2016)** — driver-vehicle interface guidance
- **MIL-STD-1472H §§5.17.18.2 / 5.17.18.6** — visual-angle character sizing
- **Wickens & Carswell (1995)** — Proximity Compatibility Principle (*Human Factors*, 37(3), 473–494)
- **SAE J1757-1 (AUG2021 PropDft)** — vehicular display optical metrology & high-ambient contrast

## Disclaimer

This repository contains **design research and illustrative mockups only**. It is **not** production UI artwork, a safety certification, a compliance assessment, or vehicle-validated engine limits. Always verify thresholds against your vehicle, oil viscosity, sensors, and cooling system, and keep all display configuration parked-only.

Third-party screenshots referenced in the guide are linked from their public repositories rather than copied here. No copyrighted standards or journal PDFs are redistributed in this repo.

## Licensing

This repository uses a **dual license** so documentation remains open while apps can freely adopt UI code and tokens:

- **Documentation & diagrams** (`*.md`, `previews/principles/*.svg`): **[CC BY-SA 4.0](LICENSE-DOCS)**
- **Mockup code & data tokens** (`previews/trackday-gauges.html`, `tokens.json`): **[MIT](LICENSE-CODE)**

See [CONTRIBUTING.md](CONTRIBUTING.md) if you want to submit new studies, vehicle optical test photos, or mockup improvements.
