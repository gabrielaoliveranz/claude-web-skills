# Gmail connection and email alerts

## Why a Google "app" is needed

n8n needs permission to use a Gmail mailbox. Google requires an OAuth client for that, even when the only user is the owner. It is created once in Google Cloud (free).

## Steps for a normal Gmail account

1. Sign in to https://console.cloud.google.com with the mailbox's account. Create a project (for example `n8n-invoices`). Search for Gmail API and Enable it.
2. Open Google Auth Platform. App name, support email, Audience External, contact email.
3. Branding: add the home page address and the privacy policy address of a real website, and the domain under Authorised domains. Do **not** upload a logo: with a logo, Google asks for app verification.
4. Audience: add the mailbox as a test user, then **Publish app** (status In production). Publishing needs the home page and privacy policy addresses first, which is why step 3 comes first.
5. Clients: Create client, type Web application, Authorised redirect URI exactly `http://localhost:5678/rest/oauth2-credential/callback` (change host and port if n8n runs elsewhere). Copy the Client ID and Client secret.
6. In n8n: Credentials, Create, Gmail OAuth2 API, paste both, Sign in with Google. Leave Allowed HTTP Request Domains = All and Custom Scopes off.
7. Google shows 'Google has not verified this app'. For an app only you use this is expected: Advanced, then go to the app (unsafe).
8. The consent screen lists permissions, including one that allows permanently deleting all mail. Untick it if the flow only sends, reads and labels, and keep the others. If n8n later complains about missing permissions, reconnect with all ticked.

Why publish: if the app stays in Testing, Google drops the permission after 7 days and every alert silently stops.

## For a client

- Google Workspace (email on their own domain): create the project in their Google Cloud and mark the app **Internal**. No publishing, no privacy page, no 7-day expiry, no unverified warning.
- Normal Gmail: same as above with their website and privacy page.
- Microsoft 365: an app registration in Azure instead. Different steps, same idea.
- The credential must live in the client's account, so they can revoke it.

## Error alert

Purpose: an email when an automatic run fails.

1. New workflow `Invoices: error alert`. First node Error Trigger. Second node Gmail, Send a message, To the owner. Subject (Expression) `Workflow failed: {{ $json.workflow.name }}`. Message `The workflow "{{ $json.workflow.name }}" failed at the node "{{ $json.execution.lastNodeExecuted }}". Error: {{ $json.execution.error.message }} View the execution: {{ $json.execution.url }}`. Email Type Text. Attribution off.
2. Execute step on the Gmail node sends a test with sample data ('Example Workflow').
3. Save and Publish this workflow.
4. In the main workflow: menu, Settings, Error workflow, choose it, Save.

It only fires for automatic runs, not for a manual Execute workflow.

## Review alert

See `recipes.md`, Needs review. It only runs on days with new files, because the flow stops when there is nothing new. Email goes to the owner, not to the supplier.
