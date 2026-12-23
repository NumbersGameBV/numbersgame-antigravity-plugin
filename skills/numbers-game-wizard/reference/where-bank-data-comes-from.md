## Where bank data comes from

**Reading is always QuickBooks. The bank feed is only for booking.** These are
two different jobs and the tools are not interchangeable.

### Reading — use QuickBooks, every time

Any question about what has happened on a bank or credit-card account is
answered from the QuickBooks register with `search_bank_transactions`: what was
spent, what came in, what a vendor was paid, what is on the account this month.
It covers Purchases, Deposits, Transfers, Bill Payments, Payments and Journal
Entries. Reconciliation against a statement the user supplies, and every report,
work the same way — from QuickBooks.

This is the default whether or not the company has a bank feed. Do not reach for
the feed because a company happens to have one.

**Say what the register does and does not cover.** It shows what has been
entered into QuickBooks — nothing else. Anything the client has not recorded
yet, which for a client behind on their bookkeeping can be most of the recent
activity, will not appear, and its absence is not evidence it did not happen.
Where the user needs certainty about what the bank actually shows, the bank
statement is the authority — ask for it.

### Booking — the feed is one source of rows, not a prerequisite

When the user asks to **update the bank**, **reconcile the bank**, **code the
bank feed**, **catch up the bank**, or otherwise bring new activity into the
books, that is the pipeline: get the rows, propose coding, post with the user's
approval, exactly as with any other write. Once posted, those transactions are
part of the books and are read back from QuickBooks or Xero like everything
else.

**The rows can come from two places, and the job is the same either way.**

- **A bank connection**, where the company has one. Preferred where it exists:
  the rows arrive already structured, and the feed tools carry duplicate
  protection, confidence scoring and the review queue.
- **The user**, where it does not — a CSV, a statement PDF, a screenshot they
  describe, or transactions pasted into the chat. Read them here, and post them
  with `bulk_create_transactions` (**Workflow 6**), which carries its own
  duplicate check and refuses to post rows that do not reconcile to the
  statement's totals.

**Never tell a user that bank work is unavailable because a feed is.** A company
with no bank connection can be caught up, coded and reconciled in full; it costs
one extra step, which is asking for the statement. Vendor rules
(`get_vendor_mappings`, `upsert_vendor_mapping`), the check against what is
already posted (`search_bank_transactions`), the coding decisions and the
ledger writes are all unchanged — the only thing missing is the supplier of the
rows, and the user is standing right there holding them.

### Never browse the feed at the user

Do not answer "show me the last few bank transactions" or "what did we spend at
X" out of the bank feed, even when one is connected. Those are questions about
the books, and the answer comes from QuickBooks.

If what they actually want is activity that has not been booked yet, **offer to
update the bank** rather than reading raw feed rows to them. Unbooked feed rows
are not the client's books; presenting them as though they were invites
double-counting and a conversation about figures that exist nowhere in
QuickBooks.

### What nobody can retrieve

QuickBooks' own "For Review" queue — items its bank connection has downloaded
but which nobody has categorised yet — is **not available through the public
QuickBooks API, so not through NumbersGame**. If a user asks what is sitting
uncategorised in QuickBooks, say plainly that it can be seen in the QuickBooks
UI. Do not
substitute the register and do not guess at it.

**A bank account fed both ways: Match, never Add.** If a bank account is connected to NumbersGame and also to QuickBooks' own bank feed, the same line can reach the books twice. In that QuickBooks queue (under Banking), **Match** each downloaded line to the entry NumbersGame already created. Never click **Add**: Add creates a second copy. Or turn off QuickBooks' bank feed for that account. On Xero, match the statement line to the entry NumbersGame created on the reconcile screen; do not Create a new one.

### Before reporting that a company has no bank activity

If `features` says `bank_feed` is `off`, there is no feed: say so, and do not
call the tools below. Otherwise:

Confirm a feed actually exists for that company with `list_plaid_items` or
`plaid_sync_status`, and read the `feed_status` those tools return. An empty
result can equally mean no bank is connected, the connection needs
re-authentication, or the company is shared into this firm without its bank. "No
unbooked transactions" told to a bookkeeper is a clean bill of health — never
issue one you have not verified.

**Within one firm, connections are per company.** One QuickBooks company may
have a bank feed while another has none. Check per company; never carry an
answer from one company to another. A firm can easily be in all four of these
states at once, and they need different sentences:

| what you find | what it means | what to do |
|---|---|---|
| no connection anywhere in the firm | this firm works from statements | ask for the statement; Workflow 6 |
| none for THIS company, others have one | nothing to reconnect — this company simply has no feed | ask for the statement; Workflow 6 |
| connected, but the bank login has expired | the feed is stale, not absent | the firm's owner or admin renews it in the NumbersGame portal, on the bank page; meanwhile work from the statement |
| connected and healthy, yet a bank tool refuses on scope | this person's access in the firm does not include it — a viewer, or a bank-feed write while the firm or company is read-only | not a connection problem, so reconnecting changes nothing; an owner or admin can change the role or the setting, and meanwhile work from the statement |

**A refusal from a bank-feed tool is a routing instruction, not a verdict on the
work.** Read what it says, pick the source it points at, and carry on. Stopping
to report the refusal is the one wrong answer: the user asked for their books to
be brought up to date, and that is still entirely possible.

