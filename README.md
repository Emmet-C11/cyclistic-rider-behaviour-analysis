# Cyclistic | Rider Behaviour Analysis

## Project Overview

An end-to-end data analytics case study examining 6,294,259 bike-share rides between November 2025 and October 2026 to identify behavioural differences between casual riders and annual members.

The project was developed as part of my Google Data Analytics portfolio, combining Python-based data processing, exploratory analysis, data visualisation and business recommendations.

## Interactive Dashboard

[View the interactive Tableau dashboard](https://public.tableau.com/app/profile/emmet.carlie/viz/CyclisticRiderBehaviourAnalysis_17957654291010/Dashboard1)

## Business Problem

How do casual riders and annual members use Cyclistic differently, and how can these behavioural insights inform membership conversion strategies?

## Tools and Technologies

- Python
- Pandas
- Google Colab
- Jupyter Notebook
- Tableau Public
- GitHub

## Methodology

1. Automated collection of 12 monthly bike-share datasets.
2. Consolidated datasets into a unified analytical dataset.
3. Investigated data quality, duplicate records and inconsistencies.
4. Cleaned and transformed data for analysis.
5. Analysed ride duration, hourly activity, daily patterns and seasonality.
6. Exported aggregated datasets for Tableau visualisation.
7. Developed an interactive dashboard and business recommendations.

## Technical Challenges

The project required handling millions of records, investigating inconsistencies in source-file labelling and validating data before aggregation.

These challenges highlighted the importance of checking source data rather than assuming that file names and dataset structures are reliable.

## Key Findings

| Metric | Casual Riders | Annual Members |
|---|---:|---:|
| Total rides | 2,239,329 | 4,054,930 |
| Average ride duration | 20.12 min | 12.27 min |
| Median ride duration | 10.73 min | 8.50 min |
| Weekend ride share | 37.75% | 23.72% |

- Annual members accounted for 64.4% of all rides.
- Casual riders took approximately 64% longer rides on average.
- Member activity peaked around 8 AM and 5 PM, suggesting commuter-oriented usage.
- Casual riders demonstrated stronger relative weekend activity, suggesting recreational usage.
- Both rider groups exhibited strong seasonal patterns, with peak activity during summer.

## Business Recommendation

Cyclistic should consider targeting casual riders with membership conversion campaigns during weekends and peak summer months, emphasising the benefits of annual membership.

## Limitations

- Ride timing and duration suggest potential usage patterns but do not establish individual rider motivations.
- Ride counts do not necessarily represent unique individuals.
- Unusually long rides were retained in the analysis and may influence average ride duration.

## Project Files

[Python analysis notebook](Cyclistic_Rider_Behaviour_Analysis.ipynb)

The notebook documents the data collection, cleaning, transformation, analysis and export processes.

## Author

Emmet Carlie

Admitted South African Attorney | Data Analytics | Legal Technology

This project demonstrates my interest in combining structured analytical thinking, technology and evidence-based problem-solving to address business challenges.
