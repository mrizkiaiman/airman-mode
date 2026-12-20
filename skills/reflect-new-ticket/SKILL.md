---
name: reflect-new-ticket
description: Turns a raw list of bugs, features, or technical tasks (chat text, screenshots, or a .md file), or a to-spec spec.md, into concise Reflect tickets via the reflect MCP (create_ticket). Drafts the tickets first and only creates them after the user approves ("go", "gas", "create", "kerjakan"). Use when the user types /reflect-new-ticket or asks to create Reflect tickets ("ticket this to reflect", "tiketin ke reflect", "bikinin tiket reflect"), even without naming the skill. If the user starts from a vague idea that needs a spec first, use reflect-ideation. Do not use for Jira tickets (use flash-ticket) or for editing, completing, or deleting existing tickets.
---

# reflect-new-ticket

Raw list in; concise Reflect tickets (via `reflect` MCP `create_ticket`) out.

## Reflect MCP Constants & Field Rules

| `create_ticket` field | Rule |
|---|---|
| `project` | Default: lowercase first segment of the git root folder name (e.g. `reflect`). Override with `--project <name>`. |
| `title` | Max 240 chars. Default prefix is the **feature / area tag** in uppercase (e.g. `[BUDGETING]`, `[TODOS]`, `[PERSONAL-MCP]`, or `--prefix <TAG>`). **Never** use the app/repo name like `[REFLECT]` since the app name is already shown in the `project` badge. Always confirm in the **Format** block (Step 4). |
| `page_path` | Related app route (e.g. `/budgeting`, `/ask`, `/settings`), or `null` for backend/cross-cutting work. |
| `complexity` | **Required explicitly** on every ticket (`"low"`, `"medium"`, or `"high"` — never pass `null` or rely on defaults). Guide: `"low"` = styling/copy/small 1-file fix; `"medium"` = feature/hook/query/behavior change across a few files; `"high"` = DB migration, auth, money math, bulk/destructive changes, or core store changes. |
| `stage` | Default: **`"ongoing"`** (goes straight to Ongoing). Only pass `"backlog"` when the user explicitly asks for backlog. (If an older server schema still uses `due_date`, keep today's date as default so it lands in Ongoing, not `null`.) |
| `context` | Markdown, max 4000 chars. |
| `parent_id` | Children only: parent UUID from the parent's `create_ticket` response. Omit for parents and standalone tickets. One level only: a child cannot have children. |
| `idempotency_key` | Deterministic stable key, max 128 chars (e.g. `<project>:<batch-slug>:<NN>`, parent uses `<project>:<batch-slug>:parent`) so retries never create duplicate tickets. |

If the `reflect` MCP tools (`create_ticket`, `list_tickets`) are not visible yet, check again via tool search (connectors sometimes attach late) before reporting them unavailable. If truly unavailable, still write the draft but state in Step 4 that creation cannot run in this session.

## Spec mode

Applies when the input is a `spec.md` from `to-spec` (contains `## User Stories`), whether from a file path, from `/reflect-ideation`, or written earlier in this conversation. All other steps apply, with these adjustments:

- **Structure:** one spec = one parent, with sequential vertical slices (`01`, `02`, ...) as children. Include the spec path in the parent's `context`. If the spec yields only one slice, create a single standalone ticket without a parent.
- **Slices:** each ticket cuts vertically across all needed layers (schema, API/edge function, UI, tests) and can be verified independently. Never split by BE/FE/QA. Supporting refactors or schema foundations go first (`01`).
- **Coverage:** every `US-<n>` maps to exactly one ticket. Verify none are missed before showing the draft.
- **Scope:** reference the spec path and story numbers, e.g. `US-1, US-2 in docs/work/<slug>/spec.md`. Do not copy spec prose.
- **Acceptance criteria:** derive from user stories and `Testing Decisions`, tagged with their origin: `- [ ] AC-1 (US-3) <testable outcome>`.
- **Depends on:** list prerequisite ticket titles when this ticket depends on another's output.
- **Open questions:** surface undecided items from `Further Notes` in the draft. Write resolved answers into `spec.md` first, then into the tickets.

## Step 1: Break down input

1. Split the input into discrete items. One problem or requirement = one item.
2. Classify each item to pick the `context` template: **Bug**, **Feature**, or **Task** (technical/ops work).
3. Use screenshots to understand the item (repro, error, UI). Since Reflect MCP `create_ticket` does not accept image uploads, summarize key details from screenshots into `context` and note in the final report that screenshots were used as reference only.
4. If required details are ambiguous (Actual/Expected unclear, AC cannot be inferred), include at most 2 questions per ticket in the draft. Never fabricate repro steps or ACs.

## Step 2: Decide structure

- **1 ticket:** standalone ticket without a parent (`[FEATURE] <short title>`).
- **2 or more tickets:** use parent + children (sub-tickets), whether sequential or independent. Each item = 1 child.
- Group children by feature, one parent per feature. Combine isolated single items from different areas under one themed parent (e.g. `[UX] Polish Todos, Reminders, and Wishlist`) so no parent has only one child.
- Child numbering starts at `01` per parent with no duplicates, because `/reflect-tickets` uses it for hierarchical numbering (`2.1`, `2.2`).
- If children depend on each other, record it under `## Depends on`.
- Aim for one ticket = one cleanly verifiable, committable unit of work.

## Step 3: Write the tickets

**Title pattern** (with `FEATURE` = proposed feature/area tag, never the app name like `[REFLECT]`; override if the user picks a different format in Step 4):
- Standalone: `[FEATURE] <short title>`
- Parent: `[FEATURE] <overall outcome>`
- Child: `[FEATURE][01] <short title>`, `[FEATURE][02] ...` using the same prefix as its parent

**`context` rules (max 4000 chars):**
- First line is always `**Summary:** <1 sentence>`.
- Write headings and body in clear, concise English (or match the user's language if explicitly requested).
- Write acceptance criteria as a checklist: `- [ ] AC-1 <one testable sentence>`.
- Sections marked `*` are optional. Include them only when supported by the input; do not ask the user to fill them.
- Never include people's names or dates in `context`.

**Parent** (concise, no Scope or Acceptance criteria; `complexity` = highest among its children; `page_path` = `null` if children span multiple pages):
```markdown
**Summary:** ...

Parent for tickets [FEATURE][01] through [NN]. <execution order, or note that children are independent>
```

**Bug:**
```markdown
**Summary:** ...

## Actual behavior
## Expected behavior
## Steps to reproduce *
## Suspected cause *
## Code area *
## Acceptance criteria
- [ ] AC-1 ...
```

**Feature / Task:**
```markdown
**Summary:** ...

## Why *
## Scope
## Code area *
## Depends on *
## Out of scope *
## Acceptance criteria
- [ ] AC-1 ...
```

For `Code area`: if the item clearly touches code in the current repo, do a quick grep and list the key files/modules. If unclear, omit the section.

## Step 4: Draft and approval

- Start the draft with a **Format** block before any tickets:
  ```
  **Format**
  - Title: [FEATURE] <title>   (child: [FEATURE][01] <title>; use feature tag, not [REFLECT])
  - Structure: <standalone ticket, or N parent with M children>
  - Project: reflect · Stage: ongoing
  Does this format look good, or would you like to change it?
  ```
  If the user changes the format, apply it across all titles in the draft and show the revised draft.
- If there are 8 tickets or fewer (including parents), display the full draft in chat with children nested under their parent (title, `complexity`, `page_path`, `context`, and open questions). If more than 8, write the full draft to a scratchpad file outside the repo and show a summary table in chat.
- End the draft with a clear approval prompt (e.g. "If the format and draft look good, say **go** or **gas** to create them in Reflect.").
- `"go"`, `"gas"`, `"create"`, or `"kerjakan"` approves both the format and the full draft. If the user only tweaks the format or edits content without approving, show the revised draft and wait again.

## Step 5: Create

1. Call `reflect` MCP `create_ticket` one ticket at a time. Create the parent first, capture its returned `id`, then create children in order with `parent_id` set. Pass `title`, `project`, `page_path`, `context`, **`stage: "ongoing"`** (unless the user asked for `"backlog"`), **`complexity` (required `"low" | "medium" | "high"`, never empty)**, and `idempotency_key`. If the response does not reflect the requested `complexity`, `stage`, or `parent_id`, immediately call `update_ticket` to set them.
2. On failure:
   - If the parent fails to create, do not create its children.
   - Retry once with the same `idempotency_key` (or corrected input for a schema error).
   - If it still fails, stop. Report created tickets with their IDs and the remaining ones, then wait for confirmation before continuing.
   - Never delete already-created tickets, and never recreate tickets that already succeeded.

## Step 6: Report

Show a table with columns: `#`, `Ticket ID`, `Title`, `Complexity`, `Page Path`. Number parents `1` and children `1.1`, `1.2`. Add a note if screenshots were used as reference only (not uploaded to Reflect).

## Rules

- Never edit, complete, or delete existing tickets in Reflect (except an immediate `update_ticket` fallback to apply `complexity`/`stage`/`parent_id` on a ticket just created in this session if `create_ticket` ignored them).
- Never put tickets in `backlog` by default — always use `stage: "ongoing"` unless the user explicitly asks for backlog.
- Never create tickets before receiving explicit approval (`"go"`, `"gas"`, `"create"`, `"kerjakan"`).
