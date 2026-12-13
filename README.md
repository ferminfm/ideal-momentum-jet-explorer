# Ideal Momentum Jet Explorer

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![React](https://img.shields.io/badge/React-19-blue.svg)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-blue.svg)](package.json)
[![Vite](https://img.shields.io/badge/Vite-8-purple.svg)](package.json)

Interactive reduced-order model for circular, rectangular, and elliptical atomizing jets.

[Open the app](https://ferminfm.github.io/ideal-momentum-jet-explorer/) · [Source code](https://github.com/ferminfm/ideal-momentum-jet-explorer) · v0.2.0

**Fermín Franco-Medrano** — Ensenada Campus, Autonomous University of Baja California / Institute of Mathematics for Industry, Kyushu University

The explorer uses a conservative, locally homogeneous two-phase jet model to
show how nozzle geometry and prescribed spreading affect bulk velocity,
composite density, dynamic pressure, and entrainment. All calculations run in
the browser. The interface is available in English, Japanese, and Spanish.

This research prototype is intended for teaching and exploratory analysis.
It requires independent validation before engineering use.

## Try a comparison

1. In **Quick start examples**, apply **Circular baseline**. Inspect the
   expanding cross-section in 3D and the normalized area and pressure curves.
2. Click **Add current case to comparison**. Increase one spreading half-angle
   while keeping the other inputs fixed. Compare the new curves with the
   saved case.
3. Download the CSV and group rows by `caseLabel`. For each case, check that
   `Ahat * phat` stays close to one within rounding error. This checks the
   implemented pressure relation against the exported values.

The [TypeScript model](src/model/jetModel.ts) computes the geometry in
`getGeometryState` and the flow variables in `getJetState`.
The [model tests](src/model/jetModel.test.ts) cover the nozzle-exit state,
the equal-density limit, and other consistency checks.

## Scientific Model

The model uses a top-hat control volume and a prescribed area-growth history. The user selects a rectangular or elliptical nozzle exit, density ratio, initial dimensions, directional spreading half-angles, and normalized downstream range.

### Density ratio and equivalent diameter

```text
rho* = rho_g / rho_l
De = sqrt(4 A0 / pi),   zeta = z / De
```

### Rectangular exit

```text
B(z) = B0 + 2 z tan(phi)
H(z) = H0 + 2 z tan(theta)
Ahat = Bhat Hhat
dAhat/dzeta = beta Hhat + eta Bhat
```

### Elliptical exit with full axes

```text
a(z) = a0 + 2 z tan(theta)
b(z) = b0 + 2 z tan(phi)
Ahat = ahat bhat
dAhat/dzeta = alpha bhat + gamma ahat
```

### State equations

```text
Delta = sqrt((rho* - 1)^2 + 4 rho* Ahat)
vhat = (rho* - 1 + Delta) / (2 rho* Ahat)
rho_tilde = rho* + (1 - rho*)^2 / (2 Ahat)
rhohat = rho_tilde + sqrt(rho_tilde^2 - (rho*)^2)
rhohat = rho* + (1 - rho*) / (Ahat vhat)
phat = 1 / Ahat
mhat_g = rho* (Ahat vhat - 1)
K_A = sqrt(rho*) / Delta * dAhat/dzeta
```

### Entrainment coefficient

The two spans grow linearly, giving
`Ahat = (1 + lambda_1 zeta)(1 + lambda_2 zeta)`. The plots use the following
near-field and far-field references.

```text
K_A(0) = sqrt(rho*) (lambda_1 + lambda_2) / (1 + rho*)
K_A(∞) = sqrt(lambda_1 lambda_2)
```

The far-field expression applies when both directional growth rates are positive.
If one or both rates are zero, the app reports `K_A(∞) = 0` for the
current model. The far-field value is an asymptotic reference and may not be
reached within the plotted downstream range.

For `rho* < 1e-8`, the implementation uses the limiting behavior `vhat ~= 1`, `rhohat ~= 1/Ahat`, and `phat ~= 1/Ahat` to avoid subtractive numerical loss.

## What The App Computes

- Normalized area growth, `Ahat(zeta)`.
- Bulk velocity, `vhat(zeta)`.
- Composite density, `rhohat(zeta)`.
- Dynamic pressure, `phat(zeta)`.
- Normalized gas entrainment rate, `mhat_g(zeta)`.
- Generalized entrainment coefficient, `K_A(zeta)`.
- Rectangular or elliptical expanding control-volume geometry in 3D.
- Axis-switching location when the two cross-stream dimensions become equal within the sampled range.

## Engineering Mode

The app includes a dimensional engineering input mode alongside the original
normalized model controls. In dimensional mode, physical nozzle dimensions are
entered in millimeters, liquid/gas properties are selected from representative
presets, and the app converts the physical nozzle to equivalent-diameter
normalized geometry before evaluating the same reduced-order model.

The engineering summary reports equivalent diameter, initial area, density
ratio, injection velocity or pressure-drop scaling, initial liquid mass flow
rate, initial liquid momentum flux, dynamic-pressure scale, liquid Reynolds
number, liquid and gas Weber numbers, Ohnesorge number, and an approximate gas
Mach number. Surface-tension values are representative liquid-gas interfacial
tensions. Material properties are representative exploratory values and must be
verified before engineering use. Dimensional mode still uses prescribed
spreading half-angles. It does not infer spray spreading or validate design
performance.

The regime/applicability checker adds heuristic screening based on `Re_l`,
`We_l`, `We_g`, `Oh_l`, approximate gas Mach number, density ratio, aspect
ratio, and prescribed spreading angles. It is intended to warn when the
reduced-order closure is likely outside its assumptions. It is not a validated
breakup-regime map and is not engineering certification.

Initial liquid mass flow rate and initial liquid momentum flux refer to the
nozzle-exit liquid stream. They should not be confused with downstream entrained
gas mass rate.

## Data Overlays And CSV Import

A saved model case freezes a curve computed by the app. An overlay adds a
comparison curve from a built-in example or a local CSV. The built-in curves
and [downloadable calibration examples](public/examples/calibration-overlays/)
are synthetic. They provide no experimental validation.

The browser parses imported CSV files locally. Imported overlays last only
for the current session and stay out of shareable URLs. Shared URLs can
restore built-in overlays.

See [Comparing model curves with external data](docs/public-data-discovery.md)
for variable selection, normalization, uncertainty and source documentation.

A normalized velocity CSV can look like this.

```csv
zeta,vhat
0,1
5,0.82
10,0.68
```

Choose `zeta = z / De` for the x column and select the variable corresponding
to the y column (`Ahat`, `vhat`, `rhohat`, `phat`, `mhat_g`, or `K_A`).
The importer expects normalized values and does not convert units. An
optional y-error column supplies weights for calibration.

## Calibration / Fitting Of Prescribed Spreading Angles

The calibration panel fits prescribed spreading half-angles to selected built-in
or user-imported overlay data. It supports symmetric-angle fitting
`theta=phi`, two-angle fitting, `theta`-only fitting, and `phi`-only fitting.
Supported targets are normalized `Ahat`, `vhat`, `rhohat`, `phat`, `mhat_g`,
and `K_A`.

The browser runs a bounded least-squares search. It finds a starting point
on a coarse grid and then refines the active angles one coordinate at a time.
The fit target defaults to the overlay variable. The app warns if you choose
a different variable.

Only the prescribed spreading angles are fitted. Even a close fit cannot
establish that the model represents breakup, losses, droplet sizes, or
vortex dynamics.

### Fit a curve

1. Import a CSV overlay with columns such as `zeta,vhat`.
2. Select the overlay in the calibration panel.
3. Fit `theta` and/or `phi` within bounded angle ranges.
4. Preview the result, then apply the fitted parameters or save the fitted
   curve for comparison.

## Quasi-Steady Tip Penetration Estimate

The tip-penetration panel estimates the motion of a conceptual front using
the steady bulk velocity field.

```text
d zeta / d tau = vhat(zeta),    tau = v0 t / De.
```

The app integrates the reciprocal velocity to obtain travel time.

```text
tau(zeta) = integral_0^zeta dxi / vhat(xi)
```

It inverts this sampled relation to plot `zeta_tip(tau)`. In dimensional mode,
the same result is converted to `Z` in millimeters and `t` in milliseconds using
the engineering scales `De` and `v0`.

This module is a quasi-steady penetration estimate for a conceptual tip/front.
It is not a full transient spray simulation and does not model startup, vortex
formation, breakup, compressibility waves, droplet drag, wall impingement, or
full spray-tip physics.

## CFD / Configuration Export

The CFD/configuration export panel downloads solver-agnostic setup summaries for
downstream CFD preparation, scripting, reports, or surrogate-model workflows.
Available formats include JSON, YAML-like text, Markdown, and
OpenFOAM-oriented notes.

Exports can include the current reduced-order model parameters, normalized
geometry, dimensional operating point and material presets when dimensional mode
is active, nondimensional groups, sampled normalized and dimensional states,
regime/applicability assessment, quasi-steady tip-penetration results, saved
model comparison cases, and data overlays when explicitly selected.
The "Export every Nth sampled state" option controls how many sampled model
points are written, for example every fifth point plus the final point.

These exports are setup aids only. They do not generate a solver-ready CFD case,
mesh, solver dictionaries, Fluent journal, validated boundary conditions,
multiphase model, turbulence model, or numerical schemes. Users must choose and
verify all solver settings independently.

## Report Generator

The report generator creates a compact browser-side technical note from the
current app state. The report can be previewed in the app, printed or saved as
PDF through the browser print dialog, downloaded as Markdown, or downloaded as a
self-contained HTML file.

Optional sections include dimensional engineering summary, heuristic
regime/applicability screening, sampled reduced-order state tables, saved model
cases, data overlays, quasi-steady tip penetration, CFD/configuration export
summary, citations, and the research-use disclaimer. User-imported overlays and
large sampled tables are excluded by default and should be included only when the
report is intended to contain that local/private data.
The "Export every Nth sampled state" option has the same meaning in reports.

No report data are uploaded. The report is a reproducibility and discussion aid,
not a validated design certificate or solver-ready CFD report.

## Visualization And Sharing

- Inspect a downstream cross-section in 3D, highlight where the prescribed
  spans cross, switch camera views, or save the current view as a PNG.
- Animate a traveling fluid element to see how the liquid markers redistribute
  as the cross-section grows.
- Compare the `K_A` curve with its near-field value and far-field asymptote.
  The equation panel and glossary explain the symbols used in the plots.
- Share a URL to restore model parameters, plot options, built-in overlays,
  saved cases, and cross-section controls.
- Export sampled states as CSV. The `caseLabel` column distinguishes the
  current curve from visible saved cases. Dimensional mode adds SI columns
  for the current curve.
- Copy references as plain text, BibTeX, a LaTeX snippet, or Word/APA-style text.

## What It Does Not Compute

The model takes spreading half-angles as inputs. It can locate the crossing
of the prescribed spans, but it does not predict the fluid dynamics of axis
switching. It omits vortex dynamics, breakup, losses, turbulence structure
and droplet-size distributions. The animated droplets are conserved liquid
markers used to illustrate locally homogeneous flow.

## License And Research Use

The source code is released under the [MIT License](LICENSE) without warranty.
The scientific model and documentation remain credited to Fermín Franco-Medrano
and collaborators as cited. This app is not validated engineering design software.

## Running Locally

Use Node.js 24 to match the GitHub Pages build. From the repository root, run

```bash
npm ci
npm run dev -- --host 127.0.0.1
```

Open <http://127.0.0.1:5173/ideal-momentum-jet-explorer/> or the corresponding
project path on the port Vite prints.

## Tests And Build

```bash
npm test
npm run lint
npm run build
npm run analyze:assets
```

With the development server running, run `npm run smoke:visual` in a second
terminal. The check uses system Chrome through Playwright and writes desktop
and mobile screenshots to `smoke-results/`. Set `CHROME_PATH` to select a
different browser executable or `SMOKE_URL` to test a different local URL.

## Deployment

See [Deployment](DEPLOYMENT.md) for production preview and GitHub Pages
instructions. The app uses the project base path `/ideal-momentum-jet-explorer/`.

## Citation / Model Lineage

- Franco, Fukumoto, Velte & Hodžić (2017). [Mass entrainment rate of an ideal momentum turbulent round jet](https://doi.org/10.7566/JPSJ.86.034401).
- Franco-Medrano, Cabrera-Ward & Fukumoto (2026). Extension of an ideal atomizing jet model to noncircular nozzle geometries and recovery of the circular nozzle limit. JSFM branch meeting, Kumamoto University, Japan.
