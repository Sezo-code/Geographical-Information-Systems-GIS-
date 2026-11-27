<div align="center">

# NAKaina GIS
### Geospatial Building Intelligence Platform

**Sierra Leone Building Footprint Capture, Mapping & Spatial Analysis**

*An initiative by Yiinachi Labs — Build · Innovate · Impact*

<p>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+"></a>
  <a href="https://streamlit.io/"><img src="https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit"></a>
  <a href="#project-overview"><img src="https://img.shields.io/badge/Focus-Geospatial%20Analytics-2E8B57" alt="Geospatial Analytics"></a>
  <a href="#project-status"><img src="https://img.shields.io/badge/Status-Active%20Development-orange" alt="Active Development"></a>
</p>

</div>

---

## Project overview

**NAKaina GIS** is an interactive geospatial application for capturing, visualising and analysing building footprints across Sierra Leone. It combines building-footprint datasets, administrative boundaries, satellite basemaps and spatial analysis to help users understand the built environment at selected locations and within user-defined areas.

Users can select a district or draw a polygon/rectangle on the map, inspect building footprints intersecting the selected area, calculate building-area statistics and compare available building data sources.

The project is being developed with a Sierra Leone-first focus, with a longer-term vision of supporting wider geospatial, infrastructure and environmental intelligence applications.

## Application preview

### Building footprint analysis dashboard

The application displays building footprints over satellite imagery and summarises the selected area using building counts and footprint measurements.

![NAKaina GIS analysis dashboard](assets/nakaina-analysis-dashboard.png)

### Detailed building footprint visualisation

Building geometries are displayed as individual outlines, allowing users to inspect their spatial distribution across a selected area.

![NAKaina GIS building footprint detail](assets/nakaina-building-footprints-detail.png)

### Custom area selection

Users can draw a custom geographical boundary and analyse the building footprints that intersect it.

![NAKaina GIS custom area analysis](assets/nakaina-custom-area-analysis.png)

---

## Key capabilities

### 1. Interactive geospatial mapping
- Interactive map with satellite basemap.
- Custom polygon and rectangle selection.
- District-level geographical selection.
- Map navigation, zoom and full-screen controls.
- Display of administrative/district boundaries.

### 2. Building footprint analytics
- Visualisation of individual building footprints.
- Count of buildings intersecting a selected area.
- Total building footprint area in square metres and hectares.
- Average building footprint area.
- Smallest and largest footprint measurements.
- Distinction between buildings fully inside and buildings intersecting the selection boundary.

### 3. Building data source comparison
- DMC building footprint dataset as the primary source shown in the application.
- Google Open Buildings comparison option.
- Adjustable Google Open Buildings confidence threshold.
- Optional OpenStreetMap building comparison.
- Independent source summaries for the same selected area.

### 4. Optional OpenStreetMap overlays
- Roads.
- Waterways.
- Water bodies.
- Search for places using OpenStreetMap data, where configured.

### 5. Analytical outputs
- Summary KPIs for the selected area.
- Source comparison table.
- Building-level attribute table.
- District comparison and chart views.
- Export functionality exposed in the application.

---

## Sample results shown in the application

The screenshots document two example selections. These figures describe only the selected areas visible in the application; they are **not national totals**.

| Metric | Example selection A | Example selection B |
|---|---:|---:|
| Buildings intersecting | 109,267 | 6,676 |
| Total footprint area | 914.19 ha | 58.90 ha |
| Average footprint area | 83.7 m² | 88.2 m² |

The larger selection also displays a distinction between the total area of intersecting building geometries and the portion of footprint area lying inside the selected boundary. This distinction matters when interpreting spatial coverage.

> **Interpretation note:** The map display may be capped for performance, while the application indicates that statistics use the buildings in the full selection. Always refer to the application’s displayed calculation notes and selected-area context when reporting results.

---

## Analytical workflow

1. **Load geospatial datasets** — read building footprints and administrative boundaries.
2. **Choose an area** — select a district or draw a custom polygon/rectangle.
3. **Run spatial intersection** — identify building geometries that intersect the selected boundary.
4. **Calculate footprint metrics** — calculate individual areas and aggregate building counts and area statistics.
5. **Compare sources** — analyse enabled building datasets independently for the same selected area.
6. **Explore results** — inspect the map, summary KPIs, comparison table and building-level attributes.
7. **Export outputs** — use the export options available in the application.

## Technology

The screenshots and project workflow indicate the following technologies and data sources:

| Technology / data | Role |
|---|---|
| Python | Application logic and geospatial processing |
| Streamlit | Interactive application interface |
| GeoPandas | Vector geospatial data processing |
| Folium / Leaflet | Interactive map rendering and drawing tools |
| Shapely | Geometry operations |
| Pandas | Tabular data handling |
| Google Satellite basemap | Satellite imagery context |
| DMC building footprints | Primary building-footprint source shown |
| Google Open Buildings | Optional comparison dataset |
| OpenStreetMap | Optional buildings and geographic overlays |

*The exact package versions and complete dependency list should be taken from the repository's `requirements.txt`.*

---

## Potential use cases

- Building and settlement inventory.
- Urban and regional planning support.
- Infrastructure mapping.
- Housing and built-environment analysis.
- District-level spatial comparisons.
- Land-use planning support.
- Baseline information for disaster-risk and environmental studies.

## Development roadmap

The following are proposed extensions, not claims that these capabilities are already implemented.

| Phase | Proposed development |
|---|---|
| **1 — Building intelligence** | Improve building coverage, validation, district summaries, source comparison and export workflows. |
| **2 — Environmental intelligence** | Add land-cover analysis, vegetation monitoring, deforestation and urban expansion analysis. |
| **3 — Climate risk intelligence** | Integrate rainfall, elevation, drainage and historical hazard data to assess flood exposure; explore urban heat and coastal change analysis. |
| **4 — AI-enabled geospatial analytics** | Explore automated feature extraction, satellite-image classification and predictive spatial modelling. |

### Climate and environmental expansion

NAKaina's building footprints and geographical boundaries can provide an important exposure layer for future climate-risk studies. However, building footprints alone do not establish that a building is at risk. Credible assessments would also require relevant hazard and vulnerability datasets, such as elevation, rainfall, drainage, flood observations, shoreline change and population or asset information.

---

## Data, performance & responsible use

- Large geospatial datasets may be stored locally and should not be committed to GitHub unless their licences, size and redistribution terms permit it.
- Keep local file paths, credentials, API keys and private data out of source control.
- Document the provenance, date, licence and processing history of each dataset used.
- Building counts and area statistics depend on the selected boundary, source dataset, geometry validity and calculation method.
- A visual map display limit is not necessarily the same as the number of features used for statistical calculations.
- Confirm the licence and attribution requirements for each dataset and basemap before public deployment.

## Repository structure

A suggested repository layout is:

```text
NAKaina-GIS/
├── README.md
├── app.py
├── requirements.txt
├── assets/
│   ├── nakaina-analysis-dashboard.png
│   ├── nakaina-building-footprints-detail.png
│   └── nakaina-custom-area-analysis.png
├── data/
│   └── README.md
└── docs/
    ├── methodology.md
    ├── data-sources.md
    └── roadmap.md
```

This download includes the **README and screenshot assets**. Add your actual application source files, dependency file and supporting documentation to the repository before publishing.

## Running the application

The exact launch command depends on the entry-point filename and dependencies in your project. For a Streamlit application whose entry point is `app.py`, a typical local launch is:

```bash
pip install -r requirements.txt
streamlit run app.py
```

Update the command if your application uses a different entry-point filename.

## Project status

**Active development.** The current documented focus is interactive building-footprint mapping and spatial analysis for selected areas in Sierra Leone.

## Vision

To grow NAKaina into a practical geospatial intelligence platform that turns location-based data into useful insights for infrastructure planning, environmental monitoring and sustainable development.

---

<div align="center">

**NAKaina GIS · Yiinachi Labs**

*Build · Innovate · Impact*

</div>
