# Financial KPI & Executive Dashboard

## Project Overview
An interactive Power BI dashboard designed to analyze financial performance, profitability, budget variances, and year-over-year revenue growth.

## Dashboard Preview

![Executive Dashboard](dashboard-preview.png.png)

## Technologies Used
- Microsoft Power BI Desktop
- Power Query (M)
- DAX
- CSV Data
- Financial Data Modeling
- GitHub

## Dataset
The project uses a synthetic financial dataset containing 576 monthly product-region records covering 2024 and 2025.

- 4 regions
- 6 products
- 3 product categories
- Revenue, COGS and operating expenses
- Actual and budgeted financial figures

## Key Features
- 14 DAX measures for financial performance analysis
- Calendar dimension with a one-to-many relationship
- Interactive year-based filtering
- Monthly actual vs. budget revenue analysis
- Regional revenue performance
- Product-level operating profitability
- Category-level budget variance analysis

## Key Findings — 2025

| Financial KPI | Result |
|---|---:|
| Total Revenue | $22.18M |
| Gross Profit | $8.09M |
| Operating Profit | $4.51M |
| Operating Profit Margin | 20.34% |
| Year-over-Year Revenue Growth | 20.61% |
| Revenue Above Budget | $493,602.17 |
| Revenue Variance | 2.28% |
| Operating Profit Above Budget | $26,100.55 |

## How to Run
1. Download the PBIX file and CSV dataset from this repository.
2. Open the PBIX file using Microsoft Power BI Desktop.
3. To refresh the data, update the CSV file path through Transform Data > Data Source Settings.
4. Use the Year slicer to explore financial performance.

## Project Files
- `Financial_KPI_Executive_Dashboard.pbix` — Power BI report
- `financial_kpi_dataset.csv` — Synthetic financial dataset
- `dashboard-preview.png.png` — Dashboard screenshot

## Limitations
This project uses fictional financial data for portfolio and educational purposes. The results do not represent the actual financial performance of any organization.

## Author
Vineela Gurram

[GitHub Profile](https://github.com/vineelagurram)
