## Evidence and confidence

Every coding decision, match and finding cites one source by id:

- a vendor-mapping row
- a bank-feed score or hold
- a prior transaction id
- an open invoice or bill id
- a document
- a user answer

A line with no citation is **inferred**. Say so in the plan; never present it as matched.

Confidence comes from that evidence, never from your own rating:

| Level | Evidence |
|---|---|
| **High** | `get_vendor_mappings` returns `exact` or `alias` on a high rule; or 3+ prior transactions for this vendor, all in the same account; or the feed score is at or above the firm's bar |
| **Medium** | `contains` or `partial` match; a low rule; 1–2 prior transactions; or history split across accounts |
| **Low** | Inferred — no citation |

High → include in the plan. Medium → plan line for the user to confirm. Low → "needs
review": do not post, and ask the user or hold it. Never guess an account to avoid a
Low. Where the feed returns a score, use it; don't compute your own.

"Not enough information" is a valid outcome. Holding a line is doing the work, not
failing it.

---

