# ExperienceJournal rollback consistency

Source: `main` at `c7143edf5f4507feb793e9289e41bdee1f498664`, 2026-09-25.
Tracked as [#2894](https://github.com/ali-ulu/huqan/issues/2894). Related:
#2375 (write-cost gate), #2377 (journal), #2378 (runtime seams).

## Observed failure

`lib/experience/journal.js` calls `commitMemory()` **inside** the injected
`store.withTransaction()` callback. If the SQLite transaction rolls back after
the callback, `append()` returns `{ok:false, code:'persist_failed'}` but the
same journal instance reports the event in its manifest. The durable table
has no row. This violates the journal's documented fail-closed invariant and
would make a later decision based on that in-memory manifest disagree with
restarted state.

Reproduced with the actual `better-sqlite3` transaction and a forced rollback
after the callback:

```js
const Database = require('better-sqlite3');
const { createExperienceJournal } = require('./lib/experience/journal');
const db = new Database(':memory:');
const store = {
  db,
  withTransaction: fn => db.transaction(() => {
    fn();
    throw Error('forced rollback');
  })(),
};
const journal = createExperienceJournal({ store });
const result = journal.append({runId:'r', eventId:'e', type:'run_started'});
const rows = db.prepare('SELECT count(*) AS n FROM experience_journal').get().n;
console.log({ result, rows, manifest: journal.manifest('r') });
```

Observed: `result.code = persist_failed`, `rows = 0`, while
`manifest.eventCount = 1` and `manifest.head = 1`.

## Required repair and proof

Do not publish an event into the in-memory run/attempt/parent indexes until
the transaction has successfully committed. Preserve idempotency and
gapless sequence on retry. A test must force a rollback **after** the insert
callback, then assert failed append, zero durable rows, zero in-memory events,
and successful retry with sequence 1. Also test commit failure after a prior
valid event, concurrent appenders, restart, and a run-close rollback. The
fix should use the existing journal and store seam; no new persistence layer.

This is a correctness issue, not a performance measurement. #2375's real-run
latency/overhead evidence remains separately required.
