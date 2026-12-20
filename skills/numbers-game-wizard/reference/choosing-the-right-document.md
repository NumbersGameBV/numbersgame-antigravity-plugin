## Choosing the right document

Four decisions the user will not make for you, and will not catch if you get
them wrong.

**Revenue that was paid on the spot → `create_sales_receipt`.** Not an invoice
followed by a payment. Both leave the same net P&L, but invoice-plus-payment
puts a receivable on the books that opens and closes the same day, which
pollutes A/R aging and the customer's transaction history. Use invoice +
`create_payment` only when the customer genuinely owed money for a period.

**Customer owes less than you billed → `create_credit_memo`.** Not a reversing
journal entry. A JE hits the same accounts but is invisible to A/R aging and
cannot be applied to the invoice, so the invoice stays open forever and someone
cleans it up by hand later.

**Customer gets money back → `create_refund_receipt`.** Not a credit memo. A
credit memo reduces what they owe; a refund receipt records cash leaving. If the
customer has an open balance and no cash moved, it is a credit memo. If money
left the bank, it is a refund receipt. Ask which happened rather than inferring
it from the amount.

**Vendor owes you money back → `create_vendor_credit`.** Not a negative-line
bill and not a JE. Same reasoning as the credit memo: only a real vendor credit
shows up in A/P aging and can be applied.

