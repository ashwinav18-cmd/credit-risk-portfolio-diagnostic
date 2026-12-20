# Credit Risk Portfolio Diagnostic

An analysis of 307,511 loan applications to find where repayment problems sit, built with SQLite and Power BI.

## Business question

Which borrowers are more likely to have repayment problems, and where is the lender's money most at risk?

## Dataset

[Home Credit Default Risk](https://www.kaggle.com/c/home-credit-default-risk) (Kaggle). The raw data is **not included** in this repository. Download it from Kaggle and accept the competition rules.

Files used: `application\_train`, `bureau`, `previous\_application`.

**About the outcome column.** `TARGET = 1` means the client had a late payment of more than X days on at least one of the first Y instalments (X and Y are not disclosed by the dataset). In this project it is treated as a proxy for default, and called the default rate.

The dataset does not state a currency, so amounts are in dataset units.

## Tools

* SQLite (DB Browser for SQLite): joins, CTEs, window functions, `CASE` bands
* Power BI: DAX measures, slicers, four-page dashboard

## Approach

1. **Load and check the data.** Row counts, unique IDs, baseline default rate, missing values, and a placeholder value (`DAYS\_EMPLOYED = 365243`).
2. **Clean in a view.** The raw tables stay untouched. A view converts days to years, handles blanks and adds ratios.
3. **Segment analysis.** Default rate by income type, education, occupation, housing and family status. Groups under 1,000 loans excluded to avoid unstable percentages.
4. **Bands.** Age, external score and credit-to-income bands built with `CASE`.
5. **Credit history.** Previous applications and bureau records were summarised per borrower first, then joined, so borrowers were not counted more than once.
6. **Exposure.** Share of defaulted exposure by occupation, with cumulative share, compared with each group's share of loans.
7. **Dashboard.** One loan-level table exported to Power BI, with DAX measures for default rate, exposure and shares.

## Key findings

* Baseline default rate: **8.07%**.
* Borrowers with an external score below 0.3 had a rate of **15.88%**, about twice the baseline.
* An overdue bureau record: **15.90%**, against 7.62% for borrowers with none.
* A previously refused application: **10.32%**, against 7.07% for borrowers never refused.
* The top five occupation groups hold **75.8%** of defaulted exposure, but the group with the highest rate (Low-skill Laborers, 17.15%) holds only 1.1%.
* Credit-to-income and annuity-to-income did not show a steady pattern.

These are associations in the data, not proof of cause.

## Dashboard

!\[Overview](dashboard/overview.png)
!\[Segments](dashboard/segments.png)
!\[Risk drivers](dashboard/risk\_drivers.png)
!\[Where the money is](dashboard/where\_the\_money\_is.png)

## Recommendations

The full write-up is in [`report/`](report/). In short:

1. Group applicants by external score and review the lowest group more closely.
2. Treat an overdue bureau record or an earlier refusal as a warning sign.
3. Watch the groups where most of the defaulted money sits, not just the groups with the highest rate.

## Limitations

* `TARGET` is a late-payment proxy with undisclosed thresholds.
* Single lender, country not specified, no time dimension.
* The analysis is descriptive. No predictive model was built.
* Instalment, credit card and POS balance tables were not analysed.
* Exposure is the loan amount at origination, not the outstanding balance or actual loss.

## How to reproduce

1. Download the data from Kaggle and import the three CSV files into a SQLite database.
2. Run the files in `sql/` in numbered order.
3. Export the loan-level result to CSV and load it into Power BI.

## Repository structure

```
sql/         numbered SQL scripts
dashboard/   screenshots and PDF export of the Power BI report
report/      findings and recommendations
```

## Author

Ashwina V  | www.linkedin.com/in/ashwina-v

