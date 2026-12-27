## 9. GN Boundary Service Access Tests — 27 December 2026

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