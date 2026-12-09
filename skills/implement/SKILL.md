---
name: implement
description: Build a spec or a set of tickets ticket by ticket from the frontier, verify each ticket before the next, then run the full checks and a fresh-context review. Use after /new-feature has written tickets, or when the user asks to implement a spec or ticket.
disable-model-invocation: true
---

# Implement

Treat the text after `/implement` as what to build: a work folder (`docs/work/<slug>`), a spec path, a ticket path, or a ticket number. If it is empty, list the work folders that still have `open` or `in-progress` tickets and ask which one. If the reference is ambiguous, ask.

## Before you start

- Read `docs/agents/issue-tracker.md` and `docs/agents/verify.md`. If either is missing, stop and ask the user to run `/setup-airman`.
- Read `docs/agents/glossary-and-decisions.md` if it exists, and the glossary and ADRs it points to.
- Read `docs/agents/lessons.md` if it exists. If the work has UI or user-facing copy, also read `docs/agents/taste.md` if it exists, and follow it.

## Steps

1. **Load the work.** Read the spec and every ticket. If the work folder has no real-world tests ticket, write one first, the way the `to-tickets` skill describes, with a case for every acceptance criterion not marked `(tdd)`, and show it to the user before building. Build the task graph from the `Blocked by` edges, and find the **frontier**: the `open` tickets whose blockers are all `done`. If you were given a single ticket, the work is that ticket alone; state its title before starting.

2. **Branch.** If you're on the default branch, create one branch for the whole work folder, named after its slug (for example `feature/<slug>`), and switch to it.

3. **Work the frontier.** For each frontier ticket, lowest number first:
   1. **Claim** it, the way `issue-tracker.md` says (for local markdown, `Status: in-progress`), before writing code.
   2. **Build** it with the `tdd` skill, at the seams the spec agreed on: one failing test, then only the code to pass it.
   3. **Verify** it. Run the typecheck and the single test file often while working. Check every acceptance criterion in the ticket and tick the ones that hold. An AC marked `(tdd)` needs a passing test that proves it.
   4. **Close** it the way `issue-tracker.md` says (for local markdown, `Status: done` plus a one-line note under `## Comments`), and commit.

   Closing a ticket can unblock others. Recompute the frontier after each one, and continue until it is empty.

   **The real-world tests ticket** is always last, and it isn't built with `tdd`. When every other ticket is done:
   1. Run the full checks (step 4) first, so the cases run on code that passes them.
   2. **Write the steps.** Fill in `## Setup` from `verify.md`: how to start the app, reset or seed data, and which account to use. Then expand each one-line case in place: bullet steps with one action each and concrete data, and an `Expected:` line with exact text, values, or file names taken from the app you just built. Keep every case line as it was approved. Don't reword it, weaken it, or drop it. If a case can't be proven as written, ask the user. Keep each case compact: the fewest steps that prove its AC. You may add a step or a case the build showed was missing; fold it into an existing journey where you can, and say so in the reply. Commit the expanded ticket.
   3. Start the app with that setup.
   4. If `Tested by: agent`, run each case on the running app the way `verify.md` describes, step by step. Tick a case that matches its `Expected:` line, and add one line under it saying what you saw. Never tick a case because a unit test passed. If you can't run a case, such as one that needs a real device, leave it unticked, say why, and hand it to the user.
   5. If `Tested by: me`, tell the user the app is ready to test, how to start it, and the path to the ticket, then wait. The user ticks the boxes and reports failures in the chat.
   6. For each failed case, untick the AC it proves in their build tickets, add `❌ <what happened> → <NN>-fix-<slug>` under it, write that fix ticket under the test ticket's current number and move the test ticket to the next number so it stays last, build it like any other ticket, then rerun only the failed cases. Remove the ❌ line once a case passes.
   7. Close the ticket when every box is ticked and every AC across the build tickets is ticked again. The feature is done then.

   **Parallel tickets:** frontier tickets don't depend on each other. If your tool has subagents, you may give each frontier ticket to its own subagent with a fresh context. Brief it with paths to the spec, the ticket, `verify.md`, and the lessons and taste files that exist, instead of pasting their text, and have it report back only the result and the commits. Without subagents, build the tickets one at a time.

4. **Run the full checks.** Run the full test suite, typecheck, and lint from `verify.md`. Skip this when you already ran them for the real-world tests ticket and no code changed since. If the work has a visible surface (a page, an endpoint, a CLI), run the app and exercise it against the spec. "Inconclusive" counts as a failure.

5. **Review.** Run the `code-review` skill on the branch diff against its base, in a fresh context: a subagent, or a separate session if your tool has no subagents. Pass the spec path. Fix clear findings yourself in new commits, such as naming, a missing test, dead code, or a broken standard. Ask the user only about findings that would change behavior or need a judgment call. Refactors suggested by the review land here, after the tests are green.

6. **Remember.** Run the `repo-memory` skill once for the whole work folder, not per ticket. A ticket that hid a trap, or a review finding the user corrected, is a candidate.

## Stop when

- A ticket turns out to be wrong, too big, or blocked by something outside the plan. Any ticket added because of it goes before the real-world tests ticket, which always stays last. Add a note under its `## Comments`, leave it `open`, and ask the user.
- A check fails and the fix would go beyond the current ticket's scope.
- Never push or open a pull request unless the user asks.

## Reply

- **Built:** the tickets completed, each with its commits.
- **Real-world tests:** each case with pass, fail, or not run, and who ran it. In every list, the real-world tests ticket comes last.
- **Checks:** the full check results.
- **Review:** findings fixed and findings left open, with reasons.
- **Open:** tickets still open or blocked, and anything unverified.
- **Memory:** the lessons and taste entries proposed, and which ones the user approved.

---

Adapted from [`implement`](https://github.com/mattpocock/skills/tree/main/skills/engineering/implement) and [`implement-spec`](https://github.com/mattpocock/skills/tree/main/skills/engineering/implement-spec) by Matt Pocock (MIT). The verify-each-unit cadence follows poteto's [feature playbook](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/feature.md) (MIT).
