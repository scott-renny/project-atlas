# Atlas v1 Architecture

This document describes the **host platform** of Atlas v1: the hardware, operating system, remote access, container runtime and the power-recovery behaviour that keeps the machine running unattended. It summarizes what the [README](README.md), the [project overview](docs/project-overview.md) and the [evidence](docs/evidence/) already establish.

Detailed application configuration (Nextcloud, Pi-hole, n8n and so on) and the broader COC design are deliberately out of scope here. They are documented in the [Cyber Operations Center Engineering Program](https://github.com/scott-renny/cyber-operations-center-engineering-program).

## Platform stack — historical September baseline

```mermaid
flowchart TB
    subgraph HW["Hardware: Dell Latitude E7250"]
        CPU["Intel Core i7-5600U<br/>16 GB DDR3L"]
        SSD["Samsung 256 GB M.2 2242 SATA SSD"]
        BAT["Replacement battery<br/>(short-duration built-in UPS)"]
        BIOS["BIOS: Wake on AC enabled"]
    end

    subgraph OS["Ubuntu Server 24.04.4 LTS"]
        SYSD["systemd<br/>atlas-power-watch.timer"]
        NET["Wi-Fi network path<br/>(September historical baseline)"]
        UPD["Automated security updates<br/>deliberate upgrades and reboots"]
    end

    subgraph ACCESS["Remote administration"]
        SSH["SSH"]
        WG["WireGuard"]
        TS["Tailscale"]
    end

    subgraph RUNTIME["Container runtime"]
        DOCKER["Docker<br/>unless-stopped restart policies"]
    end

    subgraph SERVICES["Services observed at audit<br/>(configuration documented elsewhere)"]
        OBS["Prometheus, Node Exporter, Grafana"]
        SEC["Wazuh components"]
        PROXY["Caddy reverse proxy"]
        CTR["Containers: daedalus-postgres, n8n,<br/>cadvisor, pihole, dockge"]
    end

    HW --> OS
    OS --> ACCESS
    OS --> RUNTIME
    RUNTIME --> CTR
    OS --> OBS
    OS --> SEC
    OS --> PROXY
```

| Layer | Component | Role |
|---|---|---|
| Hardware | Dell Latitude E7250, i7-5600U (2 cores / 4 threads), 16 GB DDR3L | COC infrastructure server |
| Storage | Samsung 256 GB M.2 2242 SATA SSD | System disk. A 1 TB 2280 drive was bought but does not fit the 2242 slot ([storage decision](hardware/storage-decision.md)) |
| Network | Wi-Fi only at September audit | Superseded December 19 by USB Gigabit Ethernet primary and Wi-Fi fallback |
| Operating system | Ubuntu Server 24.04.4 LTS | Host baseline |
| Remote access | SSH, WireGuard, Tailscale | Private administration. External SSH and remote-development acceptance confirmed by the owner |
| Containers | Docker | Production containers recover automatically via `unless-stopped` |
| Observability and security | Prometheus, Node Exporter, Grafana, Wazuh, Caddy | Active at the time of the audit. Inventory only; service-level design lives in the COC repository |

## Power and recovery flow

Atlas was validated for unattended operation on September 7, 2026 ([evidence](docs/evidence/atlas-v1-resilience-validation-2026-09-07.md)). The laptop battery acts as a short-duration UPS and a systemd timer protects the filesystem when the battery runs low.

```mermaid
flowchart TD
    A["AC power lost"] --> B["Atlas runs on battery"]
    B --> C{"atlas-power-watch.timer<br/>(checks every minute)<br/>AC absent and battery at or below 35%?"}
    C -- "No" --> B
    C -- "Yes" --> D["Clean shutdown"]
    B -- "AC restored in time" --> G["Normal operation continues"]
    D --> E["AC restored"]
    E --> F["BIOS Wake on AC<br/>powers the host on automatically"]
    F --> H["Ubuntu boots"]
    H --> I["SSH, Docker, systemd-networkd,<br/>Tailscale, WireGuard and the watchdog return"]
    I --> J["Containers restart<br/>(unless-stopped)"]
    J --> K["Clean 'running' systemd state,<br/>zero failed units"]
```

A normal reboot follows the same path from "Ubuntu boots" onward, and the host returns to an administrable state.

## Maintenance policy

Preserve the legacy host until successor acceptance and recovery requirements are satisfied. Tailscale remains interim pending future validated NetBird migration. Do not infer current service health from the September inventory.

> Recovery is automatic, security maintenance is automatic where safe, and potentially disruptive change is deliberate.

| Change type | Handling |
|---|---|
| Ubuntu security updates | Automated |
| Application, container, OS-release and firmware changes | Deliberate |
| Reboots | Deliberate |
| Networking and power-management changes | Require a rollback path and local access, because they can interrupt remote access |

## Design decisions

- **Reuse before adding.** The resilience milestone used existing hardware (the battery) and native platform features (BIOS Wake on AC, systemd timers, Docker restart policies) rather than new tooling.
- **Keep the SSD.** The existing 256 GB drive stays in service. A larger drive will be considered only if measured usage justifies it.
- **Wired primary, wireless fallback.** A USB Gigabit Ethernet adapter was added December 19, replacing the earlier Wi-Fi-only decision; retain native Netplan and the existing private-overlay path.
- **Host platform only.** Service configuration stays with each service's own documentation, so this repository does not duplicate it.

## Known limitations

- Integrated Ethernet remains unavailable; the USB adapter is primary and Wi-Fi fallback was tested for interface loss. Duplex, sustained throughput, gateway-only failures and post-change reboot remain unverified.
- A single laptop is the single host. The battery provides short-duration backup only.
- Optional follow-up evidence is **not** reported as passed: SSD health, idle and sustained-load temperatures, cooling-stand and local-display validation, lid-close and suspend/hibernate checks, and an extended reliability test.
- Atlas v2 (2U rack replacement) was a historical proposal. Current successor planning is [DARKSTAR-HOST-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/host-01-scope.md), the consolidated shared homelab and centralized SOC/security host; migration and retirement remain pending.

## Related documents

- [README](README.md)
- [Project overview](docs/project-overview.md)
- [Atlas v1 completion record](docs/atlas-v1-completion.md)
- [Resilience validation, 2026-09-07](docs/evidence/atlas-v1-resilience-validation-2026-09-07.md)
- [Post-upgrade audit summary](docs/evidence/atlas-v1-after-audit.md)
- [Hardware notes](hardware/)

## Planned hardware lifecycle — December 18, 2026

The legacy host remains operational. After independent recovery protection, successful HOST-01 service migration and the approved rollback period, assess the existing laptop for reuse in a dedicated recovery role rather than disposing of it. Verify hardware condition, safe power/reboot behavior, clean supported OS commissioning, new dedicated backup media and isolated management/restore tests. Preserve historical platform records; do not infer that prior Nextcloud or backup milestones represent current recoverability. Deployment details and recovery acceptance remain governed by private DARKSTAR-GRC. [Recovery lab plan](https://github.com/scott-renny/darkstar-labs/blob/main/docs/recovery-pilot.md). No live changes or purchases.

## Current networking — December 19, 2026

```mermaid
flowchart LR
  A["Atlas v1"] -->|"Metric 100; DHCP"| E["USB 3.0 Gigabit Ethernet (primary)"]
  A -->|"Metric 600; static address"| W["Wi-Fi (fallback)"]
  E --> G["LAN gateway"]
  W --> G
  E -.-> S["Suricata passive IDS"]
  A --> T["Private overlay / SSH"]
```

See [scoped acceptance and recovery evidence](docs/evidence/atlas-v1-wired-network-and-storage-recovery-2026-12-19.md). The interface-down/up test verified routing fallback and timed recovery, not continuous security coverage on both paths or end-to-end high availability. The external media storage remains a separate dependency protected by the pre-start mount guard.

## Current monitoring architecture — December 21–22, 2026

The security monitoring inventory above describes the historical audit. Wazuh 5 now uses native manager/indexer/dashboard components and a distinct local agent, with two remote endpoint agents on the approved private overlay. Backend listeners remain local; legacy transport and Filebeat are retired. See [production acceptance](docs/evidence/atlas-v1-wazuh5-2026-12-21.md).

## Current production baseline — December 22, 2026

The September service lists above are historical. Current host uses Docker/Compose, Caddy, Pi-hole, Nextcloud, the Hestia application stack and Dockge; legacy NetWatch remains operational with a dedicated restricted identity. Wazuh 5, Suricata, auditd, Fail2ban and ClamAV remain active. Legacy portal route removed; remaining proxy routes preserved. Retired monitoring/automation components are not part of this baseline. The host and media filesystems remain separate, with boot/mount checks retained. [Current scoped evidence](docs/evidence/atlas-v1-production-maintenance-2026-12-22.md).

## Current IDS architecture — December 26, 2026

Suricata 8.0.9 operates as a passive AF_PACKET sensor on the primary wired interface. Selected EVE JSON events are consumed by the Wazuh local collector and indexed centrally; local diagnostic statistics are retained separately. A staged ET Open maintenance workflow validates rules, preserves local detections, performs live reload only when necessary, and uses a pending transaction marker for recovery. Scheduled rotation reopens event logs and collector continuity was verified. This is not an inline IPS, network-wide sensor or assurance of visibility on fallback/overlay/container interfaces. The existing access policy is unchanged. [Scoped acceptance](docs/evidence/atlas-v1-suricata8-2026-12-26.md).
