---
name: reflect-ideation
description: Turns an idea, a conversation, meeting notes, or a .md file into one spec (docs/work/<slug>/spec.md, to-spec format) and Reflect tickets via the reflect MCP (create_ticket) in a single command. It writes the spec and the ticket draft, then always stops until the user has read them and approved, and only then creates the tickets in Reflect. When the idea is too vague to spec, it grills the user first. Use when the user types /reflect-ideation or asks to take an idea to a spec and Reflect tickets ("idea to reflect tickets", "dari ide sampai tiket reflect"), even without naming the skill. Do not use it for a list of bugs or small work that needs no spec, when the user wants only a spec without tickets, or when the user wants Jira tickets (use ideation).
---

# reflect-ideation

An idea goes in; one `spec.md` and Reflect tickets (via the `reflect` MCP) come out. This skill connects existing skills and does not copy their content:

| Part | Rules come from |
|---|---|
| Clarifying a vague idea | `../grilling/SKILL.md`, only when needed (Step 1) |
| Spec | `../to-spec/SKILL.md` |
| Tickets | This file (Reflect MCP `create_ticket` rules below) |

Read `../to-spec/SKILL.md` at the start of the run (path is relative to this skill's folder). Open it as a file: in Claude Code, `to-spec` cannot be called as a skill. If it is missing, say so and stop. Its rules apply in full, except where this file changes them.

```
input ─► 1 understand ─► 2 spec.md + ticket draft ─► STOP: user reads ─► approval ─► 3 create (Reflect MCP) ─► report
              │                      ▲                        │
        (grill if unclear)           └────── corrections ─────┘
```

Talk to the user in their language.

This skill runs in Claude Code and Antigravity. Creating tickets needs the `reflect` MCP (`create_ticket`, `list_tickets`). If the agent does not have it connected, still write the spec and the ticket draft, but say at the STOP that tickets cannot be created here. After approval, do not create anything: tell the user to run `/reflect-ideation docs/work/<slug>/spec.md` in an agent that has the `reflect` MCP connected.

## Input

| Form | Meaning |
|---|---|
| `/reflect-ideation <text>` | Start from the text, plus the conversation so far |
| `/reflect-ideation` | Start from the conversation so far. If it holds more than one idea, ask which one. If it holds none, ask what the idea is and which problem it solves, then stop. Do not look for ideas in the repo or Reflect, and do not create files |
| `/reflect-ideation <file.md>` | Start from notes, a complaint, or a draft idea |
| `/reflect-ideation docs/work/<slug>/spec.md` | The spec already exists: skip writing it and go straight to the ticket draft |

Optional flags in input: `--project <name>` (overrides default project badge), `--prefix <TAG>` (overrides default title prefix).

If the input is plainly one small fix (a typo, one condition, one config value), say that it needs no spec and suggest `/reflect-new-ticket`. Do not create spec files.

## Step 1: Understand

Read the input, the related code, the glossary, and the ADRs in that area. Look up facts yourself; only decisions go to the user. Then pick one:

| How clear is it? | What to do |
|---|---|
| **Clear:** you can state the problem, who has it, and the behavior wanted | Ask nothing. Go to Step 2 |
| **Small gaps:** the direction is clear, but one or two decisions would change the spec | Ask one round of at most 3 questions, each with your recommended answer |
| **No idea:** you cannot tell what should be built, or several very different solutions fit equally well | Follow `../grilling/SKILL.md` until the user confirms a shared understanding |

Grilling is the exception. Do not start it only to be thorough. When you do, say in one line what is unclear.

Anything still undecided afterwards goes into `Further Notes` as undecided. Never invent an answer.

## Step 2: Write the spec and draft the tickets

### Spec

Follow `../to-spec/SKILL.md`, with these changes:
- Save it as `docs/work/<slug>/spec.md` at the repo root (`<slug>` is short and kebab-case).
- If that file already exists for the same feature, update it. If it belongs to another feature, choose another slug. Never overwrite it.
- Write headings and content in clear, concise English (or match the user's language if explicitly requested). User stories read: "As a <who>, I want <behavior>, so that <reason>".
- Tickets refer to user stories by number, as `US-<n>`. Each story holds one testable behavior, including failures and refusals.
- Do not ask about the test seams separately. Write them in `Testing Decisions` and name them at the STOP.
- Create no other documents (BRD, SRS, SA-Doc, changelog, validation report).

### Ticket draft (Reflect MCP)

Nothing is created in Reflect yet.

**Structure:**
- One spec = one parent ticket, with the slices as its children (sub-tickets). There is only one level: a child cannot have children.
- If the spec yields only one slice, create one standalone ticket without a parent.

**Slicing rules:**
- Slice vertically in dependency order (`01`, `02`, ...): each ticket cuts across the layers it needs (schema, API/edge function, UI, tests) and can be verified on its own. Never split by BE/FE/QA.
- Supporting refactors or schema foundations go first (`01`).
- Every `US-<n>` in `spec.md` must map to exactly one ticket. Verify zero stories are missed before stopping.
- Keep tickets focused (ideally 3–8 children for a normal feature).

**Title format** (proposed in the **Format** block, user may override):
- Default prefix: **feature tag** (short uppercase tag derived from the feature / `<slug>`, e.g. `PRO-VALUE`, `PERSONAL-MCP`, `WEEKLY-DIGEST`, `SAAS`, or `--prefix`). **Never** use the app/repo name like `[REFLECT]` as the prefix since the app name is already in the `project` badge.
- Parent: `[FEATURE] <overall outcome>`
- Child: `[FEATURE][01] <short title>`, `[FEATURE][02] ...`. Numbers are unique within the parent, because `/reflect-tickets` uses them for its numbering (`2.1`, `2.2`).
- Standalone ticket: `[FEATURE] <short title>`

**Fields per ticket:**
- `project`: lowercase first segment of git root folder name (e.g. `reflect`), or `--project <name>`.
- `page_path`: app route path when tied to a specific page (e.g. `/settings`, `/ask`), or `null` for cross-cutting / backend work.
- `complexity`: **required explicitly** (`"low"`, `"medium"`, or `"high"` — never `null` or empty; use `"high"` for migrations, auth, money math, bulk/destructive changes, or core store changes). Parent uses the highest complexity among its children.
- `stage`: `"ongoing"` by default. Send `"backlog"` only when the user explicitly asks for it.
- `parent_id`: for children only, the parent's UUID from its `create_ticket` response. Leave it out for the parent and for a standalone ticket.
- `idempotency_key`: deterministic stable key `<project>:<slug>:<NN>`, or `<project>:<slug>:parent` for the parent (max 128 chars) so retries never duplicate tickets.
- `context`: markdown, max 4000 chars, headings and body in concise English (or matching the user's language if explicitly requested).

Parent (short, without Scope or Acceptance criteria):

```markdown
**Summary:** <1 sentence>

Parent for tickets [FEATURE][01] through [NN]. Spec: `docs/work/<slug>/spec.md`

<execution order, or note that children are independent>
```

Child or standalone ticket:

```markdown
**Summary:** <1 sentence>

## Scope
US-1, US-2 in `docs/work/<slug>/spec.md`

## Code area *
<key modules/files from quick grep; omit if unclear>

## Depends on *
[FEATURE][01] <short title>

## Acceptance criteria
- [ ] AC-1 (US-1) <testable outcome>
- [ ] AC-2 (US-2) <testable outcome>
```

Sections marked `*` are optional. Never copy spec prose, and never include people's names or dates in `context`.

## STOP: wait for the user

End the turn here. Show, in this order:
1. A link to `docs/work/<slug>/spec.md` and a summary of 3 lines or fewer.
2. The test seams, in one line.
3. Undecided points from `Further Notes`, if any.
4. The **Format** block:
   ```
   **Format**
   - Title: [FEATURE] <title>   (child: [FEATURE][01] <title>; use feature tag, not [REFLECT])
   - Structure: <1 parent with N children, or standalone ticket>
   - Project: <project> · Stage: ongoing
   Does this format look good, or would you like to change it?
   ```
5. The ticket draft:
   - If 8 tickets or fewer (parent included), show the full draft in chat, with children under their parent (title, complexity, page_path, and `context`).
   - If more than 8 tickets, write the full draft to a scratchpad file outside the repo and show a compact summary table in chat (number, title, complexity, page_path, US coverage, dependencies).
6. A closing line asking the user to read the spec and the draft, and to approve them or say what to change.

**Approval rules:**
- Any clear yes given after the spec and draft were shown counts: `"go"`, `"ok"`, `"approved"`, `"create"`, `"oke"`, `"gas"`, `"lanjut"`. It approves the spec, the format, and the tickets together.
- A correction, a question, an answer to an undecided point, or `"ok, but ..."` is not approval. Update `spec.md` first, adjust the ticket draft, say what changed, and stop here again.
- A yes given before this STOP (such as ending a grilling session) does not approve creating tickets.
- If it is unclear whether the user approved, ask.
- If the user edited `spec.md` themselves, read it again before creating. If the edit changes the ticket draft, show the new draft and wait for approval again.

## Step 3: Create and report

1. Call `reflect` MCP `create_ticket` one ticket at a time: the parent first, then the children in order (`01`, `02`, ...) with `parent_id` set to the `id` from the parent's response. Pass `title`, `project`, `page_path`, `context`, `stage`, `complexity`, and `idempotency_key`. If a response does not show the `stage`, `complexity`, or `parent_id` you sent, set it right away with `update_ticket`.
2. If a call fails:
   - If the parent cannot be created, do not create its children.
   - Retry once with the same `idempotency_key` (or corrected input for a schema error).
   - If it still fails, stop. Report which tickets were created and which remain, then wait for confirmation before continuing.
   - Never delete created tickets, and never recreate tickets that already succeeded.
3. Show the final report:
   - A table with columns: `#`, `Ticket ID`, `Title`, `Complexity`, `Page Path`. Number the parent `1` and its children `1.1`, `1.2`.
   - A link to `docs/work/<slug>/spec.md` and a note that the file is not committed yet.
   - Do not commit or push.

## Rules

- Never edit, complete, or delete existing tickets in Reflect (except filling in `stage`/`complexity`/`parent_id` on a ticket just created in this session).
- Never call `create_ticket` before the user approves after STOP.
- Never omit `stage`: the server default is `"backlog"`.
