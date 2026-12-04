# Money and reports

## Currency columns (any home currency)

Goal: show every foreign-currency invoice in the business's home currency, as a reference.

- Keep the original columns (`amount`, `subtotal`, `gst`, `total`, `currency`) untouched and add `fx_rate_<home>`, `amount_<home>`, `gst_<home>`, `total_<home>`. Keep the home currency in one variable at the top of the Code node (for example `const HOME = 'NZD';`), so the same flow works in another country.
- Source used: the Frankfurter API (European Central Bank reference rates, no key). Request `https://api.frankfurter.dev/v1/<invoice date>?base=<currency>&symbols=<HOME>`. The v1 path is marked deprecated but worked. Weekends and holidays return the last published rate. Rows already in the currency need no call (rate 1).
- Make the call from inside n8n with `this.helpers.httpRequest`, cache the answer per currency and date, and fill only rows that have no rate yet, so old rows are never repriced. Shell and sandbox tools on the same computer may not reach the internet, so test inside n8n.
- Rule: this is an estimate on the invoice date, not what the bank charged. Say so in the header or the notes. The accountant decides which rate and date the books use.

## Real paid amounts and bank statements

Rule: the bank statement is the truth for what was paid. Design: estimate at invoice time, then reconcile every quarter.

- Do not build on a bank-data API without reading its terms on commercial use first (lesson 17 in SKILL.md).
- A practical route without an API: the bank emails a PDF statement on a schedule (check the bank's statement settings for the delivery period; some banks only deliver quarterly). The flow reads the PDF with Extract from File (PDF), matches lines to invoices by date, amount and supplier name, and fills `paid_<home>`, `fx_source` (`estimate` or `statement`) and `difference_<home>`.
- Keep the account identifier a statement must carry in one variable, because one mailbox can receive statements for several accounts (personal and company) and only the right one should be saved.
- The monthly summary prefers `paid_<home>` when it exists, so reports improve after each reconciliation without changing the flow.
- If the business has an accountant with access to the bank account, the accountant checking the figures may be enough. Agree this before building the matching.
- Show both numbers side by side in the report: the invoice converted at the estimate rate, the amount paid per bank, the amount used (bank if it exists, otherwise the estimate), and a Difference column (bank minus estimate). Add a Basis column that says where each figure comes from: "Bank statement", "NZD invoice" or "Estimated (ECB rate)". For foreign-currency subscriptions the bank line is the real cost, because the card statement includes the bank's own rate and any foreign transaction fee. The Difference column makes that cost visible.
- An estimate that never finds its statement must not stay quiet forever (lesson 38). Give the report a setting such as `staleEstimateDays` (60) and mark foreign-currency rows with no bank match older than that as Review, with a Basis text that says so.
- Matching tolerance: allow the larger of a few dollars or a percentage of the invoice (8% worked for USD subscriptions), and a date window around the invoice date (7 days before to 10 days after). Keep these as variables at the top of the code.

## Duplicates, summary, run log

See `recipes.md`. The summary ignores `duplicate` rows. The run log is computed from the register, so it cannot drift from it. When a test leaves a row in the run log, delete the row (or regenerate it from a clean register), because it reflects whatever the register held.

## Business use and GST in the accountant report

- Not registered for GST: expense = amount paid (GST included) x business use %. Registered: expense = amount excluding GST x business use %, and GST claimable = GST x business use %. Keep this as one switch (`gstRegistered`) and name the first card accordingly ("Deductible expenses" or "GST to claim").
- Business use % belongs to the supplier or the bill line, not to the invoice number: electricity, internet and phone are shared; software is usually 100%. Match on supplier name and, for mixed bills (a mobile plan plus a device instalment), on the line description. The weighted result is shown per invoice.
- Take the percentages from the client's own records (their expense sheet), have the accountant confirm them, and keep them in one place. When the report uses the bank amount and the client's sheet uses the invoice total, the deductible can differ by cents; say so.
- Layout, colours, fonts and the checks before sending are in `client-delivery.md`; the builder code is in `recipes.md`.
