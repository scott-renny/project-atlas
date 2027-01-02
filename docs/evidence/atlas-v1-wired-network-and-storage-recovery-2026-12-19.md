# Atlas v1 — Wired network, storage incident recovery and IDS restoration

**Date:** 2026-12-19 · **Status:** Scoped functional acceptance passed; residual risks remain.

## Objective and change boundary

Add a USB Gigabit Ethernet adapter to the headless interim server, retain Wi-Fi for availability, and restore the previously deferred Suricata sensor after verifying wired access. Work was performed over authorized SSH from the engineering workstation. No OS upgrade, broad audit, service redesign or successor migration was performed.

## Network commissioning

- TP-Link USB 3.0 Gigabit Ethernet adapter, ASIX AX88179B chipset, bound to the native Linux `cdc_ncm` driver; USB topology reported 5000 Mb/s and link status reported 1000 Mb/s. No third-party driver installed. Actual duplex and throughput were not independently measured (driver reported half duplex).
- Retained DHCP on Ethernet and the existing static Wi-Fi address. Netplan configuration was backed up and verified; a duplicate Wi-Fi default route introduced by the initial edit was detected during review and removed before activation.
- Ethernet IPv4 route metric 100; Wi-Fi metric 600. Used an independent timed rollback, then confirmed working routing, DNS and private-overlay SSH and canceled the rollback.
- Simulated loss of Ethernet using a software interface-down command while scheduling an independent timed interface-up restoration. The route switched to Wi-Fi; four pings succeeded with zero loss and SSH remained connected. On timer-triggered restoration, Ethernet regained carrier and its DHCP address; the preferred route returned to Ethernet. No physical cable-pull or post-change reboot test.

## Unexpected storage incident

The earlier USB storage disconnect was discovered during service validation. Timeline (UTC, from system journal):

| Time | Observation |
|---|---|
| 17:55:21 | External HDD USB disconnect; ext4 journal/write I/O errors recorded; Docker subsequently stopped. |
| 17:55:26–17:55:31 | Storage re-enumerated, then disconnected and reconnected again; original mount remained stale. |
| 17:55:50 | Ethernet adapter detected by the kernel, after the initial storage disconnect. |
| 17:57:13 | Docker reached its startup retry limit, with its required media mount/pre-start protection in place. |
| 18:10:49 | Stale filesystem unmounted normally after Hestia automation was paused and no Docker tasks remained. |
| 18:18–18:19 | Correct UUID-mounted filesystem restored; mount guard returned zero; Docker and expected running containers returned. |
| 18:37 | Previously failed read-only download audit ran successfully. |

The evidence establishes a storage-path interruption and stale mount, not why USB disconnected. The adapter's detection timestamp does not establish that the adapter caused the incident. SMART reported passed with zero reallocated, pending, uncorrectable or CRC errors; historical command timeouts were present. A SMART pass is not proof of hardware health.

## Recovery and verification

1. Stopped scheduled readers; identified the re-enumerated drive by its stable filesystem UUID rather than device name; unmounted normally. The existing UUID-based fstab configuration and mount guard were preserved.
2. Replayed the journal offline, then ran read-only `e2fsck` through all five passes; only free-block and free-inode counter mismatches remained (553,888 blocks and five inodes).
3. Owner confirmed this disk contains replaceable media/downloads only; controlled interactive repair using `fixes_only` corrected those counters, without requesting extent optimizations. Final read-only five-pass check returned exit code 0 with no repair prompts. No verified independent backup existed; no claim of file-by-file integrity.
4. Mounted using the existing fstab; directories accessible, mount guard returned 0. Docker was started normally; 21 expected containers were observed running, selected health checks passed. Two historically stopped containers were left unchanged. Restored two Hestia background services and eight timers; the previously failed download audit returned success. No new storage errors were reported in the final sampled windows.
5. Owner approved deletion of one replaceable TV series only. Unmonitored it in Sonarr, removed seven associated torrent entries (owner confirmation), paused relevant automation, verified hardlinks and removed residual download paths before deleting library files. The library contained 161 multiply-linked files before cleanup; no other series or movies were targeted. Verified no remaining series files and refreshed Sonarr; free space increased from 87 GiB to 300 GiB, approximately 213 GiB reclaimed; utilization fell from 98% to 92%. Previously paused containers and Hestia automation restored. Original activity state of remaining torrents was not independently revalidated.

## Suricata restoration

Suricata 7.0.3 had been intentionally disabled because AF_PACKET capture on Broadcom Wi-Fi disrupted connectivity (see [historical Phase 4](https://github.com/scott-renny/cyber-operations-center-engineering-program/blob/main/phases/phase-04-core-network-security/README.md)). Backed up YAML, changed only the AF_PACKET interface to Ethernet, verified inline copy mode/interface were not enabled and validated configuration with `suricata -T`. Started without enabling boot first, confirmed active service, unchanged Ethernet preferred route, 0% packet loss over four pings, available RAM 8.7 GiB (9.2 GiB before startup) and initial capture counters of 55 kernel packets / 52 decoded packets. Drops counter not reported in the sample. Enabled at boot; active/enabled confirmed. No ruleset, firewall or Wazuh configuration changes.

This is passive IDS for traffic visible to the host Ethernet interface, not a whole-LAN sensor or proof of successful alert generation/ingestion. Coverage is reduced during Wi-Fi failover. Sustained-load behavior and reboot persistence were not exercised.

## Closure and lessons

- Scoped adapter installation and Suricata restoration accepted; storage consistency and service recovery demonstrated within the observed window.
- External-drive USB reliability, 92% capacity utilization and independent restore remain open risks. Keep the existing guard and preservation/migration requirements. No physical HDD replacement or full disaster-recovery acceptance claimed.
- Legacy Projects Dashboard GitHub sync failed before this incident (9 succeeded, 4 failed). Owner confirmed all legacy COC dashboards are slated for controlled retirement and future modernization; preserve records/configuration, leave the deployed dashboard and timer unchanged. Do not treat it as a storage or Ethernet blocker.
- Historical Phase 4 also deferred household-wide Pi-hole DNS advertisement due to availability concerns. This is not a disabled service; do not change household DNS without separate resilience and design acceptance.
- Scope discipline matters: address immediate storage risk, verify the requested change, document unrelated findings without opening a separate maintenance project.

Public evidence is sanitized; no live addresses, interface identifiers, SSIDs, serial numbers, UUIDs, torrent names, raw logs or credentials are published.


## Physical Ethernet-loss failover follow-up — 2027-01-01

A later owner-operated test physically removed the Ethernet cable from Atlas v1 and moved it to the recovered legacy desktop. The owner confirmed Atlas automatically failed over to Wi-Fi and remained accessible over the network. This adds a physical-link-loss test to the earlier software interface-down simulation recorded above. The test demonstrates functional Ethernet-to-Wi-Fi failover in the observed session; no packet-loss duration, throughput, sustained-uptime, service-by-service health or repeated failover/failback measurements were captured. The Ethernet cable was repurposed for the desktop during the test. Keep the existing route preference and production monitoring requirements; this is a scoped functional check, not complete network resilience acceptance.
