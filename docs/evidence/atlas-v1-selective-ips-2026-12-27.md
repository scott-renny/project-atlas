# Selective IPS and central security telemetry — December 27–28, 2026

**Disposition:** Scoped technical production acceptance, not an independent audit or full control sign-off. Atlas v1 remains operational until successor migration and validation.

## Linux prevention

Following the [passive Suricata 8 acceptance](atlas-v1-suricata8-2026-12-26.md), the passive inventory (53,822 rules) was preserved alongside a distinct, scoped prevention policy of ten approved signatures. Two controlled local prevention events matched exactly centrally; one additional event from MAIN-01 also matched with correct attribution. Benign controls passed. Both Linux systems passed controlled reboot and policy reconciliation checks. Signature review is audit-only; no automatic promotion into blocking.

## Windows central telemetry

| Control | Observed scope |
|---|---|
| Defender | Exact 1116/1117 detection/remediation correlation through original event XML |
| Firewall | Custom decoder tested before promotion; 2/2 selected native drop records matched initially |
| Reboot | 8/8 selected native drop records correlated; excluded multicast records absent in scoped comparison |
| ASR | 7/7 configuration event records correlated, not proof of rule trigger or enforcement |
| Final collection change | 3 fresh events received; no historical replay observed in the sample |

The central index was green and protected Wazuh/Suricata services were active at recorded checkpoints; no failed units were reported. No automatic response was added.

## Limits

Linux prevention remains selective, with fail-open availability behavior and no claim of full transit, encrypted or container traffic coverage. Windows collection is selected native firewall telemetry, not complete WFP auditing. Final collector revision tested through service restart, not a second reboot; extended interruption/rotation recovery, central retention expiry, changed-rule failure and independent backup/restore remain open. Prior routing and hardware findings remain separate.

[MAIN-01 acceptance](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/operations/selective-ips-acceptance-2026-12-27.md) · [LT-01 acceptance](https://github.com/scott-renny/darkstar-lt-01/blob/main/docs/security-hardening-2026-12-28.md) · [Program summary](https://github.com/scott-renny/darkstar-labs/blob/main/docs/security-maintenance-closeout-2026-12-28.md).

Raw evidence is retained privately on operational systems; this public record excludes addresses, identifiers, rules, detailed paths and raw data.

## December 29 — Scheduled governance drift detection and reconciliation

Scheduled passive IDS maintenance completed successfully. A subsequent independent IPS governance audit returned review required for three of ten approved upstream signatures; all ten local blocking rules and the approved manifest matched their previous integrity checks. The inline service remained running. Review established the three upstream differences were metadata-only; the owner approved exact reconciliation. No matching conditions, rule actions or signature revisions changed. Seven rules remained unchanged, eight governance self-tests passed, and the complete candidate configuration loaded ten rules with zero failures/skips. The configuration test was not an inline blocking test.

The approved artifacts were backed up, updated and reloaded through the live IPS control interface. Inline capture mode, ten-rule inventory, both sensor process identities and configuration were preserved. The governance audit returned success, both integrity checks passed, all protected services were active and zero units remained failed. The failure was not cleared without review. No firewall change, automatic promotion, sensor restart or reboot occurred.

Disposition: scoped drift detection and metadata reconciliation passed. No new live positive/negative blocking test, failure rollback execution, independent restore, broader traffic coverage or future maintenance guarantee is claimed. Source details and approval artifacts remain restricted.
