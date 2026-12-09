# `/new-feature`

Builds a brand-new feature. It first sizes the work as **small**, **medium**, or **large**. Small work gets built right away. Medium work gets a short plan you approve once, then gets built. Large work gets planned into a spec and tickets, reviewed with you once, and built when you say so.

```text
/new-feature <what you want, in your own words>
```

## When to use it

| Use `/new-feature` for | Use something else for |
| --- | --- |
| A new capability: "let users export invoices as CSV" | Tickets that already exist: the [`implement`](../skills.md#implement) skill |
| A new screen, endpoint, or command | Fixing a bug or restyling a page: not covered yet |
| A feature you can describe in a few sentences | |

## Usage

```text
/new-feature add a "copy link" button to each shared document
/new-feature let admins invite users by email, with a 7-day expiring link
/new-feature
```

With no description, it asks what you want to build.

## Steps

```mermaid
flowchart TD
    A[Check skills and setup] --> B{Size the work}
    B -- small --> S1[Trace and settle the shape]
    S1 --> BV[Build, verify, review]
    B -- medium --> M1[Short plan in the chat]
    M1 --> M2{You approve once}
    M2 --> BV
    BV --> DONE([Commits on a branch])
    B -- large --> L1[Grill]
    L1 --> L2[Spec and tickets]
    L2 --> L3{One plan review}
    L3 --> L4{Build now?}
    L4 -- yes --> I[implement]
    I --> DONE
    L4 -- later --> STOP([Stop: run /implement later])
```

### 1. Check skills and setup

It checks that every skill it calls is installed, and that [`/setup-airman`](../setup.md) has run: `docs/agents/issue-tracker.md`, `glossary-and-decisions.md`, and `verify.md` must all exist. If anything is missing, it names it, tells you how to fix it, and stops.

Then it reads `docs/agents/` and `GLOSSARY.md`, including `lessons.md` and, when the feature has UI or copy, `taste.md`.

### 2. Size the work

| Size | When | What happens |
| --- | --- | --- |
| **Small** | One or two files, an obvious approach, no new data model or public interface | Built right away |
| **Medium** | A clear approach and nothing hard to change later, but more files or a few steps in order. Fits in one session | A short plan in the chat, one approval, then built |
| **Large** | A new data model or public interface, a real design choice, or more than one session | Spec and tickets, one plan review, then built when you say so |

It states the verdict and the reason in one line and keeps going. Say "treat this as medium" to switch paths.

### 3. Small path

**a. Trace the code.** It reads the code the change touches and how it is called today.

**b. Settle the shape.** Before writing logic, it decides on the data structures, function signatures, and how a caller will use them.

**c. Build, verify, review.** See [Build, verify, review](#build-verify-review).

### 4. Medium path

**a. Trace and settle the shape**, as in the small path.

**b. Plan in the chat.** About 15 lines at most: the shape, the steps in order, what each step touches, and two to five acceptance criteria, numbered `AC 1`, `AC 2`, such as "AC 3 · Viewer can't export invoices". No test steps yet, and no spec or ticket files.

**c. You approve once.** Change anything you like. This is the only stop before code.

**d. Build, verify, review**, one plan step at a time.

**e. Real-world test cases.** Now that the feature exists, it writes as few test cases as prove every approved AC, usually one to three journeys, each with `Proves: AC n`, steps, and an exact `Expected:` line, then runs them on the running app. If `verify.md` says you run them, it hands you the checklist.

### 5. Large path

**a. Grill.** `grilling` interviews you in rounds until you share an understanding. Each question comes with a recommended answer. If new terms or hard-to-reverse decisions come up, `domain-modeling` records them in `GLOSSARY.md` and ADRs.

**b. Spec and tickets.** `to-spec` writes `docs/work/<slug>/spec.md`, including where the feature will be tested (the seams). `to-tickets` splits it into thin end-to-end tickets in `docs/work/<slug>/issues/`, each with its blocking edges and numbered acceptance criteria (`AC 01.1`), and adds a last ticket with the [real-world test cases](#real-world-test-cases) that prove them.

**c. One plan review.** You see everything in one message: the spec in a few lines with its seams, every ticket with its blocking edges and AC, the test case that proves each AC, who runs them, and `Uncovered AC: none`. Approve it or change any part. This is the only approval for the plan.

**d. Build now or later.** Say yes and it runs [`implement`](../skills.md#implement) in the same session. Say later and it stops with the command to run: `/implement docs/work/<slug>`.

### Build, verify, review

Used by the small and medium paths. `implement` does the same per ticket on the large path.

- **Branch.** It creates `feature/<slug>` if you're on `main`.
- **Build.** Where a cheap test path exists, it writes the test first (`tdd`).
- **Verify.** It runs the single-file tests while working, then the full set from `verify.md`. If the feature has a visible surface, such as a page, an endpoint, or a CLI, it exercises that too. "Inconclusive" counts as a failure.
- **Review.** `code-review` checks the diff in a fresh context against the repo's standards and your request. It fixes clear findings on its own and asks you only about findings that change behavior or need a judgment call.
- **Commit** in small units, each one verified.

### Remember

At the very end, once per feature, `repo-memory` proposes lessons and taste entries and writes only the ones you approve. Answer "approve all" to take them all.

## Real-world test cases

Large features end with one extra ticket, always last and blocked by every other ticket. When a fix or a new ticket is added later, it takes the test ticket's number and the test ticket moves down, so it stays last in the folder and in every list. It holds a checklist of cases to run on the real, running app. Unit and integration tests from `tdd` don't count here.

The list stays compact: **as few cases as possible, ideally under 10**. More is fine when the feature truly needs it, with the reason given at the plan review. Each case is a journey that walks through several acceptance criteria in one run, the way you'd test by hand. A new case starts only when the setup changes, such as another account, or when one failure would hide the checks after it.

Each case says which acceptance criteria it proves. Every AC in the build tickets must be proven by at least one case, except an AC marked `(tdd)`, which only code can show and an automated test proves instead.

It's written in two passes:

- **Before the build**, `to-tickets` writes each case as one line, with `Proves:` and its AC. You approve the AC and the cases together at the plan review, so what counts as done is settled before any code.
- **After the build**, `implement` expands each line in place into steps and an exact `Expected:` line, using the real labels and URLs of what it built. It can't reword, weaken, or drop an approved line.

Before the build:

```markdown
## Checklist

- [ ] **TC1 · Owner exports all, filters, exports again** · Proves: AC 01.1, AC 01.2, AC 01.3
- [ ] **TC2 · Viewer can't export** (negative) · Proves: AC 02.1
```

After the build, ready to run:

```markdown
# 04 — Real-world test cases

Status: open
Blocked by: 01, 02, 03
Tested by: me

Run on the real, running app with realistic data. Unit and integration tests from `tdd` don't count here.

## Setup

- Run `pnpm db:reset && pnpm db:seed`, then `pnpm dev`
- Log in as owner@acme.test (password in `.env.example` as `SEED_PASSWORD`)

## Checklist

- [ ] **TC1 · Owner exports all, filters, exports again** · Proves: AC 01.1, AC 01.2, AC 01.3
  - Go to Invoices, click "Export CSV"
  - Expected: `invoices-<today>.csv`, 12 rows plus a header, and "Lee, Park & Co" in one cell
  - Set the Status filter to "Overdue", click "Export CSV" again
  - Expected: 3 rows, all "Overdue"

- [ ] **TC2 · Viewer can't export** (negative) · Proves: AC 02.1
  - Log in as viewer@acme.test
  - Expected: no "Export CSV" button, and `/api/invoices/export` returns 403
```

The AC live in the build tickets:

```markdown
## Acceptance criteria

- [ ] **AC 01.1** · Owner can download all invoices as one CSV file
- [ ] **AC 01.2** · The export respects the current status filter
- [ ] **AC 01.3** · Client names with commas stay in one column
- [ ] **AC 01.4** · The export streams rows instead of loading them all (tdd)
```

A failed case unticks the AC it proves until the fix passes.

- **Who runs it** comes from `Real-world tests run by` in `verify.md`. You can change it for one feature at the plan review.
- **A ticked box means pass.** There's no results table to fill in.
- **A failed case:** if you're testing, say so in the chat in one sentence. The agent adds `❌ <what happened> → <fix ticket>` under the case, builds the fix, and asks you to rerun only that case.
- **An agent tester** runs the app the way `verify.md` describes and notes what it saw. A passing unit test never ticks a box.
- **The feature is done** when every box is ticked.

## What it writes

| Path | Small | Medium | Large |
| --- | --- | --- | --- |
| A branch with small commits | ✅ | ✅ | ✅ if built now |
| `docs/work/<slug>/spec.md` | — | — | ✅ |
| `docs/work/<slug>/issues/NN-*.md` | — | — | ✅ |
| `docs/work/<slug>/issues/NN-real-world-tests.md` | — | — | ✅ |
| Approved entries in `docs/agents/lessons.md` and `taste.md` | ✅ | ✅ | ✅ |

## Where it stops

- If you disagree with the size and haven't said which path to take.
- After grilling, until you confirm the shared understanding.
- At the medium plan or the large plan review, until you approve.
- At "build now?", if you say later.
- When you run the real-world test cases yourself, until you've ticked them.
- Before any push or pull request.

## Skills it calls

| Step | Skill |
| --- | --- |
| Build | [`tdd`](../skills.md#tdd) |
| Review | [`code-review`](../skills.md#code-review) |
| Large: grill | [`grilling`](../skills.md#grilling), [`domain-modeling`](../skills.md#domain-modeling) |
| Large: spec | [`to-spec`](../skills.md#to-spec) |
| Large: tickets | [`to-tickets`](../skills.md#to-tickets) |
| Large: build | [`implement`](../skills.md#implement) |
| Remember | [`repo-memory`](../skills.md#repo-memory) |

## What you get back

- **Small and medium:** what was built, the shape it chose and why, how it was verified (with command output), the real-world test results, and anything left open.
- **Large:** the spec path and the tickets, then either the `implement` report or the command to run next.

## Sources

The small and medium paths follow poteto's [feature playbook](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/feature.md). The large path follows Matt Pocock's [`to-spec`](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-spec) and [`to-tickets`](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets) flow.
