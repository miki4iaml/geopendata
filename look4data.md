# Data Typologies We're Looking For

This document describes the types of geodatascience information and data we seek to include in the geopendata package.

## Data Resolution Preferences
- **Raster**: Support multiple resolutions (30m, 100m, 250m, 1km, etc.)
- **Vector**: Detailed and coarse-grained variants
- **Time series**: Historical records and forecasts

## Format & Accessibility
- **Preferred formats**: GeoTIFF, NetCDF, Zarr, GeoJSON, Shapefile, COG (Cloud Optimized GeoTIFF)
- **Accessibility**: Publicly available, preferably with API access or bulk download options
- **Documentation**: Clear metadata, variable definitions, uncertainty estimates

## Geospatial Data Categories

### Elevation & Topography
- Digital Elevation Models (DEM) at various resolutions
- Bathymetric data (ocean/lake floor)
- Terrain derivatives (slope, aspect, curvature)
- **Seeking**: High-resolution DEMs, sub-meter accuracy data for specific regions

### Land Cover & Land Use (LCLU)
- Satellite-derived land cover classifications
- Urban/built-up area mapping
- Vegetation indices (NDVI, NDBI)
- Forest/tree canopy data
- **Seeking**: Multi-temporal LCLU datasets, high-frequency monitoring data

### Climate & Meteorological Data
- Temperature and precipitation grids
- Wind speed/direction data
- Humidity and radiation data
- Climate projections under different RCP scenarios
- **Seeking**: Fine-resolution historical climate data, future climate models

### Ocean & Coastal Data
- Sea surface temperature
- Ocean currents and circulation models
- Coastal erosion indicators
- Marine protected areas
- **Seeking**: High-resolution ocean data, long-term coastal monitoring

### Geological & Geochemical Data
- Lithology and bedrock geology maps
- Soil composition and properties
- Geochemical analysis results
- Mineral resource assessments
- **Seeking**: Detailed subsurface data, geochemical databases

### Hydrological Data
- River/stream networks
- Water body delineation (lakes, reservoirs, wetlands)
- Groundwater data
- Water quality measurements
- Discharge and flow data
- **Seeking**: Long-term hydrological time series, groundwater level networks

### Administrative & Political Boundaries
- Country and regional borders
- Administrative divisions (states, provinces, districts)
- Maritime zones and exclusive economic zones
- **Seeking**: Authoritative boundary datasets, temporally-consistent administrative data

### Infrastructure & Development
- Road networks and transportation
- Building footprints
- Power lines and utilities
- Population density grids
- Human development indices
- **Seeking**: Updated infrastructure data, open building databases

### Seismic & Tectonic Data
- Earthquake catalogs and focal mechanisms
- Fault maps and slip rates
- Seismic hazard assessments
- Crustal thickness and density models
- **Seeking**: High-resolution earthquake data, detailed fault characterization

### Biodiversity & Ecological Data
- Protected areas and conservation zones
- Ecosystem classification
- **Seeking**: Global species distributions

---

**How to suggest data**: Create an issue or pull request describing the data typology you'd like to see included, with
references to potential sources.
