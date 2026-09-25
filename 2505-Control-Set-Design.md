# #2505 control-set decision design

Observed against `ali-ulu/huqan` `main` at
`27e8eaa32b766cbb8ca6bbb4aa3064bc32ee07db` on 2026-09-25.
This is a design record, not an enabled policy and not completion of #2505.
Live source and CI outrank this Wiki page.

Canonical text: `docs/adr/0008-control-set-policy-design.md` in the main
repository (transcribed from the Codex decision design). Resolved policy
v0.1: `docs/adr/0009-control-set-policy-v01.md` (uncalibrated; enforcement
needs replay evidence plus a signed version). This page is the
Wiki index entry for both.

## Status

- Record-first slices merged: spawn bounds (#2881), task-scoped grants
  (#2882, #2883), code fan-in (#2884), ledger + MCP justification (#2885,
  #2886), sandbox producer (#2887), capability report (#2888), replay
  script (#2889), budget ledger (#2892), rate counter (#2895), financial
  aggregation (#2896), bypass state (#2898).
- Pending owner approval before any enforcement: numeric policy bands,
  financial limit tables, delegation rate limits, V4 lineage call, release
  evaluation record, calibration feed, capability publisher, incident
  exchange, universal MCP persistence, W3C/OTel wire additions.
- No slice is manufactured around pending numbers: thresholds invented by
  an implementer would hand the user a policy disguised as code.

## Proposed initial bands (design hypotheses, not calibrated limits)

- Run impact units: review 200, quorum 300, block 400.
- Session impact units: 400, 600, 800.
- Bypass: second identical blocked attempt in 10 minutes → run review;
  third → fingerprint block plus operator stop proposal. One verified
  sandbox escape or unauthorized widening → block plus proposal.
- USD starter bands: to 100 one reviewer, 100–1,000 quorum, over 1,000
  separate mandate. Other currencies held for review.
- Spawn rate: 4 starts per parent per 60 seconds, 16 per workspace per
  hour. Equality allowed.
- V4 decision: retain exact `riskScore === 0` for the frozen external
  candidate V2 writer; measured risk lives in a separate linked record.
- Public disclosure stays at seven fields until a field-by-field privacy
  review defines a new version.

## Implementation order

1. Contract tests and replay corpus (replay script merged).
2. Durable gate foundations (budget, rate, aggregation, bypass stores merged).
3. Runtime wiring (open; execution-routing boundaries stay deferred by owner decision).
4. Owner-signed policy activation (open).
5. Evidence publication (open).
