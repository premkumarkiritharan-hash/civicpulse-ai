# CivicPulse AI — System Architecture



**Project:** CivicPulse AI

**Product:** CivicPulse — Drain Watch for Negombo

**Document status:** Initial architecture proposal

**Version:** 0.1

**Phase:** Research & Product Discovery



---



## 1. Introduction



CivicPulse is a geospatial civic reporting and monitoring platform initially focused on blocked drains and localized street waterlogging in Negombo, Sri Lanka.



The architecture supports a reliable reporting, moderation, geographic problem tracking and inspection workflow.



The initial implementation will use a modular monolithic architecture with clearly separated application responsibilities.



Advanced AI capabilities will be introduced only after sufficient real-world data, validation and evaluation.



## 2. Architecture objectives



1. Support secure resident registration and authentication.

2. Enable geographically accurate drainage problem reporting.

3. Maintain relationships between individual reports and recurring physical problem locations.

4. Provide administrators with moderation and inspection capabilities.

5. Display verified problem locations through an interactive map.

6. Maintain an auditable history of important administrative actions.

7. Protect resident information and sensitive geographic details.

8. Allow future AI capabilities without redesigning the core application.



## 3. High-level architecture



The proposed architecture consists of three primary layers:



- Frontend application

- Backend API

- Geospatial database



Additional infrastructure will support media storage, deployment, automated testing and future AI integration.



### 3.1 Architecture diagram



```mermaid

flowchart TD

    R[Resident] --> FE[Next.js Frontend]

    P[Public Visitor] --> FE

    A[Administrator] --> FE



    FE --> API[Django REST Framework API]



    API --> AUTH[Authentication and Permissions]

    API --> REPORT[Report Management]

    API --> MOD[Moderation]

    API --> SPOT[ProblemSpot Management]

    API --> INS[Inspection Management]

    API --> AUDIT[Audit Logging]



    AUTH --> DB[(PostgreSQL + PostGIS)]

    REPORT --> DB

    MOD --> DB

    SPOT --> DB

    INS --> DB

    AUDIT --> DB



    REPORT --> MEDIA[Media Storage]

    FE --> MAP[MapLibre GL JS]



    API -. Future integration .-> AI[AI Service]

```



## 4. Frontend architecture



### 4.1 Technology



- Next.js

- TypeScript

- Tailwind CSS

- MapLibre GL JS



### 4.2 Main frontend modules



**Public map**

- Display verified ProblemSpots.

- Display geographic problem locations.

- Support basic map navigation and filtering.

- Show public-safe problem details.



**Resident authentication**

- Registration.

- Login and logout.

- Account-related interface.

- Access-controlled reporting.



**Report submission**

- Select problem category.

- Enter description.

- Select location using the map or available device location.

- Upload an optional supporting photograph.

- Enter water depth when reporting waterlogging.

- View submission status.



**Administrator dashboard**

- View submitted reports.

- Review and moderate reports.

- Manage ProblemSpots.

- Record inspections and actions.

- View problem histories.



### 4.3 Frontend responsibilities



The frontend handles presentation, user interaction, client-side validation and API communication.



Security-sensitive validation and permission enforcement must always be performed by the backend.



### 4.4 Internationalisation and localisation

CivicPulse must use an internationalisation-ready frontend while
initially serving the Negombo, Sri Lanka pilot.

The initial public pilot must support:

- Sinhala (`si`).
- Tamil (`ta`).
- English (`en`).

The frontend must provide:

- Structured translation resources instead of hardcoded user-facing text.
- A persistent user language preference and manual language selection.
- Unicode-compatible rendering and appropriate fonts for supported scripts.
- Localised navigation, forms, validation messages, notifications and
  public-facing problem information.
- Locale-aware date, time and number formatting.
- Store timestamps and numeric values in locale-independent canonical formats; apply locale-specific formatting only when displaying them.
- Layouts that can accommodate future right-to-left languages.

**Language selection priority**

1. Previously saved user preference.
2. Browser or device preferred language, when supported.
3. Optional regional language suggestion using coarse regional information.
4. English fallback.

Users must always be able to change their language manually.

Geographic location must not be treated as proof of language preference.
Precise device geolocation must not be requested solely to select a language.

Original resident-generated content must remain available in its
submitted language. Future machine-assisted translations must be stored
or presented separately, clearly identified and must never silently
replace the original.

## 5. Backend architecture



### 5.1 Technology



- Python

- Django

- Django REST Framework

- JWT authentication



### 5.2 Proposed Django application modules



**accounts**

- Resident registration.

- Authentication.

- Account management.

- Role and permission handling.



**reports**

- Report creation.

- Report retrieval.

- Photo metadata.

- Report review status.



**problem_spots**

- ProblemSpot creation and management.

- Geographic location management.

- Association of related reports.

- Problem history.



**inspections**

- Inspection records.

- Findings.

- Actions taken.

- Inspection history.



**audit**

- Administrative activity logging.

- Important status-change records.

- Traceability of sensitive operations.



These are logical Django application boundaries within one backend deployment, not independent microservices.



### 5.3 Country and regional configuration

The platform must separate shared application functionality from
country-specific and region-specific configuration.

Regional configuration may include:

- Country and region identifiers.
- Supported and default languages.
- Time zones and locale conventions.
- Date, time and measurement formatting.
- Geographic boundaries and map-layer configuration.
- Local civic problem categories and terminology.
- Region-specific operational workflows.
- Applicable privacy, retention and deployment requirements.

Country and regional settings must be explicit and maintainable.
The initial Negombo deployment must not hardcode Sri Lankan assumptions
into shared application logic.

Regional settings may use coarse information for suggestions, but
users and authorised deployment administrators must retain appropriate
control over their settings.

Adding another country must not require changing the core reporting,
moderation, ProblemSpot or inspection concepts.

## 6. Database architecture



### 6.1 Technology



PostgreSQL with PostGIS extension.



PostGIS will support geographic storage, spatial queries and geographic relationships.



### 6.2 Initial entities



**User**

- id

- name

- email

- password_hash (managed through Django's password hashing system)

- role

- account_status

- created_at

- preferred_language (optional supported language code)



**Report**

- id

- reporter_id

- problem_spot_id (nullable before assignment)

- category

- description

- original_language (the actual language used in the submitted report;
  recorded at submission and never inferred from geographic location)

- location

- water_depth (optional)

- photo_reference (optional)

- review_status

- submitted_at



**ProblemSpot**

- id

- category

- location

- status

- created_at

- updated_at



**Inspection**

- id

- problem_spot_id

- administrator_id

- findings

- action_taken

- inspected_at

**ReportModerationEvent**

- id
- report_id
- moderator_id
- previous_status
- new_status
- reason
- occurred_at

**ProblemSpotStatusEvent**

- id
- problem_spot_id
- actor_id
- previous_status
- new_status
- reason
- evidence_reference (optional)
- occurred_at

**AuditLog**

- id

- actor_id

- action

- target_type

- target_id

- timestamp

- metadata

### 6.3 Important relationships



- One resident can submit multiple reports.

- One ProblemSpot can have multiple related reports.

- A report can be associated with a ProblemSpot after review.

- One ProblemSpot can have multiple inspections.

- An administrator can conduct multiple inspections.

- Important administrative operations can generate audit records.

- One Report can have multiple ReportModerationEvents.
- One ProblemSpot can have multiple ProblemSpotStatusEvents.
- Each ReportModerationEvent references the administrator
  responsible for the moderation decision.
- Each ProblemSpotStatusEvent references the actor responsible
  for the status transition.

### 6.4 Geographic representation



Use PostGIS Point geometry for report and ProblemSpot coordinates.



The initial implementation should use an appropriate geographic coordinate reference system, normally WGS 84 (SRID 4326), with spatial indexing.



The backend must validate coordinate ranges and reject invalid geographic input.



Exact spatial matching alone should not automatically determine whether two reports describe the same physical drain. ProblemSpot association requires a reviewable matching process.

### 6.5 Report-to-ProblemSpot association

Multiple reports may be associated with one ProblemSpot when
they describe the same physical or recurring civic problem.

The association process must follow these principles:

- Each report preserves its original submitted location and evidence.
- A report may remain unassociated while awaiting moderation.
- Moderators review reports before associating them with a ProblemSpot.
- Multiple reports may reference the same ProblemSpot.
- Geographic proximity may help identify candidate ProblemSpots
  but must not independently trigger automatic association.
- Moderators may reject an incorrect association or reassign
  a report to another ProblemSpot.
- Association and reassignment decisions must be recorded
  in the audit history.
- Publicly displayed ProblemSpots must follow the applicable
  verification and publication rules.

A ProblemSpot represents a recurring or identifiable civic problem
location. It does not automatically establish the existence,
ownership or physical condition of a specific drainage asset.

The original report records must remain independently preserved
even when associated with a shared ProblemSpot.

### 6.6 Independent status lifecycles

CivicPulse must maintain separate status lifecycles for Reports, ProblemSpots and Inspections.

**Report review status**

- `pending`: Awaiting moderation.
- `approved`: Accepted as a valid submission.
- `rejected`: Not accepted following review.
- `needs_information`: Additional information is required.

Report approval does not automatically establish that a physical drainage problem has been verified or resolved.

**ProblemSpot status**

- `open`: Recorded problem awaiting investigation.
- `under_investigation`: The problem is being investigated.
- `action_in_progress`: Corrective action is underway.
- `monitoring`: Follow-up observation is required.
- `resolved`: Sufficient evidence indicates that the problem has been addressed.
- `reopened`: The problem has returned or remains unresolved.

ProblemSpot status changes must follow authorised business rules and preserve relevant status history.

**Inspection status**

- `scheduled`: Inspection is planned.
- `in_progress`: Inspection has started.
- `completed`: Inspection has been completed.
- `cancelled`: Planned inspection was cancelled.

Inspection findings, evidence and corrective actions must be stored separately from inspection status.

**Lifecycle separation rules**

- Report moderation must not automatically mark a ProblemSpot as resolved.
- Report approval does not necessarily mean that a physical inspection has occurred.
- Inspection completion does not automatically establish that corrective work was successful.
- ProblemSpot resolution requires appropriate supporting evidence.
- Reopening a ProblemSpot must preserve its previous history.
- Important status transitions must be authorised and recorded in the audit history.

### 6.7 Lifecycle history and audit logging

CivicPulse must preserve the history of important report moderation
and ProblemSpot status transitions.

**ReportModerationEvent**

- Records each moderation decision or review-status transition.
- References the affected Report and the administrator responsible.
- Stores the previous and new review statuses.
- Records the reason for the decision where applicable.
- Preserves the time at which the decision occurred.
- Supports a chronological moderation history for each report.

**ProblemSpotStatusEvent**

- Records each authorised ProblemSpot status transition.
- References the affected ProblemSpot and the responsible actor.
- Stores the previous and new statuses.
- Records the reason for the transition.
- May reference supporting evidence where relevant.
- Preserves the time at which the transition occurred.

**AuditLog**

- Records important administrative and security-related operations.
- Identifies the actor, action, affected target and timestamp.
- Supports additional structured metadata where necessary.
- Must not store passwords, authentication tokens or unnecessary
  personal information.

**Consistency and integrity requirements**

- Lifecycle history records must not be silently overwritten during
  ordinary application operations.
- Report moderation history and ProblemSpot status history must remain
  independent.
- AuditLog provides a cross-system accountability record and does not
  replace the detailed lifecycle event records.
- A lifecycle transition and its corresponding audit entry must be
  committed atomically within the same database transaction.
- Historical records must be protected against unauthorised modification
  or deletion.
- Access to historical records must follow role-based permissions.
- Historical information must be retained according to an established
  data-retention policy.


## 7. Authentication and authorisation



### 7.1 Resident authentication



- Residents must register and authenticate before submitting reports.

- Passwords must be stored using Django's secure password hashing.

- JWT access and refresh tokens will support authenticated API requests.

- Token expiry and refresh behaviour must be defined during implementation.



### 7.2 Administrator access



- Administrative accounts must be provisioned through an authorised process.

- Public registration must not allow users to create administrator accounts.

- Administrator endpoints require explicit permission checks.



### 7.3 Public access



Unauthenticated visitors may access approved public map information and public-safe ProblemSpot details.



They must not access private resident information, unreviewed submissions or administrative functionality.

### 7.4 Role-based access control

CivicPulse will initially implement two authenticated roles: `resident` and `administrator`.

**Resident permissions**

- Submit new reports.
- View their own submitted reports and review statuses.
- Provide additional information when requested by a moderator.
- Access public-safe ProblemSpot information.
- Residents must not access another resident's private information or perform administrative operations.

**Administrator permissions**

- Review, approve or reject submitted reports.
- Request additional information from residents.
- Associate reports with existing ProblemSpots or create new ProblemSpots when appropriate.
- Manage authorised ProblemSpot status transitions.
- Create, update and manage inspection records.
- Perform authorised administrative operations.

Administrative access must be provisioned through an authorised process. Public registration must never grant administrator privileges.

**Authorisation principles**

- Apply deny-by-default access control.
- Enforce permissions on the backend for every protected API operation.
- Apply object-level ownership checks to resident resources.
- Do not rely on frontend visibility or client-side validation as security controls.
- Apply the principle of least privilege to administrative access.
- Restrict access to personal information to legitimate operational requirements.
- Record important administrative actions in the audit history.
- Public API responses must exclude private resident information and unreviewed submissions.

The initial two-role model may be extended with more granular administrative permissions if future operational requirements justify the additional complexity.

## 8. Report lifecycle and moderation



Proposed workflow:



```mermaid

flowchart TD

    A[Resident submits report] --> B[Report stored as pending]

    B --> C[Administrator reviews report]

    C --> D{Review decision}

    D -->|Approve| E[Verified report]

    D -->|Reject| F[Rejected report]

    E --> G[Associate with existing ProblemSpot]

    E --> H[Create new ProblemSpot if appropriate]

    G --> I[Update ProblemSpot history]

    H --> I

    I --> J[Public-safe information available]

```



A report must not be treated as verified simply because it was submitted by an authenticated resident.



The moderation process should consider:

- Report completeness.

- Location validity.

- Description relevance.

- Supporting evidence.

- Possible duplicates.

- Privacy and safety concerns.



Rejected reports must not appear as verified public problems.



## 9. ProblemSpot management



ProblemSpot is the central geographic concept of CivicPulse.



It represents a physical drainage-related problem location rather than an individual complaint.



The platform should support:

- Multiple reports associated with one ProblemSpot.

- Geographic location and problem category.

- Problem status.

- Report history.

- Inspection history.

- Recorded administrative actions.



A report-to-ProblemSpot association should be reviewable and correctable by authorised administrators.



## 10. Inspection and action tracking



Administrators should be able to record:

- Inspection date.

- Inspection findings.

- Observed condition.

- Action taken, if any.

- Responsible administrator.



Inspection records should remain part of the ProblemSpot history.



Recording an action does not independently prove that the physical problem has been permanently resolved.



## 11. API architecture



The frontend communicates with Django REST Framework through HTTP APIs.



Proposed initial endpoint structure:



| Endpoint | Purpose |

|---|---|

| `/api/v1/auth/register/` | Resident registration |

| `/api/v1/auth/login/` | Authentication |

| `/api/v1/auth/refresh/` | Refresh token |

| `/api/v1/reports/` | Submit and retrieve reports |

| `/api/v1/reports/{id}/` | Retrieve report details |

| `/api/v1/admin/reports/` | Administrative report review |

| `/api/v1/problem-spots/` | Public-safe ProblemSpot information |

| `/api/v1/admin/problem-spots/` | Administrative ProblemSpot management |

| `/api/v1/problem-spots/{id}/inspections/` | Inspection history |

| `/api/v1/admin/inspections/` | Create inspection records |



These are proposed API routes. Exact request and response schemas will be defined separately in the API specification.



## 12. Security and privacy



Security requirements include:



- HTTPS for deployed environments.

- Secure password hashing.

- Server-side validation.

- Authentication and permission enforcement.

- Restricted administrative endpoints.

- Environment-based secret management.

- Protection against unauthorised access to uploaded media.

- Rate limiting where appropriate.

- Audit logging for important administrative operations.



Privacy requirements include:



- Do not expose resident email addresses or private account details on the public map.

- Do not publish identifiable photographs without appropriate review and consent.

- Separate public-safe information from internal report information.

- Define location precision and data retention policies.

- Restrict access to sensitive records.



## 13. Media storage



Report photographs should be stored separately from the main relational database.



The database stores a controlled media reference and associated metadata.



The storage solution must support:

- Access control.

- File type and size validation.

- Safe file naming.

- Appropriate retention.

- Protection against unauthorised access.



The final storage provider will be selected during deployment planning.



## 14. Future AI integration



AI is outside the mandatory initial MVP implementation.



Possible future capabilities include:



- Duplicate report suggestions.

- Supporting photograph classification.

- Assistance with report categorisation.



AI outputs must be treated as suggestions, not authoritative verification decisions.



Human review, labelled datasets and measurable evaluation will be required before operational use.



The core reporting platform must function even when no AI service is available.



## 15. Development, testing and deployment



### 15.1 Development



- Git and GitHub for source control.

- Feature branches for isolated changes.

- Pull requests and code review.

- Environment variables for configuration.

- Docker for reproducible development and deployment where appropriate.



### 15.2 Testing



Backend:

- Django model tests.

- API tests.

- Authentication and permission tests.

- Geographic validation tests.

- Moderation workflow tests.



Frontend:

- Component tests.

- Form validation tests.

- Map interaction tests.

- End-to-end workflow tests.



### 15.2.1 Internationalisation testing

Testing must cover:

- Correct rendering of Sinhala, Tamil and English.
- Language selection and preference persistence.
- Supported browser-language detection and English fallback.
- Manual language switching.
- Localised form validation and error messages.
- Locale-aware date, time and number formatting.
- Store timestamps and numeric values in locale-independent canonical formats; apply locale-specific formatting only when displaying them.
- Preservation of original-language report content.
- Layout behaviour with longer translated text.
- Accessibility of language controls.
- Future right-to-left layout support.

Automated tests must not assume English is the only interface language.

### 15.3 Continuous integration



GitHub Actions will eventually automate:

- Dependency installation.

- Linting and formatting checks.

- Automated tests.

- Build validation.



### 15.4 Deployment



The production environment must provide:

- Frontend hosting.

- Backend hosting.

- PostgreSQL/PostGIS database.

- Controlled media storage.

- HTTPS.

- Secure environment configuration.

- Backups and monitoring.



Specific providers will be selected after evaluating cost, reliability, regional accessibility and deployment requirements.



## 16. Scalability and maintainability



The initial platform will use a modular monolithic backend.



This avoids premature microservice complexity while maintaining logical boundaries between accounts, reports, ProblemSpots, inspections and audit functionality.



Future services can be separated if actual usage and operational requirements justify that decision.



Spatial indexes, database query optimisation and pagination will support efficient geographic and administrative queries.



International expansion must use configurable country and regional
settings, language resources and deployment configuration rather than
country-specific branches of core business logic. Additional countries
and languages should be introduced incrementally after their local
requirements, translations and operational needs have been validated.

## 17. Architecture assumptions and unresolved decisions



The following remain open for further investigation:



1. Resident account verification method.

2. Exact administrator roles and permissions.

3. Media storage provider.

4. Public map location precision.

5. Report retention and deletion policies.

6. Geographic matching rules for ProblemSpot association.

7. Deployment provider and operating costs.

8. Backup and recovery strategy.

9. Municipal data integration, if access is granted.

10. Final API schemas and error-handling conventions.
11. Supported language catalogue and translation review process.
12. Country and regional configuration requirements.
13. Translation storage, review and retention policy, if translation
    assistance is introduced.



Municipal integration is not a prerequisite for the first working MVP.



## 18. Implementation sequence



1. Finalise architecture and data relationships.

2. Establish Django backend and PostgreSQL/PostGIS.

3. Implement resident authentication and permissions.

4. Implement report submission and validation.

5. Implement moderation workflow.

6. Implement ProblemSpot management.

7. Implement inspection and audit records.

8. Develop the Next.js frontend.

9. Integrate MapLibre and public map APIs.

10. Implement automated testing and deployment.



## 19. Architecture status



This is an initial proposed architecture.



It will be refined as requirements are validated, implementation constraints become clearer and stakeholder feedback becomes available.



**Guiding principle:** Build a reliable and privacy-conscious civic reporting system first. Introduce AI only when there is sufficient evidence that it can improve the system responsibly.
