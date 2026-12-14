# Network and systems architecture

**Evidence cutoff: December 13, 2026.** This document describes a sanitized logical architecture. See the [topology](../diagrams/network-topology.svg) and [README](../README.md) for the system overview. Role labels are aliases, not actual hostnames.

## Network design

The standalone ER605 v2 sits behind an upstream ISP gateway (double NAT). It provides routing, DHCP, VLANs and ordered access-control policies; the Omada software controller manages the APs, not the router. No configured port forwarding, port triggers, DMZ, UPnP or remote router management was observed at the last audit. This does not establish that all services are unreachable from every other network.

| Zone | Purpose | Current state |
| --- | --- | --- |
| Trusted | Administration, Linux systems, HAOS and trusted clients | Internal services, both DNS resolvers advertised |
| IoT | Smart devices and discovery-dependent applications | Separate wireless network and inter-zone rules; selected service exceptions; both internal DNS resolvers advertised |
| Guest | Visitor Internet access | VLAN and policy objects exist; public DNS intended; wireless VLAN binding and isolation not accepted |

The wireless uplink carries multiple logical networks. Ordered policy exceptions precede broader deny rules. IoT exceptions include internal DNS, selected media access, mDNS and home automation. Latest review found that external UDP DNS restriction does not establish equivalent external TCP DNS restriction, and encrypted-DNS controls are incomplete despite a configured port-853 restriction. The HA rule is broader than the historical narrow exception; current endpoint discovery is required before narrowing. Guest-to-Trusted, Guest-to-IoT and IoT-to-Guest behavior require end-to-end validation. A configured rule is not proof of a packet-level outcome.

### Wireless and physical access

| Access point | Hardware | Backhaul | Last audited channels (2.4 / 5 GHz) |
| --- | --- | --- | --- |
| AP A | EAP650 v1 | Wired PoE; mesh root | 1 / 149 |
| AP B | EAP650 v1 | Wired PoE | 6 / 36 |
| AP C | EAP650 v3 | Wireless mesh via AP A | 11 / 149 |

Two wired APs use an unmanaged TL-SG1005P PoE switch. All three APs were connected, mesh auto failover configured, mesh signal near -60 dBm. RF observations showed materially higher interference utilization on 2.4 GHz than 5 GHz; channel planning, width and power require further evidence before changes. The 1/6/11 plan is not a claim of interference-free coverage. Roaming and band steering are configured; no quantified roaming SLA or throughput benchmark is claimed.

### DNS and access paths

Trusted and IoT DHCP clients receive two AdGuard Home resolver addresses. Both instances independently serve queries; AdGuardHome Sync copies authoritative configuration to the secondary instance periodically. Controlled primary DNS stop, reboot and direct resolver checks verified client DNS resilience. This is not a cluster, load balancer or guarantee of instant client switching. During recovery, prevent stale replica state from overwriting the authoritative surviving configuration.

Local DNS rewrites provide memorable names for services. Nginx Proxy Manager is a single-node internal reverse proxy; direct survivor endpoints are the fallback when it is unavailable. Tailscale supports authenticated remote administration, selected host routes and restricted internal DNS. The password manager is accessible through tailnet-only service exposure, not a public tunnel. No redundant proxy or remote routing failover is claimed. Access grants and SSH policy require further least-privilege review.

## Compute and workloads

Both Linux hosts have 16 GiB memory, 256 GB internal SSDs, ext4 on LVM, 4 GiB swap and gigabit Ethernet. The primary M710q uses a SATA SSD and i5-7600T; the secondary M910q uses NVMe and i5-7500T. Both have HD 630 graphics. Hardware virtualization is enabled on the secondary, not on the primary at the latest audit. The primary handles applications and storage; the secondary handles management and the VM. The Portainer Server and Omada Controller migrations distribute roles, not automatic service failover.

| Workload | Primary | Secondary |
| --- | --- | --- |
| DNS | Authoritative AdGuard | Replica AdGuard + sync |
| Media and photos | Jellyfin; Immich server, ML, PostgreSQL, Valkey | — |
| Management | Portainer Agent | Portainer Server, Omada Controller |
| Proxy and passwords | Nginx Proxy Manager, Vaultwarden | — |
| Observability | Kuma, Homepage, Glances, rack display | Glances |
| Remote access and recovery | Tailscale, Restic | Tailscale, Restic |
| File services and virtualization | Samba, RAID10 DAS | KVM/libvirt, HAOS |

Inventory recorded 12 primary + 4 secondary Docker containers (including a test web container); 8 + 2 configured health checks. No privileged containers were observed. This does not rule out elevated capabilities, sensitive mounts, Docker socket access or wildcard bindings. Mutable image tags, service exposure, log retention and the test container require review.

HAOS uses bridged networking, persistent VM autostart, virtio, UEFI and virtual TPM. It has two vCPUs, 4 GiB RAM and a roughly 32 GB virtual disk. Native encrypted backups target local storage and the peer SMB destination; raw VM disk, NVRAM and TPM state are not included in cross-host Restic scope. Earlier testing validated a doorbell event triggering Cast TTS across VLANs; native announcement precedence and some device authentication issues remain open. No assertion is made that all integrations work.

## Storage and application dependencies

Four 2 TB disks in a MAIWO DAS form RAID10 (~4 TB nominal, 3.7 TiB observed usable). NTFS3 is used for the external filesystem; the primary node maintains the mount guard and publishes authenticated Samba shares. Immich uploads reside on DAS, while PostgreSQL resides on internal storage. Jellyfin config is also on internal storage. The VM is on the secondary node. Access to existing media and basic authenticated SMB operations were tested; client persistence and full playback validation remain open.

The storage lifecycle is protected against boot-time mount mistakes by systemd dependency ordering, mount identity checks, explicit service readiness and stop-before-unmount. Five affected containers are configured not to auto-restart independently. See [operations](operations.md) for the recovery case study. No independent backup of the entire media array is yet accepted.
