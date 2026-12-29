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
- Shipping mode showed the clearest difference in late-delivery rate:

| Shipping Mode | Late-Delivery Rate |
|---|---:|
| First Class | 100.00% |
| Second Class | 79.83% |
| Same Day | 47.93% |
| Standard Class | 39.77% |

- First Class items took 2 days against a scheduled 1 day. Second Class items took about 3.99 days against a scheduled 2 days.
- Cleats, Men's Footwear, and Women's Apparel had the most late items, but their late rates (**57.01% to 57.40%**) were close to the overall 57.29%. Their high counts reflect volume.
- Late-delivery rates were similar across markets (**56.84% to 57.69%**). LATAM and Europe together had **56.36% of all late items**, but this reflects volume: LATAM's rate (56.87%) is below the overall rate.
- Customer segments showed relatively similar late-delivery rates.

## Recommendations

1. Review the delivery commitments for First Class and Second Class first.
2. Investigate dispatch and transit time for these two modes before changing the promised days.
3. Treat delay as a problem across all markets, not only LATAM and Europe.

## Dashboard

The Power BI report contains five pages:

1. Executive Overview
2. Delivery Performance Analysis
3. Delivery Delays & Business Impact
4. Customer & Order Patterns
5. Business Recommendations

## Limitations

- The overall late rate (57.29%) excludes canceled items. Charts labelled "All Items" include them, so Late appears as 54.83% there.
- The analysis identifies patterns and associations, not confirmed root causes.
- Sales and profit figures associated with late items should not be interpreted as financial losses caused by delays.
- The analysis is based on historical dataset records rather than real-time supply chain activity.
- From 3 October 2017 the data changes pattern: every order has exactly one item (about 3 before) and the product categories are almost entirely different. The sales fall at the end should not be read as a confirmed business decline. The reason for the change is unknown.

## Project Status

Completed — Data analysis, dashboard development, and project documentation.

## Dashboard Preview

![DataCo Supply Chain Dashboard](dashboard-preview.png)

[View Complete Power BI Dashboard](DataCo_Supply_Chain_Dashboard.pdf)

[View Case Study](DataCo_Supply_Chain_Analytics_Case_Study.pdf)
