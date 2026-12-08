# TRIBAL-SAFE
### Habitation-Level Disaster Decision-Support Prototype

TRIBAL-SAFE is a front-end demonstration of a habitation-centric disaster decision-support concept. It presents illustrative information about hazard exposure, community vulnerability, accessibility constraints, and historical observations to help explain why a habitation may need further assessment.

> **Prototype notice:** This project uses fictional, illustrative sample data and a stylized SVG map. It is not an operational GIS, live monitoring system, or disaster-prediction service. It does not make automatic relocation or government decisions.

## Features
- Interactive selection of five illustrative habitations
- Dynamic habitation insight panel
- Explanations of hazard, vulnerability, historical indicators, and accessibility constraints
- Illustrative population and vulnerable-household information
- Historical-observation comparison
- Data-confidence notes
- Recommended prompts for further field assessment
- Human-in-the-loop decision pathway

## Technology
- HTML5
- CSS3
- Vanilla JavaScript
- Inline SVG for the illustrative map and markers

This uploaded version is a standalone HTML/CSS/JavaScript prototype. It does not currently contain a React/Vite application, backend, database, live GIS layers, or trained AI/ML model.

## Run locally
No package installation or build step is required.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Select the habitation markers on the map to view the corresponding illustrative information.

## Project structure
```text
tribal-safe/
├── index.html
├── README.md
└── .gitignore
```

## Future scope
- Integrate verified and appropriately authorized geospatial datasets
- Add real GIS processing and spatial database support
- Evaluate suitable hazard-analysis and machine-learning methods
- Add model explainability and data-quality validation
- Validate outputs with historical records and domain experts
- Support field assessment and relocation-suitability review

These are proposed enhancements, not features implemented in this prototype.

## Project context
- **Project:** TRIBAL-SAFE
- **SIH Problem Statement:** SIH26191
- **Domain:** Disaster Management
- **Category:** Software

## Responsible use
The sample settlement names, population figures, distances, observations, and map features are illustrative only. They must not be interpreted as real-world geographic or community data. Any operational use would require verified data, expert review, and authorization from relevant authorities.
