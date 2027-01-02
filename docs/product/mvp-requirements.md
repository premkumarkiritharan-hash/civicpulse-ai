# CivicPulse AI — MVP Requirements Specification



**Project:** CivicPulse AI



**Product:** CivicPulse — Drain Watch for Negombo



**Phase:** 01 — Research & Product Discovery



**Document status:** Initial requirements proposal

**Version:** 0.1



---



## 1. Product overview



CivicPulse is a geospatial civic reporting and monitoring platform initially focused on blocked drains and localized street waterlogging in Negombo, Sri Lanka.



The platform aims to organise community observations into geographically connected problem histories.



Instead of treating every complaint as an isolated event, multiple reports about the same physical location should contribute to a shared ProblemSpot record.



The MVP will establish a reliable reporting, verification and tracking workflow before introducing advanced AI capabilities.

CivicPulse follows an international-first architectural direction with local-first implementation. The initial implementation and public pilot will focus on Negombo, Sri Lanka, while establishing foundations that can support other countries and regions incrementally.

The initial public pilot must support Sinhala (`si`), Tamil (`ta`) and English (`en`). English is a supported language and fallback, not the platform's only language.



## 2. Product objectives



1. Allow residents to report drainage-related problems with geographical locations.

2. Display verified drainage problems on an interactive map.

3. Identify multiple reports associated with recurring problem locations.

4. Allow authorised administrators to review and verify reports.

5. Maintain a history of inspections and recorded actions.

6. Provide understandable information about the status of reported problems.

7. Make essential reporting and public information accessible in Sinhala, Tamil and English during the initial public pilot.



## 3. Target users



### 3.1 Resident



A member of the public who wants to report a drainage problem.



### 3.2 Administrator



An authorised person responsible for reviewing submissions, managing problem locations and recording inspections or actions.



### 3.3 Public visitor



A person who wants to view publicly available, verified drainage information without submitting reports.



## 4. Functional requirements



### FR-01: User registration and authentication



- Residents should be able to create an account.

- Registered residents should be able to log in and log out.

- Administrators must use authorised administrator accounts.

- Access to administrative functions must be restricted by role.

- Authentication credentials must be securely stored.



### FR-02: Drainage problem reporting



Residents should be able to submit reports containing:



- Problem category.

- Description.

- Geographic location.

- Optional photograph.

- Submission date and time.



Initial categories:



- Blocked drain.

- Localized street waterlogging.



Reports concerning waterlogging should additionally support an optional water-depth indication.



### FR-03: Geographic location selection



- Residents should be able to select a location using an interactive map.

- Browser/device geolocation may be offered with user permission.

- Manual map selection should be available as an alternative.

- The system should validate submitted coordinates.

- Location information should be stored using a consistent geographic reference system.



### FR-04: Report review and moderation



Administrators should be able to:



- View submitted reports.

- Inspect descriptions, locations and photographs.

- Mark reports as verified or rejected.

- Identify potential duplicate reports.

- Associate reports with existing ProblemSpots.

- Record a reason when rejecting a report.



Unverified reports must not be displayed as confirmed public problems.



### FR-05: ProblemSpot management



The system should support a ProblemSpot entity representing a physical drainage problem location.



A ProblemSpot should contain:



- Unique identifier.

- Geographic coordinates.

- Problem category.

- Current status.

- Associated reports.

- Creation date.

- Most recent activity date.



Multiple reports may be associated with one ProblemSpot.



### FR-06: Public interactive map



Public visitors should be able to:



- View verified ProblemSpots.

- Explore their geographical distribution.

- Select a location to view its public details.

- Filter visible problems by category and status.



The public map must not expose private resident information.



### FR-07: Inspection and action tracking



Administrators should be able to record:



- Inspection date.

- Inspection findings.

- Recorded maintenance or other action.

- Current problem status.

- Relevant administrative notes.



ProblemSpot statuses:



- Open.

- Under inspection.

- Resolved.



Previous status changes should remain available in the history.



### FR-08: Report and problem history



The system should maintain a chronological record of:



- Reports associated with a ProblemSpot.

- Verification decisions.

- Inspections.

- Recorded actions.

- Status changes.



### FR-09: Administrative dashboard



Administrators should be able to view:



- Pending reports.

- Verified reports.

- Rejected reports.

- Active ProblemSpots.

- ProblemSpots under inspection.

- Resolved ProblemSpots.



### FR-10: Basic search and filtering



Users should be able to filter public problem information by:



- Problem category.

- Problem status.

- Geographical area, where supported.



---


### FR-11: Multilingual interface and language preference

- The initial public pilot must provide Sinhala (`si`), Tamil (`ta`) and English (`en`) interfaces.
- Users, including residents and public visitors, must be able to select and manually change their preferred interface language.
- The system should use a saved language preference first, then a supported browser or device language, with English as the fallback.
- A regional suggestion may be offered where appropriate, but geographic location must not be treated as proof of language preference.
- Essential resident and public workflows must be available in all three supported languages. These include registration, authentication, report submission, validation and error messages, report-status information, public ProblemSpot information, and relevant help, consent and privacy information.
- Translated interface text must be reviewed for clarity and meaning before public release.
- Original resident-generated report content must remain available in the language in which it was submitted. Interface language selection must not silently translate or replace that content.


## 5. Non-functional requirements



### NFR-01: Security



- Passwords must be securely hashed.

- Role-based authorisation must protect administrative operations.

- Sensitive endpoints must require appropriate authentication.

- Uploaded photographs must be validated.

- API input must be validated.

- Common web security vulnerabilities must be addressed.



### NFR-02: Privacy



- Resident personal information must not be publicly exposed.

- Photograph and location collection must be explained to users.

- Public information should be limited to what is necessary.

- Identifiable information in photographs should be reviewed before publication.

- Data retention and deletion procedures must be defined.



### NFR-03: Reliability



- Invalid reports must not be accepted as valid submissions.

- Failed operations should provide understandable error messages.

- Database relationships must preserve data integrity.

- Important administrative actions should be auditable.



### NFR-04: Usability



- The application should support mobile and desktop screens.

- Reporting should use a straightforward workflow.

- Map controls should be understandable.

- Forms should provide clear validation messages.



### NFR-05: Performance



- Map and report queries should use appropriate database indexing.

- The application should avoid unnecessarily loading large datasets.

- Performance should be measured under documented test conditions.



### NFR-06: Maintainability



- Backend functionality should be organised into maintainable modules.

- APIs should be documented.

- Automated tests should cover critical workflows.

- Configuration and secrets must not be hardcoded.



### NFR-07: Accessibility, internationalisation and language

- Interface elements must use readable text, accessible controls and clear navigation.
- The initial public pilot must support Sinhala (`si`), Tamil (`ta`) and English (`en`).
- User-facing text must use structured translation resources rather than being hardcoded throughout the application.
- Appropriate Unicode-compatible fonts and rendering must be provided for all three supported scripts.
- Users must be able to manually select and change their interface language.
- Language preference should persist across sessions for registered users.
- Date, time and number presentation must follow the selected locale where appropriate, while stored timestamps and numeric values remain in canonical formats.
- Layouts must accommodate differences in translated text length without clipping essential information or controls.
- Original-language report content must be preserved and clearly distinguishable from any future translation.
- Translation quality for essential workflows must be reviewed before public release.
- The architecture should accommodate future right-to-left languages without requiring changes to core civic business logic.
- An internal development prototype may be incomplete in its language coverage, but English-only functionality must not be treated as sufficient acceptance for the initial public pilot.



---



## 6. Initial data entities



### User

- id

- name

- email

- password\_hash

- role

- account\_status

- created\_at

- preferred_language (optional supported language code, such as `si`, `ta` or `en`)

### Report

- id

- reporter\_id

- problem\_spot\_id (nullable before assignment)

- category

- description

- original_language (actual language of the submitted report)

- latitude

- longitude

- water\_depth (optional)

- photo

- review\_status

- submitted\_at



### ProblemSpot

- id

- category

- latitude

- longitude

- status

- created\_at

- updated\_at



### Inspection

- id

- problem\_spot\_id

- administrator\_id

- findings

- action\_taken

- inspected\_at



### AuditLog

- id

- actor\_id

- action

- target\_type

- target\_id

- timestamp



These entities are an initial conceptual model. Database constraints, relationships and privacy requirements will be refined during architecture design.



---



## 7. Out-of-scope features for the first MVP



The following are deliberately excluded from the initial implementation:



- Automated flood prediction.

- AI-based image classification.

- Automatic drain blockage detection.

- Integration with municipal internal systems without permission.

- Real-time sensor networks.

- Automated emergency alerts.

- Large-scale disaster forecasting.

- Automated assignment of maintenance work to Council staff.
- Automated AI-based translation of resident-generated content.
- International public deployments beyond the initial Negombo pilot.



These may be investigated in later development phases.



## 8. Initial acceptance criteria



The MVP will be considered functionally ready for controlled testing when the core criteria below are met. Criteria 11 through 14 are additional mandatory requirements for readiness of the initial public pilot.



1. A resident can register and authenticate successfully.

2. An authenticated resident can submit a drainage report with a valid location.

3. An administrator can review and verify or reject a report.

4. Verified reports can be associated with a ProblemSpot.

5. Multiple reports can contribute to one ProblemSpot history.

6. Public visitors can view verified ProblemSpots on a map.

7. Administrators can record inspections and status changes.

8. Public visitors cannot access private resident information.

9. Critical authentication, reporting, moderation and history workflows pass automated tests.

10. API documentation and basic deployment instructions are available.

11. Residents and public visitors can select Sinhala, Tamil or English. Registered residents retain their language preference across sessions.
12. Essential public-pilot workflows are available and reviewed in all three supported languages.
13. Original-language report content is preserved, and its language is recorded correctly.
14. Date, time and number displays follow the selected locale without changing canonical stored values.



## 9. Assumptions and unresolved questions



- Municipal drainage asset data availability is unknown.

- Official GN boundary retrieval remains unverified.

- Resident willingness to submit reports requires interviews.

- Appropriate location precision and public map privacy controls require further design.

- The final authentication and account verification workflow requires evaluation.

- Municipal participation has not been confirmed.

- Actual field verification procedures need to be established.
- A review and maintenance process for Sinhala, Tamil and English translations must be established.
- Country-specific configuration requirements for future deployments need further investigation.



## 10. MVP technology direction



Proposed stack:



**Frontend**

- Next.js

- TypeScript

- Tailwind CSS

- MapLibre GL JS



**Backend**

- Django

- Django REST Framework

- JWT authentication



**Database**

- PostgreSQL

- PostGIS



**Development and quality**

- Git and GitHub

- Docker

- GitHub Actions

- Automated backend and frontend tests

- OpenAPI documentation



The final architecture will be documented separately.



## 11. Success measurement



The controlled pilot should measure:



- Number of valid reports submitted.

- Percentage of reports successfully reviewed.

- Number of verified ProblemSpots.

- Number of reports associated with recurring ProblemSpots.

- Time between submission and administrative review.

- Data completeness and location accuracy.

- User feedback on reporting usability.



No success figures should be claimed before actual testing.



## 12. Next steps



1. Validate requirements through resident and stakeholder interviews.

2. Review the proposed scope and identify unnecessary complexity.

3. Define detailed acceptance tests.

4. Design the system architecture.

5. Refine the database schema.

6. Begin implementation only after the MVP scope is approved.



**Core product principle:** CivicPulse should make local drainage problems easier to document, verify and understand. It must distinguish community observations from confirmed conditions and must not claim predictive capabilities without evidence.

