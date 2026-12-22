# Atlas v1 — Wazuh 5 production acceptance

**Change window:** December 21 local / December 22, 2026 UTC. **Disposition:** scoped technical acceptance passed; ongoing recovery and security assurance remain open.

## Implemented and verified

- Owner-authorized clean rebuild, not an in-place historical data migration. Wazuh manager, indexer, dashboard and local agent are 5.0.0; both endpoint agents match. Legacy Wazuh 4 collector/manager dependencies and Filebeat retired. Historical alerts were not imported; obsolete recovery archives were removed after acceptance at the owner's direction.
- Native agent HTTPS transport uses the approved private overlay or local loopback; the legacy agent transport is denied. Dedicated persistent dual-stack firewall enforcement, loopback-only backend listeners, trusted HTTPS dashboard access and reboot persistence verified. No access-policy expansion for unrelated services.
- Native Suricata collection and ClamAV detection integration tested centrally; Linux endpoint antivirus detection and Windows Defender EICAR detection/remediation plus Controlled Folder Access block verified end to end. Audit subsystem showed 32 active rules and zero lost records; scoped audit event normalization tested. Earlier Wazuh 4 custom XML detections were preserved as restricted engineering references, not ported or asserted equivalent.
- Cluster green with zero unassigned shards, 126 active shards; 22 data streams green; all three agents contributed fresh events with zero query shard failures. Dashboard returned the expected authenticated-entry redirect after startup readiness; reboot, core service continuity and 19 running containers checked. This is not a comprehensive application-functional test.
- All 21 target index policy assignments verified. Retention after rollover: normalized events 7 days (daily rollover); raw events 2 days (daily); findings 90 days (weekly); active responses 30 days (daily); metrics 30 days (weekly). Size/document thresholds retained. Actual expiry/rollover over time remains to be observed.
- Identified obsolete installers, previous-version configuration copies, migration artifacts and temporary rollback/snapshot archives removed on all three systems. Atlas reclaimed approximately 19 GiB during recovery archive removal (root utilization 40% to 31%). Active logs, current runtime data, non-Wazuh historical project records and restricted checksummed acceptance/reference material retained. No forensic sanitization or exhaustive disk search claimed.

## Residual risk and operational ownership

Wazuh packages on Linux are held to avoid uncoordinated version changes; no supported Wazuh 5 APT repository was confirmed in the change window. Maintain a coordinated vendor-signed upgrade and compatibility process; holds are not a patching exemption. Independent application-consistent backup and restore are not established; local migration rollback material was explicitly retired, leaving a recovery gap. Track this in recovery planning. Monitor index retention, capacity, resource pressure, endpoint coverage and correct classification; no broad compliance or full detection parity asserted. No confirmed compromise was established within the reviewed findings, and no broad suppressions were deployed.

Legacy NET-WATCH Wazuh access is disabled and its retired access helper/timer removed; modernization is a separate NOSTROMO project. Atlas itself is not retired: regular maintenance resumes without waiting for successor deployment.

Public record: no credentials, network addressing, raw alert records, private recovery paths or live screenshots included.
