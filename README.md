<a id="top"></a>

<div align="center">

<img src="assets/banner.jpg" alt="The Airman Mode hero, a blue-and-silver armored figure with fan-propeller wings, sits on a cliff edge watching the sunrise over a sea of clouds" width="100%" />

# Airman Mode

**One command from idea to verified commits.**<br />
Works in Claude Code, Codex, Antigravity, Cursor, and any agent that speaks Agent Skills.

<img src="assets/badges/agent-skills.svg" alt="Agent Skills: SKILL.md" />
<img src="assets/badges/commands.svg" alt="Commands: 1" />
<img src="assets/badges/tool-neutral.svg" alt="Tool-neutral" />
<a href="LICENSE"><img src="assets/badges/license.svg" alt="License: Apache 2.0" /></a>

[Getting started](#getting-started) · [How it works](#how-it-works) · [Commands](#commands) · [Skills](#skills) · [Docs](#documentation)

</div>

<br />

Type `/new-feature`, say what you want in plain words, and get back verified commits or a ready-to-build plan.

- **Sized first.** Small work is built test-first. Large work becomes a spec and tickets before any code is written.
- **Proven, not claimed.** Your repo's tests, typecheck, and lint run on every change, and a fresh-context review checks the diff.
- **Gets better with use.** Lessons and taste you approve are kept, so your agent doesn't make the same mistake twice.

## Getting started

Three steps: install once, set up each repo once, then build.

You need Node.js (for `npx`), a git repository, and an agent that supports [Agent Skills](https://agentskills.io).

### 1. Install

```bash
npx skills add mrizkiaiman/airman-mode -g -s setup-airman -s new-feature -s grilling -s domain-modeling -s to-spec -s to-tickets -s tdd -s codebase-design -s code-review -s implement -s repo-memory
```

This installs the core set: `/setup-airman`, `/new-feature`, and every skill they call. Add `-a claude-code -a codex -a cursor` to pick agents up front, or use `--skill '*'` to install every skill in this repo.

<details>
<summary>Install as a plugin instead (Claude Code, Codex, Antigravity)</summary>
<br />

**Claude Code:**

```text
/plugin marketplace add mrizkiaiman/airman-mode
/plugin install airman@airman-mode
```

Plugin skills are namespaced, so the commands show up as `/airman:setup-airman` and `/airman:new-feature`.

**Codex:**

```bash
codex plugin marketplace add mrizkiaiman/airman-mode
```

Then install **Airman Mode** from the plugin directory in Codex.

**Antigravity:**

```bash
agy plugin install https://github.com/mrizkiaiman/airman-mode
```

The Codex and Antigravity plugins install every skill in this repo.

</details>

### 2. Set up each repo once

> [!IMPORTANT]
> Required before any command. Without it, `/new-feature` stops and asks you to run this first.

Open your agent in the project and run:

```text
/setup-airman
```

It reads the repo, asks where tickets live and how to test and run the app, then writes `docs/agents/` and a short block in `AGENTS.md`. See [Repo setup](docs/setup.md).

### 3. Build a feature

```text
/new-feature let users export invoices as CSV
```

It sizes the work as small, medium, or large. Small work is built right away, medium work after one short plan, and large work after one review of its spec and tickets. See [`/new-feature`](docs/commands/new-feature.md).

### 4. Keep it current

```bash
npx skills update
```

To remove one skill, run `npx skills remove <name> --global`.

## How it works

Start with `/new-feature`. Small and medium work end in verified commits. Large work becomes a spec and tickets, ending with a checklist of real-world test cases. After one review, the `implement` skill builds it and runs the checklist.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/how-it-works-dark.svg">
    <img src="assets/diagrams/how-it-works-light.svg" width="760" alt="Idea goes to /new-feature. Small or medium work ends in verified commits. Large work becomes a spec, tickets, and real-world test cases in docs/work/, which the implement skill builds into verified commits.">
  </picture>
</p>

The mental model, the work folder, and the git rules are in [Concepts](docs/concepts.md).

## Commands

> [!IMPORTANT]
> **Run `/setup-airman` once in each repo before any command.** It records where specs and tickets live, where the glossary and ADRs live, and how to test, typecheck, lint, and run the app. If any of its files are missing, the command stops and reminds you to run it first. See [Set up each repo once](#2-set-up-each-repo-once).

Type a command, then describe the task in plain words. Commands run only when you type them. 👤 marks where you step in.

<table>
<thead>
<tr><th>Command</th><th>Size</th><th>Flow</th></tr>
</thead>
<tbody>
<tr>
<td rowspan="3" valign="top"><a href="docs/commands/new-feature.md"><code>/new-feature</code></a><br /><br />Builds a brand-new feature. Reads your code first, then picks a size.</td>
<td valign="top"><b>Small</b><br />One or two files, an obvious approach</td>
<td><ol>
<li><b>Build</b> with <code>tdd</code>: a failing test first, then only the code to pass it</li>
<li><b>Review</b> with <code>code-review</code>: a fresh context checks the diff against your standards and your request, and fixes the clear findings</li>
</ol></td>
</tr>
<tr>
<td valign="top"><b>Medium</b><br />More files, still a clear approach, fits in one session</td>
<td><ol>
<li><b>Plan</b> in the chat: the shape, the steps, and the acceptance criteria. 👤 You approve it once.</li>
<li><b>Build</b> with <code>tdd</code>, step by step</li>
<li><b>Review</b> with <code>code-review</code></li>
<li><b>Real-world tests</b>: test cases that prove each acceptance criterion, run on the running app by the agent or 👤 you</li>
</ol></td>
</tr>
<tr>
<td valign="top"><b>Large</b><br />A new data model or interface, a real design choice, or more than one session</td>
<td><ol>
<li><b>Interview</b> with <code>grilling</code> until 👤 you agree on what to build. <code>domain-modeling</code> records new terms and hard-to-reverse decisions.</li>
<li><b>Spec</b> with <code>to-spec</code>: <code>docs/work/&lt;slug&gt;/spec.md</code>, including where it gets tested</li>
<li><b>Tickets</b> with <code>to-tickets</code>: end-to-end tickets with blocking edges and acceptance criteria, plus a last ticket of test cases, each naming the criteria it proves</li>
<li><b>One review</b>: 👤 you approve spec, tickets, criteria, and test cases together, then build now or later</li>
<li><b>Build</b> with <code>implement</code>: ticket by ticket, each test-first with <code>tdd</code>, then the full checks</li>
<li><b>Real-world tests</b>: each test case gets its steps and runs on the running app, by the agent or 👤 you. Failures become fix tickets.</li>
<li><b>Review</b> with <code>code-review</code></li>
</ol></td>
</tr>
</tbody>
</table>

Every command ends with `repo-memory`: it proposes lessons and taste notes, and 👤 you keep the ones you want. To build a large feature later, run `/implement docs/work/<slug>`.

## Skills

Skills do one job each. Commands call them for you, and you can also run any of them on their own by name, for example `/tdd` or `/grilling`. Open a group to see what each skill does.

<details>
<summary><b>🗺️ Planning</b> · <code>grilling</code> <code>to-spec</code> <code>to-tickets</code> <code>wayfinder</code> <code>domain-modeling</code> <code>prototype</code> <code>research</code></summary>
<br />

| Skill | What it does | Used by |
| --- | --- | --- |
| `grilling` | <ul><li>Interviews you in rounds until you agree on a plan</li><li>Every question comes with a recommended answer</li><li>Looks up facts in the code and docs itself</li></ul> | `/new-feature` |
| `to-spec` | <ul><li>Turns the conversation into a spec, no new interview</li><li>Covers the problem, solution, user stories, and test seams</li><li>Saves it to the tracker, by default `docs/work/<slug>/spec.md`</li></ul> | `/new-feature` |
| `to-tickets` | <ul><li>Splits a spec into thin end-to-end tickets</li><li>Each ticket lists the tickets that block it</li><li>Ends with a checklist of real-world test cases, run by you or the agent</li></ul> | `/new-feature` |
| `wayfinder` | <ul><li>Plans work too big for one session</li><li>Builds a map of decision tickets: research, prototype, interview, or task</li><li>Settles one ticket per session until the way is clear</li></ul> | On its own |
| `domain-modeling` | <ul><li>Challenges vague or conflicting terms</li><li>Writes agreed terms to `GLOSSARY.md`</li><li>Records hard-to-reverse decisions as ADRs</li></ul> | `/new-feature`, `wayfinder`, `improve-codebase-architecture` |
| `prototype` | <ul><li>Builds throwaway code to answer one design question</li><li>A logic demo for a state model, or switchable UI variants</li><li>Keeps the decision, not the code</li></ul> | `wayfinder` |
| `research` | <ul><li>Reads primary sources: official docs, source code, specs</li><li>Runs in the background</li><li>Saves cited findings to a markdown file</li></ul> | `wayfinder` |

</details>

<details>
<summary><b>🛠️ Building</b> · <code>implement</code> <code>tdd</code> <code>code-review</code> <code>codebase-design</code> <code>improve-codebase-architecture</code></summary>
<br />

| Skill | What it does | Used by |
| --- | --- | --- |
| `implement` | <ul><li>Builds tickets in dependency order</li><li>Per ticket: claim, build test-first, check criteria, close, commit</li><li>Ends with the full checks, the real-world test cases, and a fresh-context review</li></ul> | `/new-feature`, or run it yourself |
| `tdd` | <ul><li>One failing test, then only the code to pass it</li><li>Tests only at seams agreed with you up front</li><li>Refactoring waits for the review</li></ul> | `/new-feature`, `implement` |
| `code-review` | <ul><li>Reviews a diff in a fresh context</li><li>Checks it against the repo's coding standards</li><li>Checks it against the spec or ticket</li></ul> | `/new-feature`, `implement` |
| `codebase-design` | <ul><li>Shared vocabulary for designing modules</li><li>Depth, interfaces, seams, and adapters</li><li>Used when the shape of the code is in question</li></ul> | `tdd`, `improve-codebase-architecture` |
| `improve-codebase-architecture` | <ul><li>Finds shallow modules worth deepening</li><li>Shows them in an HTML report</li><li>Talks you through the one you pick</li></ul> | On its own |

</details>

<details>
<summary><b>🔁 Sessions</b> · <code>handoff</code> <code>repo-memory</code></summary>
<br />

| Skill | What it does | Used by |
| --- | --- | --- |
| `handoff` | <ul><li>Prints a copy-paste summary of the session in the chat</li><li>Goal, state, decisions, open questions, and next step</li><li>Paste it as the first message of the next session</li></ul> | On its own |
| `repo-memory` | <ul><li>Keeps `docs/agents/lessons.md`: traps, corrections, and what failed</li><li>Keeps `docs/agents/taste.md`: what you like and reject in UI and copy, with reasons</li><li>Proposes dated entries and writes only the ones you approve</li></ul> | `/new-feature`, `implement` |

</details>

<details>
<summary><b>✨ Extras</b> · <code>grill-me</code> <code>elaborate</code> <code>shadcn</code> <code>ui-ux-pro-max</code> <code>no-use-effect</code></summary>
<br />

| Skill | What it does | Used by |
| --- | --- | --- |
| `grill-me` | <ul><li>Starts `grilling` on its own</li><li>For an interview without a command around it</li></ul> | On its own |
| `elaborate` | <ul><li>Breaks down articles, X/Threads posts, PDFs, or screenshots</li><li>Outputs structured Indonesian summaries with adaptive tables</li></ul> | On its own |
| `shadcn` | <ul><li>Adds, searches, and fixes shadcn/ui components</li><li>Styles and composes components and registries</li></ul> | On its own |
| `ui-ux-pro-max` | <ul><li>Searchable design database: styles, palettes, font pairings, UX rules</li><li>Used to plan and review interfaces</li></ul> | On its own |
| `no-use-effect` | <ul><li>Replaces direct `useEffect` in React</li><li>Uses derived state, event handlers, `useMemo`, or a data library instead</li></ul> | On its own |

</details>

<details>
<summary><b>🔌 Integrations</b> · <code>reflect-tickets</code> <code>reflect-new-ticket</code> <code>reflect-ideation</code> <code>reflect-newyear-goals</code></summary>
<br />

Skills wired to external tools and MCP servers. The `reflect-*` skills require a connected Reflect MCP server (`list_tickets`, `create_ticket`, `update_ticket`; `reflect-newyear-goals` uses the goal and habit tools instead).

| Skill | What it does | Used by |
| --- | --- | --- |
| `reflect-tickets` | <ul><li>Lists open Reflect tickets with hierarchical numbering (`2`, `2.1`)</li><li>Scores impact and effort, recommends what to tackle first</li><li>Starts work directly when you pick a number</li></ul> | On its own |
| `reflect-new-ticket` | <ul><li>Turns raw bugs, notes, screenshots, or a `spec.md` into structured Reflect tickets</li><li>Drafts and confirms title format before creating anything</li><li>Creates parent and child tickets in dependency order</li></ul> | On its own |
| `reflect-ideation` | <ul><li>Takes a raw idea to `docs/work/<slug>/spec.md` and Reflect tickets in one flow</li><li>Grills first if the idea is vague, stops for approval before creating tickets</li><li>Requires `grilling` and `to-spec`</li></ul> | On its own |
| `reflect-newyear-goals` | <ul><li>Interviews you one question at a time: the year, each goal, months, then habits</li><li>Writes goals and habits to Reflect only after you approve the recap</li><li>Also runs the monthly goal review</li></ul> | On its own |

</details>

## Documentation

| Document | Read it when |
| --- | --- |
| [Concepts](docs/concepts.md) | You want the mental model: commands, skills, and the work folder |
| [Repo setup](docs/setup.md) | You want to know what `/setup-airman` asks and writes |
| [Commands](#commands) | You want what each command does, and the skills it runs in order |
| [Skills](#skills) | You want to run one skill, or see what a command uses |
| [Tool guides](docs/harness/README.md) | You use Claude Code, Codex, Cursor, T3 Code, Antigravity, or Kiro |
| [Writing skills](docs/authoring.md) | You're adding or changing a skill |
| [Design decisions](docs/design.md) | You wonder why it works this way, or what's next |
| [Credits](docs/credits.md) | You want to know what came from Matt Pocock and poteto |

## Credits

Built on the work of **[Matt Pocock](https://github.com/mattpocock/skills)** and **[poteto](https://github.com/cursor/plugins/tree/main/pstack)**. Most skills are adapted from theirs, and each names its source. See [Credits](docs/credits.md).

## License

[Apache 2.0](LICENSE)

---

<div align="center">

<img src="assets/logo.svg" alt="Airman Mode logo" width="48" height="48" />

<sub>Airman Mode · <a href="#top">Back to top ↑</a></sub>

</div>
