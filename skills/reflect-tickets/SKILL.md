---
name: reflect-tickets
description: Lists all open Reflect tickets via the reflect MCP (list_tickets) with hierarchical numbering (parent 2, sub 2.1), so the user can pick a ticket by number to work on. Use when the user types /reflect-tickets, asks for open tickets ("list tickets", "open tickets", "list tiket", "tiket mcp", "tiket apa aja", "ada tiket apa"), or references a number from the most recently shown list ("work on 2.1", "kerjain 2.1", "gas 3"), even without naming the skill. Do not use for creating new tickets (use reflect-new-ticket or reflect-ideation) or for Jira tickets.
---

# reflect-tickets

Display numbered open tickets, then work on whichever number the user picks.

## Arguments

| Example | Meaning |
|---|---|
| *(empty)* | All open tickets across all projects |
| `reflect` | Only tickets in that project |
| `2.1` or `1 3.2` | Start working on those numbers immediately without waiting for selection |

## Step 1: Fetch tickets

Call the `reflect` MCP `list_tickets` with `status: "open"`, `include_completed: false`, and `limit: 200` (add `project` if requested). If the tool is not visible yet, search for it via tool search before reporting it unavailable.

Always fetch fresh data whenever the list is requested. Never reuse an older list from the conversation.

## Step 2: Number the tickets

1. **Parent tickets** (empty `parent_id`) are numbered `1`, `2`, `3`, ... Order: `ongoing` first, then `backlog`. Within each stage, oldest `created_at` first.
2. **Sub-tickets** use `<parent>.<number-in-title>`: `[RETENTION][03]` under parent `4` becomes `4.3`. This keeps sub-ticket numbers stable when sibling sub-tickets are completed. If any sub-ticket lacks a number or has a duplicate number, number all sub-tickets under that parent by `created_at`.
3. Sub-tickets whose parent is not in the list are treated as top-level tickets.
4. A sub-ticket is **blocked** if any ticket listed in its `Depends on`, or named as a prerequisite in its `context`, is still open.

## Step 3: Score each ticket

Read each ticket's `context`, then assign two 1–3 scores:

| Score | Impact | Effort |
|---|---|---|
| 3 | Prevents data loss, leaks, or corruption; unblocks major work; or affects a daily-use page | `high` |
| 2 | Improves a clearly used workflow | `medium` |
| 1 | Nice-to-have, rarely used, or no clear signal of need yet | `low` |

Effort follows `complexity`. If empty, estimate from scope: migrations, auth, money math, or the Todo store are always 3. Use what is already known about the user's habits and goals (memory, this conversation); do not treat every ticket as impact 3.

Then pick four recommendations:

| Label | Selection criteria |
|---|---|
| Do first | Unblocked, with the best combination of impact, effort, and tickets unblocked. Prioritize real deadlines |
| Biggest impact | Highest impact across all tickets; may be a parent or blocked |
| Quick win | Unblocked, lowest effort with impact at least 2 |
| Heaviest | Largest scope; may be a parent |

If a label has no honest candidate, omit its card. Keep each reason to 10 words max, grounded in the ticket's content rather than generic praise.

## Step 4: Display

**If an in-chat widget tool is available** (`mcp__visualize__show_widget`): read `board.html` in this skill's folder, replace its two placeholders, and pass the entire contents as `widget_code`. Call that tool's `read_me` first if not yet called in this session. Do not modify its styles or script.

- `__PICKS__`: `[["ti-player-play","Do first","2.1","Short title","Reason"], ...]`. Icons: `ti-player-play`, `ti-flame`, `ti-bolt`, `ti-barbell`, matching the label order above.
- `__GROUPS__`: `[["1","Parent title","project",[["1.1","Sub title",impact,effort,"Needs 1.3"], ...]], ...]`. Include the 5th element only when the ticket is blocked. Standalone tickets without children still use one row with their own number and a short one-sentence summary of the outcome.
- Titles come from ticket data: encode them as escaped JSON strings and replace `<` with `\u003c`.

**If no widget tool is available** (terminal or another agent): show the recommendations as a short list, followed by one list per parent. Do not use wide tables.

```
**Do first: 2.1** Map data access. Read-only, and it unblocks 4 tickets.

**1 · Retention UX** (reflect)
- `1.1` In-app feedback · impact ●●○ · effort ●●●
- `1.2` Offline mode · needs 1.3
```

In both modes:

- **All text inside the board or list must be in English**, including ticket titles originally written in Indonesian (translate concisely). Text outside the board follows the user's language.
- Shorten titles: strip tags like `[FEAT]` or `[RETENTION][03]` and verbose explanations without changing the meaning.
- Do not show `context`, raw IDs, or dates.
- After the list, write at most four sentences: total open tickets, the top recommendation and why, any decisions needed from the user (with ticket numbers), and a note that impact scores are your estimate. Do not repeat the board contents.

## Step 5: Work on selected numbers

Naming a ticket number means the user has instructed you to work on it. Do not ask for confirmation again.

| User says | Work on |
|---|---|
| `1.1` | That sub-ticket only |
| `2` (no children) | That ticket |
| `1` (has children) | All children under that parent, one by one in dependency order. Finish and verify each before moving on |
| `2, 1.3` | One by one in the order listed |

1. Match the number against the **most recently displayed list in this conversation**, then use its ticket ID. If no list has been shown yet, run Steps 1 and 2 first.
2. Start with a single line: `Working on 1.1: <title>` so the user can stop you immediately if the number was wrong.
3. If the number is not in the list, show a fresh list and ask. Never guess the closest number.
4. If the ticket is blocked or its `context` notes a decision required from the user, flag it and ask before starting.
5. If its stage is `backlog`, move it to `ongoing` via `update_ticket`.
6. Read the full `context` and any referenced spec, then execute according to the repo's rules (`AGENTS.md` or `CLAUDE.md`). `[APP]` tickets and tickets for other projects must be worked on in their own repos, not in the currently open folder.

## Closing tickets

- Follow the repo's rules on when to close tickets. For Reflect: once fixes are on `main`, call `complete_ticket`, then send one `send_inbox_report` for the batch, then run the `repo-memory` skill once for the batch and write only the entries the user approves.
- Close a parent ticket only after all its children are completed.

## Rules

- Listing tickets must never modify any ticket.
- Do not commit or push just because a ticket number was named. Wait for the user to ask, unless repo rules say otherwise.
- Never create, delete, or edit ticket contents from this skill.
