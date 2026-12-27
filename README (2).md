# IT Project Management & Resource Utilization Dashboard (Excel)

An end-to-end Excel analytics project: messy timesheet export, cleaned with Power Query, modelled with tables, analysed with 12 PivotTables and presented in an interactive dashboard with slicers.

![Dashboard](images/dashboard.png)

## Business problem
A PMO needs to answer four questions quickly:
1. Which projects are over budget or running late?
2. Who is overloaded and who has spare capacity?
3. Where is overtime concentrated and what does it cost?
4. Is revenue and gross margin healthy?

## Dataset
Simulated IT PMO data (not real company data).
- 25,000 timesheet entries, 12 projects, 60 employees
- Period: 01-Jan-2026 to 17-Nov-2026 (226 working days)
- Raw file has 76 logged data quality problems (see `Cleaning_Log` sheet)

## Workflow
`Raw data -> Cleaning (Power Query) -> Data model (Tables) -> PivotTables -> Dashboard -> Insights`

| Stage | What was done |
|---|---|
| Cleaning | Removed junk/blank/repeated header/TOTAL rows, 170 duplicate entries, fixed text dates and numbers (mixed formats, currency symbols), standardized categories, handled blanks, negatives, outliers and orphan IDs, recalculated derived columns. Every decision is documented in the Cleaning Log. |
| Data model | Structured tables, named ranges and a Settings sheet (capacity hours, thresholds) |
| Analysis | Project analysis (budget variance, delay days, risk) and employee analysis (utilization, status), built with SUMIFS, INDEX/MATCH and structured references |
| Pivots | 12 PivotTables feeding the dashboard |
| Dashboard | 6 KPI cards (GETPIVOTDATA), 6 charts, 4 slicers (Quarter, Project Type, Manager, Department) |
| Insights | 12 findings with evidence and recommended actions |

## Key definitions
- Utilization % = Hours Logged / 1,808 capacity hours (8 hrs x 226 days)
- Overloaded: above 105%. Under-utilized: below 85%
- Risk: High if delay > 30 days or cost overrun > 10%. Medium if delay > 15 days or overrun > 5%

## Key results
| Metric | Value |
|---|---|
| Total hours logged | 104,227 |
| Overtime hours | 8,375.5 (8.0% of hours) |
| Revenue | INR 153.7M |
| Gross margin | 37.7% |
| Budget vs actual | INR 107.10M vs INR 107.25M (+0.14%) |
| Average utilization | 96.1% |
| Overloaded / Optimal / Under-utilized | 9 / 46 / 5 |
| Projects at High / Medium / Low risk | 4 / 6 / 2 |

## Top insights
- Total spend is on budget, but 6 of 12 projects are over budget (P004 +14.2%, P008 +12.5%).
- 9 of 12 projects are delayed. P002 and P009 are about 50 days late.
- Engineering and QA carry 83% of all overtime. Five people carry 31%.
- The project with the highest overtime (P004) is also the most over budget.
- Gross margin is 37.7%, but Business Analysis (19.5%), Security and Design earn much less.
- Three clients bring 51% of revenue.

## Repository structure
```
.
|-- README.md
|-- IT_PMO_Dashboard_Final.xlsx      Final workbook (Home, Raw_Data, Cleaned_Data, Cleaning_Log, Pivots, Dashboard, Insights)
|-- data/
|   |-- IT_PMO_Uncleaned_Dataset_25K.xlsx
|   `-- IT_Project_Management_Cleaned_Dataset_25K.xlsx
`-- images/
    |-- dashboard.png
    `-- home.png
```

## How to use
1. Download `IT_PMO_Dashboard_Final.xlsx` and open it in Excel (Microsoft 365 or Excel 2019+).
2. Start on the `Home` sheet and use the buttons to move between sheets.
3. On the `Dashboard`, click the slicers to filter. Budget Variance, Overloaded Staff and the Budget chart do not respond to slicers.

## Skills demonstrated
Excel, Power Query, PivotTables, Slicers, GETPIVOTDATA, SUMIFS / COUNTIFS, INDEX-MATCH, structured references, named ranges, data cleaning, KPI design, dashboard design, business storytelling.

## Author
Keerthana A | Aspiring Data Analyst
LinkedIn: add your profile link here
