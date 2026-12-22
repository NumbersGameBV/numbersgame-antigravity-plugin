# NumbersGame for Antigravity

QuickBooks Online, Xero, Exact Online and Rillet bookkeeping, done inside Google
Antigravity. This plugin bundles the **NumbersGame Wizard** skill with the
**NumbersGame MCP servers**, so the agent can read and (with your confirmation)
write to the books of the companies your firm has connected to NumbersGame.

NumbersGame is a service for accounting firms and finance teams, operated by
Numbers Game B.V. (Amsterdam). You need a NumbersGame account with at least one
connected company. Sign up at <https://app.numbersgame.xyz>.

## Install

Install **NumbersGame** from the Antigravity Marketplace, or from this repository:

```
agy plugin install https://github.com/NumbersGameBV/numbersgame-antigravity-plugin
```

Then sign in to each NumbersGame MCP server the first time the agent uses it.
Antigravity offers new versions of the plugin when we publish them.

## What it does

- **Month-end close and book reviews**: trial balance, P&L, balance sheet,
  cash flow, aging, general ledger, and an issues report of what looks wrong.
- **Bank feed coding**: proposes a category for each bank transaction, then
  books what you approve.
- **Reconciliations**: payroll, Stripe payouts, bank statements imported from
  CSV, deferred revenue and revenue recognition.
- **Day-to-day bookkeeping**: invoices, bills, payments, credit memos,
  journal entries, purchase orders, time activities, vendors, customers and
  the chart of accounts.
- **Client deliverables**: board reports, close reports and supporting memos,
  as PDF or Excel, and your firm's own report templates.
- **Checks on request**: a health check of a client's books, budget against
  actual, and a tie-out of a client's own workbook against the books.
- **Company groups**: a consolidated P&L and balance sheet across a group's
  companies, with intercompany items flagged rather than silently eliminated.
- **Ramp (optional)**: read-only access to a client's Ramp business: bills,
  card transactions, reimbursements, receipts and approvals.
- **Square (optional)**: books a client's Square sales and payouts into their
  ledger, and manages Square customers, invoices and subscriptions.
- **Rillet (optional)**: works in a client's Rillet organisation, per entity
  and consolidated: close, reports and aging, bills, invoices, credit memos and
  vendor credits, journal entries, contracts, prepaid and other amortisation
  schedules, budgets, bank matching, the close checklist and attachments.
- **Exact Online (optional, the Netherlands)**: works in a client's Exact
  Online administration: reports and the general ledger, customers and
  suppliers, items, sales and purchase orders, quotations, sales invoices,
  journal entries, projects and hours.
- **Campfire (optional)**: works in a client's Campfire workspace, per entity or
  for the whole workspace: reports and aging, journal entries, bills, invoices,
  credit and debit memos, vendors, customers and tags. It reads contracts, fixed
  assets, bank reconciliations and the close checklist; matching a
  reconciliation and completing a close task are done in Campfire.
- **Shopify (optional)**: read-only. Books a client's Shopify sales as one
  summary journal per period, after you approve it.
- **BILL (optional)**: reads a client's BILL organisation (bills, payments,
  vendors, invoices) and drafts vendors and unpaid bills there for the client's
  own approval. It never pays, approves, sends or voids anything.
- **Brex (optional)**: read-only access to a client's Brex account: card spend,
  reimbursements, bills, transactions, statements and vendors.
- **Email & Drive (optional)**: a client's mailbox (Gmail or Outlook) and one
  folder per company (Google Drive, OneDrive or SharePoint): sweeps mail into
  open items, files documents to the folder and drafts replies. It sends a draft
  only when you say so, and deletes nothing.

The skill tells the agent how to run these workflows. Reads and writes are
separate tools. Any change inside Stripe, Square, Rillet or BILL is shown as a preview and
happens only after a person confirms it. In Campfire that preview step exists
only for emailing a credit memo; every other change there is made in one call,
and the skill tells the agent to show it to you and wait for your yes first.
Bank-feed lines are proposed for your approval unless your firm chooses to let
rules post them, and imports are dry-run first so you see every line before
anything is written.

## What is in the plugin

| Component | What it is |
|---|---|
| `skills/numbers-game-wizard/` | The NumbersGame Wizard skill: `SKILL.md`, and reference files the agent opens when a job needs them: Xero, Rillet, Exact Online, Campfire, Ramp, BILL, Brex, email and documents, Stripe, the full tool guide, and six workflows (vendor mapping, bank CSV import, budget against actual, books health check, workbook tie-out, group consolidation). |
| `mcp_config.json` | Ten remote MCP servers: `ng` at `https://mcp.numbersgame.xyz/mcp` (QuickBooks Online, Xero, bank feed, Stripe), `ng-ramp` at `https://ramp.numbersgame.xyz/mcp` (Ramp, read-only), `ng-square` at `https://square.numbersgame.xyz/mcp` (Square), `ng-shopify` at `https://shopify.numbersgame.xyz/mcp` (Shopify, read-only), `ng-bill` at `https://bill.numbersgame.xyz/mcp` (BILL), `ng-brex` at `https://brex.numbersgame.xyz/mcp` (Brex, read-only), `ng-rillet` at `https://rillet.numbersgame.xyz/mcp` (Rillet), `ng-exact` at `https://exact.numbersgame.xyz/mcp` (Exact Online), `ng-camp` at `https://campfire.numbersgame.xyz/mcp` (Campfire) and `ng-email` at `https://workspace.numbersgame.xyz/mcp` (Email & Drive). |
| `.antigravity-plugin/plugin.json`, `assets/logo.png` | The plugin manifest and logo. |

All ten servers are **remote**, reached over HTTPS (streamable HTTP). The plugin
starts no local processes and runs no package launchers, so there are no
package versions to pin. The plugin contains no scripts or other code.

## Sign-in and permissions

Each server signs you in with OAuth 2.0 the first time the agent uses it: you log
in to NumbersGame and approve access on our consent screen. You can revoke
access at any time in the NumbersGame dashboard. Which companies the agent can see,
and whether it may change them, is decided by your firm's roles in NumbersGame:
a viewer, or a company set to read-only, cannot write.

The Ramp, Square, Shopify, BILL, Brex, Rillet, Exact Online, Campfire and Email & Drive servers only
work for firms that have that integration switched on, and for companies with
that account, store, organisation, administration, workspace or mailbox connected. Otherwise their tools
say so and change nothing.

## What data it sends, and to whom

The plugin itself collects nothing. Data moves only when the agent calls a tool:

- **From Antigravity to NumbersGame**: the tool name and the arguments the agent
  fills in (for example a company id, a date range, or the lines of a journal
  entry you asked for), under the sign-in you approved on NumbersGame's consent
  screen.
- **From NumbersGame to your ledger and sources**: we call QuickBooks Online
  (Intuit), Xero, Rillet, Exact Online, Campfire, Plaid (bank feeds), Stripe, Square, Shopify, BILL, Brex, Ramp,
  Google and Microsoft **on your firm's behalf**,
  only for the companies and sources your firm connected, and only as the tool
  call requires.
- **To Slack, when your firm connected it**: tasks NumbersGame posts to a
  company's channel, and that channel's pinned summary.
- **To your client's customers and vendors, only when you approve a send**:
  QuickBooks Online or Xero emails the invoice, estimate or other document,
  Campfire emails a credit memo, and Email & Drive sends a draft you approved
  from the client's mailbox.
- **Back to Antigravity**: the records and reports the tool returns, which may
  include customer, vendor and employee names, amounts and bank transaction
  descriptions. They pass through Google and the model you use in
  Antigravity, under their own privacy terms.

What NumbersGame **keeps**:

- A usage record per tool call (firm, company, tool name, success or failure,
  duration, error code, time) for billing, support and abuse detection, plus an
  audit log of changes made to your books.
- A product-analytics event per tool call in PostHog (EU), carrying the firm
  id, company id, tool name, outcome, duration and error code. It carries **no**
  ledger records, report contents, message text or personal identifiers.
- Reports you choose to save, and generated PDFs for up to 24 hours.
- For a connected bank feed: the bank's transactions (date, amount,
  description, merchant and counterparty names) and each account's name and
  last four digits. Never full account numbers, balances or bank logins.
- For Stripe and Square: the setup your firm chose and a record of what was
  booked, so nothing is booked twice.
- For Rillet: the organisation and entities your firm linked, a record of each
  change a person confirmed, and the ids of records Rillet reports as changed
  (kept 400 days, never their contents).
- For Exact Online: the login's country site, which administrations your firm
  linked to companies, and who connected it. Never the administration's records.
- For Campfire: the workspace's id and name, the id and email address of the
  Campfire user who connected it, the entities your firm linked, a record of each
  change (who asked, the record's id and any field Campfire did not keep; for an
  emailed credit memo, what the person was shown), and the ids of records
  Campfire reports as changed (kept 400 days, never their contents).
- For Shopify: the store's domain and name, the revenue rules your firm saves,
  and a record of what was booked per period. Never the store's customers.
- For BILL: the organisation's id and name, and for each change a person
  confirmed, what they were shown and what BILL answered.
- For Brex: the account's id and name and the legal entity a company reads.
- For Email & Drive: the mailbox address, which companies it serves, the linked
  folder, and how far mail and folder were last swept. Never email or file
  content.
- OAuth tokens for your connected ledgers and sources, encrypted with
  AES-256-GCM.

We do **not** copy your QuickBooks, Xero, Rillet, Exact Online, Campfire, Stripe, Square, Shopify, BILL,
Brex or Ramp records, or your clients' email and files, into our database, sell your data, or train AI models on it. Data is hosted in the
EU (Oracle Cloud, Amsterdam).

Full details, retention periods and your rights:
**Privacy policy: <https://app.numbersgame.xyz/legal/privacy>**

## Links

- Documentation: <https://app.numbersgame.xyz/guide>
- Support: <https://app.numbersgame.xyz/support> or support@numbersgame.xyz
- Privacy policy: <https://app.numbersgame.xyz/legal/privacy>
- Terms of the NumbersGame service (End-User Licence Agreement): <https://www.numbersgame.xyz/license.html>
- Privacy questions: privacy@numbersgame.xyz

## Licence

Copyright 2026 Numbers Game B.V. The contents of this repository are licensed
under the Apache License, Version 2.0. See [LICENSE](LICENSE).

The licence covers this repository only. It does not cover the NumbersGame
service, which the plugin connects to and which has its own
[End-User Licence Agreement](https://www.numbersgame.xyz/license.html), and it
grants no right to use the NumbersGame name, logo or trademarks.

## Keeping the skill current (maintainers)

The skill's master copy lives in the NumbersGame app. This plugin is rendered
from the live skill by `scripts/render-antigravity-plugin.ts` in the NumbersGame
app repository. The version is 1, the skill's version, and a revision of this plugin.
