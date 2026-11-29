# Data Analyst Portfolio

Five complete analyses on real, public datasets. Each project goes from a business problem to a clear recommendation, with the report, the Excel dashboard and the cleaning log so every number can be checked.

> These are practice projects on public data, not paid client work. Findings describe those datasets only.

## Projects

| # | Project | Business question | Headline result |
|---|---|---|---|
| 01 | [UK Online Retailer: Sales and Customer Value](projects/01-uk-online-retailer-sales-and-customers/) | Where does revenue come from and who is drifting away? | Revenue is flat year on year, November is the peak, and 22% of customers generate 69% of revenue |
| 02 | [Telecom Customer Churn](projects/02-telecom-customer-churn/) | Who is leaving and where should retention money go? | 26.5% churn; month-to-month contracts churn at 43% and hold 89% of all churn |
| 03 | [HR Employee Attrition](projects/03-hr-employee-attrition/) | Why do employees leave and who is at risk? | 16.6% left; attrition is 54% at 2 projects, 1.1% at 3 and 100% at 7 |
| 04 | [Bank Telemarketing Campaign](projects/04-bank-telemarketing-campaign/) | Which customers should be called first? | 11.3% subscribe; contacts with a successful earlier campaign convert at 65% |
| 05 | [NYC Traffic Collisions](projects/05-nyc-traffic-collisions/) | When do crashes happen and what makes them more injurious? | Steady ~1,750 crashes a week; "traffic control disregarded" means 1.7x the injuries |

## What every project contains

Each project folder has a case study (`README.md`) with the same ten sections:

1. The business problem
2. The data (public source link)
3. Key numbers
4. Data quality and cleaning, with the reason for every step
5. How the analysis was done
6. Findings, with a chart and a "so what" for each
7. Recommendations in priority order
8. Limits of the analysis
9. What I would ask the client next
10. Checks before delivery

Plus `report.pdf` (the client report), `dashboard.xlsx` (Excel dashboard with live formulas), `cleaning_log.csv`, and where the file is small enough, `data/cleaned_data.csv`.

## How the work is done

- **Raw data is never changed.** Cleaning is done on a copy and every step is logged.
- **No invented numbers.** Missing values are left missing, not guessed.
- **Net, not gross.** Returns and credits are netted so revenue is not overstated.
- **Association is not causation.** Drivers are described as "goes with", with a suggested test.
- **Verified before delivery.** Headline figures are recomputed independently with SQL and the Excel formulas are recalculated and compared.
- **Limits are stated.** Each case study says what the data cannot show.

## Skills and tools

- **Data cleaning and analysis:** Python (pandas, NumPy, SciPy, statsmodels, scikit-learn)
- **SQL:** DuckDB, used to verify results
- **Excel:** dashboards with live formulas and native charts
- **Analysis methods:** trend and seasonality, forecasting, RFM customer segmentation, Pareto/concentration analysis, churn and conversion driver analysis, risk segments, data-quality scoring
- **Reporting:** PDF reports with findings, actions and limitations

## Data sources

UCI Machine Learning Repository (Online Retail II, Bank Marketing), IBM sample data (Telco Customer Churn), PyCaret sample datasets (employee), NYC Open Data (Motor Vehicle Collisions).
