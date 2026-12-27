# Official Geospatial Data Access Assessment â€” Negombo

**Project:** CivicPulse AI
**Study area:** Negombo, Sri Lanka
**Phase:** 01 â€” Research & Product Discovery
**Status:** Initial source discovery

## 1. Objective

Investigate authoritative geographic data sources that could supplement OpenStreetMap for the CivicPulse Negombo pilot.

The focus is on:
- Administrative boundaries.
- Topographic and hydrological information.
- Drainage infrastructure.
- Municipal inspection and maintenance records.
- Planning and flood-context information.

## 2. Official data sources

### 2.1 National Spatial Data Infrastructure â€” GN boundaries

**Source:** https://www.gisapps.nsdi.gov.lk/server/rest/services/SLNSDI/Survey_10k/MapServer/2

The NSDI Survey 10K map service lists a Grama Niladhari Division polygon feature layer.

Documented properties:
- Geometry: Polygon.
- Administrative level: GN division.
- Display field: `gnd_name`.
- Supported query formats include JSON and GeoJSON.
- Spatial reference: EPSG:4326.
- Maximum record count: 1,000.

**Potential CivicPulse use:**
- Display GN division boundaries.
- Associate reports with administrative areas.
- Support area-based reporting and filtering.

**Limitations and outstanding checks:**
- Confirm service availability before implementation.
- Inspect actual feature attributes and coverage.
- Verify the Negombo GN divisions.
- Confirm data licensing, attribution and permitted reuse.
- Check boundary currency and positional accuracy.

The service was discovered through its published metadata, but successful data retrieval has not yet been verified.

### 2.2 Survey Department â€” National topographic data

**Source:** https://survey.gov.lk/

The Survey Department describes national topographic GIS databases at 1:10,000 and 1:50,000 scales.

Documented data layers include:
- Buildings.
- Transport.
- Hydrology.
- Land use.
- Utilities.
- Administrative boundaries.
- Elevation.
- Geographical names.

The department also describes the availability of LiDAR data and aerial photographs for some areas.

**Potential CivicPulse use:**
- More authoritative road and waterway information.
- Administrative boundaries.
- Additional terrain and geographic context.

**Outstanding questions:**
1. Are detailed Negombo datasets available?
2. Are drainage and utility layers included in the relevant products?
3. What formats are available?
4. What are the prices and licence conditions?
5. What are the survey dates, scales and positional accuracies?

### 2.3 Negombo Municipal Council â€” Engineering Department

**Source:** https://www.negombo.mc.gov.lk/?lang=en&page_id=1802

The Engineering Department publicly lists responsibilities and services involving:
- Public complaints.
- Roads and culverts.
- Drains and canals.
- Municipal maintenance projects.

**Potential CivicPulse use:**

Investigate whether the Council maintains:
- Drainage asset inventories.
- Drain location records.
- Inspection reports.
- Maintenance and cleaning histories.
- Historical complaints associated with locations.
- Records of completed and planned drainage work.

**Important:** The existence and accessibility of these records have not been confirmed.

**Public contact page:** https://www.negombo.mc.gov.lk/?lang=en&page_id=1643

**General reception:** 0312 222 275

A suitable next step is to contact the Council through its official channels and ask which officer or department handles access to relevant engineering and GIS records.

### 2.4 Urban Development Authority â€” Negombo Development Plan

**Source:** https://www.uda.gov.lk/attachments/dev-plans-2021-2030/Negombo%20Developmnet%20Plan%20-%20English.pdf

The Negombo Development Plan 2021â€“2030 includes planning maps and information about:
- Negombo Lagoon.
- Hamilton Canal.
- Water bodies and wetlands.
- Roads and administrative areas.
- Waste and sewerage management planning.

**Potential CivicPulse use:**
- Understand broader geographic and planning context.
- Identify relevant water features.
- Support research into environmental and development constraints.

**Limitation:** Planning maps are not equivalent to a current inventory of individual roadside drains.

## 3. Preliminary data-source comparison

| Requirement | Candidate source | Status |
|---|---|---|
| Road network | OpenStreetMap | Initial visual inspection completed |
| GN division boundaries | NSDI Survey 10K | Layer discovered; retrieval not verified |
| Other administrative boundaries | Survey Department / NSDI | Further investigation required |
| Hydrology | Survey Department / OSM | Further verification required |
| Individual drain locations | Negombo Municipal Council | Availability unknown |
| Drain inspections | Negombo Municipal Council | Availability unknown |
| Maintenance history | Negombo Municipal Council | Availability unknown |
| Planning context | UDA Development Plan | Document identified |
| Elevation | Survey Department / Copernicus DEM | Further investigation required |

## 4. Questions for Negombo Municipal Council

1. Does the Council maintain a digital inventory of roadside drains, culverts and canals?
2. Are geographic coordinates or GIS maps available for these assets?
3. Are inspection and cleaning records maintained?
4. Are historical drainage complaints recorded with street names or locations?
5. Are recurring waterlogging locations documented?
6. Are any of these records publicly accessible?
7. Is permission required to use these records in an academic or independent software research project?
8. Which officer should be contacted for further technical discussion?

## 5. Data governance and quality requirements

Before using an official dataset, CivicPulse must record:

- Data owner and source.
- Dataset publication or survey date.
- Geographic coverage.
- Scale or spatial resolution.
- Coordinate reference system.
- Positional accuracy, where documented.
- Licence and reuse permissions.
- Attribution requirements.
- Update frequency.
- Known limitations.

No official dataset should be treated as operationally reliable until its quality and intended use have been assessed.

## 6. Preliminary conclusion

The initial research has identified a promising official GN boundary feature layer and Survey Department topographic data resources.

The Negombo Municipal Council is an important potential source for actual drainage infrastructure and maintenance information.

However, access to current drain inventories, inspections and maintenance histories remains unverified.

The proposed MVP should initially use OpenStreetMap for geographic context and investigate official administrative boundaries as an additional layer.

Actual drainage assets and conditions must be supported by authorised records or field verification.

## 7. References

1. NSDI â€” GN Division 10K Feature Layer: https://www.gisapps.nsdi.gov.lk/server/rest/services/SLNSDI/Survey_10k/MapServer/2
2. Survey Department â€” Official website: https://survey.gov.lk/
3. Survey Department â€” Revised Action Plan 2025: https://survey.gov.lk/sdweb/pdf/documents/Revised_Action_Plan_2025.pdf
4. Negombo Municipal Council â€” Engineering Department: https://www.negombo.mc.gov.lk/?lang=en&page_id=1802
5. Negombo Municipal Council â€” Contact information: https://www.negombo.mc.gov.lk/?lang=en&page_id=1643
6. UDA â€” Negombo Development Plan 2021â€“2030: https://www.uda.gov.lk/attachments/dev-plans-2021-2030/Negombo%20Developmnet%20Plan%20-%20English.pdf

## 8. Research checklist

- [x] Identify official GN boundary service.
- [x] Identify Survey Department topographic data resources.
- [x] Identify Negombo Municipal Council as a potential drainage-data source.
- [x] Identify UDA planning information.
- [ ] Verify GN boundary service availability and retrieve sample data.
- [ ] Confirm data licensing and reuse permissions.
- [ ] Investigate availability of Negombo drainage asset records.
- [ ] Investigate official inspection and maintenance records.
- [ ] Record final dataset selection for the MVP.

**Next step:** Verify the official GN boundary data and investigate municipal drainage records.
## 9. GN Boundary Service Access Tests â€” 27 December 2026

### 9.1 Initial NSDI Survey 10K endpoint

**Endpoint:**

https://www.gisapps.nsdi.gov.lk/server/rest/services/SLNSDI/Survey_10k/MapServer/2

The published service metadata identified a Grama Niladhari Division polygon layer. However, the feature retrieval attempt returned:

> Could not access any server machines. Please contact your system administrator.

### 9.2 Alternative NSDI endpoint

An alternative NSDI ArcGIS Web Adaptor endpoint was also tested.

It returned the same server-side access error:

> Could not access any server machines. Please contact your system administrator.

### 9.3 Interpretation

- Official GN boundary service metadata has been identified.
- Two service access attempts returned ArcGIS Web Adaptor errors.
- Successful retrieval of GN boundary features has not been verified.
- Negombo GN boundary coverage and actual feature attributes remain unverified.
- The errors indicate a service connectivity or server availability problem; they do not establish that the underlying dataset is unavailable.

### 9.4 Decision

The GN boundary service will not be treated as an available MVP dependency at this stage.

OpenStreetMap will remain the provisional geographic base. Official GN boundaries will be reconsidered after successful data retrieval and verification of licensing, coverage and accuracy.

### 9.5 Updated research checklist

- [x] Identify official GN boundary service.
- [x] Identify Survey Department topographic data resources.
- [x] Identify Negombo Municipal Council as a potential drainage-data source.
- [x] Identify UDA planning information.
- [x] Test the initial GN boundary service endpoint.
- [x] Test an alternative NSDI endpoint.
- [ ] Successfully retrieve and inspect GN boundary features.
- [ ] Confirm data licensing and reuse permissions.
- [ ] Investigate availability of Negombo drainage asset records.
- [ ] Investigate official inspection and maintenance records.
- [ ] Record final dataset selection for the MVP.

**Next step:** Investigate official municipal drainage records and alternative GN boundary data access channels.
