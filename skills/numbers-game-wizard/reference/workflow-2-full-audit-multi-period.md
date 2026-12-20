## Workflow 2: Full Audit (Multi-Period)

Use for: "full audit", "review the books", "catch me up", multi-year review.

**This is Workflow 1 applied to several periods.** The pulls, the Detection
Rules, the findings table, the approval discipline and the correction procedure
are the same — follow Workflow 1 for each period in scope rather than a second
copy of it here. What follows is only what an audit adds.

### Step 1 — Confirm Scope
- Which periods? **Ask:** last calendar year, current calendar year, trailing 12 months, or custom range? (Never assume.)
- Billing model: cash vs. accrual? (Confirm against COMPANYNAME.md)
- Payroll provider? (Rippling, Gusto, ADP, etc.)
- Any known open issues from prior session?

### Step 2 — Cross-period checks

Run the Detection Rules across all periods at once, then these, which only exist
across periods:
- YoY expense comparison: flag categories with >50% YoY growth
- New expense accounts in current year with no prior-year comparable
- Accounts active in prior year that dropped to $0 in current year (possibly ended or mismapped)
- Annualize current YTD figures for run-rate comparison

### Step 3 — COA Health Check, in full

Workflow 1 runs this on exception; an audit runs it completely, and adds:
1. Accounts that should be merged (duplicate purpose)
2. Accounts that should be inactivated ($0 balance, no recent activity, purpose superseded)
3. New parent accounts where functional grouping is absent (People, Technology, G&A, S&M, T&E, Taxes)

### Step 4 — Payroll Cross-Reference (if payroll journals provided)

1. Parse contribution totals by employee, period, and type from payroll CSV(s)
2. Stop parsing at the "Total Employee Earnings" marker — rows below double-count
3. Separate PEO employees from 1099 contractors (contractors have no deductions/taxes)
4. Compare company benefit contributions to QBO Health Benefits expense accounts by department
5. Compare employer taxes to QBO Employer Tax accounts
6. Flag any US contractors for IRS Project (1099-NEC compliance)
7. Flag any mid-year worker transitions (1099 → W-2 or W-2 → contractor) for IRS Project

### Step 5 — Surface Findings

As Workflow 1, plus:
- Summary counts by bucket across every period
- Financials table: key metrics vs. prior period
- Burn rate + runway (both avg-burn and latest-month scenarios)
- Open items list with owner and amount

### Step 6 — Generate Deliverables

Standard package for full audit:
1. Issues Report PDF
2. Close Report PDF (with Close Package Excel — same tabs as Workflow 1, Step 7)
3. Board Report PDF
4. Stakeholder Questions list
5. Slack post (if requested)

---

