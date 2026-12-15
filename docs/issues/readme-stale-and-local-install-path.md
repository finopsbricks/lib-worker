# Issue: The README names bundled steps that are gone, a wrong `ORCHESTRATOR_URL` default and a local install path

## Status: OPEN
## Priority: P3: a public README with three wrong lines
## Bet: none
## App: lib-worker
## Role: sor-engineer

## Summary

`README.md:3` says it bundles conveyor and PDF steps; only `move_files` is bundled. `:18` gives the `ORCHESTRATOR_URL` default as 4005; the code's is 3000. `:9` installs from a relative `file:` path into a local folder layout. The README thin pass skipped this repo: `docs/reports/wip-review.md` is untracked.

## What We Hit

Found in the thin README rollout (the rule: engineering-standards `principles/documentation/structure/thin-readme.md`), 2026-12-16, by the session that thinned this repo's README.

- **README:** `:3`, `:9`, `:18`.
- **Code:** `src/steps/` holds only `move_files.js`; `src/worker.js:36,111,145,184` and `src/validate-env.js:38` default to `http://localhost:3000`.

## Why It Matters

It is the package's npm and GitHub front page.

## Proposed Fix

Fix the three lines when the README is thinned (commit or delete the untracked report first).
