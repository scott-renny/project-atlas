# Wazuh operational capacity and retention audit — December 28, 2026

**Disposition:** Read-only scoped assessment completed; no production changes or formal assurance sign-off. Atlas v1 remains production until validated successor migration.

## Observed baseline

| Measure | Result |
|---|---|
| Indexer health | Green, 193 active primary shards, zero unassigned or pending tasks |
| Root filesystem | 34% used, approximately 141.6 GiB available |
| Index storage | 16.03 GiB, 193 indices |
| Indexer heap | 44% at the sample |
| Host memory | 7.2 GiB available; swap 3 of 4 GiB occupied, no active swap-in/out in two subsequent one-second intervals |
| Services | Protected service checks passed; zero failed systemd units |

All 84 Wazuh stream backing indices checked had enabled policy assignments and no reported policy failure; the separate indexer audit-log policy was also enabled. This verifies assignment and sampled state, not full retention or successful historical deletion. Raw stream generation and backing-index inventory are consistent with expiry, not independent proof of deletion.

## Volume and sizing

The normalized security stream represented approximately 90% of reported index storage. A bounded 24-hour query returned 596,871 security-stream documents, 99.82% attributed to Suricata. A later exact signature query for the same timestamp interval found 324,025 alert records; the four leading signatures accounted for 237,986 (73.45%). The separate security-findings query returned 122,436 documents. These are records, not distinct incidents or confirmed malicious activity.

Completed backing-index storage averaged 2.365 GiB across six indices (including a partial initial index). Peak was 3.875 GiB. The latest completed index measured 0.769 GiB; the current write index was incomplete. This is not a controlled traffic-rate comparison or an enduring reduction guarantee.

A simple stress scenario of eight security backing indices at the historical peak would occupy about 31 GiB, approximately 16.6 GiB above the current security stream; holding every other workload constant leaves about 125 GiB of available filesystem capacity. This is a static scenario only, not a forecast of exhaustion or future retention. Findings growth, filesystem overhead, other workloads, actual expiry and independent recovery still require monitoring.

## Follow-up

- Investigate concentration in local detection, informational and decoder/checksum events across the Linux sensors. Verify actual traffic and live rule behavior before considering scoped tuning.
- Retain existing policies and heap sizing based on this snapshot; observe sustained CPU/I/O, swap and index growth; confirm actual expiry and retention over time.
- Preserve the original local checksum evidence and private risk register. No raw records, source/destination details, individual signature definitions or operational paths are published.

No rule, index, retention, service or production configuration changes were made; no restart or reboot performed.

## Follow-up: connection attribution (same day)

A complete ten-minute sample recovered 750 custom alert records across 57 observed transport tuples and 57 flow identifiers (13.16 records per observed flow on average). Live read-only socket inspection across host and running container network namespaces attributed 160 matching socket observations to one known containerized application; observations are not unique connections. A later snapshot captured 14 distinct socket tuples; all 14 matched central alert tuples in a bounded comparison (229 of 308 candidate alert documents). This is strong scoped application attribution, not direct NAT-table verification, proof of remote-destination trust, or an explanation for all historical alerts. Direct connection-tracking diagnostics were unavailable; no tooling installed to fill that gap. Retain detection and investigate application traffic context before any separately authorized per-flow alert-granularity test. No exclusion, policy change, process termination or service restart occurred.
