# Atlas v1 — storage right-sizing and interim validation

**December 24, 2026 · Phase 36L · Owner-executed operational evidence, interim acceptance.**

## Objective and measured outcome

Reduce capacity pressure on the existing production host without new hardware. December 22 historical full inventory and December 23 candidate inventory precede the replacement batches. The December 19 cleanup is separate and is not added to this result.

| Metric | Baseline | December 24 checkpoint |
|---|---:|---:|
| External ext4 volume utilization (rounded df) | 92% | 63% |
| Available space (rounded df) | 300 GiB | 1.4 TiB |
| Comparable movie-library logical storage | 2,387.229 GiB | 1,745.745 GiB |
| Movie directories with files | 994 | 1,037 |
| Six reconciled TV series, unique video contents | 714.501 GiB | 280.357 GiB |

- Movie candidate disposition: 450 reviewed, 445 reconciled, four retired, one protected; zero outstanding in that candidate set. Historical directory comparison: 989 matched, 48 added (76.660 GiB), five removed or renamed (15.003 GiB). One addition is a restored directory rather than a newly added application record. Net movie reduction 641.484 GiB, including additions and removed/renamed directories.
- Six of eight selected series reconciled: 790/827 original episode mappings, zero invalid mapped files for the accepted series; 434.144 GiB comparable video savings. Two series, 37 original mappings, remain pending and are deliberately excluded from savings.
- Counted newly imported TV storage: 32.712 GiB at Phase 36K; includes four populated additional series. Other empty application records do not count as imports. Phase 36L carries forward that measurement.
- Interim net logical reduction: 641.484 + 434.144 − 32.712 = **1,042.916 GiB** (101.85% of a 1 TiB target). This is not an exact allocated-block or whole-disk recovery measurement. Hardlinks, partial files, ancillary storage and ongoing imports can change physical consumption. Do not add earlier batch or pilot savings a second time.

## Evidence and engineering controls

Historical inventory recorded 4,641 unique inodes, 6,968 regular paths and 3,329.66 GiB allocated; inode-aware accounting avoided counting shared hardlinks twice. Candidate reviews checked the mounted filesystem, regular file identity, size, hardlink counts and exclusion lists; scoped manifests, CSV backups and retirement journals were retained. Reconciliation used read-only application DB queries plus actual file paths, sizes and unique inodes; combined episode files were mapped to each expected episode. These checks establish presence and mapping, not full decode/playback or byte-identical replacement.

During rechecks and concurrent imports the owner sampled load average 16.94, CPU I/O wait 29–56%, I/O pressure (10-second some/full) 87.95%/50.90%, 6.7 GiB memory available and 3.4 GiB of 4 GiB swap occupied with little active swapping. The later sample showed load 6.10 and reads around 45–66 MiB/s; contention was observed, not a proven root cause. Controlled application restarts returned inspected containers to running; bulk integrity checking progressed. No matching recent kernel storage errors were reported in the sampled window. The final Phase 36L mount and filesystem check passed and zero failed systemd units were listed. No sustained post-change performance or application-wide health conclusion follows.

## Governance and next gates

Owner explicitly authorized permanent removal of original replaceable content before replacement reconciliation; no independent media backup or proven original-file rollback exists. Manifests are evidence, not backups. Retain private raw logs, file inventories, journal and application state locally under access control; no private content identifiers, source details or credentials published. No formal conformity or risk closure claimed.

1. Finish two outstanding series, validate 827/827 baseline episode mappings and refresh actual new-library measurements.
2. Compare final allocated unique-inode bytes across the whole volume to historical inventory; use exact current filesystem byte counters and distinguish the rounded historical df observation.
3. Review representative playback, audio, resolution and episode correctness; mapping is not a playback test. Verify independent recovery of application state and irreplaceable data; monitor USB reliability, I/O pressure and capacity.
4. Reassess HOST-01 storage sizing before procurement based on final inventory, growth, SOC/log retention, private cloud, staging and independent recovery requirements. The prior 20 TB candidate is not approved or purchased; no new size or migration decision yet.

Atlas remains production until its successor is implemented, validated and accepted.
