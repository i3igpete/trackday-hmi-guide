# Trackday gauge readability: design guidance and concepts

This document turns the available human-factors evidence into design guidance
for an evidence-backed `1280 × 480` all-in-one Trackday telemetry layout
(informed by SupraLink's signal catalog and 13 aftermarket + 7 OEM reference
reviews). It accompanies the [interactive Trackday mockup](previews/trackday-gauges.html)
(live preview: https://i3igpete.github.io/trackday-hmi-guide/previews/trackday-gauges.html).
The mockups are design studies, not production artwork, a safety certification,
or evidence of on-car validation.

## Design principles (quick reference for agents)

Read this list first before editing mockups or production dashboard code. Detailed
evidence, citations, signal caveats, and screenshot reviews follow below.

1. **Design Principle 1 — Match gauge form to the driver's question (bars/semicircles over full circles).**
   - **Source reasoning:** Liu & Shen (2025) found horizontal bars and semicircles outperformed full circular dials in timed reading; adding a pointer on top of a progress bar did not improve accuracy further. NHTSA DOT HS 812 360 matches analog/graded forms to range/trend and digits to exact values.
   - **iDrive implementation:** Default to a **prominent numeric readout + one simple rectangular horizontal bar** (flat `rx="0"` ends — rounded pill caps on a `20 px` bar introduce `~6°F` / `~3 PSI` of curvature ambiguity against vertical ticks and `Warn`/`Crit` markers; `arc-fill` likewise uses `stroke-linecap="butt"`). Use semicircles only where footprint favors them (e.g., Overview boost). Avoid ~260–270° circular dials for quick-check engine vitals. Use numbered major ticks (`Major ticks` default; note `16 px` CSS ≈ `11.2 px` cap height vs `MIL-STD-1472H` `10'` @ `700–800 mm`) and do not layer a redundant needle on top of a filled bar.

   ![Principle 1 — Bad vs Good gauge form](previews/principles/p01-form.svg)

2. **Design Principle 2 — Size glyphs and units for real driver viewing distance, not desktop previews.**
   - **Source reasoning:** MIL-STD-1472H §§5.17.18.2 / 5.17.18.6 require ≥2.9 mrad (10 arcmin) minimum and 4.5 mrad (15.5 arcmin) preferred visible character/symbol height. SAE J1757-1 (§3.17, §3.33) notes `1280 × 480` is *addressability*, not PPI.
   - **iDrive implementation:** On the 8.8″ `1280 × 480` panel (~155.3 PPI, ~0.164 mm pitch), target **15 px min / 23 px preferred actual capital-glyph height** at 800 mm (see table below). Keep thick, high-contrast digits **and** adjacent units (`°F`, `°C`, `PSI`, `°CA`, `g`, `λ`, `s`) — never tuck tiny units inside rings where daylight glare erases them.

   ![Principle 2 — Bad vs Good glyph and unit sizing](previews/principles/p02-glyph-units.svg)

3. **Design Principle 3 — Group integrated signals tightly; separate independent tasks.**
   - **Source reasoning:** Wickens & Carswell (1995) Proximity Compatibility Principle (PCP, pp. 473–476, 491): high display proximity helps *Boolean* ("are all vitals safe?") and *computational* (`Coolant − Radiator ΔT`, `Oil Pressure` vs floor) integration; low display proximity protects independent reading.
   - **iDrive implementation:** On the standalone **Trackday all-in-one** concept, group the 4 critical vitals (`Oil Temp`, `Coolant Temp`, `Trans Temp`, `Oil Pressure`) in one uniform 2×2 grid. Keep the **G-meter coaching plot** clearly separated on the left with a distinct shape and non-alert color scale.

   ![Principle 3 — Bad vs Good task proximity](previews/principles/p03-proximity.svg)

4. **Design Principle 4 — Minimize Information Access Cost (IAC) by keeping legends and status local.**
   - **Source reasoning:** Wickens & Carswell (1995, pp. 479–480, 487, 489; citing Milroy & Poulton, 1978 & Andre & Wickens, 1991): scanning distant panels/banners competes with working memory, especially during integration.
   - **iDrive implementation:** Place units, `Warn`/`Crit` ticks, modeled-floor RPM context, and **`STALE` / `NO DATA` / `NO SOURCE`** badges **inside the affected card**. When a global alert banner appears (like `supra-live`), **also highlight the triggering tile directly** so the eye never hunts for it.

   ![Principle 4 — Bad vs Good local alert status](previews/principles/p04-local-status.svg)

5. **Design Principle 5 — Use emergent features and dimensional integrality only when mapped to task meaning.**
   - **Source reasoning:** Wickens & Carswell (1995, pp. 480–482, 485–486): homogeneous aligned codes produce perceptual *alignment/symmetry* outliers automatically; a 2D `x,y` point speeds combined reading while exact axis numbers protect focused checks (Goettl et al., 1991).
   - **iDrive implementation:** On `04 · Ignition`, align all 6 cylinder bars on identical scales around one shared zero (`°CA`, never `°KW`). On the **Trackday all-in-one** G-meter, keep the single 2D acceleration-vector plot (`0.5 / 1.0 / 1.5 g` neutral rings + `BRK`/`ACC`/`L`/`R` labels outside the perimeter + optional tracer persistence) paired with signed `LAT`, `LONG`, and derived `TOTAL` readouts (clamp `-0.00` → `0.00`).

   ![Principle 5 — Bad vs Good emergent alignment](previews/principles/p05-emergent-alignment.svg)

6. **Design Principle 6 — Combine heterogeneous cues inside one card with zero cue conflicts.**
   - **Source reasoning:** Wickens & Carswell (1995, pp. 482–483, 490; Stroop effect, MacLeod, 1991): combining *length + semantic color + number + badge* inside one object allows low-cost parallel reading — provided cues agree.
   - **iDrive implementation:** Card border, numeric color, bar fill, icon color, and status banners must **always** match the reading's actual state. Never show `"OK - ALL SYSTEMS NORMAL"` over amber tiles (`CalgonDD Boost`), green wheel outlines on hot/cold tires (`CalgonDD Tyres`), or normal bars filled solid red (`Sport HUD`). A native `supralink` preview showed the same failure with per-segment zone coloring: a healthy `68 PSI` Oil Pressure bar lit 23 red + 2 amber + 2 green slices (~85% red) under a neutral border. Color every lit segment by the reading's overall state; zones belong on the unlit track and ticks.

   ![Principle 6 — Bad vs Good cue consistency](previews/principles/p06-cue-consistency.svg)

7. **Design Principle 7 — Enforce strict, state-driven color semantics (≤4 hues, zero decorative orange/red).**
   - **Source reasoning:** NHTSA DOT HS 812 360 caps codes at ≤4 with conventional warning meanings and redundant non-color cues. Wickens & Carswell (1995, pp. 484–485) show unique colors speed search (*low target-distractor similarity*). Real photos (`iDriveDeck` night amber, `pondntw` carbon red, `SupraMKV #71` red skin, `supra-live` red boost channel) prove decorative amber/red destroys alert pop.
   - **iDrive implementation:** Reserve colors strictly for state across every page — no decorative red/amber themes:
     - **Blue:** cold/warmup (`<176°F / 80°C`) & G-load underdriving (`≤0.90 g`).
     - **Green:** normal operating range & G-load `≥1.00 g` ref (explicitly non-alert).
     - **Amber (`Warn`):** approaching limit (pair with `Warn` label/threshold).
     - **Red (`Critical`):** limit exceeded (pair with `Crit`/`Critical` label/threshold).
     - **Muted gray + badge:** `STALE` / `NO DATA` / `NO SOURCE`.
     Standardize terminology on **`Warn`** and **`Critical`** (not `Caut` / `Hot`).

   ![Principle 7 — Bad vs Good color semantics](previews/principles/p07-color-semantics.svg)

8. **Design Principle 8 — Preserve visual momentum across sibling pages and units.**
   - **Source reasoning:** Wickens & Carswell (1995, p. 483; citing Woods, 1984 & Aretz, 1991): consistent spatial mapping eliminates mental transformations when switching views.
   - **iDrive implementation:** Keep identical units, left→right bar direction, `Blue/Green/Amber/Red` meaning, and G-meter ring scale/axis orientation across `Overview`, `Oil & Cooling`, `G Meter`, and `Trackday`. Preserve existing controller/swipe navigation and familiar page names.

   ![Principle 8 — Bad vs Good visual momentum](previews/principles/p08-visual-momentum.svg)

9. **Design Principle 9 — Eliminate clutter, decorative textures, and permanent settings rows.**
   - **Source reasoning:** Wickens & Carswell (1995, pp. 484–485, 489): elements within ~1° of visual angle without clear segregation degrade *both* focused and integrated reading. Every extra bezel/button competes on a short 480 px screen.
   - **iDrive implementation:** Use flat dark panels with calm spacing. Skip skeuomorphic bezels, gears, piston animations, carbon weaves, and background grids on driving screens (reserve rich schematics for parked/paddock views like `SYSTEM`). Keep infrequent controls (units, reset peaks, settings) in **Options menus**, not permanent bottom/side button rows.

   ![Principle 9 — Bad vs Good chrome and clutter](previews/principles/p09-clutter-chrome.svg)

10. **Design Principle 10 — Separate live, interpolated, stale, estimated, and unavailable data.**
    - **Source reasoning:** Human-factors honesty & SupraLink polling rules ([`DASHBOARD_POLLING.md`](https://github.com/kchan438/supralink/blob/main/docs/DASHBOARD_POLLING.md)): a held or interpolated value must never masquerade as a fresh ECU sample, and missing data must never look like zero.
    - **iDrive implementation:** Tag held values **`STALE`** in muted gray; show **`--`** with **`NO DATA`** / **`NO SOURCE`** and blank/mute the fill track (never leave a bright scale under `--`, as in `Sport HUD`). Label forecasts/estimates clearly. Keep a compact transport/cadence indicator where helpful (e.g., `• MOST` / `• DME 24 HZ`). If animating a needle/bar between samples (`supra-live`), never interpolate numeric readouts, warning checks, peaks, or logs.

    ![Principle 10 — Bad vs Good data states](previews/principles/p10-data-states.svg)

11. **Design Principle 11 — Design for daylight contrast collapse and specular glare, not dark monitors.**
    - **Source reasoning:** SAE J1757-1 (§3.7, §4.1, Table 1A, Table E1, pp. 4, 11–12, 23–24, 35): ambient reflections collapse contrast ratio (`CR`) from `17.6:1` (`2.8 klx`) down to `5.6:1` (`10 klx`) and `2.0:1` (`45 klx` direct sun) under a 455 mm diffuse white-shirt reflection; windows/clothing form the VCSS (§4.1.2.2).
    - **iDrive implementation:** Never rely on hairline 1 px borders, faint gray ticks, or subtle dim zone fills alone to carry limits or state. Use thick, bright glyphs and solid active bar fills that survive glare streaks across the panel. Verify *every* color-on-dark pair (`Blue`/`Green`/`Amber`/`Red`/`Muted`), not only white-on-black.

    ![Principle 11 — Bad vs Good daylight glare resilience](previews/principles/p11-daylight-glare.svg)

12. **Design Principle 12 — Manage luminance balance, non-linear brightness, and off-axis / sunglass viewing.**
    - **Source reasoning:** SAE J1757-1 (§3.22, §3.31, §5.1–5.4, §6, pp. 7, 9–10, 24–28): keep display-to-surround luminance balance within **`10:1` to `1:10`**; perceived brightness scales ~cube root of luminance (dark RGB steps collapse); target clearly observable separation (`≥10 JND`, `> Δu'v' = 0.04` when cards don't touch); check `20°+` off-axis viewing cone extremes and static burn-in.
    - **iDrive implementation:** Keep dark backgrounds at night (no blinding full-white screens), avoid dim dark-red accents on black, separate states with *both* brightness and hue shifts, and validate with the 6-step parked-car checklist below (including polarized sunglasses, which SAE J1757-1 excludes). **Critical-alert exception:** the `10:1` balance target governs *overall display-to-surround / background* luminance to protect dark adaptation — it does **not** prohibit a compact `Critical` red foreground, border, or badge from stepping brighter (`FAA HF-STD-001B §5.6.6.3.2–3` allows `≤3` brightness levels at `2:1` steps) to command attention, provided the full panel background stays dark at night and readable text never blinks.

    ![Principle 12 — Bad vs Good luminance balance](previews/principles/p12-luminance-balance.svg)

13. **Design Principle 13 — Throttle dynamic numeric update rates (bars faster, readable digits ≤1 Hz).**
    - **Source reasoning:** FAA HF-STD-001B **§5.6.5.1.1–5.6.5.1.3** (p. 290): update gross/rate-of-change graphical indicators at **2–5 Hz**, keep changing values displayed long enough to read reliably, and **do not update alphanumeric digits faster than 1 Hz** (once per second).
    - **iDrive implementation:** Even when DME/CDS streams at 20–24 Hz, keep **hero numeric readouts** readable by throttling display text to **`≤1 Hz`** (or calm hysteretic updates / peak-hold). Let bars, arcs, and the G-dot animate more smoothly (`5–10+ Hz` / interpolated) without ever interpolating raw warning checks, peaks, or logs.

    ![Principle 13 — Bad vs Good numeric update throttling](previews/principles/p13-update-rate.svg)

14. **Design Principle 14 — Enforce scale, axis, and decay integrity across compared gauges.**
    - **Source reasoning:** FAA HF-STD-001B **§5.6.3.3.1.9** (*identical comparison scales*, p. 280), **§5.6.3.3.1.11** (*linear scales*, p. 280), **§5.6.3.3.1.15–17** (*numbered major ticks, ≤12 major divisions / ≤10 subdivisions, zero origin*, p. 281), **§5.6.3.3.1.5** (*explicit axis break when omitting zero*, p. 280), **§5.6.2.7.2 / 5.6.2.7.5 / 5.6.2.7.7** (*no leading zeros, task-needed significant digits, upright numbers*, p. 262), and **§5.6.3.4.3.4** (*remove old data points after a fixed period*, p. 288).
    - **iDrive implementation:** Share identical **`100–300°F`** / **`5°F`-slice** scales and `50°F` major ticks across Oil, Coolant, and Trans Temp (explicitly documenting the truncated `100°F` track-range origin as an intentional automotive exception per `§5.6.3.3.1.5`). In segmented mode, give Oil Pressure **`2.5 PSI` slices (`40` uniform slices across all 4 cards)** so the `+10 PSI` warning reserve renders 4 full amber slices (2 even at `5 PSI`). Keep all numbers upright and suppress leading zeros. Expire old G-meter points automatically (`0.5–12 s` decaying **Area slice** / trail) rather than locking in permanent curb-bump rings.
    - **Unit-based normalization nuance:** Never force same-unit comparison gauges (`Oil`/`Coolant`/`Trans` temps, all `°F`) into normalized `25%–75%` safe bands with odd endpoints (e.g., `138–286°F` vs. `112–264°F`) — that breaks identical comparison (`§5.6.3.3.1.9`) and regular tick math (`§5.6.3.3.1.15–17`). For a **different-unit** status parameter (e.g., `Oil Pressure` in `PSI`), normalizing is valid when done honestly: either omit the numeric ruler and pair a fixed safe band + chevron with large hero digits (Garmin GI 275 / C-130 EIDS), or plot a clean zero-referenced **margin vs. limit** axis (`−10 / 0 / +10 / +25 PSI`, where `0 = Crit floor` and `+10 = Warn`).
    - **Static visual thresholds:** Avoid sliding `Warn`/`Crit` ticks across a live `0–100 PSI` scale on every shift — peripheral tick motion forces re-reading (`P16`, `P19`). Lock balanced static markers (`Crit <35 · Warn <45 PSI`) and pause alert checking below `2,000 RPM` with a muted gray `#b4c5cc` bar + `IDLE` badge (keeping live white digits).

    ![Principle 14 — Bad vs Good scale and decay integrity](previews/principles/p14-scale-decay.svg)

15. **Design Principle 15 — Design achromatically first; protect color perception, orange separation, and non-blinking text.**
    - **Source reasoning:** FAA HF-STD-001B **§5.6.6.2.1.8** (*maximize achromatic layout before adding color*, p. 293), **§5.6.6.2.1.9–10** (*code small areas achromatically*, p. 293), **§5.6.6.2.2.12** (*orange must be readily differentiated from red, yellow, and white*, p. 294), **§5.6.6.2.2.14–15** (*no pure saturated blue thin lines/text on dark backgrounds; avoid pure red+blue adjacency*, p. 294), **§5.6.6.2.3.1–2** (*peripheral vision discriminates red/green poorly*, pp. 294–295), **§5.6.6.2.9.4–5** (*lock status colors against user theming*, p. 298), and **§5.6.6.11.1–3 / 5.6.6.11.6** (*never blink readable text; if used, blink only a small adjacent indicator at 2–5 Hz, ≥50% ON*, pp. 302–303).
    - **iDrive implementation:** Keep G-meter rings/labels neutral white/gray so the plot reads cleanly in grayscale first; never allow decorative red/amber user skins to override status colors; use cyan-shifted blue (`#37cafa`) rather than pure `#0000ff`; validate any orange needle (`#ff7a29`) explicitly against amber `Warn` (`#ffbd4a`) and red `Crit` (`#ff808c`); never flash hero numbers during an alert.

    ![Principle 15 — Bad vs Good achromatic-first and non-blinking alerts](previews/principles/p15-achromatic-color.svg)

16. **Design Principle 16 — Show non-normal states by exception with disciplined typography (`≤2 fonts`, calm density).**
    - **Source reasoning:** FAA HF-STD-001B **§5.6.14.2.6.2** (*indicate normal modes by the **absence** of non-normal indicators*, p. 361), **§5.6.1.1.2–3** (*minimal density; ≤60% text-display fill*, p. 246), **§5.6.2.5.7.3 / 5.6.2.5.7.6** (*≤2 font families; sans-serif for small/low-res displays*, p. 260), **§5.6.2.6.3.2** (*≤3 bold levels*, p. 262), **§5.6.2.5.4.1–8 / 5.6.2.5.4.13** (*unambiguous, consistent abbreviations*, pp. 257–258), **§5.6.6.2.10.1** (*prefer coding an adjacent badge/box rather than body text alone*, p. 299), and **ISO 15008:2017 §§4.5.4–4.5.6** (*stroke-width-to-height ratio typically `10–20%` / `1:10–1:5`, open character spacing, and case rules*).
    - **iDrive implementation:** Keep healthy cards **badge-free** and omit persistent config headers (`TRACKDAY ALL-IN-ONE` / `Gauges: …`) from the real in-car screen — surface **`WARN` / `CRIT` / `STALE` / `NO DATA` / `NO SOURCE`** only when abnormal. Use one clean sans-serif family across all cards **with `tabular numerals` (`font-variant-numeric: tabular-nums` / fixed-width digit slots)** on all live numeric readouts, decimals, and G-meter values so decimals and units never bounce horizontally during updates — avoid full monospace prose on titles/labels (`§5.6.2.5.7.6`). Keep stroke weight balanced to prevent night halation or daylight washout (`1:10–1:5`), maintain open digit tracking under vibration, and use uppercase strictly for short 1–2 word headers/badges (`OIL TEMP`, `WARN`, `CRIT`) with mixed case for longer status text. Note the aviation nuance of `§5.6.6.2.10.1`: in bright cabin sun, pairing high-contrast white digits with bold `4 px` colored borders **and** card badges covers both glance speed and color-deficiency safety.

    ![Principle 16 — Bad vs Good exception-based status and typography](previews/principles/p16-exception-typography.svg)

17. **Design Principle 17 — Do not duplicate primary instrument-cluster data on the centre screen.**
    - **Source reasoning:** FAA HF-STD-001B **§5.6.1.1.1–5.6.1.1.2** (*simplicity, minimal information density*, p. 246), **§5.6.1.3.3** (*minimal visual competition*, p. 248), **§5.6.1.3.9** (*priority of displayed information*, p. 249), **Wickens & Carswell (1995, pp. 484–485)** (clutter & working-memory competition), and **NHTSA DOT HS 812 360** (keep secondary displays supplemental so glances stay brief). *(Note: FAA §5.6 has no separate clause naming instrument clusters specifically; the prohibition follows directly from minimal density & visual-competition criteria.)*
    - **iDrive implementation:** Keep tachometer (`RPM`), speedometer (`SPEED`), and gear indicator (`PRND`/`D3`/`S1`) in the primary cluster straight ahead — dedicate the `8.8″ 1280 × 480` centre screen to supplemental vitals and G-load. Valid **exceptions** only: (a) **windshield HUD** shift cues (`Supra Performance HUD`, `Sport HUD`) where forward vision never drops to the cluster, and (b) **compact calculation context** (e.g., `Dynamic @ 5,980 RPM` inside Oil Pressure, or `WarmDeck`'s `2,500 RPM` warmup cap — not a peer hero dial).

    ![Principle 17 — Bad vs Good no cluster duplication](previews/principles/p17-no-cluster-duplication.svg)

18. **Design Principle 18 — Pre-compute margins into instant *Signs*, never make drivers do math on *Symbols*.**
    - **Source reasoning:** **Rasmussen (1983)** (*IEEE Trans. SMC*, SRK framework: *Signals, Signs, and Symbols*): under high physical/cognitive workload, operators rely on fast *rule-based* **Signs**, not analytical *knowledge-based* reasoning over raw **Symbols**.
    - **iDrive implementation:** Do not force a braking or cornering driver to mentally compare raw `Oil Pressure` against current `RPM` and `Oil Temp`, or cross-check two distant coolant numbers. Compute the margin in code (`Oil P − oilPressureFloor(rpm, oilC)`, `>= Warn`, `>= Critical`) and encode the result directly as bar fill zone, threshold tick, bold `4 px` colored border, and corner badge (`WARN` / `CRIT`).

    ![Principle 18 — Bad vs Good pre-computed Signs over raw Symbols](previews/principles/p18-signs-over-symbols.svg)

19. **Design Principle 19 — Fit a full vital check inside one brief straightaway glance budget.**
    - **Source reasoning:** **Tsimhoni, Yoo, & Green (1999)** (UMTRI visual-occlusion study showing visual demand climbs steeply with curve curvature vs. straightaways; note `500 ms` was the occlusion road-glimpse shutter interval, not a universal curve glance limit), **Van der Burg et al. (2025)** (*Human Factors*, 67(1), 63–78; head-aiming tasks degraded attitude control and raised roll-reversal errors *regardless of visual clutter*), and **Stokes, Wickens, & Kite (1990)** (*Display Technology: Human Factors Concepts*, SAE; off-axis competition during high-workload steering).
    - **iDrive implementation:** Treat the entire 4-vital Trackday check (*"all OK vs. which one vital is abnormal?"*) as a single straightaway glance (`≤1.0–1.5 s`, well under `2.0 s` eyes-off-road risk). Rely on calm white digits + neutral borders when normal and immediate `4 px` bold amber/red borders + badges on `Warn`/`Critical` — never bury vitals behind submenus or split them across extra tabs.

    ![Principle 19 — Bad vs Good single straightaway glance budget](previews/principles/p19-glance-budget.svg)

20. **Design Principle 20 — Prioritize simultaneous alerts and enforce hysteresis.**
    - **Source reasoning:** **Yeh, Swider, Jo, & Donovan (2016)** (`DOT/FAA/TC-16/56`, flight-deck alerting & prioritization) and **FAA HF-STD-001B** alerting criteria: when multiple warnings fire simultaneously or signals jitter on a threshold, unmanaged alerts cause attention conflict and nuisance thrashing. *(Scope note: multi-page spatial constancy and global menu breadth/depth — e.g., `DOT/FAA/AM-01/17 §4.4` — are system-level app architecture concerns, intentionally kept outside this per-screen Trackday guide.)*
    - **iDrive implementation:** Rank **`Critical` (Red) above `Warn` (Amber)** and break simultaneous ties by immediate engine-damage urgency (**`Oil Pressure` > `Coolant Temp` > `Oil Temp` > `Trans Temp`**) strictly for **single-slot shared cues** — such as an off-page tab indicator, a future **audio/spoken alert** (`"Oil pressure critical"` before `"Coolant critical"`), or a future **windshield HUD alert** (not yet implemented). On the standalone 2×2 Trackday grid itself, **never hide, dim, or demote a second simultaneous `Critical` card** — both stay equally loud (`4 px` `#ff808c` border + `CRIT` badge). Apply a **hysteresis deadband + brief persistence filter** directly on every card (defaults in `tokens.json`: enter `Warn`/`Crit` at threshold for `≥500 ms`, clear only `5°F` or `3 PSI` back inside the safe side — e.g., oil `Warn` enters `≥257°F`, clears `≤252°F`) so boundary jitter never flickers borders mid-lap.

    ![Principle 20 — Bad vs Good alert priority and hysteresis deadband](previews/principles/p20-alert-priority-hysteresis.svg)

*(Cross-attributions of **additional literature (2026-12-29 / 2026-12-30 passes)** to Principles 1–17: **P1** **François et al. (2017)** [redundant digital + analog displays combine exact reading and trend benefits] & **Kappauf & Smith (1950)** [coarser divisions aid reading speed]; **P1/P14** **Kim, Prinzel, Kaber et al. (2011)** [U-shaped clutter trend: both *too cluttered* and *too sparse* without threshold context degrade stability]; **P2** **ISO 15008:2017** [`≥20 arcmin` automotive character height benchmark]; **P5/P14** **Warrick & Grether (1948)** [`MCREXD-694-17`: uniform pointer alignment speeds anomaly detection] & **Goettl, Wickens, & Kramer (1991)** [integral vs. separable display task match]; **P7–P9** **Mejdal, McCauley, & Beringer (2001)** `DOT/FAA/AM-01/17`, **Yeh, Swider, Jo, & Donovan (2016)** `DOT/FAA/TC-16/56`, and **Tullis (1983/1984)** [*Overall Density*, *Local Density* within `5°`, *Grouping*, *Layout Complexity*]; **P11–P12** **ISO 15008:2017** [`5:1` night, `3:1` twilight/day, `2:1` direct-sun minimums].)*

*(Cross-attributions of **FAA HF-STD-001B §5.6** to Principles 1–12: **P1** `§5.6.3.3.7.2` bars over pie/radial for magnitude, `§5.6.3.3.1.12` 7-to-5 o'clock dial rule; **P2** `§5.6.2.5.6.5–6` ANSI visual-angle sizing, `§5.6.2.11.4.11` attached units; **P3** `§5.6.1.3.17`, `§5.6.2.8.2`, `§5.6.3.3.6.2`; **P4** `§5.6.1.1.6`, `§5.6.3.3.1.18–20`; **P5** `§5.6.3.3.6.3`, `§5.6.3.3.6.5` centered zero on deviation bars, `§5.6.3.3.1.9`; **P6** `§5.6.6.2.1.5`, `§5.6.3.3.1.3`; **P7** `§5.6.6.1.4` functional color only, `§5.6.6.2.4.3` reserved meanings, `§5.6.6.2.7.3` ≤4 colors/screen; **P8** `§5.6.1.4.1–2`, `§5.6.3.1.2`; **P9** `§5.6.1.1.1–3`, `§5.6.1.3.3`, `§5.6.2.1.1`; **P10** `§5.6.1.1.8`, `§5.6.3.2.2.18` frozen indicator, `§5.6.3.3.3.6` projected/estimated coding; **P11–12** `§5.6.2.2.1` Exhibit 5.6.2.2.1 `>7:1` bright / `3:1–5:1` dark contrast, `§5.6.6.2.5.2` avoided color pairs, `§5.6.6.2.6.3` `≥100 ΔE Yu'v'`, `§5.6.6.3.2–3` ≤3 brightness levels at `2:1` steps.)*

### Character-height reference (MIL-STD-1472H §§5.17.18.2, 5.17.18.6)

For the Supra's commonly described 8.8″ `1280 × 480` panel (~155.3 PPI, pixel
pitch ~0.164 mm; active area ~209 × 78 mm). Use **actual visible capital-letter
height**, not CSS `font-size`.

| Assumed eye-to-display distance | 2.9 mrad minimum | 4.5 mrad preferred |
| --- | ---: | ---: |
| 600 mm | 1.74 mm · 11 px | 2.70 mm · 17 px |
| 700 mm | 2.03 mm · 13 px | 3.15 mm · 20 px |
| 800 mm | 2.32 mm · 15 px | 3.60 mm · 23 px |

*(2020 base model 6.5″ `800 × 480` unit is ~143.5 PPI: 12/18 px at 700 mm,
14/21 px at 800 mm. Confirm installed unit before applying the 8.8″ figure.
Compare **FAA HF-STD-001B §§5.6.2.5.6.5–5.6.2.5.6.6** [ANSI 1988], which is
stricter: **16 arcmin minimum / 20–22 arcmin preferred** — **~20 px min @
700 mm / ~23 px min @ 800 mm**, and **~28–31 px preferred @ 800 mm** actual
cap height on the 8.8″ panel.)*

### Parked-car optical validation checklist (SAE J1757-1)

1. **Night (`~10 lx`):** zero harsh cockpit glare; `Blue`/`Green`/`Amber`/`Red`/`Muted` distinct.
2. **Twilight (`~250 lx`, night dimming on):** foregrounds stay crisp during transition.
3. **Diffuse daylight (`~5–10 klx`):** check every color-on-dark pair and white-shirt VCSS reflections.
4. **Direct sunlight (`~45 klx`):** confirm hero digits, units, and bar fills survive a glare streak.
5. **Off-axis driver eye cone:** test from real seat position (center screen sits right of driver; default `20°` off-normal + extremes).
6. **Polarized sunglasses:** test manually on-car (excluded from SAE J1757-1 §1).

## Evidence and how far it applies

Each principle draws on a different kind of evidence — controlled lab/simulator studies, historical Air Force panel tests, metrology specs, or certification handbooks. Showing **how each recommendation was derived** keeps us from overclaiming beyond its test setup.

### Empirical studies

| Source | How derived | Core finding used | Limit of applicability |
| --- | --- | --- | --- |
| **Liu & Shen (2025)** (`P1`, `P14`) | 30 postgrad students (22–25) reading static laptop graphics (`2 s` / `4 s` exposure) | Semicircles & horizontal bars beat circles; progress bar beat pointer alone; coarser ticks faster | No driving, motion, glare, vibration, color coding, or digit+bar condition; treat exact stats cautiously (abstract/table inconsistencies) |
| **François et al. (2017)** (`P1`) | Simulated truck-driving study comparing digital, analog & redundant speedometers | Digital wins exact/threshold reads; analog wins dynamic change detection; **redundant (digital + analog)** combines both | Tested *speedometers* for truck driving — not fluid/oil gauges *(full-text `ms` stats not verified from abstract)* |
| **Warrick & Grether (1948)** (`P5`, `P14`) | USAF AMC memo report (`MCREXD-694-17`) on engine instrument-panel check-reading | Uniform pointer alignment across dial arrays speeds detection of an out-of-range gauge | Legacy analog cockpit dials; expanded by White, Warrick, & Grether (1953) *(exact `%` figures unverified from summary)* |
| **Kappauf & Smith (1950)** (`P1`, `P14`) | USAF AMC multi-part dial legibility series (`AF TR 5914`) | Coarser major divisions and adequate spacing per graduation reduce reading & interpolation errors | Static aircraft dial tests *(exact `0.06 in / 1.5 mm` per-unit threshold not verified from DTIC PDF)* |
| **Goettl, Wickens, & Kramer (1991)** (`P5`) | 3 lab experiments: extrapolation (Exp 1), focused perception (Exp 2), multiple-cue judgment (Exp 3) | Integral displays win integrated tasks; separable displays win focused single-variable & selective-attention tasks | Abstract graphical cues, not literal automotive G-meters or fluid bars |
| **Tsimhoni, Yoo, & Green (1999)** (`P19`) | UMTRI visual-occlusion simulator across straightaways vs. curves | Curvature sharply raises visual demand; glances compress when road demand rises | `500 ms` was the occlusion *road-glimpse shutter interval*, not a universal curve glance limit |
| **Van der Burg et al. (2025)** (`P19`) | Fighter-simulator visual-tracking task with HMD | Head-aiming degraded attitude control & raised roll-reversal errors *regardless of clutter* | Military HMD flight task; supports minimizing off-road glance frequency |
| **Kim, Prinzel, Kaber et al. (2011)** (`P1`, `P14`) | Flight-deck HUD clutter & pilot performance study | U-shaped clutter trend: both *over-cluttered* and *too-sparse* (missing threshold context) hurt stability | Aviation HUD symbology; applied as design logic for pairing digits with limit markers |
| **Tullis (1983/1984)** (`P9`, `P16`) | Review + Ph.D. empirical model of alphanumeric screen formatting | Defines *Overall Density*, *Local Density* (`5°` circle), *Grouping*, and *Layout Complexity* | Desktop alphanumeric screens — useful as objective SVG/DOM clutter checks, not driving glance proof |

### Standards, metrology & synthesis frameworks

| Source | How derived | Core rule used | Limit of applicability |
| --- | --- | --- | --- |
| **ISO 15008:2017** (`P2`, `P11–12`, `P16`) | Automotive ergonomics committee standard for in-vehicle dynamic displays | Contrast floors: `5:1` night, `3:1` twilight/day, `2:1` sun; `≥20 arcmin` text; stroke ratio `10–20%` (`1:10–1:5`) | Verified from publisher previews only; floors are looser than FAA `>7:1` — still requires on-car glare checks |
| **SAE J1757-1 (2021)** (`P11–12`) | Automotive display optical metrology & reflection modeling standard | Glare collapses contrast (`17.6:1 → 5.6:1 @ 10 klx → 2.0:1 @ 45 klx`); `10:1` luminance balance; `20°+` off-axis cone | **Measurement methods**, not mandatory pass/fail limits; excludes polarized sunglasses |
| **FAA HF-STD-001B §5.6** (`P1–17`, `P20`) | Public-domain aviation / ATC workstation CHI standard (pp. 246–401) | `≤1 Hz` readable digits vs. `2–5 Hz` gross graphics, axis/scale rules, achromatic-first coding, non-blinking text, exception-based normal states | Workstation/ATC scope — not a driving study; applied as guidance, not aviation certification |
| **NHTSA DOT HS 812 360 (2016)** (`P1`, `P7`, `P17`) | Synthesis of driver-vehicle interface human-factors research | Fit form to task, low glance demand, `≤4` color codes with redundant non-color cues | Guidance, not a compliance standard |
| **MIL-STD-1472H** (`P2`) | DoD human-engineering standard (`§§5.17.18.2 / .6`) | `2.9 mrad` (`10'`) min / `4.5 mrad` (`15.5'`) preferred actual visible cap height | Character sizing only — not a compliance assessment |
| **Wickens & Carswell (1995)** (`P3–9`) | Aviation/process-control literature synthesis (*PCP*) | Proximity Compatibility Principle: group integrated tasks, keep status local, align emergent features | Cross-domain layout logic — validate on-car |
| **Rasmussen (1983)** (`P18`) | Cognitive-engineering taxonomy (*SRK*: Signals, Signs, Symbols) | High workload favors rule-based *Signs* (pre-computed status) over knowledge-based math on raw *Symbols* | Conceptual framework, not an empirical driving test |
| **Stokes, Wickens, & Kite (1990)** (`P19`) | SAE/NASA cockpit-to-car display review | Command vs. status cues and peripheral steering competition from off-axis screens | 1990 literature review; precedes modern high-DPI capacitive automotive panels |
| **Mejdal, McCauley, & Beringer (2001)** / **Yeh et al. (2016)** (`P7–9`, `P20`) | FAA synthesis reports (`DOT/FAA/AM-01/17`, `DOT/FAA/TC-16/56`) | MFD data density, alerting/prioritization, and flight-deck display/control conventions | Aviation MFD scope; system-level menu/location rules kept outside this per-screen guide |

## Color semantics and trackday thresholds (`Warn` / `Critical`)

Use the same color meaning across every page so a glance transfers directly:

- **Blue:** cold / warmup phase (`<176°F / 80°C` for fluids) and G-load
  underdriving (`≤0.90 g`).
- **Green:** normal on-track operating range for fluids/pressure, and G-load at
  or above the illustrative `1.00 g` reference (non-alert).
- **Amber (`Warn`):** approaching a limit; monitor closely or prepare for a
  cool-down lap.
- **Red (`Critical`):** limit exceeded; take protective action (cool-down lap
  or park/inspect).
- **Muted gray + explicit badge (`STALE` / `NO DATA` / `NO SOURCE`):** signal
  age or unavailability; never styled green or zero.

| Signal | Cold (Blue) | Operating (Green) | Warn (Amber) | Critical (Red) | Source Key |
| --- | --- | --- | --- | --- | --- |
| Oil Temp (`DME 4402`) | `<176°F` (`80°C`) | `176–256°F` | `257°F` (`125°C`) | `275°F` (`135°C`) | `value_limits.h` + HPA + paddock |
| Coolant Temp (`DME 4300`) | `<176°F` (`80°C`) | `176–238°F` | `239°F` (`115°C`) | `248°F` (`120°C`) | `B58O1` ROM + `value_limits.h` |
| Trans Temp (`DME 4650`, 8HP51) | `<176°F` (`80°C`) | `176–229°F` | `230°F` (`110°C`) | `248°F` (`120°C`) | `zf.com` + 8HP + `value_limits.h` |
| Radiator Outlet (`DME 5890`) | `<140°F` | `140–219°F` | — | `220°F` | `value_limits.h` |
| Intake Air (`DME 580F`) | — | `<122°F` | `122°F` (`50°C`) | `150°F` | `value_limits.h` |
| Oil Pressure (`DME 4436*`) | — | `≥45 PSI` *(or gray `IDLE` `<2k RPM`)* | `<45 PSI` (`≥2k RPM`) | `<35 PSI` (`≥2k RPM`) | Balanced static + B58 logs* |

Key notes (defaults live in [`tokens.json`](tokens.json); checks are inclusive `>= Warn`, `>= Critical`):
- **Coolant:** kept above stock `B58O1` Eco target (`221°F / 105°C`) to avoid false cruise/cooldown alarms; tighten `Warn` to `221°F` only on lowered `85–90°C` custom track maps. Gate high-coolant alerts on running/speed state (MoTeC pattern, e.g., `>50 km/h` for `30 s`) to prevent pit-lane heat-soak nuisance alarms.
- **Oil Temp:** `176°F` clears cold moisture; `257°F` sits inside HPA's `120–130°C` viscosity-thinning zone (pressure drop, not instant breakdown, is the main risk).
- **Trans Temp:** `zf.com` LifeguardFluid 8/9 warns sustained high temp accelerates aging (no single bulk max published; `86–122°F` is service fill-check only). Secondary 8HP docs place Hot Mode near `130–135°C` and fault/limp near `140–145°C` *(verify `GA8HP51Z` in ISTA)*.
- **Oil Pressure (`*`):** default uses balanced **static `Crit <35 · Warn <45 PSI`** on a non-sliding `0–100 PSI` bar so hero digits and bar position match 1:1 with zero mental math. Below **`2,000 RPM`**, alerts pause and the bar/badge turn **muted gray (`IDLE`)** while keeping live white digits (distinct from `STALE`/`NO DATA`). `2026-12-12` idle scan (`2,499 hPa`) matches the `B58O1` ROM's `2,500 hPa` idle target (see [`SIGNAL_SOURCE_CATALOG.md`](SIGNAL_SOURCE_CATALOG.md)); abs-vs-gauge still needs an engine-off check against `22 42 01`.

### Cross-source temperature limit comparison

Independent check (2026-12-28). Values are terse starting points; caveats follow below.

| Fluid / System | Carroll Smith | HP Academy | AiM RS3 / MoTeC | Stock `B58O1` ROM (`00005D55508C05`) | Starting Default |
| --- | --- | --- | --- | --- | --- |
| **Engine Oil** | `~194°F` (`90°C`) baseline | Opt `212–230°F`; track `212–248°F`; warn `>248–266°F` | No factory default; user configs `250–275°F` | Target pressure `36.3 PSI` idle → `79.8 PSI` `≥5.5k RPM` | `<176` / `257` / `275°F` |
| **Engine Coolant** | `~194°F` (`90°C`) baseline | Sweet `194–203°F`; safe `185–221°F` | No factory default; docs `95–100°C`, user `221–240°F` | Eco `221°F`; Norm `203–208°F`; High `189–194°F`; Max `187°F`; 100% fan `+18°C` | `<176` / `239` / `248°F` |
| **Gearbox (8HP51)** | Cooler above `~250°F` | — | Unconfigured; user `240–266°F` | Normal `176–212°F`; Hot Mode `~266–275°F` (8HP docs) | `<176` / `230` / `248°F` |
| **Differential** | Cooler above `~250°F` | — | Unconfigured; user `250–275°F` | No A90 source yet | Ref only (`~250/275°F`) |
| **Brake Fluid** | Below wet boiling pt | — | Not logged via fluid thermistor | — | Not in mockup |

Caveats:
- **Carroll Smith** (*Prepare/Tune/Engineer to Win*): reflects 1970s–80s oils/engines; exact upper bounds not verified verbatim here.
- **AiM RS3 / MoTeC:** neither ships universal factory defaults; listed numbers are common user/team configs.
- **`B58O1` ROM (`00005D55508C05`):** decoded from `dmacpro91/BMW-XDFs/B58gen2/` — reference Gen 2 stock ROM (verify exact A90 Supra SW ID before treating as A90-identical). Fan PWM hits `50%` at `+13..16°C` and `100%` at `+18°C` above target (`235°F` Normal / `253°F` Eco).

### Cross-platform oil pressure reference (compact summary)

Squashed reference from community logs & published minimums to sanity-check the placeholder curve (`Crit = clamp(RPM/100, 15, 50)`, `Warn = Crit + 10 PSI`, replacing SupraLink's unvalidated `18 + 0.007×RPM` / `+5 PSI` heuristic):

| Platform | Hot Idle (PSI) | Cruise / WOT (PSI) | Floor / Rule |
| --- | --- | --- | --- |
| **BMW B58 / B58TU** *(variable vane)* | `20–35` *(30–40 abs)* | `40–60` / `70–83` | `~10` idle; DME mapped target |
| **BMW S58** *(variable + scavenge)* | `30+` | `50–70` / `80+` | DME mapped floor |
| **BMW N54 / N55 / S55** | `25–40` | `45–65` / `65–85` | `21.8` (`1.5 bar`) idle; `58–87` high RPM |
| **Porsche 911 / GT** *(wet / dry)* | `15–25` / `30–45` | `64–73` / `67–75+` | `59` min @ `5k RPM` (`176°F`) |
| **Chevy LS3** *(wet / dry)* | `20–30` / `45–50` | `36–45` / `45–65` | `6–9` cluster warn |
| **Ford Coyote 5.0** | `15–45` | `60–85` / `80–95+` | `10–15` idle; `30–40` @ `2k` |
| **Honda K20 / K24** | `15–30` | `50–70` / `75–85` | `10.1` idle; `43.5` @ `3k` |
| **Subaru FA20 / FA24** | `13–20` | `50–70` / `60–76` | `10 PSI/1k` capped at `60` |

- **HPA method:** log your own hot engine baseline and set `Warn` ~`15–20%` below normal hot pressure (`0.5–1.0 s` persistence filter, matching **P20**). Verify `DME 4436` abs-vs-gauge on-car before shipping.

### G-meter direction and performance reference

The **Trackday all-in-one** mockup (`previews/trackday-gauges.html`) uses a
single unified **`1.5 g` max scale** (`r = 124` inside the `468 × 448` card)
with neutral white/gray **`0.5` / `1.0` / `1.5`** rings and labels:

- **3 layouts:**
  - *Clean rings* — dotted/hairline crosshair with `BRK`, `ACC`, `L`, `R` placed outside the `1.5 g` circle.
  - *Cardinal peaks (Porsche/AMG/C8)* — sparse `0.25 g` dot axes with all 4 direction labels (`BRK`, `ACC`, `L`, `R`) stacked outside alongside session peaks.
  - *Dual-axis bar cross (Ferrari-style)* — 4 neutral-framed segmented arms with `0.5`/`1.0`/`1.5` scale labels and cardinal peak ticks.
- **Color coding (non-alert coaching reference only):** reserved strictly for the live ball, tracers, active bar-cross segments, and readouts — **neutral white live ball (`#f7fbfc`, dark halo) + cool-gray fading tracer (`#b4c5cc` → `#0b141a`)** through `0.90 g` (eliminating semantic clash with `Cold` `#37cafa`), smooth blend `0.90–1.00 g`, and **green (`#4ec496`)** at `≥1.00 g` (**not** a tire-grip limit, safe target, or calibrated traction envelope).
- **2×2 vitals grid order (`fe186b1`):** **`Oil Pressure`** (`priorityOrder #1`) sits top-left beside the G-meter paired horizontally with **`Oil Temp`** top-right; **`Coolant Temp`** sits bottom-left paired with **`Trans Temp`** bottom-right.
- **Tracers & persistence:** 4 selectable styles (*Line*, *Fading dots*, *Swept ribbon*, *Area slice* decaying origin-anchored wedge that skips degenerate triangles with `area2 > 2` and fades with `ageFrac^1.8` tail decay to avoid multi-lobe bowtie clutter) across 5 persistence presets (`0.5 s`, `2 s`, **`5 s` default**, `10 s`, `12 s`). **Peak envelope dots** were intentionally removed as distracting.
- **Fixed readout placement:** `LAT`, `LONG`, and derived `TOTAL` stay anchored at the bottom (never rotated to cardinal edges), keeping `-0.00` clamped to `0.00`.
- **Open on-car checks:** all traces and peaks are synthetic demos. Verify longitudinal sign convention (`BRK` up / `ACC` down) on the target vehicle before shipping directional labels; `DME 22 48 11` / `48 12` also responded on the `2026-12-12` idle scan as a potential non-CDS source candidate (rate/sign unverified moving).

## Related app screenshots: visual review

Concrete layout observations — not usability-study results, glance-time measurements, or signal-validity proof. Every bullet cites the applicable **Design Principle(s) (`P1`–`P19`)** directly so multiple backing sources aren't repeated in prose. Originally reviewed 2026-12-26; refreshed against `P1`–`P19` on 2026-12-29. Third-party images are linked from their public repositories rather than copied here.

### `kchan438/supralink` — 5-page GR Supra `1280 × 480` suite

![SupraLink Overview](https://raw.githubusercontent.com/kchan438/supralink/main/docs/screenshots/overview.png)
![SupraLink Oil and Cooling](https://raw.githubusercontent.com/kchan438/supralink/main/docs/screenshots/oil-and-cooling.png)
![SupraLink Intake and Fuel](https://raw.githubusercontent.com/kchan438/supralink/main/docs/screenshots/intake.png)
![SupraLink Ignition](https://raw.githubusercontent.com/kchan438/supralink/main/docs/screenshots/ignition.png)
![SupraLink G Meter](https://raw.githubusercontent.com/kchan438/supralink/main/docs/screenshots/g-meter.png)

Source: [kchan438/supralink](https://github.com/kchan438/supralink) (`docs/screenshots/`). Strongest A90 `DME` + `CDS` + Vehicle-service catalog.

**Good:**
- Calm dark surfaces with clear grouping across Overview, Oil & Cooling, and Intake & Fuel (P3, P8, P12)
- Single primary boost semicircle paired with clean horizontal vital bars (P1)
- Aligns all 6 cylinder comparisons around a shared zero and honestly warns they are not knock-retard corrections (P5, P10, P14)
- Calm circular G-meter keeping signed `LAT`/`LONG` alongside derived `TOTAL` (P5, P18)
- Latches red footer alerts until opened so transient boundary dips don't silently clear warnings mid-lap (P20)

**Bad:**
- `Overview` promotes `RPM` alongside vitals even though the cluster already shows it (P17)
- Static `"Min 22 PSI"` label hides the dynamic RPM/temp oil-pressure floor, and `DME 4436` abs-vs-gauge remains unverified on-car (P10, P18)
- `Ignition` uses German `°KW` instead of `°CA`, and early caution fixture lacked recomputed median + muted stale readout (P5, P10, P16)
- `G Meter` duplicates the circular plot with redundant horizontal bars, turning fore/aft load sideways (P1, P5, P9)
- Skinny pedal indicators and persistent bottom nav bar shrink usable `480 px` height (P9, P11, P19)
- No single Trackday all-in-one page pairing G-load with the 4 critical vitals (P3, P19)
- Early caution examples mixed amber labels with red/critical values (`260°F` oil, `240°F` coolant, `17 PSI` oil P) without clear `Crit > Warn` / `Oil P > Coolant` hierarchy (P6, P7, P20)

### Supra Performance HUD — GR Supra factory windshield HUD

![Supra Performance HUD Converge layout](https://raw.githubusercontent.com/bryanmishkin/supra-native-hud/main/docs/design/v21/converge.png)

Paired-receiver capture with simulated telemetry (not a windshield photo). Valid HUD context, not a centre-screen layout. [Context](https://github.com/bryanmishkin/supra-native-hud/blob/main/docs/SCREENSHOTS-2.2.md).

**Good:**
- Sparse bright glyphs on pure black preserve night luminance balance (P12, P15)
- Mirrored `RPM` and `PSI` bars converge symmetrically on `[3] GEAR` (P3, P5)
- Windshield HUD placement keeps forward vision on the road — valid cluster-duplication exception (P17, P19)

**Bad:**
- `6500 RPM` and `14.5 PSI` sit tightly above `403 HP` / `320 TQ` in identical white block text (high local crowding) (P3, P9, P16)
- Decorative orange brackets/tips mimic `Warn` hues during normal operation (P7, P15)

### GR Deck — dense telemetry page (`1280 × 480` preview)

![GR Deck telemetry display](https://raw.githubusercontent.com/TBK-Labs/gr-deck/main/docs/previews/gr-telemetry.png)

Published `1280 × 480` preview. [Project](https://github.com/TBK-Labs/gr-deck).

**Good:**
- Large aligned primary numbers across the top row (P2, P8)
- `C1–C6` piston bars share one aligned enclosure for quick cylinder comparison (P3, P5)

**Bad:**
- Giant central engine schematic scatters `OIL TEMP`/`OIL PRESSURE` far from `BOOST`/`RPM` and adds severe decorative clutter (P3, P4, P9, P19)
- Dim dark-red `7–8k` RPM segments and faint gridlines collapse in daylight glare (P11, P12)
- Red rings highlight `24.6 PSI`, `C2`, and `MHD+ VALVE OPEN` identically — severe cue conflict with zero `Crit > Warn` priority (P6, P7, P15, P20)
- Centre-screen `RPM` and redline scale duplicate the primary cluster tachometer (P17)

### FuelDeck — single-decision fuel-mix utility

![FuelDeck fuel-mix screen](https://raw.githubusercontent.com/Daemon125/FuelDeck/master/docs/screenshot.jpg)

Real garage photo. [Project](https://github.com/Daemon125/FuelDeck).

**Good:**
- Pre-computes exact blend action (`E85 2.2 gal` | `91 octane 0.8 gal`) inside one hero container with inputs directly underneath (P3, P4, P18, P19)
- Bold thick white digits survive a real diagonal panel reflection (P2, P11)
- Zero duplication of primary cluster basics (RPM/speed/gear) (P17)

**Bad:**
- Medium-blue card background reduces contrast ratio vs. dark charcoal panels (P11, P12)
- `Target E50` sits detached outside the hero card (P3, P4)
- Forecast `After fill E50` shares identical white styling with live sensor values (`In tank`, `Ethanol now`), blurring live vs. predicted state (P10)

### IDRIVE GAUGE APP — rendered engine preview

![IDRIVE GAUGE APP engine screen](https://raw.githubusercontent.com/MGD4096/Gauge-App-for-NBTEvo-and-EntryNav2/main/res/preview_en.png)

Script-rendered preview (README notes NBT Evo QNX build is untested on-car). [Project](https://github.com/MGD4096/Gauge-App-for-NBTEvo-and-EntryNav2).

**Good:**
- Clean functional pairing: left column aligns `Coolant` + `Engine oil` on matching geometry; right pairs `Power` + `Torque` (P3, P5, P14)
- Center cleanly separates G-force (`1 g`/`2 g` rings + vector line + signed `lat.`/`long.`) (P3, P5)

**Bad:**
- Paints every healthy readout blue (`92°C`, `104°C`, `193 PS`, `0.62 g`, `D3`), erasing cold-vs-operating meaning (P7, P15)
- Dim gray scale numbers (`50`, `130`, `1 g`, `2 g`, `P R N`) wash out in diffuse daylight (P11, P12)
- Red arcs omit numeric `Warn`/`Critical` labels, and duplicated max markers + text add ink (P4, P9, P14)
- Displays `D3` / `P R N`, duplicating cluster gear selection (P17)

### Sport HUD — BMW F30 windshield HUD sim

![Sport HUD rev-band and tire-pressure examples](https://raw.githubusercontent.com/ronpyvn/nbtevo-hud-sport/main/docs/hud-temps.png)

BMW F30 NBT Evo windshield HUD simulation (not A90 centre screen). [Project](https://github.com/ronpyvn/nbtevo-hud-sport).

**Good:**
- Aligns `OIL` and `COOLANT` bars horizontally at identical width and baseline (P1, P3, P5)
- Uses `-- °C` rather than `0` for unavailable data (P10)
- Windshield HUD rev-band placement is a valid cluster-duplication exception (P17)

**Bad:**
- Severe cue conflict: healthy `OIL 111°C` and `COOLANT 94°C` fill the left side solid **red**, erasing `Crit > Warn` priority when temperatures actually spike (P6, P7, P15, P20)
- Bright yellow-to-orange full scale remains lit underneath `-- °C` dashes (P10, P15)

### `inotbarnacle/iDriveDeck` — emulator screenshots (`v0.7.20`)

Emulator captures marked `"Simulated telemetry"`. Linked rather than copied. [Project](https://github.com/inotbarnacle/iDriveDeck).

![iDriveDeck BoostDeck bar layout](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/boostdeck.png)
![iDriveDeck BoostDeck circular gauges](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/boostdeck-circular-gauges.png)
![iDriveDeck WarmDeck](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/warmdeck.png)
![iDriveDeck SportDeck](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/sportdeck.png)
![iDriveDeck ShiftDeck](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/shiftdeck.png)
![iDriveDeck LaunchDeck](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/launchdeck.png)

**Good:**
- `BoostDeck` bar layout preserves large white numbers + thin progress bars on a short `480 px` screen (direct A/B win over circular variant) (P1, P2)
- `WarmDeck` uses spacious 3-card layout with cyan→green warmup coding and explicit target ticks (P1, P7, P18, P19)
- `ShiftDeck` and `LaunchDeck` apply clear single-task hero hierarchy (P2, P9)

**Bad:**
- `BoostDeck` circular variant shrinks every readout (`15.8 psi`, `10.5 deg`, `47.6 psi`, `2184 psi`) to fit inside rings (P1, P2)
- Uniform teal accent with no endpoints or `Warn`/`Critical` ticks makes critical vitals indistinguishable from tuning metrics with no alert priority (P4, P7, P14, P18, P20)
- `WarmDeck` omits max scale and upper `Warn`/`Critical` markers and doesn't name which fluid is still cold (P4, P14, P18)
- `SportDeck` G-plot is small and unlabeled (no ring values, axes, or trail), and 4 vital cards are bare numbers with no range bars or limits (P4, P14, P18)
- Five persistent bottom buttons consume vertical space on `480 px` while driving (P9, P19)
- `ShiftDeck` omits `s` unit on `LaunchDeck` hero `4.78`, flips cyan→indigo→dark-red hue meaning, and duplicates cluster `RPM`/speed/gear alongside `SportDeck`'s `Engine RPM` (P2, P7, P8, P11, P17)

### `inotbarnacle/iDriveDeck` — real in-car photos (BMW EntryNav2)

Real EntryNav2 cabin photos (useful daylight/glare evidence, not A90 NBT Evo). [Photo folder](https://github.com/inotbarnacle/iDriveDeck/tree/main/source/entrynav/images).

![iDriveDeck real daylight glare](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/source/entrynav/images/01_boostdeck_daylight.jpg)
![iDriveDeck real closeup blue theme](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/source/entrynav/images/02_boostdeck_closeup.jpg)
![iDriveDeck real ShiftDeck night](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/source/entrynav/images/05_shiftdeck.jpg)
![iDriveDeck real BoostDeck night amber](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/source/entrynav/images/06_boostdeck_night.jpg)
![iDriveDeck real BoostDeck ambient](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/source/entrynav/images/07_boostdeck_ambient.jpg)

**Good:**
- Unavailable `Transmission` (`02`) and `AFR` (`06`/`07`) render clean dashes (`—`) instead of `0` (P10)
- `05_shiftdeck` bold white digits use balanced strokes and open tracking that read crisply at night without halation; bright shift ticks (P2, P12, P16)
- Warm amber-on-black night UI stays comfortable relative to cabin ambient lighting (P12)

**Bad:**
- `01_boostdeck_daylight`: diagonal reflection wipes out thin text labels (under ~1:10 stroke ratio) faster than solid bars (P2, P11, P16)
- `02_boostdeck_closeup`: uniform pale blue hides near-critical `Intake air 144.1 °F` next to healthy `183.6 °F` coolant (P7, P15, P18)
- `06`/`07` night amber theme colors **every healthy bar amber/orange**, erasing `Warn` meaning — `Oil pressure 1.0 bar` looks identical to healthy `101.0 °C` coolant (P7, P15)
- `05_shiftdeck`: decorative angled chrome lines, widely separated `SPEED`/`SHIFT AT`, and centre-screen `SPEED` + `7–8k` RPM duplicating the primary cluster (P3, P9, P17)

### `CalgonDD/Custom-ID6-Apps` — 18-app NBT Evo ID6 suite

Two tested cars (`F22`), several apps partly tested or untested. Linked rather than copied. [Project](https://github.com/CalgonDD/Custom-ID6-Apps).

![CalgonDD Boost](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/boost.jpg)
![CalgonDD Temps](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/apps-temps.jpg)
![CalgonDD Shift](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/apps-shift.jpg)
![CalgonDD Drive G-Force](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/drive-gforce.jpg)
![CalgonDD Drive Health](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/drive-health.jpg)
![CalgonDD Drive Tyres](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/drive-tyres.jpg)

**Good:**
- `Boost`: calm neutral white bars let selective amber `TRANS TEMP` (`104.7 °C`) and `INTAKE AIR` (`59.3 °C`) pop immediately (P7, P15, P16, P18)
- `Temps`: clear blue→white→green warmup progression with explicit target ticks (`85°`, `75°`, `40°`) (P7, P18)
- `Drive — G-Force`: honestly flags provenance (`not confirmed yet`), labels `1`/`1.5 g` rings with fading trail (P5, P10, P14)
- `Drive — Tyres`: clear spatial car diagram with explicit legend (`Cold <25°C, hot >80°C`) (P3, P4)

**Bad:**
- `Boost`: bottom banner claims `OK - ALL SYSTEMS NORMAL` while two tiles are lit amber (violates alert priority); duplicates `BOOST` as bar + arc; lacks numeric `Warn`/`Critical` ticks (P4, P6, P9, P14, P16, P20)
- `Temps`: ~260° arcs with ~40+ ticks add ink; dim red bands omit numeric limits; left sidebar steals driving width (P1, P9, P11, P14)
- `Shift`: jumps green→red without amber, duplicates bottom RPM bar, and duplicates cluster `GEAR 3`, `SPEED 73 MPH`, and `ENGINE 5260 RPM` (P7, P9, P17)
- `Drive — G-Force`: unverified hard-coded `BRAKE`/`ACCEL`, warning-red live dot/trail, and 5 competing peak cards (P7, P9, P10, P15)
- `Drive — Health`: parked-grade density; misfire underline lacks severity legend; all histogram bars stay blue even in high-temp bands (P4, P7, P9, P19)
- `Drive — Tyres`: paints all 4 car wheel outlines **green** even for cold (`18°C`) and hot (`86°C`) tires (cue conflict); leaves `Units` button on-screen (P6, P9)

### `NBTFoundry/nf-gauges` — LVGL gauge suite (`MPL-2.0`)

Test build explicitly marked **not yet run in a car**. Linked rather than copied. [Project](https://github.com/NBTFoundry/nf-gauges).

![NBTFoundry Engine](https://raw.githubusercontent.com/NBTFoundry/nf-gauges/main/docs/screens/engine.webp)
![NBTFoundry Temperatures](https://raw.githubusercontent.com/NBTFoundry/nf-gauges/main/docs/screens/temperatures.webp)
![NBTFoundry Fuel & Air](https://raw.githubusercontent.com/NBTFoundry/nf-gauges/main/docs/screens/fuel-air.webp)
![NBTFoundry Ignition](https://raw.githubusercontent.com/NBTFoundry/nf-gauges/main/docs/screens/ignition.webp)
![NBTFoundry Transmission](https://raw.githubusercontent.com/NBTFoundry/nf-gauges/main/docs/screens/transmission.webp)

**Good:**
- Calmest monochrome contrast with subtle live link/cadence pill (`• DME 24 HZ`) and minimal top chrome (P9, P10, P12, P15, P16)
- `TEMPERATURES` & `FUEL & AIR`: spacious 3×2 flat horizontal-bar cards with large numbers and quiet `MAX` tags (P1, P2, P3, P19)
- `IGNITION`: B58-correct **top-zero** aligned negative retard bars (`0.0°` ideal) separated cleanly from overall timing (P5, P14)

**Bad:**
- `ENGINE`: three ~260° circular arcs are slower to read than bars, and `1.01` (`λ`) / `38.3°` (`°CA`) omit units (P1, P2)
- Zero chromaticity coding or alert priority across `OIL 104°C`, `COOLANT 99°C`, and `CATALYST 574°C`, plus no scale endpoints or `Warn`/`Critical` zones (P4, P7, P14, P18, P20)
- `IGNITION`: omits numeric scale endpoints (`−6°` / `−12°`) and `Warn`/`Critical` color steps as retard grows (P4, P14, P18)
- `TRANSMISSION`: over-dense for driving (dyno + 4 speeds + 4 slips + 4 tire pressures + gear/mode/split/clutch/temp/steering), includes non-RWD `xDrive` panels, and duplicates cluster `GEAR S1` / `SPORT+` (P9, P17, P19)

### `pondntw/id6-deck-mods` — motorsport carbon theme (`MIT`)

PC-rendered preview for BMW F30 330e (`1280 × 480`). Linked rather than copied. [Project](https://github.com/pondntw/id6-deck-mods).

![pondntw id6-deck-mods Style D preview](https://raw.githubusercontent.com/pondntw/id6-deck-mods/main/images/style-d-preview.png)

**Good:**
- `SportDeck` upgrades bare vitals to aligned horizontal segmented bars with signed `LAT`/`LONG` readouts (P1, P3, P5)
- `WarmDeck` adds warmup countdown (`3:40`) plus actionable `2500 RPM` warmup cap — valid context, not a duplicate tach (P17, P18)

**Bad:**
- Bright orange-red across **every healthy bar, header, and stripe** destroys `Warn`/`Critical` salience — cold `OIL 48.0°C` matches warm `COOLANT 91°C` (P7, P15)
- Red card titles sit dimmer than white/gray text on dark panels, and carbon-weave background reduces quiet contrast (P9, P11, P12)
- Slanted segments add ink without scale labels; G-plot lacks ring values and trail (P4, P9, P14)

### Real in-car GR Supra photos (SupraMKV `#71`, text-only notes)

Three real A90 GR Supra 8.8″ NBT Evo ID6 photos from [SupraMKV post #71 (`hsu jason`, 2026-12-25)](https://www.supramkv.com/threads/id6-custom-apps.40658/post-666562) (not copied here).

**Good:**
- Bold white hero numbers survive direct cabin daylight (P2, P11)
- G-meter uses labeled concentric rings (`0.5 / 1.0 / 1.5 g`), calm blue dot, `LIVE` badge, explicit `CDS` provenance, and neutral `正向`/`反向` labels (P5, P7, P10, P14, P15)
- Key-off view cleanly shows `--` (not `0`) for unavailable `AFR` and ignition; `1.0 bar @ 0 rpm` corroborates checking `DME 4436` for atmospheric offset (P10)

**Bad:**
- Decorative user-selectable red/blue skins (`介面樣式`) destroy state and priority meaning — healthy oil (`103.0 °C`), coolant (`92.2 °C`), and warm intake (`53.3 °C`) all wear red rings (P7, P8, P15, P20)
- Tiny `°C` units inside rings vanish in glare; bare secondary numbers lack bars, endpoints, or `Warn`/`Critical` limits (P2, P4, P11, P14, P18)
- 5 permanent bottom buttons (~20% of `480 px`) and 4 left G-meter sidebar buttons crush usable display area (P9, P19)
- Signed-zero artifact (`-0.00 g CDS`) and missing `L`/`R`/`+g`/`−g` perimeter labels (P5, P14)
- Duplicates cluster `RPM` (secondary strip running; **primary hero tile** key-off) (P17)
- Decorative red diagonal stripes and unlabelled red arc tick on cold `25.8 °C` blue gauges (P6, P7, P9)

### `jza80aaa/supra-live` — GR Supra `1280 × 480` suite (`v0.8.6`)

PC-rendered simulated data (`v0.8.6` on-car unverified; closed-source decoders). Linked rather than copied. [Project](https://github.com/jza80aaa/supra-live).

![Supra Live DRIVE A center](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/center.png)
![Supra Live DRIVE B graph](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/graph.png)
![Supra Live DRIVE C twin](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/twin.png)
![Supra Live DRIVE D chrono](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/chrono.png)
![Supra Live caution alert](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/caution.png)
![Supra Live critical alert](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/critical.png)
![Supra Live SYSTEM engine schematic](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/engine.png)

**Good:**
- Source/transport pill (`HSFZ · MOST · CDS · DoIP`) and explicit `bar abs` label on oil pressure (P10)
- `DRIVE A`/`B` pair target (`目標`), delta (`差`), and `PEAK` right beside synced `−10 s .. 0 s` sparklines (P3, P4, P5, P18)
- Visual needle smoothing is strictly separated from raw un-interpolated digits, alerts, peaks, and USB logs (P10, P13)
- `caution`/`critical` banners separate `WARN` vs `CRIT` tiers using un-interpolated raw checks + redundant color/text phrasing; `SYSTEM` labels schematic views honestly (`模式表示`) (P6, P10, P13, P20)

**Bad:**
- Extreme density & clutter across `DRIVE A–D`: 18–25+ elements, 2 full-width chrome bars, version stamp, faux leather/hex bolts, spinning gears, and reciprocating pistons behind needles (P9, P15, P16, P19)
- Giant ~270° metallic-bezel dials waste ~60% of `480 px` height and repeat `RPM` 3 ways (needle + digits + `PEAK`) while shrinking vitals to tiny text (P1, P2, P9)
- Alert banners (`caution`/`critical`) leave the offending `BOOST` card **plain white** and all 18+ competing values at full loudness, breaking visual alert prioritization (P4, P6, P16, P19, P20)
- Red `DRIVE` tab, red needles, and red normal `BOOST` (`1.03 bar(g)` below target) collide with `CRITICAL` red; `DRIVE D` mixes 6+ hues (P7, P15)
- `BOOST` needle directly covers its own `1.0` scale label; microscopic triple sub-dial (`130` red limits) fails legibility; dim transport dots/ticks collapse in sun (P2, P9, P11, P14)
- `DRIVE A` and `DRIVE C` dedicate giant centre-screen bezels to duplicate cluster tachometers (P17)
- `SYSTEM` uses `°KW` instead of `°CA` (P5)

### Commercial OEM G-meter & multifunction gauge references (text-only)

Third-party OEM photos and copyrighted manuals are **not** copied here.

#### Mercedes-AMG G-meter
**Good:**
- Four bold cardinal peak/live numbers directly outside N/E/S/W endpoints (P3, P4, P19)
- Diagonal `0.5 / 1.0 / 1.5` ring labels keep both axes collision-free (P9, P14)

**Bad:**
- Checkered-flag background texture adds pure decorative noise behind rings (P9, P15)
- Dense minor crosshair hash marks slow mid-corner scanning (P9, P19)

#### Porsche 718 *Maximum G-Force*
**Good:**
- Ultra-minimal single ring with sparse dotted crosshairs and 4 bold cardinal peaks — instant single-glance read (P3, P4, P9, P15, P19)

**Bad:**
- Full-width bright red `Reset` bar beneath the plot mimics `CRITICAL` hue (P7, P15)

#### Dual-axis segmented bar cross (Ferrari-style `G FORCE`, `0–0.5–1`)
**Good:**
- Clear independent single-axis magnitude reading along 4 orthogonal arms (P1, P14)

**Bad:**
- Drops circular friction-circle rings, sacrificing 2D combined-vector integrality (P5)
- Glossy dome overlay invites specular glare (P11)
- Orange `0.5` ticks mimic `Warn` hue (P7, P15)

#### Koenigsegg G-Force
**Good:**
- Large, high-contrast minimal 3-ring radar plot with clean `ACCEL`/`DECEL`/`LEFT`/`RIGHT` symmetry (P3, P5, P9, P15)

**Bad:**
- Four redundant corner circular dials duplicate the plot and waste `480 px` strip area (P1, P9, P19)

#### Nissan GT-R R35 MFD (`Custom View 4` + *2013 Owner's Manual*, Sec. 10)
**Good:**
- Consistent 180° arcs with unobstructed centered hero digits and clear orange/red end-band tick hints (P1, P2, P8, P14)
- Manual explicitly documents road-slope zero bias and VDC/ABS indicator context (P10)

**Bad:**
- Dense 6-number outer crowns (`150, 180, 210, 240, 270, 300`) shrink labels below seat-distance minimums and crowd compact cards (P2, P9)
- 20 s "falling rain" scrolling timeline splits axes across separate charts and hides instantaneous combined grip — coaching/paddock only (P3, P5, P9, P19)

#### Ford Mustang (`Auxiliary Gauges`, S650)
**Good:**
- Explicit `Brake` / `Acceleration` / `Lat. G` labels paired with bold peaks and quiet text `Reset` (P4, P7, P15)
- Compact top-down car icon immediately grounds orientation (P3, P5)

**Bad:**
- Elongated hexagonal frame stretches horizontal axis wider than vertical, distorting vector magnitude and angle (P5, P14)
- Orange ticks mimic `Warn` hue; glossy screen + dim outline collapse in glare; no ring numbers (P4, P7, P11, P14, P15)

#### Chevrolet Corvette C8 (`G-Force`)
**Good:**
- True circular isotropic scale with 4 bold cardinal peaks and continuous radial envelope; calm non-alert cyan-blue palette (P3, P5, P7, P15)

**Bad:**
- Adjacent ~270° `Power`/`Torque` dials waste space and shrink `0 / 495 / 470` endpoints (P1, P2, P9)
- Blue ambient wallpaper behind the plot lowers daylight contrast (P11, P12)
- Permanent session-total ring locks in curb bumps instead of decaying over recent corners (P14)

#### Garmin GI 275 EIS (`010-GI275-09` — engine/telemetry views only; attitude/horizon omitted)
- [Main EIS (`719027-1.jpg`)](https://res.garmin.com/en_US/AVIATION/GI_275/719027-1.jpg) · [CHT/EGT bars (`719027-2.jpg`)](https://res.garmin.com/en_US/AVIATION/GI_275/719027-2.jpg) · [Lean Assist (`719027-3.jpg`)](https://res.garmin.com/en_US/AVIATION/GI_275/719027-3.jpg) · [Oil T exceedance (`719027-5.jpg`)](https://res.garmin.com/en_US/AVIATION/GI_275/719027-5.jpg)

![Garmin GI 275 Main EIS](https://res.garmin.com/en_US/AVIATION/GI_275/719027-1.jpg)
![Garmin GI 275 Oil T Exceedance](https://res.garmin.com/en_US/AVIATION/GI_275/719027-5.jpg)

**Good:**
- Whisker/range-band bars (`Oil P`, `Oil T`, `Fuel P`, `Fuel F`) use a crisp single-point white downward triangle over a fixed green safe band and red end caps — zero pill-cap rounding ambiguity and zero per-segment color flip on healthy readings (P1, P6, P14)
- Exceedance state (`719027-5.jpg`) uses inverse-video red backing on the `Oil T` label + `250°F` digits + red triangle while keeping the green range band honest — strong non-color cue parallel to our `4 px` border + badge (P6, P16)
- Normal state stays visually quiet with zero decorative red/amber, compact 4-row vertical packing suits a `480 px`-tall screen, and multi-cylinder CHT/EGT bars align on shared axes with hottest-cylinder inverse highlighting (P3, P5, P9, P16, P19)

**Bad:**
- Whisker rows omit numeric scale endpoints/ticks, so the reader cannot judge exact margins without the digits (P4, P14)
- Each row uses an unstated, non-uniform scale (defeating vertical position comparisons across rows) and `Fuel P` shows red end caps with no green normal band (P10, P14)
- Small triangle markers (~8–10 px in the product render) are fragile in cabin sun glare, two-state (green/red) bands omit an amber `Warn` pre-limit zone, and Garmin's product page notes flashing exceedances — conflicting with non-blinking readable text if applied to digits (P2, P11, P15, P18, P20)

#### C-130T Hercules EIDS (Engine Instrument Display System — Navy avionics upgrade)
- [SMNewsNet article](https://smnewsnet.com/archives/419831/c-130t-hercules-upgrades-reduce-maintenance-improve-reliability/) · [EIDS photo (`thumb_EIDS20After.jpg`)](https://smnewsnet.com/wp-content/uploads/2017/05/thumb_EIDS20After.jpg)

![C-130T Hercules EIDS](https://smnewsnet.com/wp-content/uploads/2017/05/thumb_EIDS20After.jpg)

**Good:**
- Heterogeneous bottom-panel parameters (`OIL PRES`, `OIL TEMP/FLAP`, `HYDRAULIC PRES`) normalize safe green bands vertically across all engines so an out-of-range pointer pops instantly as an emergent outlier (P3, P5, P18)
- Alert boxes flip border color directly around the numeric readout (red outline for `0 PSI` / out-of-range, white outline for normal `3080` / `2960 PSI`) with zero decorative red/amber chrome (P6, P7, P16)
- Top 4-engine dials keep identical scales, crisp white needles, and green/red limit arcs per row so cross-engine anomalies stand out immediately (P5, P8, P14)

**Bad:**
- Very high panel density (28+ instruments across two square bezels) works only for a dedicated flight crew / multi-engine engineer, far exceeding a single-glance automotive driving budget (P9, P19)
- Vertical chevron/whisker markers omit numeric scale ticks and are small for off-axis automotive sun glare (P2, P4, P11, P14)
- Top-row analog circular dials sacrifice space vs. horizontal bars for quick magnitude reading (P1)

### Consolidated Good / Bad comparison matrix (`P1`–`P20` — 13 aftermarket + 9 OEM/avionics)

| Sample set (provenance) | Good (principles met) | Bad (principles violated) |
| --- | --- | --- |
| **`kchan438/supralink`** (5-page A90 suite) | P1, P3, P5, P8, P10, P12, P14, P18, P20 | P1, P5, P6, P7, P9, P10, P11, P16, P17, P18, P19, P20 |
| **Supra Performance HUD** (receiver sim, HUD) | P3, P5, P12, P15, P17, P19 | P3, P7, P9, P15, P16 |
| **GR Deck** (`1280×480` preview) | P2, P3, P5, P8 | P3, P4, P6, P7, P9, P11, P12, P15, P17, P19, P20 |
| **FuelDeck** (real garage photo) | P2, P3, P4, P11, P17, P18, P19 | P3, P4, P10, P11, P12 |
| **IDRIVE GAUGE APP** (rendered preview) | P3, P5, P14 | P4, P7, P9, P11, P12, P14, P15, P17 |
| **Sport HUD** (BMW F30 HUD sim) | P1, P3, P5, P10, P17 | P6, P7, P10, P15, P20 |
| **`iDriveDeck` emu** (`v0.7.20`, sim) | P1, P2, P7, P9, P18, P19 | P1, P2, P4, P7, P8, P9, P11, P14, P17, P18, P19, P20 |
| **`iDriveDeck` real photos** (EntryNav2) | P2, P10, P12, P16 | P2, P3, P7, P9, P11, P15, P16, P17, P18 |
| **`CalgonDD/Custom-ID6-Apps`** (2 F22s + sim) | P3, P4, P5, P7, P10, P14, P15, P16, P18 | P1, P4, P6, P7, P9, P10, P11, P14, P15, P16, P17, P19, P20 |
| **`NBTFoundry/nf-gauges`** (test build, not on-car) | P1, P2, P3, P5, P9, P10, P12, P14, P15, P16, P19 | P1, P2, P4, P7, P9, P14, P17, P18, P19, P20 |
| **`pondntw/id6-deck-mods`** (rendered preview) | P1, P3, P5, P17, P18 | P4, P7, P9, P11, P12, P14, P15 |
| **SupraMKV `#71`** (real A90 8.8″ photos) | P2, P5, P7, P10, P11, P14, P15 | P2, P4, P5, P6, P7, P8, P9, P11, P14, P15, P17, P18, P19, P20 |
| **`jza80aaa/supra-live`** (`v0.8.6`, PC sim) | P3, P4, P5, P6, P10, P13, P18, P20 | P1, P2, P4, P5, P6, P7, P9, P11, P14, P15, P16, P17, P19, P20 |
| **Mercedes-AMG G-meter** (OEM, text-only) | P3, P4, P9, P14, P19 | P9, P15, P19 |
| **Porsche 718 *Maximum G-Force*** (OEM, text-only) | P3, P4, P9, P15, P19 | P7, P15 |
| **Dual-axis bar cross** (Ferrari-style OEM, text-only) | P1, P14 | P5, P7, P11, P15 |
| **Koenigsegg G-Force** (OEM, text-only) | P3, P5, P9, P15 | P1, P9, P19 |
| **Nissan GT-R R35 MFD** (`View 4` + manual) | P1, P2, P8, P10, P14 | P2, P3, P5, P9, P19 |
| **Ford Mustang** (`Auxiliary Gauges`, OEM, text-only) | P3, P4, P5, P7, P15 | P4, P5, P7, P11, P14, P15 |
| **Chevrolet Corvette C8** (`G-Force`, OEM, text-only) | P3, P5, P7, P15 | P1, P2, P9, P11, P12, P14 |
| **Garmin GI 275 EIS** (`010-GI275-09`, avionics, hotlinked) | P1, P3, P5, P6, P9, P14, P16, P19 | P2, P4, P10, P11, P14, P15, P18, P20 |
| **C-130T Hercules EIDS** (avionics, hotlinked) | P3, P5, P6, P7, P8, P14, P16, P18 | P1, P2, P4, P9, P11, P14, P19 |

### Practical takeaways from the examples

- Start each page with the one or two values that answer the driver's most likely question; keep supporting values secondary (`P1`, `P19`).
- Pre-compute margins (`Oil P − RPM floor`, `>= Warn` / `>= Crit`) into instant color/border/badge **Signs** rather than raw numbers alone (`P18`).
- Never use amber, orange, or red decoratively on healthy gauges (`P7`, `P15`), and keep `STALE` / `NO DATA` neutral gray (`P10`).
- Use thick, white, `tabular-nums` hero digits paired with bold `4 px` `Warn`/`Critical` borders and corner badges (`P2`, `P11`, `P16`).
- Keep status banners synchronized with tile states (`P6`), keep rare settings outside the driving `480 px` frame (`P9`, `P19`), and never duplicate primary cluster RPM/speed/gear as centre-screen hero dials (`P17`).
- Reserve scrolling timelines and parked diagnostics for paddock/coaching views; keep the in-motion Trackday G-plot isotropic (`1.5 g` circle) with decaying persistence (`P5`, `P14`).

## Sources

- Liu, Y. and Shen, Z. (2025). “The effects of dashboard design form on
  driving information reading performance under different time pressures.”
  *Frontiers in Psychology*, 16:1635951.
  [doi:10.3389/fpsyg.2025.1635951](https://doi.org/10.3389/fpsyg.2025.1635951).
  See especially the timed experiment and limitations (pp. 3–6, 9–12).
- National Highway Traffic Safety Administration (2016). *Human Factors
  Design Guidance for Driver-Vehicle Interfaces*, DOT HS 812 360. See
  display-form guidance, color, legibility, and visual demand (including
  pp. 5-4, 6-2, 6-6–6-8). This is guidance, not a standard.
- U.S. Department of Defense. *MIL-STD-1472H, Human Engineering*, §§5.17.18.2
  and 5.17.18.6 (character and embedded-symbol visual angle).
  [Supplied standard](https://everyspec.com/MIL-STD/MIL-STD-1400-1499/MIL-STD-1472H_57041/).
  Use the standard edition as the authority; no compliance assessment is made here.
- Federal Aviation Administration (FAA). *HF-STD-001B, Human Factors Design
  Standard*, **§5.6 Computer-Human Interface** (document pp. 246–401 / PDF
  pp. 260–415). Especially **§5.6.1** (screen design, simplicity, density,
  consistency), **§5.6.2** (Exhibit 5.6.2.2.1 luminance contrast, abbreviations,
  ANSI 16/20–22 arcmin sizing, sans-serif `≤2` fonts, numeric formatting),
  **§5.6.3** (axis/scale integrity, `≤12` major divisions, `7→5` o'clock dials,
  deviation zero-centering, removing old points), **§5.6.5** (`2–5 Hz` gross
  indicators vs. **`≤1 Hz` readable digits**), **§5.6.6** (functional/redundant
  coding, achromatic-first design, orange separation, peripheral color limits,
  locked status colors, Exhibit 5.6.6.2.5.2 avoided pairs, `≥100 ΔE Yu'v'`,
  `≤3` brightness levels, never blink readable text), and **§5.6.14.2.6.2**
  (normal modes indicated by absence of non-normal indicators). Public-domain
  U.S. government standard; applied here as automotive HMI design guidance, not
  aviation certification.
- Wickens, C. D. and Carswell, C. M. (1995). “The Proximity Compatibility
  Principle: Its Psychological Foundation and Relevance to Display Design.”
  *Human Factors*, 37(3), 473–494. Key mechanisms: IAC/working memory
  (pp. 479–480), emergent features (pp. 480–482), heterogeneous object
  integration (pp. 482–483), visual momentum (p. 483), clutter/overlap
  (pp. 484–485), and lower- vs. higher-order variables (p. 491).
- SAE International (2021). *SAE J1757-1 (AUG2021 PropDft, superseding
  MAY2015): Standard Metrology for Vehicular Displays*. Scope and polarized-
  sunglasses exclusion (§1, p. 1), contrast & ambient formulas (§3.7, §4.1,
  Table 1A, Eq. 25/28), VCSS mirror test (§4.1.2.2, pp. 17–18), luminance
  non-uniformity & burn-in (§3.27, §5.1–5.3), `10:1` luminance balance
  (§5.4, p. 27), perceived brightness & JND (§3.22, §3.31, §6), and Table E1
  white-shirt reflection measurements (p. 35). Metrology standard, not a
  compliance threshold specification.
- Toyota GR Supra display size/resolution context: [GR Deck project README](https://github.com/TBK-Labs/gr-deck#readme)
  describes the 8.8-inch 1280 × 480 screen and the 2020 base-model 6.5-inch
  800 × 480 exception. Confirm the installed vehicle's actual unit.
- SupraLink project context: [factory telemetry and UI evidence](https://github.com/kchan438/supralink/blob/main/docs/SUPRALINK_FACTORY_TELEMETRY_AND_UI.md),
  [current five-page description](https://github.com/kchan438/supralink/blob/main/native/supralink/README.md), and the
  [existing 1280 × 480 screenshots](https://github.com/kchan438/supralink/blob/main/docs/screenshots/overview.png).
- ISO (2017). *ISO 15008:2017 — Road vehicles — Ergonomic aspects of transport information and control systems — Specifications and test procedures for in-vehicle visual presentation*. Verified preview specs: `5:1` night, `3:1` twilight/day, `2:1` sun contrast minimums; `≥20 arcmin` character height; `§§4.5.4–4.5.6` stroke-width ratio (`10–20%` / `1:10–1:5`), spacing, and case.
- Tsimhoni, O., Yoo, H., & Green, P. (1999). *Visual Demand of Driving and the Execution of Display-Intensive In-Vehicle Tasks* (UMTRI; visual occlusion across straightaways vs. curves).
- Rasmussen, J. (1983). “Skills, Rules, and Knowledge; Signals, Signs, and Symbols, and Other Distinctions in Human Performance Models.” *IEEE Transactions on Systems, Man, and Cybernetics*, SMC-13(3), 257–266.
- Tullis, T. S. (1983). “The Formatting of Alphanumeric Displays: A Review and Analysis.” *Human Factors*, 25(6), 657–682; and (1984) *Predicting the Usability of Alphanumeric Displays* (Ph.D. dissertation, Rice University).
- Van der Burg, E., Ledegang, W. D., Kooi, F. L., Houben, M. M. J., & Groen, E. L. (2025). “Attentional Tunneling in Pilots During a Visual Tracking Task With a Head Mounted Display.” *Human Factors*, 67(1), 63–78. `doi:10.1177/00187208241236395`.
- Kim, S.-H., Prinzel, L. J., Kaber, D. B., Alexander, A. L., Stelzer, E. M., Kaufmann, K., & Veil, T. (2011). “Multidimensional measure of display clutter and pilot performance for advanced head-up display.” *Aviation, Space, and Environmental Medicine*, 82(10), 1013–1022.
- Stokes, A., Wickens, C. D., & Kite, K. (1990). *Display Technology: Human Factors Concepts*. SAE International, Warrendale, PA.
- Yeh, M., Swider, C., Jo, Y. J., & Donovan, C. (2016). *Human Factors Considerations in the Design and Evaluation of Flight Deck Displays and Controls – Version 2.0*, `DOT/FAA/TC-16/56` (FAA / Volpe). Public domain.
- Mejdal, S., McCauley, M. E., & Beringer, D. B. (2001). *Human Factors Design Guidelines for Multifunction Displays*, `DOT/FAA/AM-01/17` (FAA CAMI). Public domain.
- BMW B58 Gen 2 stock reference calibration (`00005D55508C05`, `B58O1`): [dmacpro91/BMW-XDFs](https://github.com/dmacpro91/BMW-XDFs/tree/master/B58gen2/00005D55508C05) (reference Gen 2 ROM; confirm exact A90 Supra SW ID).
- A90 Supra parked-idle DME `0x12` scan (`2026-12-12`, `NBTevo_T24081I`, 578 requests): [kchan438/supralink `docs/diagnostics/README.md`](https://github.com/kchan438/supralink/blob/main/docs/diagnostics/README.md) (`idle-comparison.csv`).
- High Performance Academy (`hpacademy.com`) technical articles on race engine coolant (`90–95°C` sweet spot, `85–105°C` track window) and oil temperature (`100–110°C` optimum, `>120–130°C` thinning/pressure loss).
- ZF Group (`zf.com`) *LifeguardFluid 8 / 9* product datasheets & service information (`30–50°C` service fill-check window; accelerated fluid aging at sustained high temperatures). No single bulk max operating limit is published by ZF; exact `GA8HP51Z` Hot Mode / fault thresholds should be verified in ISTA.
- François, M., Crave, P., Osiurak, F., Fort, A., & Navarro, J. (2017). “Digital, analogue, or redundant speedometers for truck driving: Impact on visual distraction, efficiency and usability.” *Applied Ergonomics*, 65. (Verified from PubMed abstract; full-text `ms` figures not cited.)
- Warrick, M. J., & Grether, W. F. (1948). *The effect of pointer alignment on check reading of engine instrument panels*. USAF Air Materiel Command, Memorandum Report `MCREXD-694-17` (expanded in White, Warrick, & Grether, 1953, *Journal of Applied Psychology*).
- Kappauf, W. E., & Smith, W. M. (1950). *Design of Instrument Dials for Maximum Legibility* (multi-part series). USAF Air Materiel Command, Technical Report `AF TR 5914`.
- Goettl, B. P., Wickens, C. D., & Kramer, A. F. (1991). “Integrated displays and the perception of graphical data.” *Ergonomics*, 34(8), 1047–1063. (Verified from PubMed abstract.)
