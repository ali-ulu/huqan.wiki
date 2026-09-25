# R3 Phase 2 adapter observation contract

Design deliverable for #2379; runtime delivery remains #2388. Source baseline:
`origin/main` `5d486d374e1a8ef93b6e67b26f8a039032557e3e` (2026-09-25).
This contract describes what a pilot must observe. It does not assert that
those adapters currently feed a production Experience journal.

## Common envelope and authority

At `run_started`, record an adapter manifest for each class: `installed`,
`active`, `required`, adapter name/version, permitted action classes and an
explicit `unsupported` reason. The manifest is immutable for that run; a
later adapter activation starts a new run or a versioned amendment event
before any action uses it. A missing required adapter makes positive learning
ineligible. An unmeasured effect remains `unknown`, never `no effect`.

Every observed action binds the same `workspaceId`, `runId`, `attemptId`,
`invocationId`, `actionDigest`, `policyDecisionId` and `eventId`. External
receipt/operation IDs and hashes are references, not replacements for the
Experience event. Event sequence and `causedByEventId` establish order and
causality. An adapter cannot mint a verifier verdict from executor output.
The [verifier design](R3-Outcome-Verification-and-Repair)
governs independent read-back and learning admission.

The canonical event path for an effect is `action_proposed` →
`policy_decided` → `execution_started` → `execution_finished` or `failure` →
`verification` if performed → `run_closed`. A denied action has a policy
decision and no execution-start event. A timeout has an explicit uncertain
effect state; it cannot be recorded as a clean failure with no side effect.
Unsupported optional adapters produce manifest evidence and no synthetic
invocation events.

## Event and evidence matrix

`M` means mandatory for an executed pilot action of that class, `C` means
conditional on the effect or available read-back, and `U` means unsupported
until a real adapter is wired. The common proposed/policy/start/finish/failure
events are `M` for every active class and are omitted after a policy refusal.

| Class | Invocation evidence (`M`) | Outcome evidence (`C`) | Refusal and unknown boundary |
| --- | --- | --- | --- |
| Tool | Tool identity/version, bounded input digest, invocation ID, policy and tool receipt reference | Independent read of the tool's claimed effect, or signed third-party status | Tool return value is executor evidence only. Unknown tool identity or missing receipt blocks positive learning. |
| Browser | Origin, navigation/action type, session identity, DOM/screenshot hash where authorized | Fresh page/state read through an independently scoped observer | A rendered page or click acknowledgement alone is not external-state proof. Cross-origin change needs its own authorization. |
| Terminal | Executable/argv digest, working directory, process ID, exit state and bounded stdout/stderr digests | Read-back of changed files or target state by a separate path | Exit code 0 is execution status. Spawn failure, timeout and unknown child state are distinct. |
| Filesystem | Canonical target identity, operation, before hash/absence and after hash where readable | Separate stat/read plus expected delta, respecting symlinks and workspace boundary | A missing before/after read is unknown; never claim no effect from an exception. |
| Network | Method, destination identity, request digest, response status/digest and transport receipt | Independently authenticated server read-back or attestation where available | HTTP success is a response, not proof of durable remote effect. Unbounded redirects or unknown destination refuse admission. |
| Memory | Mutation operation ID, provenance/admission receipt hash and journal outcome | Independent graph/store read under the same workspace plus expected node/edge delta | Mutation journal decides replay; Experience records history. A pending write is not verified learning. |
| A2A | Parent/child run and receipt IDs, delegation scope, receiver identity, ceiling and exchange status | Child's own independently verified result, bound to parent request | Receiver self-report cannot become parent verification. Unknown receiver or broken chain blocks positive learning. |
| External outcome | Named external source, claim, observation time, authority and evidence hash | Trusted attestation or independent observation contract | No local adapter can infer an external outcome from intent or executor completion. Unsupported source is explicit `U`. |

An adapter can be `C` for read-back and still be required for invocation
coverage. Where verification is impossible, append a bounded `none`/unknown
assessment, not a fabricated read. Outputs are stored as bounded hashes and
access-controlled references; raw secrets do not enter Experience payloads.

## Pilot profile and coverage rule

The first pilot is a workspace-scoped file/text replacement action. Its
required adapter set is terminal **or** tool (whichever actually invokes the
operation), filesystem read-back, policy decision, Experience journal and
independent verifier. The manifest names the chosen invocation adapter; it
does not mark both active to inflate coverage. Memory, browser, network,
A2A and external outcome are declared unsupported or optional for that run.
The pilot may close with `unknown`, but cannot generate a positive procedure
unless the required invocation and independent filesystem read-back are
complete and bound to the same action.

Coverage is measured by eligible executed invocations, not raw event count:

`coverage = invocations with complete required evidence / executed invocations`.

Report denominator, missing adapter/event reasons and unknown effects by
class. A zero denominator is `not measured`, not 100%. Policy refusals are
reported separately and cannot improve coverage. A retry is a new attempt
with its own denominator entry. The read model and CLI/HTTP/MCP views must
show the same manifest and coverage projection for one run.

## Acceptance cases for #2388

1. A real pilot run has one correlation chain from policy through invocation,
   receipt and read-back; compare exact IDs and hashes in the closed manifest.
2. Remove a required adapter, invocation event or evidence reference: the
   run closes as incomplete/unknown and positive learning is refused.
3. Inject execution timeout after a possible side effect: effect status stays
   unknown until separate reconciliation, and no duplicate mutation is
   authorized by the Experience record.
4. Check each class with a supported and an unsupported fixture. Unsupported
   classes produce only manifest entries, never fake action or outcome events.
5. Kill the process between append and effect, and between effect and append;
   reconcile against the operation ledger and preserve incomplete history.
6. Run the actual adapter path, journal durability test and read projection;
   pure contract tests alone do not close this implementation issue.

Production admission still requires #2374 E0 GREEN, #2378 runtime seams,
#2399 recovery, #2400 shared projection and #2375 measured write cost. This
design closes only the ambiguity in the Phase 2 adapter contract.
