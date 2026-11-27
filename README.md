# APL Logistics: Delivery Performance Analysis

## Project Overview
This project analyzes supply chain operations for APL Logistics (KWE Group) to evaluate delivery performance, identify delay risks, and measure shipping mode efficiency. The goal is to provide actionable insights to improve on-time delivery rates and operational efficiency.

## Dataset
- **Source:** `APL_Logistics.csv` (Included in this folder)
- **Size:** 180,519 records, 40 features.
- **Note:** The raw dataset is included in the `data/` folder. If using Python, ensure the file path points to `data/APL_Logistics.csv`.

## Tools & Technologies
- **Python:** Pandas, NumPy (Data Cleaning & Feature Engineering)
- **Power BI:** Dashboard creation and KPI visualization

## Key Analysis & Findings
1. **Overall Performance:** The average delivery delay is 1.62 days, with an on-time delivery rate of 42.7%.
2. **High Risk:** More than half of the shipments (54.8%) are classified as "High Risk" for late delivery.
3. **Shipping Mode Bottleneck:** First Class shipping has the lowest SLA compliance (approx. 16%) compared to Standard Class (62%), indicating a need to re-evaluate First Class logistics.
4. **Regional Differences:** On-time rates and delay gaps vary significantly by region, highlighting specific areas for operational improvement.

## Dashboard Preview
The Power BI dashboard is divided into 4 pages:
1. **Delivery Performance:** High-level KPIs and regional overview.
2. **Delay Risk:** Analysis of delay gaps and risk distribution.
3. **Shipping Mode:** SLA compliance and efficiency by shipping method.
4. **Region & Market:** Detailed regional delay indices and market efficiency.

