---
name: repo-memory
description: Keep this repo's lessons and taste files current. Proposes dated entries for docs/agents/lessons.md (traps, corrections, approaches that failed) and docs/agents/taste.md (what the user likes and rejects in UI and copy), and writes only the ones the user approves. Use at the end of an Airman Mode command, or when the user says "remember this", "note this", "add to lessons", or explains why they rejected something.
---

# Repo memory

Two files hold what this repo has taught its agents. Agents read them before they work, so the same mistake doesn't happen twice and the user doesn't repeat themselves.

| File | Holds | Grows when |
| --- | --- | --- |
| `docs/agents/lessons.md` | Traps in this codebase, corrections the user made, approaches tried that failed | A session hit something the next session should know |
| `docs/agents/taste.md` | What the user likes and rejects in UI and copy, with the reason | The user picks one option over others, or rejects a result |

## What belongs where

Check each candidate against this list before you propose it. Send it elsewhere when another home fits:

- A domain term or its definition goes in the glossary, through the `domain-modeling` skill.
- A hard-to-reverse architecture decision goes in an ADR, through the `domain-modeling` skill.
- A test, typecheck, lint, or run command goes in `docs/agents/verify.md`.
- A rule a linter, type, or test can enforce becomes that check. Suggest it instead of writing a lesson.
- Anything true only for the current task stays in the work folder.

What's left is a lesson or a taste entry. Skip anything the code or git history already makes obvious, and anything generic that any competent developer knows.

## Entry format

Every entry is one line, dated, with a reason. The reason lets a later agent judge a case the rule didn't foresee.

`lessons.md`:

```markdown
# Lessons

- 2026-12-07 · payments: Amounts are integer cents end to end, because the ledger rejects floats and the error is silent.
- 2026-12-07 · tests: Don't mock the session store, because the bug in #41 only showed with the real one.
```

`taste.md`:

```markdown
# Taste

## Always
- 2026-12-07 · Empty states say what to do next, with one button, because a blank table reads as broken.

## Never
- 2026-12-07 · Gradient hero backgrounds, because they look like a template.

## Liked
- 2026-12-07 · Variant B on /settings: dense two-column form, because everything fits without scrolling.

## Rejected
- 2026-12-07 · Variant A on /settings: card per field, because it tripled the page height.
```

The area before the colon in `lessons.md` is a module, a feature, or a concern such as `tests` or `deploy`. Keep `taste.md` sorted into its four sections. Add a `## The bar` line to `taste.md` when the user states one, such as "I'd ship this to a customer without editing it".

## Propose

1. Look back over the session for:
   - corrections the user made, and what they asked for twice
   - something that looked right, failed, and cost time
   - an option the user picked or rejected, with the reason they gave
2. Keep at most three candidates per file. Fewer is better. When nothing qualifies, say "No new lessons or taste" in one line and stop.
3. Show each candidate as the exact line you would write, numbered, with its target file.
4. For a taste candidate with no stated reason, ask the user for one sentence on why. Don't invent the reason.
5. Wait for the user to approve, edit, or drop each one. Offer "approve all" as a one-word answer. Silence or a new topic is not approval.

Run at most once per piece of work. When a command already ran this skill for the same work in this session, don't propose again.

When the user asked for the entry directly ("remember that we never..."), that is the approval. Show the line, then write it.

## Write

- Create the file and its `docs/agents/` folder the first time an entry is approved. Don't create an empty file up front.
- Add each entry under its section, with today's date.
- If a new entry contradicts an old one, show both and ask which stands. Replace the old line only with the user's yes, and say what changed.
- Commit the file with the work it came from, or on its own as `docs: update lessons` or `docs: update taste` when the work is already committed.

## Keep it short

Agents read these files on every task, and a long file gets skimmed. When a file passes about 60 entries, propose a cleanup before adding more:

- merge entries that say the same thing
- drop entries the code has since made obsolete
- turn entries a check can enforce into that check

Keep each file at its path. Other skills read `docs/agents/lessons.md` and `docs/agents/taste.md` by name.

Show the cleanup as a diff and wait for approval.

## When the user asks for a review

When the user asks what their taste or lessons add up to, read the file and the work folders' recent choices. List the rules that seem to hold, including any not written down yet, with the entries that support each one. Propose the unwritten ones as new entries.

---

Built on the memory, taste, and nightly-review patterns in Greg Isenberg's [How to get dangerously good with AI agents](https://x.com/gregisenberg/status/2128546860163879229), scoped to one repo and gated on the user's approval.
