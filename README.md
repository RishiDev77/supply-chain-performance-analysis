# Supply Chain Performance Analysis | Power BI

## Project Overview

An end-to-end supply chain analytics project designed to evaluate sales performance, profitability, order trends, and delivery efficiency using Power BI.

The project analyzes 180,519 order-item records to identify operational challenges, understand market performance, and support data-driven business decisions.

## Dashboard Preview

![Supply Chain Executive Dashboard](screenshots/Executive_Overview.png)

## Business Objectives

- Analyze overall sales and profitability.
- Monitor on-time and late delivery performance.
- Identify high-performing geographical markets.
- Evaluate product category profitability.
- Analyze monthly revenue trends.
- Identify opportunities for improving supply chain efficiency.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Interactive dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Business KPI calculations |
| GitHub | Project documentation and portfolio |

## Dataset

- Source: DataCo Smart Supply Chain Dataset
- Platform: Kaggle
- Total records: 180,519
- Original columns: 53
- Final columns: 36
- Date range: January 2015 – January 2018

[Download the original dataset](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)

## Project Workflow

Raw Dataset → Data Quality Audit → Data Cleaning → Feature Engineering → DAX Measures → Interactive Dashboard → Business Insights

## Data Cleaning and Transformation

- Performed column quality and distribution profiling.
- Removed 23 unnecessary columns, including sensitive customer fields.
- Verified missing values and data types.
- Corrected date format errors using locale-based conversion.
- Validated unique order-item identifiers.
- Retained negative profit values as legitimate business losses.
- Created six additional analytical columns.

## Feature Engineering

| Feature | Purpose |
|---|---|
| Delivery Delay Days | Difference between actual and scheduled shipping days |
| Delivery Performance | Early, on-time, late or cancelled classification |
| Profit Status | Profitable, loss-making or break-even classification |
| Order Year | Annual performance analysis |
| Order Month | Monthly performance analysis |
| Month Number | Chronological month sorting |

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Net Order Value | 33.05M |
| Total Profit | 3.97M |
| Total Orders | Approximately 66K |
| Profit Margin | 12.00% |
| Late Delivery Rate | 57.31% |
| On-Time Delivery Rate | 42.69% |

Delivery rates exclude cancelled shipments. Early deliveries are included in the on-time delivery rate.

## Dashboard Features

- Six executive KPI cards
- Monthly revenue trend analysis
- Delivery performance distribution
- Revenue comparison across geographical markets
- Top 10 product categories by profit
- Interactive year, market, region and shipping mode filters
- Dynamic calculations using 14 DAX measures

## Key Business Insights

1. More than half of non-cancelled orders experienced delivery delays, highlighting a significant operational concern.
2. The recorded profit margin was approximately 12%.
3. Europe generated the highest net order value among the geographical markets.
4. Fishing was the highest-profit product category.
5. Monthly order value declined toward the end of the observed period, requiring further investigation.

## Business Recommendations

- Investigate shipping modes and regions with high delivery delay rates.
- Review scheduled shipping durations and operational capacity.
- Prioritize delivery reliability for high-value orders.
- Investigate the performance drivers of profitable product categories.
- Monitor delivery KPIs regularly to identify operational issues.

## Data Validation

- Verified 180,519 unique order-item identifiers.
- Corrected date conversion errors.
- Validated the dataset's date coverage.
- Confirmed that delivery category counts reconcile with the total distinct order count in the unfiltered dataset.

## Limitations

- The dataset contains only January data for 2018, making full-year comparisons misleading.
- Net order value does not necessarily represent realized revenue because cancelled orders are included.
- Delivery delays are not proven to cause financial losses.
- The dashboard identifies performance patterns but does not establish causal relationships.

## Repository Structure

    supply-chain-performance-analysis/
    ├── powerbi/
    │   └── Supply_Chain_Analysis.pbix
    ├── screenshots/
    │   └── Executive_Overview.png
    └── README.md

## How to Use

1. Download the Power BI report.
2. Open the PBIX file using Power BI Desktop.
3. Explore the dashboard using interactive slicers.
4. To refresh the report, download the original dataset and update the source file path in Power Query.

The original dataset is not redistributed in this repository.

## Skills Demonstrated

Data Cleaning | Data Transformation | Feature Engineering | DAX | KPI Development | Business Intelligence | Data Visualization | Exploratory Data Analysis | Business Reporting

## Conclusion

This project demonstrates how raw supply chain data can be transformed into an interactive business intelligence dashboard that supports financial performance monitoring and operational decision-making.
