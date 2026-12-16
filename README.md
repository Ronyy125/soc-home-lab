# SOC Home Lab

A hands-on home lab for learning Security Operations: log collection, detection engineering, attack simulation and incident response.

## Goals
- [ ] Build an isolated virtual network with attacker, victim and monitoring hosts
- [ ] Centralise logs in a SIEM
- [ ] Write and test detections against simulated attacks
- [ ] Document investigations as incident reports

## Lab Architecture
> Diagram: `diagrams/lab-network.png` (TODO)

| Host | OS | Role | IP |
|------|----|------|----|
| win-victim | Windows 11 ARM (eval) | Endpoint / victim | TBD |
| siem | Ubuntu Server 24.04 ARM64 | SIEM / log collector | TBD |
| kali | Kali Linux ARM64 | Attacker | TBD |

**Hypervisor:** UTM on Apple Silicon (macOS)
**Network:** host-only / isolated virtual network (TBD)

## Tooling
- SIEM: TBD (e.g. Wazuh, Splunk Free, Elastic)
- Endpoint telemetry: Sysmon (TBD)
- Web testing: Burp Suite Community

## Repository Layout
```
docs/        setup guides and notes
diagrams/    network and architecture diagrams
detections/  detection rules and queries
logs/        sample logs and evidence
writeups/    investigations and incident reports
```

## Progress Log
| Date | What I did |
|------|------------|
| 2026-12-16 | Day 1: set up lab SSD, installed hypervisor, downloaded ISOs, created repo |

## Skills Demonstrated
- TBD
