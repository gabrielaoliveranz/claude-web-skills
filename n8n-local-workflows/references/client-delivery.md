# Delivering to a client

A client judges the whole service by the file they open. Treat every output as a product that will be shown to an accountant, a manager or a bank: it must look designed, read clearly, survive the client's computer and need no explaining twice. A happy client recommends you. This file is the standard to build to and to check against.

## Before building: brand and facts to collect

Send the client one short form with the questions below. Collect everything before the first build, so nothing is redone.

- **Logo.** A PNG with a transparent background, at least 600 px wide. If it is dark text, also ask for a light version for dark bands. Ask for the file, never copy one from a website.
- **Colours.** Hex codes for brand colours. If they have none, take them from the logo and confirm. You need four roles: one dark (header band, table headers), one mid accent (key numbers), one pale tint (alternate rows, totals) and one warm highlight (the biggest bar or value).
- **Fonts.** Which fonts the brand uses, and whether they are installed on the computer that opens the file. If unsure, use Calibri for text and Georgia for large titles: both exist on any computer with Office.
- **Name and tone.** The name exactly as it should appear, formal or friendly wording, spelling variant (for example New Zealand English), and a contact line for the footer.
- **Who reads it.** Accountant, owner or bank, how often, and in which format (Excel, PDF, email).
- **Facts the numbers depend on.** Whether the business is registered for GST (or the local equivalent), the financial year, the home currency, and the share of shared costs that is for the business (phone, power, internet, vehicle). Never guess a percentage; ask the accountant or use the client's own records, and write down the source.

## Putting the brand into the file

- **Logo placement.** Top left of a full-width header band, on a band colour that matches the logo's own background, about 170 x 85 px on the summary and 120 x 60 px on data sheets. Keep the aspect ratio, never stretch it, and leave space around it. The client's logo is always larger than yours.
- **Your name.** A small line in the footer ("Prepared by ...") with a contact address. No phone numbers in files that may be shared.
- **Colour use.** Dark for structure, accent for the numbers that matter, highlight only for the single biggest or most important value in a table, pale tint for stripes and totals. Do not add more colours.
- **Fonts.** Text no smaller than 11 pt in tables, 13 pt for totals, 24 to 28 pt for the key figures. Some readers have poor eyesight; small grey text is a quality failure.

## Layout rules that held up

- Header band edge to edge, including the margin cells of the header row. A header row that stops short looks broken.
- Four summary cards at the top: the number, a plain-language question above it ("What did we pay?"), a short line below it.
- Tables: all column headers centred; numbers right-aligned with a margin; counts and percentages centred; alternate row tints; a clearly styled total row (larger bold text, pale background, double line under it).
- The largest row in each table highlighted (tint plus coloured number and bar), so the reader sees where the money went without reading.
- A notes sheet: where the numbers come from, what is estimated, what to confirm with the accountant.
- No placeholders, no test rows, no leftover sample text. Every number can be traced to a source file.

## Compatibility (what broke in real previews)

- Fonts that are not installed are replaced silently, which changed the look completely on the first client-style test. Use fonts every machine has, or tell the client to install the brand font.
- Previews (email, phone, file viewers) often ignore conditional formatting and show formulas without values. Apply the highlight directly while building, keep conditional formatting only as a backup, and write a cached result next to every formula.
- Merged cells copy the border of the first cell to every column they cover. Do not use side borders on merged cards; leave a narrow empty column between cards instead.
- Centring across several cells without merging is not honoured by every viewer. Merge, then centre.
- The library that writes the Excel file cannot draw charts. Use in-cell bars (a repeated block character sized by a formula) or build the chart in Excel from a template.
- Fit the print setup to one page wide, freeze the header row, add filters.

## Quality checklist before handover

1. Recalculate the workbook: zero errors, and the cached values equal the recalculated ones.
2. Totals equal the register and the register equals the source files (spot check five).
3. Render every sheet to an image and look at it: header edges, cut text, alignment, fonts, highlight.
4. Open it on a computer that is not yours (or at least in a preview) to see what the fonts do.
5. Run the flow twice: the second run must produce the same file and must not duplicate anything.
6. Break something on purpose in a test copy and confirm the error email arrives.
7. Check spelling, the client's name, the period, the currency and the footer.
8. Confirm the percentages and rates with the accountant and keep their answer.
9. No other client's data, no personal data that should not be there, no keys.

## Handover

A one-page sheet: what the automation does, which folders it reads and writes, when it runs, what to do when an alert email arrives, who to contact and how long a fix takes. Credentials stay in the client's accounts. Tell them how to change the brand (the `CONFIG` block) and what is out of scope.

## Work like a partner

When a step is done, name the next improvement that would make the client happier and the risk you can see, without waiting to be asked: a dated copy of each report for history, a PDF version for the owner, an email that sends the report to the accountant, reading the percentages from one source of truth, a quarterly review. Ask before spending the client's money or touching their data, and say plainly what has not been tested yet.
