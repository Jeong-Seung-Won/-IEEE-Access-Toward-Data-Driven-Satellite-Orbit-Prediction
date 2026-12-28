# Toward Data-Driven Satellite Orbit Prediction: A Dataset and Method Survey for Multi-Regime Satellites

Data repository for our survey in IEEE Access:

> Kangjun Lee, SeungWon Jeong, JongU Park, Youjin Shin, and Simon S. Woo.
> **Toward Data-Driven Satellite Orbit Prediction: A Dataset and Method Survey for Multi-Regime Satellites.** IEEE Access, vol. 14, 2026.
> [doi:10.1109/ACCESS.2026.3709376](https://doi.org/10.1109/ACCESS.2026.3709376)

The survey organizes data-driven orbit prediction studies by the datasets they use. It compares how orbital regimes (LEO, MEO and GEO) and data formats, from Two-Line Elements to precise ephemerides, affect prediction models, and groups the models into hybrid and non-hybrid approaches.

This repository provides the TLE histories. Observation data and precise ephemerides are large and have their own terms, so this page links to their sources.

| Data | Where |
|---|---|
| TLE | [`TLE/`](TLE), 250 files |
| Observation data (SLR, GPS) | [Links below](#observation-data-slr-full-rate-crd) |
| Precise ephemerides | [Links below](#precise-ephemeris-data) |

---

## TLE Data

**Source:** [Space-Track.org](https://www.space-track.org)  
**Period:** 2004-01-01 to 2026-04-30  
**Format:** Two-Line Element (TLE), two lines per epoch, ordered by epoch  

Each `.tle` file holds the history of one object within this period.

```
TLE/
├── *.tle                # 46 satellites, listed below
├── GLONASS/             # 40 satellites, e.g. GLONASS-041.tle
├── Intelsat/            # 121 satellites, named by catalog number
└── Westford-Needles/    # 43 objects, named by catalog number
```

| Group | Files in `TLE/` |
|---|---|
| Earth observation and science | TERRA, Envisat, ERS-2, Cryosat-2, Haiyang-2A, Jason-3, Sentinel-3A, Sentinel-3B, Sentinel-6A, TerraSAR-X, TanDEM-X, PAZ, NOAA-15, NOAA-16, Swarm-A, Swarm-B, Swarm-C, GRACE-C, GRACE-D, GRACE-FO-C, GRACE-FO-D, QuakeSat, Technosat |
| Laser ranging targets | LAGEOS-1, LAGEOS-2, Etalon-1, Etalon-2, Lares, Larets, Stella, Starlette, Ajisai, Beacon-C, Blits |
| Navigation | BeiDou-2, Galileo-101, Galileo-203, Galileo-206 |
| Communication | Iridium-7, Iridium-118, Starlink-1008, Starlink-1270, Starlink-30506 |
| Other | COSMOS 2098, Elsa-D, Pegasus DEB |

To read a file in Python with the [`sgp4`](https://pypi.org/project/sgp4/) package:

```python
from sgp4.api import Satrec

with open("TLE/TERRA.tle") as f:
    lines = [line.rstrip() for line in f if line.strip()]

satellites = [Satrec.twoline2rv(a, b) for a, b in zip(lines[::2], lines[1::2])]
error, position_km, velocity_km_s = satellites[0].sgp4(satellites[0].jdsatepoch, satellites[0].jdsatepochF)
```

---

## Observation Data (SLR Full-Rate CRD)

Observation data consists of Satellite Laser Ranging (SLR) full-rate Consolidated Ranging Data (CRD) files. Download from the following sources:

**SLR CRD (CDDIS):**  
https://cddis.nasa.gov/archive/slr/data/fr_crd/

**GPS Observation:**  
https://www.earthdata.nasa.gov/data/space-geodesy-techniques/gnss/data-products-holdings

---

## Precise Ephemeris Data

Precise orbit ephemeris products must be downloaded from the following sources:

| Satellite | Source | Link |
|-----------|--------|------|
| Sentinel-3A/B, Sentinel-6A | Copernicus Data Space (CDSE) | https://documentation.dataspace.copernicus.eu/Data/SentinelMissions/Sentinel3.html#sentinel-3-precise-orbit-determination-pod-products |
| GRACE, GRACE-FO | NASA PO.DAAC | https://podaac.jpl.nasa.gov/cloud-datasets |
| Swarm-A/B/C | ESA Swarm DISC | https://swarm-diss.eo.esa.int/# |
| PAZ | ESA Earth Online | https://earth.esa.int/eogateway/catalog/paz-esa-archive |

---

## License

The [MIT License](LICENSE) covers the original material in this repository. The TLE data come from [Space-Track.org](https://www.space-track.org) and remain subject to its user agreement. Cite Space-Track.org as the source when you use or share them. Observation and precise ephemeris data are subject to the terms of their providers.

## Citation

```bibtex
@article{lee2026orbitsurvey,
  title   = {Toward Data-Driven Satellite Orbit Prediction: A Dataset and Method Survey for Multi-Regime Satellites},
  author  = {Lee, Kangjun and Jeong, SeungWon and Park, JongU and Shin, Youjin and Woo, Simon S.},
  journal = {IEEE Access},
  volume  = {14},
  year    = {2026},
  doi     = {10.1109/ACCESS.2026.3709376}
}
```
