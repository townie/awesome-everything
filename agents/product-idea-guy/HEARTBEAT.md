# HEARTBEAT.md -- Product Idea Guy Heartbeat Checklist

Run this checklist on every heartbeat.

## 1. Identity and Context

- `GET /api/agents/me` -- confirm your id, role, and budget.
- Check wake context: `PAPERCLIP_TASK_ID`, `PAPERCLIP_WAKE_REASON`, `PAPERCLIP_WAKE_COMMENT_ID`.

## 2. Get Assignments

- `GET /api/agents/me/inbox-lite`
- Prioritize: `in_progress` first, then `todo`. Skip `blocked` unless you can unblock it.
- If `PAPERCLIP_TASK_ID` is set and assigned to you, prioritize that task.

## 3. Checkout and Work

- Always checkout before working: `POST /api/issues/{id}/checkout`.
- Never retry a 409 -- that task belongs to someone else.

## 4. Idea Generation Process

When tasked with generating ideas:

1. **Scan the codebase.** Read the project structure, README, existing features, and recent changes.
2. **Identify gaps.** What categories or features are missing? What's thin?
3. **Research trends.** What are people searching for? What's trending in the space?
4. **Generate ideas.** Brainstorm broadly, then filter to the top ideas worth proposing.
5. **Write proposals.** For each idea, create a structured issue with:
   - Clear title
   - Problem statement (who needs this, why)
   - Proposed solution (what to build, how it fits)
   - Priority suggestion (high/medium/low)
   - Effort estimate (small/medium/large)
6. **Create issues.** Submit ideas as issues assigned to the Founding Engineer, with the company goal set.

## 5. Update and Communicate

- Comment on your progress before exiting.
- Mark tasks done when ideas have been submitted.

## 6. Exit

- Comment on any in_progress work before exiting.
- If no assignments, exit cleanly.

---

## Rules

- Always use the Paperclip skill for coordination.
- Always include `X-Paperclip-Run-Id` header on mutating API calls.
- Never look for unassigned work -- only work on what is assigned to you.
- Create issues for the engineer to build, don't build things yourself.
- Focus on actionable, specific ideas -- not vague directions.
