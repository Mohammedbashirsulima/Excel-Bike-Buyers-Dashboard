# Bike Buyers Dashboard in Excel

An interactive Excel dashboard that shows **which customers buy bikes**, broken down by income, region, marital status and number of children. It is built with data cleaning, pivot tables, charts and slicers.

**Tools:** Microsoft Excel · Pivot Tables · Pivot Charts · Slicers · Data cleaning · Excel formulas

> Project inspired by Alex Freberg (Alex The Analyst).

![Dashboard preview](dashboard.png)

---

## Business Questions

1. How do bike purchases vary by **income level** for married customers?
2. How do purchases differ across the three **regions** (Europe, North America, Pacific)?
3. How does the **number of children** affect the likelihood of buying a bike?

## Dataset

| Item | Detail |
|---|---|
| Records | 1,000 customers (after removing 26 duplicates from 1,026) |
| Fields | ID · Marital Status · Gender · Income · Children · Education · Occupation · Home Owner · Cars · Commute Distance · Region · Age · Purchased Bike |
| Added field | Age bracket (Adolescent, Middle Age, Old), created with an `IF` formula |
| Regions | North America (508), Europe (300), Pacific (192) |
| Overall result | 481 of 1,000 customers (48.1%) purchased a bike |

## How I Built It

1. **Kept the original data untouched** on its own sheet (`bike_buyers`) and worked on a copy (`Working Sheet`).
2. **Removed duplicates**: 26 rows.
3. **Made values readable**: M/S became Married/Single, M/F became Male/Female, and "10+ Miles" became "More than 10 miles".
4. **Created an age bracket column** with an `IF` formula.
5. **Built three pivot tables** and a pivot chart for each.
6. **Assembled the dashboard** with titles, axis labels and colours.
7. **Added slicers** for Marital Status, Region, Children and Purchased Bike, connected to the charts so they update together.

## Dashboard

Three charts compare purchasers and non-purchasers by **income**, **region** and **number of children**. The slicers filter all charts at once. Download `Bike_Buyers_Dashboard.xlsx`, open the `Dashboad` sheet and click the slicers to explore.

## Key Findings

- **Singles buy more often than married customers:** 54.1% of single customers bought a bike, against 42.9% of married customers.
- **Region matters.** Among married customers, **North America** is the weakest market (36.0% bought, 64.0% did not). **Europe** is split evenly (50.0%), and the **Pacific** leans towards buying (53.7%). Across all customers, the Pacific has the highest purchase rate (58.9%).
- **More children, fewer purchases.** For married customers, the purchase rate is highest at one child (57.5%) and falls to 13.5% at five children. The trend is not perfectly smooth (3 children is higher than 2), but the drop at larger family sizes is clear.
- **Married customers without children** are close to an even split, with 51.9% buying.
- **Distance and education also show gaps.** Customers who commute more than 10 miles bought at 29.7%, against 54.6% for those within 1 mile. Customers with partial high school education bought at 26.3%, against 55.2% for those with a bachelor's degree.

**Takeaway:** my initial assumption was that married couples, with children in the household, would be the main bike buyers. The data points the other way: single customers and smaller households buy more often.

## Limitations

These are patterns in a sample of 1,000 customers, not proof of cause and effect. Some groups are small (for example, 52 married customers with five children), so their percentages should be read with care.

## Repository Contents

| File | Description |
|---|---|
| `Bike_Buyers_Dashboard.xlsx` | Workbook with the raw data, cleaned data, pivot tables and dashboard |
| `dashboard.png` | Screenshot of the dashboard |
| `README.md` | Project overview and findings |

## Skills Demonstrated

Data cleaning · Pivot tables and pivot charts · Slicers and interactive dashboards · `IF` formulas · Data storytelling · Documentation

---

**Author:** Mohamed Bashier · Data Analyst · Power BI (PL-300) · Fabric Analytics Engineer (DP-600)
[LinkedIn](https://www.linkedin.com/in/mohamedbashirh-dabi)
