# UK Online Retailer: Sales and Customer Value

**Niche:** E-commerce / retail  
**Result in one line:** Revenue is flat year on year, Nov is the peak, and 22% of customers generate 69% of revenue.

| Report | Excel dashboard | Cleaning log |
|---|---|---|
| [report.pdf](report.pdf) | [dashboard.xlsx](dashboard.xlsx) | [cleaning_log.csv](cleaning_log.csv) |

## 1. The business problem

An online gift retailer wants to know how its revenue is moving, which countries, products and customers matter most, and which good customers are drifting away.

Questions to answer:

- How is revenue trending, and is there seasonality?
- Which countries, products and customers carry the revenue?
- Who are the best customers, and who is at risk of lapsing?

## 2. The data

- **Source:** [UCI Machine Learning Repository, Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (public)
- **What it contains:** 1,067,371 invoice lines on two Excel sheets (a zip file), 1 Dec 2009 to 9 Dec 2011, 8 columns.
- **Raw data was never modified.** All cleaning is done on a copy and logged.

## 3. Key numbers

| Metric | Value |
|---|---|
| Total Revenue | 18,855,534 (Gross 20.5M less returns/credits 1.6M) |
| Records analysed | 1,033,036 |
| Distinct invoices | 53,628 |
| Revenue per invoice | 510.92 (average over 40,078 sales invoices; 13,550 credit/return invoices excluded) |
| Unique customers | 5,942 |
| Period covered | Dec 2009 - Dec 2011 (738 days) |
| Latest full month | 1,456,146 (+36.2% vs prior month (Oct 2011)) |
| Repeat customers | 72.4% (bought on 2+ occasions (4,255 of 5,878)) |

## 4. Data quality and cleaning

Every step is in [cleaning_log.csv](cleaning_log.csv) and in the dashboard's Cleaning Log sheet.

| Step | What was found or done | Rows / cells | Why |
|---|---|---|---|
| Load | Received 1,067,371 rows x 8 columns | 1067371 | Starting point: what was received. |
| Trim text | Removed stray leading/trailing/double spaces | 247907 | Stray spaces make identical values look different and split counts. |
| Placeholders -> missing | Converted placeholders such as '', 'N/A', '-' to true missing values | 878 | Placeholders such as 'N/A' or '-' typed as text would be counted as real values. |
| Restore integer type | Whole-number columns held as decimals only because of blanks: Customer ID | 1 | Whole numbers (IDs, codes) showing as 123.0 look wrong and break joins. |
| Remove duplicates | Dropped 34,335 exact duplicate row(s) (3.2%) | 34335 | Duplicate lines inflate totals and rates. |
| Derived measure | Created 'Revenue' = Quantity x Price (no revenue column was supplied) | 1033036 | The metric needed was not supplied, so it was built from existing columns. |
| Label missing categories | 'Country': 752 blank(s) labelled 'Unknown' (kept visible, not dropped) | 752 | Missing categories stay visible as 'Unknown' instead of being silently dropped. |
| Numeric blanks kept | Missing numbers are NOT imputed (no invented data); analyses use available values. Customer ID: 235,151 | 235151 | No imputation: an invented number is not data. Analyses use the values that exist. |
| Result | Clean table: 1,033,036 rows x 9 columns (34,335 rows removed in total) | 1033036 | Table used for all analysis. |

**Data quality score 87/100 (Good).** Raw file: 1,067,371 rows x 8 columns, 2.9% of cells empty, 34,335 duplicate rows. No high-severity issues.

## 5. How the analysis was done

- Revenue was not supplied, so it was derived as Quantity x Price. Returns and credits are netted: gross sales 20.5M less 1.6M of returns gives 18.9M net.
- Trend, seasonality and the forecast use complete months only. The last, partial month (Dec 2011) is left out so it does not look like a collapse.
- Concentration (Pareto) was measured by country, product and customer.
- Customers were segmented with RFM (recency, frequency, monetary value).

## 6. Findings

### 1. Strong seasonality: Nov peaks, Feb is the low point

Nov runs at 1.87x an average month and Feb at 0.67x - a swing of 120% of the average. This pattern repeats across the 24 complete months analysed.

![Strong seasonality: Nov peaks, Feb is the low point](charts/F04_pattern.png)

**So what:** Plan inventory, staffing and campaigns around Nov; use Feb for maintenance, tests or promotions to lift demand.

### 2. Revenue by Country: 'United Kingdom' leads

Country: 'United Kingdom' leads with 16.0M (84.8% of total revenue); the top 3 account for 90.9%. 'Saudi Arabia' contributes least among positive groups (131.2, 0.0%). 1 group(s) are net negative (returns/credits exceed sales).

![Revenue by Country: 'United Kingdom' leads](charts/F06_breakdown.png)

**So what:** Country is highly concentrated: protect the 'United Kingdom' base and test whether growth in smaller groups is being under-served.

### 3. RFM segmentation: a small group of champions carries the revenue

Champions are 22.4% of customers (1,316) but generate 68.7% of revenue. 684 lapsed or at-risk customers hold 9.6% of historic revenue and have been quiet for ~360 days on average. 16.1% of customers are already lost.

![RFM segmentation: a small group of champions carries the revenue](charts/F09_rfm.png)

**So what:** Launch a win-back campaign for the lapsed high-value and at-risk groups (offer + personal outreach), and a recognition/loyalty programme to keep Champions.

### 4. Top 10% of customers drive 63% of revenue

Across 5,843 distinct customers, the top 10% generate 63.0% and the top 20% generate 76.6% of revenue. 1,384 customers (23.7%) are needed to reach 80%. The single largest is '18102' at 3.5%.

![Top 10% of customers drive 63% of revenue](charts/F07_pareto.png)

**So what:** Concentration risk is high: assign owners to the top accounts/items, monitor them weekly and diversify the long tail.

### 5. Returns/credits remove 7.9% of gross revenue

19,108 lines (1.8%) are negative in 'Revenue', totalling -1.6M against 20.5M of positive sales. Headline figures above are NET of these returns/credits.

**So what:** Review the main causes of returns and cancellations; each point of return rate recovered goes straight to net revenue.

### 6. Weekday pattern: Thu is busiest, Sat quietest

Thu averages 1.44x a typical day and Sat 0.00x (144% swing between best and worst weekday).

![Weekday pattern: Thu is busiest, Sat quietest](charts/F05_pattern.png)

**So what:** Align staffing and scheduling with the weekly rhythm: put extra capacity/attention on Thu and schedule planned work on Sat.

### 7. Outlook: about 642.1K per month over the next 6 months (not back-tested: short history)

Using Holt-Winters exponential smoothing with seasonality, the next 6 months are projected at an average of 642.1K per month (approximate range 526.6K to 757.6K). It could not be back-tested because the history is too short for a seasonal hold-out, so treat it as indicative.

**So what:** Use the central projection for planning and the lower bound for budgeting; refresh the forecast as each new period closes.

## 7. Recommendations, in order

1. Plan inventory, staffing and campaigns around Nov; use Feb for maintenance, tests or promotions to lift demand.  
   *Basis: Strong seasonality: Nov peaks, Feb is the low point*
2. Country is highly concentrated: protect the 'United Kingdom' base and test whether growth in smaller groups is being under-served.  
   *Basis: Revenue by Country: 'United Kingdom' leads*
3. Launch a win-back campaign for the lapsed high-value and at-risk groups (offer + personal outreach), and a recognition/loyalty programme to keep Champions.  
   *Basis: RFM segmentation: a small group of champions carries the revenue*
4. Concentration risk is high: assign owners to the top accounts/items, monitor them weekly and diversify the long tail.  
   *Basis: Top 10% of customers drive 63% of revenue*
5. Review the main causes of returns and cancellations; each point of return rate recovered goes straight to net revenue.  
   *Basis: Returns/credits remove 7.9% of gross revenue*
6. Align staffing and scheduling with the weekly rhythm: put extra capacity/attention on Thu and schedule planned work on Sat.  
   *Basis: Weekday pattern: Thu is busiest, Sat quietest*
7. Use the central projection for planning and the lower bound for budgeting; refresh the forecast as each new period closes.  
   *Basis: Outlook: about 642.1K per month over the next 6 months (not back-tested: short history)*

## 8. Limits of this analysis

- 22.8% of invoice lines have no Customer ID (2.6M of the 18.9M revenue, 13.6%). Customer-level findings (RFM, top customers) therefore cover only the lines that have an ID.
- Customer counts differ slightly by definition: 5,942 customers with any ID, 5,878 with positive revenue, 5,843 with positive net revenue. The report states which one each figure uses.
- The forecast is not back-tested because only two years of history exist.
- Saturday has almost no trading (402 lines), so its weekday index is about 0.

## 9. What I would ask the client next

- What causes the returns (damage, wrong item, seasonal gifts)? They remove 7.9% of gross revenue.
- Are the lines without a Customer ID walk-in or wholesale sales? That decides whether to count them in customer value.
- Do you have product cost data? Revenue is shown, but margin would change which products matter.

## 10. Checks before delivery

Headline figures were recomputed independently with SQL (DuckDB), and the Excel workbook was recalculated in Excel and compared with the Python numbers. Result: **40 checks passed, 0 failed, 0 warnings.**

[Back to portfolio](../../README.md)
