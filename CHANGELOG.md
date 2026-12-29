# Changelog

## 2026-12-29 — Interim IDS effectiveness and governed IPS reconciliation

- Equal 22.371-hour windows: targeted alerts reduced 87.98%, Atlas alert volume 40.81%; other alerts changed 1.06%. Scheduled maintenance preserved the tuned rule; full observation and collection completeness remain open. [Record](docs/evidence/atlas-v1-wazuh-capacity-audit-2026-12-28.md).
- Independent IPS governance detected three upstream metadata differences. Owner-reviewed reconciliation preserved ten blocking rules and inline capture; audit and service health passed. [Record](docs/evidence/atlas-v1-selective-ips-2026-12-27.md).

## 2026-12-28 — Wazuh capacity and retention audit

- Separately authorized passive IDS alert-granularity change: 5/5 isolated tests passed (18 to 4 synthetic alerts); full production ruleset preserved, controlled reload and initial local-to-central detection verified. 24-hour effectiveness and scheduled maintenance persistence remain open.

- Follow-up attributed 14/14 captured connection tuples to a known containerized workload within a bounded central comparison. Direct NAT verification and remote traffic trust remain open; no rule changes.
- Read-only index capacity, policy assignment and bounded event-volume assessment passed. Signature concentration requires separate investigation; no configuration changes. [Record](docs/evidence/atlas-v1-wazuh-capacity-audit-2026-12-28.md).

## 2026-12-28 — Selective IPS and central telemetry acceptance

- Scoped Linux prevention and central Windows telemetry correlation passed; final collection continuity verified within sample, longer outages and independent recovery open. [Record](docs/evidence/atlas-v1-selective-ips-2026-12-27.md).

## 2026-12-27 — IDS maintenance follow-up

- First scheduled rule maintenance exited successfully; 53,822 rules. Recorded local route preference and reported adapter duplex findings; no network changes. MAIN-01 passive IDS independently validated within scope; changed-rule failure/reboot/independent restore remain open.


## 2026-12-26 — Suricata 8 scoped production acceptance

- Migrated 7.0.3 → 8.0.9; 93.28% observed central telemetry reduction, controlled negative/positive detection and scoped maintenance recovery/rotation validation passed. 53,822 production rules restored; independent restore and IPS remain open. [Evidence](docs/evidence/atlas-v1-suricata8-2026-12-26.md).


## 2026-12-24 — Interim capacity optimization

- Recorded 1,042.916 GiB comparable net logical reduction, external volume utilization 63% versus 92% baseline, and scoped episode/file reconciliation. Final recovery, playback and capacity review remain open. [Evidence](docs/evidence/atlas-v1-storage-optimization-2026-12-24.md).

## 2026-12-22 — Production maintenance acceptance

- Validated targeted container updates, retained service dependencies, legacy portal retirement and bounded log retention; controlled reboot and final production continuity passed.
- Removed approved obsolete/rollback artifacts after acceptance; retained checksummed evidence and historical recovery storage. Independent recovery remains unverified.
- [Detailed acceptance](docs/evidence/atlas-v1-production-maintenance-2026-12-22.md).

## 2026-12-21 — Wazuh 5 production acceptance

- Completed clean Wazuh 5 deployment, endpoint telemetry, native integration tests, retention reconciliation (21/21), reboot checks and targeted legacy cleanup. [Evidence](docs/evidence/atlas-v1-wazuh5-2026-12-21.md).
- Retained restricted engineering references; independent recovery and ongoing patch/retention assurance remain open.

All notable Project Atlas updates are documented here.

## 2026-12-20 — Monitoring integrity and transactional firewall maintenance

- Filtered oversized sensor statistics from Wazuh decoding without removing raw sensor logs; timestamp-bounded decoder error checks returned zero.
- Validated narrowly scoped detection tuning with two 16-test suites and live observations.
- Replaced firewall chain mutation with validated transactions and tested rollback; IPv4/IPv6 policy unchanged, operational copies reconciled.
- Continued production maintenance until successor acceptance. [Evidence](docs/evidence/atlas-v1-monitoring-firewall-2026-12-20.md) · [Planned Wazuh migration](https://github.com/scott-renny/project-atlas/issues/9); no package upgrade performed.

## 2026-12-19 — Wired access, storage recovery and IDS restoration

- Installed native USB 3.0 Gigabit Ethernet; corrected Netplan route priorities with backed-up configuration and timed rollback; verified Wi-Fi failover and timed Ethernet restoration.
- Recovered external ext4 media storage after USB interruption, preserving mount guard; verified filesystem and restored Docker/Hestia. Reclaimed ~213 GiB via owner-approved hardlink-aware cleanup.
- Restored Suricata passive monitoring on Ethernet; configuration, packet capture, connectivity and active/enabled state verified.
- Recorded residual storage/backup, capture and performance limitations; no successor deployment or broader audit. [Scoped evidence](docs/evidence/atlas-v1-wired-network-and-storage-recovery-2026-12-19.md).

## 2026-12-13 — Repository reconciliation

- Distinguished historical service evidence from December scoped SSH access.
- Reconciled successor planning with DARKSTAR-HOST-01 and retained Atlas pending validated migration and retirement.
- Removed public cost-record requirements; no live changes or new acceptance claimed.

## 2026-09-10 EDT / 2026-09-11 UTC — Nextcloud service acceptance

- Linked completed COC Phase 9 and recorded Nextcloud security, recovery and reboot persistence acceptance on Atlas.
- Preserved Atlas v1 scope and deferred mobile onboarding; no live configuration change is claimed.

## 2026-09-07 — Operational milestone closed

- Marked Atlas v1 operational and the unattended-operation resilience milestone complete.
- Recorded owner confirmation of successful external-network SSH and remote-development acceptance.
- Classified remaining evidence and additional validation as non-blocking follow-up without claiming unperformed tests passed.

## [Unreleased]

### Added

- Added the Atlas v1 platform validation and closeout Definition of Done.
- Added evidence requirements and a safe execution order for remaining validation.
- Added a clear boundary between Atlas v1 and the later Atlas v2 2U rack replacement.
- Recorded owner confirmation that all planned physical upgrades, cleaning, and physical maintenance are complete.
- Added a formal storage compatibility decision record.
- Added a public-safe, sanitized baseline summary.
- Added privacy guidance for photographs, screenshots, and terminal output.
- Added a sanitized 22-image Atlas v1 evidence gallery.
- Added a sanitized post-upgrade audit summary and clearly separated it from the Ubuntu 22.04 / 8 GB historical screenshots.
- Added a dated Atlas v1 resilience validation record for the 2026-09-07 pre-travel milestone.
- Added a battery-backed graceful-shutdown watchdog that checks AC and battery state every minute and shuts the host down cleanly at 35% or below when AC is absent.

### Changed

- Updated the repository quality workflow to pinned `actions/checkout` v7.0.1.
- Validated HP 230 wireless keyboard operation at the local Ubuntu console.
- Reconciled the current operating system with the supplied Ubuntu Server 24.04.4 LTS audit.
- Preserved Ubuntu Server 22.04 LTS as the original historical baseline.
- Updated the project phase from assessment and physical upgrading to platform validation and closeout.
- Distinguished physical installation from operational validation.
- Updated memory, cooling, keyboard, external display, battery, bottom-cover, cleaning, and maintenance status.
- Retained the operational Samsung 256 GB M.2 2242 SATA SSD.
- Deferred a capacity upgrade until measured usage justifies one.
- Recorded the WD Blue SA510 1 TB M.2 2280 SSD as incompatible and never installed.
- Recorded Wi-Fi as the Atlas v1 network path and the external wired adapter as not installed and intentionally out of scope for this version.
- Clarified that the repository covers Atlas v1 host-platform readiness without absorbing detailed service configuration.
- Enabled and physically validated Dell BIOS `Wake on AC` so Atlas powers itself back on when AC returns.
- Validated a normal reboot and an AC-restoration cold-recovery cycle, including automatic recovery of core host services and production Docker containers.
- Confirmed SSH, Docker, systemd-networkd, Tailscale, WireGuard, and the Atlas power-watch timer return after reboot.
- Confirmed production containers use `unless-stopped` restart policies and recover automatically; Pi-hole returned healthy after reboot.
- Confirmed the final post-reboot systemd state as `running` with zero failed units.
- Confirmed Ubuntu unattended security maintenance is enabled while ordinary potentially disruptive updates, third-party application/container updates, firmware/OS-release changes, and automatic reboots remain controlled.
- Disabled the unused Prometheus IPMI sensor timer and masked the unsupported OpenIPMI boot service after confirming the Latitude platform has no usable IPMI hardware.
- Removed the obsolete Docker `hello-world` test container and image.

### Operational Context

- The resilience work was completed before the project owner left home for approximately three weeks to support a new site and train managers and team leads.
- The requirement was to make Atlas capable of unattended operation and recovery rather than adding new features immediately before travel.
- The operating principle established for Atlas is: recovery is automatic, security maintenance is automatic where safe, and potentially disruptive change is deliberate.

### Optional Follow-up — Non-blocking

- Record missing component models, dates, photographs, and final cost.
- Validate storage health, cooling, remaining local maintenance access, selected lid/suspend behavior, and extended reliability.
- Record final specifications and known limitations.

## [0.1.0] - 2026-07-19

### Added

- Created the repository, README, and project overview.
- Documented the Dell Latitude E7250 baseline.
- Defined the restoration scope and initial success criteria.
- Established SSH as the primary administration method.

## December 19, 2026 — Scoped manager onboarding checkpoint

- MAIN-01 manual enrollment, manager metadata recovery after controlled restart, and manager-side FIM/event delivery verified; LT-01 remained active. See the [MAIN-01 engineering record](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/build/commissioning-journal.md). No Atlas migration, retirement, independent recovery or formal assurance claimed.

- Controlled MAIN-01 reboot follow-up: central services and endpoint agents active, post-boot integrity scan and 32 new alerts verified. No broader SOC assurance claimed.
