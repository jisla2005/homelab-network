# Operations, reliability and engineering lessons

**Evidence cutoff: December 13, 2026.** Independent lab work; results are point-in-time and bounded to the described tests.

## Case study 1 — Make storage dependencies explicit

**Failure mode:** Docker restart behavior can start media applications before the correct external mount is available. A plain directory at a mount path can be mistaken for the mounted array, risking writes to internal storage and inconsistent application state.

**Engineering response:** keep a systemd lifecycle unit dependent on Docker, bound to the expected mount, ordered after both and tied to Docker lifecycle. Check filesystem identity and paths, then explicitly start the five existing storage-dependent containers. Wait for database, cache and ML readiness along with Jellyfin before starting Immich Server; check final health. Stop dependent containers before unmount. Use bounded start/stop timeouts and failure cleanup. Set all five Docker restart policies to `no` to prevent bypassing the guard. Other workloads generally retain their independent restart policies.

```mermaid
flowchart TD
    D[Docker available] --> G[Validate expected mount identity and paths]
    M[Expected DAS mount available] --> G
    G -->|Pass| J[Start Jellyfin and Immich dependencies]
    G -->|Fail| F[Do not start guarded services]
    J --> R[Check readiness]
    R -->|Pass| I[Start Immich Server and verify health]
    R -->|Fail| C[Failure cleanup]
    I --> S[Controlled shutdown: stop before unmount]
```

**Acceptance:** controlled reboot December 9 validated the guarded lifecycle. Existing media viewability was confirmed during recovery. The storage guard/lifecycle remained active at the December 13 instrumentation acceptance. This does not provide automatic recovery from a later independent container crash; that behavior is an outstanding design task.

## Case study 2 — Separate management and application roles

Moved Portainer Server and Omada Controller to the secondary host, with the primary retaining a Portainer Agent and media/monitoring workloads. The secondary also runs the bridged HAOS VM and DNS replica. Both hosts have 16 GiB RAM. This limits some primary-node workload concentration and preserves an alternate DNS endpoint during maintenance. It is not a redundant management plane; the proxy, VM and several applications still have single-node dependencies.

## Case study 3 — Least privilege and operational visibility

A service-identity collision on the primary Glances installation was corrected with a dedicated identity, a restricted private state directory, no-new-privileges and explicit denial of access to the Immich database directory. The secondary Glances review remains outstanding. Authenticated Samba media access was verified with read/write/rename/delete operations. Tailnet-only access and restricted SFTP backup transport are deployed; broad host access grants, SSH, firewall state, wildcard container bindings and sensitive mounts still require review.

| Monitoring domain | Individual monitors |
| --- | ---: |
| Core infrastructure: both DNS resolvers, secondary host, HA, both Glances | 6 |
| Applications: Homepage, Jellyfin, Immich, Vaultwarden | 4 |
| Management: Portainer, primary AdGuard admin, proxy, both SSH endpoints, Omada | 6 |
| Total | 16 (+3 groups) |

SMTP outage and recovery messages were actually tested. Association records were compared in backup recovery. Homepage and a physical rack display provide visibility, not independent alert delivery. The monitoring server shares a failure domain with the primary host; an independent secondary observer is planned. Six backup Push monitors and freshness watchdog are not deployed/accepted. Monthly primary-host maintenance ran successfully on December 13; package-level review remains open.

## Change-control workflow

1. Establish a read-only baseline: inventory, effective service settings, dependency graph, available storage and current health.
2. Define the desired change, exact scope, known risks, stop conditions and expected evidence. Preserve functioning DNS and mounted storage.
3. Save original configuration, verify recovery copies and fingerprint candidate files. Separate approved change from exploratory diagnostics.
4. Test syntax, semantics and isolated/simulated failure paths; avoid changing unrelated services or recreating containers unnecessarily.
5. Apply one bounded change at a time, inspect real output and stop if invariants fail. Do not infer a command succeeded merely because it was proposed.
6. Validate dependencies, service health, DNS, mount identity, and reboot/recovery only when appropriate. Keep preflight distinct from scheduled production acceptance.
7. Record verified result, exceptions, rollback reference and remaining risk. Retain historical evidence securely; update current baseline only after acceptance.

For capture instrumentation, the documented acceptance was 110 tests and nine installed fingerprints, 23 original files retained locally, 16/16 containers running, 10/10 configured health checks healthy, 8/8 DNS and zero failed units. The first scheduled capture is a separate gate. Private hashes and exact rollback paths are intentionally not published. Rollback replication remains pending; a locally verified copy is not independent protection.

## Lessons learned

- **Test the failure path, not the existence of a second component.** DNS resilience requires client configuration, routing, independent services and observed failover.
- **Configuration is not enforcement.** A guest toggle, VLAN object or ACL is not proof that packets follow intended paths; audit actual binding, ordering and protocol coverage.
- **Discovery and application traffic differ.** mDNS alone does not guarantee a Cast media retrieval workflow; validate required traffic before reducing an exception.
- **RF is a system, not a signal icon.** Coverage, co-channel contention, channel width, roaming and backhaul are distinct variables.
- **Storage is a dependency, not a directory.** Service startup needs verified mount identity, readiness ordering and controlled shutdown; crash recovery must respect those guards.
- **Backups have several independent properties.** Integrity, coverage, freshness, retention, restoreability and failure-domain independence require different evidence.
- **Monitor the monitor.** A local dashboard and tested notifications are useful, but independent observation is necessary when the monitoring host itself fails.
- **Document uncertainty.** Evidence-backed claims and explicit acceptance boundaries are more useful than declaring every planned capability complete.
