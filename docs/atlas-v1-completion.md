# Atlas v1 Platform Validation and Closeout

## Operational Milestone — Complete

The September 7, 2026 unattended-operation milestone is closed and Atlas v1 is operational. The owner also confirmed successful external-network SSH and remote-development acceptance. Unchecked items below remain transparent, optional follow-up; they are not claims of failed readiness or completed tests and do not reopen the operational milestone.

## Phase Goal

Validate and document the completed Atlas v1 physical build as a reliable Ubuntu infrastructure platform without expanding into Atlas v2 or adding new COC services.

## Evidence Rules

A checklist item may be marked complete when supported by:

- the supplied system audit;
- the owner's explicit confirmation of the relevant installation or validation; or
- dated, sanitized validation evidence.

Physical installation and operational validation are tracked separately.

## Definition of Done

### 1. Repository Accuracy

- [x] Atlas v1 and Atlas v2 are clearly separated.
- [x] The historical operating system baseline is recorded as Ubuntu Server 24.04.4 LTS; December 12 access observed 24.04.5 LTS.
- [x] Physical restoration, cleaning, and maintenance are recorded as complete.
- [x] The current state is operational with the unattended-operation milestone complete.
- [ ] Final component details, specifications and known limitations are recorded.

### 2. Completed Physical Build

The owner confirms completion of all planned physical upgrades, cleaning, and physical maintenance:

- [x] 16 GB Timetec DDR3L memory installed.
- [x] Internal hardware cleaning, inspection, and physical maintenance completed.
- [x] Samsung 256 GB M.2 2242 SATA SSD retained.
- [x] Cooling stand installed.
- [x] HP 230 wireless keyboard installed.
- [x] External maintenance display path added.
- [x] Battery replaced.
- [x] Bottom cover replaced.

### 3. Host Evidence

- [x] Add a sanitized post-upgrade system summary.
- [x] Record CPU and installed-memory recognition from the supplied audit.
- [x] Record disk layout, filesystem usage, and mount points from the supplied audit.
- [ ] Record SSD health evidence without serial numbers or other identifiers.
- [x] Record the firmware version from the supplied audit.
- [ ] Record whether the firmware age is an accepted limitation.

### 4. Networking and Remote Administration

- [x] Record that SSH was active during the audit.
- [x] Record that WireGuard was active during the audit.
- [x] Record the original Wi-Fi-only baseline (superseded December 19).
- [x] Install USB 3.0 Gigabit Ethernet and validate native driver, DHCP, preferred IPv4 routing, DNS and private-overlay SSH.
- [x] Confirm the Wi-Fi address-assignment method (static) and higher-metric fallback.
- [x] Verify software interface-down failover and timed restoration of Ethernet priority. Post-change reboot and sustained throughput not tested.
- [x] Confirm SSH key-based administration from another LAN machine (December 12 scoped access check).
- [x] Confirm the remote-access path without publishing addresses, keys, or fingerprints (owner-confirmed external SSH/remote-development acceptance).

### 5. Server-Duty Power Behavior

- [x] Replacement battery installed.
- [ ] Confirm lid close does not suspend the host.
- [ ] Confirm suspend and hibernate behavior is intentionally configured.
- [x] Confirm a clean reboot returns the host to an administrable state.
- [x] Record behavior after AC loss and restoration where safely testable.
- [x] Record battery condition relevant to server duty.
- [x] Configure and validate graceful shutdown on battery depletion while AC is absent.

Validated 2026-09-07:

- BIOS `Wake on AC` was enabled and physically tested by restoring AC without pressing the power button; Atlas booted automatically.
- A normal reboot returned the host to an administrable state with the system reported as `running` and zero failed systemd units.
- The replacement battery is used as the built-in short-duration UPS.
- Measured battery health was approximately 81.8% of design capacity at validation time.
- `atlas-power-watch.timer` runs every minute and selects a clean shutdown when AC is absent and battery charge reaches 35% or below.
- The watchdog decision logic was validated safely without intentionally draining the battery to the shutdown threshold.
- Core host services and production Docker containers recovered automatically after reboot and restored-AC boot.

See [Atlas v1 Resilience Validation — 2026-09-07](evidence/atlas-v1-resilience-validation-2026-09-07.md).

### 6. Cooling and Reliability

- [x] Cooling stand installed.
- [ ] Record idle temperatures after a stable settling period.
- [ ] Record temperatures during a repeatable sustained-load test.
- [ ] Record cooling-stand operation under test.
- [ ] Confirm the host remains responsive without thermal shutdowns or throttling.
- [ ] Complete and record an extended reliability run.

### 7. Local Maintenance Access

- [x] Wireless keyboard installed.
- [x] External maintenance display path added.
- [x] Record successful HP 230 keyboard operation at the local Ubuntu console (2026-08-28).
- [ ] Record successful local display operation.
- [x] Add sanitized photographs of the completed installation and historical baseline.
- [ ] Record the known USB-port limitation and its current operational impact.

### 8. Closeout

- [x] Physical repairs, upgrades, cleaning, and maintenance complete.
- [ ] Add missing model and specification details for completed components.
- [ ] Add a short rebuild-oriented hardware and host summary.
- [ ] Review all public evidence for sensitive data.
- [ ] Update the changelog and tag the Atlas v1 platform baseline.

## Audit-Supported Current State

The supplied post-upgrade audit confirms:

- Dell Latitude E7250;
- Ubuntu Server 24.04.4 LTS;
- kernel 6.8.0-137-generic;
- Intel Core i7-5600U with four logical CPUs;
- approximately 16 GB of installed memory;
- retained Samsung system SSD;
- 20 days of uptime at collection;
- SSH, Docker, WireGuard, Caddy, Prometheus, Node Exporter, Grafana, and Wazuh components active;
- Wi-Fi was the primary LAN path at collection.

The September 7 resilience validation additionally confirms clean reboot recovery, automatic boot after AC restoration, battery-backed graceful shutdown logic, persistence of core host services, automatic recovery of the production Docker containers, and a clean systemd state after reboot.

The audit and resilience test do not establish long-term Wi-Fi test results, temperature results, SSD health, or all remaining local-console test results.

## Evidence Record Template

```markdown
### <validation name>

- Date:
- Result: pass / fail / deferred
- Method:
- Sanitized evidence:
- Known limitations:
- Follow-up:
```

Do not publish usernames, hostnames, addresses, MAC addresses, Wi-Fi details, serial numbers, service tags, SSH fingerprints, private keys, tokens, credentials, or unreviewed terminal output.

## Optional Follow-up Execution Order

1. Record the installed physical component details.
2. Validate local display access; keyboard validation is complete.
3. Wired primary / Wi-Fi fallback validated December 19; see the [scoped evidence](evidence/atlas-v1-wired-network-and-storage-recovery-2026-12-19.md).
4. Validate storage health and free space.
5. Measure temperatures and sustained-load behavior.
6. Finish any remaining lid/suspend power-management checks; reboot and AC-restoration recovery are complete.
7. Run extended reliability testing.
8. Reconcile final evidence, and known limitations.
9. Tag the completed Atlas v1 platform baseline.

Network and power-management changes can interrupt access. Atlas v1 now prefers Ethernet with Wi-Fi fallback; keep a rollback path and local recovery access for disruptive network changes.

## Transition boundary

The completed September milestone is not reopened. Retirement requires separately verified migration, recovery and owner authorization; no retirement is claimed.

### Ongoing production responsibilities — December 20

The historical platform closeout does not end production maintenance. Atlas remains operational for an expected additional 8–12 months, until validated successor acceptance. Continue patching, security monitoring, recovery and governed changes; [December 20 monitoring and firewall evidence](evidence/atlas-v1-monitoring-firewall-2026-12-20.md) records scoped remediation, not comprehensive acceptance. [Major-version migration](https://github.com/scott-renny/project-atlas/issues/9) is scheduled as a separate planned project.

## December 22, 2026 production maintenance checkpoint

The later [production maintenance acceptance](evidence/atlas-v1-production-maintenance-2026-12-22.md) verifies controlled reboot, 19 containers, 15 protected services, scoped functional and security checks and approved cleanup. This does not reopen the September milestone or authorize hardware retirement. Independent recovery and successor acceptance remain required.
