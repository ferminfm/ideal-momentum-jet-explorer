# Changelog

## Unreleased

### Added

- Dimensional inputs for nozzle geometry, fluid properties, injection velocity
  and pressure drop, with SI conversions and nondimensional groups.
- Heuristic screening for conditions outside the reduced-order model's assumptions.
- Local CSV import, synthetic calibration examples, and exploratory fitting of
  prescribed spreading half-angles.
- Quasi-steady tip-penetration estimates from the steady bulk velocity field.
- CFD setup notes in JSON, YAML-like text, Markdown, and OpenFOAM-oriented
  formats. These exports require independent solver configuration.
- Browser-side report preview, Markdown and HTML downloads, and printing to PDF.
- Quick-start examples, a visible app version, and a build asset report.

### Changed

- Load plots, the 3D viewer, and other large panels on demand.
- Consolidated preset selection in the quick-start examples.
- Clarified the sampling interval for exports and reports.

### Fixed

- Prevented roundoff from appearing as spikes on nearly constant curves,
  including the equal-density symmetric `K_A` case.
- Kept checkbox labels from overlapping in narrow export and report panels.
- Matched the default fit target to the selected overlay and added a warning
  when the user selects a different variable.
