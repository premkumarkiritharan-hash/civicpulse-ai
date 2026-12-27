# Existing Drainage, Flood and Community-Reporting Platforms

**Project:** CivicPulse AI  
**Research area:** Negombo, Sri Lanka  
**Phase:** 01 — Research & Product Discovery  
**Status:** Initial desk research — requires further validation

## 1. Research objective

Identify existing platforms and institutional systems relevant to:

- Disaster-risk and flood information.
- Flood forecasting and early warnings.
- Community incident reporting.
- Municipal complaints and drainage maintenance.
- Geospatial data and incident mapping.

The purpose is to understand existing capabilities and investigate whether CivicPulse could provide useful complementary functionality.

This research does not establish that existing systems are inadequate or that CivicPulse is unique.

## 2. Platform comparison

### 2.1 Sri Lankan systems

| Platform / Institution | Documented capabilities | Potential relevance | Questions still to investigate |
|---|---|---|---|
| DMC RiskInfo | Public geospatial platform for sharing disaster-risk information and hazard maps. | Could provide contextual hazard and map layers. | Which Negombo datasets are accessible? What are their licences, update dates and spatial resolution? |
| DMC APADA | Online disaster-incident reporting application. | Important existing reporting system to understand. | Which incidents can residents report? Can users submit precise locations and photos? What happens after submission? |
| DMC emergency reports | Publishes river-water-level and flood-warning information. | Official information could provide wider disaster context. | What data can be reused, and under what conditions? |
| Irrigation Department | Flood monitoring, forecasting and warnings for major river basins; public water-level information is also described. | Could provide authoritative hydrological context. | Which information is relevant to Negombo and available for integration? |
| Negombo Municipal Council | Engineering Department lists public complaints and maintenance projects involving roads, culverts, drains and canals. | The most important local institution to understand for a possible pilot. | How are complaints recorded, assigned, inspected, tracked and closed? |
| DMC district coordination | Disaster preparedness, coordination and emergency-response functions. | Potential stakeholder for understanding local disaster-information needs. | What local information is useful before and during heavy rainfall? |

### 2.2 International platforms

| Platform | Documented capabilities | Relevance to CivicPulse | Limitation / distinction |
|---|---|---|---|
| Google Flood Hub | AI-based flood forecasts, maps and flood information. | Potential contextual information for flood awareness. | Forecast information is not a verified inspection record for an individual drain. |
| Copernicus GloFAS | Global river-flood forecasting and monitoring. | Useful reference for hydrological information. | Primarily focused on river flooding, not individual street drains. |
| Ushahidi | Community submissions, mapping, moderation workflows, roles and data analysis. | Useful design reference for community reporting and verification. | A general-purpose platform; a local drainage workflow would need to be configured and validated. |

## 3. Capability comparison

The following table is an initial assessment of documented capabilities, not a complete technical audit.

| Capability | Existing systems reviewed | CivicPulse concept |
|---|---|---|
| Official flood warnings | DMC, Irrigation Department, Flood Hub, GloFAS | Display or link to authoritative information where permitted |
| Hazard maps | RiskInfo and other mapping resources | Contextual map layers |
| Community incident submissions | APADA, Ushahidi | Structured local drainage reports |
| Photo and location evidence | Requires further platform-specific verification | Proposed report evidence |
| Recurring drain/problem-spot history | Not established by this initial review | Proposed central feature |
| Drain inspection records | Requires municipal workflow investigation | Proposed inspection history |
| Municipal action tracking | Requires municipal workflow investigation | Proposed status and action history |
| Explainable local prioritisation | Not established by this initial review | Proposed transparent rule-based priority |

**Important:** "Not established" means this research has not verified the capability. It does not mean the capability does not exist.

## 4. Preliminary product opportunity

CivicPulse could investigate a complementary local workflow:

1. A resident submits a drainage-related observation with a location, date and optional photograph.
2. The report remains pending until reviewed.
3. Related reports can be associated with a recurring ProblemSpot.
4. An authorised reviewer or municipal representative can record an inspection.
5. Inspection findings and actions can be added to the location history.
6. A transparent priority score can help organise which locations need further attention.

This is a proposed workflow, not an agreement with the Negombo Municipal Council.

## 5. Questions that must be answered before claiming a product gap

### Existing reporting systems
- Does the municipality use paper records, telephone calls, digital forms or other systems?
- Does APADA support the type of local drainage observations we want to collect?
- Are complaint records linked to coordinates or identifiable locations?
- Can residents receive updates about submitted complaints?

### Location history
- Does the municipality already maintain recurring drainage-problem records?
- Can reports from different dates be linked to the same drain or location?
- Are inspection and maintenance records available?

### Integration
- Are public datasets available through downloadable files, APIs or map services?
- What licences and attribution requirements apply?
- Can existing systems be linked rather than duplicated?

### Community participation
- Would residents submit reports?
- What privacy concerns would prevent participation?
- Would Sinhala, Tamil and English support be necessary?
- Would residents prefer an existing reporting channel?

## 6. Preliminary conclusions

1. Sri Lanka already has disaster-risk information, flood warnings and incident-reporting initiatives.
2. Negombo Municipal Council publicly documents complaint-handling and drainage-related maintenance responsibilities.
3. International platforms demonstrate established approaches to community reporting, mapping and moderation.
4. CivicPulse should investigate the specific workflow of recurring, location-linked drainage observations and inspection histories.
5. Any proposed integration must be checked for data availability, technical access, permission and institutional acceptance.

No claim of uniqueness, superior forecasting or proven community benefit is made at this stage.

## 7. Sources

1. DMC — RiskInfo launch and background: https://www.drr.dmc.gov.lk/index.php?Itemid=125&catid=8&id=89&lang=en&option=com_content&view=article
2. RiskInfo — Platform: https://www.riskinfo.lk/
3. RiskInfo — Developer information: https://www.riskinfo.lk/developer/
4. DMC — Online disaster reporting systems: https://www.dmc.gov.lk/index.php?Itemid=125&catid=8&id=858%3Aonline-disaster-reporting-systems&lang=en&option=com_content&view=article
5. DMC — Emergency warnings and river-water-level reports: https://www.dmc.gov.lk/index.php?lang=en&option=com_dmcreports&report_type_id=6&view=reports
6. Irrigation Department — Hydrology and Disaster Management: https://www.irrigation.gov.lk/web/index.php?id=27&itemid=12&lang=en&option=com_content&view=article
7. Negombo Municipal Council — Engineering Department: https://www.negombo.mc.gov.lk/?lang=en&page_id=1802
8. Negombo Municipal Council — Public complaints: https://www.negombo.mc.gov.lk/kiosk/EDComplaintsEng.php
9. Google — Flood Hub: https://www.google.com/floodhub/
10. Google — Flood Hub model limitations: https://support.google.com/flood-hub/answer/16811681
11. Copernicus — GloFAS: https://global-flood.emergency.copernicus.eu/general-information/about-glofas/
12. Ushahidi — Platform features: https://www.ushahidi.com/features

## 8. Research status

- [x] Initial Sri Lankan platform review
- [x] Initial international platform review
- [x] Identify potential complementary product opportunity
- [ ] Inspect APADA functionality directly
- [ ] Investigate RiskInfo dataset access and licensing
- [ ] Interview Negombo Municipal Council personnel
- [ ] Verify existing complaint and maintenance workflows
- [ ] Update conclusions using interview evidence

**Next step:** Continue stakeholder interviews and investigate available geospatial datasets.