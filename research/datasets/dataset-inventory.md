# Geospatial Dataset Inventory — Negombo

**Project:** CivicPulse AI  
**Product:** CivicPulse — Drain Watch for Negombo  
**Phase:** 01 — Research & Product Discovery  
**Status:** Initial dataset discovery

## 1. Objective

Identify potential geospatial datasets for the first CivicPulse pilot in Negombo, Sri Lanka.

The research focuses on:

- Roads and street networks.
- Waterways, canals and water bodies.
- Administrative boundaries.
- Elevation and terrain.
- Land cover.
- Flood hazard and historical inundation information.
- Drainage infrastructure and inspection records.

A dataset is not considered suitable merely because it is publicly downloadable. Its coverage, accuracy, date, licence and fitness for the intended purpose must be assessed.

## 2. Initial dataset inventory

### Dataset 01 — OpenStreetMap Sri Lanka

**Source:** https://download.geofabrik.de/asia/sri-lanka/

**Potential contents:**
- Roads and streets.
- Waterways and mapped water bodies.
- Buildings and points of interest.
- Other community-mapped geographic features.

**Available formats:**
- OSM PBF.
- Shapefile.
- GeoPackage.

**Potential CivicPulse use:**
- Initial road and waterway map layers.
- Locating submitted reports relative to mapped streets.
- Basic geographic context for ProblemSpots.

**Licence:** Open Database License (ODbL). Attribution is required, and database share-alike obligations may apply to derived databases.

**Limitations:**
- Completeness and accuracy vary by location and feature type.
- An unmapped drain must not be interpreted as a drain that does not exist.
- Community-mapped features require local verification.

**Assessment:** Good candidate for the initial map prototype.

### Dataset 02 — Copernicus DEM GLO-30

**Source:** https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM

**Potential contents:**
- Global elevation surface.
- Approximately 30 m resolution for GLO-30.
- Terrain context for geographic analysis.

**Potential CivicPulse use:**
- Exploratory terrain visualisation.
- Broad elevation comparisons.
- Future GIS experiments.

**Limitations:**
- It is a Digital Surface Model, not a precise bare-earth terrain model.
- Its resolution is unsuitable for identifying individual drain gradients or predicting street-level water accumulation.
- Access and licence conditions must be checked before operational use.

**Assessment:** Useful for exploratory research, not a core MVP dependency.

### Dataset 03 — ESA WorldCover

**Source:** https://esa-worldcover.org/en/data-access

**Potential contents:**
- Land-cover classification.
- Approximately 10 m resolution.
- 2020 and 2021 products.

**Potential CivicPulse use:**
- Broad land-cover context.
- Exploratory analysis of built-up, vegetation and water areas.

**Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0), with required attribution.

**Limitations:**
- Products represent specific years, not live conditions.
- Land-cover classes do not identify individual drains or establish drainage capacity.

**Assessment:** Useful optional contextual layer.

### Dataset 04 — Sri Lanka Survey Department digital mapping

**Source:** https://survey.gov.lk/

**Documented service:** The Survey Department describes issuing digital GIS and CAD data.

**Potential contents:**
- Topographic maps.
- Administrative and base maps.
- Other digital mapping products.

**Potential CivicPulse use:**
- More authoritative base mapping, if suitable products are available.

**Outstanding questions:**
- Are Negombo-specific datasets available?
- Which formats and coordinate reference systems are supplied?
- What are the fees, licence conditions and permitted uses?
- What are the scale, accuracy and survey dates?

**Assessment:** Contact the department or inspect its catalogue before relying on this data.

### Dataset 05 — DMC flood hazard map, Sheet 59

**Source:** https://www.dmc.gov.lk/images/hazard/hazard/Hazard%20Profile%20Maps%20-%20Low%20Resolution/Flood/59%20Flood.pdf

**Potential contents:**
- Flood hazard mapping covering the Negombo Lagoon and surrounding area.

**Potential CivicPulse use:**
- Historical or modelled hazard context, depending on the map's metadata.
- Visual context for understanding the broader area.

**Outstanding questions:**
- What is the map's production date?
- What methodology and scale were used?
- Is GIS data available rather than only a PDF?
- What are the usage and attribution requirements?

**Limitations:**
- A hazard map is not a live flood observation.
- It cannot establish whether a specific drain is currently blocked.

**Assessment:** Useful contextual reference; inspect the map and metadata before integration.

### Dataset 06 — Maha Oya Flood, May 2016

**Source:** https://irrigation.gov.lk/web/images/Hydrological-Annual/Maha_Oya_Flood_May_2016.pdf

**Potential contents:**
- Historical inundation information.
- GN-level mapping and GPS field observations described in the report.
- Hydrological and rainfall context.

**Potential CivicPulse use:**
- Historical flood-context research.
- Understanding how previous inundation observations were documented.

**Limitations:**
- Historical observations do not describe current drain conditions.
- Geographic and temporal coverage must be checked before using the information.

**Assessment:** Useful research reference, not a live operational dataset.

## 3. Data quality assessment

Every candidate dataset must be assessed against the following criteria.

| Criterion | What to record |
|---|---|
| Coverage | Does it cover the Negombo pilot area? |
| Resolution / scale | Is it detailed enough for the intended use? |
| Accuracy | Is positional or measurement accuracy documented? |
| Date | When was it collected or last updated? |
| Update frequency | Is it static, periodically updated or continuously updated? |
| Licence | Is commercial and derivative use permitted? |
| Format | GeoJSON, GeoPackage, Shapefile, GeoTIFF, PDF or API |
| Access | Direct download, registration, payment or formal request |
| Attribution | What acknowledgement is required? |
| Limitations | What should users not infer from the data? |

## 4. Important data gaps

The following information has not yet been verified as publicly available:

1. A current, detailed inventory of Negombo roadside drains.
2. Drain locations and network connectivity.
3. Drain dimensions, capacity and condition.
4. Municipal inspection and maintenance histories.
5. Location-linked historical drainage complaints.
6. Current, sufficiently detailed street-level waterlogging observations.

These are research questions, not confirmed absences.

Potential ways to investigate:
- Ask Negombo Municipal Council about available records.
- Ask the Survey Department about relevant mapping products.
- Inspect available public GIS services.
- Conduct limited field verification with appropriate consent.
- Compare existing geographic features with actual observations.

## 5. Recommended MVP data strategy

For the first prototype:

1. Use OpenStreetMap as an initial road and waterway reference.
2. Store CivicPulse reports and ProblemSpot coordinates in our own PostgreSQL/PostGIS database.
3. Treat all community submissions as unverified until reviewed.
4. Add authoritative hazard layers only when their metadata and usage permissions are understood.
5. Keep elevation and land-cover data optional.
6. Do not assume that a mapped waterway is a roadside drain.
7. Do not claim flood prediction based only on elevation or land-cover layers.

## 6. Preliminary conclusion

OpenStreetMap appears to be a practical starting point for the initial geographic interface. Copernicus DEM and ESA WorldCover may provide optional contextual layers.

However, the most important information for the proposed product — actual drain locations, conditions, inspections and maintenance histories — still needs further investigation.

CivicPulse should not depend on unverified or unavailable datasets to make operational claims.

## 7. Research sources

1. Geofabrik — Sri Lanka OpenStreetMap extracts: https://download.geofabrik.de/asia/sri-lanka/
2. OpenStreetMap — Copyright and licence: https://www.openstreetmap.org/copyright/
3. Copernicus Data Space — Copernicus DEM: https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM
4. ESA WorldCover — Data access and licence: https://esa-worldcover.org/en/data-access
5. Sri Lanka Survey Department: https://survey.gov.lk/
6. DMC — Flood Hazard Map, Sheet 59: https://www.dmc.gov.lk/images/hazard/hazard/Hazard%20Profile%20Maps%20-%20Low%20Resolution/Flood/59%20Flood.pdf
7. Irrigation Department — Maha Oya Flood, May 2016: https://irrigation.gov.lk/web/images/Hydrological-Annual/Maha_Oya_Flood_May_2016.pdf

## 8. Research checklist

- [x] Identify initial open geographic data sources.
- [x] Identify elevation and land-cover sources.
- [x] Identify Sri Lankan official mapping sources.
- [x] Identify flood-context references.
- [ ] Inspect the Negombo area in OpenStreetMap.
- [ ] Verify whether mapped waterways and roads have sufficient coverage.
- [ ] Investigate official administrative boundary data.
- [ ] Ask about municipal drain inventory and maintenance records.
- [ ] Check licences and access conditions for every dataset selected.
- [ ] Document the final MVP dataset selection.

**Next step:** Inspect the candidate geographic data and establish which layers can genuinely support the Negombo prototype.