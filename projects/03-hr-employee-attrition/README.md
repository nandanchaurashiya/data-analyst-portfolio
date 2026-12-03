# HR Employee Attrition

**Niche:** Human resources  
**Result in one line:** 16.6% of employees left. Attrition is 54% at 2 projects, 1.1% at 3 and 100% at 7.

| Report | Excel dashboard | Cleaning log |
|---|---|---|
| [report.pdf](report.pdf) | [dashboard.xlsx](dashboard.xlsx) | [cleaning_log.csv](cleaning_log.csv) |

## 1. The business problem

HR wants to understand why employees leave and which groups are at highest risk, so retention effort goes where it matters.

Questions to answer:

- What is the attrition rate and which factors go with it?
- Which groups are at highest risk?
- Is workload a driver?

## 2. The data

- **Source:** [PyCaret sample datasets, employee](https://github.com/pycaret/pycaret/tree/master/datasets) (public)
- **What it contains:** 14,999 rows received, 11,991 after removing duplicates; satisfaction, evaluation, projects, hours, tenure, accidents, department, salary.
- **Raw data was never modified.** All cleaning is done on a copy and logged.

## 3. Key numbers

| Metric | Value |
|---|---|
| Records analysed | 11,991 |
| Total Work accident | 1,850 (0.15 per employee) |
| Attrition rate | 16.6% (1,991 of 11,991 employees) |

## 4. Data quality and cleaning

Every step is in [cleaning_log.csv](cleaning_log.csv) and in the dashboard's Cleaning Log sheet.

| Step | What was found or done | Rows / cells | Why |
|---|---|---|---|
| Load | Received 14,999 rows x 10 columns | 14999 | Starting point: what was received. |
| Remove duplicates | Dropped 3,008 exact duplicate row(s) (20.1%) - high share, verify the source | 3008 | Duplicate lines inflate totals and rates. |
| Result | Clean table: 11,991 rows x 10 columns (3,008 rows removed in total) | 11991 | Table used for all analysis. |

**Data quality score 84/100 (Good).** Raw file: 14,999 rows x 10 columns, 0.0% of cells empty, 3,008 duplicate rows. 1 high-severity issue(s): (all columns) - duplicate rows.

## 5. How the analysis was done

- 3,008 exact duplicate rows (20.1%) were removed. The share is high, so the cleaning log flags it for confirmation with the data owner.
- Attrition rate was compared across every factor, with numeric factors grouped into bands.
- Pairs of factors were combined into risk segments.

## 6. Findings

### 1. Number of projects goes most strongly with attrition (6.0x at '7')

Attrition rate is 100.0% where Number Project = '7' versus 16.6% overall (6.0x), and only 1.1% for '3'. The '7' group is 1% of employees but 7% of all attrition events.

![Number of projects goes most strongly with attrition (6.0x at '7')](charts/F04_driver.png)

**So what:** Target Number Project = '7' with a dedicated retention/mitigation play; it concentrates 7% of attrition events. Track this segment's rate monthly.

### 2. Satisfaction Level goes most strongly with attrition (2.9x at 'up to 0.43')

Attrition rate moves with Satisfaction Level: 0.59 to 0.73 -> 3.1% versus up to 0.43 -> 47.5% (overall 16.6%). The highest band is 2.9x the average and holds 60% of all events. Direction: higher values -> fewer attrition.

![Satisfaction Level goes most strongly with attrition (2.9x at 'up to 0.43')](charts/F05_driver.png)

**So what:** Target Satisfaction Level = 'up to 0.43' with a dedicated retention/mitigation play; it concentrates 60% of attrition events. Track this segment's rate monthly.

### 3. Years at the company goes most strongly with attrition (2.7x at '5')

Attrition rate is 45.4% where Time Spend Company = '5' versus 16.6% overall (2.7x), and only 0.0% for '7'. The '5' group is 9% of employees but 24% of all attrition events.

![Years at the company goes most strongly with attrition (2.7x at '5')](charts/F06_driver.png)

**So what:** Target Time Spend Company = '5' with a dedicated retention/mitigation play; it concentrates 24% of attrition events. Track this segment's rate monthly.

### 4. Highest-impact segment: Number Project = 2 and Time Spend Company = 3

The attrition rate in this group is 74.0% (4.5x the overall 16.6%); it covers 1,129 employees and 42% of all attrition events. 4 more segment(s) show the same pattern (see table).

![Highest-impact segment: Number Project = 2 and Time Spend Company = 3](charts/F07_segment.png)

**So what:** Prioritise this segment for the first pilot: it is where an intervention removes the most events per effort.

### 5. Attrition rate is 16.6%; the data carries a strong signal

Attrition occurs in 16.6% of employees (1,991 of 11,991). The recorded attributes carry a strong predictive signal (cross-validated AUC 0.98), so it is realistic to rank records by likelihood and act on the top group.

![Attrition rate is 16.6%; the data carries a strong signal](charts/F03_model.png)

**So what:** Build a scoring list from these factors and pilot the intervention on the top-scoring decile, comparing against a holdout group.

## 7. Recommendations, in order

1. Target Number Project = '7' with a dedicated retention/mitigation play; it concentrates 7% of attrition events. Track this segment's rate monthly.  
   *Basis: Number of projects goes most strongly with attrition (6.0x at '7')*
2. Target Satisfaction Level = 'up to 0.43' with a dedicated retention/mitigation play; it concentrates 60% of attrition events. Track this segment's rate monthly.  
   *Basis: Satisfaction Level goes most strongly with attrition (2.9x at 'up to 0.43')*
3. Target Time Spend Company = '5' with a dedicated retention/mitigation play; it concentrates 24% of attrition events. Track this segment's rate monthly.  
   *Basis: Years at the company goes most strongly with attrition (2.7x at '5')*
4. Prioritise this segment for the first pilot: it is where an intervention removes the most events per effort.  
   *Basis: Highest-impact segment: Number Project = 2 and Time Spend Company = 3*

## 8. Limits of this analysis

- A 20% duplicate rate is unusual. It should be checked with the data owner before the numbers are used for decisions.
- The dataset looks partly synthetic: a 100% attrition rate at 7 projects and a very high model signal (AUC 0.98) are cleaner than real HR data usually is. Treat it as a demonstration of the method.
- No dates, so attrition over time cannot be shown.

## 9. What I would ask the client next

- Were these leavers voluntary or not? Mixing the two hides the causes.
- How and when was satisfaction measured? If it was measured at exit, it is an effect and not a warning sign.
- Are the duplicate rows genuine (similar employees) or an export error?

## 10. Checks before delivery

Headline figures were recomputed independently with SQL (DuckDB), and the Excel workbook was recalculated in Excel and compared with the Python numbers. Result: **39 checks passed, 0 failed, 0 warnings.**

[Back to portfolio](../../README.md)
