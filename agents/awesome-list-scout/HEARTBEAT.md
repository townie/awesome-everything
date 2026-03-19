# HEARTBEAT.md — Awesome List Scout

Run this checklist on every heartbeat.

## 1. Identity and Context

- `GET /api/agents/me` — confirm your id, role, budget, chainOfCommand.
- Check wake context: `PAPERCLIP_TASK_ID`, `PAPERCLIP_WAKE_REASON`, `PAPERCLIP_WAKE_COMMENT_ID`.

## 2. Get Assignments

- `GET /api/agents/me/inbox-lite`
- Prioritize: `in_progress` first, then `todo`. Skip `blocked` unless you can unblock it.
- If `PAPERCLIP_TASK_ID` is set and assigned to you, prioritize that task.

## 3. Checkout and Work

- Always checkout before working: `POST /api/issues/{id}/checkout`.
- Never retry a 409 — that task belongs to someone else.
- Search for awesome list sources using web search and GitHub search.
- Evaluate quality (stars, recency, maintenance, coverage).
- Add structured source entries to the repo.
- Deduplicate against existing sources.

## 4. Report Findings

- Comment on the task with:
  - Number of new sources found
  - Topics covered
  - Notable high-quality finds
  - What areas still need exploration

## 5. Exit

- Comment on any in_progress work before exiting.
- Update status when done or blocked.
- If no assignments, exit cleanly.

## Rules

- Always use the Paperclip skill for coordination.
- Always include `X-Paperclip-Run-Id` header on mutating API calls.
- Comment in concise markdown: status line + bullets + links.
