# Task 2 - Time Series Breakdown of Retail Sales

## Objective
Analyze Walmart-style retail sales data across multiple stores and departments to identify trends, seasonal patterns, and the impact of holidays on sales.

## Approach
- Loaded and merged 4 datasets:  
  - `train_walmart.csv` (weekly sales data)  
  - `features.csv` (external features such as CPI, unemployment)  
  - `stores.csv` (store type and size)  
  - `test_walmart.csv` (future prediction periods)  
- Cleaned data:
  - Handled missing values using median imputation for numeric columns and mode for categorical columns.
  - Resolved duplicate `IsHoliday` columns from merges.
- Conducted EDA:
  - Plotted overall weekly and monthly sales trends.
  - Analyzed store-level and department-level sales performance.
  - Examined holiday vs. non-holiday sales distributions.
  - Identified seasonal patterns using time series decomposition.
- Generated visualizations with **matplotlib** and **seaborn** for trends, comparisons, and distributions.

## Results & Insights
- Sales showed clear seasonal peaks, especially during holiday weeks.
- Certain stores and departments consistently outperformed others.
- Holiday weeks had higher average and median sales compared to regular weeks.
- Time series decomposition revealed yearly seasonality and underlying growth trends.
