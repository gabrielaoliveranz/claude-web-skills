# Recipes: code for the Code nodes

All are Code nodes, language JavaScript, mode Run Once for All Items. Node names matter: the code refers to them with `$('Name')`. Rename in both places if you change a name.

## Only new invoices

Skips files already in the register, files in an ignore list, and files in folders that must never be read.

```javascript
// Only new invoices: skips PDFs already listed in the register,
// documents that are not invoices, and folders that must not be read.
const ignore = [ /* names of files that are not invoices */ ];
const skipFolders = ['_to_delete', '_agent_output'];
const existing = new Set($('Extract from File').all().map(i => i.json.file));
const pdfs = $('Read/Write Files from Disk').all();
return pdfs.filter(i => {
  const name = i.binary.data.fileName;
  const dir = String(i.binary.data.directory || '');
  if (skipFolders.some(f => dir.includes(f))) return false;
  return !existing.has(name) && !ignore.includes(name);
});
```

Test the folder exclusion once: put a copy of a PDF in the excluded folder and confirm it is not picked up. If `directory` is empty in your version, exclude by moving test files out of the watched tree instead.

The parse node must start with `const files = $('Only new invoices').all();`.

## Combine old and new (with processed date)

```javascript
// Keeps the existing register rows and adds the new ones,
// stamping each new row with the local date it was processed.
const today = new Date().toLocaleDateString('en-CA', { timeZone: 'Pacific/Auckland' });
const old = $('Extract from File').all().map(i => ({ json: i.json }));
const fresh = $input.all().map(i => ({ json: { ...i.json, processed_at: today } }));
return [...old, ...fresh];
```

Change the timezone to the user's. Rows from before the column existed stay empty in `processed_at`.

## Duplicate check

Same supplier and same invoice number under a different file name. The first file keeps its status, later ones become `duplicate`. Nothing is deleted.

```javascript
const norm = v => String(v ?? '').toLowerCase().replace(/[^a-z0-9]/g, '');
const firstFile = {};
const out = [];
for (const item of $input.all()) {
  const j = { ...item.json };
  const sup = norm(j.supplier);
  const num = norm(j.invoice_number);
  if (sup && num) {
    const key = `${sup}|${num}`;
    if (!(key in firstFile)) {
      firstFile[key] = j.file;
    } else if (firstFile[key] !== j.file) {
      j.status = 'duplicate';
      const note = `Possible duplicate of ${firstFile[key]}`;
      if (!String(j.review_note || '').includes(note)) {
        j.review_note = [j.review_note, note].filter(Boolean).join('; ');
      }
    }
  }
  out.push({ json: j });
}
return out;
```

Limit: an invoice without a number cannot be checked. Rows are compared in register order, so old rows come first and the new file is the one flagged.

## Monthly summary

Reads the saved register (Read File from Disk, then Extract from File) so it always sees every row. One row per month and category plus a TOTAL row per month. Each invoice counts once. Duplicates are left out. A `paid_nzd` column, if present, wins over the estimate.

```javascript
const seen = new Set();
const groups = {};
const num = v => (typeof v === 'number' && isFinite(v) ? v : 0);
for (const item of $input.all()) {
  const j = item.json;
  const key = j.file;
  if (!key || seen.has(key) || j.status === 'duplicate') continue;
  seen.add(key);
  const month = String(j.invoice_date || '').slice(0, 7) || 'unknown';
  const category = j.category || 'unknown';
  const paid = typeof j.paid_nzd === 'number' ? j.paid_nzd : null;
  const total = paid !== null ? paid : num(j.total_nzd);
  const gst = num(j.gst_nzd);
  for (const cat of [category, 'TOTAL']) {
    const k = `${month}|${cat}`;
    groups[k] ??= { month, category: cat, invoices: 0, total_nzd: 0, gst_nzd: 0 };
    groups[k].invoices += 1;
    groups[k].total_nzd += total;
    groups[k].gst_nzd += gst;
  }
}
const r2 = v => Math.round(v * 100) / 100;
return Object.values(groups)
  .sort((a, b) => a.month.localeCompare(b.month) || (a.category === 'TOTAL') - (b.category === 'TOTAL') || a.category.localeCompare(b.category))
  .map(g => ({ json: { ...g, total_nzd: r2(g.total_nzd), gst_nzd: r2(g.gst_nzd), net_nzd: r2(g.total_nzd - g.gst_nzd) } }));
```

Check it once outside n8n: group the register by month and category in a script and compare the counts, totals and GST row by row.

## Run log

One row per processing date, computed from the register's `processed_at` column. No separate log file to break or read first. Rows from before tracking are grouped together.

```javascript
const groups = {};
const seen = new Set();
for (const item of $input.all()) {
  const j = item.json;
  if (!j.file) continue;
  const run = j.processed_at ? String(j.processed_at).slice(0, 10) : 'before tracking';
  const key = `${run}|${j.file}`;
  if (seen.has(key)) continue;
  seen.add(key);
  groups[run] ??= { run_date: run, invoices: 0, ok: 0, duplicates: 0, needs_review: 0 };
  const g = groups[run];
  g.invoices += 1;
  if (j.status === 'duplicate') g.duplicates += 1;
  else if (j.status === 'ok') g.ok += 1;
  else g.needs_review += 1;
}
const rank = d => (d === 'before tracking' ? '' : d);
return Object.values(groups)
  .sort((a, b) => rank(a.run_date).localeCompare(rank(b.run_date)))
  .map(g => ({ json: g }));
```

## Needs review (email)

Branch from the last Code node before the file is written, then a Gmail Send a message node with Subject `{{ $json.subject }}` and Message `{{ $json.body }}`. Returning an empty list means no email on clean days.

```javascript
const today = new Date().toLocaleDateString('en-CA', { timeZone: 'Pacific/Auckland' });
const seen = new Set();
const flagged = [];
for (const item of $input.all()) {
  const j = item.json;
  if (j.processed_at !== today || j.status === 'ok' || seen.has(j.file)) continue;
  seen.add(j.file);
  flagged.push(`- ${j.file} (${j.supplier || 'unknown supplier'}, ${j.status}): ${j.review_note || 'no note'}`);
}
if (flagged.length === 0) return [];
return [{ json: {
  subject: `${flagged.length} invoice(s) need review`,
  body: `These invoices from today's run need a quick look:\n\n${flagged.join('\n')}\n\nRegister: invoice_register_AI.xlsx`
} }];
```

In the Gmail node, Options, turn off Append n8n Attribution, or every email ends with an advert.

## Gmail intake: route attachments

Workflow: trigger, Gmail Get Many messages (Simplify off, search `has:attachment filename:pdf newer_than:10d`, or the dynamic query from the next section, Options Download Attachments on and Settings > Always Output Data on), this Code node, then Write File to Disk with the path in Expression mode using forward slashes: `C:/Users/<you>/.../<year folder>/{{ $json.folder }}/{{ $json.fileName }}`, binary field `data`, Execute Once off. Saving the same file again on a later run is harmless: the name is built from the email date, type and supplier, so the flow sees a name it already knows. Test first up to this Code node and read the output, then run the Write node once and move the test PDFs out.

```javascript
// Route attachments: keeps only PDFs from known suppliers and decides folder and file name.
// To add a supplier, add one line to ROUTES. 'match' is a piece of the sender's email address.
const ROUTES = [
  { match: 'examplesoft',      folder: '01_Software_Subscriptions', type: 'Software',  supplier: 'Example Software' },
  { match: 'exampledomains',   folder: '01_Software_Subscriptions', type: 'Domain',    supplier: 'Example Domains' },
  { match: 'exampleapp',       folder: '01_Software_Subscriptions', type: 'Software',  supplier: 'Example App' },
  { match: 'exampleregistrar', folder: '01_Software_Subscriptions', type: 'Domain',    supplier: 'Example Registrar' },
  { match: 'examplepower',     folder: '05_Home_Office_Power',      type: 'Power',     supplier: 'Example Power' },
  { match: 'examplebroadband', folder: '06_Home_Office_Broadband',  type: 'Broadband', supplier: 'Example Broadband' },
  { match: 'examplemobile',    folder: '07_Mobile_Phone',           type: 'Mobile',    supplier: 'Example Mobile' },
  { match: 'exampleevents',    folder: '09_Networking_Events',      type: 'Event',     supplier: 'Example Events' },
];
const TZ = 'Pacific/Auckland';

const out = [];
for (const item of $input.all()) {
  const j = item.json;
  const sender = String(j.from?.value?.[0]?.address || j.from?.text || '').toLowerCase();
  let route = ROUTES.find(r => sender.includes(r.match));
  if (!item.binary) continue;
  if (!route) {
    // Unknown sender: keep it only when the subject looks like an invoice, so nothing is missed.
    if (!/invoice|receipt/i.test(String(j.subject || ''))) continue;
    const domain = (sender.split('@')[1] || 'unknown').split('.')[0].replace(/[^a-z0-9]/g, '');
    route = { folder: '_inbox_to_sort', type: 'Review', supplier: domain || 'unknown' };
  }
  const when = j.date ? new Date(j.date) : new Date(Number(j.internalDate));
  const day = when.toLocaleDateString('en-CA', { timeZone: TZ });
  let n = 0;
  for (const [key, bin] of Object.entries(item.binary)) {
    const isPdf = String(bin.mimeType || '').includes('pdf') || String(bin.fileName || '').toLowerCase().endsWith('.pdf');
    if (!isPdf) continue;
    n += 1;
    const fileName = `${day}_${route.type}_${route.supplier}${n > 1 ? '_' + n : ''}.pdf`;
    out.push({
      json: { hasFile: true, messageId: j.id, folder: route.folder, fileName, sender },
      binary: { data: { ...bin, fileName } },
    });
  }
}
// Nothing to save this time: one marker item keeps the run going so it can still be recorded as successful.
if (!out.length) return [{ json: { hasFile: false } }];
return out;
```

## Gmail intake: search from the last successful run

A fixed look-back such as `newer_than:10d` silently loses invoices after a long gap (lesson 34). Instead, remember when the last run finished and search from there, with an overlap, a cap and a fallback.

Wiring: both triggers, then `Build search window`, then the Gmail node with the search set to the expression `{{ $json.query }}`. In parallel, `Build search window` also goes to an IF node `Run was late?` (condition: `{{ $json.late || $json.capped }}` is true), then a Gmail Send node with the late notice. After `Route attachments`, an IF node `Any PDF to save?` (condition: `{{ $json.hasFile }}` is true): true goes to Write File to Disk, then `Remember successful run`; false goes straight to `Remember successful run`. Set `Remember successful run` to Execute Once.

```javascript
// Build search window: from the last successful run (plus 2 days of overlap), never more than 60 days back.
// First run, or a manual test run (n8n does not store this value then): falls back to 10 days.
const MAX_DAYS = 60, FALLBACK_DAYS = 10, OVERLAP_DAYS = 2, LATE_AFTER_DAYS = 9;
const store = $getWorkflowStaticData('global');
const now = Date.now();
const last = store.lastSuccess ? new Date(store.lastSuccess).getTime() : null;
const daysSince = last ? (now - last) / 86400000 : null;
let lookback = last ? Math.ceil(daysSince) + OVERLAP_DAYS : FALLBACK_DAYS;
const capped = lookback > MAX_DAYS;
lookback = Math.min(lookback, MAX_DAYS);
const from = new Date(now - lookback * 86400000);
const ymd = from.toLocaleDateString('en-CA', { timeZone: 'Pacific/Auckland' }).replace(/-/g, '/');
return [{ json: {
  query: `has:attachment filename:pdf after:${ymd}`,
  lookbackDays: lookback,
  daysSinceLastRun: last ? Math.round(daysSince * 10) / 10 : null,
  late: last ? daysSince > LATE_AFTER_DAYS : false,
  capped,
} }];
```

```javascript
// Remember successful run: records that this run finished.
// n8n keeps this value only for published (scheduled) runs, not for manual test runs.
const store = $getWorkflowStaticData('global');
store.lastSuccess = new Date().toISOString();
return [{ json: { lastSuccess: store.lastSuccess } }];
```

The late notice cannot fire when n8n was off, because nothing is running. It tells you after the fact how far back the search went.

## Formatted Excel report for the accountant (ExcelJS)

Goal: a client-ready workbook built from the register on every run, so months, categories and invoices appear on their own as the register grows. Three sheets: `Summary` (four cards, month and category tables with spend, deductible, business use % and bars, the biggest row highlighted), `Invoices` (one row per invoice, filters, editable business use %, deductible) and `Notes`.

Setup once, in PowerShell: `npm install -g exceljs`, then `setx NODE_PATH "$(npm root -g)"`, `setx NODE_FUNCTION_ALLOW_EXTERNAL "exceljs"`, `setx NODE_FUNCTION_ALLOW_BUILTIN "fs"`, and restart n8n from a new terminal. In the flow: a Code node (Run Once for All Items) fed by the node that holds all register lines, then Read/Write Files from Disk, Write File to Disk, binary field `data`.

Everything that changes per client sits in `CONFIG` (name, title, logo path and size, colours, fonts, GST registration, business use rules). Design rules and checks are in `client-delivery.md`; the lessons behind the choices are 22 to 29 in `SKILL.md`. The code was tested outside n8n against a recalculation (0 errors, cached values equal to recalculated values) and rendered to an image; always repeat both after changing it.

```javascript
// ============================================================================
// Accountant report builder for n8n (Code node, "Run Once for All Items")
// Input : the invoice register rows (one item per line, as in "Add NZD columns")
// Output: one item with the formatted Excel file as binary property "data"
// Needs : NODE_FUNCTION_ALLOW_EXTERNAL=exceljs and NODE_FUNCTION_ALLOW_BUILTIN=fs
// Per client: change ONLY the CONFIG block below.
// ============================================================================
const ExcelJS = require('exceljs');
const fs = require('fs');

// ------------------------------- CONFIG ------------------------------------
const CONFIG = {
  preparedFor: 'Client Ltd',
  title: 'What did the business spend, and where?',
  kicker: 'ACCOUNTANT REPORT · EXPENSES FROM INVOICES',
  footer: 'Prepared by Your Name · you@example.com · example.com',
  logoPath: 'C:/path/to/client-logo.png',
  logoSize: { width: 170, height: 85 },
  outputName: 'Invoice_Report_Accountant.xlsx',

  // GST-registered businesses claim the GST back and deduct the amount excluding GST.
  // Not registered: the whole amount (GST included) is the expense, and no GST is claimed.
  gstRegistered: false,

  // Share of each supplier's invoices that is for the business. Matched on supplier name.
  // "lines" lets one invoice mix two uses (matched on the line description).
  // Anything not listed counts as 100% business. Confirm every percentage with the accountant.
  businessUse: [
    { supplier: /power company/i, pct: 0.10, note: 'Home office share of electricity' },
    { supplier: /internet provider/i, pct: 0.25, note: 'Home internet, work hours vs personal use' },
    { supplier: /phone company/i, pct: 0.20, note: 'Mobile plan 20%, device instalment 50%', lines: [{ match: /instalment|device/i, pct: 0.50 }] },
  ],

  colors: {              // hex, no #
    band: '101B2E',      // header band and table headers
    deep: '12274A',      // section labels, totals
    accent: '1A4A82',    // key numbers
    soft: '7FA3C9',      // bars and small labels
    highlight: 'E07B1F', // the biggest bar in each table (where most was spent)
    highlightBg: 'FDEBD6', // soft background of that row
    totalBg: 'E7EEF6',   // background of the total rows
    ice: 'E7EEF6',       // title text on the band
    onBand: 'C3D2E3',    // secondary text on the band
    page: 'FAF8F3',      // page background
    stripe: 'F3F1EA',    // alternate rows
    ink: '201C17', mid: '4A443C', muted: '5C564A',
  },
  // Fonts that exist on every Windows/Mac with Office. To use the website fonts (Source Sans 3 / Source Serif 4),
  // install them on the computer that opens the file, otherwise Excel swaps them for something else.
  fonts: { head: 'Calibri', body: 'Calibri', serif: 'Georgia' },
};
// ---------------------------------------------------------------------------

const C = CONFIG.colors, FN = CONFIG.fonts, REG = CONFIG.gstRegistered;
const argb = (h) => 'FF' + h;
const MONEY = '#,##0.00;[Red]-#,##0.00;"-"';
const PCT = '0%';
const MON = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
const monthLabel = (d) => `${MON[d.getUTCMonth()]} ${d.getUTCFullYear()}`;
const num = (v) => { if (v === null || v === undefined || v === '') return null; const n = parseFloat(String(v).replace(/[^0-9.\-]/g, '')); return Number.isFinite(n) ? n : null; };
const r2 = (n) => Math.round(n * 100) / 100;
const sum = (arr, f) => r2(arr.reduce((s, x) => s + f(x), 0));
const dollars = (n) => '$' + n.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });

// ---- 1. one row per invoice ------------------------------------------------
const lines = {};
for (const i of $input.all()) { const j = i.json; const k = `${j.supplier}|${j.invoice_number || ''}`; (lines[k] = lines[k] || []).push(j); }

function usePct(supplier, invLines) {
  const rule = CONFIG.businessUse.find((r) => r.supplier.test(supplier));
  if (!rule) return 1;
  if (!rule.lines) return rule.pct;
  let tot = 0, ded = 0;
  for (const l of invLines) {
    const a = num(l.amount_nzd) ?? 0;
    const lr = rule.lines.find((x) => x.match.test(String(l.description || '')));
    tot += a; ded += a * (lr ? lr.pct : rule.pct);
  }
  return tot > 0 ? ded / tot : rule.pct;
}

const seen = new Set();
const rows = [];
for (const i of $input.all()) {
  const j = i.json;
  if (!j.supplier || !j.invoice_date) continue;
  if (String(j.status || '').toLowerCase() === 'duplicate') continue;
  const key = `${j.supplier}|${j.invoice_number || ''}`;
  if (seen.has(key)) continue;
  seen.add(key);
  const [y, m, d] = String(j.invoice_date).slice(0, 10).split('-').map(Number);
  const cur = String(j.currency || 'NZD');
  const total = num(j.total_nzd) ?? 0, gst = num(j.gst_nzd) ?? 0, paid = num(j.paid_nzd);
  const used = paid !== null ? paid : total;
  const ex = r2(total - gst);
  const pct = Math.round(usePct(String(j.supplier), lines[key]) * 10000) / 10000;
  rows.push({
    date: new Date(Date.UTC(y, m - 1, d)), month: new Date(Date.UTC(y, m - 1, 1)),
    supplier: String(j.supplier), no: j.invoice_number ? String(j.invoice_number) : 'n/a',
    cat: String(j.category || 'Uncategorised').replace(/^\d+_/, '').replace(/_/g, ' '),
    cur, total, gst, ex, paid, used, diff: paid !== null ? r2(paid - total) : '',
    pct, ded: r2((REG ? ex : used) * pct), gstc: r2(gst * pct),
    basis: paid !== null ? 'Bank statement' : (cur === 'NZD' ? 'NZD invoice' : 'Estimated (ECB rate)'),
    status: ['ok', ''].includes(String(j.status || '').toLowerCase()) ? 'OK' : 'Review',
  });
}
rows.sort((a, b) => a.date - b.date);
if (!rows.length) throw new Error('No invoices to report');

// Invoices sheet columns (letters follow this order, starting at B)
const KEYS = ['date', 'month', 'supplier', 'no', 'cat', 'cur', 'total', 'gst', 'ex', 'paid', 'used', 'diff', 'pct', 'ded', ...(REG ? ['gstc'] : []), 'basis', 'status'];
const LET = {}; KEYS.forEach((k, i) => { LET[k] = String.fromCharCode(66 + i); });
const LASTL = LET.status, LASTN = 66 + KEYS.length - 1 - 64; // last column number (A=1)

const n = rows.length, F = 6, E = F + n - 1;
const R = (k) => `Invoices!$${LET[k]}$${F}:$${LET[k]}$${E}`;
const months = [...new Set(rows.map((r) => r.month.getTime()))].sort((a, b) => a - b).map((t) => new Date(t));
const catTotals = {};
rows.forEach((r) => { catTotals[r.cat] = (catTotals[r.cat] || 0) + r.used; });
const cats = Object.keys(catTotals).sort((a, b) => catTotals[b] - catTotals[a]);

// ---- 2. styling helpers ------------------------------------------------------
const fillOf = (h) => ({ type: 'pattern', pattern: 'solid', fgColor: { argb: argb(h) } });
const fontOf = (name, size, bold, color, italic) => ({ name, size, bold: !!bold, italic: !!italic, color: { argb: argb(color) } });
function put(ws, addr, value, o = {}) {
  const c = ws.getCell(addr);
  c.value = value;
  if (o.font) c.font = o.font;
  if (o.bg) c.fill = fillOf(o.bg);
  if (o.nf) c.numFmt = o.nf;
  if (o.al) c.alignment = o.al;
  if (o.border) c.border = o.border;
  return c;
}
function paint(ws, r1, c1, r2_, c2, color) { for (let r = r1; r <= r2_; r++) for (let c = c1; c <= c2; c++) ws.getCell(r, c).fill = fillOf(color); }
const CENTER = { horizontal: 'center', vertical: 'middle' };
const totalBorder = { top: { style: 'medium', color: { argb: argb(C.band) } }, bottom: { style: 'double', color: { argb: argb(C.band) } } };

const wb = new ExcelJS.Workbook();
wb.creator = CONFIG.preparedFor; wb.created = new Date();
wb.calcProperties.fullCalcOnLoad = true;
const ws = wb.addWorksheet('Summary', { views: [{ showGridLines: false }], properties: { tabColor: { argb: argb(C.band) } } });
const wi = wb.addWorksheet('Invoices', { views: [{ showGridLines: false, state: 'frozen', ySplit: 5 }], properties: { tabColor: { argb: argb(C.accent) } } });
const wn = wb.addWorksheet('Notes', { views: [{ showGridLines: false }], properties: { tabColor: { argb: 'FFC9C6BD' } } });

let logoId = null;
try { logoId = wb.addImage({ buffer: fs.readFileSync(CONFIG.logoPath), extension: 'png' }); } catch (e) { logoId = null; }

function band(sheet, lastCol, heights, titleSize, logo, title) {
  paint(sheet, 1, 1, heights.length, lastCol, C.band);
  heights.forEach((h, i) => { sheet.getRow(i + 1).height = h; });
  if (logoId !== null) sheet.addImage(logoId, { tl: { col: 1.1, row: 0.35 }, ext: logo });
  else put(sheet, 'B2', CONFIG.preparedFor, { font: fontOf(FN.serif, 16, false, C.ice) });
  put(sheet, 'D2', CONFIG.kicker, { font: fontOf(FN.head, 10.5, true, C.soft) });
  put(sheet, 'D3', title, { font: fontOf(FN.serif, titleSize, false, C.ice) });
}

// ============================ INVOICES SHEET =================================
const WID = { date: 14, month: 12, supplier: 38, no: 22, cat: 26, cur: 11, total: 15, gst: 12, ex: 16, paid: 15, used: 15, diff: 13, pct: 13, ded: 15, gstc: 14, basis: 24, status: 11 };
wi.getColumn(1).width = 2.5; KEYS.forEach((k, i) => { wi.getColumn(i + 2).width = WID[k]; }); wi.getColumn(LASTN + 1).width = 2.5;
paint(wi, 1, 1, E + 4, LASTN + 1, C.page);
band(wi, LASTN + 1, [6, 22, 32, 20], 20, { width: 120, height: 60 }, 'Invoice register');
put(wi, 'D4', `All amounts in NZD. ${REG ? 'GST-registered: deductions exclude GST.' : 'Not registered for GST: deductions include GST.'} Blue percentages can be edited.`, { font: fontOf(FN.body, 10.5, false, C.onBand) });
const LABEL = { date: 'Date', month: 'Month', supplier: 'Supplier', no: 'Invoice no.', cat: 'Category', cur: 'Currency', total: 'Invoice total', gst: 'GST', ex: 'Total excl. GST', paid: 'Paid per bank', used: 'Amount used', diff: 'Difference', pct: 'Business use', ded: REG ? 'Deductible (excl. GST)' : 'Deductible', gstc: 'GST claimable', basis: 'Basis', status: 'Status' };
KEYS.forEach((k) => put(wi, `${LET[k]}5`, LABEL[k], { font: fontOf(FN.head, 10.5, true, C.page), bg: C.band, al: { ...CENTER, wrapText: true } }));
wi.getRow(5).height = 32;
wi.getCell(5, 1).fill = fillOf(C.band); wi.getCell(5, LASTN + 1).fill = fillOf(C.band); // header row runs edge to edge
const MONEYK = ['total', 'gst', 'ex', 'paid', 'used', 'diff', 'ded', 'gstc'];
rows.forEach((r, i) => {
  const x = F + i, bg = i % 2 === 0 ? 'FFFFFF' : C.stripe, L = (k) => `${LET[k]}${x}`;
  const val = {
    date: r.date, month: r.month, supplier: r.supplier, no: r.no, cat: r.cat, cur: r.cur, total: r.total, gst: r.gst,
    ex: { formula: `${L('total')}-${L('gst')}`, result: r.ex }, paid: r.paid,
    used: { formula: `IF(${L('paid')}="",${L('total')},${L('paid')})`, result: r.used },
    diff: { formula: `IF(${L('paid')}="","",${L('paid')}-${L('total')})`, result: r.diff },
    pct: r.pct, ded: { formula: `ROUND(${REG ? L('ex') : L('used')}*${L('pct')},2)`, result: r.ded },
    gstc: { formula: `ROUND(${L('gst')}*${L('pct')},2)`, result: r.gstc }, basis: r.basis, status: r.status,
  };
  KEYS.forEach((k) => {
    const isMoney = MONEYK.includes(k);
    const font = k === 'supplier' ? fontOf(FN.head, 11, true, C.ink)
      : k === 'ded' ? fontOf(FN.head, 11, true, C.accent) : k === 'used' ? fontOf(FN.head, 11, true, C.deep)
      : k === 'pct' ? fontOf(FN.body, 11, true, '0000FF') : k === 'month' ? fontOf(FN.body, 11, false, C.muted) : fontOf(FN.body, 11, false, C.ink);
    put(wi, L(k), val[k], {
      bg, font, nf: k === 'date' ? 'dd mmm yyyy' : k === 'month' ? 'mmm yyyy' : k === 'pct' ? PCT : isMoney ? MONEY : undefined,
      al: { vertical: 'middle', horizontal: isMoney ? 'right' : ['pct', 'cur', 'status'].includes(k) ? 'center' : 'left', indent: ['date', 'supplier', 'no', 'cat', 'basis'].includes(k) ? 1 : (isMoney ? 1 : 0) },
    });
  });
  wi.getRow(x).height = 24;
});
const T = E + 1;
for (let c = 2; c <= LASTN; c++) put(wi, wi.getCell(T, c).address, null, { bg: C.totalBg, border: totalBorder });
put(wi, `${LET.supplier}${T}`, 'TOTAL', { font: fontOf(FN.head, 13, true, C.deep), bg: C.totalBg, border: totalBorder, al: { indent: 1, vertical: 'middle' } });
['total', 'gst', 'ex', 'used', 'ded', ...(REG ? ['gstc'] : [])].forEach((k) => {
  const col = LET[k], res = sum(rows, (r) => r[k]);
  put(wi, `${col}${T}`, { formula: `SUM(${col}${F}:${col}${E})`, result: res }, { nf: MONEY, font: fontOf(FN.head, 13, true, C.deep), bg: C.totalBg, border: totalBorder, al: { horizontal: 'right', vertical: 'middle', indent: 1 } });
});
wi.getRow(T).height = 28;
wi.autoFilter = `B5:${LASTL}${E}`;
wi.addConditionalFormatting({ ref: `${LET.status}${F}:${LET.status}${E}`, rules: [{ type: 'cellIs', operator: 'equal', formulae: ['"Review"'], priority: 1,
  style: { font: { bold: true, color: { argb: 'FF9B2C1F' } }, fill: { type: 'pattern', pattern: 'solid', bgColor: { argb: 'FFF8D7D3' } } } }] });
wi.pageSetup = { orientation: 'landscape', fitToPage: true, fitToWidth: 1, fitToHeight: 0, printTitlesRow: '5:5' };

// ============================ SUMMARY SHEET ==================================
// columns: B-D card 1 | E gap | F-H card 2 | I gap | J-L card 3 | M gap | N-P card 4
const GAPS = [5, 9, 13];
ws.getColumn(1).width = 2.5; for (let c = 2; c <= 16; c++) ws.getColumn(c).width = GAPS.includes(c) ? 2.5 : 13.5; ws.getColumn(17).width = 2.5;
paint(ws, 1, 1, 46, 17, C.page);
band(ws, 17, [8, 24, 40, 26, 8], 24, CONFIG.logoSize, CONFIG.title);
put(ws, 'N2', 'PREPARED FOR', { font: fontOf(FN.head, 10, true, C.soft) });
put(ws, 'N3', CONFIG.preparedFor, { font: fontOf(FN.serif, 14, false, C.ice) });
const minD = rows[0].date, maxD = rows[rows.length - 1].date;
put(ws, 'N4', { formula: `"Period: "&TEXT(MIN(${R('date')}),"mmm yyyy")&" to "&TEXT(MAX(${R('date')}),"mmm yyyy")`, result: `Period: ${monthLabel(minD)} to ${monthLabel(maxD)}` }, { font: fontOf(FN.body, 11, false, C.onBand) });
ws.getRow(6).height = 10; ws.getRow(7).height = 10;

const totalSpend = sum(rows, (r) => r.used), totalGst = sum(rows, (r) => r.gst), totalDed = sum(rows, (r) => r.ded), totalGstc = sum(rows, (r) => r.gstc);
const matched = rows.filter((r) => r.paid !== null && r.paid > 0).length, review = rows.filter((r) => r.status === 'Review').length;
const card2 = REG
  ? ['GST TO CLAIM', 'What can we claim back?', { formula: `TEXT(SUM(${R('gstc')}),"$#,##0.00")`, result: dollars(totalGstc) }, 'business share of the GST']
  : ['DEDUCTIBLE EXPENSES', 'What counts as a business cost?', { formula: `TEXT(SUM(${R('ded')}),"$#,##0.00")`, result: dollars(totalDed) }, { formula: `TEXT(SUM(${R('ded')})/SUM(${R('used')}),"0%")&" of total spend"`, result: `${Math.round((totalDed / totalSpend) * 100)}% of total spend` }];
const cards = [
  [2, 4, 'TOTAL SPEND', 'What did we pay, GST included?', { formula: `TEXT(SUM(${R('used')}),"$#,##0.00")`, result: dollars(totalSpend) }, { formula: `"across "&COUNTA(${R('no')})&" invoices"`, result: `across ${n} invoices` }],
  [6, 8, ...card2],
  [10, 12, 'CHECKED AGAINST BANK', 'How much is confirmed?', { formula: `COUNTIF(${R('paid')},">0")`, result: matched }, { formula: `"of "&COUNTA(${R('no')})&" invoices (quarterly)"`, result: `of ${n} invoices (quarterly)` }],
  [14, 16, 'NEEDS REVIEW', 'Anything to look at?', { formula: `COUNTIF(${R('status')},"Review")`, result: review }, { formula: 'IF(N11=0,"All clear","See the Invoices tab")', result: review === 0 ? 'All clear' : 'See the Invoices tab' }],
];
cards.forEach(([a, b, label, q, f, sub]) => {
  for (let c = a; c <= b; c++) { ws.getCell(8, c).fill = fillOf(C.accent); for (let r = 9; r <= 12; r++) ws.getCell(r, c).fill = fillOf('FFFFFF'); }
  [[9, label, fontOf(FN.head, 10.5, true, C.deep)], [10, q, fontOf(FN.body, 11, false, C.muted)], [11, f, fontOf(FN.serif, 28, false, C.deep)], [12, sub, fontOf(FN.head, 11, true, C.accent)]].forEach(([r, v, ft]) => {
    ws.mergeCells(r, a, r, b); put(ws, ws.getCell(r, a).address, v, { font: ft, al: CENTER });
  });
});
[[8, 4], [9, 24], [10, 20], [11, 44], [12, 24], [13, 16]].forEach(([r, h]) => { ws.getRow(r).height = h; });

function section(r, t) { put(ws, `B${r}`, t, { font: fontOf(FN.head, 11, true, C.deep) }); ws.getRow(r).height = 24; }
function headerRow(r, name) {
  paint(ws, r, 2, r, 16, C.band);
  ws.mergeCells(r, 2, r, 3); ws.mergeCells(r, 11, r, 16);
  [[2, name], [4, 'Invoices'], [6, 'GST'], [7, 'Total spend'], [8, 'Deductible'], [10, 'Business use'], [11, 'Share of spend']].forEach(([c, t]) =>
    put(ws, ws.getCell(r, c).address, t, { font: fontOf(FN.head, 10.5, true, C.page), al: CENTER }));
  ws.getRow(r).height = 26;
}
function dataRow(r, i, label, isDate, d, ref) {
  const isMax = d.tot === d.max && d.max > 0;
  const bg = isMax ? C.highlightBg : (i % 2 === 0 ? 'FFFFFF' : C.stripe);
  paint(ws, r, 2, r, 16, bg); ws.mergeCells(r, 2, r, 3); ws.mergeCells(r, 11, r, 16);
  put(ws, `B${r}`, label, { font: fontOf(FN.head, 11, true, C.ink), nf: isDate ? 'mmm yyyy' : undefined, al: { horizontal: 'left', indent: 1, vertical: 'middle' } });
  put(ws, `D${r}`, { formula: ref.cnt, result: d.cnt }, { nf: '0', font: fontOf(FN.body, 11, false, C.ink), al: CENTER });
  put(ws, `F${r}`, { formula: ref.gst, result: d.gst }, { nf: MONEY, font: fontOf(FN.body, 11, false, C.ink), al: { horizontal: 'right', vertical: 'middle', indent: 1 } });
  put(ws, `G${r}`, { formula: ref.tot, result: d.tot }, { nf: MONEY, font: fontOf(FN.head, 11, true, isMax ? C.highlight : C.accent), al: { horizontal: 'right', vertical: 'middle', indent: 1 } });
  put(ws, `H${r}`, { formula: ref.ded, result: d.ded }, { nf: MONEY, font: fontOf(FN.body, 11, false, C.ink), al: { horizontal: 'right', vertical: 'middle', indent: 1 } });
  put(ws, `J${r}`, { formula: `IFERROR(H${r}/G${r},0)`, result: d.tot > 0 ? d.ded / d.tot : 0 }, { nf: PCT, font: fontOf(FN.body, 11, false, C.ink), al: CENTER });
  const len = d.max > 0 ? Math.max(1, Math.round((d.tot / d.max) * 30)) : 0;
  put(ws, `K${r}`, { formula: ref.bar(r), result: '█'.repeat(len) }, { font: fontOf(FN.body, 10, false, isMax ? C.highlight : C.soft), al: { horizontal: 'left', indent: 1, vertical: 'middle' } });
  ws.getRow(r).height = 24;
}
function totalRow(r, a, b) {
  paint(ws, r, 2, r, 16, C.totalBg);
  for (let c = 2; c <= 16; c++) ws.getCell(r, c).border = totalBorder;
  ws.mergeCells(r, 2, r, 3);
  put(ws, `B${r}`, 'TOTAL', { font: fontOf(FN.head, 13, true, C.deep), al: { horizontal: 'left', indent: 1, vertical: 'middle' } });
  const tf = fontOf(FN.head, 13, true, C.deep);
  put(ws, `D${r}`, { formula: `SUM(D${a}:D${b})`, result: n }, { nf: '0', font: tf, al: CENTER });
  [['F', totalGst], ['G', totalSpend], ['H', totalDed]].forEach(([L_, res]) =>
    put(ws, `${L_}${r}`, { formula: `SUM(${L_}${a}:${L_}${b})`, result: res }, { nf: MONEY, font: tf, al: { horizontal: 'right', vertical: 'middle', indent: 1 } }));
  put(ws, `J${r}`, { formula: `IFERROR(H${r}/G${r},0)`, result: totalSpend > 0 ? totalDed / totalSpend : 0 }, { nf: PCT, font: tf, al: CENTER });
  ws.getRow(r).height = 30;
}
const stat = (arr, key, val) => {
  const rr = arr.filter((r) => r[key] === val);
  return { cnt: rr.length, gst: sum(rr, (x) => x.gst), tot: sum(rr, (x) => x.used), ded: sum(rr, (x) => x.ded) };
};

// month table
section(14, 'MONTH BY MONTH'); headerRow(15, 'Month');
const m0 = 16, mStats = months.map((m) => { const t = m.getTime(); const rr = rows.filter((r) => r.month.getTime() === t); return { cnt: rr.length, gst: sum(rr, (x) => x.gst), tot: sum(rr, (x) => x.used), ded: sum(rr, (x) => x.ded) }; });
const mMax = Math.max(...mStats.map((s) => s.tot)), m1 = m0 + months.length - 1;
months.forEach((m, i) => {
  const r = m0 + i;
  dataRow(r, i, m, true, { ...mStats[i], max: mMax }, {
    cnt: `COUNTIFS(${R('month')},$B${r})`, gst: `SUMIFS(${R('gst')},${R('month')},$B${r})`,
    tot: `SUMIFS(${R('used')},${R('month')},$B${r})`, ded: `SUMIFS(${R('ded')},${R('month')},$B${r})`,
    bar: (x) => `REPT("█",MAX(1,ROUND(G${x}/MAX($G$${m0}:$G$${m1})*30,0)))` });
});
totalRow(m1 + 1, m0, m1);

// category table
const cs = m1 + 3; section(cs, 'BY CATEGORY'); headerRow(cs + 1, 'Category');
const k0 = cs + 2, k1 = k0 + cats.length - 1;
const cStats = cats.map((c) => stat(rows, 'cat', c)), cMax = Math.max(...cStats.map((s) => s.tot));
cats.forEach((cat, i) => {
  const r = k0 + i;
  dataRow(r, i, cat, false, { ...cStats[i], max: cMax }, {
    cnt: `COUNTIFS(${R('cat')},$B${r})`, gst: `SUMIFS(${R('gst')},${R('cat')},$B${r})`,
    tot: `SUMIFS(${R('used')},${R('cat')},$B${r})`, ded: `SUMIFS(${R('ded')},${R('cat')},$B${r})`,
    bar: (x) => `REPT("█",MAX(1,ROUND(G${x}/MAX($G$${k0}:$G$${k1})*30,0)))` });
});
totalRow(k1 + 1, k0, k1);

// keep the highlight live if numbers are edited
[[m0, m1], [k0, k1]].forEach(([a, b]) => {
  ws.addConditionalFormatting({ ref: `G${a}:G${b} K${a}:K${b}`, rules: [{ type: 'expression', priority: 1, formulae: [`$G${a}=MAX($G$${a}:$G$${b})`],
    style: { font: { bold: true, color: { argb: argb(C.highlight) } } } }] });
});

// notes under the tables
const nr = k1 + 3;
put(ws, `B${nr}`, 'HOW TO READ THIS', { font: fontOf(FN.head, 11, true, C.deep) });
['Amounts are in NZD. Invoices in other currencies use the bank statement amount once it is confirmed, otherwise an ECB estimate.',
  'The orange row in each table is where most was spent. The bank statement is the source of truth for what was actually paid.',
  REG ? 'Deductible = amount excluding GST x business use %. GST claimable = GST x business use %.'
      : 'Deductible = amount paid x business use % (not registered for GST, so GST is part of the cost). Confirm percentages with your accountant.',
  'Every row traces back to a PDF in the receipts folder. Use the Invoices tab to filter by supplier, month or category.'].forEach((t, i) =>
  put(ws, `B${nr + 1 + i}`, t, { font: fontOf(FN.body, 11, false, C.mid) }));
put(ws, `B${nr + 6}`, CONFIG.footer, { font: fontOf(FN.body, 10.5, false, C.muted) });
ws.pageSetup = { orientation: 'landscape', fitToPage: true, fitToWidth: 1, fitToHeight: 0 };

// ============================== NOTES SHEET ==================================
[2.5, 30, 110, 2.5].forEach((w, i) => { wn.getColumn(i + 1).width = w; });
paint(wn, 1, 1, 16, 4, C.page);
put(wn, 'B2', 'Data notes', { font: fontOf(FN.serif, 22, false, C.deep) }); wn.getRow(2).height = 36;
put(wn, 'B3', 'Where the numbers come from and what to check.', { font: fontOf(FN.body, 11.5, false, C.mid) });
['TOPIC', 'NOTE'].forEach((h, j) => put(wn, wn.getCell(5, 2 + j).address, h, { font: fontOf(FN.head, 10.5, true, C.page), bg: C.band, al: CENTER }));
wn.getRow(5).height = 26;
const ruleText = CONFIG.businessUse.map((r) => `${r.supplier.source.replace(/\\/g, '')} ${Math.round(r.pct * 100)}%${r.lines ? ' (' + r.note + ')' : ''}`).join(' · ');
[['Source', 'Supplier invoices (PDF) saved in the receipts folder. An automation reads each one and records it in a register.'],
  ['Duplicates', 'The same supplier and invoice number is counted once. Repeats are flagged in the register and left out of this report.'],
  ['Currency', 'NZD invoices are exact. Foreign invoices are estimated with ECB daily rates until the bank statement confirms the amount.'],
  ['Bank check', 'Statements arrive quarterly. Matched invoices show the amount actually paid and the difference from the estimate.'],
  ['Business use %', `Share of each bill that is for the business: ${ruleText}. Anything else counts as 100%. Percentages are set in the automation and should be confirmed with the accountant.`],
  ['GST', REG ? 'GST-registered: deductions exclude GST and the business share of GST is claimable.' : 'Not registered for GST: the GST on each invoice is part of the cost, so deductions use the amount paid.'],
  ['For the accountant', 'Which exchange rate and date should be used for foreign invoices, and are the business use percentages reasonable?']].forEach(([a, b], i) => {
  const r = 6 + i, bg = i % 2 === 0 ? 'FFFFFF' : C.stripe;
  put(wn, `B${r}`, a, { bg, font: fontOf(FN.head, 11, true, C.deep), al: { indent: 1, vertical: 'middle' } });
  put(wn, `C${r}`, b, { bg, font: fontOf(FN.body, 11, false, C.ink), al: { indent: 1, vertical: 'middle', wrapText: true } });
  wn.getRow(r).height = 36;
});

// ---- 3. return the file ------------------------------------------------------
const buffer = Buffer.from(await wb.xlsx.writeBuffer());
const binary = await this.helpers.prepareBinaryData(buffer, CONFIG.outputName, 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');
return [{ json: { file: CONFIG.outputName, invoices: n, total_spend: totalSpend, deductible: totalDed, needs_review: review }, binary: { data: binary } }];
```
