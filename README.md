# IDX Exchange Real Estate Market Analysis

This project collects, cleans, enriches, and analyzes California MLS data for active residential listings and closed residential sales from January 2024 to August 2026. The analysis covers market trends, pricing, property characteristics, school districts, mortgage rates, and outliers.

## Project Outputs

### Dashboards

- [Market Analysis](https://public.tableau.com:9443/views/2024-2026RealEstateMarketAnalysis/MarketAnalysis?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
- [Competitive Analysis](https://public.tableau.com:9443/views/competitive_analysis_17960303458160/CompetitiveAnalysis?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

### Sample Market Intelligence Report - Orange County

- `Orange_County_Market_Report.pdf` in the repository

## Repository Structure

```text
.
|-- crmls_listed.py                 # Download monthly active/listing data
|-- crmls_sold.py                   # Download monthly closed/sold data
|-- eda.ipynb                       # Exploratory data analysis
|-- Orange_County_Market_Report.pdf # Market intelligence report
|-- data/
|   |-- raw/                        # Monthly source CSV files and school district GeoJSON
|   |-- processed/                  # Cleaned, merged, engineered, and outlier-flagged datasets
|   `-- processing_files/
|       |-- aggregation.ipynb       # Combine monthly listing and sales datasets
|       |-- cleaning.ipynb          # Clean values and standardize data types
|       |-- merge.ipynb             # Merge FRED mortgage-rate data
|       |-- feature_engineering.ipynb # Create metrics and map school districts
|       `-- outliers.ipynb          # Identify and handle outliers
`-- README.md
```

## Data Pipeline

1. **Extract**
   - Records directly pulled from the CoreLogic Trestle API.
   - Output files are written as monthly CSV files.

2. **Aggregate**
   - `aggregation.ipynb` combines monthly listing and sold datasets.

3. **Explore**
   - `eda.ipynb` provides descriptive statistics and initial visual analysis.
   - Filters out feature columns based on initial exploratory results and keeps only Residential properties.

4. **Merge**
   - `merge.ipynb` combines MLS observations with mortgage-rate data from FRED.

5. **Clean**
   - `cleaning.ipynb` standardizes column types, removes or corrects invalid values, and creates analysis-ready residential datasets.

6. **Engineer Features**
   - `feature_engineering.ipynb` creates derived measures and uses `CASchoolDistricts.geojson` to associate properties with school districts.

7. **Analyze Outliers**
   - `outliers.ipynb` calculates outlier ranges, flags unusual observations, and compares summary statistics.

## Data Sources

- CoreLogic Trestle / CRMLS property data
- FRED mortgage-rate data
- California school district boundaries in GeoJSON format

Records may include prices, dates, location fields, living area, lot size, bedrooms and bathrooms, days on market, school districts, and agent or office information.

*Data is not available to the public.


### Process and analyze data

Notebooks are run in this order:

1. `data/processing_files/aggregation.ipynb`
2. `eda.ipynb`
3. `data/processing_files/merge.ipynb`
4. `data/processing_files/cleaning.ipynb`
5. `data/processing_files/feature_engineering.ipynb`
6. `data/processing_files/outliers.ipynb`

## Acknowledgement

Project completed in the Data Analyst Internship track with IDX Exchange. Thank you for the opportunity.
