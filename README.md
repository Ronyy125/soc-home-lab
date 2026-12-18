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
| win-victim | Windows 11 Pro 24H2 ARM64 (QEMU, 4 GB / 4 vCPU / 64 GB, UTM guest tools) | Endpoint / victim | 192.168.29.119 (DHCP) |
| soc-lab | Ubuntu Server 24.04.5 ARM64 (QEMU, 4 GB / 2 vCPU / 64 GB) | SIEM / log collector | 192.168.29.200 (static, netplan) |
| kali | Kali Linux 2026.3 ARM64 (Apple Virtualization, 3 GB / 2 vCPU / 40 GB) | Attacker | DHCP (currently 192.168.29.120) |

**Hypervisor:** UTM on Apple Silicon (macOS)
**Network:** bridged to home LAN (temporary). UTM's QEMU and Apple Virtualization engines create separate NAT networks (192.168.64.0/24 vs 192.168.65.0/24) that can't reach each other, so both VMs are bridged for now. TODO: move to an isolated lab network before malware/attack exercises.

## Windows Audit Configuration
- Test users: `alice`, `bob` (for failed-login and account-change exercises)
- `auditpol` enabled (Success and Failure): Logon, Account Lockout, User Account Management
- Key event IDs: 4624 (logon), 4625 (failed logon), 4720 (user created), 4740 (account locked out)
- Firewall: inbound ICMPv4 echo allowed for lab connectivity tests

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
| 2026-12-18 | Day 3: installed Windows 11 Pro ARM64 victim (local account, UTM guest tools, ICMP allowed); verified Windows → SIEM and Kali → Windows connectivity; created test users and enabled logon/account auditing |

## Lessons Learned
- Apple Silicon needs ARM64 ISOs; x86 images only run under slow emulation.
- Ubuntu Server installer froze on UTM's Apple Virtualization engine; QEMU worked.
- Kali's installer showed "Display output is not active" on QEMU (virtio-ramfb and virtio-gpu); Apple Virtualization worked.
- Windows 11 setup: bypass the Microsoft-account/network requirement with the OOBE BypassNRO registry key to create a local account.
- Remove the install ISO after setup, or a stray keypress at "Press any key to boot from CD" re-launches the installer.
- Mixing UTM engines puts VMs on different NAT subnets; use one engine or bridged/isolated networking.

## Skills Demonstrated
- TBD
