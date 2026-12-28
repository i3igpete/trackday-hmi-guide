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
   - **iDrive implementation:** Default to a **prominent numeric readout + one simple horizontal bar** (or semicircle where footprint favors it, e.g., Overview boost). Avoid ~260–270° circular dials for quick-check engine vitals. Use sparse ticks (endpoints + key limits only) and do not layer a redundant needle on top of a filled bar.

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
   - **iDrive implementation:** Card border, numeric color, bar fill, icon color, and status banners must **always** match the reading's actual state. Never show `"OK - ALL SYSTEMS NORMAL"` over amber tiles (`CalgonDD Boost`), green wheel outlines on hot/cold tires (`CalgonDD Tyres`), or normal bars filled solid red (`Sport HUD`).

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
    - **iDrive implementation:** Share identical **`100–300°F`** / **`5°F`-slice** scales and `50°F` major ticks across Oil, Coolant, and Trans Temp (explicitly documenting the truncated `100°F` track-range origin as an intentional automotive exception per `§5.6.3.3.1.5`). Keep all numbers upright and suppress leading zeros. Expire old G-meter points automatically (`0.5–12 s` decaying **Area slice** / trail) rather than locking in permanent curb-bump rings.

    ![Principle 14 — Bad vs Good scale and decay integrity](previews/principles/p14-scale-decay.svg)

15. **Design Principle 15 — Design achromatically first; protect color perception, orange separation, and non-blinking text.**
    - **Source reasoning:** FAA HF-STD-001B **§5.6.6.2.1.8** (*maximize achromatic layout before adding color*, p. 293), **§5.6.6.2.1.9–10** (*code small areas achromatically*, p. 293), **§5.6.6.2.2.12** (*orange must be readily differentiated from red, yellow, and white*, p. 294), **§5.6.6.2.2.14–15** (*no pure saturated blue thin lines/text on dark backgrounds; avoid pure red+blue adjacency*, p. 294), **§5.6.6.2.3.1–2** (*peripheral vision discriminates red/green poorly*, pp. 294–295), **§5.6.6.2.9.4–5** (*lock status colors against user theming*, p. 298), and **§5.6.6.11.1–3 / 5.6.6.11.6** (*never blink readable text; if used, blink only a small adjacent indicator at 2–5 Hz, ≥50% ON*, pp. 302–303).
    - **iDrive implementation:** Keep G-meter rings/labels neutral white/gray so the plot reads cleanly in grayscale first; never allow decorative red/amber user skins to override status colors; use cyan-shifted blue (`#37cafa`) rather than pure `#0000ff`; validate any orange needle (`#ff7a29`) explicitly against amber `Warn` (`#ffbd4a`) and red `Crit` (`#ff808c`); never flash hero numbers during an alert.

    ![Principle 15 — Bad vs Good achromatic-first and non-blinking alerts](previews/principles/p15-achromatic-color.svg)

16. **Design Principle 16 — Show non-normal states by exception with disciplined typography (`≤2 fonts`, calm density).**
    - **Source reasoning:** FAA HF-STD-001B **§5.6.14.2.6.2** (*indicate normal modes by the **absence** of non-normal indicators*, p. 361), **§5.6.1.1.2–3** (*minimal density; ≤60% text-display fill*, p. 246), **§5.6.2.5.7.3 / 5.6.2.5.7.6** (*≤2 font families; sans-serif for small/low-res displays*, p. 260), **§5.6.2.6.3.2** (*≤3 bold levels*, p. 262), **§5.6.2.5.4.1–8 / 5.6.2.5.4.13** (*unambiguous, consistent abbreviations*, pp. 257–258), and **§5.6.6.2.10.1** (*prefer coding an adjacent badge/box rather than body text alone*, p. 299).
    - **iDrive implementation:** Keep healthy cards **badge-free** and omit persistent config headers (`TRACKDAY ALL-IN-ONE` / `Gauges: …`) from the real in-car screen — surface **`WARN` / `CRIT` / `STALE` / `NO DATA` / `NO SOURCE`** only when abnormal. Use one clean sans-serif family across all cards **with `tabular numerals` (`font-variant-numeric: tabular-nums` / fixed-width digit slots)** on all live numeric readouts, decimals, and G-meter values so decimals and units never bounce horizontally during updates — avoid full monospace prose on titles/labels, which wastes horizontal card width and reduces small-text clarity (`§5.6.2.5.7.6`). Note the aviation nuance of `§5.6.6.2.10.1`: in bright cabin sun, pairing high-contrast digits with an adjacent colored bar **and** card badge covers both glance speed and color-deficiency safety.

    ![Principle 16 — Bad vs Good exception-based status and typography](previews/principles/p16-exception-typography.svg)

17. **Design Principle 17 — Do not duplicate primary instrument-cluster data on the centre screen.**
    - **Source reasoning:** FAA HF-STD-001B **§5.6.1.1.1–5.6.1.1.2** (*simplicity, minimal information density*, p. 246), **§5.6.1.3.3** (*minimal visual competition*, p. 248), **§5.6.1.3.9** (*priority of displayed information*, p. 249), **Wickens & Carswell (1995, pp. 484–485)** (clutter & working-memory competition), and **NHTSA DOT HS 812 360** (keep secondary displays supplemental so glances stay brief). *(Note: FAA §5.6 has no separate clause naming instrument clusters specifically; the prohibition follows directly from minimal density & visual-competition criteria.)*
    - **iDrive implementation:** Keep tachometer (`RPM`), speedometer (`SPEED`), and gear indicator (`PRND`/`D3`/`S1`) in the primary cluster straight ahead — dedicate the `8.8″ 1280 × 480` centre screen to supplemental vitals and G-load. Valid **exceptions** only: (a) **windshield HUD** shift cues (`Supra Performance HUD`, `Sport HUD`) where forward vision never drops to the cluster, and (b) **compact calculation context** (e.g., `Dynamic @ 5,980 RPM` inside Oil Pressure, or `WarmDeck`'s `2,500 RPM` warmup cap — not a peer hero dial).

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

**Liu and Shen (2025)** compared horizontal bars, vertical bars, circles, and
semicircles, plus progress-bar and pointer indicators, in a timed numerical
reading task. Their 30 participants were postgraduate students aged 22–25;
they read static graphics on a laptop after 2- or 4-second presentations.
Semicircles and horizontal bars had the best overall performance; circles
were slowest and least accurate. Under the 2-second condition, semicircles
and horizontal bars were not significantly different. A progress bar reduced
reading error relative to a pointer alone; adding a pointer to the progress bar
did not improve accuracy further. Coarser tick spacing (10 rather than 5 or 2
units) improved response time without a reported accuracy benefit.

This supports choosing a semicircle or horizontal bar over a circular dial for
fast chart reading, but does not prove which will work best on a moving car's
head unit. The experiment did not involve actual driving, dynamic telemetry,
changing illumination, vehicle vibration, glance behavior, color coding, or a
separate digital-value-plus-gauge condition. Its progress bar is not evidence
that adding a second pointer or extra numeric label always helps. The article's
abstract and result tables also contain inconsistencies with some of its
discussion text; treat precise claims about accuracy and scale precision
cautiously.

The **NHTSA Human Factors Design Guidance for Driver-Vehicle Interfaces**
(DOT HS 812 360, 2016) recommends choosing a display form that fits the
information and use, keeping glance demand low, treating color as supplementary
to other cues, and using ≤4 color codes with conventional meanings. It is
guidance, not a compliance standard.

**MIL-STD-1472H §§5.17.18.2 / 5.17.18.6** provide character/symbol visual-angle
sizing criteria (not minimum gauge diameters or card counts). Other provisions
have not been reviewed; this is not a compliance assessment.

**Wickens and Carswell (1995)** (*Human Factors*, 37(3), 473–494) formalize the
**Proximity Compatibility Principle (PCP)** from aviation/process-control
research—applied here as layout logic to be validated on-car.

**SAE J1757-1 (AUG2021 PropDft, superseding MAY2015)** defines optical
measurement methods and terminology for automotive displays (**methods, not
mandatory pass/fail thresholds**; excludes polarized sunglasses).

**FAA HF-STD-001B §5.6** (*Human Factors Design Standard — Computer-Human
Interface*, document pp. 246–401) supplies concrete engineering rules used
throughout Principles 1–17: `≤1 Hz` readable-digit updates vs. `2–5 Hz` gross
indicators, axis/scale integrity, achromatic-first functional coding,
`>7:1` bright-ambient luminance contrast, ANSI `16 / 20–22 arcmin` character
sizing, non-blinking readable text, and exception-based normal states. It is a
public-domain **aviation / ATC workstation standard** — not a driving study —
so it does not account for moving-car gaze budgets, cabin sunlight glare, or
road vibration, and it is applied here as **design guidance rather than
aviation certification**.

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
| Oil Pressure (`DME 4436*`) | — | `≥ floor + 5 PSI` | `< floor + 5 PSI` | `<21.8 PSI` or `< floor` | `value_limits.h` + `B58O1` ROM* |

Key notes (defaults live in [`tokens.json`](tokens.json); checks are inclusive `>= Warn`, `>= Critical`):
- **Coolant:** kept above stock `B58O1` Eco target (`221°F / 105°C`) to avoid false cruise/cooldown alarms; tighten `Warn` to `221°F` only on lowered `85–90°C` custom track maps. Gate high-coolant alerts on running/speed state (MoTeC pattern, e.g., `>50 km/h` for `30 s`) to prevent pit-lane heat-soak nuisance alarms.
- **Oil Temp:** `176°F` clears cold moisture; `257°F` sits inside HPA's `120–130°C` viscosity-thinning zone (pressure drop, not instant breakdown, is the main risk).
- **Trans Temp:** `zf.com` LifeguardFluid 8/9 warns sustained high temp accelerates aging (no single bulk max published; `86–122°F` is service fill-check only). Secondary 8HP docs place Hot Mode near `130–135°C` and fault/limp near `140–145°C` *(verify `GA8HP51Z` in ISTA)*.
- **Oil Pressure (`*`):** `2026-12-12` idle scan (`2,499 hPa`) matches the `B58O1` ROM's `2,500 hPa` idle target (see [`SIGNAL_SOURCE_CATALOG.md`](SIGNAL_SOURCE_CATALOG.md)); abs-vs-gauge still needs an engine-off check against `22 42 01`.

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

### G-meter direction and performance reference

The **Trackday all-in-one** mockup (`previews/trackday-gauges.html`) uses a
single unified **`1.5 g` max scale** (`r = 124` inside the `468 × 448` card)
with neutral white/gray **`0.5` / `1.0` / `1.5`** rings and labels:

- **3 layouts:**
  - *Clean rings* — dotted/hairline crosshair with `BRK`, `ACC`, `L`, `R` placed outside the `1.5 g` circle.
  - *Cardinal peaks (Porsche/AMG/C8)* — sparse `0.25 g` dot axes with all 4 direction labels (`BRK`, `ACC`, `L`, `R`) stacked outside alongside session peaks.
  - *Dual-axis bar cross (Ferrari-style)* — 4 neutral-framed segmented arms with `0.5`/`1.0`/`1.5` scale labels and cardinal peak ticks.
- **Color coding (non-alert coaching reference only):** reserved strictly for the live ball, tracers, active bar-cross segments, and readouts — **blue** through `0.90 g` (underdriving), smooth blend `0.90–1.00 g`, and **green** at `≥1.00 g` (**not** a tire-grip limit, safe target, or calibrated traction envelope).
- **Tracers & persistence:** 4 selectable styles (*Line*, *Fading dots*, *Swept ribbon*, *Area slice* decaying origin-anchored wedge that skips degenerate triangles with `area2 > 2` and fades with `ageFrac^1.8` tail decay to avoid multi-lobe bowtie clutter) across 5 persistence presets (`0.5 s`, `2 s`, **`5 s` default**, `10 s`, `12 s`). **Peak envelope dots** were intentionally removed as distracting.
- **Fixed readout placement:** `LAT`, `LONG`, and derived `TOTAL` stay anchored at the bottom (never rotated to cardinal edges), keeping `-0.00` clamped to `0.00`.
- **Open on-car checks:** all traces and peaks are synthetic demos. Verify longitudinal sign convention (`BRK` up / `ACC` down) on the target vehicle before shipping directional labels; `DME 22 48 11` / `48 12` also responded on the `2026-12-12` idle scan as a potential non-CDS source candidate (rate/sign unverified moving).

## Related app screenshots: visual review

These are concrete examples to discuss, not usability-study results. The
comments below describe visible layout choices; they do not establish
glance-time, legibility-on-road, safety, or signal validity. The examples were
originally checked on 2026-12-26 (cluster-duplication audit updated
2026-12-28). Screenshots are linked from the projects' public
repositories rather than copied into this repository; check each repository's
license before redistributing its artwork.

### kchan438/supralink — 5-page GR Supra 1280 × 480 suite

![SupraLink Overview](https://raw.githubusercontent.com/kchan438/supralink/main/docs/screenshots/overview.png)
![SupraLink Oil and Cooling](https://raw.githubusercontent.com/kchan438/supralink/main/docs/screenshots/oil-and-cooling.png)
![SupraLink Intake and Fuel](https://raw.githubusercontent.com/kchan438/supralink/main/docs/screenshots/intake.png)
![SupraLink Ignition](https://raw.githubusercontent.com/kchan438/supralink/main/docs/screenshots/ignition.png)
![SupraLink G Meter](https://raw.githubusercontent.com/kchan438/supralink/main/docs/screenshots/g-meter.png)

Source: [kchan438/supralink](https://github.com/kchan438/supralink) (`docs/screenshots/`).
Strongest open-source B58/A90 data-source catalog (`DME` + `CDS` + Vehicle
services), reviewed here strictly on the same HMI/evidence basis as every other
project:

- **Overview & layout:** **Good:** keeps one primary boost semicircle alongside
  RPM, oil pressure, key temperatures, and four-wheel pressures with clear
  grouping and calm dark surfaces. **Bad:** includes `RPM` on the centre screen
  even though the instrument cluster already shows it (acceptable only as a tiny
  local oil-pressure floor cue, not a peer hero tile — Principle 17); skinny
  pedal indicators; bottom navigation strip reduces usable height from `480 px`;
  no unified trackday all-in-one page pairing G-load with the 4 critical vitals.
- **Oil & Cooling:** **Good:** separates oil and cooling logically with large
  numbers and documented `value_limits.h` thresholds. **Bad:** static `"Min 22
  PSI"` text masks an RPM/temp-modeled floor; [`SIGNAL_SOURCE_CATALOG.md`](SIGNAL_SOURCE_CATALOG.md)
  flags an unverified **absolute-vs-gauge mismatch on `DME 4436`** (do not treat
  `21.8 PSI / 1.5 bar` as a validated floor until verified on-car); early
  caution examples mixed amber labels with red/critical values (`260°F` oil,
  `240°F` coolant, `17 PSI` oil pressure).
- **Intake & Fuel:** **Good:** consistent 2×2 grid pairing air/fuel metrics on
  clean sparse scales. **Bad:** actual and target rail pressure should remain
  visually distinct rather than competing equally; fixed synthetic context
  values (fan/pump/rail/flow) aren't timestamp-synced across states.
- **Ignition:** **Good:** aligns all 6 cylinder comparisons around a shared
  zero (strong emergent alignment, Principle 5) and explicitly warns that
  reported angles are not knock-retard corrections. **Bad:** uses German `°KW`
  (*Kurbelwinkel*) instead of `°CA` (mistakable for kilowatts); early caution
  fixture mutated only cylinder 1's deviation without recomputing the
  6-cylinder median (`10.7°` → `+5.2°` mismatch); stale/no-data badges need
  tighter local association (e.g., `AWAITING COMPARISON` vs. `NO DATA`) and must
  mute the deviation readout alongside the badge.
- **G Meter:** **Good:** clean dark circular plot keeping signed `LAT`/`LONG`
  readouts alongside combined magnitude. **Bad:** duplicates the circular plot
  with redundant horizontal component bars (turning fore/aft load sideways);
  early caution text carried unrelated static oil-in-corners text; longitudinal
  axis sign convention remains unverified on-car; minimum SVG `font-size` in
  desktop mockups does not guarantee **MIL-STD-1472H** physical cap height at
  seat distance.

### Supra Performance HUD — Supra, factory windshield HUD

![Supra Performance HUD Converge layout](https://raw.githubusercontent.com/bryanmishkin/supra-native-hud/main/docs/design/v21/converge.png)

The screenshot is described by the project as an actual paired-receiver
capture with simulated telemetry, not a windshield photograph. **Good:** clear
primary speed and gear/shift cue; sparse bright elements on pure black keep
cockpit luminance balance gentle (SAE J1757-1 §5.4); mirrored `RPM` and `PSI`
bars converge on **`[3] GEAR`** for emergent symmetry (Wickens PCP).
**Bad:** `6500 RPM` and `14.5 PSI` sit tightly above `403 HP` / `320 TQ` in
the same white block font (high crowding / target-distractor similarity), and
orange brackets/tips mimic warning colors during normal operation. This is a
windshield HUD, not the centre iDrive screen, so its size and visibility
cannot be transferred directly to SupraLink's 1280 × 480 pages.
[Screenshot and project context](https://github.com/bryanmishkin/supra-native-hud/blob/main/docs/SCREENSHOTS-2.2.md).

### GR Deck — dense telemetry page

![GR Deck telemetry display](https://raw.githubusercontent.com/TBK-Labs/gr-deck/main/docs/previews/gr-telemetry.png)

**Good:** large primary numbers aligned across the top; functional grouping
links sensors to engine hardware, and `C1–C6` piston heights share one aligned
enclosure (emergent feature, Wickens PCP). **Bad:** the large central
schematic creates high **IAC** by scattering vitals (`OIL TEMP` / `OIL
PRESSURE` bottom, `BOOST` top-left, `RPM` top-right) while giant pistons,
turbo blades, and background gridlines add heavy clutter/target-distractor
similarity; dim dark-red `7–8k` RPM segments and faint gridlines collapse in
`5–45 klx` daylight (SAE J1757-1 §3.31); red rings highlight `24.6 PSI`,
`C2`, and `MHD+ VALVE OPEN` identically (cue conflict); `RPM` and `7–8k`
redline segments duplicate the primary instrument-cluster tachometer on the
centre screen (Principle 17). This is a published
1280 × 480 preview; the repository describes GR Deck as designed for the
Supra's 8.8-inch widescreen. [Image source and project](https://github.com/TBK-Labs/gr-deck).

### FuelDeck — one decision, supporting context

![FuelDeck fuel-mix screen](https://raw.githubusercontent.com/Daemon125/FuelDeck/master/docs/screenshot.jpg)

**Good:** textbook **high task proximity** (Wickens PCP) pairing `E85 2.2 gal`
| `91 octane 0.8 gal` in one hero container with inputs directly underneath;
thick white digits survive a real diagonal panel reflection (SAE J1757-1 glare
resilience); **zero duplication of primary cluster basics** (RPM/speed/gear —
Principle 17). **Bad:** medium-blue card background lowers contrast ratio (`CR`)
relative to dark charcoal/black panels; `Target E50` sits *outside* the hero
card; forecast `After fill E50` shares identical white styling with live
measurements (`In tank 10.8 gal`, `Ethanol now E46`), blurring live vs
predicted state. [Screenshot and project](https://github.com/Daemon125/FuelDeck).

### IDRIVE GAUGE APP — broad engine/driving dashboard

![IDRIVE GAUGE APP engine screen](https://raw.githubusercontent.com/MGD4096/Gauge-App-for-NBTEvo-and-EntryNav2/main/res/preview_en.png)

**Good:** strong **functional pairing** (Wickens PCP) — left column stacks
`Coolant` + `Engine oil` with identical geometry/limits for Boolean thermal
checks, right column pairs `Power` + `Torque`, and center cleanly separates
`G-force` (`1 g`/`2 g` rings + vector line + exact `lat.`/`long.` digits,
dimensional integrality). **Bad:** uses blue for *every* healthy metric
(`92°C`, `104°C`, `193 PS`, `0.62 g`, `D3`), erasing cold-vs-operating
meaning; dim gray scale labels (`50`, `130`, `1 g`, `2 g`, `P R N`) wash out
under `5–10 klx` diffuse daylight (SAE J1757-1); red arcs carry no numeric
`Warn`/`Critical` labels; duplicated max marker + text adds ink; displays `D3`
/ `P R N`, duplicating the cluster gear-selection readout (Principle 17). The project
says these previews are rendered by its asset-generation script, not
photographs of a live display; the README says the NBT Evo version remains
unverified in a car. [Preview source and provenance](https://github.com/MGD4096/Gauge-App-for-NBTEvo-and-EntryNav2).

### Sport HUD — different vehicle and display

![Sport HUD rev-band and tire-pressure examples](https://raw.githubusercontent.com/ronpyvn/nbtevo-hud-sport/main/docs/hud-temps.png)

**Good:** `OIL` and `COOLANT` bars align horizontally at identical width and
left baseline for fast Boolean comparison, and unavailable channels show
`-- °C` rather than zero. **Bad:** severe **Stroop / target-distractor
conflict** — normal `OIL 111°C` and `COOLANT 94°C` fill the left side of the
bar solid **red**, so when `138°C` / `118°C` actually turn critical only the
digits change color; in the `-- °C` state, the bright yellow-to-orange full
scale stays lit underneath the dashes (SAE J1757-1 salience issue). The
project is for a **BMW F30** with NBT Evo and a factory windshield HUD, not
the Supra centre display. [Image source and vehicle context](https://github.com/ronpyvn/nbtevo-hud-sport).

### iDriveDeck — modular NBT Evo ID6 / EntryNav2 apps

Checked `inotbarnacle/iDriveDeck` (`v0.7.20` screenshots in the repository's
README, checked 2026-12-26). All captures below are **emulator screenshots**,
and the gauge pages explicitly carry a `"Simulated telemetry"` (or
`"Simulated timing run"`) watermark. The repository's `LICENSE.md` reserves
reuse rights for new original code, so images are linked rather than copied
into SupraLink. [Project README and screenshot provenance](https://github.com/inotbarnacle/iDriveDeck).

![iDriveDeck BoostDeck bar layout](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/boostdeck.png)
![iDriveDeck BoostDeck circular gauges](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/boostdeck-circular-gauges.png)

**BoostDeck (bar vs. circular gauges) — direct visual A/B comparison.**
**Good:** the bar layout pairs large, high-contrast white numbers and units
with thin horizontal progress bars across a 4 × 2 grid plus a tall vertical
`E%` bar, making numeric values fast to scan on a short 480 px screen.
**Bad:** switching the exact same layout to circular arcs visibly shrinks
every numeric value (`15.8 psi`, `10.5 deg`, `47.6 psi`, `2184 psi`) to fit
inside the ring—a concrete example of why Liu and Shen's horizontal-bar
preference matters on a 480 px widescreen. In both layouts, every card shares
the same size, weight, and single teal accent, and neither labels bar endpoints
or `Warn`/`Critical` thresholds, so critical vitals (`Oil press.`, `Coolant`,
`Trans temp`) do not stand out from tuning metrics (`Timing`, `AFR`,
`Rail press.`).

![iDriveDeck WarmDeck](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/warmdeck.png)

**WarmDeck (focused warmup screen).** **Good:** three spacious cards
(`Engine oil`, `Coolant`, `Transmission`) with explicit target labels
underneath each bar, color shifting from cyan/teal (below target) to green (at
or above target), and a calm status banner (`Warming up`). **Bad:** there is no
scale maximum or upper `Warn`/`Critical` marker, so it answers “am I warm?”
cleanly but not “am I overheating?”, and the banner does not identify which
fluid is still cold (oil, at `79.4 C` vs `Target 85 C`).

![iDriveDeck SportDeck](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/sportdeck.png)

**SportDeck (closest comparison to SupraLink's Trackday page).** **Good:**
groups `Power` / `Torque` / `Engine RPM` on the top row, vitals (`Oil temp`,
`Boost`, `Oil pressure`, `Coolant`) below, and reserves the right side for a
`G-force` plot with `Peak 0.59 g`. **Bad:** the G plot is relatively small
and unlabelled (three rings without g-values, axis labels, or a tracer trail),
and the four vital cards are bare numbers with no range bars or
`Warn`/`Critical` cues. Five bottom knob buttons consume substantial vertical
height on a 480 px display during driving; SupraLink keeps infrequent actions
in Options menus instead. **`Engine RPM`** duplicates the primary cluster
tachometer on the centre screen (Principle 17).

![iDriveDeck ShiftDeck](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/shiftdeck.png)
![iDriveDeck LaunchDeck](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/images/v0.7.20/launchdeck.png)

**ShiftDeck & LaunchDeck (single-task pages).** **Good:** strong hero hierarchy
— massive centered `5260` RPM with top shift lights and flanking speed/gear on
ShiftDeck, and a bold centered `4.78` run result over compact history cards on
LaunchDeck. **Bad:** ShiftDeck's cyan → indigo → dark-red tachometer uses
blue/green hues differently from thermal pages and has low contrast in the
unlit redline band; LaunchDeck omits the `s` unit on its hero number (`4.78`)
even though `Previous 1–3` include `s`; ShiftDeck duplicates all three primary
cluster basics (centered `RPM` + flanking speed and gear) on the centre screen
(Principle 17).

#### iDriveDeck real in-car photos (`source/entrynav/images/`)

The README only links the `v0.7.20` emulator captures above, but the repo also
contains real in-car photos under `source/entrynav/images/` (BMW EntryNav2
hardware, not a Supra NBT Evo — use as lighting/glare evidence rather than a
Supra-exact capture). [Photo folder](https://github.com/inotbarnacle/iDriveDeck/tree/main/source/entrynav/images).

![iDriveDeck real daylight glare](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/source/entrynav/images/01_boostdeck_daylight.jpg)
![iDriveDeck real closeup blue theme](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/source/entrynav/images/02_boostdeck_closeup.jpg)
![iDriveDeck real ShiftDeck night](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/source/entrynav/images/05_shiftdeck.jpg)
![iDriveDeck real BoostDeck night amber](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/source/entrynav/images/06_boostdeck_night.jpg)
![iDriveDeck real BoostDeck ambient](https://raw.githubusercontent.com/inotbarnacle/iDriveDeck/main/source/entrynav/images/07_boostdeck_ambient.jpg)

- **`01_boostdeck_daylight.jpg` (daylight glare).** **Good:** solid bar fills
  remain somewhat visible through reflections. **Bad:** a diagonal window
  reflection cuts across `Rail pressure` and `Oil pressure`, washing out the
  thin value labels much faster than the bars; flat cards give no priority to
  critical vitals.
- **`02_boostdeck_closeup.jpg` (angled, blue theme).** **Good:** unavailable
  `Transmission` uses a clean dash (`—`) rather than `0`. **Bad:** every bar
  shares the same pale blue, so `Intake air 144.1 °F` (near `150°F` critical)
  looks identical to healthy `183.6 °F` coolant.
- **`05_shiftdeck.jpg` (night).** **Good:** bold white digits are very legible
  in the dark; green → amber → red shift lights and clear red `7–8k` ticks beat
  the emulator's dim end zone. **Bad:** angled chrome lines add decoration
  without data, and `SPEED` / `SHIFT AT` sit far apart at opposite edges;
`SPEED` and full `7–8k` RPM scale duplicate the primary instrument cluster on
the centre console (Principle 17).
- **`06_boostdeck_night.jpg` & `07_boostdeck_ambient.jpg` (night, amber theme).**
  **Good:** warm amber on black is easy on night vision, dark UI stays readable
  above bright cabin ambient lighting, and missing `AFR` shows `—`. **Bad:**
  coloring **every healthy bar amber/orange** destroys amber's `Warn` meaning —
  `Oil pressure 1.0 bar` (`14.5 PSI`) and `Intake air 63.0 °C` (`145°F`) share
  the exact same color and weight as healthy coolant (`101.0 °C`).

### CalgonDD/Custom-ID6-Apps — 18-app NBT Evo ID6 suite

Checked `CalgonDD/Custom-ID6-Apps` (`docs/screenshots/`, checked 2026-12-26).
The README notes only two cars have been tested and marks several apps
partly tested or untested on a car. Its license is marked `Other`, so images
are linked rather than copied. [Project README and provenance](https://github.com/CalgonDD/Custom-ID6-Apps).

![CalgonDD Boost](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/boost.jpg)
![CalgonDD Temps](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/apps-temps.jpg)
![CalgonDD Shift](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/apps-shift.jpg)

- **`Boost`.** **Good:** calm neutral white bars let the selective **amber**
  highlights on `TRANS TEMP` (`104.7 °C`) and `INTAKE AIR` (`59.3 °C`) pop
  immediately; large high-contrast white numbers read easily. **Bad:** no bar
  endpoints or numeric `Warn`/`Critical` ticks; `BOOST` duplicates itself as
  both a vertical bar and a curved arc; the bottom banner reads
  `OK - ALL SYSTEMS NORMAL` while two tiles are lit amber.
- **`Temps`.** **Good:** strong 3-gauge focus (`ENGINE OIL`, `COOLANT`,
  `GEARBOX`) with clear **blue → white → green** warmup-to-target segments and
  explicit target ticks (`85°`, `75°`, `40°`). **Bad:** ~260° segmented arcs
  with ~40+ ticks add ink; dim red segments carry no numeric `Warn`/`Critical`
  labels; left app-switcher sidebar takes horizontal space while driving.
- **`Shift`.** **Good:** strong hero hierarchy (`GEAR 3`, `SPEED 73 MPH`,
  `ENGINE 5260 RPM`), curved shift lights above, and a clean bottom bar with an
  amber lead-in segment. **Bad:** curved shift lights jump straight from green
  to red without amber, duplicate the bottom RPM bar, and duplicate all three
  primary cluster basics (`GEAR 3`, `SPEED 73 MPH`, `ENGINE 5260 RPM`) on the
  centre screen (Principle 17).

![CalgonDD Drive G-Force](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/drive-gforce.jpg)
![CalgonDD Drive Health](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/drive-health.jpg)
![CalgonDD Drive Tyres](https://raw.githubusercontent.com/CalgonDD/Custom-ID6-Apps/main/docs/screenshots/drive-tyres.jpg)

- **`Drive — G-Force`.** **Good:** honestly labels provenance (`not confirmed
  yet`), shows labeled `1` / `1.5` g rings with a fading trail, and separates
  live signed values from peaks. **Bad:** hard-codes `BRAKE` / `ACCEL` without
  verified sign convention; red dot/trail reads like a warning rather than a
  non-alert coaching reference; five extra peak cards with decorative underlines
  compete with the live plot.
- **`Drive — Health` (parked/paddock view).** **Good:** cylinder misfire row
  highlights `CYL 3: 2`, shows fetch timestamp/scope, and summarizes
  time-in-temperature-band histograms. **Bad:** too dense for driving; the
  misfire warning underline lacks a severity legend; all histogram bars stay
  blue even in upper temperature bands.
- **`Drive — Tyres`.** **Good:** clear spatial car diagram, explicit legend
  (`Cold below 25°C, hot above 80°C`), and matching **blue/green/amber** bar
  colors. **Bad:** the car graphic paints all four wheel outlines **green** even
  on the cold (`18°C`) and hot (`86°C`) tires, sending a mixed cue; `Units`
  button remains on-screen during driving.

### NBTFoundry/nf-gauges — calm LVGL gauge suite (MPL-2.0)

Checked `NBTFoundry/nf-gauges` (`docs/screens/`, checked 2026-12-26). The
README describes it as a **test build, not yet run in a car**, rendered with
LVGL for NBT Manager (`MPL-2.0` license; linked rather than copied).
[Project README and car-test notes](https://github.com/NBTFoundry/nf-gauges).

![NBTFoundry Engine](https://raw.githubusercontent.com/NBTFoundry/nf-gauges/main/docs/screens/engine.webp)
![NBTFoundry Temperatures](https://raw.githubusercontent.com/NBTFoundry/nf-gauges/main/docs/screens/temperatures.webp)
![NBTFoundry Fuel & Air](https://raw.githubusercontent.com/NBTFoundry/nf-gauges/main/docs/screens/fuel-air.webp)
![NBTFoundry Ignition](https://raw.githubusercontent.com/NBTFoundry/nf-gauges/main/docs/screens/ignition.webp)
![NBTFoundry Transmission](https://raw.githubusercontent.com/NBTFoundry/nf-gauges/main/docs/screens/transmission.webp)

- **`ENGINE`.** **Good:** ultra-clean monochrome contrast, subtle live link and
  cadence pill (`• DME 24 HZ`), page dots, and calm min/max peak text.
  **Bad:** three ~260° circular arcs (slower to estimate than horizontal bars per
  Liu & Shen), zero semantic color coding, and omitted unit labels on `1.01`
  (`λ`) and `38.3°` (`°CA`).
- **`TEMPERATURES` & `FUEL & AIR`.** **Good:** spacious 3×2 flat cards with
  large numbers, adjacent units, thin horizontal progress bars, and quiet `MAX`
  tags — very close to SupraLink's visual restraint. **Bad:** all bars are
  uniform white with no scale endpoints or `Warn`/`Critical` zones, so
  `OIL 104°C`, `COOLANT 99°C`, and `CATALYST 574°C` carry identical visual
  weight.
- **`IGNITION`.** **Good:** separates overall timing (`38.3°`) from six aligned
  vertical `CORRECTIONS` bars on a shared **top** zero line — which is
  **domain-correct for the B58 platform**, where per-cylinder timing
  corrections are always negative (ignition retard) and all `0.0°` is the
  ideal state. *(Note: do not confuse this with SupraLink's `04 · Ignition`
  page, which plots crank-angle deviation from the 6-cylinder median and can
  therefore be positive or negative.)* **Bad:** omits numeric scale endpoints
  (e.g., `−6°` / `−12°`) and omits `Warn`/`Critical` ticks or color coding
  (e.g., amber/red as retard grows).
- **`TRANSMISSION`.** **Good:** clear `GEAR S1` / `SPORT+`, front/rear split
  bar, and top-down wheel-speed/slip layout. **Bad:** `GEAR S1` / `SPORT+`
  duplicates primary cluster gear/mode status (Principle 17); very dense for
  driving (dyno curve + 4 speeds + 4 slips + 4 tire pressures + gear/mode/split/
  clutch/temp/steering simultaneously), and `xDrive` panels don't apply to a
  RWD Supra.

### pondntw/id6-deck-mods — motorsport carbon theme (`MIT`)

Checked `pondntw/id6-deck-mods` (`images/style-d-preview.png`, checked
2026-12-26). Developed on a BMW F30 330e (`NBTevo_Y22292I`, 1280×480); the
image is a **computer-rendered preview with sample values** (`MIT` license;
linked rather than copied). [Project README](https://github.com/pondntw/id6-deck-mods).

![pondntw id6-deck-mods Style D preview](https://raw.githubusercontent.com/pondntw/id6-deck-mods/main/images/style-d-preview.png)

- **`Style D` composite (`SportDeck`, `BoostDeck`, `WarmDeck`, `HybridDeck`).**
  **Good:** tightens base `iDriveDeck` nicely — `SportDeck` upgrades bare
  vital numbers into aligned horizontal segmented bars with signed
  `LATERAL`/`LONGITUDINAL` readouts beside the G plot, and `WarmDeck` adds an
  estimated warm-up timer (`3:40`) plus an actionable `2500 RPM` warmup cap
  guide (valid context, not a duplicated live tach — Principle 17). **Bad:**
  **severe color-semantics conflict** — painting every healthy bar, header, and
  accent stripe **bright orange-red** eliminates orange/red's ability to warn
  (`ENGINE OIL 48.0°C` cold and `COOLANT 91°C` warm share the exact same
  orange-red!). Subtle carbon-weave textures slightly soften quiet contrast,
  red card titles are dimmer than light-gray/white text on dark panels,
  slanted segments add ink without scale labels, and the G plot still lacks
  g-value ring labels and a trail.

### Real in-car GR Supra photos (SupraMKV `#71`, text-only notes)

Reviewed three real A90 GR Supra 8.8″ NBT Evo ID6 photos shared by the user
from [SupraMKV post #71 (`hsu jason`, 2026-12-25)](https://www.supramkv.com/threads/id6-custom-apps.40658/post-666562)
(checked 2026-12-26). Images are **not** copied into this repository. Note that the
displayed UI is a Traditional Chinese `GR Supra`–branded 3+6 gauge layout and
G-meter with selectable themes (`介面樣式`), distinct from stock
`inotbarnacle/iDriveDeck` repository screenshots.

- **3+6 Dashboard — daylight, running (`659 rpm`, red theme).**
  *Top: Intake `53.3 °C`, Oil `103.0 °C`, Coolant `92.2 °C`. Middle: Boost
  `-0.0 psi`, AFR `14.7`, RPM `659 rpm`, Oil Press `38.7 psi`, Rail Press
  `1886 psi`, Ign `4.8°`.*
  **Good:** clear 2-tier hierarchy (3 hero readings over 6 aligned secondary
  values), and bold white hero numbers stay readable under direct cabin
  daylight. **Bad:** red circular arcs are used decoratively on all three hero
  tiles — healthy oil (`103.0 °C`) and coolant (`92.2 °C`) wear the same red
  ring as warm intake air (`53.3 °C` / `128 °F`), erasing red's `Critical`
  meaning; tiny `°C` units inside the rings nearly vanish in glare; 5 permanent
  bottom buttons consume ~20% of the 480 px height while driving; 6 bare
  secondary numbers have no bars, limits, or `Warn`/`Critical` cues; arcs omit
  min/max endpoints and limit markers; includes `RPM 659 rpm` in the secondary
  strip (redundant with cluster unless tied to an oil-pressure floor —
  Principle 17).
- **G-Meter (`G 值儀表`) — daylight, parked (`0.02 g`, `LIVE`).**
  *Live: Long `-0.00 g CDS`, Lat `-0.02 g CDS`, Combined `0.02 g`.*
  **Good:** strong match to our **Trackday all-in-one** G-meter design — labeled concentric
  rings (`0.5 / 1.0 / 1.5 g`), calm non-alert blue dot, `LIVE` badge, explicit
  `CDS` provenance labels on the readings, neutral signed labels (`正向`/`反向`)
  instead of guessing `BRAKE`/`ACCEL`, and `--` for unrecorded peaks. **Bad:**
  heavy chrome (4 left-sidebar buttons including `重新讀取` Refresh plus
  `重設峰值` Reset peaks) squeezes the G plot to roughly one column's width;
  thin 4-row peak list (`0.01 g`, `0.02 g`) is hard to scan at arm's length;
  missing `L` / `R` / `+g` / `−g` perimeter axis labels; thin ring numbers
  soften under glare; **signed-zero artifact** (`-0.00 g CDS` — clamp
  `|v| < 0.005` to `0.00`).
- **3+6 Dashboard — shaded/garage, key-on engine-off (`0 rpm`, blue theme).**
  *Top: Coolant `25.8 °C`, Oil `28.0 °C`, RPM `0 rpm`. Middle: Boost `0.0 bar`,
  AFR `--`, Intake `26.3 °C`, Oil Press `1.0 bar`, Rail Press `149 bar`, Ign
  `--`.*
  **Good:** cleanly displays `--` (not `0`) for unavailable `AFR` and ignition
  angle with the engine off. **Cross-check reminder for `DME 4436`:** at
  `0 rpm` (engine off), oil pressure reads **`1.0 bar` (~14.5 PSI)** —
  consistent with **absolute pressure (≈ 1 atm)** rather than `0 bar` gauge
  pressure. The exact DID polled by this app is unknown, so this is not proof
  on its own, but it reinforces verifying `DME 4436` for atmospheric offset
  on-car as noted in [`SIGNAL_SOURCE_CATALOG.md`](SIGNAL_SOURCE_CATALOG.md). **Bad:** theme colors
  appear user-selectable (`介面樣式`) rather than state-driven, so red and blue
  do not reliably encode `Cold` vs `Critical`; a tiny unlabelled red arc tick
  sits on the cold `25.8 °C` / `28.0 °C` blue gauges; red diagonal header
  stripes and colored button borders add decorative chrome; promotes **`RPM 0
  rpm` to a primary hero tile** alongside Coolant/Oil, duplicating the cluster
  tachometer (Principle 17); same 5 permanent bottom buttons and small
  bare-number strip as the daylight photo.

### jza80aaa/supra-live — GR Supra 1280 × 480 suite (`v0.8.6`)

Checked `jza80aaa/supra-live` (`images/`, checked 2026-12-27). The README
explicitly states all screenshots and videos are **PC-rendered simulated data**
and that on-car operation and recovery of `v0.8.6` remain unverified. No
repository-wide open-source license is declared (see `THIRD-PARTY-NOTICES.md`),
so images are linked rather than copied. Notably, its needle animation
interpolates *only* visual motion between samples—numeric readouts, warning
checks, peaks, and USB logs stay uninterpolated (aligned with Principle 10).
[Project README and provenance](https://github.com/jza80aaa/supra-live).

![Supra Live DRIVE A center](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/center.png)
![Supra Live DRIVE B graph](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/graph.png)
![Supra Live DRIVE C twin](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/twin.png)
![Supra Live DRIVE D chrono](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/chrono.png)
![Supra Live caution alert](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/caution.png)
![Supra Live critical alert](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/critical.png)
![Supra Live SYSTEM engine schematic](https://raw.githubusercontent.com/jza80aaa/supra-live/main/images/engine.png)

- **`DRIVE A` (`center.png`).** **Good:** crisp transport/source indicator
  (`HSFZ · MOST · CDS · DoIP`), high-proximity pairing of `LAMBDA`/`FUEL RAIL`
  with target (`目標`), delta (`差`), `PEAK`, and dashed target line inside
  10 s sparklines (Principle 4), plus dark cockpit balance (Principle 12).
  **Bad:** **severe overall density and clutter (Principle 9)** — packs ~18
  live numbers, 2 trend sparklines, 3 thermal bars, 1 giant analog tach, a
  5-item top nav bar + 4 transport dots + version stamp (`v0.8.6 R10`), and a
  bottom control-hint strip (`回す 上部メニュー | PUSH DRIVE MENU`) into one
  `1280 × 480` frame; ~270° metallic-bezel tach wastes screen area and repeats
  RPM 3 ways (needle + `4420` + `PEAK 4420`) while shrinking digits
  (Principle 1); oscillating sparklines add moving ink with no `Warn`/`Crit`
  threshold bands; thermal strips (`油温`/`水温`/`吸気温`) show `MIN`/`MAX`
  but no `Warn`/`Crit` markers or green operating range; dim transport dots,
  version string, hairline gridlines, and tiny `−10`/`−6.7` axis ticks fade in
  daylight glare (Principle 11); decorative red on the `DRIVE` tab and tach
  needle collides with `CRITICAL` red (Principle 7); allocates a giant
  centre-screen bezel to a duplicate cluster tachometer (Principle 17).
- **`DRIVE B` (`graph.png`).** **Good:** textbook PCP alignment — 3 synced
  `−10 s .. 0 s` sparklines share time axes, target lines, and right-aligned
  `目標`/`差`/`PEAK` columns. **Bad:** **extreme data-table overload
  (Principle 9)** — 3 multi-line charts + 6 right-column values + 3
  `目標`/`差`/`PEAK` columns + 5 bottom cards + 2 full-width chrome bars put
  25+ elements on screen simultaneously (strictly paddock/passenger log
  density, not mid-corner glanceable); repeated tiny axis ticks and dashed
  gridlines add visual noise; uses **red** for normal `BOOST` (`1.03 bar(g)`
  below `1.08` target), colliding directly with `CRITICAL` red (Principle 7).
- **`DRIVE C` (`twin.png`).** **Good:** symmetrical `BOOST` + `RPM` dials with
  a cyan target bug on the boost ring. **Bad:** two giant brushed-metal bezels
  **waste ~60% of the 1280 × 480 width** while burying `OIL TEMP`/`COOLANT`/
  `INTAKE` in tiny bare text with **no range bars or limits**; redundant analog
  + digital + `PEAK` duplication across both dials; the `BOOST` needle
  directly covers its own `1.0` scale label (overlap confusion, Principle 9);
  red needles + red `DRIVE` tab mimic warning color (Principle 7); dedicates
  a giant bezel dial to a duplicate cluster tachometer (`RPM` ×3 — Principle 17).
- **`DRIVE D` (`chrono.png`).** **Good:** explicitly labels **`OIL PRESS 3.20
  bar abs`** (corroborating our `DME 4436` abs-vs-gauge caveat!). **Bad:**
  **worst-in-set clutter & target-distractor similarity (Principles 1, 2, 7, 9,
  11)** — faux leather stitching, thick brushed-metal frames, fake hex bolts,
  exposed **animated gears**, **planetary cogs**, and **miniature reciprocating
  pistons** compete directly behind moving needles; microscopic triple sub-dial
  crams `OIL`/`WTR`/`SOC`/`FUEL` into one circle with unreadable `130` red
  limits (fails MIL-STD-1472H); `IAT`/`PRE`/`TGT` squeezed into cramped
  corners; 6+ simultaneous hues (cyan, yellow, blue, red, gold, white) violate
  NHTSA's ≤4-color limit.
- **Alerts (`caution.png` & `critical.png`).** **Good:** strong redundant
  color + text + threshold + full-screen frame (`BOOST WARNING · 注意 1.15
  bar(g) 以上` amber; `BOOST CRITICAL · 警告 1.65 bar(g) 以上` red). **Bad:**
  **classic IAC miss (Principle 4)** — the actual **`ブースト` (`1.30` /
  `1.77 bar(g)`) tile stays plain white** with no local amber/red highlight,
  forcing the driver to read the bottom banner and hunt back to the card; all
  18+ surrounding values, sparklines, and the red `DRIVE` tab stay at full
  visual loudness instead of receding behind the alert (Principle 9).
- **`SYSTEM` (`engine.png`, parked view).** **Good:** strong educational
  paddock schematic linking highlighted `04` cylinder across diagram and data
  table, honestly labeled `模式表示`. **Bad:** heavy 3D cutaway pistons/crank
  + 4×6 numeric table + 8-item bottom part strip + top chrome bar remain dense
  even for parked diagnostics; uses `°KW` instead of `°CA` (Principle 5).

### Commercial OEM G-meter & multifunction gauge references (text-only)

User-supplied commercial photographs and owner's-manual pages reviewed for
G-meter layouts and scale-label ergonomics. Third-party images and copyrighted
manual PDFs are **not** copied into this repository.

- **Mercedes-AMG G-meter**
  - **Good:** four bold cardinal peak/live numbers directly outside the N/E/S/W
    perimeter endpoints (`0.01`, `0.00`, `0.00`, `0.00 [g]`); diagonal ring
    labels (`0.5`, `1.0`, `1.5`) at ~45° keep the horizontal and vertical axes
    clear of text collisions.
  - **Bad:** checkered-flag background adds distracting visual texture behind
    the rings (Principle 9); dense minor tick hash marks along both crosshairs
    add noise for quick mid-corner glances.
- **Porsche 718 *Maximum G-Force***
  - **Good:** ultra-minimal single-circle plot using **sparse dotted crosshair
    markers** instead of heavy solid lines; four bold cardinal peak numbers
    (`1.07` top, `1.25` left, `1.27` right, `0.72` bottom) read immediately
    without extra side cards (Principles 3, 4, 9).
  - **Bad:** full-width bright red `Reset` bar sits directly beneath the plot,
    introducing decorative red that competes with `CRITICAL` states
    (Principle 7).
- **Dual-axis segmented bar cross (Ferrari-style `G FORCE`, `0–0.5–1`)**
  - **Good:** high single-axis legibility along four orthogonal segmented arms;
    simple for judging longitudinal or lateral magnitude independently.
  - **Bad:** removes circular friction-circle rings, sacrificing **2D vector
    integrality** (combined grip magnitude and angle are harder to judge at a
    glance than a single point in a circle; Principle 5 / Wickens PCP); glossy
    dome overlay invites glare (Principle 11); orange `0.5` ticks mimic `Warn`
    hue (Principle 7).
- **Koenigsegg G-Force**
  - **Good:** large, high-contrast minimal 3-ring radar plot with clean spatial
    mapping across `ACCELERATION`, `DECELERATION`, `LEFT`, and `RIGHT`.
  - **Bad:** four redundant circular corner dials duplicate what compact
    cardinal numbers around the circle already convey, consuming excessive area
    on a `1280 × 480` wide strip (Principles 1, 9).
- **Nissan GT-R R35 MFD `Custom View 4` & *2013 Owner's Manual* (Section 10)**
  - **Good:** consistent 180° semicircles with outer major/minor ticks,
    unobstructed centered hero digits (`156`, `116`, `131`), and clear orange/red
    end-band tick hints; manual pp. 10-15 and 10-21 document road-slope zero
    bias when stopped and a far-left VDC/ABS activation marker on large panels.
  - **Bad:** dense 6-number outer crowns (`150, 180, 210, 240, 270, 300`) shrink
    scale labels below **MIL-STD-1472H** minimums (`13 px` @ 700 mm / `15 px` @
    800 mm on an 8.8″ panel; Principle 2) and crowd compact cards. *Design rule
    adopted:* offer scale numbers only as an **optional toggle**, sparse (3–4
    logical values max), `≥16 px` nominal height, placed **outside** the arc or
    **below** the bar.
  - **Falling-rain 20 s timeline note (`Cornering G`, pp. 10-14, 10-21; `Accel` /
    `Braking`, pp. 10-18 to 10-19):** scrolling history plots are useful for
    post-corner smoothness coaching or passenger review, **not** quick
    mid-session trackday glances — they split axes across separate timelines and
    hide instantaneous combined grip (Principles 3, 5, 9). Note also that the
    GT-R manual's `284°F (140°C)` transmission red zone (p. 10-11, drivable to
    `295°F / 146°C` before oil replacement) is **platform-specific**; keep the
    Supra ZF 8HP51 `230°F Warn / 248°F Crit` limits unchanged.
- **Ford Mustang (`Auxiliary Gauges`, S650)**
  - **Good:** explicit cardinal labels (`Brake` / `Acceleration` / `Lat. G`)
    paired with bold peak readouts (`1.25`, `0.75`, `1.02`, `1.07`); compact
    top-down car icon immediately grounds orientation; plain text `Reset`
    avoids decorative red.
  - **Bad:** elongated hexagonal frame stretches the horizontal axis wider than
    vertical, distorting perceived vector magnitude and angle (violates
    **Principle 5** circular isotropy); orange tick marks mimic `Warn` hue
    (Principle 7); glossy screen + dust wash out the faint polygon outline
    (Principle 11); no ring numbers.
- **Chevrolet Corvette C8 (`G-Force`)**
  - **Good:** true circular isotropic scale with **four bold cardinal peak
    readouts** (`1.33`, `1.43`, `1.22`, `1.12`) AND a continuous radial peak
    envelope showing combined grip asymmetry at every angle; calm cyan-blue
    avoids decorative red/amber (Principle 7).
  - **Bad:** adjacent ~270° circular `Power` / `Torque` dials waste space and
    shrink `0 / 495 / 470` endpoints (Principles 1 & 2); blue ambient wallpaper
    behind the plot lowers daylight contrast (Principle 11); **permanent
    session-total ring** locks in the biggest curb/bump until manually reset
    instead of decaying to reflect recent corners. *Design rule adopted:* offer
    a **decaying area slice** tied to the `Persistence` window (`0.5–12 s`) so
    drivers get C8-style radial feedback without permanent bump saturation.

### Consolidated Good / Bad comparison matrix (Pass 2 — 13 aftermarket + 7 OEM sets)

Cross-checked against **Liu & Shen (2025)**, **NHTSA DOT HS 812 360**,
**MIL-STD-1472H**, **Wickens & Carswell (1995)**, and **SAE J1757-1 (2021)**.
Use this matrix alongside the **17 Design principles** at the top when
iterating on [`previews/trackday-gauges.html`](previews/trackday-gauges.html).

| Sample set (provenance) | Good (principles met) | Bad (principles violated) |
| --- | --- | --- |
| **kchan438/supralink** (5-page A90 suite) | Best `DME`/`CDS` signal catalog; calm dark cards; shared-zero `C1–C6` alignment; honest knock-retard note | Static `Min 22 PSI` & `4436` abs/gauge gap; `°KW` unit; duplicate G bars; skinny pedals; bottom nav steals height; `Overview` duplicates cluster `RPM` |
| **Supra Performance HUD** (paired receiver sim, HUD) | Dark background `10:1` balance; emergent RPM/PSI symmetry on `[3]`; valid HUD exception | Tight `RPM`/`HP`/`PSI`/`TQ` crowding; decorative orange mimics alerts |
| **GR Deck** (1280×480 preview) | Functional grouping; aligned `C1–C6` pistons (emergent feature) | High IAC & schematic clutter; dark-red RPM collapses in sun; red cue conflict; duplicates cluster `RPM` |
| **FuelDeck** (real garage photo) | High task proximity (`E85`/`91`); bold digits resist glare; zero cluster duplication | Medium-blue card drops `CR`; `Target` detached; forecast styled like live |
| **IDRIVE GAUGE APP** (rendered preview) | Exemplary thermal pairing + separate G plot with labeled `1/2 g` rings | All-blue erases cold vs op; dim gray labels wash out; unlabelled red arcs; duplicates cluster `D3`/`PRND` |
| **Sport HUD** (BMW F30 HUD sim) | Aligned `OIL`/`COOLANT` bars; `-- °C` unavailable state; valid HUD rev-band exception | Normal bars filled red (Stroop conflict); bright scale remains on `-- °C` |
| **iDriveDeck emu** (`v0.7.20`, sim) | Bar vs circular A/B proves bars preserve digit size; `WarmDeck` target ticks | Uniform teal hides vitals; no limit ticks; 5 bottom buttons eat height; `SportDeck`/`ShiftDeck` duplicate cluster `RPM`/`speed`/`gear` |
| **iDriveDeck real photos** (BMW EntryNav2) | `—` unavailable dash; crisp night digits; clear night shift lights | Thin fonts wash out in glare (`01`); amber-everywhere kills `Warn` (`06`/`07`); `05` duplicates cluster `speed`/`RPM` |
| **CalgonDD/Custom-ID6-Apps** (2 cars + previews) | Selective amber on calm white `Boost`; clear `Tyres` bar colors; honest `G` note | `"OK"` banner over amber tiles; green wheel icons on hot/cold tires; red `G` plot; `Shift` duplicates cluster `gear`/`speed`/`RPM` |
| **NBTFoundry/nf-gauges** (test build, not on-car) | Calmest contrast; `• DME 24 HZ` pill; B58-correct top-zero negative retard bars | Zero chromaticity jump (`Δu'v' = 0`) on white bars; ~260° arcs; omitted units/endpoints; duplicates cluster `gear`/`mode` |
| **pondntw/id6-deck-mods** (rendered preview) | Upgrades vitals to bars; adds `LAT`/`LONG`, warmup timer, actionable `2500 RPM` cap | Bright orange-red on all healthy items destroys `Warn`/`Crit`; dim red headers |
| **SupraMKV `#71`** (real A90 GR Supra 8.8″ photos) | Bold hero digits survive sun; labeled G rings + `CDS` source; `--` key-off | Decorative red/blue skins break visual momentum; tiny `°C` units; `-0.00 g`; `1.0 bar @ 0 rpm` caveat; duplicates cluster `RPM` (hero on key-off) |
| **jza80aaa/supra-live** (`v0.8.6`, PC sim) | Source pill (`MOST`); target+delta sparklines; raw-only alerts/logs; `bar abs` label | Severe clutter across `DRIVE A–D` (bezels, spinning gears/pistons, 18–25+ elements); alert leaves tile white; red normal boost collides with `CRITICAL`; 6+ hues; `1.0` overlapped; duplicates cluster `RPM` (giant dial ×3) |
| **Mercedes-AMG G-meter** (OEM ref, text-only) | 4 bold cardinal N/E/S/W numbers; diagonal `0.5/1.0/1.5` ring labels | Checkered-flag texture clutter; dense crosshair tick hashes |
| **Porsche 718 *Maximum G-Force*** (OEM ref, text-only) | Ultra-minimal ring + sparse dotted crosshairs + 4 bold cardinal peaks | Bright red full-width `Reset` bar mimics `CRITICAL` hue |
| **Dual-axis bar cross** (Ferrari-style OEM ref, text-only) | Clear single-axis magnitude per orthogonal arm (`0–0.5–1`) | Loses 2D friction-circle vector integrality; glossy glare dome; orange `0.5` ticks |
| **Koenigsegg G-Force** (OEM ref, text-only) | Large clean minimal 3-ring radar plot + clear cardinal symmetry | 4 extra circular corner dials waste 480 px strip height & duplicate plot |
| **Nissan GT-R R35 MFD** (`Custom View 4` + manual) | Consistent 180° arcs, unobstructed center digits; slope-bias & VDC/ABS manual notes | Dense 6-number crowns shrink labels below 15 px; 20 s "falling rain" splits axes (coaching-only) |
| **Ford Mustang** (`Auxiliary Gauges`, OEM ref, text-only) | Explicit `Brake`/`Accel`/`Lat. G` labels + bold peaks; car icon; quiet `Reset` | Non-circular hex distorts 2D isotropy; orange ticks mimic `Warn`; glare-prone dim outline |
| **Chevrolet Corvette C8** (`G-Force`, OEM ref, text-only) | True circle + 4 cardinal peaks + continuous radial envelope; calm blue palette | Permanent session-total ring saturates on curb bumps; ambient wallpaper lowers glare contrast |

### Practical takeaways from the examples

- Start each page with the one or two values that answer the driver's most
  likely question; make supporting values visibly secondary.
- Avoid uniform grids where critical engine-health signals (`Oil press.`,
  `Coolant`, `Oil temp`, `Trans temp`) look identical to secondary tuning data,
  and avoid shrinking numbers just to fit inside circular arcs.
- **Never use amber, orange, or red as a decorative theme color** on healthy
  gauges (as seen in `iDriveDeck` night photos and `pondntw/id6-deck-mods`) —
  it destroys warning salience when a real `Warn` or `Critical` limit hits.
- Use **thick, high-contrast digits** (not thin labels) so readouts survive
  direct cabin daylight glare as seen in `01_boostdeck_daylight.jpg`.
- Keep status banners consistent with tile states — never display `"OK - ALL
  SYSTEMS NORMAL"` while individual gauges are amber/red, and keep wheel/icon
  colors aligned with their paired bar colors (see `CalgonDD` `Boost` & `Tyres`).
- A live transport/cadence indicator (like `NBTFoundry`'s subtle `• DME 24 HZ`)
  is a helpful provenance cue alongside explicit `STALE` / `NO DATA` states.
- Keep repeated scales, background grids, decorative geometry, and labels
  only when they help identify a range, limit, direction, or comparison.
- A focused one-task page can be intentionally sparse; do not fill its space
  just because a competitor shows more data. Keep rare settings buttons out of
  the driving viewport when a 480 px screen height is tight.
- For G-load, use the acceleration-vector plot once with labeled rings, axes,
  and optional tracer persistence. Keep color as a non-alert performance
  reference (`blue ≤0.9 g`, `green ≥1.0 g`), not a red/warning ladder.
- Always pair every hero number with its unit and use consistent color meaning
  across sibling pages (`blue` cold/warmup, `green` operating, `amber` Warn,
  `red` Critical).
- Review every layout at the measured viewing distance and actual display
  scale. Small numbers in a desktop preview may be unreadable at the seat even
  when the mockup looks balanced on a laptop.
- Keep a human-readable unavailable state and label estimated/after-fill
  values as estimates; visual polish cannot make stale or inferred data live.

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
- BMW B58 Gen 2 stock reference calibration (`00005D55508C05`, `B58O1`): [dmacpro91/BMW-XDFs](https://github.com/dmacpro91/BMW-XDFs/tree/master/B58gen2/00005D55508C05) (reference Gen 2 ROM; confirm exact A90 Supra SW ID).
- A90 Supra parked-idle DME `0x12` scan (`2026-12-12`, `NBTevo_T24081I`, 578 requests): [kchan438/supralink `docs/diagnostics/README.md`](https://github.com/kchan438/supralink/blob/main/docs/diagnostics/README.md) (`idle-comparison.csv`).
- High Performance Academy (`hpacademy.com`) technical articles on race engine coolant (`90–95°C` sweet spot, `85–105°C` track window) and oil temperature (`100–110°C` optimum, `>120–130°C` thinning/pressure loss).
- ZF Group (`zf.com`) *LifeguardFluid 8 / 9* product datasheets & service information (`30–50°C` service fill-check window; accelerated fluid aging at sustained high temperatures). No single bulk max operating limit is published by ZF; exact `GA8HP51Z` Hot Mode / fault thresholds should be verified in ISTA.
  describes the 8.8-inch 1280 × 480 screen and the 2020 base-model 6.5-inch
  800 × 480 exception. Confirm the installed vehicle's actual unit.
- SupraLink project context: [factory telemetry and UI evidence](https://github.com/kchan438/supralink/blob/main/docs/SUPRALINK_FACTORY_TELEMETRY_AND_UI.md),
  [current five-page description](https://github.com/kchan438/supralink/blob/main/native/supralink/README.md), and the
  [existing 1280 × 480 screenshots](https://github.com/kchan438/supralink/blob/main/docs/screenshots/overview.png).
