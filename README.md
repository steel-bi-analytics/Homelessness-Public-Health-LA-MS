# Homelessness & Public Health | Louisiana & Mississippi

**STEEL ANALYTICS | Business Intelligence, Data Engineering & Data Integrity**

An end-to-end, multi-source analytics project examining homelessness, housing capacity, demographics, public health, and community resources across six selected Continuum of Care (CoC) regions in Louisiana and Mississippi from 2007–2024.

The project integrates historical federal and state datasets through data extraction, transformation, modeling, validation, workflow orchestration, statistical analysis, and business intelligence reporting.

## Project Overview

This analysis was developed to explore:

- Homelessness trends across Louisiana and Mississippi
- Sheltered, unsheltered, and chronic homelessness
- Demographic patterns across six selected CoC regions
- Housing capacity and housing assistance programs
- Healthcare access, chronic disease, and behavioral health
- Opioid prescribing, naloxone availability, and overdose mortality
- Geographic availability of community resources and support services

## Dashboards & Reports

### Tableau

Interactive executive dashboard combining homelessness, housing, demographics, geographic analysis, and public-health indicators.

[View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/p.g8118/viz/HomelessnessBetweenLouisianaMississippi/HomelessnessPublicHealth)

[View Tableau PDF Report](Tableau_Homelessness_Public_Health_Report.pdf)

### Microsoft Power BI

Analytical report covering homelessness trends, demographics, housing resources, health indicators, community resources, methodology, and conclusions.

[View Power BI PDF Report](PowerBI_Homelessness_Public_Health_Report.pdf)

### IBM Cognos Analytics

Beyond Homelessness: an analytical dashboard examining the opioid crisis, chronic disease, behavioral health, healthcare access, and regional disparities.

[View Cognos Dashboard](STEEL%20ANALYTICS%20_%20Beyond%20Homelessness%20_Cognos%20Dashboard.pdf)

### Google Looker Studio

Data integrity and validation reporting documenting the reliability and quality of the analytical pipeline.

[View Data Integrity & Validation Report](STEEL_ANALYTICS___Data_Integrity_%26_Validation_Data_Studio.pdf)

## Data Engineering & Validation

A custom 17-tool Python framework supports historical data extraction, source verification, standardization, transformation, and validation.

The framework addresses:

- Historical CDC fixed-width record structures
- Year-specific field positions and variable definitions
- BRFSS survey data extraction
- NVSS mortality data extraction
- Schema and data completeness verification
- Duplicate and missing-value detection
- Benchmark comparisons
- Cross-dataset reconciliation

### Tool17 Standalone Validation

| Validation Area | Result |
|---|---:|
| BRFSS extract records | 144 |
| NVSS extract records | 126 |
| Validation checks performed | 23 |
| Validation checks passed | 23 |
| Validation checks failed | 0 |

[View Standalone Validation Report](Tool17_Standalone_Validation_Report.csv)

### DuckDB Database Validation

The three standardized master datasets were imported into DuckDB staging tables for independent verification.

| Dataset | Records |
|---|---:|
| Health Master | 360 |
| Homelessness Master | 108 |
| Resources Master | 158 |
| Total | 626 |

Read-only database checks confirmed record counts, confidential address masking, and the absence of C-drive paths in the inspected table values.

### Apache Airflow Orchestration

Apache Airflow orchestrates independent dataset integrity checks and consolidates the results.

- Health dataset validation
- Homelessness dataset validation
- Resources dataset validation
- Consolidated validation results

All four tasks completed successfully in the documented execution.

[View Airflow Execution Log](Steel_Analytics_Airflow_Integrity_Run_2026-12-18.log)

![Apache Airflow DAG Successful Execution](Steel_Analytics_Airflow_DAG_v2_Success.png)

## Key Findings

- Homelessness patterns varied substantially across years and regions.
- The 2024 Tableau dashboard reports 2,264 overall homeless PIT observations across the selected regions.
- Uninsured adult rates showed a moderate positive association with chronic homelessness (Pearson r ≈ +0.47).
- Unsheltered homelessness remained a significant challenge across multiple regions.
- Housing capacity generally increased over time, although availability and distribution varied by region.
- Public-health indicators demonstrated meaningful differences between Louisiana and Mississippi.
- Community resource availability varied geographically.

## Geographic Privacy & Data Governance

The resources dataset contains 158 records across 36 cities, including 14 programs with confidential addresses.

- Confidential facility addresses are masked.
- Confidential address ZIP codes are withheld.
- Latitude and longitude are designated as city-level geographic references, not facility-level geocodes.
- Shared coordinate pairs do not independently establish geographic accuracy.
- Only verified, non-sensitive geographic reference points should be published.
- Original source records are preserved for internal traceability and audit purposes.
- Internal system paths are redacted from public validation evidence.

## Analytical Workflow

Source Acquisition → Extraction → Harmonization → Transformation → Data Modeling → Validation → Orchestration → Statistical Analysis → BI Reporting

## Tools & Technologies

| Discipline | Technologies |
|---|---|
| Business Intelligence | Power BI, Tableau, IBM Cognos Analytics, Looker Studio |
| Data Engineering | Python, SQL |
| Database Systems | DuckDB, MySQL, IBM Db2 |
| Data Preparation | Microsoft Excel, Power Query |
| Data Modeling | DAX, Relational Data Modeling |
| Workflow Orchestration | Apache Airflow |
| Statistical Analysis | Pearson Correlation |
| Development | Visual Studio Code, Jupyter |
| Version Control | Git, GitHub |
| Dataset Publication | Kaggle |

## Published Datasets

Standardized master datasets are available through Kaggle for independent analysis and further research.

[Access Homelessness & Public Health Datasets on Kaggle](https://www.kaggle.com/datasets/dataanalystpg/homelessness-and-public-health-20072024)

## Data Sources

- U.S. Department of Housing and Urban Development (HUD)
- Point-in-Time (PIT) and Housing Inventory Count (HIC)
- Homeless Management Information System (HMIS)
- Centers for Disease Control and Prevention (CDC)
- National Center for Health Statistics (NCHS)
- Behavioral Risk Factor Surveillance System (BRFSS)
- National Vital Statistics System (NVSS)
- CDC PLACES
- U.S. Census Bureau
- Louisiana and Mississippi public-health sources

## Interpretation Notes

- Multi-year homelessness totals represent sums of annual Point-in-Time snapshots, not unique individuals.
- Demographic categories may overlap and should not be added indiscriminately.
- Measure availability varies by year and source.
- Missing or unavailable values are distinguished from zero.
- Statistical correlation does not establish causation.

## Portfolio Purpose

This project demonstrates the integration of business intelligence, data engineering, database validation, workflow orchestration, geographic privacy, data governance, and evidence-based analytical reporting.

STEEL ANALYTICS is committed to data integrity, transparency, accountability, and responsible analysis that serves the public.
