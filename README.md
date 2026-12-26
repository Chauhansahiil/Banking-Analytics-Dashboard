# Banking Analytics Dashboard | Power BI

An interactive Power BI report for exploring customer demographics, account distribution, transaction behaviour, and account balances.

![Banking Analytics dashboard overview](assets/dashboard-overview.png)

## Project overview

This project organises banking data into customer, account, and transaction insights. The supplied Power BI report contains **two report pages** and uses a range of chart types to present key banking KPIs.

### Analysis areas

| Area | Questions explored | Suggested / included visual types |
|---|---|---|
| Customer demographics | How are customers distributed by gender, age group, and location? | Donut, column, map |
| Account overview | How many accounts are held by each account type, and what are their balances? | Bar, treemap, column |
| Transaction analysis | How does transaction volume and transaction amount change over time? | Line, area |
| Customer activity | Which customers have the highest transaction value? Which accounts may be inactive? | Top-N bar, table |

## KPI catalogue

The two supplied KPI reference files describe the following measures:

### Customer and account profile
- Customer gender distribution
- Customer distribution by age group
- Number of accounts by account type
- Customer location distribution

### Transactions and balances
- Transaction volume by transaction type (Credit / Debit)
- Monthly transaction amount
- Top customers by transaction value
- Average account balance
- Total balance by account type
- Inactive accounts (no transaction in the last 90 days)

![Project flow](assets/project-flow.png)

## Tools and technologies

- **Microsoft Power BI** — report building and data visualisation
- **DAX** — measures and calculated columns (examples are documented in the KPI reference sheets)
- **CSV** — KPI documentation / planning

## Repository contents

```text
.
├── Project.pbix
├── KAP2.csv
├── KPI 1.csv
├── README.md
└── assets/
    ├── dashboard-overview.png
    └── project-flow.png
```

## How to view the report

1. Download or clone this repository.
2. Open `Project.pbix` using Microsoft Power BI Desktop.
3. If Power BI prompts for a missing data source, configure the source used by the original report.
4. Refresh the report if the connected data is available.

## Data note

The report's KPI examples refer to a model table named `CombinedBankingDataset`. The files supplied with this project include the PBIX report and two KPI-planning CSV files (`KAP2.csv` and `KPI 1.csv`). These CSVs contain KPI descriptions, suggested visuals, and DAX / calculated-column examples; they are **not** the underlying row-level banking dataset. Add the source dataset separately if you intend others to refresh the report from scratch. Do not publish confidential or personally identifiable banking information.

## Possible future enhancements

- Add date, customer segment, and account-type slicers.
- Add month-over-month and year-over-year comparisons.
- Add drill-through pages for customer and account-level analysis.
- Include a data dictionary and documented refresh instructions.
- Add validated business definitions for each KPI.

---

*Built with Microsoft Power BI.*
