# AGENTS.md

Instructions for AI coding and research agents working in `i3igpete/trackday-hmi-guide`.
Keep `README.md` concise for human visitors; use this file for project invariants, conventions, and guardrails.

## What this repo is

A standalone, evidence-backed **trackday telemetry HMI reference** targeting the `1280 × 480` centre screen (8.8" landscape, ~155 ppi), decoupled from any single app repo (e.g., `kchan438/supralink`). It is **design research and illustrative mockups only** — not production UI artwork, safety certification, or validated engine limits.

- **Live interactive mockup:** `https://i3igpete.github.io/trackday-hmi-guide/previews/trackday-gauges.html`
- **Upstream SupraLink integration PR:** `https://github.com/kchan438/supralink/pull/108` (`feature/trackday` @ `fe186b1`, walkthrough at `https://github.com/i3igpete/supralink/blob/main/docs/TRACKDAY_WALKTHROUGH.md`)
- **Dual license:** Docs & SVGs → **CC BY-SA 4.0** (`LICENSE-DOCS`); mockup HTML/JS & `tokens.json` → **MIT** (`LICENSE-CODE`).

## Repository map

| Path | Role |
|---|---|
| `tokens.json` | Single source of truth for palette hexes, `defaults`, `Warn`/`Critical` starting thresholds, `idleGateRpm`, `alertPolicy` (priority + hysteresis), update-rate caps, and G-meter parameters. |
| `TRACKDAY_HMI_DESIGN_GUIDE.md` | **20 Design Principles** (*Source reasoning* + *iDrive implementation*), unified 4-column **Evidence and how far it applies** tables, cross-source fluid-temp & compact oil-pressure tables, optical validation checklist, and **13 aftermarket + 9 OEM/avionics** competitive reviews + matrix mapped to `P1`–`P20`. (`TRACKDAY_GAUGE_HUMAN_FACTORS.md` is a redirect stub.) |
| `previews/trackday-gauges.html` | Self-contained, zero-dependency `1280 × 480` **Trackday all-in-one** mockup (HTML + inline JS + SVG). All preview controls sit *outside* the `<svg>` stage. |
| `previews/principles/` | Lightweight `BAD` vs `GOOD` SVG diagrams (`p01`–`p20`, all 20 principles covered; `p01`, `p06`, `p09`, `p10`, `p16` have 2 rows; `p14` has 3 rows). |
| `SIGNAL_SOURCE_CATALOG.md` | Reference inventory of SupraLink diagnostic/CDS/Vehicle-service sources, cross-project alignments, and open evidence gaps. |
| `README.md` | Short human-facing overview, disclaimer, and license links. |
| `CONTRIBUTING.md` | PR guidelines and dual-license contributor note. |

## Core conventions & locked design decisions

Do **not** reverse these unless the user explicitly asks:

1. **Critique labels:** Always use explicit **`Good:`** and **`Bad:`** bullets in competitive reviews. Never use `Tradeoff:` (it hides what is gained or lost).
2. **Terminology:** Always use **`Warn`** and **`Critical`** (never `Caut` / `Hot`), and **`°CA`** for crank-angle timing corrections (never `°KW`). Note: on the B58 platform, timing corrections are negative (ignition retard); all zeroes is ideal.
3. **Color semantics:**
   - Blue (`#37cafa`) = cold / warmup phase (`<176°F / 80°C`) **only** — **not** low-G.
   - Green (`#4ec496`) = on-track operating range (and G-load `≥1.00 g` reference).
   - Amber (`#ffbd4a`) = `Warn`; Red (`#ff808c`) = `Critical` (compact Critical foreground/border/badge may step brighter than the `10:1` display-to-surround balance target for attention — keep full panel background dark at night and never blink readable text).
   - Neutral white/gray = low-G (`≤0.90 g`: `#f7fbfc` live ball with dark halo, `#b4c5cc` cool-gray fading tracer blending into green at `≥1.00 g`), **`IDLE`** (`<2,000 RPM` oil-pressure gate: `#b4c5cc` badge + muted bar/chevron/arc/needle, **live white hero digits**), and `STALE` / `NO DATA` (`#b4c5cc` badge + muted digits & track — never amber for stale/unavailable data).
   - One sans-serif family with **tabular numerals** (`tabular-nums` / right-anchored fixed digit column `numRightX`) on live numeric readouts so decimals and units never jitter horizontally on `99 ↔ 100`.
   - Keep **hero numeric digits crisp white** (`#edf4f7`) during normal/warmup/idle/warn/critical states; escalate `Warn`/`Critical` alerts with **bold `4 px` colored card borders** + corner badges (`FAA §5.6.6.2.10.1`). Simultaneous `Critical` cards stay equally loud on the 2×2 grid (`P20` priority rank applies only to single-slot shared cues like tab badges, future audio, or future HUD).
   - G-meter rings and ring labels remain neutral achromatic gray/white.
4. **2×2 grid order (synced with PR `#108` `fe186b1`):**
   - Top-left: **`Oil Pressure`** (`priorityOrder #1`, beside the G-meter) · Top-right: **`Oil Temp`**
   - Bottom-left: **`Coolant Temp`** · Bottom-right: **`Trans Temp`**
5. **Gauge & scale invariants (`previews/trackday-gauges.html`):**
   - **6 gauge styles (`A–F`):** *A · Solid bar* (**default**), *B · Segmented bar*, *C · Semicircle fill*, *D · Semicircle chevron*, *E · Semicircle + analog needle* (rectangular `#ff7a29` orange needle, outer-annulus in native `supralink`), *F · Whisker bar + chevron* (Garmin GI 275 / C-130 EIDS inspired).
   - **Rectangular flat ends (`rx="0"`)** on all horizontal `Solid bar`, `Segmented bar`, and `Whisker bar` tracks/fills/NO DATA bars (pill caps add `~6°F / ~3 PSI` ambiguity against straight ticks).
   - **Uniform state coloring:** every lit segment/bar takes the reading's overall confirmed state color — never per-segment zone colors (see `p06` row 2).
   - **Uniform `100–300°F`** truncated temp bars (`40 × 5°F` segments; no `//` axis-break slash overlay; document intentional automotive exception per `FAA HF-STD-001B §5.6.3.3.1.5`).
   - **Oil Pressure (fixed 4th vital, left→right `0–100 PSI`, never flipped right-to-left):** static **`Crit <35 · Warn <45 PSI`** (no sliding RPM ticks, no `Margin vs floor` toggle), `40 × 2.5 PSI` segments, muted gray **`IDLE`** below `2,000 RPM`.
   - **Major scale ticks always on** (no `Scale labels` / `Endpoints only` toggle). Note honestly that `16 px` CSS ≈ `11.2 px` cap height (`~9.0'` @ `700 mm`, `~7.9'` @ `800 mm` — below MIL-STD-1472H `10'`); native `supralink` already renders `15.1 px` panel cap.
   - No raw hex DIDs in driving-screen titles; chrome-free `1280 × 480` SVG canvas.
6. **G-meter invariants:**
   - Unified **`1.5 g`** max radius with neutral `0.5` / `1.0` / `1.5` ring labels across all 3 layouts (*Clean rings* default, *Cardinal peaks*, *Dual-axis bar cross*).
   - `NO DATA` uses an opaque `panel` pill so crosshairs never strike through text.
   - Keep `LAT` / `LONG` / `TOTAL` fixed at the bottom and cardinal peaks at N/E/S/W. Do **not** re-add peak envelope dots.
   - Persistence options: `0.5 s`, `2 s`, **`5 s` (default)**, `10 s`, `12 s`. Tracers: *Line*, *Fading dots*, *Swept ribbon* (default in HTML), *Area slice* (`area2 > 2` + `ageFrac^1.8` decay).
7. **No cluster duplication (Principle 17):** Do not duplicate primary instrument-cluster RPM, speed, or gear as hero widgets on the centre screen. Valid exceptions are windshield HUDs and compact calculation-context labels.

## Evidence, licensing, and honesty guardrails

- **No fabricated or unverified citations:** Only cite standards, section numbers, and studies grounded in `TRACKDAY_HMI_DESIGN_GUIDE.md` or directly read in-session. **Previously rejected / do NOT re-add:** `Das, McDonald, & Peters (1994)` (unverified blended citation), unverified exact `ms` / `85%` / `0.06 in` stats from paywalled/PDF-only papers, and `partszf.com` (non-authoritative).
- **No copyrighted assets in-repo:** Never copy third-party app screenshots, OEM images, or copyrighted PDFs/standards into this public repo — link public URLs instead (e.g., Garmin CDN, `smnewsnet.com`).
- **Preserve open vehicle caveats:**
  - `DME 4436` oil pressure absolute-vs-gauge ambiguity is **unverified on-car** (real-world `2026-12-31` idle photo showed **`36–37 PSI @ 197–202°F`**, matching the `2026-12-12` `2,499 hPa` scan — strongly hinting *absolute*, i.e., `~21–22 PSI` gauge! Run Key-ON/Engine-OFF check vs. `22 42 01`).
  - G-meter `BRK`/`ACC` longitudinal sign polarity is **inverted between repos** (HTML `+lon = BRK up`, native `supralink` `lon < 0 = BRK up`); confirm on-car before changing either side.
- **Honest verification:** Phone photos cannot formally pass/fail `SAE J1757-1` luminance (auto-exposure/HDR, no lux meter). Always state static vs. live browser checks honestly.
- **Git discipline:** Do **not** push to `main` (or open PRs/comments) unless the user asks. Keep `tokens.json` and `previews/trackday-gauges.html` in sync in the same commit when changing colors or thresholds. Do not touch files outside the task scope.
- **GitHub SVG cache:** Pushing updated SVGs under the same path hits GitHub's Camo/CDN cache; append `?v=2` to `.md` image links only if immediate refresh is requested.
- **VS Code user preference:** Always include a **plain copy-pasteable `file:///` or `https://` URL** in a code block when asking the user to inspect local mockups, previews, or images.

## Editing & verification checklist

1. **Sync tokens:** Verify CSS `:root` and JS `C` colors in `previews/trackday-gauges.html` match `tokens.json`.
2. **Contrast & typography:** Zero SVG `font-size < 16` inside `<script>`; keep secondary text cap-height notes honest (`16 px CSS ≈ 11.2 px cap`).
3. **Static HTML/JS checks:** JS `{}` / `()` / `[]` bracket deltas are `0`; no leftover `Caut`/`Hot`/`°KW` or dead functions; locale-pinned `toLocaleString("en-US")`.
4. **JSON & SVG checks:** Parse `tokens.json` strictly; validate any new/edited SVG as well-formed XML (`[xml]`).
5. **Doc consistency:** Keep Principle counts (`20`), matrix counts (`13 aftermarket + 9 OEM/avionics`), `README.md`, and `CONTRIBUTING.md` aligned when editing.

## Known open items

- **On-car `DME 4436` Key-ON / Engine-OFF check** vs. `22 42 01` baro (and hot `>2,000 RPM` log to validate static `<35 / <45 PSI`).
- **On-car `driving.acceleration` sign & cadence check** (`lon` polarity vs. `BRK`/`ACC`).
- **MOST vs. ENET cadence check** across the `2,000 RPM` `IDLE` gate and `22 46 50` Trans Temp.
- **Remaining 6-step SAE J1757-1 optical checks** (initial diffuse-daylight head-unit photos reviewed `2026-12-31`: solid/segmented bars and `140°` arcs punched through upper-row sky glare best; dim zone fills washed out under reflection. Still need: **direct sun `~45 klx`**, **night `~10 lx`**, **twilight `~250 lx`**, **driver off-axis cone**, **polarized sunglasses**, and **`Warn`/`Critical` `4 px` borders under glare**).
- **QNX ARM rebuild** for `SupraLink snapshot ABI: 16` on PR `#108`.
