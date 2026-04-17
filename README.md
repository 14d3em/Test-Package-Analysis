# Test Package Analysis Dashboard

A Power BI dashboard built to monitor and track test package progress across 
construction and commissioning phases, providing real-time visibility into 
testing status, work decomposition, and monthly performance.

## Overview

This dashboard tracks 1,035 total test packages across multiple project phases 
and disciplines, enabling project teams to manage testing workflows, identify 
gaps, and drive completion targets.

## Key Metrics (Summary Page)

| Metric              | Value  |
|---------------------|--------|
| Total Test Packs    | 1,035  |
| Tested              | 101    |
| Construction        | 784    |
| Internal WD         | 114    |
| Official WD         | 28     |
| Reinstatement       | 1      |
| Missing Spools      | 244    |
| Total ISOs          | 12,023 |

## Features

- **Monthly Filters** – Slice data by April, June, March, and May with 
  week-level granularity (Week 1–5)
- **Work Breakdown Table** – Summary of LB Welding, LB Erection, SB Welding, 
  SB Erection, LB Support, and SB Support quantities
- **Test Pack Distribution by System** – Horizontal bar chart showing volume 
  by system type: Hydro (817), Service (70), Visual (58), Oil (44), 
  Hydro Test (41), Pneumatic (4), Service Test (1)
- **Test Packs by Area/Zone** – Bar chart displaying pack counts per area 
  (P6: 361, P2: 209, P4: 205, P5: 69, P1: 64, FW Line: 61, etc.)
- **Status Filter Panel** – Category toggles for Construction, Internal WD, 
  NSH QC, Official WD, TCM QC, and Tested
- **Monthly Performance Breakdown** – Per-month summary cards showing total 
  test packs vs. tested counts:
  - April: 56 total / 38 tested
  - June: 370 total / 0 tested
  - March: 63 total / 63 tested
  - May: 546 total / 0 tested

## Pages

1. **Summary** – High-level KPIs and overall status overview
2. **Package Details** – Granular test pack-level data
3. **Page 1 & Page 2** – Supporting analysis views

## Tech Stack

- Power BI Desktop
- DAX measures for KPI calculations
- Cross-report drill-through enabled
- Tabular and bar chart visuals with interactive slicers

## Use Case

Designed for construction QC teams, commissioning engineers, and project 
controls staff to track test pack readiness, identify missing materials 
(spools), and monitor testing progress against monthly targets.
