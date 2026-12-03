**Limited English Proficiency and Neurological Hospitalization in New York**

Analysis code for my research poster.

**Question:** Does county-level limited English proficiency (LEP) correlate with neurological hospitalization rates across New York counties?

**Methods**
- Filtered 2021 SPARCS inpatient discharge data to 54 neurology-related CCSR diagnosis categories and aggregated by hospital county
- Standardized county names to merge with CDC LEP data and US Census population estimates
- Normalized hospitalization and LEP rates per 100,000 residents
- Pearson correlation across 46 counties, with a scatter plot, regression line, and 95% confidence interval

**Tools:** Python (pandas, SciPy, matplotlib), Deepnote

**Data sources (public):**
- NY State Dept. of Health, Hospital Inpatient Discharges (SPARCS De-Identified), 2021: health.data.ny.gov
- CDC Environmental Public Health Tracking Network, Percent of Population ≥5 Speaking English Less Than "Very Well," 2021
- US Census Bureau, County Population Estimates 2021
