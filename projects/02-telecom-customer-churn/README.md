# Telecom Customer Churn

**Niche:** Telecom / subscription  
**Result in one line:** 26.5% of customers churn. Month-to-month contracts churn at 43% and hold 89% of all churn.

| Report | Excel dashboard | Cleaning log |
|---|---|---|
| [report.pdf](report.pdf) | [dashboard.xlsx](dashboard.xlsx) | [cleaning_log.csv](cleaning_log.csv) |

## 1. The business problem

A subscription telecom is losing customers. Retention budget is limited, so the question is who is leaving, why, and which group to act on first.

Questions to answer:

- What is the churn rate and which customer attributes go with it?
- Which segments hold most of the churn?
- Is the data strong enough to rank customers by risk?

## 2. The data

- **Source:** [IBM sample data, Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d) (public)
- **What it contains:** 7,043 customers, 21 columns: contract, tenure, services, charges and the churn flag.
- **Raw data was never modified.** All cleaning is done on a copy and logged.

## 3. Key numbers

| Metric | Value |
|---|---|
| Total Monthly Charges (currency not stated in the source) | 456,117 |
| Records analysed | 7,043 |
| Unique customers | 7,043 |
| Churn rate | 26.5% (1,869 of 7,043 customers) |

## 4. Data quality and cleaning

Every step is in [cleaning_log.csv](cleaning_log.csv) and in the dashboard's Cleaning Log sheet.

| Step | What was found or done | Rows / cells | Why |
|---|---|---|---|
| Load | Received 7,043 rows x 21 columns | 7043 | Starting point: what was received. |
| Trim text | Removed stray leading/trailing/double spaces | 11 | Stray spaces make identical values look different and split counts. |
| Placeholders -> missing | Converted placeholders such as '', 'N/A', '-' to true missing values | 11 | Placeholders such as 'N/A' or '-' typed as text would be counted as real values. |
| Numbers stored as text | Converted text to numeric: TotalCharges | 1 | Numbers held as text cannot be summed or averaged. |
| Numeric blanks kept | Missing numbers are NOT imputed (no invented data); analyses use available values. TotalCharges: 11 | 11 | No imputation: an invented number is not data. Analyses use the values that exist. |
| Result | Clean table: 7,043 rows x 21 columns (0 rows removed in total) | 7043 | Table used for all analysis. |

**Data quality score 94/100 (Excellent).** Raw file: 7,043 rows x 21 columns, 0.0% of cells empty, 0 duplicate rows. No high-severity issues.

## 5. How the analysis was done

- Churn rate was calculated overall, then for every attribute level against the overall rate.
- Groups were combined into segments to find where a single action reaches the most churn.
- A cross-validated model check (AUC 0.83) tests whether the attributes carry enough signal to rank customers by risk. It is a sanity check, not the deliverable.

## 6. Findings

### 1. Contract goes most strongly with churn (1.6x at 'Month-to-month')

Churn rate is 42.7% where Contract = 'Month-to-month' versus 26.5% overall (1.6x), and only 2.8% for 'Two year'. The 'Month-to-month' group is 55% of customers but 89% of all churn events.

![Contract goes most strongly with churn (1.6x at 'Month-to-month')](charts/F05_driver.png)

**So what:** Target Contract = 'Month-to-month' with a dedicated retention/mitigation play; it concentrates 89% of churn events. Track this segment's rate monthly.

### 2. Tenure goes most strongly with churn (2.0x at 'up to 6')

Churn rate moves with Tenure: above 60 -> 6.6% versus up to 6 -> 52.9% (overall 26.5%). The highest band is 2.0x the average and holds 42% of all events. Direction: higher values -> fewer churn.

![Tenure goes most strongly with churn (2.0x at 'up to 6')](charts/F06_driver.png)

**So what:** Target Tenure = 'up to 6' with a dedicated retention/mitigation play; it concentrates 42% of churn events. Track this segment's rate monthly.

### 3. Online Security goes most strongly with churn (1.6x at 'No')

Churn rate is 41.8% where Online Security = 'No' versus 26.5% overall (1.6x), and only 7.4% for 'No internet service'. The 'No' group is 50% of customers but 78% of all churn events.

![Online Security goes most strongly with churn (1.6x at 'No')](charts/F07_driver.png)

**So what:** Target Online Security = 'No' with a dedicated retention/mitigation play; it concentrates 78% of churn events. Track this segment's rate monthly.

### 4. Highest-impact segment: Contract = Month-to-month and Online Security = No

The churn rate in this group is 51.0% (1.9x the overall 26.5%); it covers 2,631 customers and 72% of all churn events. 4 more segment(s) show the same pattern (see table).

![Highest-impact segment: Contract = Month-to-month and Online Security = No](charts/F08_segment.png)

**So what:** Prioritise this segment for the first pilot: it is where an intervention removes the most events per effort.

### 5. Churn rate is 26.5%; the data carries a strong signal

Churn occurs in 26.5% of customers (1,869 of 7,043). The recorded attributes carry a strong predictive signal (cross-validated AUC 0.83), so it is realistic to rank records by likelihood and act on the top group.

![Churn rate is 26.5%; the data carries a strong signal](charts/F04_model.png)

**So what:** Build a scoring list from these factors and pilot the intervention on the top-scoring decile, comparing against a holdout group.

### 6. Monthly Charges by Internet Service: 'Fiber optic' leads

Internet Service: 'Fiber optic' leads with 283.3K (62.1% of total monthly charges). 'No' contributes least among positive groups (32.2K, 7.1%). Per customer, 'Fiber optic' is 1.4x the overall average.

![Monthly Charges by Internet Service: 'Fiber optic' leads](charts/F01_breakdown.png)

**So what:** Internet Service is highly concentrated: protect the 'Fiber optic' base and test whether growth in smaller groups is being under-served.

## 7. Recommendations, in order

1. Target Contract = 'Month-to-month' with a dedicated retention/mitigation play; it concentrates 89% of churn events. Track this segment's rate monthly.  
   *Basis: Contract goes most strongly with churn (1.6x at 'Month-to-month')*
2. Target Tenure = 'up to 6' with a dedicated retention/mitigation play; it concentrates 42% of churn events. Track this segment's rate monthly.  
   *Basis: Tenure goes most strongly with churn (2.0x at 'up to 6')*
3. Target Online Security = 'No' with a dedicated retention/mitigation play; it concentrates 78% of churn events. Track this segment's rate monthly.  
   *Basis: Online Security goes most strongly with churn (1.6x at 'No')*
4. Prioritise this segment for the first pilot: it is where an intervention removes the most events per effort.  
   *Basis: Highest-impact segment: Contract = Month-to-month and Online Security = No*
5. Internet Service is highly concentrated: protect the 'Fiber optic' base and test whether growth in smaller groups is being under-served.  
   *Basis: Monthly Charges by Internet Service: 'Fiber optic' leads*

## 8. Limits of this analysis

- One snapshot with no dates, so trends over time cannot be measured.
- Associations, not causes: a month-to-month contract goes with churn, but the data cannot prove the contract causes it.
- 11 blank TotalCharges values were left blank, not filled in.

## 9. What I would ask the client next

- What does a retention offer cost compared with a customer's lifetime value?
- Why do customers leave early: price, coverage, or service? The data shows who, not why.
- Can the first pilot target the top risk segment against a holdout group so the effect can be measured?

## 10. Checks before delivery

Headline figures were recomputed independently with SQL (DuckDB), and the Excel workbook was recalculated in Excel and compared with the Python numbers. Result: **42 checks passed, 0 failed, 0 warnings.**

[Back to portfolio](../../README.md)
