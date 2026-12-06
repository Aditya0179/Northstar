# Northstar Finance Operations

A browser based accounts payable demo for fictional company Northstar Studio. No real financial data, database, or installed software is needed.

**Live demo:** [https://aditya0179.github.io/Northstar/](https://aditya0179.github.io/Northstar/)

## Run it

1. Keep `index.html` and `app.js` in the same folder.
2. Open `index.html` in a recent browser (double-click the file, or right-click and choose **Open with**).
3. The 20 fictional sample invoices load automatically.

Changes save in browser storage on this device. **Reset demo** restores the original sample invoices.

## Try the interactive features

- Click a summary card to filter the invoice list. Click it again to clear that filter.
- Use **Add invoice** or the edit icon to update an invoice and its approval status.
- Change a workflow status to **Needs approval**, **Approved**, or **Scheduled for payment**. Add an approver; approved and scheduled invoices record the approval date.
- Use **Import CSV** to bring in practice transactions, or **Export CSV** to download the current invoice list.
- The spending chart shows paid and unpaid invoice amounts by invoice month for the last six months.
- Open **Reconciliation** in the left menu to compare a fictional bank statement to invoice records. Try auto-match, link exceptions manually, or mark a non-invoice transaction as reviewed.
- Import a bank statement CSV using `date,description,amount` headers; `reference` is optional. Export the reconciliation results to share or review.
- Use [practice-bank-statement.csv](practice-bank-statement.csv) to import the same demo statement shown in the reconciliation workspace.
- Use **Reset demo** whenever you want to start again.
- Choose a **Workspace currency** under the page title to change how amounts are displayed. Supported options include USD, EUR, GBP, INR, CAD, AUD, SGD, and JPY.

## CSV format

The required column headers are `supplier,number,invoiceDate,dueDate,amount`. Dates should use `YYYY-MM-DD`. Optional columns are `status`, `approver`, `approvalDate`, and `paidDate`. Accepted statuses are `open`, `needs_approval`, `approved`, `scheduled`, and `paid`. Rows with invalid data or an invoice number that already exists are skipped.

## One-year practice data

The `sample-data` folder includes a formatted Excel workbook covering December 6, 2025 through December 6, 2026, plus matching CSV import files. Import the invoice CSV first, then open **Reconciliation** and import the bank statement CSV. The statement includes matched payments and examples of bank fees, duplicate payments, amount differences, and invoices still marked unpaid. All records are fictional and denominated in USD.

All names and transactions are fictional. The workspace currency changes formatting only; it does not convert amounts or apply exchange rates. If an imported CSV includes a currency column that does not match the selected workspace currency, the import is stopped to help avoid mixing currencies. CSVs without a currency column are assumed to use the selected workspace currency. Date calculations use the current date on your device.
