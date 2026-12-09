# Indian IT headcount, revenue and revenue per employee, FY2019-20 to September 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25006596.svg)](https://doi.org/10.5281/zenodo.25006596)

Data behind the FastNus Group Research report **[Indian IT never stopped hiring. Its top five have added no net jobs since FY23](https://fastnusgroup.com/research/indian-it-hiring-headcount/)**, published 2026-12-02 (data as of 1 December 2026).

Year-end headcount and full-year US dollar revenue for TCS, Infosys, HCLTech, Wipro and Tech Mahindra from FY2019-20 to FY2025-26, built from the firms' fourth-quarter results releases, fact sheets and data sheets. combined.csv sums the five and adds net additions, growth rates and revenue per average employee in nominal dollars and at FY2025-26 US prices (deflated with the average US CPI-U for April to March). by_firm.csv holds the same measures for each firm and marks the three revenue values derived from a stated growth rate. latest_quarter.csv gives headcount at 31 March and 30 September 2026 and the latest attrition rate with its definition. projection.csv gives the central call and 80% range for combined headcount at 31 March 2027 and 2028. Wipro revenue is IT services segment revenue. Headcount is in people; revenue in USD million; revenue per employee in USD.

Coverage: India, 2019 to 2028.

## Files

### `data/combined.csv`
Five firms combined, by year

| Column | Meaning |
|---|---|
| `fy` | Financial year ending 31 March |
| `headcount` | Combined employees at year end |
| `net_change` | Change from the previous year end |
| `headcount_growth_pct` | Headcount growth, % |
| `revenue_usd_m` | Combined full-year revenue, USD million |
| `revenue_growth_pct` | Revenue growth, % |
| `rev_per_avg_employee_usd` | Revenue divided by average of opening and closing headcount, USD |
| `rev_per_avg_employee_fy26_usd` | Same, at FY2025-26 US prices |

### `data/by_firm.csv`
Headcount and revenue by firm and year

| Column | Meaning |
|---|---|
| `company` | Firm |
| `fy` | Financial year |
| `headcount` | Employees at year end |
| `net_change` | Change from previous year end |
| `revenue_usd_m` | Full-year revenue, USD million |
| `revenue_basis` | reported or derived |
| `rev_per_avg_employee_usd` | Revenue per average employee, USD |

### `data/latest_quarter.csv`
Headcount and attrition, March and September 2026

| Column | Meaning |
|---|---|
| `company` | Firm |
| `mar26` | Employees at 31 March 2026 |
| `sep26` | Employees at 30 September 2026 |
| `h1_change` | Change over the half year |
| `attrition_pct` | Latest twelve-month attrition, % |
| `attrition_basis` | How the firm defines it |

### `data/projection.csv`
Combined headcount, actual and projected

| Column | Meaning |
|---|---|
| `fy` | Financial year |
| `actual` | Reported combined headcount |
| `low` | Low end of 80% range |
| `mid` | Central projection |
| `high` | High end of 80% range |

## Method and sources

The method, every source with its locator, and the code-generated findings are set out in the report: https://fastnusgroup.com/research/indian-it-hiring-headcount/

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for any purpose, including commercially, if you credit FastNus Group Research and link to the report.

## How to cite

FastNus Group Research (2026). *Indian IT headcount, revenue and revenue per employee, FY2019-20 to September 2026* (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25006596
