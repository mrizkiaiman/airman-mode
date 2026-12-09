# Verify

The commands that prove a change works in this repo. Skills run these instead of guessing.

| Check | Command |
| --- | --- |
| Install | [e.g. `pnpm install`] |
| Test, all | [e.g. `pnpm test`] |
| Test, one file | [e.g. `pnpm test -- <path>`] |
| Typecheck | [e.g. `pnpm typecheck`, or `none`] |
| Lint | [e.g. `pnpm lint`, or `none`] |
| Run the app | [e.g. `pnpm dev`, serves http://localhost:3000] |
| End-to-end tests | [e.g. `pnpm test:e2e`, or `none`] |
| CI | [e.g. `.github/workflows/ci.yml` runs test, typecheck, and lint] |

## Real-world tests

How to run the app with realistic data, so the real-world test cases in a work folder can be repeated exactly.

| Item | Value |
| --- | --- |
| Real-world tests run by | [`agent` or `me`. The default for the last ticket of each work folder. The user can change it per feature.] |
| Reset and seed data | [e.g. `pnpm db:reset && pnpm db:seed`, or `none`] |
| Test accounts | [e.g. owner@acme.test and viewer@acme.test, password in `.env.example` as `SEED_PASSWORD`] |
| Required env vars | [Names only, never values, e.g. `DATABASE_URL`, `STRIPE_KEY`. Where to get them: `.env.example`] |
| Services | [e.g. `docker compose up -d` for Postgres and Redis, or `none`] |
| How an agent exercises the app | [e.g. open http://localhost:3000 in a browser tool and log in as owner; for the API, `curl` http://localhost:3000/api/...] |

## How to use these

- While working, run the single-file test and the typecheck often.
- Before each commit, run the full test suite, typecheck, and lint.
- When the change has a visible surface (a page, an endpoint, a CLI), also run the app and exercise it. A passing unit test shows one branch works. It doesn't show the feature works.
- An agent running real-world test cases follows "How an agent exercises the app" and reports what it saw on the running app, never a unit test name.
- "Inconclusive" counts as a failure. Report it instead of claiming the change is done.

## Gaps

[List each check above marked `none`, in one line each, or write "None".]
