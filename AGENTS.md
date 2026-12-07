# Agents Guide

<!-- agent-kit:start (managed by ~/Projects/agent-kit/rules.md; edit there, then run sync) -->

## Done report

The owner runs several apps at once and reviews reports instead of opening each one. Any turn that changed code ends with this report as the closing message, in the language the owner used.

1. **Changed:** what the user can now see or do, in 1–3 lines. Name files only when the change has no visible effect.
2. **Proof:** what you checked and how it went (tests, typecheck, lint). Don't take screenshots or open the app in a browser to prove a visual change: the owner checks visuals themselves. If something visible changed, name the page or route to look at.
3. **Not verified:** what you didn't or couldn't check, such as a flow behind data you don't have, a migration not applied, or a failure from someone else's change. Write "Nothing" only if that's true.
4. **Risk:** one level, plus one line on why.
   - **Low:** styling, copy, small UI. A quick look at the page is enough to review it.
   - **Medium:** new feature, new hook or query, changed behavior. The owner reads the summary and runs a code review.
   - **High:** database migration, auth, money math, deleting or bulk-changing data, or anything this file lists as high risk for this repo. The owner reads the diff.

When you commit, end the commit message with these trailers so the owner's review queue can sort work across apps. They must sit in the last paragraph, in the same block as any `Co-Authored-By` line with no blank line between, or git won't read them as trailers:

```
Risk: low|medium|high
Not-verified: <one line, or "nothing">
Look-at: <page or route to check, omit when nothing visible changed>
```

A verify hook (`.agents/verify.mjs`) typechecks, lints, and runs the related tests for the files your session edited when you stop. It sends you back to work when any check fails, so fix it before you report. It doesn't see edits made through the shell (sed, heredocs), so run the typecheck yourself after those.

## NOW.md

`NOW.md` at the repo root tells the owner where this app stands in ten seconds when they switch to it. At the end of any session that changed something, rewrite it (don't append; git keeps the history). Ten lines at most:

```
# Now
- Doing: <what is in flight, one line>
- Next: <the next concrete step>
- Waiting on owner: <decisions or approvals needed, or "nothing">
- Watch out: <anything half-done or fragile, or "nothing">
- Updated: <YYYY-MM-DD> by <tool name>
```

Read `NOW.md` first when you start work in this repo. If the owner's first message is only "lanjut", "status", "continue" or similar, open with a 2–3 line summary of `NOW.md`, then carry on with **Next** unless it waits on the owner.

## Review queue

The owner reviews work from all apps in one list. When they ask for the review queue, "review", or the status of all apps, run `/home/mrizkiaiman/.nvm/versions/node/v24.22.2/bin/node /home/mrizkiaiman/Projects/agent-kit/review.mjs` (from a Windows shell: `wsl.exe -e /home/mrizkiaiman/.nvm/versions/node/v24.22.2/bin/node /home/mrizkiaiman/Projects/agent-kit/review.mjs`) and show its output as is. Add `--html` to open it as a page. Run `... done <app>` or `... done all` only when the owner says they've reviewed it.

<!-- agent-kit:end -->
