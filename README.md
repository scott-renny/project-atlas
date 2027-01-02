<div align="center">

# Project Atlas
### Infrastructure Server · Reliability · Recovery

![scope: historical infrastructure host](https://img.shields.io/badge/scope-historical%20infrastructure%20host-2563eb?style=flat-square)
![platform: Ubuntu Server](https://img.shields.io/badge/platform-Ubuntu%20Server-22d3ee?style=flat-square)

[Architecture](ARCHITECTURE.md) · [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) · [Engineering dashboard](https://scott-renny.github.io/dashboard/) · [License](LICENSE)

</div>

[Historical infrastructure host — Dell Latitude E7250](#historical-infrastructure-host--dell-latitude-e7250-infrastructure-server) · [Architecture](#architecture) · [Repository Scope](#repository-scope) · [Confirmed Current State](#confirmed-current-state) · [Phase 9 service acceptance — September 10/11, 2026](#phase-9-service-acceptance--september-1011-2026) · [Physical Upgrade Status](#physical-upgrade-status)

---

## Historical infrastructure host — Dell Latitude E7250 Infrastructure Server

Project Atlas documents the restoration and validation of a Dell Latitude E7250 originally used as the Ubuntu Server backbone for the former COC environment. The host remains in production during the DARKSTAR transition. Migration to the planned consolidated shared-services platform, including centralized SOC and security services, is planned but has not been completed or accepted.

This repository covers the laptop-based legacy platform. A historical 2U rack-server proposal was considered, but the current transition instead plans a consolidated shared-services platform. The physical laptop may eventually take on a dedicated recovery role, but only after independent pre-migration protection, accepted service migration, and approved rollback and retirement gates. No migration, retirement, disk sanitization or repurposing is claimed.

## Architecture

The host platform design, including the power-recovery flow, is in [ARCHITECTURE.md](ARCHITECTURE.md).

## Repository Scope

This repository covers the legacy infrastructure host platform: hardware restoration, operating-system baseline, networking readiness, cooling, local maintenance access, reliability testing, power resilience, and sanitized evidence.

Detailed application configuration and broader COC architecture remain outside this repository. This phase does not add new services, redesign the COC, or introduce historical rack-server proposal requirements.

## Historical validated baseline

The sanitized post-upgrade audit and September 2026 resilience validation confirm:

| Area | Confirmed state |
|---|---|
| Hardware | Dell Latitude E7250 |
| Processor | Intel Core i7-5600U (2 cores / 4 threads) |
| Memory | 16 GB DDR3L installed |
| System storage | Samsung 256 GB M.2 2242 SATA SSD retained |
| Operating system | Ubuntu Server 24.04.4 LTS |
| Kernel | Linux 6.8.0-137-generic at audit |
| Host role | COC infrastructure server |
| legacy server network | Wi-Fi at the September baseline; superseded December 19 by USB Gigabit Ethernet primary and Wi-Fi fallback |
| Remote administration | SSH active |
| Remote access | WireGuard and Tailscale present; external SSH/remote-development acceptance confirmed by the owner |
| Container runtime | Docker active; production containers configured to recover automatically |
| Power recovery | BIOS Wake on AC enabled and physically validated |
| Battery protection | Battery-backed graceful shutdown watchdog at 35% when AC is absent |
| Security maintenance | Ubuntu security updates automated; disruptive upgrades and reboots controlled |
| Observability | Prometheus, Node Exporter, and Grafana active at audit |
| Security monitoring | Wazuh components active at audit |
| Reverse proxy | Caddy active at audit |

Service names above are inventory and resilience evidence only; their detailed configuration belongs with the relevant COC service documentation.

## Phase 9 service acceptance — September 10/11, 2026

Nextcloud 34.0.3 file access and sync is complete on legacy server, with Tailscale private access through a canonical HTTPS hostname and Caddy, tested Restic backup and database restore, Wazuh FIM alert validation, EICAR-tested ClamAV, working 2FA and outbound email, configured Windows 11 and Windows 10 clients, and successful reboot persistence. Galaxy S25 and Tab A11 Nextcloud onboarding are intentionally deferred and are not Phase 9 blockers.

These service acceptance results come from the completed owner validation session. Detailed application operations belong in the [COC Phase 9 record](https://github.com/scott-renny/cyber-operations-center-engineering-program/tree/main/phases/phase-09-nextcloud). the legacy host remains operational; this milestone does not reopen its hardware scope. On December 12, 2026, existing Nextcloud was selected as the planned staging service for the legacy Windows 10 migration to primary Linux workstation. That statement describes the December 12 planning record; consult subsequent commissioning and migration records for later progress.

December 12, 2026: interactive SSH from the renamed Windows administration laptop passed over both LAN and the private overlay using the existing passphrase-protected key. Ubuntu 24.04.5 LTS and kernel 6.8.0-155 were observed at login. No server-side change or release upgrade was performed; this was a scoped access check, not a new service audit.

## Physical Upgrade Status

The project owner has confirmed that all planned physical upgrades, cleaning, and physical maintenance are complete:

- [x] 16 GB Timetec DDR3L memory installed.
- [x] Existing Samsung 256 GB SSD retained after compatibility review.
- [x] Internal hardware cleaning, inspection, and physical maintenance completed.
- [x] Cooling stand installed.
- [x] HP 230 wireless keyboard installed and validated at the local Ubuntu console.
- [x] External maintenance display path added.
- [x] Battery replaced.
- [x] Bottom cover replaced.

Completion above records installation status. Validation results remain separate unless supported by the system audit or published test evidence.

## Reliability and Unattended Operation

Before a three-week period away from home to support a new site and train managers and team leads, legacy server was specifically validated for unattended operation rather than expanded with new features.

The September 7, 2026 resilience milestone proved that:

- a normal reboot returns legacy server to an administrable state;
- restoring AC power after a shutdown causes the system to boot automatically without a physical power-button press;
- the laptop battery can act as a short-duration built-in UPS;
- `atlas-power-watch.timer` checks AC and battery state every minute and cleanly shuts down the host at 35% or below when AC is absent;
- SSH, Docker, systemd-networkd, Tailscale, WireGuard, and the watchdog return after reboot;
- the production Docker containers `daedalus-postgres`, `n8n`, `cadvisor`, `pihole`, and `dockge-dockge-1` recover automatically via `unless-stopped` restart policies;
- Pi-hole returns healthy after reboot;
- the host reaches a clean `running` systemd state with zero failed units;
- Ubuntu security maintenance is automated while potentially disruptive application, container, OS-release, firmware, and reboot changes remain deliberate.

The operating principle is simple: **recovery is automatic, security maintenance is automatic where safe, and potentially disruptive change is deliberate.**

See [docs/evidence/atlas-v1-resilience-validation-2026-09-07.md](docs/evidence/atlas-v1-resilience-validation-2026-09-07.md).

## Current Repo Phase

December 2026: preserve the operational legacy host pending validated migration, independent recovery planning and retirement authorization under DARKSTAR-GRC. December 19 access, wired networking and scoped storage/IDS recovery evidence is linked below; September service inventory is historical, not a current service health report.

the legacy host is **operational; the September 7, 2026 unattended-operation milestone is complete and closed**. The owner also confirmed successful external-network SSH and remote-development acceptance. Optional evidence and additional validation follow-up do not reopen this milestone or imply those additional tests have passed.

The Definition of Done is maintained in [docs/atlas-v1-completion.md](docs/atlas-v1-completion.md).

## Evidence

- [Sanitized build and restoration photographs](docs/evidence/atlas-v1-build-evidence.md)
- [Sanitized post-upgrade audit summary](docs/evidence/atlas-v1-after-audit.md)
- [legacy server resilience validation — 2026-09-07](docs/evidence/atlas-v1-resilience-validation-2026-09-07.md)
- [Wired network, storage recovery and IDS restoration — 2026-12-19](docs/evidence/atlas-v1-wired-network-and-storage-recovery-2026-12-19.md)

The terminal screenshots in the evidence gallery document the earlier Ubuntu 22.04 / 8 GB baseline. They are historical “before” evidence and are not the finished legacy server state.

## Optional Follow-up — Non-blocking

1. Record SSD health evidence.
2. Establish idle and sustained-load temperature baselines.
3. Record cooling stand and local display validation.
4. Finish any remaining lid-close and suspend/hibernate checks for server duty.
5. Complete an extended reliability test and document the outcome.
6. Record final component details, photographs, and known limitations.

## Storage Decision

A WD Blue SA510 1 TB M.2 SATA SSD was evaluated but found to use the 2280 form factor. legacy server uses a 2242 mounting position, so the replacement drive was not installed.

The operational Samsung 256 GB M.2 2242 SATA SSD remains in service. A larger compatible SSD will only be considered if measured usage justifies the cost.

See [hardware/storage-decision.md](hardware/storage-decision.md).

## Project Boundaries

### Legacy host

- Dell Latitude E7250 platform
- Ubuntu Server host readiness
- completed physical restoration
- Wired Ethernet and Wi-Fi fallback validation
- cooling and reliability validation
- unattended power recovery and graceful battery shutdown
- local maintenance access
- sanitized rebuild and closeout evidence

### Not This Phase

- historical rack-server proposal or 2U rack hardware
- Kubernetes expansion
- new COC applications
- major service redesigns
- detailed service configuration
- unrelated homelab expansion

## Privacy

Public evidence must not expose usernames, hostnames, IP or MAC addresses, Wi-Fi details, serial numbers, service tags, order details, SSH fingerprints, tokens, or credentials. Crop or redact product and installation images before publication.

## License

This project is licensed under the MIT License.

## December 18 scoped monitoring checkpoint

The central security manager on the legacy host remains operational. The Windows endpoint agent was upgraded to match the manager, registered under its standardized identity, validated with a controlled Sysmon alert and manager-side FIM scan records, and then connected through the existing private overlay. A manager metadata synchronization issue cleared after a controlled restart; stale endpoint registrations were removed only after replacement validation (disconnected obsolete desktop registration removal does not imply physical retirement). See the Windows endpoint baseline. Project Daedalus and n8n are retired by owner decision effective December 18, 2026; physical decommissioning remains unverified, and historical records and required data must be preserved. [Kestra Core OSS](https://github.com/scott-renny/darkstar-labs/blob/main/docs/automation-platform.md) is selected for future automation on the separate planned automation platform; it is not deployed. No legacy server retirement, broader health audit, independent restore or off-site monitoring validation is claimed.

## December 19 scoped monitoring follow-up

primary Linux workstation was enrolled with the existing manager and validated via the private overlay. A controlled manager restart resolved initial metadata/database and group-registration errors; the manager, indexer and dashboard reported active, both endpoint agents were active, and primary Linux workstation FIM timestamps and subsequent alerts were received. No manual database edits or enrollment-listener changes. Subsequent controlled endpoint reboot passed: both endpoint agents remained active, central services active, fresh primary Linux workstation FIM timestamps and 32 post-boot alerts verified. Broader assurance remains open. See the primary Linux workstation commissioning record. legacy server remains the interim manager until the planned shared-services platform migration is separately validated.

## December 19 wired networking and recovery

USB 3.0 Gigabit Ethernet is now primary, with Wi-Fi retained as a higher-metric fallback. Native driver, IPv4 routing, Internet/DNS and private-overlay SSH were tested; a controlled interface-down/up exercise preserved access and restored primary routing. An unexpected external-media USB disconnect was recovered with offline ext4 verification and controlled repair; Docker and Hestia automation returned and approximately 213 GiB was reclaimed (98% → 92% utilization). Suricata was moved from its previously disruptive Wi-Fi capture path to passive Ethernet monitoring and is active/enabled. [Scoped acceptance record](docs/evidence/atlas-v1-wired-network-and-storage-recovery-2026-12-19.md) documents the incident, controls, limitations and rollback. Legacy dashboards are planned for retirement/modernization; no dashboard remediation or planned shared-services platform migration was performed.

## December 20 — operational monitoring and firewall maintenance

[Scoped validation record](docs/evidence/atlas-v1-monitoring-firewall-2026-12-20.md): corrected a recurring JSON decoder error, tuned narrowly bounded expected discovery detections, and replaced the firewall's nontransactional implementation without changing the effective access policy. Both IPv4 and IPv6 policy equivalence, rollback and service health were verified. The the legacy host remains production infrastructure for the expected 8–12-month transition, until the successor is implemented, validated and accepted. The December 20 work preceded the separate [Wazuh 5 production acceptance](docs/evidence/atlas-v1-wazuh5-2026-12-21.md).

## December 21–22 — Wazuh 5 production acceptance

The owner completed a clean, coordinated Wazuh 5.0.0 deployment on legacy server, primary Linux workstation and Windows endpoint, with final acceptance on December 22 UTC (December 21 local). All three agents delivered fresh telemetry, the central cluster was healthy, and scoped antivirus and network-sensor ingestion tests passed. All 21 inspected retention assignments were verified after reconciliation. The historical Wazuh 4/Filebeat stack and identified migration artifacts were retired; earlier custom detection definitions are reference material, not deployed Wazuh 5 detection content.

The the legacy host remains in production infrastructure until its successor is commissioned, validated and accepted. Ongoing work includes independently recoverable backups, coordinated signed package updates, observed retention rollover/expiry, and further version-specific detection validation. [Sanitized acceptance evidence](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-wazuh5-2026-12-21.md) · [Technical journal](https://scott-renny.github.io/journal/wazuh5-production-acceptance.html).

## December 21–22 — full production maintenance acceptance

Post-Wazuh maintenance, targeted application updates, legacy service retirement, retention tuning and controlled reboot passed scoped acceptance. Final root utilization 25% (161 GiB available); 19 running containers, 18 active images, two in-use volumes, 15 protected services active and zero failed units. The remaining legacy network visibility service and DNS dependency were preserved and hardened within scope. the legacy host remains in production; independent recovery, external storage capacity and ongoing maintenance remain open. [Detailed evidence](docs/evidence/atlas-v1-production-maintenance-2026-12-22.md).

## December 24 — storage optimization checkpoint

December 24 interim storage optimization: 1,042.916 GiB (1.019 TiB) comparable net logical media reduction after counted additions; external volume utilization 92% → 63% (rounded df, ~300 GiB → 1.4 TiB available). Six of eight series and all 450 original oversized movie candidates accounted for; 37 episode mappings pending. Zero failed systemd units at checkpoint. Independent recovery, playback and final capacity reconciliation remain open. [Evidence and limitations](docs/evidence/atlas-v1-storage-optimization-2026-12-24.md).

## December 26 — Suricata 8 scoped production acceptance

Upgraded the wired passive IDS to Suricata 8.0.9; observed central telemetry fell from 78,979 to 5,310 events across comparable 15-minute durations (93.28%, not traffic-normalized). Controlled benign detection passed (0 negative, 3 positive locally and centrally), production rules restored (53,822, zero failed/skipped), scheduled rotation and collector continuity verified, and daily maintenance enabled after a scoped recovery rehearsal. No firewall policy change or IPS activation. Independent recovery, first scheduled update, wider capture and reboot/retention assurance remain open. [Sanitized evidence](docs/evidence/atlas-v1-suricata8-2026-12-26.md).

![Recorded central IDS event volumes: 78,979 before and 5,310 after, across equal 15-minute windows](docs/assets/ids-event-volume-2026-12-26.svg)

*Historical observed comparison. The 93.28% event-count reduction is not traffic-normalized and is not a quantified reduction in security risk.*

## December 27 follow-up

[Suricata 8 acceptance follow-up](docs/evidence/atlas-v1-suricata8-2026-12-26.md#december-27-follow-up): initial scheduled maintenance succeeded in 19 seconds, 53,822 rules; no changed-rule deployment claim. Local connected route preference and reported adapter duplex require separate investigation. legacy server remains production. primary Linux workstation commissioning record.

## Latest security acceptance

- [Selective IPS and central telemetry acceptance — 2026-12-28](docs/evidence/atlas-v1-selective-ips-2026-12-27.md) — scoped technical acceptance; broader assurance, retention and recovery remain open.

[December 28 Wazuh capacity and retention assessment](docs/evidence/atlas-v1-wazuh-capacity-audit-2026-12-28.md) — read-only scope; retention effectiveness and signature review remain open.
