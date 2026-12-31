---
name: browser-control
description: Token-saving web search, page reading, and live browser verification workflow.
---

# Web Browser Automation
- Prefer `web_search` (~400 tokens) before fetching full pages with `web_fetch` or `browser_read`.
- Keep `browser_read` compact and inspect only relevant DOM sections.
- Always ask for explicit confirmation before purchase, payment, or account-deletion clicks.
- Never expose saved credentials or secret tokens in chat replies.
