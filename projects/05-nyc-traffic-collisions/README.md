# NYC Traffic Collisions

**Niche:** Public safety / open data  
**Result in one line:** About 1,750 crashes a week, steady. Friday is busiest; 'traffic control disregarded' means 1.7x the injuries.

| Report | Excel dashboard | Cleaning log |
|---|---|---|
| [report.pdf](report.pdf) | [dashboard.xlsx](dashboard.xlsx) | [cleaning_log.csv](cleaning_log.csv) |

## 1. The business problem

A city safety team wants to know when and where crashes happen and which factors make them more injurious, to aim prevention where it helps most.

Questions to answer:

- When do crashes happen (week, weekday, hour)?
- Where are they concentrated?
- Which factors make crashes more injurious?

## 2. The data

- **Source:** [NYC Open Data, Motor Vehicle Collisions - Crashes](https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95) (public)
- **What it contains:** 50,000 crash records pulled through the open-data API from 1 Jan 2024 (the pull ends 19 Jul 2024), 29 columns.
- **Raw data was never modified.** All cleaning is done on a copy and logged.

## 3. Key numbers

| Metric | Value |
|---|---|
| Records analysed | 50,000 |
| Total Number Of Persons Injured | 28,992 (0.58 per incident) |
| Total Number Of Motorist Injured | 20,537 (0.41 per incident) |
| Period covered | Jan 2024 - Jul 2024 (200 days) |
| Latest full week | 1,737 (+6.7% vs prior week (01 Jul 2024)) |

## 4. Data quality and cleaning

Every step is in [cleaning_log.csv](cleaning_log.csv) and in the dashboard's Cleaning Log sheet.

| Step | What was found or done | Rows / cells | Why |
|---|---|---|---|
| Load | Received 50,000 rows x 29 columns | 50000 | Starting point: what was received. |
| Trim text | Removed stray leading/trailing/double spaces | 61039 | Stray spaces make identical values look different and split counts. |
| Placeholders -> missing | Converted placeholders such as '', 'N/A', '-' to true missing values | 50043 | Placeholders such as 'N/A' or '-' typed as text would be counted as real values. |
| Drop empty columns | Dropped 6 column(s) that are >= 90% empty: contributing_factor_vehicle_3, contributing_factor_vehicle_4, contributing_factor_vehicle_5, vehicle_type_code_3, vehicle_type_code_4, vehicle_type_code_5 | 6 | Columns that are 90% or more empty add noise, not information. |
| Dates stored as text | Parsed to real dates: crash_date | 1 | Real dates are needed for trend and seasonality work. |
| Derived measure | Created 'crash_hour' (hour of day 0-23) from clock time 'crash_time' | 50000 | The metric needed was not supplied, so it was built from existing columns. |
| Unify category spelling | 'vehicle_type_code1': merged 49 spelling/case variant(s) | 154 | The same value spelled several ways splits the counts. |
| Unify category spelling | 'vehicle_type_code2': merged 59 spelling/case variant(s) | 183 | The same value spelled several ways splits the counts. |
| Restore integer type | Whole-number columns held as decimals only because of blanks: zip_code | 1 | Whole numbers (IDs, codes) showing as 123.0 look wrong and break joins. |
| Label missing categories | 'borough': 15,483 blank(s) labelled 'Unknown' (kept visible, not dropped) | 15483 | Missing categories stay visible as 'Unknown' instead of being silently dropped. |
| Label missing categories | 'contributing_factor_vehicle_2': 43,957 blank(s) labelled 'Unknown' (kept visible, not dropped) | 43957 | Missing categories stay visible as 'Unknown' instead of being silently dropped. |
| Numeric blanks kept | Missing numbers are NOT imputed (no invented data); analyses use available values. zip_code: 15,501; latitude: 3,033; longitude: 3,033 | 21567 | No imputation: an invented number is not data. Analyses use the values that exist. |
| Result | Clean table: 50,000 rows x 24 columns (0 rows removed in total) | 50000 | Table used for all analysis. |

**Data quality score 55/100 (Poor).** Raw file: 50,000 rows x 29 columns, 29.9% of cells empty, 0 duplicate rows. 8 high-severity issue(s): vehicle_type_code_5 - mostly empty; contributing_factor_vehicle_5 - mostly empty; vehicle_type_code_4 - mostly empty.

## 5. How the analysis was done

- Dates were parsed and an hour-of-day column was built from the clock time.
- Spelling variants of vehicle types were merged (49 and 59 variants) so the same vehicle is not counted as several.
- Injuries per crash were compared across contributing factors, with the overall average as the reference line.
- Heavy missing data was reported as a finding in itself: 31% of crashes have no borough.

## 6. Findings

### 1. Incidents trend is broadly flat (+6.3% recent vs early)

The incidents trend by week is broadly flat: the latest complete week (08 Jul 2024) came in at 1,737, +6.7% versus the prior week. The strongest week was 20 May 2024 (1,919); the weakest was 22 Apr 2024 (1,510). The last 7 weeks average +6.3% against the first 7. The final week (15 Jul 2024) is incomplete - data ends 19 Jul 2024 - so it is excluded from growth and forecast figures.

![Incidents trend is broadly flat (+6.3% recent vs early)](charts/F01_trend.png)

**So what:** Volume is stable at roughly 1,748 per week: reducing it needs targeted action on the main contributors below, not general measures.

### 2. Peak activity around 16:00; quietest at 03:00

The busiest hours are 16:00, 17:00, 15:00 (1.5x the hourly average at the peak). 03:00 is the quietest (0.4x).

![Peak activity around 16:00; quietest at 03:00](charts/F04_pattern.png)

**So what:** Concentrate monitoring, enforcement or staffing in the peak window; the off-peak hours offer room for maintenance.

### 3. Weekday pattern: Fri is busiest, Sun quietest

Fri averages 1.09x a typical day and Sun 0.94x (15% swing between best and worst weekday).

![Weekday pattern: Fri is busiest, Sun quietest](charts/F03_pattern.png)

**So what:** Align staffing and scheduling with the weekly rhythm: put extra capacity/attention on Fri and schedule planned work on Sun.

### 4. Number Of Persons Injured differs most by Contributing Factor Vehicle 1: 'Traffic Control Disregarded' is 1.7x the overall level

Average number of persons injured per incident is 1.00 for Contributing Factor Vehicle 1 = 'Traffic Control Disregarded' versus 0.58 overall (1.7x), and lowest for 'Passing Too Closely' (0.21). Contributing Factor Vehicle 1 explains 3.5% of the variation in number of persons injured.

![Number Of Persons Injured differs most by Contributing Factor Vehicle 1: 'Traffic Control Disregarded' is 1.7x the overall level](charts/F10_measure.png)

**So what:** Dig into why 'Traffic Control Disregarded' is worse on number of persons injured; target prevention/improvement there first, and copy the practices of 'Passing Too Closely'.

### 5. Number Of Motorist Injured differs most by Contributing Factor Vehicle 2: 'Unsafe Speed' is 2.5x the overall level

Average number of motorist injured per incident is 1.03 for Contributing Factor Vehicle 2 = 'Unsafe Speed' versus 0.41 overall (2.5x), and lowest for 'Unknown' (0.37). Contributing Factor Vehicle 2 explains 2.4% of the variation in number of motorist injured.

![Number Of Motorist Injured differs most by Contributing Factor Vehicle 2: 'Unsafe Speed' is 2.5x the overall level](charts/F13_measure.png)

**So what:** Dig into why 'Unsafe Speed' is worse on number of motorist injured; target prevention/improvement there first, and copy the practices of 'Unknown'.

### 6. 31% of incidents have no borough recorded

Borough: 'Unknown' leads with 15.5K (31.0% of total incidents); the top 3 account for 74.2%. 'STATEN ISLAND' contributes least among positive groups (1,455, 2.9%).

![31% of incidents have no borough recorded](charts/F05_breakdown.png)

**So what:** 31% of incidents carry no usable 'Borough' value: fix capture at source before relying on this split.

### 7. Top 10% of contributing factor vehicle 1 drive 65% of incidents

Across 55 distinct contributing factor vehicle 1 values, the top 10% generate 65.0% and the top 20% generate 83.1% of incidents. 10 contributing factor vehicle 1 values (18.2%) are needed to reach 80%. The single largest is 'Driver Inattention/Distraction' at 32.5%.

![Top 10% of contributing factor vehicle 1 drive 65% of incidents](charts/F07_pareto.png)

**So what:** A few contributing factor vehicle 1 account for most incidents: target prevention/service effort at the top ones first, then review the rest.

### 8. Outlook: about 1,829 per week over the next 6 weeks (high confidence)

Using Holt-Winters exponential smoothing (damped trend), the next 6 weeks are projected at an average of 1,829 per week (approximate range 1,608 to 2,051). A back-test on the most recent periods had an average error of 5%.

**So what:** Use the central projection for planning and the lower bound for budgeting; refresh the forecast as each new period closes.

## 7. Recommendations, in order

1. Volume is stable at roughly 1,748 per week: reducing it needs targeted action on the main contributors below, not general measures.  
   *Basis: Incidents trend is broadly flat (+6.3% recent vs early)*
2. Concentrate monitoring, enforcement or staffing in the peak window; the off-peak hours offer room for maintenance.  
   *Basis: Peak activity around 16:00; quietest at 03:00*
3. Align staffing and scheduling with the weekly rhythm: put extra capacity/attention on Fri and schedule planned work on Sun.  
   *Basis: Weekday pattern: Fri is busiest, Sun quietest*
4. Dig into why 'Traffic Control Disregarded' is worse on number of persons injured; target prevention/improvement there first, and copy the practices of 'Passing Too Closely'.  
   *Basis: Number Of Persons Injured differs most by Contributing Factor Vehicle 1: 'Traffic Control Disregarded' is 1.7x the overall level*
5. Dig into why 'Unsafe Speed' is worse on number of motorist injured; target prevention/improvement there first, and copy the practices of 'Unknown'.  
   *Basis: Number Of Motorist Injured differs most by Contributing Factor Vehicle 2: 'Unsafe Speed' is 2.5x the overall level*
6. 31% of incidents carry no usable 'Borough' value: fix capture at source before relying on this split.  
   *Basis: 31% of incidents have no borough recorded*
7. A few contributing factor vehicle 1 account for most incidents: target prevention/service effort at the top ones first, then review the rest.  
   *Basis: Top 10% of contributing factor vehicle 1 drive 65% of incidents*
8. Use the central projection for planning and the lower bound for budgeting; refresh the forecast as each new period closes.  
   *Basis: Outlook: about 1,829 per week over the next 6 weeks (high confidence)*

## 8. Limits of this analysis

- Data quality is 55/100 (poor): many fields are empty, and borough is missing for 31% of crashes. Location findings are therefore less reliable than time findings.
- The pull is the first 50,000 records of 2024 (to 19 Jul), not the whole year, so seasonality across the year cannot be shown.
- Counts are not rates: without traffic volume, a busy street can look dangerous only because it is busy.

## 9. What I would ask the client next

- Can the missing borough and location fields be filled from the raw crash reports?
- Is traffic volume data available, to turn crash counts into crash rates?
- Which interventions are already planned? Findings can then be matched to what is actionable.

## 10. Checks before delivery

Headline figures were recomputed independently with SQL (DuckDB), and the Excel workbook was recalculated in Excel and compared with the Python numbers. Result: **44 checks passed, 0 failed, 0 warnings.**

[Back to portfolio](../../README.md)
