# CivicPulse AI

### CivicPulse — Drain Watch for Negombo

**See problems earlier. Understand risks better. Build safer communities.**

CivicPulse AI is an independent software engineering project focused on developing a community-powered geospatial platform for identifying, documenting and tracking recurring urban drainage problems and localized street waterlogging.

The initial pilot focus is Negombo, Sri Lanka.

> Project status: Phase 01 — Research & Product Discovery

## The Problem

Recurring drainage blockages and localized street waterlogging can affect communities. Reports, photographs and geographical observations may be scattered across different sources.

CivicPulse aims to organize these observations into location-based records, helping identify recurring problem areas and track their history.

This problem statement is currently a research hypothesis and will be validated during project discovery.

## Initial Product — Drain Watch

The first version focuses on:

- Blocked drains
- Localized street waterlogging
- Community incident reporting
- Photographic evidence
- GPS and manually selected locations
- Interactive geospatial mapping
- Recurring problem-location history
- Human verification and transparent prioritization
- Inspection and resolution tracking

## Development Roadmap

| Stage | Focus | Status |
|---|---|---|
| 01 | Research & Product Discovery | In progress |
| 02 | Reporting & Interactive Mapping | Planned |
| 03 | Location History & Prioritization | Planned |
| 04 | AI-assisted Analysis | Planned |

## Proposed Technology Stack

- Backend: Python, Django, Django REST Framework
- Database: PostgreSQL, PostGIS
- Frontend: Next.js, TypeScript
- Mapping: MapLibre GL JS
- AI: PyTorch, OpenCV, scikit-learn
- Future background processing: Celery, Redis
- Development tools: Git, GitHub, Docker

Technology choices will be refined as research and implementation progress.

## Project Structure

```text
civicpulse-ai/
├── docs/
│   ├── product/
│   ├── architecture/
│   └── research/
├── research/
│   ├── problem-validation/
│   ├── existing-solutions/
│   ├── datasets/
│   └── experiments/
└── .github/
    └── ISSUE_TEMPLATE/
```

## Core Principles

- Evidence before claims
- Privacy and security by design
- Human verification
- Explainable AI
- Modular and maintainable architecture
- Testing and reproducibility
- Real-world impact

## Development Approach

CivicPulse AI is being developed independently, with an initial research and validation phase before full implementation.

AI features will be introduced only when sufficient suitable data and evaluation methods are available.

## Founder & Lead Developer

An independent project developed by a Computer Science undergraduate at the University of Jaffna, Sri Lanka.

---

**CivicPulse AI — Building technology for safer, better-informed communities.**