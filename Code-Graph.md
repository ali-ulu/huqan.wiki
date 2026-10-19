# HUQAN Code Graph

HUQAN's own architecture is indexed with **Graphify** — a local, deterministic
AST knowledge graph. This page records one generated snapshot of the repository
graph, so the structure is visible without rebuilding it locally.

## Snapshot

| Field | Value |
| --- | --- |
| Generated | 2026-10-19 |
| Built from commit | `d486167c` (`fix(AB8): flag any producer piped into an interpreter, not just curl/wget` (#4072), #4094) |
| Corpus | 3,876 files · ~3,087,290 words |
| Nodes | **39,579** |
| Edges | **77,298** |
| Communities | **1,355** (1,276 shown, 79 thin omitted) |
| Extraction mix | 91% EXTRACTED · 9% INFERRED (7,156 INFERRED edges, avg confidence 0.87) |
| Token cost | 0 input · 0 output (AST-only pass) |
| Tool | `graphifyy` 0.9.92, `graphify update .` |

This is an AST-only pass: no model API is called and nothing is sent anywhere.
The graph is derived purely from the working tree at that commit.

## Node mix

| Kind | Nodes |
| --- | --- |
| code | 31,785 |
| document | 6,383 |
| concept | 1,389 |
| rationale | 22 |

## Edge relations

| Relation | Edges |
| --- | --- |
| contains | 29,203 |
| calls | 14,533 |
| imports_from | 13,339 |
| imports | 12,040 |
| indirect_call | 5,385 |
| references | 1,953 |
| method | 665 |
| cites | 151 |
| rationale_for | 22 |
| dynamic_import | 7 |

## God nodes (most connected)

The hubs the graph routes through most. Edge count in parentheses.

1. `isPlainObject()` — 444
2. `Dosya bazlı karar defteri` — 173
3. `normalizeWorkspaceId()` — 146
4. `readCompatibleEnvironmentVariable()` — 111
5. `normalizeText()` — 99
6. `review()` — 87
7. `isolatedKernelOptions()` — 86
8. `scripts` — 83
9. `buildCanonicalReceiptPayload()` — 81
10. `allow()` — 68
11. `createServer()` — 62
12. `Graph` — 59
13. `evaluateExternalAction()` — 59
14. `applyDerivation()` — 58
15. `stableStringify()` — 55
16. `contentHash()` — 51
17. `createCliCommandHandlers()` — 50
18. `atom()` — 46
19. `createObservabilityService()` — 45
20. `runCliArgv()` — 45

Read these as architectural seams, not as an importance ranking:
`normalizeWorkspaceId()` and `normalizeText()` are exactly the shared helpers
that the single-definition ratchet tracks, and `isPlainObject()` /
`stableStringify()` / `contentHash()` sit under the canonical-JSON and receipt
paths.

## Largest communities

| Community | Nodes | Label |
| --- | --- | --- |
| 0 | 274 | ref_node_test |
| 1 | 249 | graph-surface-source.js |
| 2 | 202 | ref_node_child_process |
| 3 | 201 | arithmetic-synthesis.js |
| 4 | 173 | project-programs.js |
| 5 | 169 | ref_node_os |
| 6 | 165 | mcp-approval-decision-handler.js |
| 7 | 157 | cdp-browser.js |
| 8 | 155 | receipt-trust-root-4-migration-compatibility.test.js |
| 9 | 154 | canonical-receipt.js |
| 10 | 151 | isolatedKernelOptions |
| 11 | 150 | coder-routing-runtime.js |
| 12 | 150 | createServer |
| 13 | 142 | external-action-gate-install.js |
| 14 | 140 | cognitive-lab-contradiction-report.js |

## Files contributing the most nodes

| Nodes | Source |
| --- | --- |
| 1,233 | (repo root — unlabeled) |
| 136 | `docs/archive/v0.8-review/AXIOM-v0.8-Review-Bug-Raporu.md` |
| 128 | `package.json` |
| 83 | `kernel.d.ts` |
| 59 | `docs/HUQAN_V1_V5_CHECKPOINTS.md` |
| 53 | `docs/archive/strategy-2026/PROJECT_BRIEF_STRATEGIC_PATHS.md` |
| 53 | `CHANGELOG.md` |
| 52 | `kernel.js` |
| 47 | `graph.js` |
| 44 | `lib/graph-read-methods.js` |
| 42 | `cli.js` |
| 41 | `lib/memory-store-read-methods.js` |

## How HUQAN uses this graph

The repository makes the graph a **precondition**, not an optional tool:

- `AGENTS.md` §00.2 — before the first code question, build the graph with
  `graphify update .` (AST-only, no API cost), then `graphify query "<q>"`
  before the first grep or source read. An absent graph is a reason to build
  it, not to skip it (`GRAPHIFY-001`).
- `docs/agent-canon.md` → **Graphify Knowledge Graph** (`GRAPHIFY-001`): read
  `graphify-out/GRAPH_REPORT.md` for god nodes and community structure; if
  `graphify-out/wiki/index.md` exists, navigate it instead of reading raw
  files; run `graphify update .` after modifying code.
- `graphify-out/` is **gitignored**, so a fresh worktree starts with no graph.
  That is why this page exists: to keep one dated snapshot of the structure
  visible even though the artifact itself is not committed.

## Caveats

- This is a **point-in-time snapshot** at `d486167c`. Any later commit can
  change it; rebuild with `graphify update .` to see the current structure.
- AST-only extraction models symbols and their relations. It does not prove
  that a module is reachable from a production entry point — for that, use
  [Module Reachability](https://github.com/ali-ulu/huqan/blob/main/lib/module-reachability.js).
- 21 code files yielded no symbols (data files or source the extractor does not
  model), and 1 `.sql` file contributed nothing because `tree_sitter_sql` was
  not installed. These are extraction limits, not absence of code.

## Reproducing

```bash
pip install graphifyy
cd <huqan-checkout>
graphify update .            # AST-only, local, no API cost
graphify god-nodes --top 20  # architectural hubs
graphify query "how does an approval reach a trust receipt?"
```

## Canonical references

- [AGENTS.md](https://github.com/ali-ulu/huqan/blob/main/AGENTS.md) — §00.2
- [Agent Canon](https://github.com/ali-ulu/huqan/blob/main/docs/agent-canon.md) — `GRAPHIFY-001`
- [Module Reachability](https://github.com/ali-ulu/huqan/blob/main/lib/module-reachability.js)
