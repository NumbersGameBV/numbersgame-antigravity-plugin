## Attachment Workflow: Handle-Only (No Base64)

**CRITICAL: Never call `qbo_generate_supporting_memo` directly.** All attachments — including single-page supporting memos — go through `generate_attachment` to get a server-side handle, then `upload_attachable` to attach it.

### How to Attach Any File

```
1. generate_attachment(format='pdf', filename=..., pdf={...})
   → Returns: handle (att_<32 hex>), filename, size, content_type, expires_at
2. upload_attachable(handle=..., entity_type=..., entity_id=...)
   → Streams file from server disk to QBO
3. Server auto-deletes the file after successful upload (or after 1-hour expiry)
```

### Supporting Memo Format (via generate_attachment)

```
generate_attachment(
  realm_id=...,
  format='pdf',
  filename='Memo-[Client]-[Description]-[Date].pdf',
  pdf={
    title: 'Supporting Memo — [Memo Title]',
    subtitle: '[Client Name] | Prepared by [Firm] via NumbersGame',
    sections: [
      { heading: 'Transaction Details',
        paragraphs: ['Date: YYYY-MM-DD', 'Type: [Purchase/Deposit/JE/etc]', 'Account: [name]', 'Amount: $X,XXX.XX'] },
      { heading: 'Explanation',
        paragraphs: ['[Detailed explanation of why this entry was made]'] },
      { heading: 'Source Reference',
        paragraphs: ['[Bank statement reference, invoice #, payroll period, etc]'] }
    ],
    footer: '[Firm] — Supporting Documentation'
  }
)
```

### Decision Rule

| Document Type | Method |
|--------------|--------|
| Supporting memo | `generate_attachment` (handle) → `upload_attachable` |
| Close report | `qbo_generate_close_report` (`period_end`) → signed download link (24 hours) + handle (1 hour) → `upload_attachable` |
| Close Package Excel | `generate_attachment(format='xlsx')` (handle) → `upload_attachable` or download link |
| Board report | `qbo_generate_board_report` (`period_start`, `period_end`, `cash_position`) → signed download link (24 hours) + handle (1 hour) → `upload_attachable` |
| Reconciliation report | `qbo_generate_reconciliation_report` (`bank_account_id`, `statement_ending_date`, `statement_ending_balance`) → signed download link (24 hours) + handle (1 hour) → `upload_attachable` |
| Issues report | `generate_attachment` (handle) → `upload_attachable` |
| XLSX data exports | `generate_attachment` (handle) → `upload_attachable` |

### Handle Safety

- Handles are cryptographically random (`att_` + 32 hex chars)
- Handles expire after **1 hour** — generate just before you need to attach
- Max file size: **25 MB**
- Server runs a 15-minute sweep to clean up expired handles

---

