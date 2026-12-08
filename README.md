# TRIBAL-SAFE
### GIS-Assisted, Habitation-Level Disaster Decision Support

**TRIBAL-SAFE** is a software prototype designed to support disaster preparedness and planning for vulnerable habitations. It brings together hazard exposure, community vulnerability, accessibility constraints, and historical evidence into a habitation-focused decision-support interface.

The goal is to help decision-makers understand **which habitations may need attention, why they need attention, and what should be assessed next.**

> This project supports government authorities and domain experts. It does not replace professional assessment or make automatic relocation decisions.

## Problem Statement

Disaster-related information is often distributed across different data sources. Understanding how hazards, population vulnerability, and accessibility constraints affect individual habitations can be challenging.

TRIBAL-SAFE explores a habitation-centric approach to bringing these different dimensions together.

## Key Features

- Interactive habitation selection interface
- Habitation-level priority attention indicators
- Explanation of factors contributing to priority
- Community vulnerability information
- Accessibility and access-burden insights
- Historical change and data-confidence sections
- Recommended next-assessment information

## Technology Stack

| Area | Technology |
|---|---|
| Frontend | React |
| Development Tool | Vite |
| Future Spatial Database | PostgreSQL + PostGIS |
| Proposed ML Approach | Random Forest |
| Proposed Explainability | SHAP |

## Current Implementation Status

The current version is an interactive frontend prototype.

**Implemented**
- React-based user interface
- Interactive sample habitation markers
- Dynamic habitation insight panel
- Illustrative priority and evidence information

**Planned Enhancements**
- Integration of verified geospatial and government datasets
- Real GIS processing and spatial database integration
- AI/ML-based analysis and explainability
- Data validation and model evaluation
- Field-assessment and relocation-planning support

**Data transparency:** The current prototype uses fictional, illustrative sample data. It is not a live disaster monitoring or prediction system. The proposed AI/ML components have not yet been implemented or trained.

## System Workflow

1. Collect and validate relevant data.
2. Integrate spatial and non-spatial information.
3. Analyse hazard exposure, vulnerability, and accessibility.
4. Generate explainable habitation-level insights.
5. Support expert review and further field assessment.

## Project Objective

To explore how GIS and AI-assisted analysis can make disaster-related information more understandable and actionable at the habitation level.

## Future Scope

- Verified district-level data integration
- GIS-based hazard and accessibility analysis
- Explainable machine-learning models
- Historical disaster validation
- Relocation-site suitability assessment
- Scalable decision-support dashboard

## Project Details

- **Project:** TRIBAL-SAFE
- **Problem Statement:** SIH26191
- **Domain:** Disaster Management
- **Category:** Software

---

*TRIBAL-SAFE is a decision-support prototype developed for academic and innovation purposes. Its outputs require verification by relevant authorities and domain experts.*
