# Atlas v1 — Monitoring integrity and transactional firewall maintenance

**Date:** 2026-12-20 · **State:** scoped production remediation validated; major-version upgrade planned.

## Objective and investigation

Atlas was reported missing from the Wazuh view. Local manager evidence showed agent 000 producing alerts, alongside both registered endpoint agents; local alerts had been dominated by Suricata. The original dashboard-view discrepancy was not conclusively isolated. Repeated JSON decoder field-limit errors were consistent with large Suricata statistics records. A narrowly scoped log-collection filter excluded statistics records from Wazuh decoding while retaining the original sensor telemetry and statistics logs. Subsequent timestamp-bounded checks reported zero new decoder errors.

Routine VPN discovery traffic was investigated using socket ownership, packet observations and kernel process tracing. The evidence supported narrowly bounded alert tuning rather than disabling detection signatures globally. Other sources, directions, severity and unrelated detections remain subject to normal detection. These rules match event attributes, not authenticated process identity; raw sensor records remain available.

## Validation

| Check | Observed outcome |
|---|---|
| Detection changes | Two rounds of 16 functional tests passed; negative boundaries and elevated severity behavior explicitly tested |
| Final three-minute detection observation | 139 expected raw events; zero matching Wazuh alerts; six other local alerts, including two elevated detections; no new JSON decoder errors |
| Firewall implementation | Replaced nontransactional chain replacement with tested per-address-family transactions, serialized execution and prevalidation; existing access policy unchanged |
| Regression tests | First isolated candidate rejected after it removed an unrelated rule. Revised candidate passed initial creation, policy equivalence, unrelated-rule preservation, idempotence, missing-jump recovery and invalid-transaction rejection |
| Recovery | Targeted rollback syntax and functional restoration tested in an isolated namespace; timed recovery armed for deployment, then cancelled after policy/service checks |
| Production checks | IPv4 and IPv6 filter rule listings matched baseline; nine supporting services active, 21 containers running, three Wazuh agents connected; independent SSH access confirmed and local TCP connectivity 24/24 |
| Configuration consistency | Operational, repository working copy and staging firewall implementations synchronized; public repository excludes host-specific policy and operational copies |

No Docker restart, reboot, new firewall access policy, Wazuh package update or major migration was performed by this change. Local TCP tests do not prove remote reachability of every service or denial of unauthorized access. Agent connection status is not proof of fresh telemetry from every endpoint. Passive sensor visibility is limited to the monitored interface; historical capture drops and wider sustained-load coverage remain unassessed. No independent application-consistent restore was performed; same-host recovery evidence is not an independent backup.

## Lifecycle and next action

Atlas v1 is expected to remain in production for another 8–12 months, subject to successor readiness. Production maintenance, security, monitoring, recovery and governance obligations continue until a replacement is implemented, validated and accepted. Retirement and hardware reuse are separately gated.

The [Wazuh major-version migration project](https://github.com/scott-renny/project-atlas/issues/9) is planned for December 21–27. Wazuh 5 is the intended target only if official supported release, component compatibility, upgrade path, independently recoverable backups and maintenance approval are verified. No upgrade is claimed here. Preserve the tested current detection and firewall baseline; validate fresh local and remote alerts, indexing, lifecycle and recovery separately when appropriate.

Detailed operational evidence, rollback locations and risk records are maintained privately. Public evidence is intentionally sanitized.

## Follow-up — endpoint scanner alert classification

A scoped endpoint synthetic exercise demonstrated successful central receipt of both a benign antivirus test signature and an intentionally exceeded file-size limit. Both arrived as native ClamAV rule 52502, level 8, with a malware-oriented description; the raw events identify distinct outcomes. Receipt passed, classification of incomplete inspection remains open. Preserve genuine detection and visible limit warnings; prepare a read-only ruleset/active-response inventory and isolated regression tests before any approved narrow custom classification rule. Preserve current production monitoring and firewall settings; no new manager rule, restart or upgrade performed for this follow-up. Track the tested classification through the planned major-version migration. Endpoint exercise details and rollback evidence remain in the relevant private GRC operation record.

Manager ruleset preflight passed (4.14.11): existing configuration syntax valid, alert threshold 3, no manager active-response sections, native malware and escalation rules reviewed, no duplicate IDs in inspected on-disk rules. Prepare a candidate custom child rule for explicit scan-limit classification, with baseline and new isolated Logtest positive/negative/repetition regression and exact temporary file cleanup. No restart or permanent activation requested in this stage; unexpected manager restart must be reviewed. Preserve existing Suricata/other detection and future migration acceptance.

Candidate classification regression passed 15 baseline and 15 candidate Logtest scenarios, including genuine detection, scan-limit variants, misleading filename, near-match, unrelated and mixed/repeated controls. Candidate rule 100500 level5 distinguishes incomplete inspection while native 52502 level8 is unchanged. Native repeated-virus escalation rule 52511 did not fire in baseline, so that escalation acceptance remains unproven. Temporary candidate was removed, original rules revalidated, manager invocation unchanged. The next stage is separately approved, manager-only activation of the exact tested candidate with targeted rollback, previously connected-agent reconnection and live alert testing; no activation claim yet. Track custom rule compatibility in the planned migration.
