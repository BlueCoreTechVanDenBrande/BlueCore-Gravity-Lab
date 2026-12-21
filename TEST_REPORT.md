# Executed verification — v0.16.0

## Scope
The finished application passed 45 core browser/numerical checks and 12 extended checks in Chrome 134 on Windows. The publication build adds only an optional trailer hyperlink to the existing branding line. Inline application scripts are identical to the tested build. No experiment solver, controls or rendering was redesigned for publication.

## Functional regression coverage
- Initial loading and embedded map decoding.
- Globe, hypothetical disc, side-by-side, mutual-gravity, water and planetary-collapse modes with finite particle states.
- Pause and resume; Gravity OFF reset retaining orientation and zoom.
- Real pointer drag and wheel input verify independent comparison cameras.
- Every range control exercised at both endpoints; every checkbox toggled twice with exception monitoring. These are smoke checks, not every possible control combination.
- Invalid numeric mass values sanitized; malformed shared URL values clamped.
-125/250/500/750 planetary parcel presets.
- Local-file worker completion after rapid slider changes and cancellation of obsolete calculations.
- Water column volume conservation at tested minimum/maximum volumes.
- Scientific-validation control, CSV and JSON exports, sharing URL creation and guided presentation start/stop.
- All 17 guided stages execute; programmatically selected orbital speed labels remain synchronized.
- Actual fullscreen activation from a browser mouse event.
- Responsive overflow checks at 390×844, 1280×720 and 1920×1080.

## Numerical checks and tolerances
| Check | Tolerance / observed result |
|---|---|
| On-axis cylinder field, three thicknesses at h/R=0.3 | Relative tolerance 1%; errors 0.393703%, 0.182975%, 0.113752%. |
| Axis quadrature refinement | Errors decrease 1.199151% →0.321427% →0.182975%. |
| Mirror field symmetry | Residual below 5.1e−15m/s². |
| Potential-gradient consistency | Relative disagreement below 1e−5 at the tested point. |
| Far-field point-mass comparison at 20R | Relative disagreement below 1%. |
| Separated binary over a full orbit | Maximum relative energy error 1.3173e−12; tolerance 0.001. |
| Isolated binary momentum | Net linear momentum 0; relative angular drift 5.725e−15; tolerance 1e−10. |
| Dissipative contact pair | Mechanical energy decreases 0.109 →0.040893; net momentum tolerance 1e−10 passes. |
| Deterministic 125-parcel collapse over five illustrative time units | Finite states and net momentum 4.843e−14; tolerance 1e−9. |
| Water mean-depth conservation at 1 km and 100 km | Error below 1e−6km. |

Local-body tests exercise imposed circle radius/speed, gravitational impacts, outbound flags and optional dome impacts. These flags do not prove permanent escape. See [SCIENTIFIC_VALIDATION.md](SCIENTIFIC_VALIDATION.md) for precise model interpretation.

## Standalone and export verification
Static HTTP hosting loads the embedded atlas and initial model. With network access disabled after loading, the distributed-field Blob worker still completes. Direct local-file execution was also tested. Actual exported CSV has 102 lines without NaN values; JSON parses and reports finite mass and version 0.16.

## Browser limits
Only the available Windows/Chrome environment was executed. Firefox, Safari, physical mobile devices, weaker hardware and long-duration soak testing have not been independently certified. No universal frame-rate guarantee is made.

## Media integrity
The approved cinematic trailer is 70.000 seconds, 1920×1080, 30 distinct rendered frames/s, with an original stereo score. The complete video stream decoded successfully. Chrome loaded the film and decoded its entire 70-second stereo audio track. The recorded SHA256 is supplied separately. No HTML runtime asset depends on this video.

## Publication verification
The deployed GitHub Pages application was tested directly in Chrome 134. All 45 core checks passed against the public homepage. The published HTML matched the reviewed release bytes. Embedded map, logo and favicon decoded; no required external network requests were observed. No runtime exceptions or console errors were detected.

With network access disabled after loading, field workers and planetary simulation continued successfully. A fresh copy of the downloaded published HTML also loaded and completed a distributed field calculation with network access disabled from the start.

All 22 distinct public application, repository, release, documentation, screenshot and scientific-reference URLs were checked successfully. The approved original trailer is preserved locally; its SHA256 is:839fdc8d8ce7efe0366bd2a97fb9be15f3442a43a0557066d75bee0a03082ca1. The repository file tree contained only the reviewed 14-file public allowlist. No backups, private checkpoints, test recordings or development dependencies were included.

These results cover the tested application bytes and hosting configuration. Browser/hardware limitations described above remain; no additional cross-browser certification is claimed.

The trailer video is intentionally excluded from GitHub per the owner’s updated publication instruction. The optional link opens the external YouTube upload. Any earlier release-asset checks describe the superseded initial publication, not a current GitHub video asset.
