# Clients, licence, file naming

Not legal advice. Check current n8n terms and prices before quoting.

## Before the first meeting

- Have a working example on fake data and a repository to show.
- Ask which repetitive task costs most time and how often it happens. Write it down in minutes per week.
- Ask the question the other way too: if you started today, would this step need to exist?

## Who owns what

- **n8n:** the client's instance, on their computer or their n8n Cloud. The Sustainable Use Licence does not allow hosting n8n as a service for clients to build their own workflows on. Setting up and maintaining a flow inside the client's own instance is a different thing.
- **Credentials:** created in the client's accounts (Google, Anthropic). If the work ends, they revoke them.
- **AI usage:** the client's own API account, so they see their own cost.
- **Data:** always the client's. Tell them in writing what is sent to the AI (the invoices) and what is not. In New Zealand the Privacy Act 2020 applies.

## Setup session

1. Install n8n (local with `npx n8n`, or n8n Cloud if it must run without their computer on).
2. Agree folders and file names (below).
3. Import the base flow and set the home currency, categories and ignore list.
4. Connect Gmail (see `email-and-alerts.md`).
5. Schedule and publish. Add the error alert and the review alert.
6. Test with 5 to 10 real invoices, row by row with the client, including the awkward ones: a repeated invoice, a foreign currency, a document that is not an invoice, an unreadable PDF.
7. Hand over a one-page sheet: what it does, what to do when the alert arrives, where to look.

Remote sessions by screen share on the client's own computer keep everything in the client's accounts.

## Pricing shape

A one-off setup fee plus a monthly maintenance fee. The client pays their own n8n Cloud plan, the AI usage and their email. Verify n8n Cloud prices before quoting. Write down scope, data used, ownership and what happens when the service ends.

## File naming and folders (invoice registers)

Consistent names let the flow, the accountant and the person all find things.

- File: `YYYY-MM_Type_Supplier.pdf` (for example `2026-11_Power_ExamplePower.pdf`). The month is the invoice month.
- One folder per financial year, with category subfolders numbered so they sort (`01_Software_Subscriptions`, `05_Home_Office_Power`, and so on). The flow takes the category from the folder name.
- `Bank_Statements/YYYY-MM_Statement_Bank_Account.pdf` for statements, outside the invoice folders.
- `_agent_output/` for everything the flow writes (register, summary, run log). `_to_delete/` for files to remove later. Both are excluded from the flow's reading (lesson 10).
- Keep the register's `file` column equal to the exact file name: it is how the flow knows what is already processed.

## Quality and branding

What the client sees is the service. Collect their logo, colours, fonts, tone and the numbers the report depends on before building, and run the checklist in `client-delivery.md` before every handover.
