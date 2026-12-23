## Workflow 3: Weekly Review

Lighter version, no full report required unless issues found. Skip bank-feed and
client-portal steps when `features` says they are `off`; do not call a tool to find out.

1. Pull GL for the past 7 days
2. Call `get_vendor_mappings`, passing the bank descriptions of the transactions you are reviewing as `descriptors`, and auto-categorize what it matches: an `alias` or `exact` match on a **high**-confidence rule can be booked directly; `contains` and `partial` are proposals to put to the user; **low**-confidence mappings are "needs review" rather than auto-applied. Record what the user confirms: strings that belong to a vendor that already has a rule go to `add_descriptor_aliases`, all in one call; a new vendor gets a rule with `upsert_vendor_mapping`, descriptor included.
3. Apply Detection Rules (focus: duplicates, miscategorizations, unusual amounts, uncategorized)
4. If clean: "No issues found for [date range]."
5. If issues found: present summary table, propose corrections, generate Issues Report PDF

---

