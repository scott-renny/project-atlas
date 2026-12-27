# Atlas v1 — Suricata 8 migration and scoped production acceptance

**Change window:** December 26, 2026 local / December 27 UTC. **Disposition:** owner-executed, scoped production IDS acceptance passed. Atlas remains production until its successor is implemented, validated and accepted. This is not an independent audit or certification.

## Change and control design

- Upgraded Suricata 7.0.3 to 8.0.9 from the version-specific OISF package repository; used the updater bundled with the engine rather than the conflicting standalone package. Kept rollback material on the host; no broad package cleanup.
- Rebuilt configuration on the v8 baseline, retained the existing passive wired-interface AF_PACKET capture with two workers, preserved the custom detection and configured an explicit global threshold file. Applied a per-source rate limit to a repetitive policy signature instead of disabling detection. Removed high-volume flow, DHT and periodic statistics from EVE; retained selected protocol/security event logging, local statistics and enabled community ID. Disabled redundant fast-log output.
- Restricted active log/rule permissions; configured scheduled size-aware rotation and native log reopening. Validated configuration candidates in isolated log directories. No firewall access-policy change or inline packet blocking.
- Staged ET Open updates, preserved local rules, compared classification metadata and validated before deployment; enabled a daily systemd maintenance timer with persistent interrupted-transaction recovery and live rule reload. An unchanged staged rule set matched production. A blocking live reload and controlled pending-marker recovery using the identical known-good rule set passed. No claim of a changed upstream rule rollback, actual power interruption or full system recovery.

## Measured results

| Metric | Observed |
|---|---:|
| Central Suricata events, earlier 15-minute baseline | 78,979 |
| Central Suricata events, post-tuning 15-minute window | 5,310 |
| Reduction | 73,669 (93.28%) |
| Active production rules after test cleanup | 53,822; 0 failed / 0 skipped |
| Capture checkpoint after restart/tuning | 6,614,271 packets; 0 kernel drops / errors at that checkpoint |
| Central index health | Green; 182/182 active primary shards |
| Post-rotation central events | 677 |
| Controlled negative / positive detection | 0 / 3 local; 0 / 3 centrally indexed |

The equal-duration event windows are not traffic-normalized; the post-tuning window includes routine reloads. This demonstrates lower observed telemetry volume, not a 93.28% reduction in attacks or guaranteed daily savings. Earlier invocation recorded 4,750 drops (~0.18%); the later zero-drop sample is not a universal loss-free claim. After tuning/reloads the sensor was using about 704 MiB resident memory with no sensor swap at one checkpoint; workloads differ, so no CPU/RAM improvement is asserted.

## Acceptance and cleanup

Natural hourly rotation changed the EVE inode; both the sensor and Wazuh collector held the new file, it grew, and central ingestion continued. The controlled benign ICMP fixture from an authorized endpoint produced exactly three expected local alerts and three central alerts after an initial negative test produced none. The positive fixture was corrected after the first ping utility truncated its pattern. Original event payload and source attribution were verified privately. Temporary test detection removed, original rule hashes matched, live reload restored the original count and the maintenance timer resumed. Protected services were active, no failed systemd units, and IPv4/IPv6 firewall rules matched their pre-change baseline.

## Residual assurance

- IDS visibility is limited to the monitored wired interface; encrypted overlay payloads, container/virtual boundaries, Wi-Fi fallback and full network visibility are not established. IPS and actual packet blocking were not enabled; any future enforcement needs an approved staged design, selective rules and rollback/connectivity tests.
- First unattended scheduled update, changed-ruleset deployment/failure rollback, reboot persistence of the new configuration, repeated log rotation/retention expiry and ongoing update/advisory monitoring remain to be evidenced. Hourly maxsize checks are not hard size caps; retain capacity monitoring. Classification metadata changes need manual review. Rate limiting may hide repeated events, and NAT can aggregate sources; do not assume all policy alerts benign.
- Independent application-consistent backup and restore, measured RPO/RTO and successor acceptance remain open. Backup hardware is deferred for months, not a recovery exception; local copies do not satisfy independent recovery. Hardware/storage and ongoing capacity risk remain open.
- MAIN-01 passive IDS remains a separate closeout; mobile LT-01 host detection/prevention assessment is a proposed follow-up, not a deployment or a completed control. Full compliance and estate-wide assurance are not claimed.

Public evidence is sanitized: no live addressing, exact interface/host identifiers, raw payloads, credential data or private evidence paths are included. See the [engineering journal](https://scott-renny.github.io/journal/atlas-suricata8-production-acceptance.html).

## December 27 follow-up

The first unattended maintenance invocation returned exit 0 in 19 seconds; current engine reported 53,822 rules, zero failed/skipped. This closes the initial scheduled-execution observation only, not distinct changed-rule deployment/rollback, reboot or independent recovery. During the separate [MAIN-01 IDS test](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/operations/suricata-ids-acceptance-2026-12-27.md), Ethernet carrier was up and selected for internet routing, but the local subnet preferred Wi-Fi; explicit wired binding was used for only the controlled packets. Adapter reported gigabit half duplex; actual negotiation versus driver reporting remains to be verified. No persistent routing or firewall changes; Wi-Fi capture remains outside Atlas scope. MAIN-01 now has scoped passive IDS technical acceptance; no IPS.
