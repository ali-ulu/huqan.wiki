# Bounded contexts: #2446 source decision record

Observed against `ali-ulu/huqan` `main` at
`c7143edf5f4507feb793e9289e41bdee1f498664` on 2026-09-25.
This is a candidate ownership map and a gate status report, not completion
of #2446. Live source and CI outrank this Wiki page.

## Re-measured entry conditions

- #2117 canonical KernelV1/KernelV2 contract: GitHub issue **closed**.
- `node scripts/check-module-boundary.js`: **0 recorded cross-module private
  calls in 0 files**, exit 0. The 48-call / 18-file count in #2446 is a
  historical baseline, not current debt.
- `node scripts/check-layers.js`: directions hold across **983 source files**,
  with **3 recorded exceptions**, exit 0. This is a layer result, not a
  bounded-context ownership result.
- #2373 maps eight record surfaces. Trust receipts/provenance and
  Observability telemetry stay distinct; Experience cannot become a ninth
  parallel authority.
- The required storage-portability scope note is now recorded in #2115
  (comment 5839289299). It includes Graph JSON, SQLite and Rust behind
  GraphStorePort; Memory JSON/SQLite behind a separate MemoryStorePort; and
  leaves `storage.js` operational rows outside both. Implementation is
  tracked by #2906 and is not yet present.

## Candidate map from source and callers

The table uses direct imports from the committed architecture dependency graph
and module responsibilities from live source. It intentionally names seams
that do not yet fit a single one of the five domain contexts.

| Existing module(s) | Candidate owner | Source/caller evidence and unresolved edge |
| --- | --- | --- |
| `graph.js`, `causalSimulator.js`, `dream.js`, `lib/conflict-detector.js`, `lib/dream-experiment-loop.js` | Knowledge | `causalSimulator.js` imports `graph.js`; dream and conflict operations act on graph/claims. `graph.js` also imports `lib/audit-query.js`, a Trust/Audit edge that needs a public port. |
| `kernel.js`, `kernel.v2.js`, `lib/learn-use-case.js`, `lib/verify.js`, `lib/verify-numeric-text.js` | Disputed: Knowledge orchestration versus Trust verification | `kernel.v2.js` imports `kernel.js`; `kernel.js` imports both `graph.js` and `lib/verify.js`. Separate orchestration from claim verification before assigning each file. Do not choose by filename. |
| `lib/memory-store.js`, `backupRestore.js`, `plugins/repo-memory.js` | Memory | `kernel.js` imports `lib/memory-store.js`; the store delegates reads/writes to memory modules. Backup and plugin surfaces need their storage and transport responsibilities checked before a move. |
| `storage.js` | Disputed: Memory store versus shared operational store | Callers include `agentRuntime.js`, HTTP approval runtime and MCP approval factory. Its approval/run rows make a blanket Memory assignment questionable; define a port split from caller evidence first. |
| `lib/receipt/receipt-read-index.js`, `lib/external-action-receipt.js`, `lib/atp-conformance.js`, `lib/huqan-package-format.js` | Trust | Receipt read index imports canonical receipt, chain and export modules and is called by CLI, HTTP, MCP and Workbench readers. Portable evidence ownership stays in Trust; transport callers use a public read contract. |
| `lib/memory-admission-gate.js` | Trust, with Knowledge/Memory ports | Called by learn admission; imports risk and approval schema. It decides admission and must not traverse graph internals or directly own memory persistence. |
| `agent.v3.js`, `workflow-agent.js`, `finalizer.js`, `lib/a2a/exchange-route.js`, `lib/automation-safety-gate/automation-operation-classifier.js`, `lib/risk-classify.js`, `sandboxRunner.js` | AgentAction | Agent orchestration calls budget/finalization and action gates; A2A exchange imports firewall and receipt chain. The route and runner also contain transport/process adapters, to be split or owned at a composition boundary rather than reclassified by path. |
| `lib/github-connector.js` | AgentAction adapter candidate | External action capability, but verify callers and side-effect authority before assigning it to the domain. |
| `lib/http/workflow-data-routes.js`, `cli.js`, `plugin.js`, `plugins/company-brain.js` | Unresolved: transport/composition | HTTP route imports workflow, preview, approval and policy modules. These files are neither Knowledge nor Trust nor Memory nor Observability simply because they call them. Forcing them into AgentAction would hide a cross-context host. |
| `lib/gate-telemetry.js`, `lib/observability/*` | Observability | Telemetry is best-effort; #2373 keeps it distinct from durable Trust/Experience records. No authoritative admission or mutation state belongs here. |
| `rustGraph.js`, `huqan-core/*`, `lib/rust-graph-fallback-factory.js` | Knowledge backend adapter | `rustGraph.js` spawns the native `huqan-core` process and falls back to `graph.js`. Its public graph port belongs to Knowledge; process transport details remain an adapter. No separate memory authority is inferred from the binary name. |

## Exact design conflict to resolve

#2446 names five **domain** contexts and requires each in-scope file to have
exactly one owner. The current architecture also has entrypoints, HTTP/MCP
routes, process adapters, storage shared by approvals and runs, and low-level
shared helpers. Assigning these to a domain by file prefix would manufacture
ownership and produce false cross-context violations.

Proposed contract: retain the five domain contexts, but distinguish
`ownerContext` from `hostingLayer`. A domain module has exactly one of the
five `ownerContext` values. Entrypoint/composition and generic infrastructure
modules have one explicit **Host/Platform owner** and may only call published
domain ports. They cannot contain domain decisions. The ownership manifest
must list them explicitly, not omit them. This is a proposed amendment to
#2446's five-context wording and needs an explicit issue decision before the
gate treats Host/Platform as valid.

## Gate design after the ownership decision

Use one committed manifest with file, owner, public port, evidence SHA and
dated exception, rather than directory inference. `check:module-boundary`
then validates both the existing zero-private-call invariant and imports
across owner contexts. New/unassigned files fail. A domain implementation
cannot import another context's storage or private file; it imports that
context's published port. Host adapters can depend on several public ports
but cannot reverse-call into domain. The existing layer and cycle gates stay
independent; passing them never substitutes for this context gate.

The next map pass must enumerate **all** in-scope files from the current
source list, resolve disputed rows from callers and write the manifest before
any move. A source-only map or this candidate table cannot close #2446.

## Design decision v0.1 — 2026-09-25

The five named contexts remain the complete set of **domain** owners. Add one
explicit `Platform` owner for entrypoints, composition roots, transport
adapters, and generic infrastructure. `Platform` is not a sixth domain and may
not decide Knowledge, Trust, AgentAction, Memory, or Observability policy.
Every in-scope file has exactly one owner, including Platform files; no
implicit `shared` or unassigned bucket is permitted.

The ownership manifest is an exhaustive, committed file list generated from
the same source inventory as the architecture gates. Each row records owner,
why that owner is correct from source/callers, and any published port it
imports or exports. A file added without a row fails the gate. A cross-owner
import may target only an explicitly published port of the target owner;
imports of its store, transaction, in-memory state, or private implementation
fail. Platform may compose several ports, but domain code may not import a
Platform entrypoint. Exceptions must name an import edge, owner, reason, and
expiry; there is no blanket directory exemption.

This resolves the Host/Platform naming question for the map and gate design.
It does **not** assign the disputed modules in the candidate table, publish
the exhaustive map, or satisfy #2446 acceptance. Those remain source/caller
decisions and an implementation gate; the existing five-context issue wording
must be read as five domain contexts plus this explicit non-domain owner.

The storage-portability entry condition is now satisfied by the written scope
decision above, but #2115 requires Phase 1 and Phase 2 to be substantially
through before the bounded-context gate starts. #2378 has since merged in
#2905; Phase 1 still has open write-cost and other acceptance work, while the
Graph/Memory ports are tracked by #2906. #2446 remains an implementation
epic, not an immediate permission to skip those dependencies.
