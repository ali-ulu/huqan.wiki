# R3 outcome verification and repair contract

Design decisions for #2380 and #2381. Source baseline: `origin/main`
`5d486d374e1a8ef93b6e67b26f8a039032557e3e` (2026-09-25).
Runtime deliveries remain #2389 and #2391, with the common Experience
acceptance gate in #2372. This specification does not claim production wiring.

## Current source and the gap

`lib/experience/contract.js` separates `executionStatus`, `outcomeStatus` and
`learningEligibility`; `lib/experience/journal.js` records immutable events.
`lib/experience/verifier.js` is a pure evaluator with five verifier kinds and
tests, but `lib/module-reachability.js` marks it as having no production caller.
Its current independence test accepts **any one** different value among tool,
adapter and credentials. Different credentials through the same tool and
adapter can still share the failure being checked. Its proof flags are supplied
by the caller, so a positive pure-function result does not prove that a
separate observation happened. `lib/experience/repair.js` is likewise a pure
planner without a production executor. It treats absent/malformed budget data
as zero, which is suitable for a new hermetic plan but cannot be a recovery
rule for an existing run. Existing tests establish planner behavior, not
durable budget or real action approval.

## Phase 3: independent outcome verification (#2380)

### Authority and identities

An executor may emit an `execution_finished` event and its own status, but
cannot write an authoritative `verification` event. The verifier service must
read the immutable run manifest and authorized external/read-back evidence,
then append a verification event with its own identity, version, credential
scope, assessment time and input hashes. The journal checks sequence and
causality; the verifier checks domain claims. A journal append failure leaves
the outcome `unknown` and makes positive learning ineligible.

The verifier's own assessment is **evidence referenced by Experience**, not a
new Experience run. A second verifier can check it; that does not create an
infinite chain of verifiers. An evaluator identity must be distinct from the
executor identity, and the operator who can change verifier rules must be
recorded. A named function or an LLM response alone is not an independent
authority.

### Verifier taxonomy and claim strength

| Kind | Evidence and allowed conclusion |
| --- | --- |
| Observational | A separate read of the target state proves only the observed effect at a time, not that the executor caused it. |
| Differential | Bound before/after snapshots and a scoped expected delta support a change claim; unrelated writes or missing baseline make causation unknown. |
| Independent re-execution | Reproduces a deterministic read/result through a distinct implementation or authority; never replays a consequential write. |
| Third-party attestation | An authenticated external assertion proves that party made the assertion; HUQAN still checks scope, freshness and trusted key. |
| None/unavailable | Explicit `unknown`, with reason and cost; no positive eligibility. |

**Independence is a failure-mode test, not a string-difference test.** Each
verifier contract names the effect it checks, its source of truth, read method,
dependency chain, authority/credentials and known common-mode failures. To
claim an independent outcome, the evidence acquisition path must be different
from the execution path **at the source of truth or implementation boundary**,
and the claimed difference must be checked by the runtime. A different token
on the same API/backend alone is insufficient. Unknown paths, a verifier
using the executor's output as its sole evidence, or self-attestation produce
`unknown`. The verifier may share infrastructure only where the specific
claim cannot fail through that shared component; that exception must be named
and tested with a fault injection.

Every assessment binds `runId`, `attemptId`, `invocationId`, `actionDigest`,
claim, expected effect, evidence digest/reference, verifier identity and
contract version. Evidence must be fresh after execution and scoped to the
same workspace/target; a stale observation or different action cannot be
swapped in. `proofs.integrity/coverage/verification/provenance/permission`
are derived by the verifier from validated artifacts. A caller cannot assert
them with five booleans and thereby certify itself.

### Outcome resolution

- Executor success without independent assessment → `outcomeStatus: unknown`,
  `learningEligibility: ineligible`.
- Independent evidence agreeing with the specific effect, all five derived
  proofs valid, and no conflicting credible assessment → `verified`. Positive
  learning still requires execution `completed` and permission.
- Independently established failure of a permitted attempt → `failed` and
  `negative_example` only with a causal failure record. A policy refusal is
  a policy result, not a failed execution to repair or a positive example.
- Two credible assessments disagreeing → `outcomeStatus: unknown` and
  `learningEligibility: needs_review`; retain **both** assessments and their
  evidence, never choose the first. A conflict with the recorded effect also
  needs review.
- Integrity failure, missing scope, stale evidence, verifier outage, timeout
  or uncheckable independence → `unknown/ineligible`, with reason. A run may
  close with unknown outcome; it must not gain trust from that run.

An LLM may help interpret evidence, but an LLM-only assertion cannot establish
an LLM-independent outcome. Record `llmInvolved` transitively. When the claim
requires deterministic independent verification, require a non-LLM read-back
or attestation. If an LLM participates, report the narrower claim honestly;
do not advertise end-to-end LLM independence.

### Cost and refusal

The runtime has a configured verification deadline and per-run cost budget.
The verifier cannot extend the action's authorization or mutate its target.
Timeout/cancellation yields an explicit unknown event and does not make the
executor's success authoritative. A pilot must measure median/p99 verification
latency and the unknown rate by adapter before enabling positive learning.
The off/unsupported path is constant work: append a bounded `none` assessment
or mark the manifest unknown at close; never fabricate an observation.

### Acceptance cases for #2389

1. A real file/database action with separate read-back produces a bound
   verification event; deleting the read-back or its evidence digest removes
   positive eligibility.
2. Same API/backend with only a different credential, or a verifier reading
   the executor's response, fails the independence test. Inject a shared
   backend fault to falsify an apparent second opinion.
3. Swapping run, workspace, action, attempt, target or stale evidence is
   refused; executor-supplied proof booleans alone cannot create `verified`.
4. Disagreement retains both records and yields review. LLM-only assessment,
   timeout and unavailable adapter yield unknown. Verify actual journal
   append and the downstream learning-admission path, not only the pure API.

## Phase 5: bounded repair (#2381)

### Candidate rule and state

Only a classified **transient execution failure** may propose repair.
Policy block, missing authority, rejected input, detected contradiction,
permanent effect, unknown outcome or verified success cannot be repaired by
the loop. A verifier-confirmed failure may become a negative example even
when no repair is allowed. Classification records source event, failure code,
fingerprint, effect state and confidence; unknown classification refuses
automatic repair.

A repair is a **new action and new attempt** with a fresh `attemptId`,
`invocationId`, action digest and `action_proposed`/`policy_decided` events.
It carries a `causedByEventId` link to the failure and a `priorAttemptId`
reference; it never reuses the old approval. The ordinary action gate
re-evaluates current policy, task-scoped grants, impact budget, destination
and external-action guard. Only an action class normally allowed without
review can proceed without a human; a class requiring review or quorum waits
for fresh approval bound to the new digest. A denied repair stays denied.

### Budget, time and recovery

Proposed initial cap: at most three repair attempts per **original run**, with
backoff 1 s, 2 s, 4 s capped at 30 s. Repairs consume the existing run
iteration, wall-clock and impact budgets; no new run or process restart resets
them. The smallest remaining bound wins. The current pure planner may compute
a proposed `budgetAfter`, but the runtime must reserve and persist the attempt
atomically before dispatch, using a stable idempotency key. A crash after
reservation reconciles with the mutation/operation ledger before another
attempt; absence or corruption of persisted budget is `unknown` and blocks
repair, never zero. A failed or cancelled plan that never started has an
explicit reservation release event. Backoff uses a persisted due time and a
clock owned by the runtime; replay cannot shorten it.

At a bound, close the run as `failed` or `unknown` according to verification,
with a legible `repair_budget_exhausted`/`repair_deadline_exceeded` reason.
`run_closed` cannot show success solely because a retry plan was proposed.
No automatic recursive repair of a repair's policy refusal is allowed.

### Learning record

Each failed attempt keeps its own immutable cause, action class, policy
decision, verifier outcome and evidence references. A `negative_example`
requires verified failure evidence and permission; it is never minted from a
bare `failed` string. A later successful repair adds a new verified attempt
and does not rewrite the failed one. The procedure compiler receives a
bounded projection of both, with the cause and changed step, so it can learn
what failed without treating all retries as equivalent.

### Acceptance cases for #2391

1. A transient error yields a fresh gated action and approval; reuse of the
   original approval or digest is refused at the runtime boundary.
2. Policy refusal, contradiction, unknown or permanent failure yields no
   dispatch. A repair that changes action class or target gets a fresh policy
   decision.
3. Concurrent workers and crash/restart cannot exceed the persisted attempt,
   iteration, impact or deadline limit. Lost/malformed budget blocks repair.
4. Backoff survives restart; a deadline, gate refusal or exhausted budget
   produces a closed manifest with its actual outcome and reason.
5. A verified failed attempt remains an immutable negative example after a
   later verified success. Unverified failures do not enter learning.

## Delivery gates

The existing pure modules are foundations, not evidence of a live verifier or
repair loop. #2374 journal GREEN, #2378 runtime seams, #2388 adapter coverage,
#2399 recovery and #2400 shared read projection remain separate acceptance
units. #2375 needs measured real-run write/verification cost. Design issue
closure records this specification and its source-gap matrix; runtime issue
closure requires exact-SHA tests, mutation/fault cases, full CI and a real
workflow trace. No legacy Experience is backfilled from executor claims.

## Design status v0.1 — 2026-09-25

The Phase 3 and Phase 5 rules above are the v0.1 design decisions for #2380
and #2381. In particular, **three repair attempts per original run** and
**1 s, 2 s, 4 s backoff** are selected as the initial policy, not an
implementation claim. A later change needs an explicit policy revision and
tests; a restart cannot select a new allowance. A verifier that is unavailable,
over its configured deadline, or unable to prove an independent source of
truth produces `unknown` and no positive learning. The verifier deadline and
cost budget must be configured and measured for each pilot before production
admission; this specification does not present an unmeasured latency number
as an observed safe threshold. #2389 and #2391 remain the runtime delivery
and evidence gates after the design issues close.
