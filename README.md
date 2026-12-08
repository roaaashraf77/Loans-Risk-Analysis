# Loans Risk Analysis (Python + Power BI)

Cleaning and first-pass analysis of a loan-level dataset in Python, plus a one-page Power BI dashboard using the same loan fields. The Python work is in `Loans_Project.ipynb`; the dashboard is a Power BI file you can download below.

## Files

- [`Loans_Project.ipynb`](https://github.com/roaaashraf77/Loans-Risk-Analysis/blob/main/Loans_Project.ipynb) - the Python notebook, in this repository.
- [Download the Power BI dashboard (zip)](https://github.com/user-attachments/files/36049083/2-Loans_Dashboard.zip) - the .pbix file, zipped, hosted as a GitHub download rather than as a file in this repository.

## The data

`loans.csv`: 38,576 loans with 23 columns, covering loan status (Fully Paid or Charged Off), grade and sub-grade, purpose, term, home ownership, employment length, annual income, loan amount, interest rate, DTI, installment, total payment and three date fields. The CSV is not included in this repository, and the notebook does not record where it was downloaded from.

## Steps taken

- Loaded the file with pandas in Google Colab and checked its shape, column types and values.
- Converted `id` and `member_id` to strings, `term` ("36 months") to an integer, and `emp_length` ("< 1 year", "10+ years") to whole years.
- Checked duplicates (none) and missing values (none).
- Merged the 3 `NONE` values in `home_ownership` into `OTHER`.
- Removed rows that cannot be real loans: annual income ≤ 0, loan amount ≤ 0, negative DTI.
- Profiled outliers with the 1.5 × IQR rule and kept them in the data.
- Parsed the dates and created an `is_default` flag (Charged Off = 1) as a target for later risk work.
- Exported the cleaned table as `cleaned_loans.csv`.

## What the data shows

- 38,576 loans and 23 columns, with no duplicate rows and no missing values.
- Median annual income 60,000, median loan amount 10,000, median interest rate 11.86%, median DTI 0.134.
- Outliers by the IQR rule: 4.73% of annual incomes, 3.13% of loan amounts, 0.20% of interest rates, and none in DTI.
- 18,728 rows have a last payment date earlier than the issue date. The source file uses inconsistent date formats (both `11/2/2021` and `25-02-2021`), which is the likely cause, so those dates need fixing before any time-based analysis.

## The dashboard

The Power BI report (download link above) is a single page: KPI cards for total loans, total payments, default rate, paid rate, total loan amount, average annual income, average interest rate, average DTI and average installment, with breakdowns by grade, purpose, term, loan status, state and home ownership.

## Tools

Python (pandas) in Google Colab; Power BI Desktop.

## Next

Fix the date problem at the source, then test which fields actually separate charged-off loans from fully paid ones (grade, DTI, term, income) and add that comparison to the dashboard.
