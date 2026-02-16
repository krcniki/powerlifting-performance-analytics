# Powerlifting Performance Analytics

An end-to-end data project analyzing 1M+ athlete records from the OpenPowerlifting database.

## Technical Stack
- **Python (Pandas):** ETL process, filtering 3M+ rows down to 1M SBD-specific records.
- **Tableau:** Interactive data visualization and regression analysis.
- **Git:** Version control and project management.

## Key Insights
- **Peak Performance:** Statistical analysis shows the average total weight lifted peaks between ages 27 and 32.
- **Bodyweight Correlation:** Performed regression analysis on Bodyweight vs. Total KG. 
  - Linear Model ($R^2 = 0.37$) outperformed Exponential ($R^2 = 0.359$), indicating a consistent, though high-variance, relationship.