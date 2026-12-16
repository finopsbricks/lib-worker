# Temp File Storage

Documents are written locally before upload to orchestrator.

## Structure

`src/workerPaths.js` fixes two folders under `temp/`, relative to `process.cwd()`. Each
helper creates its folder on first use.

```
temp/
├── stations/{station}/{bin}/       # bin(station, bin): input, doing, output, done, failed
└── work_records/{work_record_id}/  # workRecordDir(id), workRecordFile(id, name)
    ├── 1_Fetch_Statement.md
    ├── 2_Balance_Check.md
    └── report.md
```

## Cleanup

`clearTemp(work_record_id)` removes `temp/work_records/{work_record_id}/` after processing.

```javascript
import { clearTemp } from '@fob/lib-worker';

await clearTemp(work_record_id);
```

**Development mode** (`NODE_ENV=development`): Cleanup is skipped for debugging.

## Why Local Storage

- Enables debugging during development
- Allows inspection of generated documents
- Provides retry capability if upload fails

## Related Notes

- [attach-document.md](/docs/architecture/attach-document.md)
- [attach-report.md](/docs/architecture/attach-report.md)
- [station-watchers.md](/docs/architecture/station-watchers.md): the watchers read the station bins
