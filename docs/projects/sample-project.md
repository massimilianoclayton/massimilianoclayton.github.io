<!--
CHECKLIST FOR THIS PAGE (copy this file for each new project):
- [ ] Replace [YOUR PROJECT TITLE] with your project title
- [ ] Replace the hero image with your own (add to docs/assets/images/)
- [ ] Update the Overview section
- [ ] Update the Methods & Tools section
- [ ] Update the Key Findings section
- [ ] Update the Links section
- [ ] Add a card for this project on docs/projects/index.md
- [ ] Add a nav entry in mkdocs.yml
-->

# Closing Data Gaps in Regional Glacier Trends of the Wind River Range, Wyoming, USA

![Project overview image](../assets/images/project1-cover.png)

## Overview

Mapped and classified glacier outlines in Wyoming's Wind River Range using 2006 high-resolution satellite imagery in Google Earth to fill critical temporal gaps in glacier inventories. Applied a statistical classification approach (Welch's t-test with DEM differencing) to distinguish true glaciers from seasonal snowpack, revealing a 47% reduction in glacier area and 49% reduction in volume from 1963–1974 to 2015.

**Study Area:** Wind River Range, Wyoming, USA  
**Duration:** 2024 – 2026  
**Role:** Lead Author & Analyst (collaboration with faculty advisor)  
**Status:** In progress (manuscript in preparation)

---

## Methods & Tools

**Data Sources**

- 2006 high-resolution satellite imagery (Google Earth historical imagery, September 2006)
- Randolph Glacier Inventory (RGI) 7.0 — 1963–1974 outlines (USGS 1:24,000 topographic maps)
- GLIMS Glacier Database — 2015 outlines (Landsat imagery)
- Sentinel-2A — 2020 outlines (Abubakari & Ambinakudige, 2024)
- Four 1-arc-second DEMs: SRTM (2000), ALOS World3D (2006–2011), Copernicus Global DEM (2011–2015), USGS 3DEP (2019)
- DEM sources: OpenTopography and USGS TNM Downloader

**Processing Steps**

1. Digitized 423 glacier/snowpack outlines (>0.01 km²) in Google Earth using September 2006 imagery, guided by RGI 7.0 outlines loaded as KML overlays
2. Performed DEM differencing on four DEM pairs (SRTM-Cop, SRTM-USGS, AW3D-Cop, AW3D-USGS) to calculate elevation changes across the study area
3. Generated 100 m buffer zones around each mapped outline (excluding other outlines) to represent non-glacierized terrain
4. Applied one-tailed Welch's t-test to determine if mean elevation change within each outline significantly exceeded surrounding terrain (p < 0.05), classifying outlines as glaciers or snowpack
5. Calculated glacier area from classified polygons and estimated volume using area-volume scaling (V = 0.021346 × A^1.145)
6. Cross-validated 2015 and 2020 inventories against 2006 classified glaciers to correct methodological inconsistencies

**Tools Used**

| Tool | Purpose |
|------|---------|
| Google Earth | Manual digitization of 2006 glacier outlines using high-resolution historical imagery |
| ArcGIS Pro 3.5 | Geospatial analysis, DEM processing, zonal statistics, area calculations, map production |
| Python | Statistical analysis (Welch's t-test calculations) and data processing |
| OpenTopography / USGS TNM Downloader | Acquisition of DEM datasets |

---

## Key Findings

- **47% glacier area loss** documented from 1963–1974 to 2015 (48.35 km² → 25.71 km²), with volume decreasing 49% (0.998 km³ → 0.505 km³)
- **Threefold acceleration** in area loss rate: 0.357 km²/yr (1966–2006) to 0.928 km²/yr (2006–2015), indicating intensified regional glacier retreat
- **58% classification rate**: only 247 of 423 mapped features in 2006 were classified as true glaciers, highlighting that previous inventories significantly overcounted glaciers by including seasonal snowpack
- **11% decrease in mapped features** from 1963–1974 to 2006 (476 → 423 outlines) before classification, with a 21% reduction in classified glaciers (314 → 247)
- **95% of disappeared glaciers** from 1963–1974 to 2020 were small features (<0.1 km²), while 11 large glaciers (>1.0 km²) accounted for 52% of total area

---