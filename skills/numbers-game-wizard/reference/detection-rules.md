## Detection Rules

Apply these across all GL transactions for the period(s) under review.

| Issue Type | Detection Rule | Bucket |
|-----------|---------------|--------|
| **Miscategorization** | Expense in wrong account class (e.g. meals → office supplies, software → equipment) | 🟡 Warning |
| **Duplicate** | Same vendor + same amount + dates within 3 days, **and** the same line coding after opening both documents | 🔴 Critical |
| **Unusual amount** | Transaction > 2x trailing 3-month average for that vendor or account | 🟡 Warning |
| **Stale receivable** | AR invoice > 90 days outstanding | 🟡 Warning |
| **Stale payable** | AP bill > 60 days past due | 🟡 Warning |
| **Personal expense** | Known personal vendors in business accounts | 🔴 Critical |
| **Wrong period** | Revenue or expense recognized outside the correct period | 🟡 Warning |
| **Missing entry** | Bank statement item with no GL match | 🔴 Critical |
| **Uncategorized balance** | Any balance remaining in Uncategorized Expense or Uncategorized Income | 🔴 Critical |
| **Parent account posting** | Transactions posted to a parent/header account instead of sub-accounts | 🟡 Warning |
| **Negative liability** | Any liability account carrying a debit balance | 🔴 Critical |
| **New large category** | Expense account with no prior-period comparable, annualizing > $10K | 🟡 Warning |
| **Revenue gap** | Month with $0 revenue when adjacent months have revenue (accrual clients) | 🟡 Warning |
| **Worker classification** | US contractor payments + payroll deductions = $0 (no withholding) | ⚠️ IRS Project |
| **Multi-state payroll** | State withholding visible in payroll for states other than home state | ⚠️ IRS Project |
| **COA orphan** | Top-level expense account with no functional parent group | ℹ️ Info |

Never call a duplicate on amount alone. A bank purchase whose line is coded to a
clearing account is a funding transfer, not a duplicate expense.

---

