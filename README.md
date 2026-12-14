# Homelab | Network & Systems Infrastructure Engineering

**A two-node Linux homelab designed, operated and iteratively hardened through hands-on engineering, controlled maintenance and evidence-based recovery testing.**

**Technical snapshot:** December 13, 2026 · **Project:** Independent homelab · **Status:** Operational; selected acceptance work remains open

What began as a self-hosting and networking lab has evolved into an infrastructure operations project. I use it to practice routing and segmentation, wireless design, Linux administration, virtualization, container lifecycle management, backup engineering, observability and controlled change. The emphasis is not the number of applications installed, but whether dependencies, failure modes and recovery paths are understood and tested.

This portfolio describes independently implemented lab work, not professional employment experience or an enterprise availability guarantee. It is a sanitized, dated account of documented tests, not a live inventory or deployable configuration.

## Engineering at a glance

| Domain | Implementation / documented evidence |
| --- | --- |
| Networking | Standalone TP-Link ER605 v2; Trusted and IoT VLANs, intended Guest VLAN, DHCP, ordered ACLs and scoped discovery |
| Wireless | Three Omada EAP650 APs: two wired PoE, one wireless mesh; controller migrated to the secondary node |
| Compute | Two Lenovo Tiny systems, 16 GiB each, Ubuntu Server, gigabit Ethernet; distinct application and management roles |
| DNS reliability | Two AdGuard Home resolvers, one-way configuration sync, both advertised by DHCP; controlled DNS stop and host-reboot failover tested |
| Service orchestration | 16 Docker containers; five storage-dependent containers managed through a guarded systemd lifecycle |
| Virtualization | KVM/libvirt, bridged Home Assistant OS VM with persistent autostart |
| Recovery | Encrypted cross-host Restic repositories, application-aware staging, native backups, protected checkpoints and isolated restore tests |
| Observability | Uptime Kuma, Glances, Homepage rack dashboard; service outage/recovery email delivery tested |
| Change control | Read-only discovery, verified rollback copies, fingerprints, staged activation and explicit acceptance gates |

### Selected acceptance evidence

| Recorded result | Scope / meaning |
| --- | --- |
| **987/987** data packs read and verified | Full Restic data check across both repositories, December 13; zero errors |
| **36** snapshots | 20 primary-origin + 16 secondary-origin snapshots at the December 13 audit; not 36 complete system images |
| **10/10** scheduled invocations successful | Application capture, replication and weekly maintenance jobs reviewed for December 12–13, before first instrumented production acceptance |
| **110/110** tests passed | Combined host-level synthetic, fragment, full simulated-script and verifier tests for capture instrumentation; not 110 production backup runs |
| **9/9** installed fingerprints verified | Two-host verifier preflight; includes unchanged backup components |
| **16/16** containers running; **10/10** configured health checks healthy | Post-deployment point-in-time check; the other six containers had no configured health check |
| **8/8** DNS checks; **0** failed systemd units | Instrumentation deployment acceptance; not an uptime SLA |
| **19** active monitoring entries | 16 individual monitors + 3 groups; backup-specific monitoring remains pending |

## Network topology

![Sanitized logical homelab network topology: gateway, VLANs, wired and mesh access points, two hosts, DNS sync and cross-host backups](diagrams/network-topology.svg)

[Editable Mermaid](diagrams/network-topology.mmd) · [Graphviz source](diagrams/network-topology.dot) · [PNG export](diagrams/network-topology.png)

The diagram shows logical relationships rather than exact switch ports or firewall rules. The wireless mesh AP uplinks to a wired AP, not the PoE switch. DNS configuration is synchronized in one direction; backup replication is separate, with each host writing its own repository on the other. The Guest VLAN exists in the router design, but wireless assignment and isolation still require validation. No unaccepted hardware is shown.

<details>
<summary>GitHub-rendered Mermaid topology</summary>

```mermaid
flowchart TB
    internet([Internet]) --> isp[ISP gateway]
    isp --> edge[ER605 v2<br/>Standalone routing / DHCP / ACLs]
    edge --> trusted[Trusted VLAN]
    edge --> iot[IoT VLAN<br/>Restricted access; DNS gaps remain]
    edge -.-> guest[Guest VLAN<br/>Assignment / isolation pending]
    edge --> poe[TL-SG1005P<br/>Unmanaged PoE]
    poe --> ap1[EAP650 A<br/>Wired PoE]
    poe --> ap2[EAP650 B<br/>Wired PoE]
    ap1 -.->|Wireless mesh| ap3[EAP650 C<br/>Mesh]
    trusted --> a[Primary node<br/>Docker / AdGuard primary<br/>Applications / monitoring]
    trusted --> b[Secondary node<br/>Docker / AdGuard secondary<br/>Omada / Portainer / KVM]
    a --> das[RAID10 DAS<br/>Media / application storage]
    b --> ha[HAOS VM<br/>Bridged / autostart]
    a -.->|DNS config sync| b
    a ==>|Encrypted backup to peer| rb[(Primary-origin repo<br/>on secondary)]
    b ==>|Encrypted backup to peer| ra[(Secondary-origin repo<br/>on primary)]
    classDef net fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef compute fill:#dcfce7,stroke:#15803d,color:#14532d;
    classDef pending fill:#fef3c7,stroke:#b45309,color:#78350f,stroke-dasharray:5 3;
    classDef storage fill:#ede9fe,stroke:#7c3aed,color:#3b0764;
    class edge,poe,ap1,ap2,ap3,trusted,iot net;
    class a,b,ha compute;
    class guest pending;
    class das,ra,rb storage;
```

</details>

## Hardware and role separation

| Component | Primary application node | Secondary management / virtualization node |
| --- | --- | --- |
| System | Lenovo ThinkCentre M710q Tiny | Lenovo ThinkCentre M910q Tiny |
| Processor | Intel Core i5-7600T, 4 cores / 4 threads | Intel Core i5-7500T, 4 cores / 4 threads |
| Graphics | Intel HD 630 | Intel HD 630 |
| Memory | 16 GiB DDR4 | 16 GiB |
| Internal storage | 256 GB SATA SSD | 256 GB NVMe SSD |
| Platform | Ubuntu Server; Docker/Compose | Ubuntu Server; Docker/Compose; KVM/libvirt |
| Services | Primary DNS, Jellyfin, Immich (server, ML, PostgreSQL, Valkey), Vaultwarden, Nginx Proxy Manager, Homepage, Uptime Kuma, Portainer Agent, Samba | Secondary DNS, AdGuardHome Sync, Portainer Server, Omada Controller, Home Assistant OS VM |
| Shared operations | Glances, Tailscale, Restic | Glances, Tailscale, Restic |

Both network links were verified at 1 Gbps full duplex. The primary host received a CPU upgrade to the i5-7600T and a memory upgrade to 16 GiB; the hardware audit corrected its model from M910q to M710q. The Omada Controller and Portainer Server were migrated to the secondary node, distributing management responsibilities without claiming clustered failover. A small test web container also remains on the primary node; its purpose is under review.

The primary node has a MAIWO four-bay DAS with four 2 TB HDDs in RAID10 (~4 TB decimal nominal capacity / 3.7 TiB usable at audit). NTFS3 mounts the array; Samba provides authenticated media access. A client-side read/write/rename/delete workflow was tested. The rack touchscreen displays a Homepage dashboard with Glances telemetry. RAID10 protects against certain disk failures, not deletion, corruption, enclosure failure or site loss.

## Networking and security boundaries

- Designed separate Trusted and IoT VLANs with router ACLs and DHCP; a Guest VLAN is defined but end-to-end guest isolation is not yet certified.
- Deployed redundant DNS on separate hosts, advertised both resolvers to Trusted and IoT clients, and synchronized configuration from the authoritative resolver to its replica. Validated resolver availability with direct TCP/UDP queries, a controlled primary DNS stop and host reboot testing.
- Restricted IoT access through ordered rules with exceptions for internal DNS, media, discovery and automation. Latest audit found incomplete external TCP DNS enforcement and incomplete encrypted-DNS coverage. The Home Assistant exception is broader than originally documented and requires narrowing after traffic validation.
- Enabled mDNS discovery and validated a real doorbell-to-Cast announcement across VLANs. Current application endpoints and policy must be revalidated before tightening rules; an earlier narrow exception is historical, not the current rule.
- Migrated from consumer mesh to three controller-managed EAP650 APs with two wired PoE backhauls and a wireless mesh AP. Evaluated channel utilization, backhaul signal, roaming and interference; separated 2.4 GHz channels 1/6/11 at the last audit. All APs were connected; RF optimization remains ongoing.
- Used internal DNS rewrites and Nginx Proxy Manager for service access, and Tailscale for authenticated remote administration. Verified tailnet access; the proxy and remote routes are not redundant. No public-facing port-forwarding, DMZ or UPnP was configured at the last router review.

## Linux, Docker and storage-safe orchestration

The main engineering challenge was preventing Docker services from starting against the wrong filesystem when external storage was unavailable. The accepted design uses a systemd unit bound to the expected DAS mount, dependent on Docker, and ordered after both. A guard checks mount identity and required paths before starting services. Explicit startup waits for Jellyfin and Immich dependencies before starting Immich Server; shutdown stops dependent containers before unmount. Five storage-dependent containers use `restart: no` so Docker cannot bypass the guard during boot. Failure cleanup and bounded timeouts are retained.

A controlled reboot on December 9 validated the guarded lifecycle. Existing media access was confirmed during recovery. Automatic crash recovery for the five guarded containers and broader application workload tests remain open. Intel Quick Sync hardware decoding and H.264 encoding are configured for Jellyfin; HEVC encoding is not enabled in the latest audit. The hardware upgrade is not a measured performance benchmark.

Home Assistant OS runs as a bridged, persistent-autostart KVM/libvirt guest (2 vCPU, 4 GiB RAM, approximately 32 GB virtual disk) on the secondary node. The lab uses native HA backups and has validated its archive, but full isolated guest import and bare-metal recovery are not yet accepted.

## Backup engineering and disaster recovery

Each host creates application-aware local staging and replicates selected configuration and recovery material into an encrypted Restic repository on its peer using restricted SFTP. Shared local locking serializes capture, replication and maintenance. Daily jobs and weekly maintenance are scheduled; tiered retention and separately protected recovery checkpoints are configured. Application-aware artifacts cover databases, configuration and selected data; native HA, Immich and Omada backups complement them.

Isolated recovery tests covered both AdGuard instances, Vaultwarden, Immich PostgreSQL, Jellyfin, Nginx Proxy Manager, Omada, Portainer, Homepage and Uptime Kuma. Recovered reconstruction files, Omada archived instances and Kuma notification associations were compared with expected evidence. A complete repository data read verified 987 packs across both repositories without errors. These tests do not constitute full end-to-end user workflows or bare-metal/site recovery.

On December 13 I deployed invocation-aware capture receipts with atomic publication, artifact hashes and separate latest-attempt / last-success evidence. Preflight and simulated tests passed without changing schedules or restarting containers. **First scheduled instrumented capture and replication acceptance remains pending.** Repository integrity does not establish freshness; a successful timer or a new snapshot alone does not prove that each application artifact is current.

Read the [backup and recovery case study](docs/backup-and-recovery.md) for test scope, retention and recovery limitations.

## Monitoring, security and change management

Uptime Kuma tracks infrastructure, application and management availability (16 individual monitors and 3 groups). Actual outage and recovery email notifications were tested, and notification association data was included in recovery comparisons. Glances provides host telemetry and Homepage provides a rack dashboard. The primary Glances service was moved to a dedicated service identity with restricted access and no-new-privileges after an identity collision was identified. Equivalent secondary-node hardening remains under review.

Change practice includes read-only inventory, narrowly scoped edits, verified pre-change copies, syntax and fingerprint checks, controlled stop/start tests, reboot acceptance where necessary, and explicit stop conditions. Recent capture instrumentation retained 23 verified original files across both nodes and passed 110 tests plus nine installed-file fingerprint checks. The rollback copies are locally verified; their replication remains pending. DNS, container runtime identity and storage protection were preserved during the instrumentation deployment.

## Case studies and supporting documentation

| Document | Focus |
| --- | --- |
| [Network and systems architecture](docs/architecture.md) | Segmentation, wireless, DNS, service roles, virtualization, storage and security boundaries |
| [Backup and disaster recovery](docs/backup-and-recovery.md) | Application consistency, retention, integrity, restores and freshness evidence |
| [Operations and engineering lessons](docs/operations.md) | Orchestration, incident response, acceptance and monitoring |
| [Changelog](CHANGELOG.md) | Dated changes and status transitions |
| [Roadmap and limitations](docs/roadmap.md) | Unaccepted work and technical constraints |

## Professional development

**CompTIA A+ — earned December 2026.** My next certification priority is Cisco CCNA, followed by planned CompTIA Security+ and Microsoft Azure Administrator (AZ-104) study; CCNP Enterprise is a longer-term objective. These are development goals, not earned credentials.

I use this independent project to build practical skills relevant to networking, infrastructure engineering and systems administration: network policy analysis, Linux and virtualization operations, container dependencies, identity isolation, backup validation, recovery design and troubleshooting with explicit acceptance criteria. The portfolio documents demonstrated work rather than claiming professional production scale or certification equivalence.

## Outstanding objectives

The immediate priority is production capture and replication freshness acceptance, followed by backup-specific monitoring and an independent observer. Independent DAS bulk backups, encrypted off-site copies, an offline emergency kit and full recovery exercises are outstanding. Guest isolation, DNS policy gaps, host access controls, log growth, storage health and lifecycle recovery require further validation. Out-of-band management and an additional access switch are in progress, not deployed/accepted. See the [roadmap](docs/roadmap.md) for details.

## Privacy and reproducibility

Role-based aliases replace private hostnames, wireless names and internal endpoint identifiers. Addresses, MACs, actual VLAN numbers, routes, firewall exports, credentials, keys, device IDs, private hashes, backup paths, schedules and raw logs are intentionally excluded. Diagrams are conceptual, not a wiring or access-control blueprint. The private baseline and recovery materials remain separate from this public narrative.

---

The guiding principle: **design for failure, verify the recovery path, and document the limits of the evidence.**
