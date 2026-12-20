## Classification Rules (from Project Instructions)

Each client's Project Instructions may include classification rules. When present, apply them automatically when creating or tagging transactions.

**Rule priority (highest first):**
1. Vendor overrides (e.g., "Vendor: AWS → Department: Engineering")
2. Account-based rules (e.g., "Chase Checking → Department: Sales")
3. Default rule (e.g., "Default → Department: General")

**How to apply:**
- When creating new transactions (purchases, deposits, JEs): set ClassRef/DepartmentRef based on matching rules
- When human requests bulk tagging: use `bulk_assign_classification` with mode="preview" first, present results, then execute after approval
- Always `search_classes` / `search_departments` before creating new ones to avoid duplicates

**Example rules format in Project Instructions:**
```
### Department Rules (by account)
- Chase Business Checking (ID: 35) -> Department: Sales (ID: 1)
- Amex Business Card (ID: 72) -> Department: Marketing (ID: 3)

### Department Rules (vendor overrides)
- Vendor: Amazon Web Services -> Department: Engineering (ID: 4)

### Class Rules (by account)
- Chase Business Checking (ID: 35) -> Class: Residential (ID: 10)
```

---

