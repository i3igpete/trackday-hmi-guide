# Trackday HMI Guide

Evidence-backed trackday telemetry HMI guide, including literature reviews, competitive analysis, and interactive 1280 × 480 mockups.

## Contents

- **[TRACKDAY_HMI_DESIGN_GUIDE.md](TRACKDAY_HMI_DESIGN_GUIDE.md)** — **20** scannable **Design Principles** (each with *Source reasoning* and *iDrive implementation*; inline **`BAD` vs `GOOD` SVG diagrams** for all 20 principles `p01`–`p20`), unified 4-column **Evidence and how far it applies** tables, MIL-STD-1472H / ISO 15008 / FAA HF-STD-001B character-height & contrast reference, SAE J1757-1 parked-car optical validation checklist, unified `Warn`/`Critical` threshold table (incl. `B58O1` ROM targets, HP Academy / ZF notes, and compact cross-platform oil-pressure table), and a **13 aftermarket + 9 OEM/avionics competitive review** mapped directly to `P1`–`P20`. *(Older links at `TRACKDAY_GAUGE_HUMAN_FACTORS.md` redirect here.)*
- **[`previews/trackday-gauges.html`](previews/trackday-gauges.html)** (**[Live interactive demo](https://i3igpete.github.io/trackday-hmi-guide/previews/trackday-gauges.html)**) — Standalone chrome-free `1280 × 480` **Trackday all-in-one** mockup with rectangular (`rx="0"`) uniform **`100–300°F`** temp bars (`40 × 5°F` segments), static **`Crit <35 · Warn <45 PSI`** Oil Pressure (`40 × 2.5 PSI` segments, muted gray **`IDLE`** `<2,000 RPM`, placed top-left beside the G-meter), **6 gauge styles** (*Solid bar*, *Segmented bar + ticks*, *Semicircle fill + ticks*, *Semicircle chevron + ticks*, *Semicircle + rectangular orange needle*, *Whisker bar + chevron*), **major scale ticks always on**, white tabular hero digits with bold `4 px` `Warn`/`Critical` borders, **3 unified `1.5 g` neutral-ring G layouts** (*Clean rings*, *Cardinal peaks (Porsche/AMG/C8)*, *Dual-axis bar cross (Ferrari-style)*) with neutral white/gray low-G (`≤0.90 g`), **4 G-tracer styles** (*Line*, *Fading dots*, *Swept ribbon*, *Area slice decaying wedge*), variable persistence (`0.5 s`, `2 s`, `5 s` default, `10 s`, `12 s`), and `On-track` / `Warmup` / `Idle` / `Warn & Critical` / `Stale` / `No data` states.
- **[`previews/principles/`](previews/principles)** — 20 lightweight inline SVGs (`p01`–`p20`) comparing bad and good patterns.
- **[`tokens.json`](tokens.json)** — Machine-readable single source of truth for palette hex tokens, `defaults`, `Warn` / `Critical` starting thresholds, `idleGateRpm`, `alertPolicy` (priority + hysteresis), and G-meter parameters.
- **[SIGNAL_SOURCE_CATALOG.md](SIGNAL_SOURCE_CATALOG.md)** — Reference inventory of SupraLink diagnostic/CDS/Vehicle-service sources, cross-project alignments, and open evidence gaps (e.g., `DME 4436` abs-vs-gauge check).
- **[AGENTS.md](AGENTS.md)** — Project invariants, locked design decisions, rejected citations, and open vehicle-test items for AI agents and contributors.

## Key References

- **Liu & Shen (2025)** — timed dashboard reading form study (*Frontiers in Psychology*, 16:1635951)
- **NHTSA DOT HS 812 360 (2016)** — driver-vehicle interface guidance
- **MIL-STD-1472H §§5.17.18.2 / 5.17.18.6** — visual-angle character sizing
- **Wickens & Carswell (1995)** — Proximity Compatibility Principle (*Human Factors*, 37(3), 473–494)
- **SAE J1757-1 (AUG2021 PropDft)** — vehicular display optical metrology & high-ambient contrast
- **FAA HF-STD-001B (§5.6)** — Computer-Human Interface criteria (update throttling, scale/axis integrity, achromatic-first coding, exception-based status, contrast & non-blinking text)
- **ISO 15008:2017** — in-vehicle visual presentation contrast & character-height baselines
- **Rasmussen (1983), Tullis (1983/1984), Tsimhoni et al. (1999)** — SRK *Signs vs. Symbols*, density metrics, and occlusion glance demand
- **Van der Burg et al. (2025), Kim/Kaber et al. (2011), Stokes et al. (1990), `DOT/FAA/TC-16/56`, `DOT/FAA/AM-01/17`** — cockpit/MFD clutter, off-axis tracking, and display guidelines
- **François et al. (2017)** — digital, analog, and redundant speedometers (*Applied Ergonomics*, 65)
- **Warrick & Grether (1948, `MCREXD-694-17`)** — pointer alignment in engine instrument check-reading (USAF AMC; expanded by White, Warrick, & Grether, 1953)
- **Kappauf & Smith (1950, `AF TR 5914`)** — instrument dial legibility and division spacing (USAF AMC)
- **Goettl, Wickens, & Kramer (1991)** — integral vs. separable graphical displays (*Ergonomics*, 34(8), 1047–1063)
- **Fluid & pressure references** — BMW `B58O1` stock reference ROM (`dmacpro91/BMW-XDFs`), HP Academy, ZF *LifeguardFluid 8/9*, and cross-platform oil-pressure logs (full list and limits of applicability in [TRACKDAY_HMI_DESIGN_GUIDE.md#sources](TRACKDAY_HMI_DESIGN_GUIDE.md#sources))

## Disclaimer

This repository contains **design research and illustrative mockups only**. It is **not** production UI artwork, a safety certification, a compliance assessment, or vehicle-validated engine limits. Always verify thresholds against your vehicle, oil viscosity, sensors, and cooling system, and keep all display configuration parked-only.

Third-party screenshots referenced in the guide are linked from their public repositories rather than copied here. No copyrighted standards or journal PDFs are redistributed in this repo.

## Licensing

This repository uses a **dual license** so documentation remains open while apps can freely adopt UI code and tokens:

- **Documentation & diagrams** (`*.md`, `previews/principles/*.svg`): **[CC BY-SA 4.0](LICENSE-DOCS)**
- **Mockup code & data tokens** (`previews/trackday-gauges.html`, `tokens.json`): **[MIT](LICENSE-CODE)**

See [CONTRIBUTING.md](CONTRIBUTING.md) if you want to submit new studies, vehicle optical test photos, or mockup improvements.
