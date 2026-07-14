# Data Jobs Dashboard — Power BI

## Overview

The data job market moves fast, and figuring out what a role actually pays, where the jobs are, and what employers expect can mean digging through dozens of scattered listings. This dashboard pulls 2024 data science job posting data into one interactive report, so **job seekers, career switchers, and anyone benchmarking their salary** can explore the market in a few clicks instead of a few hours.

## Dashboard Preview

![Data Jobs Dashboard - Page 1](/image/Project1_Page1.png)
![Data Jobs Dashboard - Page 2](/image/Project1_Page2.png)

## What's Inside

This project covers the core Power BI workflow end to end:

- **⚙️ Power Query / ETL** — cleaned raw job posting data, handled blanks and inconsistent types, and shaped the dataset for reporting.
- **🧮 DAX Measures** — built measures for KPIs like Median Yearly Salary, Median Hourly Salary, and Job Count, plus a custom **Salary Star Rating** quick measure that converts salary into a 5-star scale.
- **📊 Core & Trend Charts** — column, bar, and line charts to compare job counts by title and track postings across 2024, including a trend line on the monthly chart.
- **🗺️ Geospatial Mapping** — a bubble map showing where data jobs are posted globally.
- **🔢 KPI Cards & Detail Table** — gauge and card visuals for at-a-glance numbers, plus a sortable table with an embedded sparkline column showing each job title's trend over time.
- **🍩 Benefit Breakdown Visuals** — donut charts comparing Work-From-Home availability, degree requirements, and health insurance offerings by role.
- **🖱️ Interactive Navigation** — a Job Title slicer, drill-through buttons, and a back-navigation arrow connecting the summary page to the detail page.

## Pages

### Page 1 — Market Overview

A high-level snapshot of the data job market: total job count, median yearly/hourly salary, a salary star rating, the 2024 posting trend, a salary scatter comparison across roles, the highest-paying titles, and a full breakdown table with sparklines — all filterable by job title.

### Page 2 — Job Title Drill-Through

Drilling into a specific title (e.g. Data Analyst) opens a focused view: salary range gauges, WFH / no-degree-mention / health insurance percentages, a global map of where that role is posted, the top hiring platforms, and a breakdown of job types (full-time, contract, intern, part-time).

## Takeaway

This dashboard turns a raw set of job postings into something you can actually act on — whether that's checking if an offer is competitive, scoping out which title pays best, or seeing how remote-friendly a role tends to be before applying.