# Agent design decisions and live work

This index helps agents find design decisions without knowing a local
worktree path. Each page states its source SHA and whether it is a design,
measurement, runtime proof or unresolved proposal. Live source, exact Git
history, tests and CI remain authoritative.

| Work | Wiki design/evidence | GitHub tracking |
| --- | --- | --- |
| R3 Phase 2 adapter observation | [Adapter observation contract](R3-Adapter-Observation-Contract) | [#2379](https://github.com/ali-ulu/huqan/issues/2379), runtime [#2388](https://github.com/ali-ulu/huqan/issues/2388) |
| R3 Phase 3 outcome verification | [Verifier and repair contract](R3-Outcome-Verification-and-Repair) | [#2380](https://github.com/ali-ulu/huqan/issues/2380), runtime [#2389](https://github.com/ali-ulu/huqan/issues/2389) |
| R3 Phase 5 repair | [Verifier and repair contract](R3-Outcome-Verification-and-Repair) | [#2381](https://github.com/ali-ulu/huqan/issues/2381), runtime [#2391](https://github.com/ali-ulu/huqan/issues/2391) |
| Experience hot-path write cost | [Write-cost gate and targets](Experience-Write-Cost-Gate) | [#2375](https://github.com/ali-ulu/huqan/issues/2375); real-run measurement remains open |
| Experience journal rollback | [Reproduced rollback inconsistency](Experience-Journal-Rollback-Consistency) | [#2894](https://github.com/ali-ulu/huqan/issues/2894); related write-cost gate [#2375](https://github.com/ali-ulu/huqan/issues/2375) |
| Bounded contexts | [#2446 source decision record](Bounded-Contexts-2446-Source-Decision) | [#2446](https://github.com/ali-ulu/huqan/issues/2446); ownership gate remains open |

The #2505 control-set design is being handled by another agent and is not
duplicated here. This index does not mark any tracked issue as complete.
