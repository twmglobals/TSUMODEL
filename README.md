# TSUMODEL

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24744518.svg)](https://doi.org/10.5281/zenodo.24744518)

**Data-aware tsunami modelling in your web browser: from the earthquake source across the open ocean.**

![TSUMODEL results for the 2011 Tōhoku-oki tsunami: maximum wave height, travel-time contours and DART gauge records](https://geomantle.com/img/tsu-results.webp)

TSUMODEL checks your data first, shows which results it can support and how far to trust them, and then sets up the model. It needs no coding and runs offline.

## Download
| Edition | What it includes | Where |
|---|---|---|
| **TSUMODEL (Free)** v1.0.0 | Capability Report, earthquake sources, open-ocean propagation, travel times, offshore wave heights, gauge records, exports and built-in checks | [Zenodo](https://doi.org/10.5281/zenodo.24744518) · [geomantle.com](https://geomantle.com/tsumodel) |
| **TSUMODEL Pro** | Everything in Free, plus coastal flooding: inundation, run-up and flow speed on land | In development |

TSUMODEL is a single HTML file: save it, open it in Chrome, Edge or Firefox on a desktop or laptop, and start. No installation, no account and no internet connection are needed, and your data never leaves your computer. A graphics card with WebGPU makes large grids faster; without one the model runs on the processor and gives the same results.

## What it does
- **Capability Report:** every output with its confidence (High, Moderate, Indicative or Not possible), the reason, and what would improve it, before you run anything
- **Data:** bathymetry as GeoTIFF (uncompressed, LZW or Deflate), NetCDF-3, ESRI ASCII or XYZ; a built-in global relief grid (ETOPO 2022, 10 arc-min) and an event library (2011 Tōhoku-oki, 2010 Maule, 2004 Sumatra–Andaman) with tested gauge points
- **Earthquake sources:** a magnitude and location (fault size from Strasser et al. 2010 or Wells and Coppersmith 1994), a fault table, or a USGS finite-fault model; seafloor deformation after Okada (1985), with the Kajiura (1963) filter, horizontal motion on slopes (Tanioka and Satake 1996) and time-dependent rupture (Ji et al. 2002)
- **Propagation:** linear shallow-water equations in spherical coordinates with the Coriolis force and open boundaries
- **Results:** maximum wave height, arrival time and travel-time maps; time series at your gauges with a far-field speed correction (Tsai et al. 2013); an indicative coastal wave height by Green's law
- **Exports:** GeoTIFF, NetCDF, ASCII grid, KMZ, PNG, video, CSV, GeoJSON and SVG, a project file and a methods paragraph written from your settings

![TSUMODEL Capability Report](https://geomantle.com/img/tsu-capability.webp)

## How to use
1. Download TSUMODEL from Zenodo or geomantle.com, save TSUMODEL_Free_v1.0.0.html anywhere and open it in Chrome, Edge or Firefox.
2. For a first run, open step 2 (Source and gauges) and choose 2011 Tohoku-oki from the Event library.
3. Follow the five steps: Data, Source and gauges, Capability Report, Run, Results.

The User Guide (PDF, in the download) explains each step, the settings and how to read the results.

## Validation
- Seafloor deformation reproduces the check values of Okada (1985, Table 2)
- Propagation is compared with the exact solution of the Carrier and Yeh (2005) finite-strip source
- 2011 Tōhoku-oki tsunami (USGS finite-fault model, ETOPO 2022 at 4 arc-min) against four NOAA DART records: peak heights +10%, −5%, +10% and −41%; arrival times within 2 minutes
- Blind test on the 2010 Maule and 2015 Illapel tsunamis: peak heights within −19% to +9% at the nine one-minute DART records; arrival times within −1 to +4 minutes at all ten
- Nothing was adjusted to fit tsunami records. The Okada, Carrier and Yeh, and Tōhoku checks run inside the software, and details are in TSUMODEL_v1.0.0_validation.md in the download

## Limits
The Free edition models the open ocean. It does not compute flooding on land, run-up or flow speed. TSUMODEL is for research and teaching; it is not a warning system, and its results must not be used on their own for decisions that affect safety.

## TSUMODEL Pro (in development)
Pro will add nonlinear modelling with a moving shoreline (inundation extent, flow depth, run-up and flow speed on land), nested fine grids, wave dispersion and coastal-tract roughness. Pro features are left out of the free file itself. To hear when it is released, register for the Free download at [geomantle.com/tsumodel](https://geomantle.com/tsumodel).

Questions or issues: open an [issue](../../issues) or write to support@geomantle.com

## How to cite
GitHub's **Cite this repository** button (right-hand panel) gives the same citation in APA and BibTeX.

In text: Khan, A. (2026)

Reference: Khan, A. (2026). TSUMODEL: data-aware tsunami modelling software (Free edition, v1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24744518

Please also cite the methods you used; the methods paragraph on the Results step names them.

Results support, and do not replace, the judgment of a qualified specialist.

## Licence
TSUMODEL is distributed under the Creative Commons Attribution-NoDerivatives 4.0 International licence (CC BY-ND 4.0); see [LICENSE.md](LICENSE.md). The built-in relief grid is from ETOPO 2022 (NOAA National Centers for Environmental Information).

Dr. Afzal Khan (ORCID [0000-0001-8844-122X](https://orcid.org/0000-0001-8844-122X)) · Developed by an IIT alumnus and GATE UPSC qualifier
