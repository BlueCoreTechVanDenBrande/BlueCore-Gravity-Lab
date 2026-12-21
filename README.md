<p align="center"><img src="BlueCore_Gravity_Lab_Logo.svg" width="100" alt="BlueCore orbital core logo"></p>

# BlueCore Gravity Lab

**Change the assumptions. Measure the consequences.**

An interactive scientific laboratory for exploring gravity, planetary collapse, distributed gravitational fields and ocean equilibrium. Built by **BlueCore Tech** as one self-contained HTML file.

### [Run the laboratory](https://bluecoretechvandenbrande.github.io/BlueCore-Gravity-Lab/) · [Watch the approved cinematic trailer](https://www.youtube.com/watch?v=HRUlByp5msk)

The website opens directly into the working application. No landing page, account, installation, API key or backend.

[![Hypothetical flat world in BlueCore Gravity Lab](screenshot-disc.png)](https://bluecoretechvandenbrande.github.io/BlueCore-Gravity-Lab/)

## Explore the experiments

| Experiment | What you can investigate |
|---|---|
| **Spherical Earth / hypothetical disc** | Central attraction on rigid surfaces, gravity vectors, independent camera rotation and zoom, and side-by-side comparison. |
| **Local Sun and Moon** | Adjustable altitude, mass and speed; imposed paths with gravity off, free motion after release, trails, impacts and an optional solid firmament. |
| **Mutual gravity and planetary collapse** | Softened pairwise attraction, contact damping, initial rotation, material parcels, mechanical energy, momentum and shape diagnostics. No spherical target is prescribed. |
| **Distributed gravity laboratory** | Uniform-mass cylinder quadrature compared with an analytical sphere, plumb-line tilt, inward/normal acceleration, human-observer experiments and a moving test parcel. |
| **Ocean equilibrium** | Fixed-field equipotential surfaces, radial water-depth changes, a gravity heatmap and profile plots. Redistribution animation is explicitly distinguished from transient fluid dynamics. |

![Side-by-side experiment](screenshot-comparison.png)

## Start exploring

1. Choose an experiment from the model selector.
2. Turn **Gravity ON** to release it. **Gravity OFF** resets that experiment while retaining the camera.
3. Drag a model to rotate it; scroll to zoom. Side-by-side cameras work independently.
4. Use **Pause**, gravity strength and the detailed controls to explore the assumptions.
5. Choose **Presentation mode** for fewer primary controls, or start the **17-stage guided presentation**.
6. Open the **Gravity Field Laboratory** for SI measurements, ocean-equilibrium views and numerical checks.
7. Export measurements as CSV/JSON or copy a link containing experiment settings.

Four performance presets provide 125, 250, 500 or 750 planetary parcels and corresponding rendering limits. Sampling changes are disclosed; the force law is not silently replaced.

## A disc before gravity. Then the result.

![A calculated compact particle body](screenshot-collapse.png)

The collapse experiment uses mutual softened Newtonian gravity and dissipative contacts. Material masses use approximate density ratios. **Initial material layers are assigned**; later layering is not evidence that realistic geological differentiation has been simulated. The screenshot is a calculated particle state, not a prescribed spherical animation.

![Distributed gravity observatory](screenshot-observatory.png)

## Scientific integrity

The laboratory separates established laws, numerical approximations, hypothetical assumptions and illustrative visualizations. A uniform disc with the chosen mass, radius and thickness does not represent every imaginable flat-world claim.

- **SI field calculations:** distributed cylinder and analytical sphere.
- **Illustrative units:** central-field, local-body and collapse experiments.
- **Water:** fixed-field equilibrium interpolation, not a full hydrodynamic solver.
- **Validation:** tested samples and tolerances are documented; a passed field check does not validate every mode.

Read the [scientific audit](SCIENTIFIC_VALIDATION.md), [known limitations](KNOWN_LIMITATIONS.md), [executed test report](TEST_REPORT.md) and [release notes](RELEASE_NOTES.md).

### Selected references

- [OpenStax: Newtonian gravity, potential, circular orbit and escape equations](https://openstax.org/books/university-physics-volume-1/pages/13-key-equations)
- [OpenStax: gravitational potential energy](https://openstax.org/books/university-physics-volume-1/pages/13-3-gravitational-potential-energy-and-total-energy)
- [OpenStax: fluid statics, density and pressure](https://openstax.org/books/university-physics-volume-1/pages/14-1-fluids-density-and-pressure)
- [NIST: measuring the strength of gravity](https://www.nist.gov/how-do-you-measure-it/how-do-you-measure-strength-gravity)
- [NIST:2022 CODATA constants](https://physics.nist.gov/cuu/pdf/all.pdf)

## Offline and self-hosted use

Download **index.html** and open it in a browser. It contains its own JavaScript, CSS, map, logo and required assets. No build step or external runtime dependency is needed. The optional trailer and reference websites are independent of the experiments.

To self-host, serve index.html as the homepage of any static host. This repository publishes its main branch root through GitHub Pages; `.nojekyll` keeps it a plain static site.

## Approved cinematic trailer

The 70-second film has original music, animated titles, full-frame actual simulation footage and captions. It is separate from the laboratory and is not downloaded when the app loads. The approved original is preserved locally; its checksum is recorded in [TRAILER_SHA256.txt](TRAILER_SHA256.txt). No trailer video is hosted in this repository or on GitHub Releases. The optional link opens YouTube.

The approved trailer has no spoken narration. Its visuals, timing, captions, transitions, soundtrack and branding are unchanged.

## Credits and licensing

Embedded geography: **Natural Earth**, public domain. BlueCore orbital branding and cinematic score are original project artwork. See [asset credits and rights](ASSET_CREDITS.md). No additional open-source or media license is implied by public availability.

**Don’t take our word for it. Run the experiments yourself.**
