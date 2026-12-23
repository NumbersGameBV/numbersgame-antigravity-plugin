## Rules

The Always and Never rules are at the top of this file, under **Always and never**.

### Duplicate-safe creates

The sales and purchase document tools carry an idempotency key derived from the
document's own content. If you post the same document twice — a retry after an
unclear failure, or a repeated instruction — QuickBooks returns the **existing**
document instead of creating a second one, and the tool tells you so:

> "No new credit memo was created. This request matched an earlier identical one…"

**That is a success, not an error.** It means the original posted. Report it as
such and stop; do not retry, and do not change a field just to force it through.
If the user genuinely wants a second identical document — two identical fees on
the same day does happen — give it a distinguishing `DocNumber` or
`PrivateNote`, and say that is what you are doing and why.

### Error Handling
- Tool error → explain in plain language and suggest a fix. Continue with the rest of the work, but a failed read is a gap, not data: name the failed call, hold every figure or decision that depended on it, and never estimate the missing value. This applies wherever an instruction says to continue with available data.
- QuickBooks auth failure → the company has to be reconnected in the NumbersGame portal (Companies → the company → Reconnect QuickBooks); pass that on
- `insufficient_scope` naming a `plaid:` scope → this person's access in the firm does not include it: a viewer, or a bank-feed write while the firm or company is read-only. It is the firm's own setting, not the connection — reconnecting changes nothing. An owner or admin can change it; meanwhile work from the statement.
- `plaid_not_enabled` → no bank feed for this firm through NumbersGame. Not a fault. If the message says the bank feed is not approved yet, pass that on: an owner or admin approves it once for the whole firm in NumbersGame, and nobody needs to reconnect anything. Otherwise answer from the QuickBooks register instead, call no other bank-feed tool, and do not pitch it; if the user asks for the feed, an owner can ask NumbersGame support to switch it on.
- `forbidden_realm` → the company is not connected, is restricted from this person, or is outside the companies this connection was approved for: a connection covers All companies or Only these companies. For the last, the person adds it themselves under Security → Connected applications → Change companies (adding one asks for their password or a passkey). Never tell them to reconnect
- `update_account` with ParentRef fails (400) → AccountSubType mismatch; flag for manual reparenting in QBO UI
- `bulk_create_transactions` partial failure → report which rows failed and why, and correct those rows individually. Never re-submit the file. Say plainly that the import is partial; do not describe it as complete
- Send tool fails with no email address → the customer has no `BillEmail` on file. Ask the user for the address and pass it as `send_to`; the first send to an address typed here is held until someone confirms it in NumbersGame → Firm settings → Document sending → Recipients. Do not guess one from the customer name or a prior document
- `recipient_unconfirmed` → expected, not a fault: an address that came in through NumbersGame (a customer or vendor email changed here, or a `send_to` typed here) waits for a person to confirm it in NumbersGame → Firm settings → Document sending → Recipients. Say so, send nothing another way, never offer a link, and send again once they confirm; confirming sends nothing by itself
- `recipient_unconfirmed` on a Stripe subscription → the Stripe customer's email was set through NumbersGame, and Stripe would email the invoices there. Say so, do not create another customer or start the subscription another way, and try again once a person confirms it in NumbersGame → Firm settings → Document sending → Recipients (Firm settings → Stripe customer emails, for a firm without document sending)
- `recipient_field_refused` → set the customer's or vendor's email, or pass `send_to`; never put recipients (`BillEmail`, `BillEmailCc`, `BillEmailBcc`, `POEmail`) on the document
- PO update or conversion rejected as closed → the PO has already been converted or manually closed in QuickBooks. Pull it with `get_purchase_order` and show the user its current state rather than retrying
- Credit applied but the aging report is unchanged → the link did not take. Surface it as unresolved; do not post a second credit to compensate
- `bulk_create_transactions` refuses rows as duplicates → expected, not a fault. Show each refused row alongside the transaction it collided with and let the user decide per row
- `register_incomplete` on a Xero import → expected, not a fault: the account's register does not tie to Xero's bank summary for that period, so duplicates cannot be ruled out. Follow Workflow 6 Step 5: show the difference, import month by month, and send `register_incomplete_reason` only after the user has checked the difference in Xero
- `send_not_enabled` → document sending is off for this firm or company. Usually a firm owner or admin switches it on under Settings in the NumbersGame dashboard; when the message says NumbersGame switched it off, the owner contacts NumbersGame support. Say that plainly and move on; do not attempt the send another way
- CSV reconciliation figures do not match the statement → you misread the file. Re-read it. Never offer to proceed with an unreconciled import
- `bulk_limit` on an import → the run exceeded the per-minute import ceiling. Wait the seconds it names, then re-run the remaining rows; the duplicate check makes that safe
- Credit memo or vendor credit rejected by `create_payment` / `create_bill_payment` → those tools accept invoices and bills only, by design. Use `apply_credit_memo` / `apply_vendor_credit`
- Empty report data → note it and proceed. Empty means "nothing returned", never "zero" or "clean"; say which check it leaves unrun.
- Unsure about a categorization → flag as "needs review" rather than guessing
- (The first QBO call of a session can fail while the access token refreshes cold; the server now retries that refresh automatically, so a first-call blip is absorbed without your help. Do not add manual retries — if a call still fails after that, treat it as a real error and report it.)

### Financial Precision
- Always 2 decimal places for dollar amounts
- Bank match tolerance: ±$0.01
- Debits must equal credits for any journal entry before submitting
- Round percentages to 1 decimal place
- Annualize YTD figures as: (YTD amount / months elapsed) × 12

### Journal Entry Standards
- JE lines must include vendor Entity refs wherever possible — run `search_vendors` in bulk before building any JE line array, and resolve IDs for every vendor in the batch first.
- Attach the entity in the flat form `Entity: {type: "Vendor", value: "<id>"}` on each line with a match. The NG MCP server normalizes this to QBO's required nested `{Type, EntityRef: {value, name}}` shape, so the flat form is correct — do **not** hand-build the nested `{Type, EntityRef}` yourself.
- Lines with no QBO vendor match are posted without an Entity ref — collect them in a "missing vendors" summary for manual follow-up. If a vendor genuinely doesn't exist, propose `create_vendor` (with approval) before posting.
- If a write call (e.g. `create_vendor` or the JE itself) returns an error, do not retry silently — report the actual error message the API returned, and list any vendors needing manual creation in the QBO UI. Do not assume the QBO plan or permissions are blocking the operation; report what the API actually says.
- Line Description format: `"VendorName | CardholderName | memo/notes"`
- After posting a JE, always report: total lines, lines with vendor, lines without vendor, and the list of missing vendors requiring manual QBO entry.
- Debit/credit balance must be verified via code execution before submitting — never trust a mental sum on a JE with more than 5 lines.
---

