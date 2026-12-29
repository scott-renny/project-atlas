# Wazuh operational capacity and retention audit — December 28, 2026

**Disposition:** Initial read-only assessment completed; a separately authorized scoped detection change and live validation followed (see below). No formal assurance sign-off. Atlas v1 remains production until validated successor migration.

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

## Follow-up: controlled detection-granularity change (same day)

Owner-authorized passive IDS tuning followed the application-attribution investigation. Isolated Suricata 8.0.9 runs used the same 71-packet synthetic capture in both baseline and candidate configurations, with no traffic transmitted. All five acceptance cases passed: three distinct positive flows remained detectable, including a long-running flow with periodic repeat alerts; both negative controls remained clear. The test produced 18 baseline versus 4 candidate alerts (77.78% synthetic reduction). No detection was disabled and no endpoint or application exclusion added.

Production preflight verified the backup, candidate compatibility and available memory. At 07:56:57 EST the controlled ruleset reload completed; all 53,822 rules remained loaded with zero failed or skipped. Passive IDS and independent IPS process identities were unchanged, protected services remained active, and no reboot, restart, firewall or IPS change occurred. The original signature and verified rollback evidence were retained.

Initial production observation through 07:58:36 EST found 24 local and 24 indexed revised-signature alerts, with 22 distinct exact local/central correlation keys and 15 observed flow IDs centrally. The central search returned 32 candidate documents; 24 passed the source-time and revision checks. Green indexer and no failed units. This supports live detection and delivery, not proof of complete one-to-one record reconciliation or a sustained production reduction.

**Disposition:** scoped deployment and initial live delivery passed; minimum 24-hour effectiveness observation remains open, including rate/flow comparisons, scheduled maintenance persistence, and investigation of unexplained matching differences. Destination trust and full false-positive assessment remain open. No risk acceptance, blanket detection suppression or independent recovery claim. Raw operational identifiers, rule implementation and detailed evidence remain restricted.

## December 29 — Interim production effectiveness and maintenance

Equal-duration, time-aligned indexed-event windows (22.371 hours each; 93.21% of planned 24 hours) recorded:

| Measure (Atlas) | Before | After | Observed reduction |
|---|---:|---:|---:|
| Targeted signature alerts | 102,710 | 12,343 | 87.98% |
| All Suricata alerts | 224,624 | 132,965 | 40.81% |
| Other signature alerts | 121,914 | 120,622 | 1.06% |
| Suricata event records | 461,604 | 372,534 | 19.30% |

The latest 100 targeted alert records used the revised signature and represented 50 distinct sampled flow IDs. The scheduled passive IDS maintenance completed successfully and the rule checksum persisted; 53,855 rules loaded, none failed/skipped. The reported index storage was 16.148 GiB, root filesystem 34% utilized, memory available 6.0 GiB, swap 2.2 GiB occupied. These are snapshots, not proof of CPU/storage savings, complete delivery or workload equivalence. The comparison uses an indexed-time cutoff with a two-minute ingestion allowance, not comprehensive source-time accounting. Full 24-hour observation, traffic context and per-flow/collection completeness remain open.

The same checkpoint revealed the independent IPS governance control had correctly flagged upstream signature drift. A separate owner-authorized metadata-only review and controlled reconciliation passed; see [IPS record](atlas-v1-selective-ips-2026-12-27.md). No automatic promotion or new enforcement was enabled.
