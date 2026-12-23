# Skills catalog

Skills do one job each. [Commands](../README.md#commands) chain them into workflows, and you can also run any skill on its own by name.

| Group | Skills |
| --- | --- |
| [Setup](#setup) | `setup-airman` |
| [Planning](#planning) | `grilling`, `grill-me`, `to-spec`, `to-tickets`, `wayfinder`, `domain-modeling`, `prototype`, `research` |
| [Building](#building) | `implement`, `tdd`, `code-review`, `improve-codebase-architecture`, `codebase-design` |
| [Sessions](#sessions) | `handoff`, `repo-memory` |
| [Writing](#writing) | `elaborate` |
| [Frontend](#frontend) | `shadcn`, `ui-ux-pro-max`, `no-use-effect` |
| [Integrations](#integrations) | `reflect-newyear-goals` |

## Which skills `/new-feature` uses

| Skill | `/new-feature` |
| --- | :-: |
| `grilling` | ● |
| `domain-modeling` | ● |
| `to-spec` | ● |
| `to-tickets` | ● |
| `tdd` | ● |
| `code-review` | ● |
| `repo-memory` | ● |

After `/new-feature` writes tickets, the `implement` skill builds them.

---

## Setup

### setup-airman

Configures one repo: tracker, glossary and decisions, and verify commands. It writes `docs/agents/*.md` and a pointer block in `AGENTS.md`.

**Run** once per repo, before any command · **Details** [Repo setup](setup.md) · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/setup-matt-pocock-skills), adapted

## Planning

### grilling

Interviews you in rounds until you share an understanding of a plan. Each round asks every question that is answerable now, each with a recommended answer. It looks up facts itself and leaves the decisions to you.

**Use when** you want a plan stress-tested · **Used by** `/new-feature` · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling)

### grill-me

A shortcut you type to start `grilling` yourself.

**Use when** you want an interview without a command around it · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me)

### to-spec

Turns the conversation so far into a spec, with no new interview: problem, solution, user stories, and the seams where it will be tested. It publishes the spec to the tracker.

**Output** `docs/work/<slug>/spec.md` · **Used by** `/new-feature` · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-spec)

### to-tickets

Splits a spec into thin vertical slices. Each one cuts through every layer end to end, and each declares which tickets block it. The last ticket is always a checklist of real-world test cases, run on the running app by you or the agent.

**Output** `docs/work/<slug>/issues/NN-*.md` · **Used by** `/new-feature` · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets)

### wayfinder

Plans work too big for one session as a map of decision tickets (research, prototype, grilling, or task). It resolves them one per session until the way to the destination is clear.

**Output** `docs/work/<slug>/map.md` and tickets · **Run** on its own · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/wayfinder)

### domain-modeling

Sharpens the project's language while you design. It challenges terms against the glossary, invents edge-case scenarios, and writes terms and ADRs the moment they settle.

**Output** `GLOSSARY.md`, `docs/adr/` · **Used by** `/new-feature`, `wayfinder`, `improve-codebase-architecture` · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling)

### prototype

Builds throwaway code that answers one design question. That's either a logic demo for "does this state model feel right?" or switchable UI variants for "what should this look like?". Only the decision survives, and the code stays on a throwaway branch.

**Use when** an experiment can settle a choice faster than talking · **Used by** `wayfinder` · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/prototype)

### research

Investigates a question against primary sources such as official docs, source code, and specs, in a background agent. It saves cited findings as a markdown file.

**Output** a findings file in the repo · **Used by** `wayfinder` · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/research)

## Building

### implement

Builds a spec ticket by ticket from the frontier. It claims each ticket, builds it test-first, checks its acceptance criteria, closes it, and commits, then runs the full checks, the real-world test cases on the running app, and a review in a fresh context. Frontier tickets can go to parallel subagents when the tool has them.

**Used by** `/new-feature` when you say build now · **Run** `/implement docs/work/<slug>` to build later · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/implement), adapted

### tdd

Test-first development in vertical slices: one failing test, then only the code to pass it, at seams agreed with you up front. Refactoring belongs to the review.

**Used by** `/new-feature`, `implement` · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd)

### code-review

Reviews a diff in a fresh context along two axes in parallel. **Standards** asks whether it follows the repo's rules. **Spec** asks whether it does what the spec or ticket asked.

**Used by** `/new-feature`, `implement` · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review)

> [!NOTE]
> In Claude Code, this skill replaces the bundled `/code-review` once installed. The bundled `/review` alias still runs Claude Code's own review.

### improve-codebase-architecture

Scans the codebase for shallow modules worth deepening, presents them as an HTML report, then grills you through the one you pick.

**Use when** the code fights you on every change · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/improve-codebase-architecture)

### codebase-design

✅ The shared vocabulary for deep modules: module, interface, depth, seam, adapter, leverage, and locality. It also covers how to deepen a cluster given its dependencies, and a design-it-twice pattern that drafts several interfaces in parallel subagents and compares them.

**Use when** you're designing a module's interface or deciding where a seam goes · **Used by** `improve-codebase-architecture`, `tdd` · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/engineering/codebase-design)

## Sessions

### handoff

Sums up the current session for the next agent. It points to existing files instead of copying them, and redacts secrets. It prints the handoff in the chat, ready to paste into the next session.

**Use when** you switch tools or stop mid-task · **Source** [Matt Pocock](https://github.com/mattpocock/skills/tree/main/skills/productivity/handoff)

### repo-memory

Keeps two per-repo files current. `docs/agents/lessons.md` holds traps, corrections, and approaches that failed. `docs/agents/taste.md` holds what you like and reject in UI and copy, each with its reason. At the end of a command it proposes up to three dated entries per file and writes only the ones you approve. It sends terms to the glossary, decisions to ADRs, and enforceable rules to a check instead.

**Output** `docs/agents/lessons.md`, `docs/agents/taste.md` · **Use when** you say "remember this", or explain why you rejected something · **Used by** `/new-feature`, `implement` · **Source** new, based on Greg Isenberg's [guide to AI agents](https://x.com/gregisenberg/status/2128546860163879229)

## Writing

### elaborate

Reads and breaks down articles, Twitter/X threads, Threads posts, raw text, PDFs, or screenshots into structured Indonesian summaries (bullet points and adaptive tables).

**Use when** you want a fast or deep Indonesian summary (`singkat`, `balanced`, or `deep`) of an article or thread without losing key numbers or arguments

## Frontend

### shadcn

Adds, searches, fixes, styles, and composes shadcn/ui components and registries.

**Use when** working in a shadcn/ui project · **Run** on its own

### ui-ux-pro-max

A searchable design database of styles, palettes, font pairings, UX guidelines, and chart types across major stacks, used to plan and review interfaces.

**Use when** designing or reviewing UI · **Run** on its own

### no-use-effect

Enforces a no-direct-`useEffect` rule in React. It suggests derived state, event handlers, `useMemo`, `useSyncExternalStore`, data-fetching libraries, or key-based resets instead.

**Use when** writing React or React Native · **Run** automatically · **Background** [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)

## Integrations

### reflect-newyear-goals

Interviews you one question at a time to set yearly goals, monthly goals, and habits. It writes them to Reflect only after you approve the recap, and it also runs the monthly goal review.

**Use when** you plan a year or review a month · **Requires** a connected Reflect MCP server · **Run** on its own · **Source** method from [Widhi Arianto](https://widhiarianto.com/bagaimana-cara-set-goals-di-2027)
