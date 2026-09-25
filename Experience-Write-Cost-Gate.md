# Experience Core write-cost gate

Design-stage decision for #2375. Source baseline: `origin/main`
`5d486d374e1a8ef93b6e67b26f8a039032557e3e` (2026-09-25).
**This is the E0-c design deliverable, not the production measurement.** The
issue explicitly requires real integrated runs, storage write/fsync cost and
disabled-path evidence before production acceptance.

## Store and accounting boundary

`lib/experience/journal.js` injects the existing `storage.js` SQLite
transaction seam. The writer assigns a per-run sequence in the transaction;
the store commits an acknowledged row atomically. In-memory contract tests
do not measure disk durability. On this source baseline, `storage.js` calls
`applySqliteDurability(this.db, 'RESUMABLE')`: the shared policy sets WAL and
`synchronous=NORMAL`, explicitly **no fsync on every commit**. That policy was
chosen for resumable checkpoints, while Experience is proposed as an
immutable evidence source. The owner must decide whether acknowledged
Experience events need power-cut durability; if yes, the chosen connection or
write boundary must use the EVIDENCE/FULL class, and the cost must be measured
again. Do not treat a process-restart test as proof against power loss.
The benchmark must record actual SQLite `journal_mode`, `synchronous`,
filesystem, device, Node version, process architecture and storage
configuration. A changed SQLite mode invalidates the prior performance
result. Include hash computation, transaction waiting, commit/fsync when
present, and read-after-restart in the cost profile.

## Proposed initial engineering budget

These are targets to test, **not observed measurements**:

| Measure | Target and decision |
| --- | --- |
| Per-event acknowledged append | p99 ≤ 50 ms on the selected production-like store under the declared load |
| Added wall-clock per simple/10-step/repair run | median ≤ 15% and p99 ≤ 25% compared with the same run with Experience disabled |
| Event volume | Report median and p99 for each run class; no guessed fixed event count |
| Queue/wait | Maximum 100 pending appends per workspace, then reject new effectful work before it starts |
| Append deadline | 250 ms including queue wait; timeout refuses execution and records an operator-visible failure if possible |
| Disabled path | No journal construction, append, fsync or best-effort shadow write; measured overhead median ≤ 1% |

These values are conservative launch hypotheses. A production decision must
compare them with measured baseline distributions, hardware and load, then
record any changed limit in an owner-approved policy. Passing a synthetic
SQLite microbenchmark does not pass the real-run gate.

## Preliminary SQLite measurement (not a real run)

Observed 2026-09-25 on Windows / Node v22.22.0 at source
`c7143edf5f4507feb793e9289e41bdee1f498664`: actual
`createExperienceJournal({store})`, `better-sqlite3`, file-backed temporary
database, WAL, one transaction per append, 500 sequential events in each of
three fresh databases per mode. Each timing includes journal validation/hash,
transaction and acknowledgment; it does not include agent execution,
concurrency, full `HuqanStorage`, queueing or power-cut testing.

| SQLite mode | Three run medians (ms/event) | Three run p99s (ms/event) |
| --- | --- | --- |
| `synchronous=NORMAL` (current `storage.js` class) | 0.1743, 0.1879, 0.1682 | 0.8633, 1.2246, 0.6246 |
| `synchronous=FULL` (evidence-class comparison) | 0.6292, 0.6256, 0.7667 | 1.3410, 1.3064, 1.5086 |

This narrow measurement makes the durability choice measurable, but it cannot
answer #2375's median/p99 events per **real run**, added run wall-clock,
saturation behavior or disabled-path cost. Those remain open.

## Measurement protocol

1. On the chosen store, instrument monotonic timings for queue wait,
   canonicalization/hash, transaction open, insert, commit and acknowledgment.
   State whether fsync is included by the selected mode. Avoid sending raw
   event payloads to telemetry.
2. Run the same seeded workload with Experience enabled and disabled:
   simple action, ten-step action chain, and a chain with at least two repair
   attempts. Include successful and rejected actions, because denial should
   not force a fake execution event.
3. Run at idle, normal concurrency and saturation. Report sample size,
   median/p95/p99 events per run, per-event latency, total wall-clock and
   overhead percentage. Record CPU, disk I/O and database busy time.
4. At the queue ceiling, refuse new effectful work before side effects.
   Existing accepted work drains in order. A failed/late append is fail
   closed; no automatic downgrade to best-effort observability. Distinguish
   an unacknowledged append from an acknowledged event after process kill.
5. Kill during transaction, after commit before acknowledgment, and between
   execution and append. Restart and compare journal, operation ledger and
   manifest. Idempotent replay must not duplicate an effect or an event.
6. Repeat after process restart and after a mixed read/write workload. Publish
   raw aggregate measurements and exact SHA/configuration with the issue.

## Gate tests implied by the budget

- A deterministic fake store above the 250 ms deadline refuses the next
  effectful dispatch; it cannot yield a successful run with a missing event.
- Concurrent appenders at the pending limit do not reorder per-run sequence
  or exceed the bounded queue. A saturated store reports backpressure, not a
  silent dropped event.
- An append failure and a crash at every write point leave a recoverable,
  explicitly incomplete run; the operation ledger still decides effect replay.
- The disabled path performs no journal write. Compare the actual runtime
  path, not only the constructor or a mocked method.
- A performance gate fails when the declared measured budget is exceeded on
  the controlled CI benchmark host; production acceptance also needs the
  real-run result and a measured baseline. Never label a noisy host failure
  as a product regression without rerunning under the declared profile.

The production part of #2375 remains open until these measurements and tests
exist on the actual #2378 runtime path. This plan removes the budget/ceiling
ambiguity without laundering a target into a measured result.

## Reconciliation with merged #2893 — 2026-09-25

PR #2893 added `lib/experience/write-cost-budget.js` and its test to main.
Its design-stage **sample** ceiling is 5 ms median append, 4 KiB median event,
and 2000 events per run. The evaluator is a pure function; it has no
production caller. Its `REFUSE` result is not a runtime refusal, timeout,
queue, or backpressure mechanism. The 2000-event ceiling is not a measured
p99 run count. #2893's measurements (Node 24.21.0, three runs of 2000
sequential appends) reported median 0.082 ms for RESUMABLE and 1.303 ms for
EVIDENCE; they do not supersede the p99 SQLite samples above because the
method and statistic differ.

The proposed 50 ms event p99 and 15%/25% run-overhead limits above are
**production acceptance hypotheses**, not the same gate as #2893's 5 ms
design-stage median check. No production run can be admitted or refused by
either number until #2378 wires the measurements and a separately tested
enforcement point. For a synchronous writer, saturation blocks the caller;
the previously proposed 100-item queue and 250 ms append deadline are not
implemented and are withdrawn as current behavior claims. A deadline requires
a concrete interruptible write boundary; adding a timer around synchronous
`better-sqlite3` would not enforce it.

Durability decision for production acceptance: an acknowledged immutable
Experience event must use the repository's EVIDENCE/FULL class, or an
equivalent independently demonstrated power-cut-durable boundary. The current
shared `storage.js` connection remains RESUMABLE/NORMAL and therefore cannot
support that claim by itself. A dedicated evidence writer/connection is the
preferred implementation seam so unrelated resumable state is not silently
upgraded; it must preserve transaction ordering and rollback consistency.
This is a design contract, not a claim that the current writer provides
power-cut durability. Re-measure p99 append and integrated run overhead on
the selected boundary before production acceptance.
