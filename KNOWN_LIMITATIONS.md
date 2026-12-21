# Known limitations

BlueCore Gravity Lab is an educational laboratory. It does not claim to model every hypothetical flat world or reproduce calibrated planetary formation.

- **Different models:** rigid globe/disc/water experiments use labelled central-force analogies. The distributed field laboratory integrates a specified uniform-density cylinder and compares it with an analytical sphere.
- **Units:** distributed field calculations use SI units. Particle-collapse and local Sun/Moon experiments use illustrative dimensionless units.
- **Resolution:** quadrature becomes less accurate near the disc surface. The observatory near-surface probe is 12.742 km above the face. Performance settings change numerical sampling and parcel contact radius; material sampling can slightly change total initial mass.
- **Oceans:** fixed-field equipotential approximation, neglecting water self-gravity, rotation, terrain and time-dependent hydrodynamics. The redistribution animation interpolates calculated states.
- **Collapse:** softened Newtonian gravity and dissipative granular contacts. No realistic equation of state, pressure/temperature evolution, SPH, fracture or core-formation model. Initial material assignment is already layered; later layering does not prove spontaneous differentiation.
- **Conservation:** damping and fixed collision boundaries exchange or dissipate mechanical energy and momentum. Isolated conservative-orbit error measurements do not bound every large contacting system.
- **Orbits:** imposed circles when gravity is OFF are illustrative. Outbound flags and isolated-potential escape estimates do not establish permanent escape in an interacting system.
- **Shape:** axis RMS ratio depends on coordinate orientation and is not a rotation-invariant sphericity measurement.
- **Browser coverage:** Chrome on Windows was tested. Firefox, Safari, physical mobile devices and weak hardware have not been independently certified. Expensive field profiles require browser Web Workers. Clipboard/fullscreen behavior depends on browser permissions.
- **Offline:** download index.html and open it directly. The optional trailer and external reference pages need a connection unless downloaded separately. Simply revisiting a hosted page offline is not guaranteed; no service worker cache is required.

See [scientific validation](SCIENTIFIC_VALIDATION.md) for equations, tested tolerances and measured results. Failed or unexecuted tests are not counted as passes.
