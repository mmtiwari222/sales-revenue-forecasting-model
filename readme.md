# Sales & Revenue Forecasting Model (Excel)

An end-to-end Excel analytics project forecasting sales 6 months ahead using time-series methods, with data cleaning and an executive dashboard built on top.

## 🎯 Business Problem

Retail/distribution businesses need to plan inventory, staffing, and cash flow ahead of demand — but most teams only look backward (last month's sales report) instead of forward. Without a forecast, businesses either overstock (tying up cash) or understock (losing sales) around predictable seasonal peaks like festive season.

## 💡 What This Solves

- **Forward-looking planning** — a 6-month sales forecast (FORECAST.ETS) gives a concrete number to plan inventory and staffing against, instead of guessing from last year's memory
- **Seasonality-aware** — the model automatically detected a 12-month seasonal cycle in the data (festive-season spike each Oct-Dec) rather than assuming flat month-over-month growth
- **Confidence bounds** — each forecast month comes with a 95% confidence interval, so planning can account for uncertainty instead of treating the forecast as a guaranteed number
- **Channel & category mix** — region/category/channel breakdowns show where revenue and margin actually come from, which a single top-line sales number hides
- **Data trust** — a `Data_Quality_Flag` layer catches missing values, duplicate orders, and rows where Sales_Amount doesn't reconcile with Quantity × Unit_Price × (1-Discount) — a calculation error that would otherwise silently distort revenue

## 📊 Project Overview

9,000 sales transactions spanning January 2022 to December 2025 (4 years) — enough history for the forecasting model to detect both trend and seasonality.

## 🗂️ Workbook Structure

| Sheet | Purpose |
|---|---|
| `README` | Project overview, methodology, assumptions |
| `Dashboard` | KPI cards + trend/forecast chart + region/category/channel breakdowns |
| `Forecast` | 48 months of actuals + 6-month forecast with confidence intervals, seasonality & accuracy stats |
| `Summary_Analysis` | 4 formula-driven KPI tables — region, category, channel, top salespersons |
| `Monthly_Aggregation` | Helper sheet feeding the Forecast sheet |
| `Cleaned_Data` | 9,000 rows, fully formula-driven from `Raw_Data` with a `Data_Quality_Flag` column |
| `Raw_Data` | Original "as-imported" messy dataset |

## 🛠️ Key Excel Techniques Demonstrated

- **Data cleaning:** `TRIM`, `PROPER`, `VALUE`, `SUBSTITUTE` (currency stripping), multi-format date parsing, `IFERROR`
- **Calculation validation:** a `Recalc_Check` column that independently re-derives Sales_Amount and flags source-data rows where the numbers don't reconcile
- **Time-series forecasting:** `FORECAST.ETS`, `FORECAST.ETS.CONFINT` (confidence intervals), `FORECAST.ETS.SEASONALITY`, `FORECAST.ETS.STAT` (MASE accuracy metric)
- **Aggregation:** `SUMIFS`, `COUNTIFS` across multiple criteria, `EDATE`-based monthly bucketing
- **Dashboard design:** KPI cards, Line/Bar/Doughnut charts, formula-linked, restrained color palette

## 📈 Forecast Accuracy

MASE (Mean Absolute Scaled Error) of **0.41** — below 1.0 means the model outperforms a naive same-month-last-year forecast on this historical data, a reasonable basis for planning.

## 📁 Files

- `Sales_Revenue_Forecasting_Model.xlsx` — the workbook
- `raw_data.csv` — source messy dataset
- `cleaned_data.csv` — cleaned dataset (calculated values)

## ✅ Verification

All 162,408 formulas recalculated with 0 errors.

## 📸 Screenshots

### Dashboard
![Dashboard](screenshots/01_dashboard.png)

### Forecast Sheet
![Forecast](screenshots/03_forecast.png)

### Summary Analysis
![Summary Analysis](screenshots/02_summary_analysis.png)

### Cleaned Data (formula-driven)
![Cleaned Data](screenshots/04_cleaned_data_formulas.png)

## 👤 Author

Madanmohan Tiwari — Aspiring AI-Powered Data Analyst
[LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/mmtiwari222)

`#DataAnalyst` `#Excel` `#LearningInPublic`
