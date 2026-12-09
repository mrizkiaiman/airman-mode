---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker — edges as text in one file per ticket locally, or native blocking links on a real tracker.
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets** — tracer-bullet vertical slices, each declaring the tickets that **block** it.

The issue tracker is described in `docs/agents/issue-tracker.md`. If that file is missing, tell the user to run `/setup-airman`.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests) — vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first

</vertical-slice-rules>

Give each ticket its **blocking edges** — the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

Give each build ticket its **acceptance criteria (AC)**, numbered by ticket: `AC 01.1`, `AC 01.2`, `AC 02.1`. Write each one from the user's side, so it can be checked on the running app. When a criterion can only be seen in code, such as "the query uses the index", mark it `(tdd)`: an automated test proves it instead.

**Always add one last ticket: Real-world test cases.** Every work folder has exactly one. It always comes last: the highest number in the folder, and the last item in every list you show, such as the plan review and replies. When a ticket is added later, such as a fix or a split, the new ticket takes the test ticket's number, the test ticket moves to the next number (`git mv`), and the new ticket joins its `Blocked by`. On a real tracker, where numbers can't change, keep it last by its blocking edges and by listing it last. It is blocked by every other ticket, and holds a checklist of what must be proven on the real, running app, in the template below. Write each case now as **one line**: what must be true, from the user's side, such as "Viewer can't export invoices", followed by `Proves:` and the AC it proves. One case can prove several AC. **Every AC not marked `(tdd)` must be proven by at least one case.** Before showing the plan, list any AC no case proves, and add cases until that list is empty. **Keep the list compact: as few cases as possible, aiming for under 10.** Go above 10 only when the feature truly needs it, and say why in one line at the plan review. Write each case as a journey that walks through several AC in one run, the way a person would test by hand, such as "Owner exports all invoices, filters to overdue, exports again" proving three AC at once. Start a new case only when the setup differs (another account or role, different seed data) or when one failure would hide the checks after it. Cover the main flows, at least one negative step (permissions, invalid input), and one edge step (empty data, special characters, limits); these can sit inside a journey. Don't write steps yet: the `implement` skill adds them after the feature is built, when the real labels, URLs, and flows exist. Set `Tested by` from the `Real-world tests run by` line in `verify.md`, unless the user picked otherwise for this feature.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change — rename a column, retype a shared symbol — whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket — green is promised only there.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: the end-to-end behaviour this ticket makes work

Under each ticket, show its AC and the test case that proves each one. Then show who will run the test cases (`Tested by`), and end with `Uncovered AC: none`.

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct — does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?
- Are the AC what they'd accept, and does each test case prove the AC it claims?
- Should the user or the agent run the test cases?

Iterate until the user approves the breakdown.

If the calling command runs one combined review of the spec and tickets (as `/new-feature` does), skip this quiz: write the tickets and hand the breakdown back to the command, which shows it once with the spec.

### 5. Publish the tickets to the configured tracker

Publish the approved tickets. **How** depends on the tracker `/setup-airman` configured — the tickets are the same either way, only the shape of the blocking edges changes:

- **Local files** → write one file per ticket under `docs/work/<slug>/issues/<NN>-<slug>.md` (or the path `docs/agents/issue-tracker.md` names), numbered from `01` in dependency order (blockers first). Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below — one ticket per file, never a single combined file.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking / sub-issue relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues.

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain that means top to bottom.

Do NOT close or modify any parent issue.

<local-ticket-template>

# <NN> — <Ticket title>

Status: open
Blocked by: <NN>, <NN>

## Context

One or two sentences on why this ticket exists, and a link to the spec section it comes from.

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective — not a layer-by-layer implementation list.

## Decisions

The decisions from the spec or ADRs that apply to this ticket, one bullet each. Omit the section when none apply.

## Touches

The modules or areas involved, by name, such as "share dialog" or "documents API". No file paths.

## Out of scope

What this ticket deliberately leaves for another ticket, so the work doesn't spread.

## Acceptance criteria

- [ ] **AC <NN>.1** · <what the user can do or see when this ticket is done>
- [ ] **AC <NN>.2** · <...> (tdd)

## Comments

</local-ticket-template>

<real-world-tests-template>

# <NN> — Real-world test cases

Status: open
Blocked by: <every other ticket>
Tested by: <me | agent>

Run on the real, running app with realistic data. Unit and integration tests from `tdd` don't count here.

## Setup

Filled in by `implement` before testing.

## Checklist

- [ ] **TC1 · <what must be true, in one line>** · Proves: AC 01.1
- [ ] **TC2 · <negative case>** (negative) · Proves: AC 02.1
- [ ] **TC3 · <edge case>** (edge) · Proves: AC 01.2, AC 01.3

</real-world-tests-template>

After the build, `implement` fills in Setup and expands each line in place into steps and an `Expected:` line:

```markdown
- [ ] **TC2 · Viewer can't export invoices** (negative) · Proves: AC 02.1
  - Log in as viewer@acme.test
  - Go to Invoices
  - Expected: no "Export CSV" button, and `/api/invoices/export` returns 403
```

There is no results section. A ticked box means the case passed. When a case fails, the agent adds one line under it, `❌ <what happened> → <fix ticket>`, and removes that line once the case passes on a rerun. Who ran it and when comes from the git history of the file.

Omit the `Blocked by` line when nothing gates the ticket. `Status` is `open`, `in-progress`, or `done`.

<issue-template>

## Parent

A reference to the parent issue on the tracker (if the source was an existing issue, otherwise omit this section).

## Context

Why this ticket exists, and a link to the spec.

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective — not layer-by-layer implementation.

## Decisions

Decisions from the spec or ADRs that apply here. Omit when none apply.

## Touches

Modules or areas involved, by name. No file paths.

## Out of scope

What this ticket deliberately leaves for another ticket.

## Acceptance criteria

- [ ] **AC <NN>.1** · Criterion, from the user's side
- [ ] **AC <NN>.2** · Criterion only code can show (tdd)

## Blocked by

- A reference to each blocking ticket, or "None — can start immediately".

</issue-template>

On a real tracker, publish the real-world test cases as the last issue, with the same body as the local template.

In either form, avoid specific file paths or code snippets — they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.

---

Adapted from [`to-tickets`](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets) by Matt Pocock (MIT).
