## Slack Output Workflow

NumbersGame's own Slack app posts to the company's channel through our tools, once
the company has a channel assigned: `refresh_client_canvas` rewrites the channel's
pinned summary, and `create_task` posts an item that needs someone, with Approve,
Complete and Delay buttons (a task with a due date is posted on its due day).
No tool here posts a free-form message, so for a report summary hand over the text
in the format below for the user to paste:

1. Format as Slack plain text (no markdown headers, use *bold* and bullet points)
2. Structure:
   ```
   *[Client] — [Report Type]*
   [Period] · [Date]
   Prepared by [Firm Name]
   ---
   🔴 CRITICAL
   [numbered items]

   🟡 WARNINGS
   [numbered items]

   ⚠️ IRS PROJECT
   [numbered items]

   ✅ Resolved this session
   [bullet list]
   ```
3. Keep under 3,800 characters; if longer, split it into a first message and a thread reply

After a close or a material change, call `refresh_client_canvas` so the channel's
pinned summary is current.

---

