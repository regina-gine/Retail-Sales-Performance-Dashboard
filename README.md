# Retail Sales Performance Dashboard

A Power BI dashboard project designed to analyze retail sales performance, profitability, customer activity, product performance, and regional sales distribution through an interactive reporting interface.

The dashboard was developed using a synthetic retail sales dataset created specifically for portfolio demonstration.

---

## Project Overview

Retail sales data can contain large volumes of transaction-level information that are difficult to interpret directly from spreadsheets.

This project was developed to transform retail transaction data into an interactive dashboard that provides a clear view of:

- overall sales performance;
- profitability;
- order activity;
- customer activity;
- sales trends over time;
- product and category performance;
- regional sales distribution; and
- customer segment performance.

The dashboard allows users to interactively filter the analysis by year, region, and customer segment.

---

## Dashboard

![Retail Sales Performance Dashboard](screenshots/retail-sales-performance-dashboard.png)

The dashboard provides a consolidated view of key retail performance indicators and supporting sales analysis.

### Key Performance Indicators

The dashboard automatically calculates and displays:

- Total Sales
- Total Profit
- Profit Margin
- Total Orders
- Total Customers

---

## Sales & Profit Trend

The dashboard analyzes sales and profit performance over time using monthly transaction data.

This provides visibility into:

- changes in sales performance;
- profit movement;
- monthly performance patterns; and
- the relationship between sales and profitability.

---

## Product & Category Analysis

Product performance is analyzed through:

- Total Sales by Category; and
- Top 10 Products by Sales.

The product analysis helps identify the categories and individual products contributing the most to overall sales.

---

## Regional Sales Analysis

Sales performance is also analyzed across selected Philippine regions:

- NCR
- Region III
- Region VII
- Region XI

This provides a geographic comparison of sales contribution across the sample customer base.

---

## Customer Segment Analysis

The dashboard compares sales performance across customer segments to provide visibility into the contribution of different customer groups.

Customer segments included in the sample dataset are:

- Consumer
- Corporate
- Small Business

---

## Interactive Filtering

The dashboard includes interactive slicers for:

- Year
- Region
- Customer Segment

Selecting a filter dynamically updates the dashboard KPIs and visualizations, allowing users to analyze specific portions of the dataset.

---

## Data Preparation

The source dataset was prepared and transformed using Power Query before being loaded into the Power BI data model.

Data preparation included:

- data type validation;
- transaction data preparation;
- customer and product data integration;
- geographic field preparation; and
- creation of analysis-ready fields.

---

## Data Model

The Power BI model uses related tables for:

- sales transactions;
- customer information; and
- product information.

The relationships allow transaction-level sales data to be analyzed using customer and product attributes while maintaining a structured data model.

---

## DAX Measures

DAX measures were created to calculate the primary dashboard metrics, including:

- Total Sales
- Total Profit
- Profit Margin
- Total Orders
- Total Customers

These measures dynamically recalculate based on the active dashboard filters.

---

## Technologies

This project uses:

- Microsoft Power BI Desktop
- Power Query
- DAX
- Data Modeling
- Microsoft Excel
- Interactive Data Visualization

---

## Key Features

- Interactive Power BI dashboard
- Retail sales KPI monitoring
- Sales and profit trend analysis
- Product category analysis
- Top 10 product analysis
- Regional sales analysis
- Customer segment analysis
- Dynamic slicers
- Power Query data transformation
- DAX-based KPI calculations
- Relational data model
- Synthetic portfolio dataset

---

## Repository Structure

```text
Retail-Sales-Performance-Dashboard/
├── dashboard/
│   └── retail_sales_performance_dashboard.pbix
├── sample_data/
│   └── retail_sales_powerbi_dataset.xlsx
├── screenshots/
│   └── retail-sales-performance-dashboard.png
├── .gitignore
├── NOTICE.txt
└── README.md
```

---

## Data Privacy

All data used in this project is synthetic and was created specifically for portfolio and demonstration purposes.

No confidential company, client, customer, project, or employer data is included in this repository.

---

## Author

Regina Grace

Mechanical Engineering • Project Controls • Data & Automation

---

© 2026 Regina Grace. All rights reserved.

This project is provided for portfolio demonstration and professional evaluation purposes. Reuse, redistribution, or commercial use of the project materials is not permitted without permission.