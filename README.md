# DataCo Supply Chain Analytics

An Excel and Power BI case study analysing supply chain delivery performance, delays, business impact, and operational patterns.

## Project Overview

This project explores delivery performance across 180,519 order-item records from the DataCo Supply Chain dataset. The objective is to identify delivery challenges, understand their business impact, and highlight areas where operational improvements may be needed.

## Business Objectives

- Evaluate overall delivery performance.
- Compare delivery outcomes across shipping modes.
- Analyse product categories with high late-delivery volumes.
- Examine delivery patterns across customer segments, markets, and regions.
- Develop data-driven operational recommendations.

## Tools & Technologies

- Microsoft Excel – Data cleaning and analysis
- Microsoft Power BI – Data modelling, DAX measures, and interactive dashboards

## Data Preparation and Analysis (Excel)

- Reviewed the dataset structure, column names and data types.
- Found 8 missing values in Customer Lname and 3 in Customer Zipcode. These records were kept because the fields were not essential to the delivery analysis.
- Checked Order Item Id for duplicates and found none.
- Grouped delivery statuses into Early, Late, On Time and Canceled, and cross-checked the grouping with a Pivot Table.
- Used Pivot Tables to compare delivery outcomes by shipping mode, product category, customer segment, region and market.
- Compared actual shipping days, sales, profit and profit ratio across groups.
- Calculated late-delivery rates, excluding canceled items.

## Key Findings

- The overall late-delivery rate was **57.29%**, excluding canceled items.
- First Class shipments had a **100% late-delivery rate** among non-canceled items: they took 2 days against a scheduled 1 day.
- Cleats, Men's Footwear, and Women's Apparel were among the major contributors to late-delivery volume.
- LATAM and Europe together accounted for **56.36% of all late items**.
- Customer segments showed relatively similar late-delivery rates.

## Dashboard

The Power BI report contains five pages:

1. Executive Overview
2. Delivery Performance Analysis
3. Delivery Delays & Business Impact
4. Customer & Order Patterns
5. Business Recommendations

## Limitations

- The analysis identifies patterns and associations, not confirmed root causes.
- Sales and profit figures associated with late items should not be interpreted as financial losses caused by delays.
- The analysis is based on historical dataset records rather than real-time supply chain activity.
- Monthly sales drop sharply in the last few months of the data. The cause has not been checked, so this should not be read as a confirmed business decline.

## Project Status

Completed — Data analysis, dashboard development, and project documentation.

## Dashboard Preview

![DataCo Supply Chain Dashboard](dashboard-preview.png)

[View Complete Power BI Dashboard](DataCo_Supply_Chain_Dashboard.pdf)

[View Case Study](DataCo_Supply_Chain_Analytics_Case_Study.pdf)
