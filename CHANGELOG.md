# Changelog

Public, sanitized milestone history. Dates describe documented work or audit observations, not assumed deployment timestamps. The December 13 entry is the proposed portfolio snapshot; Git publication is a separate event.

## 2026-12-13 — Infrastructure and recovery documentation refresh (proposed)

- Consolidated hardware audit: primary M710q correction, secondary M910q, both 16 GiB, distinct SSD/compute roles and validated gigabit links.
- Updated Portainer and Omada role separation, one-way DNS sync, actual mesh uplink, intended Guest VLAN status, current IoT policy limitations and corrected HA endpoint/ACL description.
- Documented six scheduled backup services, shared locking, application-aware stages, native backup artifacts, isolated recovery results and explicit limitations.
- Full repository data verification: 987 packs across both repositories, zero errors; 20 + 16 snapshots. Recorded 10 successful scheduled invocations from December 12–13; 60 reconstruction, 3 native Omada and 48 notification association instances compared exactly.
- Deployed capture receipts on both hosts; 110/110 tests and 9/9 installed fingerprints accepted. Retained 23 locally verified rollback originals. Preserved container identities, service availability, DNS and mount protection. First real instrumented production cycle not accepted; early date-gated audit deferred as intended.
- Recorded 19 monitoring entries, verified email outage/recovery notification history and successful primary monthly maintenance. Backup monitoring remains pending.
- Proposed actual repository diagram files instead of ZIP-only assets, public aliases, explicit limitations and professional-development update.

## 2026-12-12 — Retention and recovery evidence

- Four protected recovery checkpoints survived ordinary maintenance; protected does not mean immutable.
- Scheduled capture, replication and maintenance records from December 12–13 reviewed in the subsequent audit.

## 2026-12-11 — Storage client validation

- Authenticated Samba media read/write/rename/delete workflow tested. No full playback or sign-in persistence claim.

## 2026-12-09 — Storage-safe lifecycle and professional development

- Guarded systemd/Docker lifecycle validated by reboot; five DAS-dependent restart policies explicitly disabled to avoid bypassing mount readiness. Existing media viewability confirmed during recovery. Automatic independent crash recovery remains open.
- CompTIA A+ completion confirmed in December 2026; CCNA now the next study priority.

## By 2026-11-28 — Management role migration and cross-host recovery

- Portainer Server and Omada Controller moved to secondary node. AP adoption/connection and role separation retained.
- Cross-host encrypted Restic repositories, restricted SFTP and application-consistent staging established; restore testing and recovery validation performed. Later December evidence supersedes earlier counts.

## 2026-11-17 — Primary memory upgrade

- Primary node upgraded to 16 GiB DDR4. Both systems have 16 GiB in the December baseline.

## 2026-11-09 — Original portfolio baseline

- Public repository created; README and archived topology assets uploaded.
- Primary i5-7600T upgrade completed, enabling newer hardware decoding capabilities; no benchmark claimed.
- Documented three Omada APs, redundant AdGuard, VLAN policy, bridged HAOS VM, Docker services, rack monitoring, RAID10 and authenticated remote access. Subsequent audit corrected several earlier claims; see current README for accepted state.
