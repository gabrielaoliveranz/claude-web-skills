---
name: n8n-local-workflows
description: "Use when building, fixing, scheduling or handing over n8n workflows, especially reading documents with an AI node (invoices, receipts), writing Excel registers and summaries, only processing new files, duplicate checks, email alerts through Gmail, bank statements, or setting n8n up for a client. Every rule comes from a real bug."
---

# n8n local workflows

A complete working example of these rules (five workflows, code, sample data and screenshots) is public: https://github.com/gabrielaoliveranz/invoice-register-n8n

For a person learning n8n on their own computer, and later setting it up for small businesses. Explain what each step is for in one plain sentence, then give one step at a time and wait for the result. Use English menu names exactly as they appear on screen. Use New Zealand/UK spelling and no long dashes.

## What to read

| Task | Read |
|---|---|
| Any n8n build | this file |
| Code for a node (only new files, processed date, duplicate check, monthly summary, run log, needs-review email, Gmail intake and its search window, formatted accountant report) | `references/recipes.md` |
| Currency columns, monthly summary, duplicates, run log, bank statements and reconciliation | `references/money-and-reports.md` |
| Gmail connection, error alert, review alert | `references/email-and-alerts.md` |
| Setting n8n up for a client, licence, file naming and folders | `references/clients-and-files.md` |
| Anything a client will open: brand intake, logo and colours, premium layout, checks before handover | `references/client-delivery.md` |

Everything a client receives is a product: branded, tidy, readable and checked. Read `references/client-delivery.md` before building or changing any file a client will see, and after each finished step name the next improvement instead of waiting to be asked.

## Setup facts

- Run n8n locally with `npx n8n`, then open http://localhost:5678. Flows are saved, but they only run while n8n is running. A Schedule Trigger fires only if the computer is on and n8n is open, and only while the workflow is published. For unattended runs use n8n Cloud or a server.
- File access: if a file node is refused, check the `N8N_RESTRICT_FILE_ACCESS_TO` environment variable.
- The Anthropic API is separate from a Claude Pro subscription. It uses prepaid credits in the Claude Console. Keep auto-reload off, store the key as an n8n Credential, and never paste it in chat.
- Anthropic node settings that worked: Resource = Document, Operation = Analyze Document, Input Type = Binary File(s), a small fast model (Haiku) for reading invoices.
- Canvas tips: hold Space and drag to move around, Shift + wheel to scroll sideways, Ctrl + wheel to zoom, key 0 for 100%, key 1 to fit everything.
- Execute step runs one node. Execute workflow runs the whole flow. With two triggers (manual and schedule), pick the manual one.

## Standard pattern: invoices to an Excel register

Trigger, Read/Write Files from Disk (Read File(s), selector like `**/*.pdf`, binary field `data`), Anthropic Analyze document, Code (parse), Filter, Convert to File (XLSX), Read/Write Files from Disk (Write File to Disk, binary field `data`, full path ending in `.xlsx`).

Output shape: one row per invoice line, with the invoice fields (date, supplier, number, subtotal, gst, total, amount due, status, review note, file) repeated on every row.

The complete chain that grew from it: read PDFs, read the existing register (Execute Once), Extract from File, `Only new invoices`, AI node, parse, Filter, `Combine old and new` (stamps `processed_at`), `Duplicate check`, currency columns, then Convert to File and Write. Two branches leave the last Code node or the written register: a monthly summary file, a run log file, and a review email.

## Lessons (what broke, why, rule now)

1. **AI node attached after the last node.** It had no files to read. Rule: connect the AI node to the node that holds the binary files, not to the end of the chain.
2. **AI answer is JSON text inside code fences.** It sits in `content[0].text`, often wrapped in ```json. Rule: strip the fences, then `JSON.parse` inside try/catch, and mark the row `needs review` if parsing fails.
3. **Totals double count.** Invoice fields repeat on each line row. Rule: sum the `amount` column, or dedupe by file or invoice number before summing `total`.
4. **Non-invoice files create junk rows.** A tenancy form came back as an empty row. Rule: tell the AI to leave supplier empty and write `not an invoice`, then add a Filter with `{{ $json.supplier }}` and String, is not empty. If the Filter panel shows no input data yet, type the expression instead of dragging the field.
5. **False 'needs review' flags.** A card surcharge and a carried-over credit made totals differ from the amount due. Rule: put in the prompt that surcharges and opening credits are not discrepancies, and flag only when lines do not add up or a key field is unreadable.
6. **Wrong file name on new rows.** The parse code looked up the file name by position in the full list of PDFs, but after an 'only new' filter the position refers to the filtered list. A new invoice got another file's name, which would have caused duplicates on the next run. Rule: in the parse code, read the files from the node that feeds the AI node (`$('Only new invoices').all()`), never from an earlier, longer list.
7. **Editing a prompt greys out downstream nodes.** Rule: run the whole chain again, or Execute step node by node from the edited one.
8. **Excel open while writing.** The write fails. Rule: close the workbook before running.
9. **Zero items is not an error.** If the 'only new' step returns 0 items, the flow stops there and nothing is rewritten. That is the correct result. It also means nothing downstream (summary, alerts) runs on days without new files.
10. **Folder reads are recursive.** `**/*.pdf` also reads a `_to_delete` folder and the output folder, so test PDFs that were moved away came back as 'new' invoices and re-entered the register. Rule: exclude those folders by name in `Only new invoices`, and check in a test that the exclusion works in your n8n version.
11. **Execute step on stored data can overwrite real files.** After a change, a test used the saved output of an earlier run, which still held two test rows. Running a later node that writes a file put those rows back in the real register. Rule: when testing with saved data, run only Code and Gmail nodes, never the Convert to File and Write nodes, and check the register afterwards.
12. **Saved test data disappears.** Nodes lose their green ticks and stored outputs after a save or a reload, so a test that needs upstream data finds nothing ('Node was not executed'). Rule: for a full test, create a real case instead (see lesson 13).
13. **Best end-to-end test: copy an existing invoice under a new name.** The flow reads it as new, the duplicate check flags it, the register, summary, run log and review email all run. Afterwards remove the test row and move the PDF out of the watched folders.
14. **Each write node needs its own file.** Register, summary and run log must have different paths, or the later write replaces the earlier file.
15. **Error workflow must be saved and published before it can be chosen.** In Settings, Error workflow, an unpublished alert workflow shows greyed out with a warning triangle. It also fires only for automatic runs (the schedule), not for a manual Execute workflow, so it cannot be tested by breaking something by hand. Test the email with Execute step on its Gmail node.
16. **Estimated and real amounts differ.** A converted amount is an estimate. Rule: label it a reference, keep the original currency columns, and let the bank statement or the accountant decide the final figure (see `references/money-and-reports.md`).
17. **Check API terms before building on them.** A bank-data API looked free for personal use, but its developer terms did not allow business or commercial use with a personal app. Rule: read the terms clause on production and commercial use before building, and say so plainly if an earlier assumption was wrong.
18. **Windows paths inside an expression lose their backslashes.** `C:\Users\...` typed in Expression mode became an invalid path ('The file or directory does not exist'). Rule: in an expression, write the path with forward slashes (`C:/Users/...`). Fixed (non-expression) paths can keep backslashes.
19. **Execute Once on a node that should handle every item.** A Write File node saved 1 of 4 PDFs because its Settings had Execute Once on (the small `1` badge on the node). Rule: Execute Once only on nodes that must run a single time (reading the register); turn it off on writers that handle many items, and compare the item count in with the item count out.
20. **File access is limited to folders you allow.** A read in another folder failed with 'Access to the file is not allowed'. Rule: restart n8n with `N8N_RESTRICT_FILE_ACCESS_TO` set to a parent folder that includes every folder the flows use (`setx` keeps it for new terminals on Windows). Check it with `echo $env:N8N_RESTRICT_FILE_ACCESS_TO` in a new window, and restart n8n from a new terminal after `setx`.
21. **Intake from Gmail needs a whitelist.** Downloading every PDF in a mailbox pulls in contracts and junk. Rule: route by sender from a short list (folder, type, supplier name), and keep unknown senders only when the subject says invoice or receipt, saved to a visible `_inbox_to_sort` folder. One email can carry two PDFs (invoice and receipt), so number them. See `references/recipes.md`.
22. **Merged cells repeated their border on every column.** Cards built from merged cells with a thick side border showed vertical stripes through the text. Rule: never put side borders on merged ranges; separate cards with a narrow empty column.
23. **Centring across cells is not universal.** The 'centre across selection' alignment worked in one viewer and not in another. Rule: merge the cells, then centre.
24. **Fonts, conditional formatting and formulas without values do not survive previews.** A report built with the website fonts fell back to a Times-like font on the client-style test, and the highlight made by conditional formatting did not show. Rule: use fonts every machine has (Calibri, Georgia) unless the brand font is installed, apply the highlight directly when building (the file is rebuilt every run), and write a cached result next to each formula.
25. **The Excel library cannot draw charts.** ExcelJS writes cells, styles, images and conditional formats, but no charts. Rule: use in-cell bars (a repeated block character sized by a formula) or build the chart in an Excel template.
26. **A total row inside the summed range double counts.** A first version summed a range that included its own total row. Rule: size every range to the data rows only and put totals below them; rebuild the whole report each run so months, categories and rows grow by themselves.
27. **Business use is not the same as GST.** A sole trader not registered for GST deducts the whole amount paid (GST included) times the business use percentage; a registered business deducts the amount excluding GST and claims the business share of the GST. Rule: keep a `gstRegistered` switch and a list of business use percentages (matched on supplier, with line rules for mixed bills such as a plan plus a device instalment), take the numbers from the client's own records and have the accountant confirm them.
28. **A header band that stops short looks broken.** The table header row on the register left the side margins uncoloured. Rule: paint the margin cells of header rows too, and look at a rendered image of every sheet before sending.
29. **Deliver by checking, not by hoping.** Recalculate (zero errors, cached values equal recalculated values), render to an image, and test in the client's environment. Only then say it works, and say plainly what was not tested.
30. **Dates written from a Code node can arrive as quoted ISO text.** n8n runs Code nodes in a sandbox where ExcelJS did not recognise `Date` objects, so cells showed `"2026-08-13T00:00:00.000Z"` as text. Rule: convert dates to Excel serial numbers (`ms / 86400000 + 25569`) before writing and set a `numFmt`. Detect dates by duck typing (`typeof v.getTime === 'function'`), not with `instanceof Date` or `Object.prototype.toString`, which failed here.
31. **A report node must not sit in the middle of the main flow.** Putting the report between the last calculation step and the step that writes the register sends the report's single item into the register writer and would overwrite the register. Rule: branch off, or better, build the report in its own workflow that reads the finished register. It then also runs when there are no new invoices (a Code node returning no items stops everything after it).
32. **`EBUSY: resource busy or locked` on the write node means the Excel file is open.** Close it before running. Tell clients the report is overwritten on every run, so the accountant should work on a copy.
33. **A scheduled run is skipped silently if n8n or the computer is off.** The Schedule Trigger default ('Don't Run Missed Executions', grace period one minute) does not catch up and does not warn. Rule: for a client who needs the report every time, change 'If Execution Is Missed' in the node's Settings (for example 'Run the Most Recent Missed Execution' with a grace period of 86400 seconds) or host n8n on an always-on server, and say so at handover. The timezone is a workflow setting (three dots > Settings > Timezone), not a node setting.
34. **A fixed look-back window loses invoices after a long gap.** The Gmail search `newer_than:10d` was fine while the flow ran every week, but a few missed weeks would leave older emails never read, with no warning. Rule: search from the last successful run (workflow static data) plus a couple of days of overlap, cap it (60 days), and fall back to the fixed window when nothing is stored. Record the run only after the files are written, and also when there was nothing to save (return a marker item and use an IF node), otherwise a quiet week makes the window keep growing. Recipe in `references/recipes.md`.
35. **n8n keeps static data only for published runs.** Values written with `$getWorkflowStaticData` during a manual test are not saved, so a "last successful run" never appears while testing. Rule: expect the fallback window on manual runs, test the code outside n8n with a mock of `$getWorkflowStaticData`, and check that the value exists after the first scheduled run.
36. **An empty search stops the flow.** Gmail returns no items when nothing matches, so every node after it is skipped, including the one that records the run. Rule: turn on Always Output Data on the Gmail node, skip empty items in the Code node, and return a marker item (`hasFile: false`) when there is nothing to save.
37. **A Schedule Trigger with no line to the first node does nothing.** Adding or importing a trigger does not connect it. Pressing Execute from it runs only the trigger, and in the live flow it fires and stops. Found in two exported workflows, one of them the accountant report. Rule: after adding or importing a Schedule Trigger, check that a line leaves it, run from it once and confirm every node turns green.
38. **An estimate with no matching bank line stays an estimate quietly, for ever.** Foreign-currency invoices are converted at the ECB rate and replaced when the card statement arrives, but a statement that is never loaded, or a payment outside the match tolerance, leaves the row looking normal. Rule: mark foreign-currency rows with no bank match after N days (60) as Review and say why in the Basis column, and keep a Difference column so the real cost of the bank's rate and fees is visible.
39. **A workflow cannot warn you about its own absence.** If n8n or the computer is off, no node runs, so nothing can send an alert. Rule: send a "ran late" notice from the next run, use a calendar reminder or an always-on host for anything that must not be missed, and set 'If Execution Is Missed' on the Schedule Trigger so a missed run is made up on the next start (a node setting from n8n 2.36, with a grace period in seconds). Test it once by leaving n8n off over a scheduled time.
40. **Never import the public copy of a workflow over the real one.** The sanitised export in the public repo has example supplier names and recipients; importing it over the live workflow would silently replace the real ones. Found before importing. Rule: keep a private folder with the real exports, apply every change to those files, and generate the public copy from them.
41. **A sample must exercise every status.** The first invented sample had no USD invoice matched to a bank line, so the case that mattered (estimate replaced by the bank amount, with a difference) could not be shown to a reader who asked about it. Rule: build sample rows that cover each case (matched, estimated, stale, needs review) and screenshot the sheet that shows them.

## Pattern: only process new files

Purpose: do not pay the AI to re-read old invoices and do not duplicate rows.

1. Read File(s) From Disk for the existing register, with **Execute Once** on in Settings (otherwise it runs once per input item).
2. Extract from File, operation Extract From XLSX.
3. Code `Only new invoices` (code in `references/recipes.md`): keep files whose name is not in the register, not in an ignore list, and not in an excluded folder.
4. AI node, parse code, Filter (supplier is not empty).
5. Code `Combine old and new`, then Convert to File and Write File to Disk.

Non-invoice files must go in the ignore list, because they never reach the register and would be sent to the AI on every run.

## Testing and scheduling

- Test with a real new file or a renamed copy. After the run, open the workbook and check the row count, the last rows and the `file` column. If a row is wrong, fix it by hand and do not run again until the cause is fixed.
- While the flow is manual, a weekly calendar reminder is enough. Add a Schedule Trigger only after the 'only new' logic works, set the timezone, check that a line leaves the trigger (lesson 37), publish the workflow, and remember n8n must be running at that time (lesson 39).
