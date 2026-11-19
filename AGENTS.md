# AGENTS.md

Guidance for coding agents working in this repo. Read `ARCHITECTURE.md` for how the system
works and why; `README.md` for setup and deployment.

## What this is

A chat app where historical Jewish sages answer modern questions, grounded in texts fetched
live from Sefaria. Express 5 + `@anthropic-ai/sdk` on Node ≥ 20 (ESM), vanilla JS frontend, no
build step, no database. Deployed to Vercel (zero-config Express).

## Commands

```bash
npm install
npm start            # http://localhost:3000 (needs ANTHROPIC_API_KEY in .env for real answers)
npm run dev          # auto-restart
npm test             # node:test, no network or API key needed
npm run lint
npm run format       # or format:check
```

Before pushing, run `npm run lint && npm run format:check && npm test`. CI runs exactly these
on Node 20 and 22.

## Map

- `server.js`: `createApp(deps)` (injectable for tests), routes, SSE, `export default app`
- `lib/agent.js`: the model ⇄ tools loop (model, effort, fallback, turn limit)
- `lib/sefaria.js`: tool definitions + Sefaria API calls (timeouts, cache)
- `lib/validate.js`, `lib/rateLimit.js`, `lib/cache.js`: request caps, per-IP limits, TTL cache
- `sages.js`: personas, `mention` labels/aliases, `buildSystemPrompt`
- `public/app.js`: the whole client (SSE parsing, markdown, @-mentions, localStorage)
- `test/`: one test file per module plus `server.test.js`; fakes in `test/helpers.js`

## Rules and gotchas

- **SSE contract** (`text`, `tool`, `sources`, `error`, `done`) is shared by `server.js`/
  `lib/agent.js` and `public/app.js`; change both sides together.
- **Model API:** before changing anything in `lib/agent.js`, check current Claude API docs (use the
  `claude-api` skill). On `claude-sonnet-5-5`, do **not** send `thinking` (disabled is a 400),
  don't use forced `tool_choice` `any`/`tool` (400; `none` is fine), and always echo the full
  assistant `content` back on tool turns. The fallback beta header must match the
  `fallbacks: "default"` form.
- **Never let a request end silently.** Every path ends in `done` or an `error` event.
- **Keep it stateless.** No server-side session state; anything in memory (cache, rate limits)
  is per instance on Vercel and must be treated as best effort.
- **Adding a sage:** add one entry to `SAGES` in `sages.js` with a unique `id` and a `mention`.
  No frontend change is needed. Add/adjust tests if behavior changes.
- **Frontend safety:** markdown rendering escapes first; only http(s) links. Wrap every
  `localStorage` access in try/catch.
- **Tests must not hit the network.** Stub `fetch` / inject a fake client like the existing tests.
- `public/*.html` and `public/*.css` are intentionally excluded from Prettier (hand-aligned).
- Sefaria's `search-wrapper/es8` endpoint is undocumented; if search breaks, suspect it first
  and compare with what `Sefaria/sefaria-mcp` calls.
- There is no automated live test. After changing the model, the prompt, or the tools, verify
  with a real key and a few questions (see "Verifying live" below).
- Don't commit `.env` or put keys in code; Vercel holds `ANTHROPIC_API_KEY`.

## Before you start: preflight

Before work that needs a real model call, a deploy, or GitHub, check the prerequisites and
report gaps up front instead of finding them halfway through:

- `ANTHROPIC_API_KEY` is set in `.env` (check the name exists; never print the value). Without
  it the server starts but cannot answer.
- `gh auth status` and `vercel whoami` succeed if the task opens a PR or touches the deployment.
- Sefaria is reachable (`curl -sI https://www.sefaria.org/api/texts/Genesis.1.1`) before blaming
  the code for empty sources.

## Pull requests and merging

- Work on a branch (`claude/<slug>` or `codex/<slug>`), never directly on `main`. Before every
  commit, run `git branch --show-current` and confirm it is still your branch; another session
  sharing the checkout can switch it under you. If it changed, stop and say so.
- **Never merge a PR or enable auto-merge unless the owner has said to merge that PR in the
  current exchange.** Opening a PR, pushing to it and reporting CI are fine. An earlier approval,
  green CI, or "looks good" is not a merge instruction.
- Don't merge, or recommend merging, while CI is red or still running.
- When reviewing, back every serious finding with a reproduction, a failing test or command
  output; label anything unproven as _suspected_. Post findings to GitHub only when asked, as one
  summary comment.

## Verifying live

- Production rate limiting is a **Vercel Firewall rule on `/api/ask`: 10 requests per 600 s per
  IP**. The in-memory limiter in `lib/rateLimit.js` is only a per-instance backstop. Live testing
  against production burns that budget fast; a 429 after a handful of questions is the firewall,
  not a bug. Prefer testing locally with `npm start` and a real key, and keep production checks
  to two or three questions.
- The team is on the Hobby plan: `vercel firewall overview` fails with a 402. Use
  `vercel firewall rules ls` to see the rule.
- A good live check: one question to the default `beit-midrash` and one `@`-mentioning a single
  sage, and confirm each streams text, shows tool calls, ends with `sources` and `done`, and the
  cited Sefaria links open.
