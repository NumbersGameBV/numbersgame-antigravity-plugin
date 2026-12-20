## Company groups

A firm can put several connected companies in a **company group**: an id of
the form `pc_` followed by 12 hex characters, with no ledger connection of its
own. It exists so that work spanning the companies (a consolidated P&L, a
group summary) happens in one Claude project, with the group's own `.md` file
holding the group rules. Within a group, the **parent company** is one member,
the holding entity; the other members are its **subsidiaries**. The group is
never the parent company: pass its `pc_` id only where a tool says it takes
one.

- **Eight tools take a `pc_` id:** `get_company_profile`,
  `set_company_profile`, the four report-run tools, `set_group_structure` and
  `report_group_consolidated`. Every other tool refuses a group id and names
  the member companies to use instead.
- **Read the group from `get_company_profile` with the `pc_` id**, every
  session. Membership changes; do not work from a remembered list. It returns
  each company with its ledger and, once a parent is marked, its `role`
  (`parent` or `subsidiary`); `parent_company` (null until someone marks it);
  and `intercompany_accounts` per subsidiary: due to/from the parent in the
  subsidiary's books, due from/to the subsidiary and the investment in the
  parent's books. It also says when a group mixes QuickBooks and Xero
  companies, and what that limits. On one member company, the same tool
  returns `company_group` (the group's id, name and that company's role).
- **Set the structure with `set_group_structure`, only after the user
  confirms it.** Read the group first, find each account with
  `search_accounts` on that company's own realm_id, show the user which
  company is the parent and which accounts pair up, and record them once they
  say yes. Changing the parent deletes the existing pairs: send the new pairs
  in the same call.
- **Tie out the intercompany balances** per pair: read the subsidiary's
  account on the subsidiary's realm_id and the parent's accounts on the
  parent's realm_id, as of the same date (trial balance or balance sheet). The
  two due balances should be equal and opposite. A difference is a lead to
  explain with both figures, never something to post away. Companies in
  different currencies are reported side by side, each in its own currency,
  never converted to make them meet.
- **Consolidate with `report_group_consolidated`, never by adding up.** Pass
  the group's `pc_` id. It reads every member on its own ledger (one set of
  ledger reads per member), translates each into one reporting currency
  (balance sheet at the closing rate, P&L at the average rate, the translation
  difference as its own line) and returns each member next to the combined
  total. Workflow 10 says what to relay. Intercompany balances are flagged,
  never eliminated: apply eliminations only as the group's rules describe
  them; never invent one.

