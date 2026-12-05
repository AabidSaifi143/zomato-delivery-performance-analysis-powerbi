# Zomato Delivery Performance Analysis | Power BI

## Project Overview

This project focuses on analyzing Zomato delivery operations using **Microsoft Power BI**. An interactive dashboard was developed to analyze 42K+ delivery orders and identify key factors affecting delivery performance.

The dashboard provides insights into delivery time, traffic conditions, weather conditions, vehicle performance, delivery partners, and geographical patterns.

## Dashboard Preview

![Executive Summary Dashboard](images/executive-summary.png)

![Data Quality and Assumptions](images/data-quality.png)

## Key Features

- **Executive Summary:** Overview of total orders, average delivery time, delivery partners, and average delivery ratings.
- **Operational Drivers:** Analysis of factors influencing delivery performance.
- **Delivery Partner Analysis:** Insights into delivery partner performance and efficiency.
- **Geographical Analysis:** Location-based delivery performance analysis.
- **Data Quality & Assumptions:** Data cleaning, validation, date-time preparation, and handling of missing or invalid values.

## Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Total Orders | 42,323 |
| Average Delivery Time | 26.41 minutes |
| Delivery Partners | 1,320 |
| Average Delivery Rating | 4.63 |

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Cleaning & Transformation
- Data Visualization
- Data Modeling

## Data Preparation & Cleaning

The following data preparation steps were performed:

- Handled missing categorical values using "Unknown" where appropriate.
- Converted date and time columns into proper data types.
- Identified and handled invalid rating values.
- Validated geographical coordinates.
- Replaced invalid coordinates with NULL values.
- Created a Date Table using the minimum and maximum order dates.
- Established relationships between the Date Table and delivery data.

## Dashboard Insights

The dashboard helps explore:

- Delivery-time trends across different dates.
- Distribution of orders by delivery time.
- Delivery performance across different vehicle types.
- Impact of traffic and weather conditions on delivery time.
- Differences in delivery performance across cities.
- Data quality issues and assumptions used during analysis.

## Interactive Filters

The dashboard includes interactive slicers to explore data based on:

- Order Date
- City
- Road Traffic Density
- Weather Conditions

## Project Objectives

1. Analyze overall delivery performance.
2. Identify factors affecting delivery time.
3. Compare delivery efficiency across vehicle types.
4. Explore geographical and operational patterns.
5. Present actionable insights through interactive visualizations.

## Repository Structure

```text
zomato-delivery-performance-analysis-powerbi/
│
├── images/
│   ├── executive-summary.png
│   └── data-quality.png
│
├── dashboard/
│   └── Zomato_Delivery_Analytics.pbix
│
└── README.md
```

## Conclusion

This project demonstrates how Power BI can be used to transform raw delivery data into meaningful business insights. The interactive dashboard provides a clear view of delivery performance and helps identify operational factors that influence delivery efficiency.

---

**Tools Used:** Power BI | Power Query | DAX | Data Visualization

**Project Type:** Data Analytics | Business Intelligence
