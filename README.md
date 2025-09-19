# LA Wildfire 2025 Research Dataset

## Overview

This repository contains the research dataset for the study titled **"Integrating Earth Observation Data into Tri-Environmental Evaluation of Wildfire Impacts: A Case Study of the 2025 Los Angeles Wildfire"**.

The study develops and applies a tri-environmental framework—encompassing natural, built, and social dimensions—to assess the impacts of the January 2025 Los Angeles wildfire in Eaton and Palisades areas.

## Research Summary

### Key Findings
- **Economic Exposure**: Approximately US$ 4.86 billion in potential economic exposure
- **Temporal Patterns**: Early ecological and infrastructural damage concentrated in Palisades, with delayed but severe social and economic disruptions in Eaton
- **Spatial Distribution**: Wildfire risks vary significantly across space, time, and community profiles

### Methodology
The research combines:
- Daily fire detections from VIIRS satellite imagery
- OpenStreetMap infrastructure data  
- High-resolution dasymetric population models

This integration enables wildfire progression reconstruction at fine spatial and temporal resolution.

## Dataset Structure

```
LA_Wildfire2025/
├── LA_Wildfire_Data/           # Main research data directory
│   ├── EATON.xlsx             # Eaton area analysis results
│   ├── PDS.xlsx               # Palisades area analysis results
│   ├── Result.xlsx            # Comprehensive analysis results
│   ├── pop_EATON.CSV          # Eaton population demographics
│   └── pop_PDS.CSV            # Palisades population demographics
├── key_result.png             # Key research findings visualization
├── study_area.png             # Study area map and location
└── workflow.png               # Research methodology workflow
```

## Data Files Description

### Excel Files (`.xlsx`)
- **EATON.xlsx**: Detailed analysis results for the Eaton study area
- **PDS.xlsx**: Detailed analysis results for the Palisades study area  
- **Result.xlsx**: Comprehensive analysis combining both study areas

### Population Data (`.CSV`)
- **pop_EATON.CSV**: Demographic data for Eaton area including:
  - Total population by age groups
  - Racial composition
  - Hispanic/Latino demographics
  - Housing units
  - Citizenship status

- **pop_PDS.CSV**: Demographic data for Palisades area with the same structure as Eaton data

### Visualization Files (`.png`)

#### Study Area Map
![Study Area](study_area.png)
*Figure 1: Geographic extent of the study areas (Eaton and Palisades)*

#### Research Methodology Workflow
![Workflow](workflow.png)
*Figure 2: Tri-environmental framework methodology diagram*

#### Key Research Findings
![Key Results](key_result.png)
*Figure 3: Visualization of key research findings and impact assessments*

## Research Framework

The tri-environmental evaluation framework encompasses:

1. **Natural Environment**: Fire progression, ecological impacts, vegetation damage
2. **Built Environment**: Infrastructure exposure, property damage, economic losses
3. **Social Environment**: Population demographics, vulnerability assessment, community impacts

## Applications

This framework offers a replicable methodology for:
- Real-time disaster risk evaluation
- Urban planning and resilience building
- Integration of earth observation and open geospatial data
- Tailored and equitable wildfire management strategies

## Data Usage

This dataset supports research in:
- Wildfire impact assessment
- Multi-dimensional environmental evaluation
- Satellite imagery integration
- Population vulnerability analysis
- Economic exposure modeling

## Citation

If you use this dataset in your research, please cite the corresponding publication:

> "Integrating Earth Observation Data into Tri-Environmental Evaluation of Wildfire Impacts: A Case Study of the 2025 Los Angeles Wildfire"

## Contact

For questions about this dataset or the research methodology, please contact the research team.

---

*This dataset represents a comprehensive analysis of wildfire impacts using an innovative tri-environmental framework, demonstrating the potential for integrating multiple data sources for enhanced disaster risk assessment and management.*
