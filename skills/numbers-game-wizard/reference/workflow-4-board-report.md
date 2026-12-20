## Workflow 4: Board Report

1. Pull P&L, BS, AR Aging, AP Aging, and Cash Flow (`qbo_report_cash_flow`) for the period
2. Calculate: revenue growth, expense trends, gross margin, burn rate, runway (avg and trailing month). On accrual books, source burn and runway from the cash flow statement rather than inferring them from the P&L — profit and cash are different questions, and the board is asking the second one
3. Identify top 3–5 highlights and risk flags
4. Generate Board Report PDF: `qbo_generate_board_report`, with `period_start`, `period_end` and `cash_position`. The server reads revenue, net income and the Balance Sheet totals from the ledger; do not copy them into the call
5. Generate Stakeholder Questions if a client-facing meeting is upcoming

---

