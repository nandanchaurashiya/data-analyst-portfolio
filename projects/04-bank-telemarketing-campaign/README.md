# Bank Telemarketing Campaign

**Niche:** Banking / marketing  
**Result in one line:** 11.3% of calls end in a term deposit. Contacts with a successful earlier campaign convert at 65%.

| Report | Excel dashboard | Cleaning log |
|---|---|---|
| [report.pdf](report.pdf) | [dashboard.xlsx](dashboard.xlsx) | [cleaning_log.csv](cleaning_log.csv) |

## 1. The business problem

A bank ran phone campaigns to sell term deposits. With a limited call budget, which customers should be called first?

Questions to answer:

- What is the subscription rate and what goes with it?
- Which groups convert best?
- How should the call list be prioritised?

## 2. The data

- **Source:** [UCI Machine Learning Repository, Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) (public)
- **What it contains:** 41,188 calls (41,176 after removing 12 duplicates), 21 columns, semicolon-separated files in a zip.
- **Raw data was never modified.** All cleaning is done on a copy and logged.

## 3. Key numbers

| Metric | Value |
|---|---|
| Records analysed | 41,176 |
| Term-deposit subscription rate | 11.3% (4,639 of 41,176 contacts) |

## 4. Data quality and cleaning

Every step is in [cleaning_log.csv](cleaning_log.csv) and in the dashboard's Cleaning Log sheet.

| Step | What was found or done | Rows / cells | Why |
|---|---|---|---|
| Load | Received 41,188 rows x 21 columns | 41188 | Starting point: what was received. |
| Remove duplicates | Dropped 12 exact duplicate row(s) (0.0%) | 12 | Duplicate lines inflate totals and rates. |
| Result | Clean table: 41,176 rows x 21 columns (12 rows removed in total) | 41176 | Table used for all analysis. |

**Data quality score 98/100 (Excellent).** Raw file: 41,188 rows x 21 columns, 0.0% of cells empty, 12 duplicate rows. No high-severity issues.

## 5. How the analysis was done

- Subscription rate was compared across customer, campaign and timing attributes.
- Call duration is known only after the call ends, so it is excluded from the driver analysis. Using it would make results look better than they really are.
- Economic indicator columns (employment rate, euribor and similar) are treated as market context, not customer attributes.

## 6. Findings

### 1. Previous campaign outcome goes most strongly with term-deposit subscription (5.8x at 'success')

Term-deposit subscription rate is 65.1% where Poutcome = 'success' versus 11.3% overall (5.8x), and only 8.8% for 'nonexistent'. The 'success' group is 3% of contacts but 19% of all term-deposit subscription events.

![Previous campaign outcome goes most strongly with term-deposit subscription (5.8x at 'success')](charts/F05_driver.png)

**So what:** Focus acquisition and outreach on Poutcome = 'success': it converts 5.8x better than average; reduce spend on 'nonexistent'.

### 2. Highest-impact segment: Poutcome = success and Previous = 1

The term-deposit subscription rate in this group is 59.7% (5.3x the overall 11.3%); it covers 865 contacts and 11% of all term-deposit subscription events. 4 more segment(s) show the same pattern (see table).

![Highest-impact segment: Poutcome = success and Previous = 1](charts/F09_segment.png)

**So what:** Prioritise this segment in targeting: it offers the best return per contact.

### 3. Month goes most strongly with term-deposit subscription (4.5x at 'mar')

Term-deposit subscription rate is 50.5% where Month = 'mar' versus 11.3% overall (4.5x), and only 6.4% for 'may'. The 'mar' group is 1% of contacts but 6% of all term-deposit subscription events.

![Month goes most strongly with term-deposit subscription (4.5x at 'mar')](charts/F06_driver.png)

**So what:** Focus acquisition and outreach on Month = 'mar': it converts 4.5x better than average; reduce spend on 'may'.

### 4. Number of earlier contacts goes most strongly with term-deposit subscription (5.3x at '3')

Term-deposit subscription rate is 59.3% where Previous = '3' versus 11.3% overall (5.3x), and only 8.8% for '0'. The '3' group is 1% of contacts but 3% of all term-deposit subscription events.

![Number of earlier contacts goes most strongly with term-deposit subscription (5.3x at '3')](charts/F07_driver.png)

**So what:** Focus acquisition and outreach on Previous = '3': it converts 5.3x better than average; reduce spend on '0'.

### 5. Market context: term-deposit subscription varies strongly with Nr.Employed (5.0x at '5008.7')

Term-deposit subscription rate is 56.8% where Nr.Employed = '5008.7' versus 11.3% overall (5.0x), and only 3.1% for '5191.0'. The '5008.7' group is 2% of contacts but 8% of all term-deposit subscription events.

![Market context: term-deposit subscription varies strongly with Nr.Employed (5.0x at '5008.7')](charts/F08_driver.png)

**So what:** Nr.Employed describes the conditions when the contact was created, not the contact itself: use it to time campaigns and set expectations (favourable vs unfavourable periods), not to decide who to target.

### 6. 'Duration' excluded from driver analysis (known only after the outcome)

'duration' is measured during or after the interaction whose outcome is being explained, so it cannot be used in advance to target or predict. It was left out of the driver ranking and the predictive-signal model; including it would overstate how predictable the outcome is.


**So what:** Use it only for post-hoc diagnostics (e.g. understanding what a successful interaction looks like), not for building a call list.

### 7. Term-deposit subscription rate is 11.3%; the data carries a strong signal

Term-deposit subscription occurs in 11.3% of contacts (4,639 of 41,176). The recorded attributes carry a strong predictive signal (cross-validated AUC 0.80), so it is realistic to rank records by likelihood and act on the top group.

![Term-deposit subscription rate is 11.3%; the data carries a strong signal](charts/F04_model.png)

**So what:** Build a scoring list from these factors and pilot the intervention on the top-scoring decile, comparing against a holdout group.

## 7. Recommendations, in order

1. Focus acquisition and outreach on Poutcome = 'success': it converts 5.8x better than average; reduce spend on 'nonexistent'.  
   *Basis: Previous campaign outcome goes most strongly with term-deposit subscription (5.8x at 'success')*
2. Prioritise this segment in targeting: it offers the best return per contact.  
   *Basis: Highest-impact segment: Poutcome = success and Previous = 1*
3. Focus acquisition and outreach on Month = 'mar': it converts 4.5x better than average; reduce spend on 'may'.  
   *Basis: Month goes most strongly with term-deposit subscription (4.5x at 'mar')*
4. Focus acquisition and outreach on Previous = '3': it converts 5.3x better than average; reduce spend on '0'.  
   *Basis: Number of earlier contacts goes most strongly with term-deposit subscription (5.3x at '3')*
5. Nr.Employed describes the conditions when the contact was created, not the contact itself: use it to time campaigns and set expectations (favourable vs unfavourable periods), not to decide who to target.  
   *Basis: Market context: term-deposit subscription varies strongly with Nr.Employed (5.0x at '5008.7')*

## 8. Limits of this analysis

- The data covers 2008 to 2010 in Portugal. Rates will differ in other markets and periods.
- The economic indicators move together (rho +0.94), so they should not be read as separate effects.
- Associations, not causes.

## 9. What I would ask the client next

- What is the cost per call and the value of a deposit? That sets how deep into the list it pays to call.
- How large is the prior-success group? A high conversion rate only helps if there are enough such contacts.
- Can calls be tested by month or by group to check that the patterns hold in a new campaign?

## 10. Checks before delivery

Headline figures were recomputed independently with SQL (DuckDB), and the Excel workbook was recalculated in Excel and compared with the Python numbers. Result: **49 checks passed, 0 failed, 0 warnings.**

[Back to portfolio](../../README.md)
