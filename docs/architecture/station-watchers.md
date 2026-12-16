# Watchers Trigger a Station Only When It Has Work

Two watchers trigger `watch_enabled` stations from inside the worker, so a station runs when
work arrives instead of on a blind cron. Each one runs a station only when it has work and no
run of that station is in flight. Start them next to `startWorker()`: both loops run in the
same process.

## The Bin-Watcher Serves Conveyors

`startBinWatcher()` (`src/bin-watcher.js`) reads the watch-list once from the worker's
`.orchestrator/` station files. Every 10 s it triggers a conveyor station when either bin holds
a workpiece:

- the station's own `input` bin (a backlog a previous run did not finish);
- its upstream `source_bin`, which the station's `move_files` step 0 pulls from.

"Holds a workpiece" is `listWorkpieces()`, the same test `move_files` uses. So the watcher never
triggers a run on something the conveyor leaves behind.

At start it warns once about each station that nothing triggers: a conveyor, or a line-head
that feeds one, with neither `schedule_enabled` nor `watch_enabled`.

## The Intake Watcher Serves Line-Heads

`startIntakeWatcher()` (`src/intake-watcher.js`) watches the `watch_path` in a line-head's
step 0 config: a folder or a file it drains. Every 10 s it triggers the line-head when that
path holds work:

- a file larger than 0 bytes;
- a folder with an entry whose name does not start with `.`.

A relative `watch_path` resolves against the worker root. A missing path logs a warning at
start and counts as no work. The watcher polls, because `fs.watch` is unreliable on macOS and
in iCloud folders.

`startBinWatcher()` starts the intake watcher too. Call `startIntakeWatcher()` yourself only
when the worker does not use the bin-watcher.

## Errors Stay With One Station

An error on one station is logged and skipped; the other stations are still checked. Both
watchers trigger by station id through `src/utils/bin-watch-trigger.js`.

## Related Notes

- [temp-file-storage.md](/docs/architecture/temp-file-storage.md): where the station bins are
- [polling-loop.md](/docs/architecture/polling-loop.md)
