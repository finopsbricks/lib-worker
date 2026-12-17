# Issue: The docs name client workers, and describe a statements client the code no longer has

## Status: OPEN
## Priority: P3: the repo is public, so client worker names are visible to anyone; the stale notes cost a reader time but break nothing, and the lib is in maintenance only
## Project: platform
## App: lib-worker
## Role: sor-engineer

## Summary

Two kinds of drift in `docs/`, found while thinning the README.

1. **Client names in a public repo.** `docs/architecture/environment-variables.md:13` gives two
   client worker names as example values for `WORKER_LOCATION`. `docs/wip/consolidate-claude-cli.md:8`
   names a client worker, and `docs/wip/rename-txn-to-statements.md:113` holds a local path.
2. **A removed client still documented.** `.env.example:9-11` lists `FOB_STATEMENTS_API_*`, and
   `docs/architecture/statements-client.md` and `statements-auto-pagination.md` describe a
   statements client. `src/index.js` exports none, and no file in `src/` reads
   `FOB_STATEMENTS_API_*`. (`PASSTHROUGH_*` is still checked in `src/validate-env.js:22-25`, but
   `src/index.js` exports no passthrough client; check `passthrough-client.md` against it.)

## What We Hit

Found in the thin README rollout (engineering-standards
`principles/documentation/structure/thin-readme.md`), 2026-12-16, by grepping `src/` for each
variable the env note lists.

## Proposed Fix

Replace the client names with neutral examples (`acme`); move or delete the WIPs that name
clients. Delete the statements notes and variables, or point to where the client lives now, and
check `package-overview.md` and `passthrough-client.md` against `src/index.js`.
