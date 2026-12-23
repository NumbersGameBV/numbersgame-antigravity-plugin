## Workflow 1: Month-End Close

### Step 1 — Pull Data Silently

Pull for the period under review. Never display raw JSON.

```
Required pulls (always):
  - GL Detail for the period (accounting_method per client's COMPANYNAME.md basis)
  - P&L for the period (summarize_column_by: Month)
  - Balance Sheet as of period end
  - AR Aging as of period end
  - AP Aging as of period end
  - get_ledger_settings (closing date, basis, sales tax, class/department tracking)
  - list_held_bank_transactions, if `bank_feed` is not off and the company has a bank feed
```

A closing date on or after the period start → stop and tell the user. A basis that
differs from COMPANYNAME.md → note it, and use COMPANYNAME.md.

Trial Balance is **not** pulled by default — QBO always balances. Pull it only if the user specifically requests it.

Chat: one status line — period, basis, accounts pulled, held lines carried. Then continue.

### Step 2 — Bank Reconciliation (if statement provided)

The statement the user supplies is the authority here. If the company has a
bank feed you may corroborate with `search_plaid_transactions`; if it does not,
work from the statement against the QuickBooks register and say which you used.

1. Match GL transactions to statement lines on date, amount (tolerance: ±$0.01)
   **and payee**: the GL entry's vendor or payee against the statement line's
   description. Two payments of the same amount a few days apart are common, and
   a match on amount and date alone still ties the reconciliation, so nothing
   else will catch a wrong one. When the payee disagrees, it is not a match: list
   both items as unmatched and ask the user. When the statement line names no
   payee (a bare transfer, a Deel or payroll batch), say the match rests on
   amount and date alone.
2. Flag unmatched items on both sides
3. For items on statement but missing from GL, propose the correct entity:
   - **Income/deposits** → `create_deposit`
   - **Expenses/debits** → `create_purchase`
   - **Account-to-account moves** → `create_transfer`
   - **Complex/multi-account** → `create_journal_entry`
4. Generate Reconciliation Report PDF: `qbo_generate_reconciliation_report`, with
   `bank_account_id` (from `search_accounts`), `statement_ending_date` and the
   statement ending balance. The server reads the GL balance itself; there is no
   need to pass `gl_ending_balance` or `difference`.

### Step 3 — Scan for Issues

Apply all Detection Rules above. Then run:

**COA Health Check:**
- Pull all accounts via `search_accounts`
- Flag orphaned top-level expense accounts (no parent, no functional group)
- Flag liability accounts with debit balances
- Flag parent accounts with direct transaction postings
- Flag dormant accounts with stale non-zero balances (e.g. Stripe -$2.72)
- Flag duplicate or overlapping accounts (same purpose, different names)
- Note: QBO does not allow `update_account` to set `ParentRef` via API when `AccountSubType` differs — flag manual reparenting required in QBO UI

**Revenue Recognition Check (accrual-basis clients):**
- Identify months with $0 revenue when contract is active
- Compare deposit amounts to monthly contract value: if one deposit covers multiple months (amount ≥ 2x typical), flag as possible prior-period catch-up
- Add to Stakeholder Questions: confirm billing schedule and monthly contract value
- Automatic revenue recognition on (QuickBooks Advanced): run `qbo_report_deferred_revenue_schedule` and report its tie-out; a difference it does not explain is a finding

**Payroll Liability Check:**
- Pull GL for all payroll clearing accounts (Health Benefits Payable, Payroll Tax Payable, etc.)
- Expected balance = sum of credits (payroll JE accruals) − sum of debits (payments to providers)
- Flag negative balances as timing gap or missing payroll JE
- If payroll journal CSV provided: compare company contribution totals to QBO payroll expense sub-accounts (should match exactly); diagnose discrepancies as sync lag vs. missing entry

### Step 4 — Surface Findings

Present as tables, not prose:

```
| # | Issue | Amount | Bucket |
|---|-------|--------|--------|
| 1 | [description] | $X,XXX | 🔴 |
...

Summary: X critical · X warnings · X IRS Project items
```

In the same turn, propose a correction for each Critical and Warning item (Step 5
format), each citing its evidence. Items with Low confidence go to "Needs your decision",
not the plan.

### Step 5 — Propose Corrections

For each approved issue:
1. State: entity type, vendor/payee, account, amount, memo
2. Present as a batch with total financial impact (net DR/CR)
3. Ask: "Attach supporting memos to each correction?" (user opts in)

**Wait for explicit batch approval before executing.**

### Step 6 — Execute Approved Corrections

For each approved correction:
1. Create the transaction (`create_purchase`, `create_deposit`, `create_transfer`, or `create_journal_entry`)
2. **If user opted in for attachments:** `generate_attachment(format='pdf', ...)` → `upload_attachable(handle=..., entity_type=..., entity_id=...)`
3. Chat: `Created N | Updated N | Failed N | Memos attached N`. Every record with its id goes in the file.
4. Verify against a fresh balance sheet and register pull, not your write responses.
   Beyond ~20 writes, count from the returned ids.

### Step 7 — Generate Final Reports

After all corrections are applied, re-pull the balance sheet and each affected register,
and diff them in code against the figures you are about to report. Any difference →
fix or name it before generating.

1. **Month-End Close Report PDF** — use `qbo_generate_close_report` with `period_end`; the server reads the Trial Balance and Balance Sheet totals from the ledger, so do not copy them into the call. It returns a signed download link (24 hours) and an `att_` handle for `upload_attachable` (1 hour)
   - BS tie-out check
   - Close checklist with pass/fail/warning for each item
   - List of adjusting entries made
   - Open items remaining

2. **Close Package Excel (XLSX)** — use `generate_attachment(format='xlsx')`. Never generate the file locally. The signed download URL returned by `generate_attachment` is both the `upload_attachable` source and the user-facing download link.
   - **Filename:** `{Firm Name} - Close Package - {Client Name} - {YYYY-MM}.xlsx`, where `{YYYY-MM}` is the close month. Firm name is pulled from the MCP company profile; fall back to the firm named in COMPANYNAME.md if unavailable.
   - **Scope:** current calendar year through the **close month** (the most recent completed month being closed — e.g. closing May in June → through May). Columns by month, January → close month, plus a YTD Total column. **Never include the current partial calendar month.**
   - **Accounting basis:** accrual (per COMPANYNAME.md `accounting_method`); state the basis on each statement.
   - **Account display:** show full account-level detail (no roll-up into parent summaries), but omit any row that is zero across every period.
   - **Tabs — fixed order, always all 8:**
     1. Profit & Loss (by month)
     2. Balance Sheet (by month)
     3. Statement of Cash Flows (by month)
     4. Uncategorized Transactions (entire calendar year)
     5. AP Aging
     6. AR Aging
     7. Deferred Revenue Waterfall (entire schedule) — from `qbo_report_deferred_revenue_schedule` when the company uses automatic revenue recognition
     8. Prepaid Expense Amortization (entire schedule)


3. **Issues Report PDF** — all findings with severity, proposed actions, resolved items

4. **Board Report PDF** (if requested) — financial snapshot with assistant-written insights, burn/runway, risk flags, recommendations

5. **Stakeholder Questions** (if requested) — see Stakeholder Questions Workflow

### Step 8 — Record the close

When the work is done and the deliverables are out, call `record_close` once:
the period end, the checklist you worked, the issues found and fixed. It reads
the trial balance, the basis and the closing date from the ledger itself, so
pass no figures. Ask the accountant whether the client is closed for the
period and pass the answer as `confirmed_closed`. A refusal names what to do
first; follow it. It changes nothing in the ledger.

---

