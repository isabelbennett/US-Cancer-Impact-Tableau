# U.S. Cancer Impact | Tableau Dashboard

## Project Overview

An interactive healthcare analytics dashboard investigating cancer incidence and mortality in the United States from 1999 to 2021.

This project examines which cancer types contribute most significantly to the national disease burden and provides data-driven insights to support healthcare organizations, public health officials, and cancer research institutions.

Developed as part of a graduate-level Data Visualization course at the University of St. Thomas in June 2026.

## Project Objectives

- Identify the most commonly diagnosed cancers in the United States.
- Determine which cancer types account for the greatest number of deaths.
- Analyze historical trends in cancer incidence and mortality.
- Evaluate differences in mortality-to-incidence ratios across cancer types.
- Communicate actionable findings through interactive data visualizations.

## Tools & Technologies

- Tableau
- CDC WONDER
- Data Cleaning and Integration
- Exploratory Data Analysis
- Tableau Calculated Fields
- Level of Detail (LOD) Expressions
- Interactive Dashboard Development
- Healthcare Analytics

## Dataset

Data was obtained from the CDC United States Cancer Statistics database through CDC WONDER.

Two datasets were integrated:

- Cancer Incidence: 1999–2022
- Cancer Mortality: 1999–2021

The analysis was restricted to 1999–2021 to ensure consistent comparisons between both datasets.

Available attributes included:

- Cancer type
- Cancer site code
- Reporting year
- Number of diagnoses
- Number of deaths
- Population
- Age-adjusted rates

## Data Preparation

- Removed unnecessary fields and metadata.
- Examined inconsistencies in cancer naming conventions across datasets.
- Established relationships using cancer site codes and reporting year.
- Aligned reporting periods by excluding 2022 incidence records.
- Created calculated fields to evaluate disease burden.
- Validated aggregated incidence and mortality metrics.

## Dashboard Design

### 1. National Overview

The National Overview dashboard provides a high-level summary of cancer incidence and mortality across the United States.

Features include:

- Total cancer diagnoses and deaths
- Most commonly diagnosed cancer
- Leading cause of cancer-related deaths
- Ranked comparisons of cancer types by incidence and mortality
- National-level key performance indicators (KPIs)

![National Overview](visuals/national_overview.png)

### 2. Cancer Detail Explorer

The Cancer Detail Explorer enables users to investigate individual cancer types through interactive filtering and dynamic visualizations.

Features include:

- Interactive cancer type selection
- Historical incidence trends
- Historical mortality trends
- Cancer-specific performance indicators
- Mortality-to-incidence ratios

![Cancer Detail Explorer](visuals/detail_explorer.png)

## Technical Implementation

### Mortality-to-Incidence Ratio

Compares the number of reported cancer deaths with the number of diagnoses during the study period.

```tableau
SUM([Deaths]) / SUM([Count])
```

### Percentage of All Cancer Cases

Uses a FIXED Level of Detail (LOD) expression to calculate the proportion of total cancer diagnoses attributable to a selected cancer type.

```tableau
SUM([Count]) / SUM({ FIXED : SUM([Count]) })
```

These calculated fields support dynamic dashboard analysis and comparisons across cancer types.

## Key Findings

| Metric | Result |
|---|---:|
| Study Period | 1999–2021 |
| Total Cancer Diagnoses | 33+ million |
| Total Cancer Deaths | 11.5+ million |
| Breast Cancer Diagnoses | 5.2+ million |
| Lung and Bronchus Cancer Deaths | 3.5+ million |
| Lung Cancer Mortality-to-Incidence Ratio | 71.4% |
| Pancreatic Cancer Mortality-to-Incidence Ratio | 87.3% |

### Breast Cancer

Breast cancer recorded the highest number of diagnoses during the study period, highlighting the importance of continued screening and prevention initiatives.

### Lung and Bronchus Cancer

Lung and bronchus cancer accounted for the greatest number of cancer-related deaths, demonstrating that incidence alone does not fully capture disease burden.

### Pancreatic Cancer

Despite accounting for a relatively small proportion of cancer diagnoses, pancreatic cancer demonstrated a disproportionately high mortality burden.

### COVID-19 Pandemic

A noticeable decline in reported cancer diagnoses occurred in 2020, followed by an increase in 2021. This pattern is consistent with disruptions to cancer screening and diagnostic services during the COVID-19 pandemic.

## Stakeholder Recommendations

- Continue investing in screening and prevention programs for high-incidence cancers.
- Prioritize research, early detection, and treatment development for cancers with high mortality burdens.
- Maintain access to preventive healthcare services during public health emergencies.
- Evaluate incidence and mortality together when establishing public health priorities.

## Limitations

- The analysis is limited to historical data from 1999–2021.
- Aggregated national statistics may conceal demographic and geographic disparities.
- Mortality-to-incidence ratios compare aggregate death and diagnosis counts and should not be interpreted as individual mortality probabilities or survival rates.
- Observed relationships and historical trends do not necessarily establish causation.

## Repository Structure

```text
.
├── README.md
├── us_cancer_impact.twbx
└── visuals/
    ├── national_overview.png
    └── detail_explorer.png
```

## How to View the Dashboard

1. Download `us_cancer_impact.twbx` from this repository.
2. Open the packaged workbook using Tableau Desktop or Tableau Reader.
3. Navigate between the National Overview and Cancer Detail Explorer dashboards.
4. Use the interactive controls to explore individual cancer types and historical trends.

The packaged Tableau workbook contains the embedded data extract required for the visualizations.

## Skills Demonstrated

- Business intelligence
- Healthcare data analytics
- Data integration and transformation
- Exploratory data analysis
- KPI development
- Tableau calculated fields
- Level of Detail expressions
- Interactive dashboard design
- Data storytelling
- Stakeholder communication

## Data Sources

- [CDC WONDER](https://wonder.cdc.gov/)
- [United States Cancer Statistics](https://www.cdc.gov/united-states-cancer-statistics/)

## Author

**Isabel Bennett**

M.S. Data Science | University of St. Thomas

B.A. Computer Science | Gustavus Adolphus College
