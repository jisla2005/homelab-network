# Roadmap and known limitations

**As of December 13, 2026.** Items below are not completed achievements. No new infrastructure change is authorized by this documentation.

| Priority / domain | Current status and next acceptance evidence |
| --- | --- |
| Production backup freshness | Helper deployed, simulated tests and preflight passed. First actual scheduled capture/replication audit pending. Verify invocation, exact snapshots, source roots, receipt copies and artifact content. Complete native freshness, rollback inclusion and full remote tree-content verification. |
| Backup monitoring | Not complete. Establish permanent freshness/degraded classification and retention semantics first; then secure heartbeat monitoring, watchdog, failure simulations, scheduled acceptance and independent secondary observer. |
| Storage / disaster recovery | Independent DAS bulk backup, encrypted off-site protection, offline emergency kit, capacity sizing, full bare-metal and site recovery exercises outstanding. Cross-host backups are not immutable or full images. |
| Application recovery | Full HAOS/native Omada import, full Immich/Jellyfin/Vaultwarden workflows, restored Kuma SMTP, long-term rotation tests outstanding. |
| Remote management hardware | GL.iNet Comet X (GL-RM4PE) and TP-Link TL-SG105 installation in progress; no accepted operational topology, reachability or recovery capability claimed. Not drawn in the current-state diagram. |
| Network policy | Verify guest wireless VLAN assignment and isolation, IoT-to-Guest traffic, external TCP DNS and encrypted-DNS policy; narrow home automation exception after validating required paths. Clean stale DHCP reservations. |
| Wireless | Reassess RF utilization, firmware, roaming and mesh performance; preserve working channel plan pending evidence. |
| Host and container hardening | Firewall and SSH policy, tailnet grants, wildcard bindings, Docker socket access, mutable image tags, log rotation, secondary Glances isolation, health coverage and unused test service. Coordinate access changes with rollback. |
| Lifecycle and performance | Automatic recovery of five guarded containers without bypassing mount protection; storage health and capacity, image and package review, full media workloads and client persistence. No performance benchmark claimed. |
| Documentation | Maintain private canonical topology, service inventory, runbook, DR plan, roadmap and changelog; sanitize public artifacts independently. |
| Learning | CCNA study and practical network labs; planned Security+, AZ-104, and later CCNP Enterprise. Managed switching, advanced routing and packet capture are learning objectives, not deployed infrastructure claims. |

## Architectural boundaries

Two servers provide selected redundancy, not an enterprise HA cluster. The router, proxy, monitoring platform, VM and DAS have single points of failure. Redundant DNS does not guarantee uninterrupted operation for applications. Guest isolation and complete DNS egress enforcement are not certified. A single-site encrypted peer backup plus RAID is not independent off-site protection. No measured availability SLA, RPO/RTO, throughput improvement or full disaster recovery certification is claimed.
