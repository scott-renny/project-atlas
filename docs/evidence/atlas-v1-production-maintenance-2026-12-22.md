# Atlas v1 — production maintenance acceptance, December 21–22, 2026

**Disposition:** Scoped technical acceptance passed. Atlas v1 remains active production infrastructure; a successor is planned but not commissioned. This is the post-Wazuh maintenance record, not a second Wazuh migration, a compliance certification or proof of disaster recoverability.

## Scope and verified outcome

Owner-executed maintenance and supplied terminal/dashboard results, ending December 22, 2026 at 06:48 UTC. The [Wazuh 5 acceptance](atlas-v1-wazuh5-2026-12-21.md) is a separate record. Commands and raw operational details remain in restricted evidence.

| Measure | Final observation |
|---|---|
| Root filesystem | 54 GiB used, 161 GiB available, 25% reported utilization; approximately 92 GiB reclaimed across the broader maintenance session (146 GiB used at initial assessment; rounded figures include earlier Wazuh cleanup) |
| Media filesystem | 3.6 TiB ext4; 300 GiB available, 92% reported utilization; mounted correctly |
| Docker | 19/19 expected containers running; 18 distinct active images; 2 active local volumes; no reclaimable unused image/volume or build-cache space reported |
| Protected host services | 15/15 active after final cleanup; zero failed systemd units |
| Monitoring | Three Wazuh agents reporting fresh telemetry, owner verified after maintenance; Suricata log continuity and post-rotation ingestion checked |
| Integrity | 15 final maintenance evidence checksums verified, plus separately verified Wazuh reference and acceptance sets (11 files); configuration and firewall policy persistence checked |

## Engineering changes

- Assessed all 19 production containers using pulled image identity rather than confusing registry manifest digests with local image identifiers. Updated 12 container instances (including shared Nextcloud app/cron image and database, Pi-hole, and eight application containers); retained seven instances on their existing configured images. No indiscriminate update or prune. Preserved recovery images and quiescent application-state archives during updates.
- Nextcloud advanced to 34.0.7; app and cron share the candidate, PostgreSQL 17.12 rebuilt image accepted, Redis retained. Application status normal, 133 database tables retained, recent cron execution, ClamAV socket PONG, HTTPS status verified. Not an authenticated file-sync or new antivirus upload test.
- Pi-hole advanced to 2026.12.0 (core 6.7, web 6.6.2, FTL 6.9.1). All 19 local DNS records preserved, 12/12 server-side UDP/TCP resolution checks over LAN and private-overlay listener addresses passed, blocklist response demonstrated; DNS/DHCP/NTP policies and network bindings unchanged. Retained as an active dependency rather than retiring it.
- Application changes used targeted stop/archive/recreate/validate sequences. Two Trailarr profiles, 1,130 media records and two connections remained; a temporary read-only media mount during migration was restored after verification. Cleanuparr dry-run and all 11 captured policy groups remained intact. Notifiarr generic client identity and restrictive configuration permissions verified; no plaintext credentials shared.
- Retired obsolete legacy dashboard portal, one dedicated HTTPS route and historical dashboard/configuration artifacts; remaining 18 adapted proxy routes unchanged. Kept the current reverse proxy and approved application endpoints. Disabled unused infrastructure activations and removed unused NVMe CLI/library after simulated package checks; retained installed infrastructure dependencies and root/storage mounts. Historical monitoring inventory is not current deployment guidance.
- Hardened the legacy network visibility runtime to a dedicated service account and limited capability set, with restrictive systemd sandboxing. Local API health responded 200; protected status returned 401 without authentication. No NOSTROMO redeployment or full authentication/authorization test implied.
- Journal retention bounded by 1 GiB and 30-day age settings. Suricata EVE/fast/stats use native reopen after rename, daily normal rotation, hourly evaluation, 250 MiB maxsize and seven rotations with delayed compression. Diagnostic log split to its own 25 MiB copytruncate policy because native reopen and SIGHUP did not reopen that descriptor. Controlled reboot resolved the outstanding descriptor condition; production EVE continued. Size checks are periodic, not hard caps, and seven rotations are not guaranteed seven days; actual ongoing expiry and copytruncate loss risk remain to be observed.
- Controlled final reboot; remote SSH reconnected, expected containers and protected services recovered, current custom IPv4/IPv6 firewall rules and priority preserved. No additional detection rule weakening or firewall-policy change was required.

## Cleanup and evidence

After scoped acceptance and owner's cleanup authorization, 15 obsolete images, 11 unused rollback images, obsolete rollback tags, two unreferenced historical PostgreSQL volumes, ten temporary recovery archives (3.569 GiB) and 79 identified temporary maintenance directories were removed. No production volumes removed. A stale crontab installer-header reference was resolved by reinstalling identical job contents through the supported crontab command. Historical Hestia recovery archives and media snapshots were retained; they are not independent, verified backups. Ordinary deletion is not certified secure erasure.

Restricted, checksummed engineering evidence remains on Atlas; the GRC record tracks change acceptance and outstanding risk. Public evidence excludes raw events, credentials, private addresses, topology and detailed operational configuration.

## Boundaries and next work

- Independent application-consistent recovery and measured restore time/recovery point remain unverified. Local rollback artifacts have been retired; prioritize independent protection before future disruptive changes or migration.
- Media storage remains at 92% and the earlier USB failure cause is unresolved. Preserve the mount guard; monitor capacity and storage errors.
- Validate longer-term retention, signed update coverage, Wazuh custom detection equivalence, application functional workflows beyond the observed HTTP/startup/database checks, and legacy overlay identity disposition.
- No HOST-01 cutover, NOSTROMO deployment, full authenticated media playback/transcode, internal-only workflow execution, comprehensive vulnerability scan or formal conformity is claimed.

[Engineering journal](https://scott-renny.github.io/journal/atlas-production-maintenance.html) · [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) · [Governance methodology](https://scott-renny.github.io/governance/).
