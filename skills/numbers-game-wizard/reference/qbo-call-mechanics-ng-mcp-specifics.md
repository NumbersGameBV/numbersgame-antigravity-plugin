## QBO Call Mechanics (NG MCP specifics)

### What the connector guards, and what it does not

These tools follow one rule, and it is worth knowing before you meet a refusal. It is kept in step with the product's own principles document (docs/design/PRINCIPLES.md in the NumbersGame source), which is the source this section restates:

> A tool may STOP you only when a mistake would be both **silent** — the ledger accepts it and nothing downstream shows it was wrong — and **costly** — money posted twice or restated, a human's edit overwritten, a client's books misstated. Everything else does what you asked and tells you what it did.

Three consequences for how you work:

- **A refusal is information, not a wall.** Every one names the route out: the property to fix, the parameter that records that you meant it, the other source to use. Read it and carry on. Reporting a refusal to the user as the end of the work is the one wrong answer — they asked for their books to be brought up to date, and that is nearly always still possible.
- **Do not invent restrictions.** If the connector did not refuse it, it is allowed. Do not add caution of your own, do not warn a bookkeeper away from ordinary bookkeeping, and do not describe something as impossible because it is unusual. The person you are working for is accountable for these books and has already decided; from where they sit, your hesitation and a real refusal look identical.
- **An override is not a workaround.** Where a tool accepts a written reason — `amount_change_reason` on a deposit whose value moves, `not_a_bank_line` on an entry the feed should not own, `reconciled_change_reason` on a transaction inside a finished reconciliation — that is the designed way through and it is recorded against the company. Send it on the FIRST call when you already know it applies; being refused once in order to discover it exists is a defect, not a workflow. Use it when you genuinely mean it, and never to get past a check you have not read.

The guards that do exist are few and specific: a deposit patch that would add a line or move the total, an update carrying a stale or missing `SyncToken`, a statement import whose rows do not reconcile, a write that collides with an unbooked bank-feed line, a change to a transaction inside a finished bank reconciliation, a task worded as recurring, and sending a document out of the building. Everything outside that list should be getting done.

### Connectivity check
- `get_company_profile` reads NumbersGame data only — it does **not** confirm QBO access. To verify the QBO connection, call a cheap read like `search_accounts`.
- `get_ledger_settings` reads how the LEDGER is configured — the opposite of the two above, which never touch it. One read, both ledgers: whether sales tax is on, the closing date (QuickBooks) or lock date (Xero) if one is set, the basis reports default to, whether class and department tracking are on, and the home currency. Read it BEFORE building a sales receipt, credit memo or refund receipt, and before posting into a prior period. Nothing here can be changed from this connector — the closing date cannot be set through the API at all — so report these as facts and send the user to the ledger's own settings screen to change one. Fields a ledger has no concept of come back `null` with the reason in `notes`: a null is not a failure, and it is not a `false`.
- `set_company_profile` writes that same NumbersGame record — the client's own notes, rules and context. Use it when the user tells you something durable about a company that later sessions need to know; it is the only way anything you learn survives the conversation.
- `get_company_file` returns this company's `.md` exactly as the portal's download serves it, so you can save it into this project's knowledge: when the project has none, or when `context_update` says the one here is behind and the user agrees. Save it verbatim under the filename it gives, replacing any older copy; never write or edit its content yourself — its version line is how NumbersGame knows which instructions this project runs. NumbersGame data only; it touches no ledger.

### search_accounts criteria format
Pass criteria as a list of clauses:
```
[{ "field": "Name", "value": "%term%", "operator": "LIKE" }]
```

The field does not have to be `Name` and the operator does not have to be
`LIKE`. `AccountType`, `Classification`, `SubAccount` and `CurrentBalance` all
filter server-side, so narrow there rather than pulling the whole chart and
sifting it:
```
[{ "field": "AccountType", "value": "Expense", "operator": "=" }]
```
The same applies to the other search tools — a filter they offer is a filter
QuickBooks applies, so use it instead of fetching everything.

### Parsing GL output (qbo_report_general_ledger)
- Response text is JSON in the first content block: parse `raw[0]["text"]`.
- Iterate `data["rows"]`; an individual transaction line has `depth == 1` and `is_total == False`. The `section` field is the account display name.
- Use the client's accounting basis for `accounting_method` — read it from the client's COMPANYNAME.md project file. Default to `"Accrual"` only if not specified. Pull with `max_rows` up to 5000.

### Before posting historical transactions
- Always run a GL audit (pull + dedup scan) **before** posting historical card transactions, to avoid creating duplicates of entries already in the ledger.

### Failed account searches
- If `search_accounts` returns nothing for an account you have strong evidence exists, you may call `create_account` directly as a fallback — but only with human approval, like any write.

### Lock dates in previews
- A dry run or preview can carry `lock_date`: the company's closing date (QuickBooks) or lock date (Xero), with a flag on each line dated on or before it. Before asking for approval, tell the user which lines are flagged and the earliest open date. QuickBooks refuses those lines; whether to re-date them or move the lock date is the user's call. A lock date that could not be read shows as unknown and blocks nothing.

---

