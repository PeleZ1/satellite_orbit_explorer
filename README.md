# 🛰️ Satellite Orbit Explorer

Propagate real satellites in Python and see where they go: ground tracks, velocity profiles and Google Earth animations, built from public orbital data.

Developed as the project for **Space Career Week 2026 · GNSS Academy**.

![Ground tracks of four satellites over 24 hours](docs/ground_tracks.png)

*24-hour ground tracks: PULSAR-0 (LEO, blue), Galileo 29 (MEO, orange), SES-5 (GEO, green, fixed near 5°E), QZS-2 Michibiki-2 (IGSO, red, figure-eight over Asia-Oceania).*

---

## What it does

1. Loads orbital elements for four satellites from **CelesTrak GP data (OMM JSON)** and validates the mandatory fields.
2. Converts them to Keplerian elements (semi-major axis from mean motion via Kepler's third law, angles in radians).
3. Builds a common 24-hour UTC grid (5 s step) and checks how old each element set is.
4. Solves **Kepler's equation** (Newton-Raphson) and propagates each satellite with an **analytical two-body model**, then rotates into the Earth-fixed frame using GMST (Meeus).
5. Summarises each orbit: period, perigee/apogee altitude, min/max speed (vis-viva).
6. Plots ground tracks and velocity time series.
7. Exports two **KML** files for Google Earth (3D orbits and a time-slider animation) and a text report.

## The satellites

| Satellite | NORAD ID | Orbit class | Period | Inclination | Eccentricity |
| :-- | :-- | :-- | :-- | :-- | :-- |
| PULSAR-0 | 64541 | LEO, Sun-synchronous (~500 km) | 1.58 h | 97.48° | 0.0004 |
| GSAT0225 (Galileo 29) | 59598 | MEO, navigation constellation (~23,200 km) | 14.08 h | 55.22° | 0.0002 |
| SES-5 | 38652 | GEO (~35,786 km), holds ~5°E | 23.93 h | 0.05° | 0.0002 |
| QZS-2 (Michibiki-2) | 42738 | IGSO, inclined geosynchronous | 23.94 h | 39.25° | 0.0745 |

The varied orbit classes are the point: the same code reproduces the westward-drifting passes of a LEO satellite, the wide sweeps of a MEO GNSS satellite, the fixed dot of a GEO satellite, and the figure-eight of an inclined geosynchronous one.

![Orbital speed over 24 hours](docs/velocity_timeseries.png)

*Speed is flat for near-circular orbits and oscillates for the eccentric QZS-2 (faster near perigee, slower near apogee).*

## Validation

The notebook checks its own results with assertions:

- GMST at J2000 equals 280.46° (Meeus formula implemented correctly)
- Kepler-equation residual below 1e-10
- Galileo 29 period falls between 14.0 and 14.2 h
- SES-5 stays within 4°E to 6°E for the full 24 hours (geostationary behaviour)
- Required OMM fields are present in every record

## Getting started

### Option A: Google Colab
1. Open the notebook in Colab (upload it, or use *File → Open notebook → GitHub*).
2. Upload `orbit_workshop_inputs.zip` to the Files panel (see [Input data](#input-data)).
3. *Runtime → Run all*. Outputs are zipped and downloaded automatically.

### Option B: Local
```bash
git clone https://github.com/<your-username>/satellite-orbit-explorer.git
cd satellite-orbit-explorer
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook satellite_orbit_explorer.ipynb
```
Place the input zip (or the three input files) in the folder you launch Jupyter from, then *Kernel → Restart & Run All*. Results are written to `satellite_orbits/output/`.

## Input data

The notebook expects three files in `satellite_orbits/input/` (extracted automatically from `orbit_workshop_inputs.zip`):

| File | Content |
| :-- | :-- |
| `orbital_elements.json` | GP data in OMM JSON for the four satellites, from [CelesTrak](https://celestrak.org) |
| `data_manifest.json` | Metadata with `retrieved_utc` and `reference_start_utc` |
| `world_map.txt` | Coastline as `latitude longitude` pairs, segments separated by blank lines |

> The workshop package is **not included** in this repository. To use your own satellites, fetch GP data from CelesTrak's GP API (e.g. `https://celestrak.org/NORAD/elements/gp.php?CATNR=38652&FORMAT=json`), merge the records into one JSON list, and create the manifest and map files in the formats above.

## Outputs

| File | Description |
| :-- | :-- |
| `ground_tracks.png` | 24-hour ground tracks over a world map |
| `velocity_timeseries.png` | Speed of each satellite over time |
| `orbit_tracks_ecef.kml` | 3D orbit trajectories in the Earth-fixed frame |
| `orbit_animation.kml` | Time-slider animation for Google Earth Pro |
| `orbit_report.txt` | Element table, orbit summary and model caveats |

In Google Earth Pro: *File → Open…* each KML, then use the time slider for the animation.

## Limitations

This is an educational model. Be aware of what it does **not** do:

- **Not SGP4.** CelesTrak GP elements are SGP4 *mean* elements, designed to be used with the SGP4 propagator. Feeding them into a pure two-body model is a deliberate simplification.
- **No perturbations:** no Earth oblateness (J2), atmospheric drag, solar radiation pressure or third-body effects. Errors grow with time from the element epoch; the QZS-2 record is 23 days old at the start of the window and is flagged as stale.
- **Spherical Earth** for latitude and altitude (geocentric, not geodetic).
- **Propagation, not orbit determination.** The orbits are computed from published elements; they are not estimated from measurements.

## Roadmap: toward more accurate orbit modelling

- Compare against **SGP4** (e.g. the `sgp4` Python package) and quantify the difference per satellite and per epoch age.
- Add **J2** secular effects, then a **numerical propagator** with drag, SRP and Sun/Moon perturbations.
- Validate against precise ephemerides (e.g. SP3 products for Galileo).
- Learn and apply **orbit determination**: estimating orbits from measurements (such as GNSS or laser ranging) with least-squares and Kalman-filter methods.

## Credits

- Orbital data: [CelesTrak](https://celestrak.org)
- Project structure and input data: Space Career Week 2026, GNSS Academy
- GMST formula: Meeus, *Astronomical Algorithms*

## License

Add a license of your choice (e.g. MIT) after checking the terms of the course material.
