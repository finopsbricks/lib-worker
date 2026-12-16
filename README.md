# @fob/lib-worker

The worker framework for FinOpsBricks workers: the polling loop that takes tasks from the
orchestrator, the `defineStep()` API, orchestrator helpers to attach documents and files, and
watchers that trigger stations when they have work.

**Status:** maintenance only. The FinOpsBricks orchestrator was shut down on 2026-12-16. New
work runs on Assembly Line, with
[`@assemblyline/lib-factory`](https://github.com/assemblyline-sh/lib-factory).

## Install

Install from a release tag on GitHub:

```bash
npm install github:finopsbricks/lib-worker#v0.35.1
```

Set the orchestrator credentials and the worker location in `.env`. The variables are in
[`.env.example`](https://github.com/finopsbricks/lib-worker/blob/main/.env.example) and
[`docs/architecture/environment-variables.md`](https://github.com/finopsbricks/lib-worker/blob/main/docs/architecture/environment-variables.md).

## Example

The worker's entry point discovers its steps and starts the polling loop:

```javascript
import 'dotenv/config';
import { startWorker, createGetHandler, discoverSteps } from '@fob/lib-worker';

const definitions = await discoverSteps('./src/steps');
startWorker({ getHandler: createGetHandler(definitions) });
```

A step, in `src/steps/`:

```javascript
import { defineStep, attachDocument } from '@fob/lib-worker';
import { z } from 'zod';

export default defineStep({
  slug: 'EX1_fetch_data',
  name: 'Fetch data',
  inputSchema: z.object({ account_id: z.string() }),
  outputSchema: z.object({ row_count: z.number() }),
  async execute({ input, work_record, step }) {
    const data = await fetchSomething(input.account_id);
    await attachDocument(work_record.id, 'Raw data', JSON.stringify(data, null, 2), step.slug);
    return { row_count: data.length };
  },
});
```

## Docs

- Every export, grouped by area:
  [`src/index.js`](https://github.com/finopsbricks/lib-worker/blob/main/src/index.js)
- How the lib works inside:
  [`docs/architecture/`](https://github.com/finopsbricks/lib-worker/tree/main/docs/architecture)
- What changed in each release:
  [`CHANGELOG.md`](https://github.com/finopsbricks/lib-worker/blob/main/CHANGELOG.md)

## License

MIT
