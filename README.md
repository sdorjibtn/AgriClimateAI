# AgriClimateAI

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
![Status](https://img.shields.io/badge/status-prototype-orange)

A climate-smart agriculture platform that combines:

- AI agricultural advisory
- Climate intelligence and forecasting
- Crop suitability assessment
- Climate risk analysis
- GIS and spatial decision support

## Vision

To help farmers, extension officers, researchers and policymakers make climate-informed agricultural decisions.

## Core components

### AI Advisor
- Agricultural chatbot
- Crop management advice
- Pest and disease guidance

### Climate Engine
- Historical climate analysis
- Climate projections
- Drought and heat risk indicators

### Crop Engine
- Crop suitability assessment
- Yield and risk analysis

### Risk Engine
- Climate risk mapping
- Extreme event analysis

## Development roadmap

| Version | Milestone |
|---|---|
| v1 | AI agricultural advisor |
| v2 | Climate dashboard |
| v3 | Climate risk indicators |
| v4 | Future climate projections |
| v5 | Crop suitability modelling |
| v6 | Farm-level decision support |

## Repository structure

```
AgriClimateAI/
├── app/            # FastAPI backend
├── frontend/       # Web interface
├── docs/           # Documentation
├── requirements.txt
└── README.md
```

## Getting started

```bash
git clone https://github.com/sdorjibtn/AgriClimateAI.git
cd AgriClimateAI
pip install -r requirements.txt
```

The AI advisor calls the OpenAI API, so set your API key as an environment variable before running the backend (never commit it to the repository).

## Citation

If you use this software, please cite it using the "Cite this repository" button on GitHub (see `CITATION.cff`).
