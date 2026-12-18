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
| win-victim | Windows 11 ARM | Endpoint / victim | TBD (Day 3) |
| soc-lab | Ubuntu Server 24.04.5 ARM64 (QEMU, 4 GB / 2 vCPU / 64 GB) | SIEM / log collector | 192.168.29.200 (static, netplan) |
| kali | Kali Linux 2026.3 ARM64 (Apple Virtualization, 3 GB / 2 vCPU / 40 GB) | Attacker | 192.168.29.118 (DHCP) |

**Hypervisor:** UTM on Apple Silicon (macOS)
**Network:** bridged to home LAN (temporary). UTM's QEMU and Apple Virtualization engines create separate NAT networks (192.168.64.0/24 vs 192.168.65.0/24) that can't reach each other, so both VMs are bridged for now. TODO: move to an isolated lab network before malware/attack exercises.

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
| 2026-12-17 | Day 2: installed Ubuntu Server (SIEM host) and Kali; verified Kali → SIEM connectivity |
| 2026-12-18 | Day 3: gave the SIEM a static IP (192.168.29.200) via netplan; disabled cloud-init network config |

## Lessons Learned
- Apple Silicon needs ARM64 ISOs; x86 images only run under slow emulation.
- Ubuntu Server installer froze on UTM's Apple Virtualization engine; QEMU worked.
- Kali's installer showed "Display output is not active" on QEMU (virtio-ramfb and virtio-gpu); Apple Virtualization worked.
- Mixing UTM engines puts VMs on different NAT subnets; use one engine or bridged/isolated networking.

## Skills Demonstrated
- TBD
