# BlueCore Gravity Lab v0.16.0

An interactive scientific laboratory for exploring gravity, planetary collapse, distributed gravitational fields and ocean equilibrium. The application is a single self-contained HTML file and runs directly in a browser.

## Experiments and controls
- Globe, hypothetical disc, side-by-side, mutual-gravity, planetary-collapse, distributed-field and water-redistribution modes.
- Presentation and advanced laboratory views, a 17-stage guided demonstration and independent model cameras.
- Gravity vectors, adjustable strength, pause/resume, rotation and zoom.
- Local Sun and Moon with adjustable altitude, mass and speed, orbital trails and optional boundary collisions.
- Uniform-cylinder quadrature and analytical sphere comparison, plumb-line experiments, profiles, heatmap and ocean-equilibrium visualization.
- Mechanical energy, momentum, material radii and shape diagnostics, data exports and shareable experiment settings.

## Numerical methods and performance
- Planetary collapse uses kick-drift-kick integration with bounded substeps.
- Pairwise softened Newtonian gravity and dissipative contacts; no prescribed spherical target.
- Four performance presets: 125, 250, 500 or 750 planetary parcels.
- Background field calculations cancel obsolete requests during rapid parameter changes.
- Numeric input sanitization and synchronized orbital-control readouts.

## Scientific scope
Distributed field calculations use SI units. Other experiments use labelled illustrative units. Ocean animation interpolates a fixed-field equipotential solution rather than solving transient fluid dynamics. Initial material layers are assigned; later layering does not establish realistic geological differentiation.

See [scientific validation](SCIENTIFIC_VALIDATION.md), [known limitations](KNOWN_LIMITATIONS.md) and [test results](TEST_REPORT.md) for equations, measured errors and compatibility coverage.

## Run offline
Download index.html and open it in a browser. Required scripts, styles, geographic map, logo and favicon are embedded. No backend, installation, API key or external runtime dependency is required.
