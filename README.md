# FDM Screw Hole Calculator

**Version 0.3.1**

A single-file, portable web calculator for designing self-threading screw holes in FDM 3D-printed parts.

Given a screw specification and print/design parameters, the tool produces:

- **Preferred hole geometry** — diameter, relief cuts, chamfers, lead-in, and wall thickness
- **Optional strength estimates** — pullout force, stripping torque, and recommended install torque
- **Minimum wall thickness** — geometric recommendation, measured from the relief slot floor

## Status

Pre-release. The geometry engine implements the specification in full. The strength
path is structurally complete but is **not yet suitable for load-bearing design**:

- **Material shear strengths are unsourced ballpark placeholders.** Every entry in the
  material table is marked `PLACEHOLDER` and must be sourced before the strength
  outputs mean anything.
- **The driving-torque model is unvalidated.** It uses a per-class coefficient that has
  not been checked against test data, and carries a ±50% uncertainty flag.
- **Strength-matched wall thickness is planned, not implemented.** Only the geometric
  minimum is currently produced. The governing failure mode for an FDM wall is
  hoop/radial tension driven by the thread flank angle; that model is still to be built.

## Quick Start

Open `index.html` in any modern browser. No build step, no server, no dependencies.

The calculator works entirely offline. All data (screw catalogues, material tables, calculations) are embedded in the single HTML file.

## Features

### Screw Classes
- **Machine screws** — tap-drill formula with cut threads
- **Thread-forming screws** — volume displacement model for plastic
- **Wood/drywall screws** — volume displacement with asymmetric thread profiles
- **Custom screws** — full user-defined geometry with editable thread form factors

### Geometry Engine
- Dual unit support (metric/imperial) with independent screw data and display unit selectors
- Thread engagement percentage slider (default 75%)
- Automatic ID compensation for printer calibration
- Three relief slots at 120° for seam hiding, radial compliance, and displaced material channels
- Entry chamfer and lead-in taper for clean screw insertion

### Strength Analysis (Optional)
- Material-specific shear strength with creep derating (see [Status](#status) — values are placeholders)
- Pullout force and stripping torque calculations
- Driving torque estimates with ±50% uncertainty flag
- Torque ratio analysis for reliable assembly
- Safety factor gated — no forces computed until explicitly entered

### Export Options
- **PDF** — print stylesheet with vector SVG graphics
- **JSON** — full session state, re-importable

## Design Philosophy

The tool serves two distinct user workflows:

1. **Dimensioning users** — want hole geometry only, never touch the stress analysis
2. **Sizing users** — want defensible ballpark load estimates with explicit safety factors

All strength outputs are estimates. The calculator does not replace physical testing.

## Technical Details

- Single HTML file, no external dependencies
- All computations in millimeters and MPa internally
- Rounding applied only at display, never in calculations
- Session snapshots embed actual numeric values for reproducibility
- Responsive layout with print-optimized stylesheets

## License

GNU Affero General Public License v3.0. See [LICENSE](LICENSE) for details.

## Documentation

- [Product Requirements Document](Documentation/PRD.md) — complete functional specification, calculation formulas, and validation rules

## Author

ChrisRay97 (2026)
