# AGENTS.md

Instructions for AI coding and research agents working in `i3igpete/trackday-hmi-guide`.
Keep `README.md` concise for human visitors; use this file for project invariants, conventions, and guardrails.

## What this repo is

A standalone, evidence-backed **trackday telemetry HMI reference** targeting the `1280 × 480` centre screen (8.8" landscape, ~155 ppi), decoupled from any single app repo (e.g., `kchan438/supralink`). It is **design research and illustrative mockups only** — not production UI artwork, safety certification, or validated engine limits.

- **Live interactive mockup:** `https://i3igpete.github.io/trackday-hmi-guide/previews/trackday-gauges.html`
- **Dual license:** Docs & SVGs → **CC BY-SA 4.0** (`LICENSE-DOCS`); mockup HTML/JS & `tokens.json` → **MIT** (`LICENSE-CODE`).

## Repository map

| Path | Role |
|---|---|
| `tokens.json` | Single source of truth for palette hexes, contrast-verified state colors, `Warn`/`Critical` starting thresholds, update-rate caps, and G-meter parameters. |
| `TRACKDAY_GAUGE_HUMAN_FACTORS.md` | **17 Design Principles** (quick-reference bullet list with *Source reasoning* + *iDrive implementation*), threshold table, optical validation checklist, and **13 aftermarket + 7 OEM** competitive reviews + matrix. |
| `previews/trackday-gauges.html` | Self-contained, zero-dependency `1280 × 480` **Trackday all-in-one** mockup (HTML + inline JS + SVG). All preview controls sit *outside* the `<svg>` stage. |
| `previews/principles/` | Lightweight `BAD` vs `GOOD` SVG diagrams (`p01`–`p16` present; `p17` not yet created). |
| `SIGNAL_SOURCE_CATALOG.md` | Reference inventory of SupraLink diagnostic/CDS/Vehicle-service sources, cross-project alignments, and open evidence gaps. |
| `README.md` | Short human-facing overview, disclaimer, and license links. |
| `CONTRIBUTING.md` | PR guidelines and dual-license contributor note. |

## Core conventions & locked design decisions

Do **not** reverse these unless the user explicitly asks:

1. **Critique labels:** Always use explicit **`Good:`** and **`Bad:`** bullets in competitive reviews. Never use `Tradeoff:` (it hides what is gained or lost).
2. **Terminology:** Always use **`Warn`** and **`Critical`** (never `Caut` / `Hot`), and **`°CA`** for crank-angle timing corrections (never `°KW`). Note: on the B58 platform, timing corrections are negative (ignition retard); all zeroes is ideal.
3. **Color semantics:**
   - Blue (`#37cafa`) = cold / warmup phase (and `<0.90 g` underdriving reference on the G-meter).
   - Green (`#4ec496`) = on-track operating range (and `≥1.00 g` reference on the G-meter).
   - Amber (`#ffbd4a`) = `Warn`; Red (`#ff808c`) = `Critical` (compact Critical foreground/border/badge may step brighter than the `10:1` display-to-surround balance target for attention — keep full panel background dark at night and never blink readable text).
   - Use one sans-serif family with **tabular numerals** (`tabular-nums` / fixed-width digit slots) on live numeric readouts so decimals and units never jitter horizontally (avoid full monospace prose on titles/labels).
   - Keep **hero numeric digits crisp white** (`#edf4f7`) during normal/warmup/warn/critical states (muted `#b4c5cc` when `STALE` / `NO DATA`); convey range via colored bars/arcs/ball/tracers and escalate `Warn`/`Critical` alerts with **bold `4 px` colored card borders** + corner badges (`FAA §5.6.6.2.10.1`).
   - Neutral gray (`#b4c5cc`) = `STALE` / `NO DATA` (never amber for stale data).
   - G-meter rings and ring labels remain neutral achromatic gray/white; color belongs on the live ball, tracers, active bar-cross segments, and readouts.
4. **Gauge & scale invariants (`previews/trackday-gauges.html`):**
   - Uniform **`100–300°F`** truncated track-range temp bars (`40 × 5°F` segments). Do **not** overlay `//` axis-break marks on active bars/arcs — it reads as a visual glitch (document the intentional automotive exception to zero-origin per `FAA HF-STD-001B §5.6.3.3.1.5`).
   - 4th tile is fixed to **Oil Pressure** (no `Diff Temp` dropdown toggle). **`0–100 PSI`** (`20 × 5 PSI` segments), showing only the dynamic red `Crit` floor tick and amber `floor + 5` `Warn` tick (no static `21.8 PSI` muted tick). If `oiltemp` is `stale`/`missing`, omit the hot-oil `-5 PSI` reduction so the modelled floor stays conservative and label `(est.)`.
   - No raw hex DIDs in driving-screen titles (keep `DME 4436` / `4650` notes outside the `<svg>` or in `SIGNAL_SOURCE_CATALOG.md`).
   - Optional analog needle style keeps the **rectangular `#ff7a29` orange needle** with a heavy `#03090d` outline (`stroke-width="2.0"`).
   - Chrome-free `1280 × 480` SVG canvas — no persistent menus, mode banners, or settings bars inside the driving display.
   - `Scale labels` offers *Endpoints only* or *Major ticks ≥16 px* (no *Warn / Crit boundaries* option — the two numbers bunch too closely together on the bar/arc).
5. **G-meter invariants:**
   - Unified **`1.5 g`** max radius with neutral `0.5` / `1.0` / `1.5` ring labels across all 3 layouts (*Clean rings*, *Cardinal peaks*, *Dual-axis bar cross*).
   - Keep `LAT` / `LONG` / `TOTAL` fixed at the bottom and cardinal peaks at N/E/S/W. Do **not** re-add peak envelope dots.
   - Persistence options: `0.5 s`, `2 s`, **`5 s` (default)**, `10 s`, `12 s`.
   - Tracer styles: *Line*, *Fading dots*, *Swept ribbon*, *Area slice* (degenerate triangles filtered with `area2 > 2` and `Math.pow(ageFrac, 1.8)` tail decay).
6. **No cluster duplication (Principle 17):** Do not duplicate primary instrument-cluster RPM, speed, or gear as hero widgets on the centre screen. Valid exceptions are windshield HUDs and compact calculation-context labels (e.g., `Dynamic @ 5,980 RPM`).

## Evidence, licensing, and honesty guardrails

- **No fabricated citations:** Only cite standards, section numbers, and studies you actually read in the current session or that are already grounded in `TRACKDAY_GAUGE_HUMAN_FACTORS.md`. If an attachment is empty or unreadable, say so and stop.
- **No copyrighted assets in-repo:** Never copy third-party app screenshots, OEM images, or copyrighted PDFs/standards into this public repo — link public URLs instead.
- **Preserve open vehicle caveats:**
  - `DME 4436` oil pressure absolute-vs-gauge ambiguity is **unverified on-car**.
  - G-meter `BRK` up / `ACC` down sign convention is **unverified on-car** before shipping directional labels.
- **Honest verification:** Never claim live Chrome rendering, optical pass, or safety compliance unless actually measured. If no browser/Node tool is available, run static checks and ask the user to reload locally.
- **Git discipline:** Do **not** push to `main` (or open PRs/comments) unless the user asks. Keep `tokens.json` and `previews/trackday-gauges.html` in sync in the same commit when changing colors or thresholds. Do not touch files outside the task scope (such as the user's `Downloads/` directory).
- **VS Code user preference:** When asking the user to inspect local mockups, previews, or docs, include a **plain copy-pasteable `file:///` or `https://` URL** in a code block alongside any summary.

## Editing & verification checklist

Before committing or reporting completion:

1. **Sync tokens:** Verify CSS `:root` and JS `C` colors in `previews/trackday-gauges.html` match `tokens.json`.
2. **Contrast check:** Semantic text/indicators `>7:1` (bright ambient target, `FAA Exhibit 5.6.2.2.1`) against `#0b141a` panel and `#111d23` badge backgrounds; structural grid/borders `>3:1`.
3. **Typography:** Confirm zero SVG `font-size < 16` inside `<script>` (CSS controls outside `<svg>` may be `13–14 px`). Note: `16 px` nominal CSS `font-size` renders slightly smaller in cap height (~11–12 px); hero digits (`40–50 px`) exceed both MIL-STD-1472H and ANSI 16/20–22 arcmin targets.
4. **Static HTML/JS checks:** JS `{}` / `()` / `[]` bracket deltas are `0`; no leftover `Caut`/`Hot`/`°KW` or dead functions; locale-pinned `toLocaleString("en-US")`.
5. **JSON & SVG checks:** Parse `tokens.json` strictly; validate any new/edited SVG as well-formed XML.
6. **Doc consistency:** Keep Principle counts, matrix intro counts, `README.md`, and `CONTRIBUTING.md` aligned when adding or renaming principles.

## Known open items

- Create and embed **`previews/principles/p17-no-cluster-duplication.svg`** under Design Principle 17.
- Live browser visual inspection of clamped bar `257 / 275` callouts and `Area slice` tail decay at `10 s` / `12 s`.
- On-car verification of `DME 4436` (abs vs gauge) and longitudinal G sign (`BRK` vs `ACC`).
- 6-step SAE J1757-1 parked-car optical validation photos (night, twilight, diffuse daylight, direct sun, off-axis eye cone, polarized sunglasses).
