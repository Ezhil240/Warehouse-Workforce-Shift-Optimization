# Warehouse Workforce & Shift Capacity Optimization

### Excel | Power Query | Excel Solver | Power BI | Warehouse Operations Analytics

## Project Overview

This project develops a data-driven warehouse workforce planning and shift capacity optimization solution using real warehouse order-picking data and simulated staffing assumptions.

The objective is to analyze warehouse workload patterns, identify capacity requirements, evaluate staffing shortages, and create a cost-conscious workforce allocation model.

The project combines **Microsoft Excel, Power Query, Excel Solver, and Power BI** to demonstrate how operational data can support warehouse staffing decisions.

![Warehouse Workforce Optimization Dashboard](reports/screenshots/workforce_overview.png)

## Business Problem

Warehouse workload fluctuates depending on customer-order arrivals and picking requirements.

If workforce capacity is not aligned with demand, warehouses may experience:

- Insufficient staffing during high-workload periods
- Excess capacity during lower-demand periods
- Inefficient allocation of regular and temporary employees
- Reduced operational visibility
- Difficulties identifying discrepancies between ordered and picking quantities

The challenge is to translate operational workload into measurable staffing requirements and develop a workforce plan that covers demand while controlling labor requirements.

## Project Objectives

1. Analyze customer-order workload by date and hour.
2. Identify peak order-arrival periods.
3. Reconcile customer-order quantities and picking-wave quantities.
4. Calculate required staffing using defined productivity assumptions.
5. Identify daily staffing shortages and surpluses.
6. Optimize regular and temporary staffing allocation using Excel Solver.
7. Present operational findings through an interactive Power BI dashboard.

## Dataset

**Source:** Order Picking Dataset from a Warehouse of a Footwear Manufacturing Company

**Author:** Rodrigo Furlan de Assis

**Source platform:** Mendeley Data

**Dataset DOI:** https://doi.org/10.17632/pf2w725pw3.1

**Dataset page:** https://data.mendeley.com/datasets/pf2w725pw3/1

**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

The dataset originates from warehouse operations at a footwear manufacturing company and includes records extracted from a Warehouse Management System (WMS).

Two source files were used in this project:

| File | Purpose |
|---|---|
| `Customer_Order.csv` | Customer-order information, quantities, creation timestamps, and picking-wave references |
| `Picking_Wave.csv` | Picking-wave information, quantities, locations, and operator identifiers |

The analysis uses real operational records from the published dataset. Workforce productivity, staffing availability, productive shift duration, and relative labor costs are modeled assumptions rather than actual personnel records.

## Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Workforce capacity planning, formulas, and operational calculations |
| Power Query | Importing, cleaning, transforming, grouping, and merging datasets |
| Excel Solver | Integer optimization of staffing allocation |
| Power BI Desktop | KPI reporting and interactive operational dashboard |
| DAX | Calculating warehouse and workforce performance measures |

## Project Methodology

### 1. Data Preparation Using Power Query

Imported the customer-order and picking-wave CSV files into Excel Power Query.

Performed transformations including:

- Assigning appropriate data types
- Extracting dates and hours from order creation timestamps
- Grouping picking records by wave number
- Aggregating ordered and picking quantities
- Merging customer-order and picking-wave summaries
- Creating daily and hourly workload tables

The prepared data was subsequently imported into Power BI for reporting.

### 2. Picking Wave Reconciliation

Compared recorded picking-wave quantities with customer-order quantities at the wave level.

The following calculation was used:

**Quantity Difference = Total Units to Pick − Total Ordered Units**

Each picking wave was classified as:

- **Matched:** Picking and ordered quantities are equal
- **Quantity Difference:** Quantities are different
- **No Matching Order:** No corresponding customer-order wave was found

#### Reconciliation Results

| Metric | Result |
|---|---:|
| Total Picking Waves | 9,707 |
| Matched Waves | 7,394 |
| Waves With Quantity Differences | 2,313 |
| Waves Without Matching Order | 0 |
| Matching Rate | 76.17% |
| Quantity Difference Rate | 23.83% |

All 2,313 differing waves had lower recorded picking quantities than ordered quantities.

These differences are analytical findings requiring further operational interpretation. They should not automatically be classified as stock shortages, picking failures, or fulfillment errors.

### 3. Daily and Hourly Workload Analysis

Customer-order creation timestamps were used to analyze incoming workload patterns.

Created two aggregated datasets:

**Daily_Workload**
- Order date
- Total customer-order records
- Total ordered units

**Hourly_Workload**
- Order date
- Order creation hour
- Total customer-order records
- Total ordered units

#### Key Workload Results

| Metric | Result |
|---|---:|
| Total Ordered Units | 228,195 |
| Peak Order Creation Hour | 07:00–07:59 |
| Units Recorded During Peak Hour | 83,545 |

The peak-hour quantity represents the accumulated volume for that hour across the dataset, not the demand during a single day.

Order creation time does not necessarily correspond to the time when warehouse picking operations were performed.

### 4. Workforce Capacity Planning

An Excel workforce capacity planning model was developed using daily order volume and simulated productivity assumptions.

#### Planning Assumptions

| Parameter | Assumed Value |
|---|---:|
| Employee Picking Productivity | 40 units per productive hour |
| Productive Hours per Shift | 7 hours |
| Regular Employees Available per Day | 5 |
| Capacity per Employee-Shift | 280 units |

**Capacity per Employee-Shift = Productivity × Productive Hours**

**Required Employees = ROUNDUP(Daily Ordered Units / Capacity per Employee-Shift)**

**Staffing Gap = Required Employees − Available Employees**

The model evaluated seven observed dates from the source dataset.

Daily ordered units were used as a planning proxy for picking workload. This simplified approach assumes the daily volume must be processed within the modeled planning period.

#### Workforce Planning Results

| Metric | Result |
|---|---:|
| Observed Planning Dates | 7 |
| Required Employee-Shifts | 32 |
| Potential Regular Employee-Shifts | 35 |
| Days With Staffing Shortages | 2 |
| Additional Employee-Shifts Needed on Shortage Dates | 3 |

Although total potential regular staffing capacity exceeded total modeled requirements across the seven dates, staffing demand was unevenly distributed.

Two dates required more than the maximum five regular employees available per day.

### 5. Shift Optimization Using Excel Solver

Excel Solver was used to develop a simplified integer workforce allocation model.

**Objective:** Minimize the modeled staffing cost score while meeting daily staffing requirements.

#### Decision Variables

- Regular employees scheduled per day
- Temporary employees scheduled per day

#### Constraints

- Total scheduled employees must meet daily staffing requirements.
- No more than five regular employees may be scheduled per day.
- Staffing variables must be non-negative.
- Staffing assignments must be whole numbers.

#### Illustrative Cost Assumptions

| Employee Type | Cost Score per Employee-Shift |
|---|---:|
| Regular Employee | 1 |
| Temporary Employee | 2 |

**Objective Function:**

Minimize:

`Total Cost Score = Regular Employee-Shifts + 2 × Temporary Employee-Shifts`

The cost score is a relative modeling assumption, not an actual labor cost in euros.

#### Optimization Results

| Metric | Optimized Result |
|---|---:|
| Regular Employee-Shifts | 29 |
| Temporary Employee-Shifts | 3 |
| Total Scheduled Employee-Shifts | 32 |
| Total Required Employee-Shifts | 32 |
| Optimized Cost Score | 35 |

The solution covers all modeled daily staffing requirements while respecting the maximum regular-staff availability constraint.

Temporary staffing is assigned only where modeled demand exceeds regular staffing capacity.

This is a simplified single-shift workforce allocation scenario, not an employee-level production roster.

## Power BI Dashboard

An interactive Power BI report was created to visualize workload, picking-wave reconciliation, and workforce optimization results.

### Dashboard KPIs

- Total Ordered Units: **228,195**
- Total Picking Waves: **9,707**
- Waves With Quantity Differences: **2,313**
- Required Employee-Shifts: **32**
- Temporary Employee-Shifts: **3**

### Dashboard Visualizations

**Daily Customer Order Volume**

Displays historical daily order-arrival workload and demand fluctuations.

**Hourly Customer Order Workload**

Highlights order-arrival patterns and identifies the highest cumulative order-creation hour.

**Optimized Staffing Allocation**

Shows the allocation of regular and temporary staff across seven observed planning dates.

**Picking Wave Reconciliation Status**

Compares waves with matching picking and ordered quantities against waves showing quantity differences.

## Key Business Insights

**1. Warehouse demand varies across time.**

Analyzing customer orders by date and hour provides visibility into workload patterns that can support capacity planning.

**2. Early-morning order arrivals are important.**

The highest cumulative order-arrival volume was recorded during the 07:00–07:59 interval.

**3. Wave quantity differences require investigation.**

Approximately 23.83% of picking waves showed lower recorded picking quantities than ordered quantities. Understanding the operational reasons would require additional validation of the dataset and workflow.

**4. Total staffing capacity does not guarantee daily coverage.**

Even with 35 potential regular employee-shifts across the selected dates, two individual dates showed staffing shortages.

**5. Optimization supports structured staffing decisions.**

The model demonstrated how 29 regular and three temporary employee-shifts could cover the modeled requirement of 32 employee-shifts across seven observed dates.

## Project Files

```text
Warehouse-Workforce-Shift-Optimization/
│
├── Warehouse_Workforce_Planning.xlsx
│
├── powerbi/
│   └── Warehouse_Workforce_Dashboard.pbix
│
├── reports/
│   └── screenshots/
│       └── workforce_overview.png
│
└── README.md
```

The Excel workbook contains the Power Query analysis, capacity planning calculations, and Solver model.

The Power BI file contains the interactive dashboard and analytical measures.

The screenshot provides a quick visual overview of the report without requiring Power BI Desktop.

Original source data is available from the Mendeley Data link provided above.

## Limitations and Assumptions

This project is intended as an operational analytics and scenario-based optimization portfolio demonstration.

Important limitations include:

- The source dataset represents a footwear manufacturing warehouse, not an actual DHL or third-party logistics workforce operation.
- No verified employee productivity rates or actual workforce schedules were available.
- Picking productivity, productive shift hours, staffing availability, and labor cost scores were modeled assumptions.
- Daily customer-order volume was used as a simplified proxy for daily picking workload.
- Order creation timestamps do not establish when physical picking was performed.
- The staffing optimization covers seven selected observed dates rather than a complete workforce scheduling period.
- The model does not incorporate individual employee availability, rest requirements, employee skills, overtime rules, or all applicable working-time regulations.
- Differences between ordered and picking quantities are not automatically evidence of warehouse processing errors.
- The optimized staffing data exported for Power BI is a static Solver-result snapshot and must be updated if the optimization is rerun.

The analysis demonstrates a reproducible decision-support workflow, but the staffing recommendations would require operational validation before real-world implementation.

## Future Improvements

Potential extensions include:

- Using actual picking completion timestamps and labor-hour data
- Estimating employee productivity from verified operational records
- Incorporating employee-level availability and shift preferences
- Adding labor cost, overtime, and working-time constraints
- Modeling backlog and order-processing deadlines
- Testing different productivity and demand scenarios
- Automating data refresh and Solver result exports
- Comparing planned staffing against actual operational outcomes

## Skills Demonstrated

- Warehouse workload analysis
- Inventory and picking-wave reconciliation
- Excel data modeling
- Power Query transformations
- Workforce capacity planning
- Integer optimization with Excel Solver
- DAX calculations
- Power BI dashboard development
- Operational KPI reporting
- Data validation and analytical interpretation

## Data Attribution

Dataset: *Order Picking Dataset from a Warehouse of a Footwear Manufacturing Company*

Creator: Rodrigo Furlan de Assis

Published: December 2024

DOI: https://doi.org/10.17632/pf2w725pw3.1

License: CC BY 4.0

This project uses selected published warehouse records and performs additional aggregation, reconciliation, analysis, and scenario-based workforce modeling. The project is an independent portfolio demonstration and is not affiliated with the dataset creator or the warehouse operator.

---

**Project Focus:** Warehouse Operations Analytics | Workforce Capacity Planning | Shift Optimization | Excel | Power BI
