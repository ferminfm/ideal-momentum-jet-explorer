# Comparing model curves with external data

The [bundled CSV examples](../public/examples/calibration-overlays/) contain
synthetic values. Use them to try the import and fitting tools. Assessing the
model against measurements requires independent data.

## Choose a comparable quantity

- The velocity curve represents a bulk value. A centerline measurement or a
  single point in a transverse profile may differ from the bulk velocity.
- A comparison at equal density can test the velocity relation for that case.
  Assessing composite density requires independent density, phase-fraction,
  mixture-fraction, or concentration data.
- For area comparisons, record how the jet boundary was defined and how the
  cross-sectional area was calculated. The model prescribes the growth of
  each transverse dimension.

## Prepare an overlay

1. Record the nozzle geometry, exit dimensions, fluid properties and operating
   conditions. Check that the model inputs describe the same case.
2. Normalize axial position as `zeta = z / De`, where `De = sqrt(4 A0 / pi)`
   and `A0` is the exit area. Use consistent length units.
3. Normalize the comparison variable and its uncertainty using the same
   reference scale. For example, divide velocity and its uncertainty by the
   injection velocity.
4. Import a CSV with a header row such as `zeta,vhat,vhat_err`. Select the
   columns and confirm the variable in the overlay panel. The importer does
   not convert units.

If you select a y-error column, the fit weights each point with positive
error by `1 / error^2`. Points with missing or nonpositive errors have unit
weight. A fit describes agreement with the selected points. Use independent
observations to evaluate the fitted parameters.

## Document the source

For a public dataset, include a citation, source link and redistribution
license or permission. Report variable definitions, units, normalization,
measurement or simulation method, and available uncertainty estimates.
For digitized figures, include the extraction method and its uncertainty.
For CFD curves, record the solver, mesh and physical models.

You can [import a CSV locally](../README.md#data-overlays-and-csv-import)
without publishing the file. Imported overlays stay out of shared URLs.
Check the selected data before sharing an exported report or configuration.
