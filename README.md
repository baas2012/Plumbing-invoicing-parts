# Plumbing Cost & Estimate Builder

Local single-file app for tracking part costs, applying price increases, building estimates, and invoicing.

## Open it

With the local server running:

- http://localhost:8765

Or open the file directly:

- /opt/data/plumbing-estimate-app/index.html

## What it does

- Dashboard: quick actions, recent estimates, and a cost check.
- Parts: add every part, unit cost, category, supplier, and notes.
- Price Increases: apply a percentage to all or selected parts, with a full log.
- Estimates: a four-step flow (Job, Parts, Labor & costs, Review). Add parts from your cost list or custom lines, set labor hours/bill rate/cost rate, add other costs, discounts, and tax. The totals panel shows price, direct cost, gross profit, and margin.
- Save estimates, duplicate them, and print/PDF a clean estimate.
- Invoices: create from a saved estimate or start fresh, add parts/labor/other costs, apply discounts and tax, record payments, and track each invoice's total, paid amount, and balance. Statuses are Draft, Sent, Overdue, Paid, and Void; Paid is automatic when recorded payments cover the total. Print/PDF an invoice from the list or its editor.

## Data

Data is stored in the browser's local storage for this app on this computer. It is not synced to the cloud.

Use Settings > Export backup (JSON) regularly. Import a backup on another computer or after clearing browser data.

## Notes

- Estimates copy part costs when a part is added. Later price increases do not change saved estimates.
- Invoice numbers are sequential. The due date defaults to 14 days after the invoice date, and you can change it.
- Invoice status follows the recorded payments: paid only when payments cover the total, overdue when the due date has passed for a non-draft/non-void invoice, and Draft/Sent otherwise. A manually set Paid with an open balance is corrected to Sent on save.
- Tax is applied to parts + other costs after discount, not labor. Set the default tax to 0 if you do not collect tax on a job.
- This is a pricing/organization tool, not tax or accounting advice. Confirm sales-tax treatment and contractor rules with your CPA or tax advisor.
