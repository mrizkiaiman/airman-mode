---
name: new-feature
description: Command. Run only when the user types /new-feature. Builds a brand-new feature. Sizes it first as small, medium, or large: builds small work directly, builds medium work after one short plan, and plans large work into a spec and tickets, then builds it when the user says so.
disable-model-invocation: true
---

# New feature

## Check skills first

This command calls these skills by name: `grilling`, `domain-modeling`, `to-spec`, `to-tickets`, `tdd`, `codebase-design`, `code-review`, `implement`, and `repo-memory`. Look at the skills available to you in this session. If any is missing, stop before anything else. Name the missing skills and give the user this command to install the full set, then ask them to restart their agent and run `/new-feature` again:

```bash
npx skills add mrizkiaiman/airman-mode -g -s setup-airman -s new-feature -s grilling -s domain-modeling -s to-spec -s to-tickets -s tdd -s codebase-design -s code-review -s implement -s repo-memory
```

## Check setup

Next, before reading the request, check that `/setup-airman` has run in this repo. It writes these three files, and this command needs all of them:

- `docs/agents/issue-tracker.md`
- `docs/agents/glossary-and-decisions.md`
- `docs/agents/verify.md`

If `docs/agents/` doesn't exist, or any of the three files is missing, stop. Tell the user which files are missing and ask them to run `/setup-airman` first, then run `/new-feature` again. Don't work around a missing file, and don't write it yourself.

`docs/agents/lessons.md`, `docs/agents/taste.md`, `GLOSSARY.md`, and `docs/adr/` are not part of setup. They appear later, when there is something to write, so never flag them as missing.

## The request

Treat the text after `/new-feature` as the feature request. If it is empty, ask what to build and stop.

This command is for new features only. If the request is to fix something that is broken, or to redesign an existing page without new behavior, say this command doesn't cover it and stop.

## Before you start

- Read `docs/agents/glossary-and-decisions.md`, and the glossary and ADRs it points to.
- Read `docs/agents/lessons.md` if it exists. If the feature has UI or user-facing copy, also read `docs/agents/taste.md` if it exists, and follow it.
- Every path runs its checks from `docs/agents/verify.md`. The large path writes to the tracker in `docs/agents/issue-tracker.md`.

## 1. Size the work

Read the code the feature will touch, then decide:

- **Small** when all of these hold: it touches one or two files, the approach is obvious with no real design choice, and it adds no new data model or public interface.
- **Medium** when the approach is still clear and it adds no new data model or public interface that would be hard to change later, but it touches more files, or needs a few steps in order. It fits in one session.
- **Large** otherwise: a new data model, a new public interface, a real design choice, or more than one session of work.

State the verdict and the reason in one line, then go on. Don't wait for a confirmation. If the user disagrees, switch to the path they name.

## 2a. Small path

1. **Trace.** Read the code the feature plugs into, and how it is called today.
2. **Settle the shape.** Before writing logic, decide the data structures, the function signatures, and how a caller will use them. Prefer a structure that makes the logic obvious, such as a typed model, a lookup table, or a state machine, over scattered conditionals. Say what you chose in one or two lines.
3. **Build and verify.** Follow **Build, verify, review** below.

## 2b. Medium path

1. **Trace** and **settle the shape**, as in the small path.
2. **Plan in the chat.** Write a short plan, no more than about 15 lines: the shape you chose, the steps in order, the modules or areas each step touches, and the **acceptance criteria** on the running app: two to five lines numbered `AC 1`, `AC 2`, written from the user's side, including at least one negative case, such as "AC 3 · Viewer can't export invoices". No test steps yet. Don't write a spec or ticket files.
3. **One approval.** Ask the user to approve or change the plan. This is the only stop before code.
4. **Build and verify.** Follow **Build, verify, review** below, one plan step at a time.
5. **Real-world test cases.** Now that the feature exists, write as few test cases as prove every approved AC, usually one to three journeys that each cover several AC: each with `Proves: AC n`, setup from `verify.md`, bullet steps with one action each and concrete data, and an `Expected:` line with the exact text or values from the app you built. Don't reword, weaken, or drop an approved AC. Then run them on the running app, or, if `verify.md` says `Real-world tests run by: me`, give the user the checklist and wait for their result. A failed case gets fixed, then rerun.

## 2c. Large path

1. **Grill.** Use the `grilling` skill until you and the user share an understanding of the feature. When new domain terms or hard-to-reverse decisions come up, use the `domain-modeling` skill to record them.
2. **Spec.** Use the `to-spec` skill to write the spec to the tracker (for local markdown, `docs/work/<slug>/spec.md`). Tell it this command reviews the plan as a whole, so it doesn't stop to check the test seams on its own.
3. **Tickets.** Use the `to-tickets` skill the same way, without its own quiz. It writes the build tickets with `Blocked by` edges, and a last ticket with the real-world test cases.
4. **Review the plan once.** Show, in one message: the spec in a few lines with the test seams, every ticket with its blocking edges and its acceptance criteria, with the real-world tests ticket listed last, the test case that proves each AC, who runs them (`Tested by`), and `Uncovered AC: none`. Ask the user to approve or change any of it. Apply changes to the files and show only what changed. This is the only approval for the plan.
5. **Build now or later.** Ask whether to build now. If yes, run the `implement` skill on `docs/work/<slug>` in this session. If not, stop and give the user `/implement docs/work/<slug>` to run later.

## Build, verify, review

Used by the small and medium paths.

1. **Branch.** If you're on the default branch, create `feature/<short-slug>` and switch to it.
2. **Build.** Where a cheap test path exists, use the `tdd` skill: one failing test, then only the code to pass it.
3. **Verify.** Run the single test file and typecheck often, then the full test suite, typecheck, and lint from `verify.md`. If the feature has a visible surface (a page, an endpoint, a CLI), run the app and exercise it the way `verify.md` describes. "Inconclusive" counts as a failure.
4. **Review.** Run the `code-review` skill on the branch diff in a fresh context: a subagent, or a separate session if your tool has no subagents. Pass the feature request, and the plan on the medium path, as the spec, so it doesn't stop to ask for one. Fix clear findings yourself, such as naming, a missing test, dead code, or a broken standard. Ask the user only about findings that would change behavior or need a judgment call.
5. **Commit** in small units, each one verified.

## 3. Remember

Run the `repo-memory` skill once, as the last step of the feature. When the large path ran `implement` in this session, its own memory step is that one run; don't run it twice. A constraint or rejected option from grilling that isn't an ADR is a candidate.

## Stop when

- The user disagrees with the size verdict and hasn't said which path to take.
- Grilling hasn't reached a shared understanding.
- The medium plan or the large plan isn't approved yet.
- The user chose to build a large feature later.
- Never push or open a pull request unless the user asks.

## Reply

- **Small and medium:** what you built, the shape you chose and why, the verification output, the real-world test results, the commits, and anything left open.
- **Large, built now:** the spec path, then the `implement` reply.
- **Large, built later:** the spec path, the tickets with their blocking edges, and the `/implement` command to run next.
- **All:** the lessons and taste entries proposed, and which ones the user approved.

---

The small path follows poteto's [feature playbook](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/feature.md) (MIT). The large path uses Matt Pocock's [`grilling`](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling), [`to-spec`](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-spec), and [`to-tickets`](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets) (MIT).
