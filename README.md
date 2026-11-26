# Retail Sales Analysis | Microsoft Excel

## Project Overview

This project presents an end-to-end retail sales analysis of Maven Roasters, a coffee shop chain operating across three locations in New York City.

Using Microsoft Excel, raw transactional data was transformed into an interactive business intelligence dashboard to evaluate revenue performance, customer purchasing behaviour, product demand and operational trends.

The analysis provides actionable insights to support commercial decision-making, resource allocation, inventory management and operational efficiency.

## Dashboard Preview

![Retail Sales Analysis Dashboard](Dashboard%20Preview.png)

## Business Problem

Maven Roasters requires a clearer understanding of its sales performance and customer purchasing patterns across its three locations.

The business needs to identify peak trading periods, understand product demand and monitor revenue trends to make informed decisions regarding staffing, inventory and sales strategies.

## Business Objectives

- Evaluate monthly revenue performance and growth trends.
- Identify peak and off-peak trading periods.
- Analyse customer purchasing behaviour.
- Evaluate product and category performance.
- Enable location-specific performance analysis.
- Identify opportunities to improve operational efficiency.
- Translate analytical findings into actionable business recommendations.

## Tools and Technologies

| Tool / Technique | Application |
|---|---|
| Microsoft Excel | Data preparation, analysis and dashboard development |
| Excel Formulas | Revenue calculations and derived analytical fields |
| PivotTables | Data aggregation and multidimensional analysis |
| PivotCharts | Visualisation of sales and transaction trends |
| Slicers | Interactive store location filtering |
| Exploratory Data Analysis | Identification of patterns and business trends |
| Dashboard Design | Presentation of business performance information |

## Dataset Overview

| Attribute | Description |
|---|---|
| Data Source | Maven Analytics |
| Industry | Retail / Food and Beverage |
| Reporting Period | January – June 2023 |
| Geographic Coverage | New York City, United States |
| Number of Locations | 3 |
| Data Granularity | Transaction-level records |

### Store Locations

- Astoria
- Hell's Kitchen
- Lower Manhattan

### Key Data Fields

| Field | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Transaction Date | Date of purchase |
| Transaction Time | Time of purchase |
| Transaction Quantity | Quantity of products purchased |
| Unit Price | Price per product |
| Store Location | Location where the transaction occurred |
| Product Category | Broad product classification |
| Product Type | Specific product classification |
| Product Detail | Individual product description |

## Analytical Methodology

### 1. Data Profiling and Preparation

- Reviewed the structure and characteristics of the transactional dataset.
- Examined the reporting period, store locations and product classifications.
- Prepared the data for aggregation and exploratory analysis.
- Created calculated fields to support time-based and revenue analysis.

### 2. Feature Engineering

Additional analytical fields were derived from the original dataset to enable deeper business analysis.

| Calculated Field | Calculation Logic | Business Purpose |
|---|---|---|
| Revenue | Unit Price × Transaction Quantity | Measure sales revenue |
| Month | Extract month from transaction date | Analyse monthly trends |
| Day of Week | Extract weekday from transaction date | Identify busiest trading days |
| Hour | Extract hour from transaction time | Identify peak trading periods |

### 3. Exploratory Data Analysis

Excel PivotTables were used to aggregate and analyse transactional data across multiple business dimensions:

- Revenue by month.
- Transactions by day of the week.
- Transactions by hour of the day.
- Transactions by product category.
- Revenue and transaction volume by product type.

This approach enabled the identification of sales patterns, customer demand and operational trends.

### 4. Dashboard Development

An interactive Excel dashboard was developed to consolidate the analytical findings into a single reporting interface.

The dashboard incorporates:

- Monthly revenue trend analysis.
- Daily transaction volume analysis.
- Hourly transaction volume analysis.
- Product category performance.
- Product-level revenue and transaction comparisons.
- Interactive store location filtering.

The store location slicer enables users to explore performance across individual locations and supports more focused business analysis.

## Key Business Insights

### Revenue Performance

- Revenue increased substantially between January and June 2023.
- Monthly revenue rose from approximately $80,000 in January to over $160,000 in June.
- June recorded the highest monthly revenue during the reporting period.
- Following a slight decline in February, revenue increased consistently throughout the remaining months.

**Business implication:** The upward trend indicates strengthening sales performance during the reporting period, although further analysis would be required to establish the underlying drivers of growth.

### Customer Purchasing Behaviour

- Transaction volumes were highest between 8 AM and 10 AM.
- Approximately 10 AM represented the busiest trading hour.
- Transaction volumes declined considerably following the morning peak.
- Evening trading periods generated significantly fewer transactions.

**Business implication:** Customer demand is concentrated during morning trading hours, creating opportunities to optimise staffing and inventory availability around peak periods.

### Daily Trading Performance

- Friday recorded the highest transaction volume.
- Thursday and Monday also demonstrated strong transaction activity.
- Saturday recorded the lowest transaction volume.
- Overall transaction volumes remained relatively consistent across the week.

**Business implication:** Day-specific staffing and promotional strategies could help balance customer demand and improve operational efficiency.

### Product Category Performance

- Coffee was the leading product category by transaction volume.
- Tea was the second most frequently purchased category.
- Bakery products represented another significant source of customer demand.
- Categories such as branded merchandise and packaged chocolate recorded comparatively low transaction volumes.

**Business implication:** High-demand categories should receive greater attention within inventory planning, while lower-demand categories should be evaluated for profitability and commercial value.

## Business Recommendations

| Finding | Recommended Action | Potential Business Benefit |
|---|---|---|
| Strong morning demand | Allocate additional staff during peak trading hours | Improved service efficiency and reduced waiting times |
| Lower evening demand | Test targeted off-peak promotions | Increased customer engagement and revenue |
| Strong coffee and tea demand | Prioritise stock availability for high-demand products | Reduced stockouts and missed sales |
| Lower Saturday transactions | Investigate weekend customer behaviour and test promotions | Potential improvement in weekend sales |
| Revenue growth throughout the period | Monitor monthly performance and investigate growth drivers | Better forecasting and commercial planning |
| Multiple store locations | Conduct location-specific performance reviews | More targeted operational decisions |

## Analytical Limitations

- The dataset covers six months, limiting the assessment of annual seasonality.
- Revenue does not directly represent profitability because detailed operating costs and product margins are not included in the analysis.
- Transaction volumes do not necessarily represent unique customers.
- Observed sales patterns identify potential business opportunities but do not establish causation.

## Opportunities for Further Analysis

Future development of this project could include:

- Profit margin analysis by product and location.
- Average transaction value analysis.
- Month-on-month revenue growth calculations.
- Sales forecasting and demand planning.
- Product contribution analysis.
- Store-level performance benchmarking.
- Customer retention analysis, where suitable customer identifiers are available.

## Project Files

| File | Description |
|---|---|
| [Excel Retail Sales Analysis Workbook](01%20-%20Excel%20Retail%20Sales%20Analysis.xlsx) | Completed Excel workbook containing the dataset, analysis and interactive dashboard |
| [Dashboard Preview](Dashboard%20Preview.png) | Visual preview of the completed dashboard |
| README.md | Project documentation, methodology, findings and recommendations |

## How to Explore the Project

1. Download the Excel workbook from this repository.
2. Open the workbook using Microsoft Excel.
3. Navigate to the Dashboard worksheet.
4. Use the store location slicer to explore performance across individual locations.
5. Navigate to the Dataset worksheet to examine the underlying transactional data.

## Skills Demonstrated

### Technical Skills

- Data profiling and preparation
- Calculated field development
- Excel formulas and functions
- Exploratory data analysis
- Data aggregation
- PivotTables and PivotCharts
- Interactive dashboard development
- Data visualisation

### Analytical and Commercial Skills

- Business requirements interpretation
- Revenue and sales performance analysis
- Customer purchasing behaviour analysis
- Product performance analysis
- Operational performance evaluation
- Data-driven decision-making
- Commercial insight generation
- Business recommendation development

## Conclusion

This project demonstrates how Microsoft Excel can be used to transform raw transactional data into meaningful commercial and operational insights.

By combining structured data preparation, exploratory analysis and interactive visualisation, the dashboard provides a practical reporting solution for monitoring retail performance and identifying opportunities for business improvement.

## Data Source and Acknowledgements

The dataset and original business scenario were provided by Maven Analytics as part of its Coffee Shop Sales project.

This analysis and dashboard were completed for educational purposes, practical skills development and professional portfolio demonstration.
