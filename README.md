# Enterprise Finance Risk Intelligence System

I built this project to find risky finance transactions and make them easier to review.

This project uses finance data like vendors, cost centers, profit centers, GL accounts, invoices, and payments.  
It checks the data for unusual patterns and creates investigation cases for records that may need attention.

## What this project does

This project:

- creates finance master data
- creates finance transaction data
- adds some unusual cases on purpose
- joins all finance data into one model
- checks for duplicate invoices
- checks for late payments
- checks for very high transaction amounts
- checks for watchlist vendor activity
- uses a model to find unusual records
- gives each record a final risk score
- creates investigation case text
- supports simple search over risk cases

## Main checks in this project

The project looks for:

- duplicate invoice patterns
- late payment cases
- unusually high transaction amounts
- watchlist vendor records
- other abnormal patterns found by the model

## Tools used

- Python
- pandas
- NumPy
- matplotlib
- scikit-learn
- Google Colab / Jupyter Notebook

## Output files

After running the notebook, it creates files like:

- `vendors.csv`
- `cost_centers.csv`
- `profit_centers.csv`
- `gl_accounts.csv`
- `finance_transactions.csv`
- `top_risk_cases.csv`
- `risk_summary.csv`
- `duplicate_invoice_cases.csv`
- `watchlist_vendor_cases.csv`
- `late_payment_cases.csv`
- `investigation_cases.csv`

## Example questions this project can answer

- Which transactions are the most risky?
- Which invoices look duplicated?
- Which payments are very late?
- Which watchlist vendors need review?
- Which risky records should be checked first?
- Which cases are related to vegetation management?
- Which cases are related to contractor expenses?

## What I learned

From this project, I learned how to:

- work with finance transaction data
- build rule-based risk checks
- use anomaly detection
- create risk scores
- build investigation case data
- search risky cases using text

## Why this project is useful

This project is useful because it shows how finance data can be checked for risk in a practical way.

It helps turn raw finance transactions into review-ready cases that can support monitoring, investigation, and reporting.

## How to run

1. Open the notebook in Google Colab
2. Install the required libraries
3. Run all cells
4. Review the output files
5. Upload the notebook and outputs to GitHub
