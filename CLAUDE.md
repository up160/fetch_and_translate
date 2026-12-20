# SEÑAL // Feed Diario

Daily RSS reader: fetches English-language feeds, translates to Spanish (Spain) via the Claude API, publishes as a static site on GitHub Pages.

## How work is done

- Start with `docs/HANDOVER.md` for the current state and what's next. Update it in the same PR whenever the state changes, and before ending a session.
- Every piece of work is a GitHub issue, opened before any code. One branch and one pull request per issue, based on `main`. The PR body says `Closes #N`.
- **Claim before you start; other sessions may be working too.** Skip an issue with the `in progress` label or an open PR naming it. Otherwise add the label and comment "Claimed by <session> on <date>". `.github/workflows/issue-claims.yml` keeps the label in sync with open PRs.
- **Ideas board.** Anything the owner asks for that isn't being done now becomes an issue labelled `idea` straight away, with their words and context.
- Stay inside the issue's scope. Anything else found along the way becomes a new issue or a note in the PR, not extra code.
- Plan first for anything beyond a small fix: outline the change and get it agreed before writing code.
- Before opening a PR: `ruff check .` and `pytest` pass (CI runs the same). Grep the diff for each change the PR claims.
- The owner reviews and merges. Don't merge your own PRs, and don't run the Update feed workflow unless asked (it spends API credit).
- Don't leave work stranded on a branch: if a session ends mid-issue, push the branch, open a draft PR, and note where it stopped in the PR and in `docs/HANDOVER.md`.

## Architecture

- `fetch_and_translate.py` — the whole pipeline: fetch feeds → optional World Cup results → dedupe by id → reuse previous translations for unchanged items → translate the rest in chunks of 8 via the Claude Message Batches API (50% price; direct-call fallback) → write `feed.json`.
- `feeds.json` — feed sources config (category, name, url) + `max_items_per_feed`. Edit this to add/remove feeds, not the Python.
- `feed.json` — **generated output, committed by CI**. Never hand-edit; changes are overwritten on the next scheduled run.
- `index.html` — the entire frontend: single self-contained file (inline CSS + JS), loads `./feed.json` client-side, ES/EN toggle built in.
- `.github/workflows/update-feed.yml` — runs every 12h (06:23/18:23 UTC) + manual dispatch; commits `feed.json` only when it changed.
- `.github/workflows/ci.yml` — ruff + pytest on every PR/push to main. `tests/` covers the pure (no-network) pipeline logic.
- `index.html` is also a PWA (`manifest.webmanifest`, `sw.js`, `icon.svg`) — installable, works offline from the cached feed.

## Gotchas

- The workflow maps the repo secret `ANTHROPIC_SECRET_KEY` to the env var `ANTHROPIC_API_KEY` — the names intentionally differ. Don't "fix" this without changing the repo secret too.
- `FOOTBALL_API_KEY` is optional; World Cup results silently skip when unset. Nothing in the pipeline may raise on a missing/failed source — a dead feed must never break the daily build.
- The workflow's final "Alert if translation is broken" step turns the run red (after committing) when >80% of items are untranslated — that's how a dead key/empty credit balance surfaces. Don't remove it, and don't make the Python itself exit non-zero on translation failure.
- Translation model is pinned (`TRANSLATE_MODEL = "claude-haiku-4-5"`). Cost is the binding constraint on this project (a $5 balance should last months) — don't upgrade the model, add per-item calls, or bypass the Batches API without being asked.
- The translator falls back to English per item and does a targeted retry pass for items left untranslated. Terse proper-noun headlines legitimately stay identical to English — once a successful API call returns an item unchanged it's marked `es_confirmed` in feed.json and never re-sent.
- Reddit rate-limits (429 → empty feed); `fetch_feed` already retries once after a 6s sleep. YouTube/Substack/Reddit need the custom `USER_AGENT`.
- `feed.json` item IDs are md5 of the link — stable across runs. The pipeline relies on this twice: `dedupe_items` drops the same story surfacing from overlapping feeds, and the previous run's translations are reused for items whose id and English text are unchanged (unconfirmed English-identical items go back through the API; `es_confirmed` ones don't).

## Local dev

```bash
# System pip may fail building sgmllib3k (Debian setuptools bug) — use a venv:
python -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python .claude/skills/check-feeds/check_feeds.py   # fetch-only dry run, no API key needed
export ANTHROPIC_API_KEY=sk-ant-...                # only needed for full pipeline
.venv/bin/python fetch_and_translate.py
python -m http.server 8000                          # then open http://localhost:8000
```

In restricted remote sessions the egress proxy may 403 all feed hosts — the dry run then reports every feed dead. That's the sandbox, not the feeds; verify via a manual CI run instead.

Lint and unit tests (`pip install -r requirements-dev.txt`, then `ruff check .` and `pytest`) run in CI on every PR — keep them green. They cover the pure logic only; behavioral verification is still running the pipeline (or the fetch-only dry run) and eyeballing output.

## Conventions

- Python: stdlib + `feedparser` + `anthropic` only. No new dependencies without a strong reason.
- Frontend: everything stays in the single `index.html` — no build step, no frameworks, no external JS. It must work served as plain static files from GitHub Pages.
- Site copy/UI text is Spanish; code comments and commit messages are English.
- When adding a feed, update the README "Feeds Included" table too.

<!-- ai-engineering-system:standalone:start -->
@AGENTS.md

Use the project-native shared skills; both tools resolve the same pinned canonical procedures.
<!-- ai-engineering-system:standalone:end -->
