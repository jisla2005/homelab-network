# Backup engineering and disaster recovery

**Status at December 13, 2026:** Cross-host configuration recovery conditionally accepted; production freshness instrumentation deployed and preflight accepted, first scheduled instrumented capture pending.

## Architecture and coverage

```mermaid
flowchart LR
    A[Primary applications and configs] --> SA[Local application-aware stage]
    B[Secondary applications and configs] --> SB[Local application-aware stage]
    NA[Native HA and Immich artifacts] --> SA2[Primary backup selection]
    SA --> SA2
    NB[Native Omada artifacts] --> SB2[Secondary backup selection]
    SB --> SB2
    SA2 ==>|Restic over restricted SFTP| RB[(Primary-origin repository on secondary)]
    SB2 ==>|Restic over restricted SFTP| RA[(Secondary-origin repository on primary)]
```

Each host writes its own encrypted Restic format-2 repository on the other host, using restricted SFTP accounts and separate repository passwords. The local stage and selected host configuration are captured before replication. A shared per-host lock serializes application captures, cross-host replication and maintenance; systemd orders capture before replication but does not require capture success as a prerequisite. This distinction motivated invocation-aware freshness validation. Native application jobs run on their own schedules.

| Capture domain | Artifact class / purpose |
| --- | --- |
| Primary Vaultwarden | SQLite database backup and associated files archive |
| Primary Kuma / AdGuard | Application data archives |
| Primary Jellyfin / Nginx Proxy Manager | Configuration trees, group publication marker |
| Secondary Portainer / Omada / AdGuard | Application data archives |
| Native HAOS | Encrypted native archive, local and SMB destination |
| Native Immich | Compressed PostgreSQL dump |
| Native Omada | Controller backup artifact |
| Host reconstruction | Packages, accounts/groups, Python, libvirt, Samba and kiosk inventories as applicable; selected configuration |

Staging and native artifacts are distinct; a file's presence alone does not certify freshness or application-level recoverability. Archive and database recovery evidence has narrower scope than the complete user workflow. The two repositories are co-located and neither immutable nor a complete host image. Raw HA VM disk/NVRAM/TPM and DAS bulk user assets are not independently protected by this design.

## Retention and repository verification

The cross-host configuration retention policy keeps 14 daily, 8 weekly, 12 monthly and 2 yearly snapshots; separately protected checkpoints are exempt from ordinary retention. Daily capture/replication and weekly maintenance are scheduled. Four protected snapshots survived the December 12 maintenance test; exemption does not make them immutable. Degraded-only snapshot retention semantics remain under design.

| Evidence from December 12–13 | Primary origin | Secondary origin | Combined / result |
| --- | ---: | ---: | --- |
| Snapshots at December 13 audit | 20 | 16 | 36 |
| Data packs fully read and verified | 749 | 238 | 987; zero errors |
| Protected recovery points | 3 | 1 | 4 |
| Scheduled application, replication and weekly maintenance invocations reviewed | — | — | 10 successful |
| Reconstruction file instances compared exactly | — | — | 60 |
| Native Omada archived instances compared exactly | — | — | 3 |
| Kuma notification association instances compared exactly | — | — | 48 |

These are point-in-time results. A full `restic check --read-data` verifies stored repository data integrity; it does not prove that every needed source was captured recently or that every service can be rebuilt.

## Recovery test matrix

| Workload | Demonstrated scope | Additional work |
| --- | --- | --- |
| AdGuard (both hosts) | Isolated recovery tests | Preserve authoritative survivor and validate sync before resuming production |
| Vaultwarden | Isolated restore test | Full user workflow, including client access and attachments as applicable |
| Immich PostgreSQL | Isolated database recovery test | Full application/asset recovery, compatibility and workload validation |
| Jellyfin / Nginx Proxy Manager | Isolated recovery tests | Full playback and production-path checks |
| Omada / Portainer | Isolated recovery tests | Full native Omada controller import; broader management workflows as appropriate |
| Homepage / Kuma | Isolated recovery tests; Kuma notification association comparison | Restored SMTP delivery and independent observation |
| Home Assistant OS | Native archive verification | Full isolated HAOS import; guest platform rebuild |
| Linux hosts | Reconstruction inventories checked | Bare-metal rebuild and recovery exercise |

No recovery duration, RTO or RPO is claimed. Full application and site recovery exercises remain outstanding. Do not overwrite live data with a test restore; use isolated destinations, verify material and service behavior, and preserve rollback paths.

## Engineering case study: integrity is not freshness

**Problem:** a repository can be readable and a replication job can exit successfully while the newest snapshot contains an older local application artifact. Ordering a service before another does not require successful execution of the first service. A generic last-success marker can also mask a failed latest attempt.

**Implemented:** a capture receipt helper on both hosts, instrumentation of primary application scripts on both and a supplemental application script on the primary. Receipts record invocation identity, distinguish latest attempt from last success, publish atomically and include artifact hashes. Group success is published only after both supplemental applications are staged. Vaultwarden selection identifies a uniquely new backup artifact. Receipt failure must not block backups or certify freshness.

**Validation:** 110/110 synthetic, fragment, full simulated-script and verifier tests; nine installed fingerprints verified. Original rollback copies (23 files) locally verified. All 16 containers remained running, 10 configured health checks healthy, DNS 8/8 and zero failed systemd units. Runtime identities did not change. No forced backup, timer change, systemd unit change or cross-host/maintenance script change was made as part of the instrumentation deployment. No historical receipts were fabricated.

**Next gate — pending:** observe actual scheduled application and replication executions on both hosts, select each exact new snapshot, check expected roots, current receipts and replicated receipt copies; compare regular artifact content hashes and tree evidence. Planned first acceptance checks include seven current receipts, eight regular artifact hashes and two local tree fingerprints with matching remote tree metadata. Matching remote metadata is not full remote content proof. Native backup freshness, rollback replication, full remote tree-content verification, degraded retention handling and permanent classification remain separate gates. A premature audit correctly deferred; that was expected, not a failure.

Only after freshness semantics are validated should backup heartbeat monitoring, a watchdog, controlled failure tests and an independent observer be accepted. The current instrumentation is not evidence of completed production freshness or automated backup monitoring.

## Recovery coverage gaps

Independent DAS bulk protection, encrypted off-site copies, an offline emergency kit, full guest/application workflows, bare-metal rebuild, long-term retention rotation and site-loss exercises remain open. RAID10 and same-site cross-host copies cover different failure classes but not total array or site loss. The architecture does not yet satisfy a complete 3-2-1 strategy. Recovery credentials and exact runbooks are retained privately, not in this portfolio.
