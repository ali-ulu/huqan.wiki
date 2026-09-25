# Agent design decisions and live work

This index helps agents find design decisions without knowing a local
worktree path. Each page states its source SHA and whether it is a design,
measurement, runtime proof or unresolved proposal. Live source, exact Git
history, tests and CI remain authoritative.

| Work | Wiki design/evidence | GitHub tracking |
| --- | --- | --- |
| R3 Phase 2 adapter observation | [Adapter observation contract](R3-Adapter-Observation-Contract) | Design [#2379](https://github.com/ali-ulu/huqan/issues/2379) closed; runtime [#2388](https://github.com/ali-ulu/huqan/issues/2388) open |
| R3 Phase 3 outcome verification | [Verifier and repair contract](R3-Outcome-Verification-and-Repair) | Design [#2380](https://github.com/ali-ulu/huqan/issues/2380) closed; runtime [#2389](https://github.com/ali-ulu/huqan/issues/2389) open |
| R3 Phase 5 repair | [Verifier and repair contract](R3-Outcome-Verification-and-Repair) | Design [#2381](https://github.com/ali-ulu/huqan/issues/2381) closed; runtime [#2391](https://github.com/ali-ulu/huqan/issues/2391) open |
| Experience hot-path write cost | [Write-cost gate and targets](Experience-Write-Cost-Gate) | [#2375](https://github.com/ali-ulu/huqan/issues/2375); real-run measurement remains open |
| Experience journal rollback | [Reproduced rollback inconsistency](Experience-Journal-Rollback-Consistency) | [#2894](https://github.com/ali-ulu/huqan/issues/2894) closed by [#2897](https://github.com/ali-ulu/huqan/pull/2897); related write-cost gate [#2375](https://github.com/ali-ulu/huqan/issues/2375) remains open |
| Bounded contexts | [#2446 source decision record](Bounded-Contexts-2446-Source-Decision) | [#2446](https://github.com/ali-ulu/huqan/issues/2446); ownership gate remains open |
| Storage portability scope | [#2446 source decision record](Bounded-Contexts-2446-Source-Decision) and [#2115 scope decision](https://github.com/ali-ulu/huqan/issues/2115#issuecomment-5839289299) | Implementation [#2906](https://github.com/ali-ulu/huqan/issues/2906); GraphStorePort covers JSON/SQLite/Rust, MemoryStorePort covers JSON/SQLite |
| #2505 control set | [Control-set decision design](2505-Control-Set-Design) | [#2903](https://github.com/ali-ulu/huqan/pull/2903) merged policy v0.1; [#2505](https://github.com/ali-ulu/huqan/issues/2505) remains open for the broader implementation track |

Design issue closure does not imply a runtime phase is complete. Follow each
row's linked implementation issue and exact source/CI evidence.
