# AAL Sales Analysis – Q4 2020

## Project Overview

This project analyzes **Q4 2020 (October–December) sales data** for **AAL**, a well-known Australian clothing brand with branches across multiple states serving all age groups (Kids, Women, Men, and Seniors).

The goal is to help the CEO and Head of Sales & Marketing make data-driven business decisions through comprehensive sales analysis and visualization.

## Dataset

**File:** `AusApparalSales4thQrt2020.csv`

- **Date Range:** October 1 – December 31, 2020
- **Geographic Coverage:** 6 Australian states (WA, NT, SA, VIC, QLD, NSW, TAS)
- **Demographic Groups:** Kids, Women, Men, Seniors
- **Time Periods:** Morning, Afternoon, Evening
- **Metrics:** Units sold and Sales revenue (AUD)

## Libraries & Technologies

- **Data Processing:** pandas, numpy
- **Visualization:** matplotlib, seaborn
- **Machine Learning:** scikit-learn (MinMaxScaler for data normalization)
- **Environment:** Jupyter Notebook

## Project Structure

The analysis follows a 4-step methodology:

1. **Data Wrangling**
   - Load and inspect the dataset
   - Check for missing values and duplicates
   - Clean whitespace and parse dates
   - Apply Min-Max normalization for fair comparison

2. **Data Analysis**
   - Calculate descriptive statistics (mean, median, mode, std dev)
   - Identify highest and lowest performing states and groups
   - Generate weekly, monthly, and quarterly sales reports
   - GroupBy analysis for chunked data insights

3. **Data Visualization**
   - State-wise and group-wise sales bar charts
   - Box plots showing sales distribution
   - Weekly sales trend analysis
   - State vs. Group heatmap
   - Time-of-day sales comparison

4. **Conclusions & Recommendations**
   - Key performance indicators by state and demographic
   - Seasonal trends and peak sales periods
   - Strategic recommendations for regional and group-specific growth

## Key Findings

| Metric | Result |
|--------|--------|
| **Top Performing State** | Victoria (VIC) – highest Q4 revenue |
| **2nd Best State** | New South Wales (NSW) |
| **Lowest States** | WA, NT, TAS |
| **Top Demographic Group** | Men (all groups perform similarly) |
| **Peak Sales Month** | December (holiday season effect) |
| **Time-of-Day Pattern** | Sales distributed evenly across all periods |
| **Total Q4 Revenue** | Combined sales across all states and groups |

## Key Recommendations

✅ **High-Performing States:** Continue aggressive marketing and expand premium product lines  
⚠️ **Low-Performing States:** Launch targeted promotions and investigate brand awareness gaps  
🎯 **Demographic Strategy:** Implement loyalty programs for Seniors segment; uniform appeal to other groups  
⏰ **Seasonal Planning:** Begin December marketing by mid-November; leverage Black Friday in November  
📱 **Omnichannel:** Evening sales are strong – no dead time; consider personalized campaigns per group

## How to Run

1. Place `AusApparalSales4thQrt2020.csv` in the project directory
2. Open `aal_simplified.ipynb` in Jupyter Notebook
3. Execute all cells sequentially to reproduce the analysis and visualizations

## Author Notes

This is a beginner-friendly data analysis project demonstrating essential skills in data cleaning, exploratory data analysis (EDA), statistical reporting, and business intelligence visualization.
