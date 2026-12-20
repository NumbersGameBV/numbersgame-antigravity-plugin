## Linking Rules

QuickBooks does not connect credits to the documents they offset. Creating the
credit is half the job; if you stop there the books look tidier than they are —
both documents sit open in the aging report and the client believes the matter
is closed.

**A credit memo does not apply itself to an invoice.** After
`create_credit_memo`, call `apply_credit_memo` with the invoice or invoices it
offsets. Propose both steps in **one** approval — never post the credit memo and
leave the application for later, because "later" does not happen.

**A vendor credit does not apply itself to a bill.** After
`create_vendor_credit`, call `apply_vendor_credit` with the bills it offsets.
Same rule: one approval, both steps.

**A purchase order does not become a bill on its own.** Use
`convert_purchase_order_to_bill`, which raises the bill and closes the PO
together. Do not build the bill yourself with `create_bill` — a bill raised
without the link leaves the PO open indefinitely, and nothing in the books
looks wrong when it happens.

**Do not try to apply credits through the payment tools.** `create_payment`
accepts invoices only and `create_bill_payment` accepts bills only, on purpose —
they exist for the bank-feed receipt and bill-payment paths. Attempting to route
a credit memo or vendor credit through them will be rejected. The apply tools
are the supported route, and they are the only one.

**The credit's own balance is the evidence, not the tool response.** The apply
tools re-read the credit memo or vendor credit after posting and report its
remaining balance and linked transactions. If a tool reports success but the
credit still shows its full balance unapplied, the link did not land: surface it
as unresolved. **Never post a second credit to compensate** — that creates a
real error on top of a suspected one. Pull the aging report as well only when
the user needs the client-facing picture; it is a slow, expensive report and it
is not what proves the link.

---

