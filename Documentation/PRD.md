# PRD — FDM Screw Hole Calculator

**Version:** 0.1 (backend / functional specification)
**Scope:** Calculation engine, data model, validation, export. UI layout is specified separately.
**Target process:** FDM only. Resin, SLS, and machined plastics are out of scope.

---

## 1. Purpose

Given a screw specification and a set of print/design parameters, produce the preferred hole
geometry for a self-threading fastener in an FDM-printed part, plus an optional ballpark
strength estimate and a minimum wall thickness recommendation.

The tool is intended to serve two users simultaneously:

- **Dimensioning user** — wants hole geometry only. Never touches the stress step.
- **Sizing user** — wants a defensible ballpark load estimate with an explicit safety factor.

The tool does not replace physical testing. All strength outputs are estimates.

---

## 2. Scope boundaries

Explicitly **out of scope**:

| Excluded | Reason |
|---|---|
| Clearance hole / head recess in the mating part | Only the threaded part is calculated |
| Heat-set inserts | Different joint class |
| Temperature derating | Calculator assumes 22 °C / 70 °F (stated in output) |
| Screw tensile/shear strength | Not calculating whether the screw itself is the weak link |
| Blind vs. through hole depth planning | Engineer's responsibility |
| Boss splitting as a global body | Only local wall around the hole is considered |
| Nozzle diameter / extrusion width | Not requested from the user; walls reported in linear units only |
| Repeated assembly cycles | All outputs are single-insertion; stated as a note |

---

## 3. Units

**Internal canonical unit is millimetres.** All computation is performed in mm and MPa.

Two independent unit selectors exist:

1. **Screw data units** (metric / English) — affects only how the screw catalogue and custom
   screw entry fields are presented and parsed. Converted to mm on ingest.
2. **Display units** (metric / English) — affects all calculator output. Independent of (1).
   A user may select an imperial screw and view results in mm, or vice versa.

Pitch is stored as pitch in mm. TPI is derived for display only: `TPI = 25.4 / P_mm`.

Custom shear strength entry has its **own** unit selector (MPa / psi), independent of both of
the above, because material datasheets are published in both.

### 3.1 Rounding

Rounding is applied **after** conversion to display units, never before.

| Output | Rule |
|---|---|
| Radial thread depth | Round **up** to 0.1 mm (metric) or 0.005 in (imperial) |
| All other linear dimensions | Round to nearest 0.025 mm or 0.001 in |
| Forces / torques | Sensible significant figures, 3 sig figs |

Rounding is presentation-only. Downstream calculations always use unrounded mm values.

---

## 4. Screw classes

Four classes. Class determines the hole-diameter strategy and the default cut/form flag.

| Class | Hole strategy | Default cut/form |
|---|---|---|
| Machine screw | Tap-drill formula (§5.1) | Cut |
| Thread-forming for plastic | Volume displacement (§5.2) | Form |
| Wood / drywall screw | Volume displacement (§5.2) | Form |
| Custom | Selected by user's cut/form flag | User-set |

The **cut/form toggle** is auto-set on screw selection and user-overridable in custom mode.
Its only effect is selecting the hole-diameter strategy. It does **not** affect the relief
volume model — see §6.

Wood screws and drywall screws are treated identically. No special-casing.

### 4.1 Catalogue data

Each catalogue entry stores, in mm:

- `d_major` — nominal major / crest diameter
- `pitch` — mm
- `d_root` — root (minor) diameter
- `thread_angle` — included flank angle, degrees
- `class` — machine | forming | wood
- `form_factor` — thread-form fill fraction (see §4.2)
- `mfr_recommended_hole` — optional, mm; used only for the slider marker (§9.3)

Gauge-number screws: nominal diameter in inches is `D = 0.060 + 0.013 × N`. Pitch and root
diameter are table lookups; no closed-form exists for either.

### 4.2 Thread form factor `f_form`

The fraction of the annulus between `d_root` and `d_major` that is actually thread material.

- 60° symmetric (UN / ISO metric): `f_form = 0.50`
- Thread-forming plastic screws (Delta PT / Remform class, ~30° included): `f_form = 0.38`
- Wood / drywall (asymmetric, sharp): `f_form = 0.42`

These are **explicit editable constants**, one per thread form, stored in the same versioned
data file as the material table. They are a direct multiplier on displaced volume and on
thread shear area; a wrong value is a proportional error, so they must never be buried in a
function body.

### 4.3 Custom screw entry

Required fields: `d_major`, `pitch`, `d_root`, `thread_angle`, cut/form flag.
`f_form` defaults from the flag but is user-overridable.

Do **not** derive `d_root` from `d_major + pitch` assuming a 60° UN form. That assumption
fails for every non-machine-screw case.

---

## 5. Hole diameter

### 5.1 Machine screws — tap drill model

```
D_hole = d_major − (pct / 100) × 1.2990 × pitch
```

Unit-agnostic given mm inputs. Validation: 1/4-20 @ 75 % → 0.2013 in (#7 drill).
M6×1.0 @ 75 % → 5.026 mm (5.0 mm drill).

### 5.2 Forming / wood screws — volume displacement model

Thread engagement percentage is defined as the fraction of the maximum displaceable volume
that is actually displaced. Displaced volume at a given hole diameter, per unit depth:

```
V'(D_hole) = (π/4) × (d_major² − D_hole²) × f_form
```

Maximum occurs at `D_hole = d_root`. Therefore:

```
pct/100 = (d_major² − D_hole²) / (d_major² − d_root²)
```

Solving for the hole diameter:

```
D_hole = sqrt( d_major² − (pct/100) × (d_major² − d_root²) )
```

`f_form` cancels out of the hole-diameter calculation entirely — it only appears in the
relief volume (§6).

Endpoint behaviour:
- `pct = 0` → `D_hole = d_major` (no displacement)
- `pct = 100` → `D_hole = d_root` (screw fills exactly its own root-to-crest envelope)

100 % is physically attainable and non-pathological. Real plastics accommodate the thread
form elastically. It is not optimal, but it works.

Cross-check: M3×0.5 at 75 % gives 2.554 mm via this model vs. 2.50 mm via the tap-drill
formula — consistent to within a drill size, as expected.

### 5.3 Root diameter clamp

```
D_hole = max(D_hole, d_root)
```

Applied **before** ID compensation. ID compensation exists to make the as-printed hole land
on the calculated nominal; clamping after compensation would fight the user's calibration
and produce false errors. This clamp is expected to be inert in normal operation — it exists
to catch inconsistent custom screw data.

### 5.4 ID compensation

```
D_final = D_hole + id_compensation
```

Single scalar offset in display units, converted to mm. Default 0. Positive enlarges,
negative shrinks. Applied last.

**Guard:** if `D_final <= 0`, hard error.

### 5.5 Radial thread depth

```
rtd = (d_major − D_final) / 2
```

Displayed rounded **up** per §3.1. The unrounded value is used for the relief depth clamp.

---

## 6. Relief cuts

**Three slots at 120°.** Three self-centres; two leaves a compliant axis the screw drifts
along. Purposes: seam hiding, radial compliance (thread skip instead of strip), and a channel
for displaced material.

The forming volume model is used for **both** cut and form screws. Cutting screws given
somewhere to push material behave essentially as forming screws in FDM plastic.

### 6.1 Depth independence

Required slot cross-sectional area comes from equating displaced volume to slot volume. Both
sides scale linearly with depth, so depth cancels:

```
A_req = (π/4) × (d_major² − D_final²) × f_form × 1.25
```

(1.25 = 25 % safety allowance.)

**Consequence: hole depth is not an input to the geometry step.** Thread depth is requested
only in the optional stress step.

### 6.2 Slot sizing

Two-stage: size from a nominal width, then clamp depth and let width absorb the remainder.

```
w_nominal   = 0.25 × d_root
depth_calc  = A_req / (3 × w_nominal)
depth       = min(depth_calc, k × rtd_unrounded)      # k = 2.5
depth       = max(depth, 0.30)                        # absolute floor, mm
width       = A_req / (3 × depth)
```

The depth clamp exists because the hoop load path runs circumferentially through perimeters,
and a deep narrow slot severs more of them than a shallow wide one at equal removed volume.
It also directly drives total wall thickness.

The 0.30 mm depth floor prevents fine pitches from computing a slot thinner than a single
extruded bead.

### 6.3 Circumferential fraction cap

```
frac = 3 × width / (π × d_major)
```

Cap at `frac ≤ 0.35`. If the cap binds, the geometry cannot accommodate the displaced volume:
**warn** that material may pack rather than relieve, and suggest a plain round hole or a lower
thread percentage. Clamp width to the cap value and proceed.

### 6.4 Slot extent

- Runs from the top face down to the start of the conical bottom.
- Does **not** extend into the cone.
- Slot axial length and effective engagement length are distinct quantities and must not
  share a variable name.

### 6.5 Small screws

Below roughly M2, a plain round hole is preferred. This is guidance in the output, not a
hard block.

---

## 7. Hole feature geometry

Output geometry, to be shown dimensioned in the spec sheet:

| Feature | Specification |
|---|---|
| Entry chamfer | 45°, major diameter = `d_major + 0.25 × pitch` |
| Lead-in | Tapers `d_major` → `D_final` over `3 × pitch` axially |
| Bore | `D_final`, three relief slots per §6 |
| Bottom | Conical |

The lead-in exists so the screw starts square and the top layers don't blow out.

---

## 8. Stress estimate (optional step)

Gated on the user entering a **safety factor**. Blank by default; no forces are computed
until an SF is supplied. This keeps the SF a deliberate engineering decision and keeps the
dimensioning-only user out of the stress path entirely.

Inputs: material, thread depth, safety factor, load duration toggle.

### 8.1 Effective engagement length

Thread depth `L_entered` is measured from the **top face down, chamfer and lead-in included**.
The lead-in ramps engagement from zero to full over 3 pitches, contributing on average half of
that. Internally:

```
L_eff = L_entered − 1.5 × pitch
```

This deduction is not surfaced to the user. The 45° chamfer contributes roughly 0.125 × pitch
of additional axial depth; this is absorbed into the 1.5 × pitch figure.

> **Code comment required at this line.** The chamfer contribution is deliberately folded in.
> Do not "fix" it by adding a separate chamfer term.

Short engagements will yield small or non-positive `L_eff`. This is correct behaviour — a
very short engagement in plastic genuinely is near-worthless, and the user receives the force
report for the geometry actually drawn. No floor, no special-casing.

Warnings in §10 test the **entered** value; `A_s` is computed from `L_eff`.

### 8.2 Thread shear area

The internal-thread stripping surface is a cylinder at the **major** diameter, reduced by the
thread form factor and by the material removed for the relief slots:

```
A_s = π × d_major × L_eff × f_form × (1 − frac)
```

The `(1 − frac)` term is mandatory. Without it the relief slots appear to be free.

### 8.3 Material properties and derates

```
τ_allow = τ_shear × creep_derate / SF
```

`creep_derate`:
- Short-term load: 1.0
- Sustained load: per-material value, default 0.60

Plastic joints relax 20–50 % of preload within the first 24 hours. The toggle makes this
explicit rather than silently optimistic.

### 8.4 Outputs

**Pullout force:**
```
F_pullout = A_s × τ_allow
```

**Stripping torque:**
```
T_strip = A_s × τ_allow × (d_major / 2)
```

**Driving torque** (thread-forming resistance plus head friction) — estimated per class.
Flagged with **±50 % uncertainty**; nut factors for plastic are highly variable.

**Torque ratio:**
```
ratio = T_strip / T_drive
```
Target ≥ 2.5 : 1 for a reliable assembly process. Below that, warn — the assembler cannot
reliably seat the fastener without stripping it.

**Recommended install torque:** stated explicitly, well below `T_strip`.

A single stripping-torque number is not actionable on a shop floor. All three (strip, drive,
recommended install) plus the ratio must be reported.

---

## 9. Wall thickness

Two independently computed values.

### 9.1 Geometric minimum — always shown

```
t_geometric = relief_depth + 0.40 mm
```

Measured from the relief slot **floor**, which is the true material boundary. The slot cuts
significantly deeper than the thread crest — typically 2–3× — so the slot floor always
governs, not the thread.

**Radial thread depth is contained within the relief depth and must not be added separately.**
Doing so double-counts. Display both values, but the boundary is set by the slot.

0.40 mm is the manufacturing minimum.

### 9.2 Strength-matched — shown only when material and SF are entered

Sized such that the wall's shear capacity meets or exceeds the thread's:

```
t_strength = max(t_shear_matched, t_geometric)
```

When geometry governs, the resolution happens silently on the back end. No user alert.

> **Known model limitation:** under a pure shear-matched model, the wall requirement is
> almost always below the geometric minimum, so geometry governs in nearly all cases. The
> physically correct governing mode for an FDM wall is **hoop / radial tension** driven by
> wedge action from the thread flank angle. See §11 TODO.

### 9.3 Slider marker

Where a `mfr_recommended_hole` exists for the selected screw, display a marker on the thread
percentage slider at the corresponding percentage. This makes deviation from the
manufacturer's specification a visible decision rather than an accident — deliberately going
oversize in difficult materials is legitimate practice, but the user should see they're doing it.

Slider default: **75 %** for all screw classes.

---

## 10. Validation and warnings

### 10.1 Hard errors — block calculation

| Condition | Message |
|---|---|
| `D_final <= 0` | Compensation drives hole diameter to zero or negative |
| Custom data inconsistent (`d_root >= d_major`, `pitch <= 0`, etc.) | Invalid screw geometry |

### 10.2 Warnings — display, do not block

| Condition | Severity | Note |
|---|---|---|
| Thread % > 75 | **Red** | Sharply rising drive torque for negligible strength gain |
| `L_entered < 1.5 × d_major` | Amber | Engagement likely insufficient |
| `L_entered > 3 × d_major` | Amber | Screw likely fails before threads; added depth not productive |
| `frac` cap binds (§6.3) | Amber | Material may pack rather than relieve |
| Root diameter clamp active (§5.3) | Amber | Check custom screw data |
| Torque ratio < 2.5 | Amber | Narrow assembly window |
| `d_major < 2 mm` | Info | Consider a plain round hole |

### 10.3 Standing notes on every output

- Calculations assume 22 °C / 70 °F. No temperature derating is applied.
- Reported forces are **single-insertion**. Plastic threads degrade on reassembly.
- To realise the seam-hiding benefit of the reliefs, the print seam must be placed inside a
  relief slot — use seam painting or set seam alignment accordingly. This does not happen
  automatically.
- Estimates only. Not a substitute for physical testing.

---

## 11. Material data table

Externalised, versioned, and editable. Edited at application version changes, not by end users
(though the custom material option covers ad-hoc needs).

### 11.1 Schema

```json
{
  "table_version": "1.0",
  "table_date": "2026-07-23",
  "form_factors": {
    "un_60":     0.50,
    "forming":   0.38,
    "wood":      0.42
  },
  "materials": [
    {
      "name": "PLA",
      "tau_shear_in_plane": 0.0,
      "tau_shear_interlayer": 0.0,
      "tau_hoop": null,
      "creep_derate_sustained": 0.60,
      "source": "",
      "notes": ""
    }
  ]
}
```

### 11.2 In-plane vs. interlayer

Both columns exist in the schema. **For version 1.0 they are populated with identical values.**

Rationale: the pullout failure surface is a cylinder at `d_major` with sliding along the screw
axis. Within any given layer that means adjacent beads sliding past one another — a bead
sidewall weld, not a layer interface. Layer interfaces cross that surface transversely and are
carried along rather than loaded. Torque loading slides the same cylinder tangentially, again
bead-to-bead within a layer. Both load cases act on the same interface, so a single value is
correct. The columns are split for future refinement only.

### 11.3 `tau_hoop` — TODO

Reserved, currently `null`, **with no consumer**. Do not partially wire it; a column that
looks used but isn't is worse than an empty one.

```
TODO: implement hoop/radial tension wall model.
Governing mode is wedge-driven radial pressure from the thread flank angle.
thread_angle is already captured in the custom screw field set for this purpose.
Consumer will be §9.2 t_strength.
```

### 11.4 Custom material

User enters shear strength with an independent MPa / psi selector, plus an optional creep
derate. Stored in session state and snapshotted on export like any catalogue material.

---

## 12. Session export

### 12.1 Requirements

All export paths must work **fully offline** on Windows, Linux, and macOS. Single-file HTML,
no CDN dependencies, no external font loading. All infographics as inline SVG so they
vectorise on print.

### 12.2 Paths

1. **PDF** — print stylesheet + `window.print()`. Primary path. Gives vector output, selectable
   text, no rasterisation. Chrome, Firefox, and Safari differ in margin handling and page-break
   behaviour; the spec sheet layout must be verified on all three.
2. **JSON** — full session state, re-importable.
3. **URL hash** — state encoded in the fragment, shareable and reloadable.

### 12.3 Snapshot requirement

Exports must embed the **actual numeric values used**, not just the material name:

- `tau_shear` value used
- `f_form` value used
- `creep_derate` applied
- `table_version` and `table_date`

A session reloaded under a newer table version must reproduce the numbers printed on the
original PDF. Without the snapshot, an old session silently recalculates against new data and
the exported artefact becomes a guess rather than a record.

On import, if the embedded `table_version` differs from the running version, use the embedded
values and flag the discrepancy in the UI.

---

## 13. Calculation order

Order is load-bearing. Do not rearrange.

```
1.  Ingest screw data → canonicalise to mm
2.  Select hole strategy from class + cut/form flag
3.  D_hole                                     (§5.1 or §5.2)
4.  Clamp D_hole ≥ d_root                      (§5.3)   ← before compensation
5.  D_final = D_hole + id_compensation         (§5.4)
6.  rtd = (d_major − D_final) / 2              (§5.5)
7.  A_req                                      (§6.1)
8.  depth (clamped), width, frac               (§6.2, §6.3)
9.  t_geometric                                (§9.1)
    ── optional path below, gated on SF ──
10. L_eff = L_entered − 1.5 × pitch            (§8.1)
11. A_s                                        (§8.2)
12. τ_allow                                    (§8.3)
13. F_pullout, T_strip, T_drive, ratio         (§8.4)
14. t_strength                                 (§9.2)
15. Round to display units                     (§3.1)   ← last, presentation only
```

---

## 14. Reference case

Regression target. M3×0.5 thread-forming, 75 %, PLA, zero compensation.

| Quantity | Value |
|---|---|
| `d_major` | 3.000 mm |
| `d_root` | 2.387 mm |
| `D_hole` @ 75 % | 2.554 mm |
| `rtd` (unrounded) | 0.223 mm |
| `rtd` (displayed) | 0.3 mm |
| `A_req` | 1.216 mm² |
| `w_nominal` | 0.597 mm |
| `depth_calc` | 0.679 mm |
| `k × rtd` (k = 2.5) | 0.558 mm → **clamp binds** |
| `depth` | 0.558 mm |
| `width` | 0.727 mm |
| `frac` | 0.231 (under cap) |
| `t_geometric` | 0.958 mm |

---

## 15. Open items

- `T_drive` estimation method per screw class is not yet specified. Needs a nut-factor model
  or an empirical table; either way it carries the ±50 % flag.
- `tau_hoop` model (§11.3).
- Material table initial population — values must be sourced and the `source` field completed
  for each entry.
