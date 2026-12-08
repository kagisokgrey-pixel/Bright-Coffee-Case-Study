
# ☕ Bright Coffee Shop — Sales Performance Analysis

![Project Status](https://img.shields.io/badge/Project-Finalisation-orange)
![SQL](https://img.shields.io/badge/SQL-Databricks-red)
![Excel](https://img.shields.io/badge/Microsoft-Excel-green)
![Power BI](https://img.shields.io/badge/Power-BI-yellow)
![Looker Studio](https://img.shields.io/badge/Looker-Studio-blue)

## 1. Project Overview

Bright Coffee Shop is a retail coffee business operating across three locations: Astoria, Hell's Kitchen and Lower Manhattan.

The newly appointed CEO aims to increase revenue, improve product performance and optimise business operations through data-driven decision-making.

As a Junior Data Analyst assigned to this case study, I transformed raw point-of-sale transaction data into actionable business intelligence using SQL, Microsoft Excel and multiple business intelligence platforms.

The project demonstrates an end-to-end analytics workflow, from business problem definition and data preparation to interactive dashboard development and strategic business recommendations.

## 2. Business Objectives

The primary objectives of this analysis were to:

- Identify the products and categories generating the most revenue.
- Determine peak and off-peak trading periods.
- Evaluate monthly revenue trends and business growth.
- Compare sales performance across store locations.
- Analyse customer purchasing behaviour.
- Identify opportunities to increase average transaction value.
- Provide actionable recommendations to support revenue growth and operational efficiency.

## 3. Dataset Overview

The analysis uses historical transaction-level sales data covering January to June 2023.

| Metric | Value |
|---|---:|
| Reporting Period | January – June 2023 |
| Total Revenue | $698,812.33 |
| Total Transactions | 149,116 |
| Total Units Sold | 214,470 |
| Average Transaction Value | $4.69 |
| Store Locations | 3 |
| Product Categories | 9 |

The dataset contains transaction dates, transaction times, quantities, unit prices, product descriptions, product categories and store information.

## 4. Tools and Technologies

| Tool | Application |
|---|---|
| Miro | Project planning, data architecture and insight mapping |
| Canva | Project scheduling and Gantt chart development |
| Databricks | Data ingestion, transformation and SQL analysis |
| SQL | Data cleaning, aggregation and exploratory analysis |
| Microsoft Excel | PivotTables, PivotCharts and interactive slicers |
| Microsoft Power BI | Interactive business intelligence dashboard |
| Looker Studio | Interactive cloud-based reporting |
| Databricks Dashboards | SQL-powered interactive visualisation |
| Lovable AI | Web-based analytics dashboard — in progress |
| Microsoft PowerPoint | Executive presentation and business communication |

## 5. Project Methodology

The project followed a structured analytics workflow:

```mermaid
flowchart TD
    A[Business Understanding] --> B[Project Planning]
    B --> C[Raw Data Ingestion]
    C --> D[Data Cleaning and Validation]
    D --> E[Data Transformation]
    E --> F[Exploratory Data Analysis]
    F --> G[Dashboard Development]
    G --> H[Business Insights]
    H --> I[Strategic Recommendations]
```

### 5.1 Project Planning

Before conducting the analysis, I developed:

- A data architecture diagram.
- A project Gantt chart.
- A business requirements and insights map.
- A documented list of required calculations.
- A structured analysis and reporting workflow.

### 5.2 Data Cleaning and Preparation

The raw transaction dataset was imported into Databricks and evaluated for data quality issues.

The preparation process included:

- Checking for missing values and duplicate records.
- Reviewing data types and inconsistent formatting.
- Correcting comma-decimal formatting in unit prices.
- Extracting the valid time component from transaction timestamps.
- Using the transaction date field as the authoritative date.
- Reviewing product category and product type consistency.
- Creating calculated fields for analysis.

### 5.3 Data Transformation

The following analytical fields supported the reporting process:

| Calculated Field | Purpose |
|---|---|
| Total Revenue | Transaction Quantity × Unit Price |
| Transaction Month | Monthly sales analysis |
| Day of Week | Weekly purchasing patterns |
| Transaction Hour | Hourly sales analysis |
| 30-Minute Time Bucket | Detailed peak-period identification |
| Weekday / Weekend | Comparison of trading patterns |
| Time of Day | Analysis of customer purchasing periods |
| Average Transaction Value | Total Revenue ÷ Total Transactions |

### 5.4 Exploratory Data Analysis

SQL queries and Excel PivotTables were used to investigate:

- Revenue by month and store location.
- Revenue by product category and product type.
- Best-selling products by revenue and quantity.
- Revenue and transaction volume by time interval.
- Revenue by day of the week.
- Weekday versus weekend performance.
- Customer purchasing behaviour.

## 6. Dashboard Development

To demonstrate proficiency across multiple business intelligence environments, the analysis was presented through several dashboard implementations.

### Microsoft Excel

An interactive dashboard developed using:

- PivotTables.
- PivotCharts.
- Connected slicers.
- Key performance indicators.
- Dynamic sales visualisations.

### Databricks

A SQL-driven dashboard providing:

- Revenue performance monitoring.
- Product and store comparisons.
- Time-based sales analysis.
- Interactive dashboard filters.

### Microsoft Power BI

A professional business intelligence dashboard featuring:

- Interactive KPI cards.
- Monthly revenue trends.
- Store and product performance.
- Customer purchasing patterns.
- Connected slicers and cross-filtering.

### Looker Studio

An interactive cloud-based reporting solution covering:

- Executive sales performance.
- Product and store analysis.
- Customer purchasing behaviour.
- Interactive report controls.

### Lovable AI

A web-based sales analytics dashboard designed to provide an accessible, interactive reporting experience.

**Status: In development.**

## 7. Key Business Insights

### 7.1 Strong Revenue Growth

Monthly revenue increased from $81,677.74 in January to $166,485.88 in June, representing approximately 103.8% growth.

Following a decline in February, the business experienced four consecutive months of revenue growth.

### 7.2 Balanced Store Performance

| Store Location | Revenue |
|---|---:|
| Hell's Kitchen | $236,511.17 |
| Astoria | $232,243.91 |
| Lower Manhattan | $230,057.25 |

Hell's Kitchen generated the highest revenue. However, all three locations contributed relatively similar shares of overall sales, indicating a balanced revenue distribution.

### 7.3 Coffee and Tea Dominate Sales

Coffee and tea collectively represent approximately two-thirds of total revenue and 74.1% of all units sold.

These categories are central to the business's sales performance and should be prioritised in inventory planning and product availability.

### 7.4 Revenue Leaders Differ from Volume Leaders

Barista Espresso generated the highest product-type revenue of approximately $91,406.

However, Brewed Chai tea achieved a higher sales quantity, demonstrating that sales volume alone does not determine revenue performance.

Product pricing and sales mix also influence revenue contribution.

### 7.5 Peak Trading Periods

The strongest trading period occurs between 8:00 AM and 11:00 AM, accounting for approximately 36.7% of total revenue.

The 10:30 AM transaction interval generated approximately $44,967 in aggregated revenue across the reporting period.

This presents an opportunity to optimise staffing, inventory and preparation capacity during peak hours.

### 7.6 Weekday versus Weekend Performance

| Day Type | Revenue | Revenue Share |
|---|---:|---:|
| Weekdays | $503,587.54 | 72.1% |
| Weekends | $195,224.79 | 27.9% |

Although weekdays account for a larger proportion of total revenue, average daily revenue is relatively similar between weekdays and weekends.

This distinction is important because there are more weekdays than weekend days within the reporting period.

### 7.7 Average Transaction Value Opportunity

The current average transaction value is approximately $4.69.

An illustrative increase of $0.50 per transaction, assuming transaction volume remains unchanged, could produce the following results:

| Metric | Value |
|---|---:|
| Current Average Transaction Value | $4.69 |
| Illustrative Target | $5.19 |
| Potential Additional Revenue | $74,558.00 |
| Illustrative Total Revenue | $773,370.33 |
| Potential Revenue Increase | 10.67% |

This represents a business opportunity scenario rather than a guaranteed revenue forecast.

## 8. Strategic Recommendations

| Recommendation | Expected Business Benefit |
|---|---|
| Optimise staffing during morning peak hours | Improved service efficiency and reduced waiting times |
| Introduce coffee-and-bakery bundles | Increased average transaction value |
| Prioritise high-demand products | Reduced stockouts and improved product availability |
| Test off-peak promotional campaigns | Potential improvement in low-demand trading periods |
| Benchmark performance across locations | Identification and sharing of effective operating practices |
| Review low-performing products | Better inventory allocation and menu optimisation |
| Automate sales reporting | Faster access to business performance information |

## 9. Project Deliverables

- Project planning and data architecture documentation.
- Project Gantt chart.
- Raw sales transaction dataset.
- SQL scripts for data cleaning and analysis.
- Interactive Microsoft Excel dashboard.
- Databricks sales dashboard.
- Microsoft Power BI dashboard.
- Looker Studio dashboard.
- Final business insights and recommendations report.
- Executive presentation.
- Lovable AI web dashboard — in progress.

## 10. Data Limitations and Future Improvements

The analysis is based on six months of historical transaction data.

While the dataset supports revenue and purchasing behaviour analysis, the available information does not establish profitability, customer retention or long-term seasonality.

Future improvements include:

- Incorporating product costs and profit margins.
- Automating data ingestion and dashboard refreshes.
- Extending the reporting period to support seasonal analysis.
- Developing demand forecasting models.
- Incorporating customer loyalty and retention data.
- Evaluating promotional campaign effectiveness.
- Completing and publishing the Lovable AI dashboard.

## 11. Skills Demonstrated

- SQL and exploratory data analysis
- Data cleaning and transformation
- Data quality validation
- Business intelligence
- Dashboard design and development
- Excel PivotTables and slicers
- Data visualisation
- KPI development
- Business performance analysis
- Data storytelling
- Strategic business recommendations

## 12. Conclusion

This project demonstrates how raw transactional data can be transformed into meaningful business intelligence that supports strategic and operational decision-making.

The analysis identified strong revenue growth, high-performing product categories, peak trading periods and opportunities to improve average transaction value.

By combining SQL, Excel and multiple business intelligence platforms, the project demonstrates technical adaptability, analytical thinking and the ability to communicate complex data through practical business recommendations.

---

## Author

**Kagiso Matenchi**

BSc Mathematical Sciences Graduate  


Interests: Data Analytics | Business Intelligence | Data Science | Quantitative Finance

*Developed as part of my professional data analytics portfolio.*

